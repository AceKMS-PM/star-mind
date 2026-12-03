---
tags: [sre, teams, organization, kodecloud]
---

# Modèles d'équipe SRE

## 10. Modèles d'équipe SRE — centralized, embedded, consulting, hybrid

**Définition rookie :** comment **organiser** les SRE dans une entreprise ? Il n'y a pas UNE bonne réponse : 4 modèles coexistent (centralized, embedded, consulting, hybrid), chacun avec ses forces et ses pièges. Le choix dépend de la taille, de la maturité et de la culture.

**Analogie :** dans un immeuble de bureaux : la sécurité peut être **un service central** qui patrouille partout (centralized), **un agent assigné** à chaque étage (embedded), **des experts qu'on appelle** quand on a un problème (consulting), ou un **mix des trois** (hybrid).

### 10.1 Centralized (équipe SRE centralisée)

**Une équipe SRE dédiée** qui gère la fiabilité pour **toute l'entreprise**, séparée des équipes produit.

| ✅ Avantages | ❌ Inconvénients |
|---|---|
| expertise concentrée, pratiques uniformes | distance avec les équipes produit (silos) |
| cohérence : mêmes outils, mêmes standards partout | les SRE deviennent un **bottleneck** (file de tickets) |
| carrière SRE claire | connaissance métier faible par produit |
| 24/7 on-call mutualisé | « ce n'est pas mon problème » des deux côtés |

**Quand l'utiliser :** petite organisation, plateformes communes, fiabilité en tant que service.

### 10.2 Embedded (SRE intégré à l'équipe produit)

**Des SRE membres à part entière des équipes produit** : mêmes objectifs, même backlog, même vie.

| ✅ Avantages | ❌ Inconvénients |
|---|---|
| connaissance métier profonde | pratiques hétérogènes entre équipes |
| fiabilité construite **dans** le produit dès le départ | coûteux (1+ SRE par équipe) |
| pas de file d'attente, réactivité immédiate | risque d'isolation professionnelle du SRE |
| culture partagée (dev + fiabilité) | standards difficiles à harmoniser |

**Quand l'utiliser :** équipes produit grandes et matures, services critiques par équipe.

### 10.3 Consulting (SRE en mode consultants)

**Une équipe d'experts qui conseille et outille** les équipes produit, sans exécuter pour elles.

| ✅ Avantages | ❌ Inconvénients |
|---|---|
| scalable : 1 consultant aide plusieurs équipes | pas de garantie d'exécution (conseil ≠ action) |
| **transfert de compétences** (l'objectif réel) | impact dépend de l'adoption par les équipes |
| les équipes gardent la propriété de leur fiabilité | peut être perçu comme « la police » ou « les théoriciens » |
| standards et outils centraux, exécution locale | exige des équipes déjà mûres |

**Quand l'utiliser :** organisation large et mature, volonté d'autonomiser les équipes produit.

### 10.4 Hybrid (le mélange — le plus courant en pratique)

**Combiner** : par exemple un **noyau central** (standards, outils, plateforme, on-call de dernier recours) + des **SRE embedded** dans les équipes critiques + du **consulting** pour le reste.

| ✅ Avantages | ❌ Inconvénients |
|---|---|
| adapte le modèle par produit/criticité | plus complexe à coordonner |
| standards centraux + exécution proche du produit | rôles parfois flous (qui fait quoi ?) |
| flexible, évolue avec l'organisation | risque de duplication d'efforts |

### 10.5 Comment choisir

| Critère | Penche vers |
|---|---|
| organisation petite, une plateforme commune | **Centralized** |
| quelques services très critiques, équipes grandes | **Embedded** |
| beaucoup d'équipes déjà matures à autonomiser | **Consulting** |
| organisation mixte (plateforme + produits critiques + long tail) | **Hybrid** |

**Points d'attention quel que soit le modèle :**
- Le **transfert de compétences** est la finalité : quel que soit le modèle, l'objectif est que les équipes produit deviennent capables en fiabilité.
- **Éviter le silo** : une équipe SRE séparée du produit finit par être « les pompiers » qu'on appelle trop tard.
- **Mesurer le modèle** : le succès se mesure aux SLI/SLO des produits, pas à l'activité de l'équipe SRE.

> **En une ligne :** centralized = expertise et cohérence, embedded = proximité et profondeur, consulting = échelle et transfert, hybrid = pragmatisme — et dans tous les cas, l'objectif reste le même : rendre l'organisation fiabiliste.


---

**Liens :** [[sre-kodecloud]]
