---
tags: [sre, error-budget, slo, kodecloud]
---

# Error Budget — la marge d'erreur et ses politiques

### 100 % d'uptime est impossible — gérer le risque

**Objectif : managing risk under error budget.** Viser 100 % est contre-productif :
- Coût prohibitif (redondance extrême, over-provisioning).
- Bloque toute évolution (plus de déploiements = plus de features).
- Impossible en pratique (maintenance, pannes matérielles, dépendances externes).

**L'error budget est le levier de décision :**

| Situation | Politique |
|-----------|-----------|
| Error budget **disponible** | on peut **ship** des features et faire des **changes** (déploiements, migrations, expériences) |
| Error budget **épuisé** | **freeze** : focus sur la **stabilité** — plus de ships, uniquement des correctifs de fiabilité |

> **Trade-off fondamental du SRE :** vitesse d'innovation vs stabilité. L'error budget arbitre objectivement : tant qu'on a de la marge, on innove ; quand la marge est nulle, on stabilise. Ce n'est pas une guerre dev vs ops, c'est une décision **data-driven**.


---

## 14. Error Budget Policies — les seuils de consommation et les actions

**Définition rookie :** une **error budget policy** définit **ce qu'on fait** quand l'error budget se consomme. Le budget sans politique n'est qu'un graphique : les seuils transforment la mesure en **décisions actionnables** (ralentir, investiguer, geler).

**Analogie :** le réservoir de carburant d'un avion. À 50 % restant, on ajuste le plan de vol ; à 25 %, on cherche à atterrir ; à 0 %, on ne décolle plus tant qu'on n'a pas fait le plein. Personne n'attend la panne sèche pour réagir.

### 14.1 Les seuils de consommation (progression typique)

Le budget se consomme de 0 % (intact) à 100 % (épuisé). À chaque palier, une action correspondante :

| Consommation | État | Action |
|---|---|---|
| **0–50 %** | confortable | activité normale : ships, features, changes autorisés |
| **50 %** | premier signal d'alerte | **switcher progressivement** : réduire les updates et le feature development, prioriser la **reliability** ; examiner d'où vient la consommation |
| **50–75 %** | tension | continuer à ralentir les features ; **ajouter des tests** (automatisés, et même **manuellement** si besoin de vitesse) et **investiguer** les causes de consommation |
| **75 %** | danger | **minimiser les dégâts au maximum** : investigation approfondie, quasiment plus de ships, focus total sur ce qui brûle le budget |
| **75–100 %** | critique | geler les improvements majoritairement, stabiliser, investiguer en profondeur |
| **100 % (épuisé)** | budget épuisé | **full stop sur les improvements** : se concentrer exclusivement sur **maintenance et reliability** ; les features ne reprennent que quand le budget se reconstitue (fenêtre suivante ou actions correctives) |

```
0% ──────── 50% ─────────────── 75% ────────── 100% (épuisé)
 normal      switch vers         minimiser les    maintenance +
 ships/features  reliability     dégâts +         reliability uniquement
             + tests +           investiguer      fin des improvements
             investigate         en profondeur    (jusqu'à récupération)
```

### 14.2 Les actions détaillées par palier

**À 50 % de consommation :**
- **Switcher progressivement** : la priorité de l'équipe glisse de « ship des features » vers « réduire la consommation ».
- Réduire le **volume de updates** et le **feature development** : pas un gel brutal, une décélération contrôlée.
- Regarder **où** le budget brûle (quel SLI, quelle cause) — c'est déjà de l'investigation légère.

**Exemple concret — service de traitement de commandes (order processing) :**
1. **Investiguer les métriques de performance** : DB et worker queues (latence des requêtes, profondeur de queue, temps de traitement des workers).
2. **Renforcer le monitoring du pipeline de traitement** (order processing pipeline) : couvrir les étapes où la consommation se cache.
3. **Alerter le leadership engineering** des problèmes potentiels — la décision budgétaire devient visible au-dessus de l'équipe, avant que les paliers critiques n'arrivent.

**Entre 50 % et 75 % :**
- **Ajouter des tests** : automatisés (régression, charge, canary) et **même manuels** — quand il faut couvrir vite un parcours critique, un test manuel documenté vaut mieux que rien. L'objectif : empêcher les changements de brûler encore le budget.
- **Investiguer** : analyser les sources de consommation (bugs, alertes récurrentes, changes risqués, toil) et engager les corrections les moins coûteuses.
- Les features ralentissent encore davantage (freeze partiel sur le non-critique).

**À 75 % :**
- **Minimiser les dégâts au maximum** : quasi-stop des changes risqués ; **investigation approfondie** (cause racine de la consommation chronique).
- Seuls les changes qui réduisent la consommation passent (fix de fiabilité).

**Exemple concret — order processing à 75 % :**
1. **Déployer uniquement les updates critiques** liés au traitement des commandes (rien de cosmétique, rien de risqué).
2. **Ajouter une étape de vérification manuelle** à tous les déploiements — le coût du contrôle devient acceptable face au risque.
3. **Augmenter la capacité des workers** de traitement des commandes (scale-out) — absorber la demande qui brûle le budget.

**À 75–100 % :**
- Entre ces deux paliers, la logique se durcit : **stabilisation continue**, ajout de garde-fous, investigation qui doit aboutir à des actions concrètes.

**À 100 % (budget épuisé) :**
- **Fin ou réduction majoritaire des improvements** : plus de feature development tant que le budget n'est pas reconstitué.
- **100 % focus maintenance et reliability** : fixes, dette technique qui brûle le budget, réduction du toil, durcissement.
- Le déblocage : soit la fenêtre glissante se referme (le budget se reconstitue naturellement avec le temps), soit des **actions correctives** réduisent le burn. Dans les deux cas, la reprise des features est **conditionnée par la donnée**, pas par une négociation.

**Exemple concret — order processing à 100 % :**
1. **Freeze total des changements** sur le système de traitement des commandes.
2. **Déclencher le processus de réponse à incident** (incident response, voir §5.3 ([[incidents]])) — un budget épuisé est traité comme un incident de fiabilité.
3. **Basculer sur un flux de traitement simplifié** (simplified order processing flow) — mode dégradé assumé mais fiable : moins de features, plus de fiabilité.
4. **Reprise conditionnée à une approbation executive** — normal operations nécessitent une décision au niveau direction, pas une simple négociation d'équipe.

### 14.3 Pourquoi ces paliers fonctionnent

- **Progressif, pas binaire** : on ne passe pas du « tout ship » au « gel total » d'un coup — chaque palier a une action proportionnée, ce qui rend la politique **acceptable** par les équipes produit.
- **Data-driven** : personne ne décide « au feeling » ; c'est le niveau de consommation qui déclenche, pas un conflit dev/ops.
- **Symétrique** : quand le budget est **sain**, on ship sans culpabilité ; la fiabilité et la vitesse coexistent au lieu de se disputer.
- **Prévisible** : tout le monde connaît les règles avant l'incident — moins de friction quand le palier change.

> **En une ligne :** 50 % = on ralentit et on penche vers la reliability, 50–75 % = tests (même manuels) + investigation, 75 % = minimiser les dégâts, 100 % = fin des improvements, 100 % maintenance/reliability jusqu'à récupération du budget.


---

**Liens :** [[sli-slo-framework]] · [[change-deployment]] · [[monitoring]]
