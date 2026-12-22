---
tags: [sre, observability, instrumentation, prometheus, promql, kodecloud]
---

# Observabilité — instrumentation, synthetic, PromQL

## 9. Observability — voir l'invisible

**Définition rookie :** l'**observabilité** est la capacité de **comprendre l'état interne d'un système à partir de ce qu'il émet en dehors** (ses sorties : métriques, logs, traces). Le monitoring répond à des questions **connues d'avance** (« est-ce que ça marche ? ») ; l'observabilité permet d'explorer des questions **imprévues** (« pourquoi ça marche mal d'une façon jamais vue ? »).

**Analogie :** le monitoring, c'est les **voyants du tableau de bord** de ta voiture (moteur, huile, batterie) — ils te disent QUE quelque chose va mal, prévu par le constructeur. L'observabilité, c'est le **diagnostic de garage** : brancher la valise, lire les capteurs, reconstituer l'histoire complète pour comprendre POURQUOI — même pour une panne jamais vue avant.

### Monitoring vs Observability

| | Monitoring | Observability |
|---|-----------|---------------|
| **Questions** | connues d'avance (pré définies) | imprévues, nouvelles (novel) |
| **But** | savoir SI ça casse, alerter | comprendre POURQUOI, investiguer |
| **Mode** | réactif (alertes, dashboards fixes) | exploratoire (query ad-hoc, corrélation) |
| **Portée** | symptômes connus | systèmes complexes, émergents |
| **Cible** | ops/on-call | debugging, ingénieurs |

> **Règle :** le monitoring est un **sous-ensemble** de l'observabilité. On monitor ce qu'on connaît ; on observe pour découvrir ce qu'on ne connaît pas.

### Les 3 piliers de l'observabilité

**1. Metrics (métriques) — le QUOI, en chiffres**

- Valeurs numériques agrégées dans le temps (CPU, taux d'erreurs, latence p99).
- **Peu chères** (compactes, indexables), parfaites pour les **alertes** et les **tendances**.
- Limite : agrégées → perdent le détail individuel (qui, quelle requête, pourquoi).

**2. Logs (journaux) — le QUOI, en détail**

- Enregistrements horodatés d'événements discrets (une requête, une erreur, une transaction).
- **Riches et flexibles** : contiennent le contexte (payload, stack trace, IDs).
- Limite : volumineux, chers à stocker/chercher ; rarement lus sauf investigation.

**3. Traces (traces distribuées) — le PARCOURS**

- Suivent **une requête à travers tous les services** qu'elle traverse (span par span).
- Indispensables en **microservices** : « la requête est lente » → quelle étape ? quel service ? quelle dépendance ?
- Chaque span : service, durée, statut, contexte parent → un arbre d'exécution complet.
- Limite : instrumentation nécessaire (instrumentation manuelle ou auto), échantillonnage (sampling) pour contenir le coût.

> **Les piliers se complètent :** métrique détecte (le taux d'erreur monte) → trace isole (l'étape lente est l'appel au service X) → log explique (la stack trace montre le bug exact).

### Observabilité vs le monitoring SRE (comment ça s'articule)

```
Golden signals (§7 ([[monitoring]])) = métriques symptomatiques → ALERTENT (monitoring)
   ↓ incident
Investigation = traces + logs + métriques détaillées → EXPLIQUENT (observabilité)
   ↓ post-mortem
Nouveaux scénarios de panne identifiés → nouveaux dashboards/alertes (le monitoring s'enrichit)
```

- Chaque incident **sans observabilité** est une boîte noire : on redémarre, ça remarche, on ne saura jamais pourquoi.
- Chaque incident **avec observabilité** alimente le monitoring : la question imprévue d'aujourd'hui devient l'alerte connue de demain.

### Pratiques clés

- **Instrumenter dès la conception** : logs structurés (JSON, champs : service, request_id, user_id, durée), correlation IDs propagés entre services.
- **High cardinality** : l'observabilité gère les dimensions infinies (user_id, session, région) — là où les métriques traditionnelles explosent.
- **Coûts maîtrisés** : échantillonner les traces, router les logs (hot/warm/cold), garder les métriques longues durées.
- **OpenTelemetry** : standard émergent pour instrumenter une fois et exporter partout (metrics + logs + traces).

> **En une ligne :** le monitoring te dit **que** ça casse ; l'observabilité te dit **pourquoi** — avec métriques (le quoi), logs (le détail) et traces (le parcours) comme 3 lunettes complémentaires sur le même système.


---

## 12. Instrumentation applicative & Synthetic monitoring

### 12.1 Instrumentation applicative (application instrumentation)

**Définition rookie :** instrumenter une application, c'est lui ** poser des capteurs** : le code lui-même émet métriques, logs et traces pendant qu'il tourne. Sans instrumentation, une application est une boîte noire — les golden signals restent à l'extérieur, on voit QU'ELLE souffre mais pas OÙ.

**Analogie :** un pilote de F1 sans télémétrie. Il sait qu'il perd du temps quelque part, mais sans capteurs (moteur, pneus, freins) impossible de savoir où. Instrumenter = brancher la télémétrie dans le code lui-même.

#### Les 3 types d'instrumentation

| Type | C'est quoi | Exemple |
|------|-----------|---------|
| **Métriques métier/techniques** | compteurs, jauges, histogrammes émis par le code | requêtes/s par endpoint, durée par étape, taille de queue |
| **Logs structurés** | événements horodatés avec des champs (JSON) | `{service, endpoint, user_id, request_id, durée, statut}` |
| **Traces distribuées** | spans liés par un correlation ID propagé | requête → gateway → auth → DB, chaque segment mesuré |

#### Ce qu'il faut instrumenter (les bons capteurs)

- **Les frontières** : entrées/sorties (requêtes HTTP, appels DB, appels aux services externes, messages de queue) — c'est là que se passent les problèmes.
- **Les parcours critiques** : les chemins que l'utilisateur emprunte (login, checkout) — alignés avec les **SLI** (§11 ([[sli-slo-framework]])).
- **Les opérations lentes** : I/O, requêtes SQL (avec la requête elle-même, tronquée), appels réseau.
- **Les erreurs** : avec contexte suffisant pour diagnostiquer sans reproductibilité (stack trace + request_id + inputs tronqués).
- **Les dimensions utiles** : endpoint, méthode, code de statut, région, version — attention à la **cardinalité** (ne pas mettre user_id comme label de métrique : explosion du stockage ; le user_id vit dans les logs/traces).

#### Pratiques clés

- **Instrumenter dès le développement**, pas après le premier incident (l'instrumentation rétroactive est 10× plus chère).
- **Correlation ID** : générer en entrée, propager partout (headers, MDC, spans) → relier log ↔ trace ↔ métrique pour une même requête.
- **Logs structurés > logs texte** : JSON avec champs fixes → requêtable sans parsing fragile.
- **Standard OpenTelemetry** : instrumenter une fois, exporter vers n'importe quel backend (Prometheus, Jaeger, Datadog…).
- **Overhead maîtrisé** : sampling des traces, niveaux de logs configurables, budget CPU de la télémétrie.
- **Tester l'instrumentation** : une métrique jamais vue en staging est probablement cassée.

> **En une ligne :** l'instrumentation est le **SLI rendu possible** — on ne peut pas mesurer du point de vue utilisateur ce que le code n'émet pas.

### 12.2 Synthetic monitoring (monitoring synthétique)

**Définition rookie :** le monitoring synthétique, c'est **simuler un utilisateur** avec un robot : des scripts rejouent en continu les parcours critiques (login, recherche, checkout) depuis l'extérieur du service. C'est de la **blackbox monitoring** (voir §6 ([[monitoring]])) automatisée.

**Analogie :** un **client mystère** qu'on envoie régulièrement dans le magasin pour vérifier que l'accueil répond, que la caisse marche et qu'on peut payer — avant qu'un vrai client tombe sur le problème.

#### Types de sondes synthétiques

| Type | C'est quoi | Exemple |
|------|-----------|---------|
| **Uptime / ping** | le service répond-il ? | HTTP GET sur `/health` toutes les 30 s |
| **API check** | une requête API complète passe ? | POST login + GET profile + assertion sur le résultat |
| **Browser check (E2E)** | un vrai navigateur joue le parcours | Playwright/Selenium : ouvrir la page, remplir le panier, payer |
| **Transaction check** | le parcours métier complet | search → add to cart → checkout → confirmation |

#### Pourquoi c'est indispensable

- **Détecte ce que les métriques internes ne voient pas** : DNS cassé, certificat expiré, CDN en panne, latence du réseau — les causes de panne **avant** d'arriver au serveur.
- **Mesure l'expérience RÉELLE** : le chemin complet (réseau, DNS, TLS, frontend, backend, DB) — exactement le point de vue utilisateur (§6 ([[monitoring]])).
- **Découvre les pannes qu'on n'avait pas prévues** : contrairement aux alertes de seuil, une sonde E2E échoue dès que le parcours utilisateur casse, quelle que soit la cause.
- **Valide les déploiements** : après chaque release, les sondes confirment que le parcours clé marche toujours (canary automatisé).

#### Où placer les sondes

- **De l'extérieur** (zones géographiques de tes utilisateurs) : mesure ce que vivent les vrais utilisateurs (réseau, DNS, TLS inclus).
- **De l'intérieur** aussi (chaque étage) : external échoue + internal réussit → le problème est entre les deux (réseau, DNS, CDN) ; les deux échouent → c'est le service.

#### Limites et bonnes pratiques

- **Coût/charge** : les sondes génèrent du trafic réel → les garder légères mais significatives, éviter les sondes aggressives en prod (ou isoler en comptes de test dédiés).
- **Données de test** : utiliser des comptes/paniers de test identifiables (prefixe `qa-`) pour ne pas polluer les données métier.
- **Faux positifs** : une sonde peut échouer pour des raisons tierces (réseau du point de mesure) → vérifier depuis plusieurs régions avant de pager.
- **Couvrir les parcours qui font de l'argent** : checkout avant la page « à propos ».
- **Tester les sondes elles-mêmes** : une sonde silencieusement cassée = faux sentiment de sécurité (les alertes sur l'absence de sonde existent).

> **En une ligne :** l'instrumentation fait **parler le système de l'intérieur** (whitebox : pourquoi) ; le synthétique **teste le service de l'extérieur comme un utilisateur** (blackbox : est-ce que ça marche vraiment) — les deux ensemble = vue complète.


---

## 16. Opérateurs PromQL — rate, sum et les agrégateurs du SRE

**Définition rookie :** PromQL est le langage de requête de Prometheus. Quelques opérateurs suffisent pour calculer tous les SLI : `rate` (vitesse), `sum` (agréger), `histogram_quantile` (percentiles). Ce sont les briques des dashboards (§15 ([[dashboard]])) et des burn alerts (§14 ([[error-budget]])).

**Analogie :** `rate` est le **compteur de vitesse** (à quelle vitesse la jauge bouge-t-elle ?), `sum` est le **compteur total** de la addition de toutes les sources (toutes les instances, tous les datacenters). On mesure rarement une valeur brute : on mesure **sa vitesse** et **son agrégation**.

### 16.1 rate() — la vitesse de croissance

```
rate(http_requests_total[5m])
```

- Prometheus stocke des **counters** (compteurs qui montent toujours : `http_requests_total`, `errors_total`). Le counter brut ne sert à rien : ce qui intéresse, c'est **à quelle vitesse il monte**.
- `rate(counter[5m])` = croissance **par seconde** sur la fenêtre (ex. 5 minutes), en corrigeant les resets (redémarrages).
- `irate()` = version instantanée (dernières 2 points) — plus réactive mais bruitée ; **rate pour les alertes/dashboards**.
- `increase(counter[1h])` = croissance **totale** sur la fenêtre (pas par seconde) — pour « combien de requêtes cette heure ? ».

**Le SLI de base — success rate :**
```
sum(rate(http_requests_total{status=~"2.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```
→ toutes les requêtes 2xx divisées par toutes les requêtes = % de succès (Availability SLI, §11.1 ([[sli-slo-framework]])).

### 16.2 sum() — agréger toutes les séries

```
sum(rate(http_requests_total[5m])) by (status)
```

- Les métriques ont des **labels** (instance, status, endpoint). `sum()` **additionne toutes les séries** (toutes les instances).
- **`by (...)`** : agréger en conservant des regroupements (par status, par endpoint) — indispensable pour voir **où** le taux d'erreur monte.
- **`without (...)`** : l'inverse — agréger tout **sauf** les labels listés (ex. sans considérer l'instance : `sum without (instance)`).
- Autres agrégateurs utiles : `avg()` (moyenne de jauges), `max()/min()`, `count()` (combien d'instances saines).

**Taux d'erreur (5xx) par endpoint :**
```
sum by (endpoint) (rate(http_requests_total{status=~"5.."}[5m]))
/
sum by (endpoint) (rate(http_requests_total[5m]))
```

### 16.3 histogram_quantile() — les percentiles (latence)

```
histogram_quantile(0.99,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m]))
)
```

- La latence n'est pas un counter mais un **histogram** : des buckets ( < 10 ms, < 50 ms, < 100 ms…).
- `histogram_quantile(0.99, …)` calcule le **p99** — la métrique de latence pour les dashboards (§15 ([[dashboard]])) et le Latency SLI (§11.2 ([[sli-slo-framework]])).
- **`sum by (le)`** obligatoire : agréger les buckets de toutes les instances **par la borne de bucket (`le`)**, sinon le percentile est faux.
- `le` = "less or equal" — le label automatique des buckets.

### 16.4 Comparer et alerter — les opérateurs de contrôle

| Opérateur | Rôle | Exemple SRE |
|---|---|---|
| `/` | ratio | success rate (2xx / total) |
| `-` | différence | budget consommé = 1 − success rate |
| `>` `<` `>=` | comparaison | `error_ratio > 0.01` → alerte |
| `on()` | joindre deux séries | comparer « maintenant » à « même heure hier » |
| `offset` | décaler dans le temps | `... offset 1w` (comparer à la semaine dernière) |
| `unless` | exclusion | les instances qui n'ont PAS de requêtes récentes |

**Burn rate (§14 ([[error-budget]]), §15 ([[dashboard]])) — alerte quand le budget brûle trop vite :**
```
(
  sum(rate(http_requests_total{status=~"5.."}[5m]))
  /
  sum(rate(http_requests_total[5m]))
) / (1 - 0.999) > 14.4
```
→ le taux d'erreur actuel divisé par le taux d'erreur toléré (1 − SLO = 0.1 %) : si le ratio dépasse 14.4×, le budget sera épuisé en ~2 jours → page.

### 16.5 Les erreurs classiques

| Piège | Explication |
|---|---|
| Mesurer un **counter brut** | toujours croissant — inutilisable ; toujours le passer en `rate()` |
| `rate` sur une **jauge** (CPU, mémoire) | `rate` s'applique aux counters ; pour une jauge, `avg()` / `max()` directement |
| `sum()` sans `by()` sur un histogram | percentile faux — agréger par `le` |
| Fenêtre trop courte (`rate[1m]`) | bruité ; trop longue — masque les incidents ; **5–10 m** pour alertes, plus long pour tendances |
| `irate` en dashboard | trop réactif → oscille ; réserver au debug ponctuel |
| Oublier les resets | Prometheus sait gérer les redémarrages dans `rate()`, mais pas dans les calculs manuels de différences |

> **En une ligne :** `rate` transforme un compteur en vitesse, `sum` agrège les instances, `histogram_quantile` donne les percentiles — avec `by/without/offset` et une division, ces quelques opérateurs suffisent à calculer tous les SLI, les burn alerts et les dashboards du cours.


---

## 35. Grafana & Prometheus — data sources et visualisation

**Définition rookie :** **Prometheus** est le système qui **collecte et stocke** les métriques (la base de données temporelle + le moteur de requêtes PromQL, §16). **Grafana** est l'outil qui **visualise** ces données (les dashboards, §15). Les deux forment le duo standard de l'observabilité : Prometheus collecte, Grafana montre.

**Analogie :** l'hôpital. Prometheus = les **capteurs + le moniteur central** qui enregistrent le rythme cardiaque en continu (TSDB) et savent répondre à « quelle était la fréquence il y a 5 min ? ». Grafana = **l'écran au mur de la salle de contrôle** où le médecin lit les courbes, compare, et voit les alarmes. Sans écran, les données existent mais personne ne les voit à temps.

### 35.1 Prometheus — la collecte (pull model)

**Fonctionnement :**

```
App instrumentée (§12.1) ──expose──► /metrics (endpoint HTTP)
      ▲                                    │
      │  scrape (toutes les 15-60 s)       │
Prometheus (TSDB + PromQL) ◄───────────────┘
      │
      ├──► Alertmanager (alertes, §23, §28)
      └──► Grafana (requêtes PromQL → visualisation)
```

- **Pull model** : Prometheus **va chercher** (scrape) les métriques exposées par les cibles sur `/metrics` à intervalle régulier (15-60 s). On sait toujours si une cible répond (target down = alerte) — c'est le côté whitebox (§6).
- **TSDB** : chaque métrique = une **série temporelle** identifiée par son nom + ses **labels** (`http_requests_total{method="POST", status="500"}`). Le stockage est optimisé pour le temps (rétention typique : 15 jours-6 mois selon la config).
- **Exporters** : les briques standard qui exposent des métriques existantes :
  - `node_exporter` : machine (CPU, RAM, disque, réseau).
  - `blackbox_exporter` : sondes externes (HTTP, TCP, ICMP — le synthétique, §12.2).
  - exporters DB, Kafka, Kubernetes…
- **Pushgateway** : pour les **jobs courts** (batch) qui meurent avant un scrape — ils poussent leurs métriques une fois.
- **Composants séparés** : les **alertes** sont gérées par **Alertmanager** (règles Prometheus → notifications : routing, déduplication, silences — §28).

**Pièges à connaître :**

| Piège | Détail |
|---|---|
| **Cardinalité** | chaque combinaison de labels = une série ; un label user_id → des millions de séries → TSDB explose. Les dimensions infinies vivent dans les logs/traces (§12.1) |
| **Cible down ≠ métriques** | si l'app est down, Prometheus ne collecte plus — les **métriques manquent** pendant que ça casse (d'où le blackbox §12.2 en complément) |
| **Rétention limitée** | Prometheus n'est pas une base d'archivage — les longues durées vont dans un stockage distant (Thanos, remote write) |
| **Counters → rate** | un counter brut ne se représente pas : toujours `rate()` (§16.5) |

### 35.2 Grafana — la visualisation

**Fonctionnement :** Grafana ne collecte rien — il **interroge** les data sources (Prometheus, mais aussi Loki pour les logs, Tempo/Jaeger pour les traces, SQL divers) et les transforme en **dashboards**.

**Les panels de base :**

| Panel | Usage | Exemple SRE |
|---|---|---|
| **Time series** | évolution dans le temps | latence p99 sur 24 h |
| **Stat** | une valeur à un instant | SLO compliance 99.96 % ✓ |
| **Gauge** | une valeur sur un seuil | error budget restant (§15.4) |
| **Table** | plusieurs lignes/colonnes | erreurs par endpoint |
| **Heatmap** | distribution dans le temps | latence par bucket (histogramme) |
| **Logs panel** | flux de logs (via Loki) | erreurs corrélées au creux |

**Les features qui font un bon dashboard (§15) :**

- **Variables (templating)** : un dropdown « environnement » ou « instance » qui filtre tout le dashboard — un seul dashboard réutilisable au lieu de 10 copies.
- **Annotations** : marquer sur les courbes les **déploiements** et incidents — « le p99 a grimpé à 14 h » vs « déploiement de 14 h » (§15.5, §20.5).
- **Liens vers runbooks** : chaque panel de statut pointe vers son playbook (§24.2).
- **Provisioning as code** : les dashboards sont des **JSON versionnés dans le repo** (pas créés à la main dans l'UI) — review, backup, réplication entre instances. Même règle que la config (§33.1).

### 35.3 Le flux complet (de l'app à l'écran)

```
Code instrumenté (§12.1)
   → expose /metrics
   → Prometheus scrape → TSDB
        ├── règles d'alerte → Alertmanager → routing/escalade (§28)
        └── PromQL (§16) → Grafana
              → dashboards (§15) : SLO compliance, budget, golden signals
              → variables, annotations, liens runbooks
```

- **Alerting où ?** Les règles d'alerte vivent **côté Prometheus** (langage PromQL, fichiers versionnés) ; Alertmanager gère le **routage** ; Grafana propose aussi son alerting (pratique pour les dashboards, mais unifier : une seule source de vérité pour éviter les alertes en double).
- **Dashboards = un produit** : comme le code — versionnés, reviewés, testés (l'item 6 de la checklist §15.6).

> **En une ligne :** l'app instrumentée expose des métriques, **Prometheus** les scrape dans sa TSDB et sert les requêtes PromQL aux **alertes (Alertmanager)** et à **Grafana** — l'écran où les golden signals, l'error budget et les annotations de déploiement deviennent des décisions.

---

**Liens :** [[monitoring]] · [[dashboard]] · [[01-metriques-golden-signals|Grafana + Prometheus §1]]
