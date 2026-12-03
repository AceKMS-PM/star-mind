---
tags: [sre, capacity, planning, scaling, kodecloud]
---

# Capacity Planning — servir avec fiabilité

## 22. Capacity Planning — servir les utilisateurs avec les bonnes ressources

**Définition rookie :** le capacity planning, c'est **gérer les ressources** (CPU, mémoire, disque, I/O, connexions, workers) pour servir les utilisateurs **avec fiabilité** — sans surdimensionner (coût gaspillé) ni sous-dimensionner (saturation, incidents). Il répond à trois questions : **qu'ai-je ? combien j'utilise ? combien il me faudra ?**

**Analogie :** la cuisine d'un restaurant. Il faut connaître ses stocks (resource measurement), savoir ce que les clients commandent réellement (workload characterization), prévoir le week-end chargé (growth forecasting), fixer le seuil où on réapprovisionne (threshold management), et ajuster les effectifs entre midi et minuit (capacity adjustment).

### 22.1 Resource measurement — mesurer ce qu'on a et ce qu'on consomme

**Définition :** inventorier les ressources disponibles et mesurer leur utilisation réelle, en continu.

- **Les ressources à mesurer** (les mêmes que la saturation, §7.4 ([[monitoring]])) : CPU, mémoire, disque (espace + IOPS), réseau, connexions DB, file descriptors, workers, queues.
- **Mesurer par composant** : chaque service déclare ce qu'il consomme — pas de moyenne globale qui masque les affamés.
- **Utilisation ≠ capacité utile** : un CPU à 70 % en moyenne peut faire des pics à 95 % ; la capacité utile est ce qui reste **au pic**, pas la moyenne.
- **Point de départ du capacity planning :** sans mesures fiables (instrumentation §12.1 ([[observability]])), tout le reste est une devinette.

### 22.2 Workload characterization — caractériser la charge réelle

**Définition :** comprendre **comment** les ressources sont consommées : par qui, quand, à quelle forme.

- **Patterns temporels** : daily (heures de pointe 9 h–19 h), weekly (creux week-end), saisonnier (soldes, fin d'année).
- **Profils d'usage** : lectures vs écritures, requêtes lourdes vs légères, batch vs interactif — deux services avec le même trafic n'ont pas le même coût ressource.
- **Top consommateurs** : quels endpoints/tenants/clients consomment le plus (souvent une minorité écrasante — loi de Pareto).
- **Charge unitaire** : le coût par requête (CPU ms, RAM, I/O) — la brique de tous les calculs de dimensionnement.
- **Unité de capacité** : définir l'unité logique que l'on planifie (req/s servies, jobs/h, tenants actifs) — c'est elle qui relie les ressources aux utilisateurs.

### 22.3 Growth forecasting — prévoir la croissance

**Définition :** projeter la charge future à partir des tendances et du contexte business.

- **Tendance mesurée** : la croissance historique (trafic mensuel, données stockées) extrapolée — la base.
- **Contributions connues** : lancements prévus, campagnes marketing, nouveaux clients (le business **annonce** souvent la charge avant qu'elle arrive — les recueillir).
- **Scénarios plutôt qu'un chiffre** : bas / attendu / haut — dimensionner pour le haut, coûter pour le bas.
- **Horizon** : prévisions à 3 mois (achat/réservation), 12 mois (architecture), par seuils de saturation atteignables (« le disque sature en ~5 mois à ce rythme »).
- **Piège :** extrapoler une croissance exponentielle sans plateau — tout finit par plafonner ; chercher les bornes réelles.

### 22.4 Threshold management — gérer les seuils

**Définition :** définir pour chaque ressource les niveaux qui **déclenchent l'action** (agrandir, rétrécir, alerter), bien avant la saturation.

| Seuil | Signification | Action typique |
|---|---|---|
| **< 50 %** | marge confortable | rien (voir économies) |
| **50–70 %** | utilisation saine | surveiller la tendance |
| **70–80 %** | zone d'action | planifier/agrandir (le lead time de la capacité compte) |
| **> 80 %** | danger proche | agrandir maintenant, alerte |
| **> 90 %** | saturation imminente | urgence + investiguer la cause |

- **Le seuil dépend du lead time** : une VM se crée en minutes (seuil d'action 70 %), un datacenter se construit en mois (seuil de planification 50 %) — plus la capacité est lente à obtenir, plus tôt le seuil d'action doit sonner.
- **Les seuils sont liés aux alertes** (§15 ([[dashboard]])) et à la saturation en ticket (§11.5 ([[sli-slo-framework]])) : cause en ticket, symptôme en page.
- **Les seuils se recalibrent** : après chaque incident de saturation, revoir si le seuil était assez tôt.

### 22.5 Capacity adjustment — ajuster, en haut et en bas

**Définition :** faire varier la capacité **selon les besoins réels** : agrandir (scale up/out) quand la charge l'exige, **réduire** (scale down) quand elle redescend — dans les deux directions, avec la même rigueur.

**Monter en capacité (scale up/out) :**
- **Vertical (up)** : des ressources plus grosses (CPU/RAM de la même machine) — simple, limité, interruption possible.
- **Horizontal (out)** : plus d'instances derrière un load balancer — la voie scalable par défaut (§17 ([[system-design]]) : plus d'instances = plus de blast radius à cloisonner).
- **Automatique (autoscaling)** : règles sur les métriques (CPU > 70 %, queue > N) — puissant mais **à cadrer** : cooldowns, min/max, prévention du thrashing (montée/descente en boucle).

**Descendre en capacité (scale down) — l'étape que tout le monde oublie :**
- La réduction est un **objectif** (coût), pas une punition : ressources gaspillées = budget qui ne va pas ailleurs.
- Conditions : tendance baissière confirmée (pas un creux temporaire), marge conservée pour les pics.
- Automatique mais prudent : descentes par paliers, avec contrôle des golden signals après chaque palier (une réduction trop agressive fabrique l'incident inverse).
- À l'inverse du scale up, l'économie ne se voit pas dans les graphiques de fiabilité — c'est pourquoi il faut la planifier délibérément.

### 22.6 Le processus complet (boucle)

```
Mesurer (§22.1) → Caractériser (§22.2) → Prévoir (§22.3) → Seuils (§22.4) → Ajuster (§22.5)
        ↑                                                            │
        └────────────────── mesurer l'effet de l'ajustement ─────────┘
```

> **En une ligne :** mesurer ce qu'on consomme, comprendre la charge, prévoir la croissance (scénarios), fixer des seuils calés sur le lead time — puis ajuster la capacité **dans les deux sens**, car un système fiable au pic et économe au creux est le seul qui satisfait à la fois les utilisateurs et le budget.


---

**Liens :** [[monitoring]] · [[sre-kodecloud]]
