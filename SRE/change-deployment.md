---
tags: [sre, change-management, deployment, canary, feature-flags, kodecloud]
---

# Change & Deployment Management

## 19. Change Management — le changement est le premier ennemi

**Définition rookie :** le change management, c'est **contrôler tout ce qui change** dans le système (déploiements, configs, infra, migrations) pour récolter les bénéfices du changement sans en subir les accidents. La statistique fondatrice : **≈ 70 % des incidents sont causés par un changement** — pas par une panne matérielle, pas par un attaquant, mais par nous-mêmes.

**Analogie :** un bloc opératoire. Le chirurgien ne modifie pas sa salle en cours d'opération sans protocole : checklist avant, procédure pendant, surveillance après. Le change management applique la même rigueur à chaque modification de prod.

### 19.1 Pourquoi le changement casse (les 70 %)

| Cause | Exemple |
|---|---|
| Nouveau code bogué | la feature qui marche en local casse à l'échelle prod |
| Changement de configuration | un flag modifié, un timeout raccourci, un quota réduit |
| Changement d'infrastructure | migration, upgrade de version, changement de capacité |
| Changement de dépendance | une API tierce change son comportement |
| Interaction inattendue | le nouveau code interagit mal avec un vieux composant — testé séparément, jamais ensemble |

- **Point clé :** l'incident « surprise » est presque toujours un change récent qu'on a oublié. D'où la première question du diagnostic (§5.3 ([[incidents]])) : **« qu'est-ce qui a changé dernièrement ? »** — le rollback est le premier réflexe car il annule la cause la plus probable.
- **Corollaire :** si un service casse sans changement → chercher côté dépendances, saturation, environnement (les autres causes, §5.1 ([[incidents]])).

### 19.2 Les pratiques de change management

**1. Changer petit et souvent**
- Des petits changes → diagnostics simples, rollbacks rapides, rayons limités (§17 ([[system-design]])).
- Les gros changements (big bang) sont le pire cas : impossibles à tester à fond, impossibles à dérouler proprement.

**2. Déployer progressivement (canary / gradual rollout)**
```
1% du trafic (10 min) → 10% (1 h) → 50% → 100%
   à chaque palier : golden signals + SLI vérifiés, sinon rollback
```
- Le canary est la **traduction opérationnelle** du blast radius : un bug sur 1 % du trafic est une alerte, pas un incident.

**3. Feature flags — découpler déploiement et activation**
- Le code est déployé **éteint** ; on l'active par paliers (utilisateur, région, %).
- Le kill-switch : désactiver la feature **sans rollback** — la réponse d'urgence la plus rapide.

**4. Vérifier avant et après**
- **Avant** : tests (unitaires, régression, charge), revue, checklist de risque (§14 ([[error-budget]]) : tests même manuels quand le budget brûle).
- **Après** : surveiller les golden signals (§7 ([[monitoring]])) et les SLI pendant la fenêtre de risque post-déploiement ; les sondes synthétiques (§12.2 ([[observability]])) valident le parcours utilisateur.

**5. Traçabilité — tout change est enregistré**
- Quoi, quand, par qui, pourquoi, comment revenir en arrière.
- Sans registre des changements, l'investigation d'incident redémarre de zéro.

**6. Les fenêtres et gels**
- Changer en dehors des heures critiques (pas vendredi 17 h).
- **Freeze** déclenché par l'error budget (§14 ([[error-budget]])) : à budget épuisé, seuls les changes de fiabilité passent.

**7. Tester les rollbacks, pas seulement les déploiements**
- Un rollback jamais répété ne marche pas le jour où il est urgent — c'est un muscle, pas une option.

### 19.3 Le compromis assumé

> Le change management ne vise pas à **empêcher** le changement : sans changement, pas de features, pas de fixes, pas de compétitivité. Il vise à rendre le changement **réversible** (rollback, flags), **graduel** (canary), **traçable** (registre) et **supervisé** (post-déploiement) — pour que le taux de 70 % de casse devienne 70 % d'évolutions sûres.

> **En une ligne :** ~70 % des incidents naissent d'un changement — donc tout changer petit, progressivement, traçablement et réversiblement, avec les yeux sur les golden signals pendant et après.


---

## 20. Stratégies de déploiement — Blue-Green, Canary, Feature Flags

**Définition rookie :** une stratégie de déploiement décide **comment le nouveau code remplace l'ancien** en production. Le choix détermine la vitesse du rollback (§19), la taille du blast radius (§17 ([[system-design]])) et le risque utilisateur.

**Analogie :** trois façons de changer les roues d'un train en marche. **Blue-Green** : construire la gare d'à côté, basculer les rails d'un coup. **Canary** : tester la nouvelle roue sur un seul wagon avant de tout remplacer. **Feature flags** : la roue est déjà posée, mais on décide à distance si le train l'utilise.

### 20.1 Blue-Green — deux environnements, un switch

**Principe :** maintenir **deux environnements identiques** : Blue (production actuelle) et Green (nouvelle version). On déploie sur Green, on le teste, puis on **bascule le trafic d'un coup** (load balancer / DNS) de Blue vers Green.

```
            ┌─ Blue (v1) ── production actuelle ──┐
Traffic ────┤                                     │────► switch d'un coup (LB)
            └─ Green (v2) ── testée à l'identique ┘
```

| ✅ Avantages | ❌ Inconvénients |
|---|---|
| Rollback **instantané** : re-basculer le switch | coûteux : double l'infra pendant le déploiement |
| Test de Green en conditions réelles avant le trafic | DB/migrations partagées : le switch n'est propre que si les données sont compatibles v1↔v2 |
| Downtime quasi nul au switch | bascule à 100 % du trafic d'un coup : un bug sur Green explose à pleine vitesse |
| Environnement de staging gratuit (Blue devient la staging de la prochaine fois) | sessions/états en cours peuvent être perdus au switch |

**Quand l'utiliser :** services avec des environnements clonables et données compatibles, besoin de rollback instantané, déploiements peu fréquents mais massifs.

### 20.2 Canary — mesurer avant l'ampleur

**Principe :** déployer la nouvelle version sur une **petite fraction du trafic** (1 %, 5 %), observer les golden signals (§7 ([[monitoring]])) et les SLI (§11 ([[sli-slo-framework]])), puis augmenter par paliers jusqu'à 100 % — ou rollback.

```
1% (10 min) → 10% (1 h) → 50% → 100%
   à chaque palier : métriques comparées Canary vs Stable
   dégradation détectée → rollback (perte limitée au palier)
```

| ✅ Avantages | ❌ Inconvénients |
|---|---|
| Le bug ne touche qu'une fraction : **blast radius contrôlé** (§17 ([[system-design]])) | exige du monitoring fin + comparaison automatique Canary/Stable |
| Signaux réels de production avant l'ampleur | plus long (paliers successifs) |
| Rollback partiel : retirer le canary, la stable continue | certains bugs n'apparaissent qu'à grande échelle (volume, cache) |

**Quand l'utiliser :** services à fort trafic, changements risqués, quand on a l'observabilité pour comparer. C'est la stratégie **monitoring-first** (lien direct avec §19.2).

### 20.3 Feature Flags — déployer sans exposer

**Principe :** le code de la feature est **déployé dans la production**, mais derrière un interrupteur (flag). Le déploiement (technique) et l'exposition (produit) sont **découplés** : on active par paliers — utilisateurs internes, beta, 1 %, 100 % — ou on désactive à tout moment.

| ✅ Avantages | ❌ Inconvénients |
|---|---|
| **Kill-switch instantané** : désactiver sans redéploiement (la réponse d'urgence la plus rapide, §19.2) | dette de flags : les flags oubliés s'accumulent (à nettoyer) |
| Déploiement découplé de la release (le code en prod ≠ la feature active) | complexité du code (chemins actifs/inactifs, états à tester) |
| Tests en prod réelle, ciblés (interne, beta, %) | état du flag à gérer (config centralisée, expiration) |
| A/B testing possible sur la même base | flag + canary = deux couches à piloter ensemble |

**Quand l'utiliser :** features produit (progressivité, A/B), gros refactors derrière un flag, déploiements fréquents à risque d'exposition.

### 20.4 Choisir et combiner

| Situation | Stratégie |
|---|---|
| Rollback instantané indispensable, infra clonable | **Blue-Green** |
| Fort trafic, observabilité fine, changement risqué | **Canary** |
| Progressivité produit / kill-switch sans redéploiement | **Feature flags** |
| Les trois ne s'excluent pas | canary **sur** l'infra blue-green, feature **derrière** un flag, avec un canary |

### 20.5 Monitoring pendant et après le déploiement

Un déploiement est une **fenêtre de risque** (§19) : le monitoring pendant cette fenêtre est ce qui transforme le déploiement en expérience contrôlée plutôt qu'en pari.

**Pendant le déploiement — quoi regarder :**
- **Golden signals du palier en cours** (§7 ([[monitoring]])) : latence p99, taux d'erreurs, trafic, saturation — comparés à la version stable/à la baseline.
- **Canary vs Stable** : la comparaison côte à côte est le signal décisif — une latence qui monte sur le canary mais pas sur la stable = suspect ; les deux montent = probablement le trafic, pas le déploiement.
- **Sondes synthétiques** (§12.2 ([[observability]])) : le parcours utilisateur critique (login, checkout) passe-t-il sur la nouvelle version ?
- **Business metrics** : conversions, commandes, logins réussis — un bug technique invisible peut apparaître d'abord dans le business.

**Les déclencheurs de rollback (automatisés de préférence) :**
- SLI en dessous de sa cible pendant N minutes sur le palier en cours.
- Taux d'erreur au-dessus du seuil défini **avant** le déploiement (pas improvisé pendant).
- Burn rate rapide (§14 ([[error-budget]])) — le budget brûle à vitesse anormale.
- Sonde synthétique qui échoue sur le nouveau code.

**Après le déploiement — ne pas baisser la garde :**
- Rester en vigilance renforcée pendant la fenêtre de risque (ex. 1-2 h selon le service) : beaucoup de bugs sont lents (cache qui expire, fuite qui s'installe).
- Annoter les dashboards (§15.5 ([[dashboard]])) avec l'heure du déploiement : tout changement de courbe se compare au change.
- Vérifier la fraîcheur des données et les jobs différés (batch, queues) — ils cassent parfois des heures après.

> **En une ligne :** la stratégie (blue-green/canary/flags) définit **comment** exposer le changement ; le monitoring décide **si on continue ou si on revient** — comparaison canary/stable, sondes synthétiques, déclencheurs de rollback définis AVANT, et vigilance prolongée après.

> **En une ligne :** Blue-Green bascule vite (rollback instantané mais à 100 % du trafic), Canary expose petit et mesure (rayon contrôlé mais plus lent), Feature flags découplent déploiement et exposition (kill-switch instantané) — toutes servent le même but : un change qui ne devient jamais un incident à pleine échelle.


---

## 21. Politique de change — l'emploi du temps, les règles et les approbations

**Définition rookie :** une **politique de change** (change policy) est le contrat écrit qui décrit **comment, quand et par qui** les changements se font. Elle répond à 5 questions pour chaque type de change : **quand** (emploi du temps), **selon quelles règles**, **pourquoi** (raison tracée), **qui approuve** (et si une approbation est requise), et **que se passe-t-il si ça casse** (post-mortem requis ?).

**Analogie :** le code de la route. Les horaires (pas de travaux à l'heure de pointe), les règles (sens interdit, limitations), la raison (chaque chantier est justifié), l'approbateur (permis selon le véhicule), et le bilan d'accident (rapport obligatoire). Sans code, chacun roule comme il veut — et on connaît le résultat.

### 21.1 Classification par risque — la matrice de base

Tout change est classé **avant** exécution, selon son risque (impact potentiel × reversibilité) :

| Niveau | Définition | Exemples |
|---|---|---|
| **Low risk** | réversible en un clic, impact utilisateur faible ou nul, pas de données | feature flag off, doc, config non-critique, fix typo dans les logs |
| **Medium risk** | réversible mais touchant des composants sensibles, ou partiellement irréversible | déploiement standard derrière canary, changement de config prod, ajout de capacité |
| **High risk** | difficilement réversible, données critiques, impact utilisateur majeur possible | migration de DB, changement de schéma, modification auth/paiement, changement DNS, resize d'infra |

> **Le classement décide de tout le reste** : horaire, approbation, monitoring, post-mortem. Un change sans niveau de risque n'est pas un change autorisé.

### 21.2 La matrice complète — emploi du temps, règles, approbation

| | **Low risk** | **Medium risk** | **High risk** |
|---|---|---|---|
| **Raison** | tracée dans le registre (une ligne) | tracée + ticket lié | tracée + ticket + plan de retour arrière écrit |
| **Emploi du temps (fenêtre autorisée)** | heures ouvrées, tout au long du jour | heures ouvrées, **jamais** dans les heures de pic métier | fenêtre de maintenance dédiée (ex. mardi 18h–20h), jamais vendredi/week-end |
| **Approbation requise ?** | **non** (auto-service, peer review standard) | **oui** : 1 approbateur — le **lead de l'équipe** (ou un pair senior) | **oui** : 2 approbations — le **lead de l'équipe** + le **sre-on-call / owner du service** ; executive pour les migrations majeures |
| **Méthode de déploiement** | direct (derrière flag si dispo) | **canary** obligatoire + sondes synthétiques | répétition en staging + canary + fenêtre dédiée + personnel dédié à la surveillance |
| **Monitoring post-déploiement** | golden signals regardés (§20.5) | vigilance renforcée 1–2 h | vigilance renforcée 24 h + suivi des jobs différés |
| **Post-mortem requis si incident ?** | non (note dans le registre) | **oui** : post-mortem léger (§5.4 ([[incidents]])) | **oui** : post-mortem complet blameless + action items avec owners |
| **Freeze ?** | passe pendant un freeze | passe **uniquement** avec dérogation du lead | **bloqué** pendant tout freeze |

### 21.3 Les périodes de freeze

**Définition :** un **freeze** (gel) est une période où les changes sont restreints ou interdits, car le coût d'un incident y serait maximal.

**Déclencheurs typiques de freeze :**
- **Error budget épuisé** (§14 ([[error-budget]])) : à 100 % de consommation, les features s'arrêtent — seul le correctif de fiabilité passe (medium/high de fiabilité avec dérogation).
- **Périodes métier critiques** : Black Friday, soldes, clôture comptable, événement majeur.
- **Incident majeur en cours** : pendant un incident, on gèle les changes **sans lien avec la remédiation** (ne pas ajouter de variables pendant le diagnostic).

**Les règles du freeze :**
- **Annoncé à l'avance** (date de début, date de fin, périmètre) — pas de freeze surprise.
- **Une porte de secours** : les correctifs critiques de fiabilité passent avec dérogation explicite de l'approbateur high-risk (sinon un freeze devient un piège lors d'une vraie urgence).
- **Durée bornée** : un freeze permanent n'est plus un freeze, c'est une organisation morte.

### 21.4 Les règles transverses (quel que soit le risque)

1. **Aucun change sans ticket** : raison, périmètre, méthode de rollback — le registre est la mémoire de l'investigation (§19.1 : « qu'est-ce qui a changé ? »).
2. **Approbateur ≠ auteur** : jamais approuver son propre change (sauf low risk en auto-service).
3. **Le niveau de risque est contestable mais pas contournable** : si le change « devait être low », il est reclassé **après** l'incident, pas avant.
4. **Urgences** : un hotfix de production peut passer hors fenêtre avec **rétro-approbation** sous 24 h — l'urgence ne supprime pas la traçabilité, elle accélère seulement l'approbation.

> **En une ligne :** chaque change est classé low/medium/high **avant** — le niveau décide l'horaire, l'approbation (qui, et si elle est requise), la méthode et le post-mortem requis ; le freeze (budget épuisé, pic métier, incident) bloque tout sauf les correctifs de fiabilité avec dérogation.


---

---

## 32. Production readiness — la checklist avant de livrer

**Définition rookie :** la production readiness (dans le release engineering) est l'ensemble de vérifications qui décident si une version **peut partir en prod**. L'idée : ne pas découvrir les problèmes **après** le déploiement quand on peut les découvrir avant — avec une checklist systématique, pas une impression.

**Analogie :** la checklist du pilote avant décollage. Le moteur tourne bien ? Le carburant est suffisant pour la route prévue ? Les instruments marchent ? Et surtout : « si X casse en vol, que fait-on ? ». On ne décolle pas « parce que ça a l'air bon ».

### 32.1 La checklist de production readiness

| Catégorie | Vérifications |
|---|---|
| **Dépendances (§18)** | dépendances montantes/descendantes identifiées ; versions compatibles ; capacité des dépendances suffisante à la nouvelle charge ; fallbacks/circuit breakers en place ; l'API tierce a-t-elle changé ? |
| **Tests de charge (heavy load)** | testé au volume attendu **et au pic** (2-3× nominal) ; latence p99 mesurée sous charge ; capacité de marge (§22.4) ; comportement en saturation observé (dégradation gracieuse, pas crash) ; pas de fuite mémoire/connexions sur la durée |
| **Smoke tests** | le parcours critique passe de bout en bout (login → checkout) ; les sondes synthétiques (§12.2) sont vertes sur la nouvelle version ; les données de test sont identifiables (`qa-`) |
| **Observabilité prête (§12)** | métriques/logs/traces émis et visibles ; alertes/SLO couvrant la nouvelle fonctionnalité ; dashboard mis à jour (§15) |
| **Rollback prêt (§19)** | plan de rollback écrit et **testé** ; feature flag pour couper sans redéploiement ; migration de DB réversible (ou compatible v1/v2) |
| **Docs & personnes** | runbook mis à jour (§24.2) ; l'équipe de garde sait que ça part ; change classé (§21.1) et approuvé |

> **Règle :** la checklist se remplit **avant** le déploiement, pas pendant. Un item non vérifiable (« pas encore testé en charge ») = pas prêt, ou déploiement classé High risk avec dérogation écrite (§21).

### 32.2 Si ça casse — l'évaluation du risque (à faire AVANT)

La question n'est pas seulement « est-ce prêt ? » mais « **si ça échoue, qu'arrive-t-il ?** ». Quatre dimensions à écrire pour chaque version :

**1. What actually breaks — qu'est-ce qui casse réellement ?**
- Le mode de défaillance le plus probable : la feature elle-même seulement ? un parcours partagé (checkout, auth) ? une dépendance (DB saturée) ?
- Le blast radius estimé (§17) : qui d'autre est touché par propagation ?
- « Pire cas réaliste » vs « pire cas absurde » : dimensionner le pire **plausible**.

**2. Fixing time — combien de temps pour réparer ?**
- **Rollback** (minutes) vs **hotfix** (heures) vs **migration inverse** (jours, parfois impossible).
- Qui est capable de corriger, et est-il disponible (on-call, §24.1) ?
- Le lead time conditionne le risque : un déploiement réversible en 2 min et un irréversible n'ont pas la même autorisation de partir.

**3. User impact — quel impact pour les utilisateurs ?**
- Qui est touché, combien (1 % canary ? 100 % ?), et **comment** (indisponible total, dégradé, lent, données périmées) ?
- Mitigations possibles côté utilisateur (contournement ? feature flag off ? page d'attente ?).
- L'impact se mesure en termes **symptômes** (§6) : ce que l'utilisateur vit, pas la métrique interne.

**4. Business impact — quel impact pour le business ?**
- Revenus perdus par minute d'indisponibilité (les parcours qui font de l'argent d'abord, §12.2).
- SLA violé → crédits/pénalités (§1) ; error budget brûlé (§14) → ships ralentis ensuite.
- Réputation/confiance (incident visible publiquement, support saturé).

### 32.3 La grille de décision

| Réponse | Verdict |
|---|---|
| Breakage limité, rollback en minutes, impact utilisateur faible | déploiement standard (canary, §20) |
| Breakage possible sur un parcours critique, fix en heures | **High risk** : fenêtre dédiée, supervision, approbation double (§21) |
| Breakage irréversible ou données en danger | redécrire le déploiement (staging, migration progressive) — ne pas partir « en espérant » |
| Impact business majeur + timing de pic (soldes…) | reporter ou feature flag (déployer sans exposer, §20.3) |

> **En une ligne :** la production readiness vérifie **avant** de décoller — dépendances, charge, smoke tests, rollback, observabilité — et évalue le scénario d'échec sur 4 axes (ce qui casse, le temps de fix, l'impact utilisateur, l'impact business) : c'est cette grille, pas l'optimisme, qui décide du go/no-go.

---

---

## 33. Config management — la config voyage par le pipeline de déploiement

**Définition rookie :** le config management, c'est faire voyager la **configuration** (flags, variables, paramètres, secrets) à travers les environnements **de manière validée, versionnée et reproductible** — exactement comme le code. La config ne se « change pas en prod à la main » : elle suit le **pipeline** (dev → image → staging → prod), chaque étape servant de filtre.

**Analogie :** le circuit d'approbation d'un médicament. La **formule** est validée (config validée), testée au **laboratoire** (dev), produite en **lot scellé** (image conteneur), testée sur un **groupe pilote** (staging), puis mise sur le **marché** (prod) — avec le même lot, pas une nouvelle fabrication. Personne ne modifie la pilule en pharmacie.

### 33.1 Le pipeline de la config (les 5 étapes)

**1. Config validée (config as code)**

- La configuration vit dans le **repo**, versionnée comme le code (Git) — chaque changement est **reviewé**.
- **Validation automatique** au commit : schéma (clés requises, types, plages de valeurs), linter de config, détection de valeurs interdites en prod (debug mode, verbose).
- **Secrets exclus du repo** : injectés au déploiement depuis un coffre (Vault, secrets manager) — jamais en clair dans l'image ou le repo.
- Un changement de config = un change comme les autres : raison tracée, classification de risque (§21.1).

**2. Build & test dans l'environnement de dev**

- La config proposée est **appliquée en dev** et le service tourne **avec** : tests automatisés contre cette config (la config fautive casse ici, pas en prod).
- Tests qui attrapent les erreurs de config : le service démarre-t-il ? les fonctionnalités derrière les flags marchent-elles ? les timeouts/pools sont-ils cohérents avec les tests de charge ?

**3. Build de l'image conteneur (artefact immuable)**

- Le code + la config de base sont **emballés une seule fois** dans une image conteneur, avec son **digest** (empreinte) enregistré.
- **Principe de l'artefact unique** : l'image déployée en prod est **la même** que celle testée en staging (promotion, pas rebuild). Rebuild pour la prod = re-tester à zéro = réintroduire le risque.
- Les différences par environnement (URLs, replicas, secrets) sont **injectées au déploiement** — pas recompilées dans l'image.

**4. Déployer en staging (miroir de prod)**

- Staging = environnement **aussi proche de prod que possible** (même version, même structure de config, données de test réalistes).
- Tests d'intégration + smoke tests (§32.1) + validation des sondes synthétiques **sur cette config exacte**.
- Le change est prêt : registre du change (§19.2), rollback écrit.

**5. Déployer en prod (promotion contrôlée)**

- **Le même artefact** (même digest) + la config prod injectée, validée au step 1.
- Déploiement progressif : canary / feature flags (§20), monitoring pendant et après (§20.5), déclencheurs de rollback prêts.
- Rollback = **l'image précédente + sa config précédente** — reproductible car tout est versionné.

### 33.2 Les règles transverses

| Règle | Pourquoi |
|---|---|
| **Config as code, review comme le code** | les changements de config sont une grosse part des incidents liés aux changes (§19.1) — la review les attrape |
| **Un artefact, promu (pas reconstruit)** | ce qui est testé est ce qui tourne — sinon le staging ne prouve rien |
| **Secrets hors image/repo** | une fuite de repo ne doit jamais être une fuite de secrets |
| **Validation à chaque étape** (schema en CI, smoke en staging) | chaque étape est un filtre ; l'erreur attrapée en dev coûte des minutes, en prod des heures |
| **Drift interdit (et détecté)** | comparer régulièrement la config **réelle en prod** à la config **attendue du repo** — la dérive (« changé à la main pour débloquer ») est l'ennemi silencieux ; toute dérive est rapatriée dans le repo ou rollbackée |
| **Config de prod = change classé** | un flag en prod suit la matrice low/medium/high (§21) |

### 33.3 Le flux complet

```
config as code (repo, review, schema, secrets au coffre)
      │
      ▼
dev : build + tests automatisés AVEC cette config
      │
      ▼
image conteneur immuable (digest enregistré)
      │
      ▼
staging : mêmes artefacts, tests intégration + smoke + sondes
      │
      ▼
prod : même image + config prod injectée → canary/flags → monitoring → OK
   (rollback = image N-1 + config N-1)
```

> **En une ligne :** la config suit le même chemin que le code — validée au repo, testée en dev, scellée dans une image immuable, vérifiée en staging, promue en prod — chaque étape un filtre, jamais de modification à la main en prod, et le rollback reproductible car tout est versionné.

---

---

## 34. CI/CD pipeline — l'usine qui fabrique et livre

**Définition rookie :** le **CI/CD pipeline** est la chaîne automatisée qui transforme un commit en version déployée : **CI** (Continuous Integration) fabrique et vérifie l'artefact, **CD** (Continuous Delivery/Deployment) le fait voyager vers les environnements. C'est la machine qui industrialise tout ce qu'on a vu : config validée (§33), tests (§32), déploiements progressifs (§20).

**Analogie :** une chaîne de montage automobile. Chaque voiture passe les **postes dans l'ordre** (soudure = build, contrôle qualité = tests, route d'essai = staging, livraison = prod) — avec des **portiques de validation** : une pièce qui échoue un contrôle **ne passe pas au poste suivant**. Et la chaîne est identique pour chaque voiture : pas de fabrication à la main pour la dernière.

### 34.1 CI — Continuous Integration (fabriquer le bon artefact)

Déclenché **à chaque commit/PR** :

| Étape | Contenu | Échec = |
|---|---|---|
| **Lint / syntax** | style, format, analyse statique | feedback en minutes |
| **Build** | compile, construit l'**artefact immuable** (image + digest, §33.1) | le build est cassé |
| **Tests unitaires** | logique métier, rapides (< minutes) | la logique est cassée |
| **Tests d'intégration** | le service avec ses dépendances (DB de test, mocks) | les interfaces sont cassées |
| **Validation config/sécurité** | schema de config (§33.1), scan des dépendances, secrets exposés ? | config ou sécurité fautive |
| **Artefact versionné** | image poussée au registre avec digest + tags | — |

- **Principe : intégrer souvent** : de petits commits fusionnés souvent = des conflits et des casses petits et localisés. Attendre des semaines = big bang (§19.2 l'interdit).
- **Le CI produit UN artefact** : c'est lui qui voyagera jusqu'à prod — il n'est plus jamais reconstruit.

### 34.2 CD — Continuous Delivery/Deployment (livrer en sécurité)

**Delivery** = artefact toujours **prêt à déployer** (déploiement sur décision humaine) ; **Deployment** = déploiement automatique jusqu'en prod. La différence tient au dernier bouton.

```
CI vert (artefact + digest)
   │
   ▼
CD : deploy en dev automatique ──► tests auto (smoke)
   │
   ▼
deploy en staging ──► tests intégration + sondes synthétiques + validation
   │                        ▲ gate : tout doit être vert
   ▼
deploy prod (canary / flags, §20) ──► monitoring (§20.5)
   │                                     ▲ gate : golden signals + SLI stables
   └── échec → rollback automatique / feature flag off
```

- **Gates (portiques)** : chaque transition exige des critères verts **écrits d'avance** (tests, sondes, SLI) — c'est la pipeline qui bloque, pas la personne.
- **Promotion, pas reconstruction** : le même digest traverse tous les environnements (§33.2).
- **Rollback automatisé** : si les SLI cassent pendant le déploiement, la pipeline (ou l'on-call via playbook) revient en arrière — le rollback testé (§19.2) devient une étape de pipeline, pas une procédure d'urgence.

### 34.3 Les principes d'une bonne pipeline

| Principe | En pratique |
|---|---|
| **Rapide** | feedback du CI en < 10-15 min : une pipeline lente fait attendre les devs → commits entassés → big bang |
| **Déterministe** | même commit = même artefact (versions épinglées, builds reproductibles) |
| **Pipeline as code** | la pipeline elle-même est versionnée et reviewée (comme la config, §33) |
| **Fail fast** | les étapes les plus rapides et les plus fréquentes d'abord (lint → unit → integration) |
| **Chaque étape est un filtre** | l'erreur coûte des minutes en CI, des heures en staging, des incidents en prod |
| **Parallélisation** | les tests indépendants tournent en parallèle pour tenir le temps cible |
| **Le dernier kilomètre est le plus contrôlé** | déploiement progressif + monitoring + rollback auto — là où le blast radius est réel (§17) |

### 34.4 Le lien avec tout le reste

- **Config (§33)** : la pipeline valide la config au commit, l'injecte par environnement, empêche le drift.
- **Change management (§19, §21)** : la pipeline **exécute** la politique — canary obligatoire, freeze vérifié, registre auto-rempli (quoi, quand, qui).
- **Observabilité (§12, §15)** : les sondes et SLI alimentent les **gates** CD et le monitoring post-déploiement.
- **Error budget (§14)** : la pipeline peut refuser les déploiements quand le budget est épuisé (freeze automatisé).

> **En une ligne :** le CI fabrique un artefact immuable et vérifié à chaque commit, le CD le promeut d'environnement en environnement via des **gates écrites d'avance** — tests, sondes, SLI — jusqu'à un déploiement progressif avec rollback automatique : la machine qui rend le changement (70 % des incidents, §19) systématique, contrôlé et réversible.

---

**Liens :** [[system-design]] · [[error-budget]] · [[monitoring]] · [[incidents]]
