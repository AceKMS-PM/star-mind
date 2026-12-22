---
tags: [sre, dashboard, slo, monitoring, kodecloud]
---

# Dashboard SLO/SLI — la fiabilité visible

## 15. Designer un dashboard SLO/SLI — la fiabilité visible d'un coup d'œil

**Définition rookie :** un dashboard SLO n'est pas un empilement de graphiques : c'est un **outil de décision**. Son unique but : répondre en **moins de 5 secondes** aux questions « le service respecte-t-il ses SLO ? » et « combien de marge reste-t-il ? ». Tout ce qui ne sert pas cette question sort du dashboard.

**Analogie :** le tableau de bord d'une voiture conçu pour un pilote de course : les infos **vitales** (vitesse, carburant, température) grandes et en haut au centre, le reste discret. On ne met pas la radio au centre et la jauge de carburant dans un sous-menu.

### 15.1 Principe n°1 — partir de l'expérience utilisateur

- Le dashboard reflète la **vue utilisateur** (comme les SLI, §11 ([[sli-slo-framework]])) : en haut ce que l'utilisateur vit (dispo, latence, erreurs), en bas ce qui explique (CPU, queues, ressources).
- **Symptômes avant causes** : le dashboard se lit comme un diagnostic — d'abord « est-ce que ça souffre ? », ensuite « pourquoi ? ».
- Cohérent avec les SLI choisis : chaque SLI a **son** widget de statut (pas de métrique orpheline, pas de SLI invisible).

### 15.2 Hiérarchie visuelle — les key components en haut

L'œil lit de haut en bas et du centre vers les bords : **l'information la plus décisionnelle en haut**.

```
┌────────────────────────────────────────────────────────────┐
│  NIVEAU 1 (haut) : santé globale                           │
│  SLO compliance (✓/✗/⚠) · disponibilité 99.96% · budget    │
│  → « tout va bien ? » en 5 secondes                        │
├────────────────────────────────────────────────────────────┤
│  NIVEAU 2 : les SLI qui portent les SLO                    │
│  success rate journalier · latence p99 · taux d'erreur     │
│  → « quelle est la tendance ? »                            │
├────────────────────────────────────────────────────────────┤
│  NIVEAU 3 : error budget (consommation + projection)       │
│  → « combien de marge, et pour combien de temps ? »        │
├────────────────────────────────────────────────────────────┤
│  NIVEAU 4 (bas) : contexte et causes                       │
│  trafic, saturation, déploiements récents, liens runbooks  │
│  → « si je creuse, où regarder ? »                         │
└────────────────────────────────────────────────────────────┘
```

**Les blocs du niveau 1 (incontournables) :**
- **SLO compliance status** : pour chaque SLO, respecté (vert) / en risque (orange) / violé (rouge) sur la fenêtre glissante (ex. 28 jours) — un seul chiffre + un badge par SLO.
- **SLI en un chiffre** : la valeur actuelle du SLI avec la cible en référence (ex. `99.96 % ≥ 99.9 % ✓`).
- **Success rate journalier (aujourd'hui)** : le jour courant en lecture directe — c'est la question la plus fréquente (« ça va aujourd'hui ? »).

### 15.3 Color strategy — la couleur qui porte du sens

| Couleur | Signification | Règle |
|---|---|---|
| **Vert** | conforme / sain | ne pas abuser : un dashboard tout vert en permanence **endort** |
| **Orange/jaune** | en tension (budget qui brûle vite, SLO à risque) | attire l'œil sans paniquer |
| **Rouge** | violé / utilisateur impacté | **réservé** : si tout est rouge, tout est ignoré |
| **Gris/neutral** | métrique sans seuil, contexte | le fond de la scène, jamais une alerte |

- **Sémantique cohérente** : une couleur = une signification, partout et sur tous les dashboards (rouge = « utilisateur impacté », jamais « CPU à 80 % »).
- **Seuils basés sur les SLO/budget** : le passage au rouge est calculé (burn rate, §14 ([[error-budget]])), pas un seuil arbitraire de CPU.
- **Accessibilité** : penser daltonisme — doubler la couleur d'une **forme/texte** (✓/⚠/✗, icône, gras).
- **Fond sombre pour l'on-call** : moins de fatigue de nuit, le rouge y ressort mieux.

### 15.4 Error budget visualization — la pièce maîtresse

Le budget est le **pilot** (§14 ([[error-budget]])) : sa visualisation doit répondre à 3 questions :

1. **Total / restant** : jauge horizontale ou sparkline — combien reste-t-il sur la fenêtre (ex. 62 % restant sur 28 jours) ? Avec le **pace** (où on devrait être à la date du jour si on consommait uniformément) : au-dessus du pace = en avance de consommation.
2. **Rate of consumption (burn rate)** : à quelle vitesse le budget brûle **maintenant** (par heure/jour) — c'est ce qui déclenche les burn alerts. Un burn rapide sur un petit incident peut serrer plus qu'un lent sur des jours.
3. **Projection** : « à ce rythme, le budget sera épuisé dans X jours » — la ligne projetée versus la ligne « budget intact ». C'est la courbe qui permet de **prévoir le freeze** avant qu'il tombe.

```
Budget restant: ████████░░░░░░░░░░░░ 62%   (pace: 68% → consomme plus vite que prévu)
Burn rate:      1.4× (rapide)
Projection:     épuisé dans ~9 jours à ce rythme (fenêtre: 28j)
```

### 15.5 Contextual information — le dashboard qui parle

- **Labels sur chaque widget** : service, environnement (prod/staging), fenêtre de conformité (28j), dernier calcul — sans labels, un chiffre vert ne veut rien dire.
- **Liens vers les procedures** : chaque bloc de statut a son lien vers le **runbook** (« SLO violé → que faire ») — un dashboard qui ne mène pas à l'action est une décoration.
- **Highlight (mise en évidence)** : marquer ce qui sort du normal — annotations de déploiements sur les courbes (le p99 a grimpé à 14 h → déploiement de 14 h : visible), bandeaux pour les incidents en cours, flèches de tendance (↗ dégradation).
- **Contexte temporel** : comparer à la semaine précédente / même heure hier — un pic de lundi 9 h peut être normal, un pic de dimanche 3 h non.
- **Fraîcheur des données** : afficher l'âge de la dernière donnée (« il y a 2 min ») — un dashboard en retard fait croire à une panne ou masque une vraie.

### 15.6 Checklist du dashboard SLO

1. Santé globale + SLO compliance **en haut** (5 secondes pour comprendre).
2. SLI + success rate du jour lisibles directement.
3. Error budget : total, burn rate, **projection**.
4. Couleurs sémantiques, réservées, accessibles (formes + textes).
5. Causes et détails en bas, symptômes en haut.
6. Labels, liens runbooks, annotations de déploiements.
7. Fraîcheur des données affichée.

> **En une ligne :** en haut ce que vit l'utilisateur et si les SLO tiennent, au milieu la marge (budget, burn, projection), en bas les causes — chaque couleur porte une décision, chaque widget mène à une action.


---

**Liens :** [[monitoring]] · [[error-budget]] · [[01-metriques-golden-signals|Grafana + Prometheus §1]]
