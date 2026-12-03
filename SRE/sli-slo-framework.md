---
tags: [sre, sli, slo, sla, error-budget, kodecloud]
---

# SLI / SLO / SLA — le framework

## 1. SLO — Service Level Objective

**Définition rookie :** le SLO est la **cible de fiabilité** que l'équipe s'engage à respecter. Il définit le niveau de service acceptable pour les utilisateurs.

> **« Failure acceptable until policies unmet »** : le SLO n'exige pas la perfection. Il autorise un certain taux d'échec (l'**error budget** = 100 % − SLO). Tant que l'error budget n'est pas épuisé, les échecs sont acceptables. Quand les politiques (SLO) ne sont plus respectées, on déclenche des actions correctives.

**Exemple :** SLO = 99.9 % de disponibilité → error budget = 0.1 % → ~43 min de downtime par mois autorisées. Tant qu'on reste sous ce seuil, c'est acceptable. Au-delà, on gèle les déploiements et on se concentre sur la fiabilité.

### Composants clés

| Terme | Rôle |
|-------|------|
| **SLI** (Service Level Indicator) | la métrique mesurée (ex. % requêtes réussies, latence p99) |
| **SLO** (Service Level Objective) | la cible sur le SLI (ex. 99.9 %) |
| **SLA** (Service Level Agreement) | le contrat avec pénalités financières |
| **Error Budget** | marge d'erreur autorisée (100 % − SLO) |

### Principes du framework SLI/SLO/SLA (synthèse)

- **SLI = métrique de l'expérience utilisateur.** Ce que l'utilisateur **vit** : dispo, latence, fraîcheur. Pas un métrique interne (CPU, RAM) — un symptôme ressenti.
- **SLO = cible sur un SLI.** La valeur que l'équipe s'engage à tenir **en interne** (ex. 99.9 % du temps, latence < 100 ms). C'est un objectif, pas un contrat.
- **SLA = engagement contractuel.** Si non respecté → **pénalités** (crédits de service, remboursements, clauses). C'est le seul des trois avec conséquence légale/financière.

**Chaîne logique :** l'utilisateur vit un **SLI** → l'équipe vise un **SLO** dessus → l'entreprise promet un **SLA** (plus lâche que le SLO) au client.

```
SLI (mesuré)  ──cible──►  SLO (objectif interne)  ──marge──►  SLA (contrat + pénalités)
```

> Si ton SLA est violé alors que le SLO est respecté → ta marge est trop faible : resserre ou recale les deux.

**1. SLI — mesurer ce que vit l'utilisateur**

- Un SLI est un **ratio** : `bonnes réponses / réponses totales`, mesuré sur une **fenêtre de conformité** (rolling window, ex. 28 jours).
- Types de SLI :
  - **Availability** : requêtes servies correctement / total.
  - **Latency** : requêtes < seuil (ex. < 100 ms) / total.
  - **Quality** : réponses complètes et correctes / total (ex. search sans fallback).
  - **Freshness** : données à jour / total (batch, pipelines).
  - **Throughput** : débit atteint / débit attendu.
  - **Durability** : données intègres / total (stockage).
- **Où mesurer ?** le plus près possible de l'**expérience utilisateur** (côté client/edge), sinon au serveur.
- **Ne pas tout mesurer** : quelques SLI qui capturent le comportement critique (souvent 1-2 par service suffisent).

**2. SLO — une cible délibérée, pas un idéal**

- Le SLO est un **choix business/product**, pas un chiffre technique : il encode le niveau de fiabilité **suffisant** pour les utilisateurs.
- **Ne pas viser 100 %** : chaque 9 supplémentaire coûte exponentiellement cher et consomme tout l'error budget (zéro marge = zéro évolution).
- **Point de départ réaliste** : mesurer la performance actuelle, viser légèrement au-dessus (ex. mesuré 99.5 % → SLO 99.6 %).
- Définir : la métrique (SLI), la cible, la **fenêtre de conformité** (ex. 28 jours glissants), et **comment on la mesure** (spécification précise, reproductible).
- Les SLO doivent être **peu nombreux, visibles et compris** de tous (dev, PM, support).

**3. SLA — le contrat en dernier recours**

- Le SLA est un **accord externe** (clients, contrats) avec **conséquences** (crédits, pénalités).
- Règle : **SLA < SLO** — il faut une marge entre la promesse contractuelle et l'objectif interne, sinon tout incident mineur devient une violation contractuelle.
- Si pas de SLA formel : le SLO devient l'engagement implicite envers les utilisateurs.

**4. Error budget — le pivot du framework**

- `Error budget = 1 − SLO` (ex. SLO 99.9 % → 0.1 %).
- Usage : arbitrer **innovation vs stabilité** (voir §1), définir les **politiques de burn** (multi-burn alerts), déclencher les décisions (freeze, priorité fiabilité).

**5. Pratiques clés (règles du jeu)**

- **SLO sans conséquence = décoration.** Chaque SLO doit être relié à une politique : que fait-on quand il est violé ?
- **Mesurer avant de fixer** : les cibles se fondent sur des données réelles, pas des vœux.
- **Les SLI/SLO évoluent** : les réviser régulièrement (nouvelles features, nouveaux motifs de trafic).
- **Toil et fiabilité se pilotent par le budget** : l'error budget dicte les priorités d'équipe (features vs fiabilité).
- **Simplicité d'abord** : mieux vaut 1 SLO bien utilisé que 10 SLO décoratifs.

> **Règle :** le SLO doit être **plus strict** que le SLA (marge de sécurité pour ne jamais violer le contrat).


---

## 11. Types de SLI en détail — availability, latency, error, throughput, saturation

Les SLI sont des **ratios** : `événements bons / événements valides`, mesurés du point de vue de l'utilisateur, sur une fenêtre glissante (ex. 28 jours).

### 11.1 Availability SLI — la disponibilité

**Définition :** la proportion de requêtes **servies avec succès**.

```
Availability SLI = requêtes réussies / total requêtes valides
```

- **Réussite = pas seulement « pas de 5xx »** : une réponse 200 avec un contenu faux ou vide n'est pas une réussite (erreur implicite).
- **Exemples de spécification :**
  - `count(HTTP 200 ou 3xx) / count(toutes requêtes)`
  - requêtes ayant répondu correctement dans un délai **cohérent avec le service** (sinon recouvre avec latency SLI)
- **Piège :** exclure les requêtes **invalides** (4xx dû à l'utilisateur) du numérateur ET du dénominateur — elles ne mesurent pas TA fiabilité.
- **SLO typique :** 99.9 % sur 28 jours.

### 11.2 Latency SLI — la latence

**Définition :** la proportion de requêtes servies **plus vite qu'un seuil**.

```
Latency SLI = requêtes < seuil (ex. 100 ms) / total requêtes valides
```

- **Le seuil doit refléter l'attente utilisateur** (une page de recherche ≠ un export batch).
- **Mesurer en percentiles**, pas en moyenne : le SLO porte sur p99 (ou p90 + p99 selon le service) — la moyenne masque les utilisateurs les plus mal servis.
- **Séparer** les latences des requêtes réussies et échouées (les échecs répondent vite → faux signal).
- **SLO typique :** 99 % des requêtes < 100 ms ; le 1 % restant peut être lent (file d'attente, gros payloads).

### 11.3 Error SLI — le taux d'erreur

**Définition :** la proportion de réponses **correctes** — le complément de la disponibilité, mais avec une définition d'« erreur » plus riche.

```
Error SLI = réponses correctes / total réponses
```

- **Erreurs explicites** : 5xx, timeouts, exceptions.
- **Erreurs implicites** (les plus dangereuses) : 200 dégradé (contenu vide, fallback de recherche, résultat incomplet) — à compter comme erreurs.
- **Freshness** (pour batch/data) : « proportion de données à jour » est un error SLI déguisé (données périmées = échec du service).
- **Piège :** ne compter que les 5xx → un service « vert » qui répond mal en silence passe sous le radar.

### 11.4 Throughput SLI — le débit

**Définition :** la proportion de la capacité de traitement **attendue et atteinte**.

```
Throughput SLI = débit atteint / débit attendu (ou demandé)
```

- Utile pour les systèmes **orientés volume** : pipelines de données, files de messages, streaming, traitement batch.
- Exemples : « 99 % des jobs batch traités dans la fenêtre horaire », « le système absorbe X requêtes/s avec latence cible ».
- **Différence avec availability :** on ne mesure pas « ça répond ? » mais « ça répond au **volume demandé** » — un service peut être up et pourtant **sous-dimensionné**.
- **SLO typique :** 99 % des fenêtres de mesure où le débit ≥ cible.

### 11.5 Saturation SLI — la saturation

**Définition :** la proportion de temps où la ressource critique reste **sous son seuil** de saturation.

```
Saturation SLI = temps où ressource < seuil / temps total
```

- Ressources à surveiller : CPU, mémoire, disque, I/O, **connexions DB, file descriptors, workers, queues** (les plus révélateurs).
- **Choisir la ressource la plus contrainte** (le goulot), pas toutes.
- **Valeur d'alerte précoce :** la saturation prédit la panne — une queue qui croît aujourd'hui est la latence qui explose demain.
- **SLO typique :** 99.9 % du temps, utilisation < 90 % ; le reste absorbe les pics.
- **Remarque SRE :** la saturation est souvent traitée en **cause/ticket** (alerte non-page) sauf quand l'impact utilisateur est imminent.

### 11.6 Récapitulatif

| SLI | Question utilisateur | Formule type | Alerte |
|---|---|---|---|
| **Availability** | ça marche ? | réussies / total | page (symptôme) |
| **Latency** | c'est assez rapide ? | < seuil / total | page sur p99 |
| **Error** | c'est correct ? | correctes / total | page sur taux |
| **Throughput** | ça tient la charge ? | atteint / attendu | ticket/page selon impact |
| **Saturation** | combien de marge ? | temps < seuil / total | ticket (cause) |

> **En une ligne :** availability et error disent **si** le service marche, latency dit **à quelle vitesse**, throughput dit **à quelle échelle**, saturation dit **pour combien de temps encore** — tous du point de vue de l'utilisateur, tous reliés à des SLO avec conséquences.


---

## 13. Établir des SLOs — trouver le bon niveau

**Définition rookie :** fixer un SLO, c'est choisir le **point d'équilibre** entre fiabilité et vitesse d'innovation. Trop haut, tu sacrifies les features ; trop bas, tu sacrifies la stabilité. Le SLO est un **choix produit**, pas un chiffre technique tiré au hasard.

**Analogie :** régler la suspension d'une voiture. Trop dure (SLO trop strict) : la voiture casse sur chaque nid de poule, tu ne roules jamais vite. Trop molle (SLO trop laxiste) : la voiture dérape au premier virage. Le bon réglage dépend de la route (criticité) et du conducteur (attente du client).

### 13.1 Les deux extrêmes à éviter

**SLO trop élevé (trop strict)** → moins de feature development

| Conséquence | Détail |
|---|---|
| Error budget quasi nul | le moindre déploiement consomme la marge → **freeze permanent** |
| Sur-ingénierie | coûts massifs (redondance, over-provisioning) pour une marge que personne ne demande |
| Vitesse d'innovation sacrifiée | les concurrents ship plus vite, l'équipe produit frustrée |
| Chasse aux 9 inutiles | passer de 99.9 % à 99.95 % coûte exponentiellement cher, **l'utilisateur ne voit pas la différence** |

**SLO trop bas (trop laxiste)** → trop de changes, instabilité

| Conséquence | Détail |
|---|---|
| Error budget énorme | signal le droit de ship à outrance → **trop de changes** |
| Instabilité chronique | chaque change ajoute du risque ; sans contrainte, la dette et la fragilité s'accumulent |
| Utilisateurs dégradés | l'expérience réelle tombe sous le niveau d'attente → churn, tickets, réputation |
| SLO sans valeur | jamais violé = jamais déclenché = aucune décision pilotée, une décoration |

```
SLO trop haut ◄─────────────── équilibre ───────────────► SLO trop bas
  freeze permanent          error budget sain           instabilité chronique
  moins de features         ships contrôlés             trop de changes
  coûts sur-ingénierie      fiabilité + vitesse         utilisateurs dégradés
```

> **Le point d'équilibre :** un SLO légèrement plus strict que ce que l'utilisateur remarque, et légèrement plus strict que nécessaire — avec assez d'error budget pour ship régulièrement.

### 13.2 Les 4 critères pour fixer le niveau

**1. Customer level of satisfaction (le point de départ)**

- **Ce que l'utilisateur vit et accepte** : la cible doit refléter l'attente réelle, pas l'ambition interne.
- **Sources :** tickets support, NPS/CSAT, taux de churn des incidents passés, analytics (à quelle latence les utilisateurs abandonnent ?), **les utilisateurs actuels disent la vérité : mesure ce qu'ils tolèrent aujourd'hui**.
- **Distinction critique :** la **fiabilité requise par les utilisateurs** ≠ la fiabilité **perçue**. Un utilisateur accepte 1 interruption sur 100 ; il ne pardonne pas une perte de données.

**2. Criticalité du service (la hiérarchie)**

- Tous les services ne méritent pas le même SLO : **classer** les services par criticité métier.
- Tier 1 (critique, perte d'argent immédiate : paiement, auth) → SLO stricts, on-call 24/7, error budgets serrés.
- Tier 2/3 (support, interne) → SLO plus lâches, plus d'error budget pour itérer vite.
- **Le SLO suit la criticité, pas l'inverse** : ne pas gaspiller de la fiabilité 99.99 % sur un outil interne.

**3. Données publiques (la réalité du mesuré)**

- **Mesurer la performance actuelle avant de fixer** : le SLO doit être ancré dans la réalité (données de monitoring existantes), pas dans un vœu.
- Point de départ pragmatique : mesuré 99.5 % → viser **99.6 %** (légèrement au-dessus du mesuré, atteignable mais exigeant).
- Historique des incidents : à quel niveau l'entreprise a-elle déjà chuté sans conséquence grave ?

**4. Concurrents (le marché)**

- La fiabilité est un **argument concurrentiel** : si tes concurrents offrent 99.95 %, offrir 99.0 % est un désavantage produit.
- **Sources publiques :** status pages publiques des concurrents, SLA affichés, études (uptime reports), avis utilisateurs sur les pannes concurrentes.
- **Se positionner :** au niveau du marché pour les services commodity, **au-dessus** du marché sur ce qui te différencie (le SLO devient un product feature — voir [[sre-kodecloud|SLE]]).
- Attention : les SLA affichés par les concurrents sont des **plafonds marketing**, pas leurs SLO internes — leur vraie fiabilité mesurée peut différer.

### 13.3 Processus pratique pour établir un SLO

1. **Choisir 1-2 SLI** qui capturent l'expérience critique (voir §11).
2. **Mesurer la performance actuelle** (2-4 semaines de données si possible).
3. **Fixer la cible** : légèrement au-dessus du mesuré, ajustée par criticité + attente client + marché.
4. **Définir la fenêtre** : 28 jours glissants (standard, lisse les pics hebdo).
5. **Définir les conséquences** : que se passe-t-il quand le budget brûle (burn alerts, freeze, priorités) ?
6. **Communiquer et réviser** : visibles de tous, revus après chaque période (trop consommé ? trop épargné ?).

> **En une ligne :** le bon SLO est le **moins strict possible** qui satisfait encore les utilisateurs, la criticité du service et le marché — chaque 9 au-delà est un choix business conscient, jamais un réflexe technique.


---

**Liens :** [[error-budget]] · [[sre-kodecloud]] · [[monitoring]] · [[dashboard]]
