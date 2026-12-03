---
tags: [sre, design, simplicity, blast-radius, reliability, kodecloud]
---

# System Design SRE — simplicité, blast radius, dépendances

## 8. Simplicity — la simplicité vue de l'utilisateur

**Définition rookie :** la simplicité n'est pas une préférence esthétique : c'est un **facteur de fiabilité**. Un système simple a moins de composants qui peuvent casser, des comportements plus prévisibles, et des incidents plus rapides à diagnostiquer. Mais la simplicité qui compte est celle **vue de l'utilisateur**, pas celle vue du code.

### Deux points de vue différents (et souvent opposés)

| | Simple pour le **développeur** | Simple pour l'**utilisateur** |
|---|-------------------------------|-------------------------------|
| Signifie | peu de code, peu d'abstractions, facile à maintenir | peu d'options, comportement prévisible, facile à comprendre et utiliser |
| Risque | sur-ingénierie interne cachée à l'utilisateur | complexité déplacée vers l'UX (options, configs, modes) |
| Exemple | 1 service monolithique | « cliquer = ça marche », un seul chemin logique |

> **Règle :** la complexité ne disparaît jamais — elle se **déplace**. Le but est qu'elle soit portée par le système (dans le code, testé, automatisé), pas par l'utilisateur (qui doit la subir).

### Simplicité côté produit (l'utilisateur)

- **Un seul chemin par tâche** : pas de 3 façons de faire la même chose.
- **Défauts sains** : la config par défaut doit être la bonne pour 90 % des cas.
- **Comportement prévisible** : la même action donne le même résultat, y compris en cas d'erreur (messages clairs, action suggérée).
- **Minimiser les choix** : chaque option ajoutée est une chance de se tromper (et un ticket support).

### Simplicité côté système (le SRE)

- **Moins de moving parts** = moins de pannes, moins de dépendances, moins de modes de défaillance.
- **Boring is good** : préférer la technologie boring, éprouvée, bien comprise par l'équipe, à la techno brillante mal maîtrisée.
- **Complexité justifiée** : chaque composant supplémentaire doit **payer sa place** (valeur apportée > coût de maintenance + risque de panne).
- **Supprimer, pas seulement ajouter** : le nettoyage (code mort, features inutilisées, flags) fait partie de la fiabilité — une "feature" jamais utilisée est une surface de panne sans valeur.

> **« In SRE, complexity is a threat. »** Le livre *Google SRE* (Building for Success / Simplicity) l'énonce clairement : le design d'un système consiste à **ajouter uniquement ce qui est réellement nécessaire** — et à **éliminer le reste**. La complexité n'est pas un malheur accidentel : elle est **ajoutée** par des décisions (une techno à la mode, un « on ne sait jamais », un cas marginal qui arrive une fois par an) — et chaque addition devient une dette permanente. Un système est le **résultat des choses qu'on a refusées** autant que de celles qu'on a construites.

**L'ordre de résolution (avant d'ajouter quoi que ce soit) :**
1. **D'abord : supprimer le problème** — si le besoin disparaît (feature retirée, cas marginal refusé, processus simplifié), c'est zéro complexité ajoutée : la meilleure solution.
2. **Ensuite : utiliser une solution existante** — un outil/standard déjà éprouvé et maîtrisé, plutôt que de construire : moins de moving parts, bugs connus, support.
3. **Enfin : ajouter de la complexité uniquement si valeur ajoutée ET nécessaire** — construire du sur-mesure seulement quand l'existant ne couvre pas le besoin réel, et que le gain pèse plus que le coût (maintenance, modes de défaillance).

**Tests de sensibilité — « est-ce trop complexe ? »**
- **Test de l'explication** : peut-on l'expliquer simplement à un collègue en 2 minutes ? Si c'est **difficile à expliquer** (schémas compliqués, « c'est subtil », exceptions partout), c'est un signal fort de complexité — et un collègue ne pourra pas le dépanner sous pression.
- **Test du changement** : les évolutions nécessitent-elles des **major changes et updates, sensibles, avec effets secondaires** ? Si chaque modification exige des grues (déploiements risqués, dépendances qui se déclenchent en cascade, effets de bord imprévus), le système est **trop couplé et trop fragile** pour évoluer à la vitesse de l'équipe.

> **Trois questions avant d'ajouter** (l'esprit du livre) : 1) ce besoin est-il **réel** (arrive-t-il vraiment, et est-il acceptable de le servir autrement ?) ; 2) peut-on **supprimer** quelque chose d'existant à la place ; 3) ce que ça ajoute en fiabilité/robustesse pèse-t-il plus que ce qu'il ajoute en complexité ? Si une réponse est non → on n'ajoute pas.

> **En une ligne :** résoudre = supprimer le problème, sinon réutiliser l'existant, sinon construire — et ne jamais ajouter de complexité sans valeur ajoutée réelle ni nécessité.

### Le lien avec la fiabilité

```
Complexité ↑  →  modes de défaillance ↑  →  diagnostics lents  →  MTTR ↑  →  fiabilité ↓
Simplicité ↑  →  compréhension rapide   →  changements sûrs   →  déploiements moins risqués → fiabilité ↑
```

> **En une ligne :** la simplicité est une décision de conception qui **porte la complexité là où elle coûte le moins cher** — dans le système, pas dans l'utilisateur. C'est un investissement direct dans la fiabilité (moins de pannes) et dans l'expérience (moins de confusion).


---

## 17. Blast Radius — limiter la portée des dégâts

**Définition rookie :** le **blast radius** (rayon d'explosion) est l'**étendue des dégâts** qu'une défaillance peut causer : quand un composant tombe, **combien d'autres tombent avec lui ? Combien d'utilisateurs sont impactés ?** La question centrale du design de fiabilité n'est pas « est-ce que ça peut casser ? » (oui, tout casse) mais « **quand ça casse, quelle est la taille du trou ?** ».

**Analogie :** la cloison anti-incendie d'un immeuble. L'incendie se déclare toujours quelque part — ce qui compte, c'est s'il reste dans un appartement ou s'il ravage tout l'étage. Le blast radius est la zone qu'un incendie peut parcourir ; le design SRE construit les cloisons.

### 17.1 Pourquoi ça explose (les bombes à retardement)

- **Couplage fort** : un service qui appelle un service qui appelle un service → la panne remonte la chaîne (§5.1 ([[incidents]]), erreurs en cascade).
- **Ressources partagées** : une base commune, une file unique, un pool de connexions partagé → un consommateur toxique affame les autres.
- **Absence de garde-fous** : pas de timeout (les threads s'accumulent), pas de retry budget (les retries amplifient), pas de circuit breaker (on appelle en boucle un service mort).
- **Déploiements globaux** : un déploiement qui touche 100 % du trafic immédiatement = un bug de rayon planétaire.

### 17.2 Les 4 facteurs qui dimensionnent le rayon

Le blast radius d'un composant n'est pas une fatalité : il est **déterminé par 4 facteurs** mesurables — et chacun se pilote.

| Facteur | Définition | Pourquoi ça agrandit le rayon | Levier de réduction |
|---|---|---|---|
| **1. Dépendance de services** | le **nombre de services qui en dépendent** | plus des services en dépendent, plus chacun devient un point de propagation : tomber emmène tout le monde avec soi | réduire et isoler les dépendances ; pas de hub unique ; circuit breakers chez les appelants |
| **2. Criticité** | son **niveau d'importance dans le service** | un composant critique (paiement, auth) convertit une panne technique en **perte réelle** — le rayon se mesure en impact métier, pas seulement en services touchés | classifier par tiers (§13 ([[sli-slo-framework]])), dégradation gracieuse sur les parcours critiques |
| **3. Volume de trafic** | le **volume d'utilisateurs qui l'utilisent au quotidien** (on a daily basis) | le même bug sur un service à 10 utilisateurs ou à 100 000 par jour n'a pas le même rayon : l'usage quotidien **amplifie** la portée (et la saturation en cascade) | load shedding, quotas, rate limiting ; canary pour mesurer avant l'ampleur |
| **4. Recovery time** | le **temps nécessaire pour répondre et corriger la failure** | le rayon s'élargit **pendant la durée de l'incident** : queues qui se remplissent, caches qui expirent — plus la correction est longue, plus le cercle s'agrandit | runbooks (§5.4 ([[incidents]])), rollback rapide, redondance, répétition des procédures |

> **À retenir :** dépendance = **combien de services dépendent de moi**, criticité = **quelle est mon importance dans le service**, trafic = **combien d'utilisateurs m'utilisent chaque jour**, recovery = **combien de temps pour corriger ma failure**. Un composant peu dépendu, peu critique, peu utilisé quotidiennement et vite corrigé a un rayon minuscule — même s'il tombe souvent.

### 17.3 Les techniques pour le réduire

| Technique | Principe | Effet sur le rayon |
|---|---|---|
| **Isolation / cloisons (bulkheads)** | cloisonner les ressources par service/tenant (pools séparés, partitions) | une surcharge reste dans sa cloison |
| **Circuit breaker** | couper les appels vers un service défaillant (après N échecs) | évite la propagation par les appels |
| **Timeouts + budget de retry** | ne jamais bloquer indéfiniment, limiter les répétitions | empêche l'accumulation de threads et l'amplification |
| **Cell-based architecture** | découper les utilisateurs en « cellules » indépendantes (cellule A, B, C…) | une cellule brûlée n'impacte qu'une fraction des utilisateurs |
| **Sharding / cloisonnement de données** | partitionner les données (par région, tenant) | une base corrompue ne touche qu'un shard |
| **Canary / gradual rollout** | déployer à 1 %, puis 10 %… | un bug n'explose pas à 100 % du trafic |
| **Feature flags** | activer/désactiver une fonctionnalité sans déploiement | rollback instantané, rayon inversé en un clic |
| **Load shedding / quotas** | refuser/rejeter les requêtes au-delà de la capacité | protège le cœur au prix de la périphérie |
| **Dégradation gracieuse** | répondre avec moins (cache, fallback) plutôt que rien | l'expérience se dégrade par paliers, pas en coupure totale |

### 17.4 Le design minimal (ce qu'on en retient)

1. **Assumer la panne** : tout composant casse — concevoir pour contenir, pas pour « ne jamais tomber ».
2. **Isoler les ressources** : pas de pool partagé unique entre services de criticités différentes.
3. **Défaillir vite et petit** : timeout court + circuit breaker plutôt que lenteur qui s'accumule.
4. **Segmenter les utilisateurs** : cellules/shards → le pire scénario est calculable (1/n des utilisateurs).
5. **Reverser lentement** : canary + feature flags pour que le rayon d'un bug soit limité dès la mise en prod.

> **Lien avec la simplicité (§8) :** chaque composant supprimé ou couplage cassé réduit mécaniquement le blast radius — la simplicité est la première cloison anti-incendie.

> **En une ligne :** tout casse, mais un bon design décide **où et combien** : cloisons, timeouts, canary, cellules — pour qu'un incident reste une note de bas de page et non le titre du journal.


---

## 18. Dependency Management — circuit breaker, fallback, bulkhead

**Définition rookie :** tout service dépend d'autres services (DB, API, cache). La **gestion des dépendances** consiste à s'assurer que la panne d'une dépendance ne coule pas le service qui l'appelle. Trois patterns forment la boîte à outils de base : **circuit breaker** (couper), **fallback/graceful degradation** (répondre moins), **bulkhead** (isoler).

**Analogie :** les installations électriques d'une maison. Le **disjoncteur** coupe quand ça surcharge (circuit breaker). La **lampe de poche** prend le relais quand le courant saute (fallback). Les **circuits séparés** par pièce font que la cuisine ne fait pas sauter toute la maison (bulkhead).

### 18.1 Circuit breaker — couper ce qui défaille

**Définition :** un état machine entre l'appelant et sa dépendance : après N échecs consécutifs, le circuit **s'ouvre** (les appels sont rejetés immédiatement, sans atteindre la dépendance) ; après un délai, il passe en **semi-ouvert** (quelques requêtes test) ; si elles réussissent, il **se referme** (retour normal).

```
FERMÉ ──N échecs──► OUVERT ──timeout──► SEMI-OUVERT ──succès──► FERMÉ
                        │  (échec)          │ (échec)
                        └──────────────────►┘ reste OUVERT
```

**Pourquoi :** appeler en boucle un service mort :
1. **amplifie** sa charge à son retour (et tue la reprise),
2. **épuise** les ressources de l'appelant (threads bloqués, connexions),
3. **propage** la latence de la panne à toute la chaîne.

Le circuit breaker casse les trois à la fois : il protège **l'appelant** (réponse immédiate en échec) **et la dépendance** (elle respire pendant qu'elle meurt).

**Clé :** la réponse immédiate doit être **utile** (fallback, §18.2) — un circuit ouvert sans fallback = une panne transformée en panne instantanée.

### 18.2 Fallback & graceful degradation — répondre moins plutôt que rien

**Définition :** quand la dépendance est indisponible (ou le circuit ouvert), répondre avec une **version dégradée mais utile** du service, au lieu d'une erreur.

| Niveau de dégradation | Exemple (e-commerce) |
|---|---|
| Normal | recommandations personnalisées |
| Dégradé (cache) | recommandations génériques depuis le cache |
| Minimal (fallback) | best-sellers statiques |
| Indisponible assumé | ne pas afficher la section du tout (la page reste utilisable) |

**Sources de fallback (de la meilleure à la pire) :**
1. **Cache** : la dernière donnée correcte (stale mais serviable).
2. **Valeur par défaut statique** : une liste figée, un défaut safe.
3. **Fonctionnalité réduite** : sauter l'étape optionnelle (pas de recommandations, mais le checkout marche).
4. **Rejet explicite et propre** : « indisponible, réessayez » — jamais un hang ni une erreur cryptique.

> **Le principe graceful degradation :** l'expérience se dégrade **par paliers**, jamais en coupure totale. Le cœur du métier (checkout, login) doit survivre à la perte des accessoires (recommandations, stats). Relier au blast radius (§17) : le fallback **rétrécit** le rayon — la panne de l'accessoire ne devient pas une panne du service.

### 18.3 Bulkhead — isoler pour ne pas couler avec

**Définition :** cloisonner les **ressources** (threads, connexions, pools, instances) entre les dépendances ou les fonctions, pour qu'une dépendance saturée ne consomme pas les ressources des autres.

- **Nom** : les compartiments étanches d'un navire — un trou dans un compartiment ne coule pas le bateau.
- **Implémentations** :
  - **Pools séparés** : un pool de connexions DB pour le checkout, un autre pour le back-office — le back-office lent n'affame pas le checkout.
  - **Limites de threads/concurrency** par dépendance : max 20 appels concurrents vers l'API X ; au-delà, fallback immédiat.
  - **Instances/services cloisonnés** : un service critique isolé des services bruyants (noisy neighbors), pas de mutualisation totale.
  - **Cellules/shards** (§17.3) : le bulkhead appliqué aux utilisateurs.

**Combinaison des trois :**
```
Appel vers dépendance
  → bulkhead : dans le pool de CETTE dépendance (isolation)
  → si lent/échec : circuit breaker s'ouvre (coupure rapide)
  → pendant l'ouverture : fallback / dégradation (réponse utile)
```

### 18.4 Les règles transversales

- **Timeouts systématiques** : tout appel a une durée limite (l'absence de timeout = le premier coupable des cascades).
- **Pas de retry sans budget** : retries bornés (nombre + backoff + jitter) ; les retries aveugles multiplient la charge — un poison amplifier.
- **Rétro-pression (backpressure)** : ne pas accepter plus qu'on ne peut traiter ; refuser proprement dès le bord.
- **Tester les dégradations** : injecter des pannes de dépendances (chaos, tests) pour vérifier que le fallback marche **avant** l'incident réel.

> **En une ligne :** bulkhead isole (une panne ne coule pas tout), circuit breaker coupe (ne pas insister sur un mort), fallback dégrade (répondre utilement avec moins) — les trois ensemble transforment « la dépendance est morte, moi aussi » en « la dépendance est morte, je continue en mode dégradé ».

---

## 36. Chaos Engineering — tester la fiabilité en cassant volontairement

**Définition rookie :** le chaos engineering consiste à **injecter volontairement des défaillances** dans le système (killer un pod, couper un réseau, saturer un disque) pour **vérifier qu'il résiste** — avant qu'une vraie panne ne vérifie à notre place. On ne teste pas « est-ce que ça marche ? » mais « **est-ce que ça casse bien ?** ».

**Analogie :** la répétition générale d'évacuation dans un immeuble. On **déclenche volontairement l'alarme** (pas un vrai incendie) pour vérifier que les portes s'ouvrent, que les issues sont dégagées, que les gens savent où aller. Le jour du vrai incendie, les réflexes existent déjà. Un système « jamais testé en panne » n'a jamais prouvé qu'il récupère.

### 36.1 Pourquoi casser volontairement

- **Tout casse (§17)** — la question n'est pas « si » mais « quand » et « comment on récupère ». Le chaos transforme la récupération d'un espoir en une **compétence mesurée**.
- **Valider ce que les tests normaux ne voient pas** : les circuit breakers (§18.1) s'ouvrent-ils vraiment ? les fallbacks répondent-ils ? les sondes détectent-elles ? les playbooks (§24.2) fonctionnent-ils ?
- **Trouver les couplages cachés** : killer un service A qui fait tomber B sans raison documentée = un couplage découvert à moindre coût (par opposition à 3 h du matin).
- **Réduire le MTTR** : chaque exercice entraîne la détection et la réponse — l'on-call n'improvise pas au premier vrai incident.

### 36.2 Le protocole d'une expérience chaos (les 4 étapes)

**1. Définir le steady state (l'état normal mesurable)**

- Les métriques qui prouvent que le service **sert ses utilisateurs** : SLI, golden signals (§7), taux de succès — pas des métriques internes.
- « Le steady state tient malgré l'incident » = le système a résisté. C'est l'hypothèse à tester.

**2. Formuler une hypothèse**

- « Si le pod `payments` est tué, le circuit breaker s'ouvre, le fallback best-sellers sert la page, et le **taux d'erreur utilisateur reste < 1 %**. »
- Une hypothèse sans métrique vérifiable = une opinion, pas une expérience.

**3. Injecter la défaillance — avec un rayon minimal (§17)**

- Commencer par le plus petit rayon possible : une instance, un pourcentage de trafic, un environnement de staging.
- **Toujours un abort switch** : la possibilité d'arrêter l'expérience **instantanément** si l'impact dépasse la marge.
- Révéler d'abord l'expérience à une petite équipe (sauf game days avancés, §36.3, où le « surprise » teste la détection).

**4. Observer, apprendre, automatiser**

- Comparer le steady state avant/pendant/après : l'hypothèse est-elle validée ?
- **Hypothèse invalidée = trouvaille** : un couplage, un fallback mort, une alerte manquante → RCA (§31) → action items.
- Les expériences qui passent deviennent des **vérifications continues** (automatisées dans la pipeline, §34).

### 36.3 Les types d'expériences (de l'échelle simple à la grande)

| Type | Injection | Ce que ça valide |
|---|---|---|
| **Instance/pod kill** | tuer un process/conteneur | self-healing, redondance, redémarrage propre |
| **Resource exhaustion** | CPU à 100 %, disque plein, mémoire | saturation (§7.4), dégradation gracieuse, alertes de seuil (§23) |
| **Dépendance cassée** | latence injectée / coupure DB, API, cache | circuit breakers, timeouts, fallbacks (§18) |
| **Réseau** | latence, perte de paquets, partition | timeouts réalistes, retries budgétisés (§18.4) |
| **Chaos de déploiement** | version buggy déployée à 1 % | canary, gates, rollback auto (§20, §34) |
| **Game day** | scénario complet rejoué avec l'équipe de garde | la **chaîne humaine** : détection → on-call → playbooks → post-mortem (§24, §30) |

### 36.4 Les règles de sécurité (les principes fondateurs)

1. **Blast radius minimal et croissant** : commencer petit, élargir seulement après des validations répétées.
2. **Abort switch obligatoire** : une expérience qui ne peut pas être arrêtée instantanément ne démarre pas.
3. **Jamais aux heures critiques** : pas vendredi 17 h, pas pendant un pic métier, pas pendant un freeze actif sans dérogation (§21.3).
4. **En staging d'abord, prod ensuite** : la prod est la cible finale (seul environnement réellement représentatif) mais seulement après validation en staging.
5. **L'équipe informée** (sauf game days avancés où le « surprise » teste précisément la détection).
6. **Chaque incident réel est un scénario de chaos candidat** : le chaos se construit avec l'histoire des pannes vécues (§5.4).

**Outils courants :** Chaos Mesh, Litmus (Kubernetes), toxiproxy (réseau), Gremlin (multi-cloud), AWS Fault Injection Simulator. Mais un script `kill -9` + les sondes existantes suffisent pour commencer — la rigueur du protocole importe plus que l'outil.

### 36.5 Le Chaos Maturity Model (CMM) de Netflix

**Origine :** formalisé par l'équipe Chaos de Netflix (Casey Rosenthal, Nora Jones, Ali Basiri) dans le premier livre *Chaos Engineering* — introduit en clin d'œil au **CMM** (Capability Maturity Model) des années 80-90. Origine pratique : la migration Netflix vers AWS (2011) et **Chaos Monkey**, qui tue des instances en prod **en heures ouvrées** — car les services DOIVENT tolérer la perte d'une instance.

**Un plan à 2 dimensions (pas une échelle) :**

```
                Adoption ────────────────────────────────►
                 dans     investissement   adoption    attente
                 l'ombre                                culturelle
Sophistication ┌──────────┬──────────────┬──────────┬──────────────┐
   ▲           │ script   │ game days    │ prod     │ chaos continu│
   │ élémentaire│ manuel   │ en staging   │ contrôlé │ intégré CI/CD│
   │   ...      │          │              │          │ (expert)     │
```

**Axe 1 — Sophistication (la validité et la sécurité des expériences) :**

| Niveau | Caractéristiques |
|---|---|
| **Élémentaire** | manuel, non-production, événements simples (éteindre un serveur) |
| **De base** | expériences programmées en staging, métriques du steady state définies |
| **Avancé** | expériences **en production**, contrôlées (rayon, abort), hypothèses vérifiées |
| **Expert** | chaos **continu et automatisé**, intégré CI/CD (§34), verification automatique du steady state, rollback auto |

**Axe 2 — Adoption (l'organisation) :**

| Niveau | Caractéristiques |
|---|---|
| **Dans l'ombre** | une personne, à côté de son travail, pas de soutien — souvent après un gros incident |
| **Investissement** | une équipe/budget dédié, des outils, un programme reconnu |
| **Adoption** | plusieurs équipes exécutent des expériences régulièrement, les résultats alimentent les roadmaps |
| **Attente culturelle** | le chaos est **attendu** : faire des expériences est naturel pour tout ingénieur, intégré dans les design reviews et la culture incident (§30) |

**Comment l'utiliser :**

1. **Se situer** sur le plan (les 2 axes) — la case où l'on se trouve suggère où concentrer l'effort.
2. **Ne pas dissocier les axes** : sophistication sans adoption = un **projet de science** (une équipe cool, zéro impact org) ; adoption sans sophistication = **dangereux** (des expériences non maîtrisées sur de la prod).
3. **Ne pas sauter d'étapes** : les incidents de blast radius arrivent quand on saute (chaos en prod automatisé sans rayon maîtrisé ni abort).
4. **Fixer une case cible** réaliste (ex. « avancé × adoption dans 6 mois ») et progresser.

> **En une ligne :** le CMM de Netflix n'est pas une échelle mais un **plan sophistication × adoption** — de « script manuel dans l'ombre » à « chaos continu intégré CI/CD, attendu culturellement » — et il se progresse case par case, jamais en sautant, car un chaos sophistiqué sans adoption ne sert à rien et une adoption sans sophistication est dangereuse.

> **En une ligne :** le chaos engineering répète les incendies pour que l'évacuation devienne réflexe — steady state mesuré, hypothèse formulée, défaillance injectée à rayon minimal avec abort switch, apprentissage transformé en action items : la fiabilité ne se décrète pas, elle se **prouve en cassant**.

---

**Liens :** [[change-deployment]] · [[monitoring]]
