---
tags: [grafana, prometheus, metrics, promql, golden-signals, observability]
---

# 1. Métriques & Golden Signals — le dashboard Grafana qui parle

**Définition rookie :** une **métrique** est une mesure numérique horodatée,
identifiée par un nom et des **labels** ; sa succession dans le temps forme une
**série temporelle**. **Prometheus** scrape ces métriques, les stocke dans sa
TSDB et les interroge avec **PromQL** ; **Grafana** les transforme en panneaux
et en dashboards. Les **4 golden signals** (Google SRE) sont le minimum à
surveiller sur un service exposé aux utilisateurs : **Traffic**, **Errors**,
**Latency** et **Saturation** — les quatre rangées repliées (*collapsed rows*)
du dashboard de référence.

**Analogie :** le cockpit d'un avion. Les métriques sont les capteurs (vitesse,
altitude, température, carburant) ; Prometheus est le boîtier qui les relève et
les enregistre en continu ; Grafana est la planche de bord ; et les golden
signals sont les **quatre instruments essentiels** que le pilote regarde en
premier — vitesse (traffic), alarmes (errors), chrono (latency), marge de
carburant (saturation). Le reste sert à comprendre *pourquoi* quand un de ces
quatre décroche.

## 1.1 Anatomie d'une métrique

Une métrique Prometheus n'est pas un chiffre isolé : c'est un **nom**, des
**labels** (dimensions), un **timestamp** et une **valeur**. Pour un même
nom + labels, la suite des valeurs dans le temps est une **série**.

Format texte exposé sur `/metrics` :

```text
# HELP http_requests_total Nombre total de requêtes HTTP
# TYPE http_requests_total counter
http_requests_total{method="GET",route="/login",status="200"} 1027
http_requests_total{method="GET",route="/login",status="500"} 3

# HELP http_request_duration_seconds Durée des requêtes HTTP
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{route="/login",le="0.1"} 900
http_request_duration_seconds_bucket{route="/login",le="0.5"} 1020
http_request_duration_seconds_bucket{route="/login",le="+Inf"} 1030
http_request_duration_seconds_sum{route="/login"} 82.4
http_request_duration_seconds_count{route="/login"} 1030
```

- **Labels = dimensions** : `method`, `route`, `status`, `instance`,
  `environment`. Chaque combinaison unique crée une série distincte.
- **Cardinalité** : ne jamais mettre `user_id`, `request_id`, `email` ou le
  payload dans un label — des millions de séries font exploser la TSDB et
  ralentissent les requêtes. Ces dimensions vivent dans les logs/traces
  ([[observability|SRE §9]]).
- **Conventions de nom** : `snake_case`, unité en suffixe (`_seconds`, `_bytes`),
  `_total` pour les counters ; l'unité de base est la seconde et l'octet
  (`http_request_duration_seconds`, pas `_ms`).

Les quatre types de métriques :

| Type | Comportement | Exemple | Requête type |
|---|---|---|---|
| **Counter** | monotone croissant, remis à zéro au redémarrage | `http_requests_total` | `rate(...[5m])`, `increase(...)` |
| **Gauge** | monte et descend | `node_memory_MemAvailable_bytes` | valeur brute, `avg_over_time(...)` |
| **Histogram** | buckets + `_sum` + `_count`, calculé côté serveur | `http_request_duration_seconds` | `histogram_quantile(0.99, ...)` |
| **Summary** | quantiles calculés côté client, non agrégeables entre instances | `rpc_duration_seconds` | quantile déjà calculé |

> Pour les golden signals, **préférer les histogrammes aux summaries** : on
> peut agréger les buckets de toutes les instances avec `sum by (le)` avant de
> calculer un percentile. Un summary ne s'agrège pas.

## 1.2 Prometheus et Grafana : qui fait quoi

```text
Applications / exporters
  └── exposent /metrics (texte)
        ▲
        │ scrape (pull) toutes les 15 s
   Prometheus ──► TSDB locale ──► PromQL (API HTTP)
                                      ▲
                                      │ requêtes PromQL
                                   Grafana (panneaux, dashboards, alertes)
```

- **Prometheus collecte** en mode *pull* : il va chercher `http://cible/metrics`
  à intervalle régulier (`scrape_interval`). Les cibles sont regroupées en
  `jobs`, découvertes statiquement ou via service discovery (Kubernetes, Consul,
  DNS…).
- **Exporters** : `node_exporter` (machine : CPU, RAM, disque, réseau),
  `cAdvisor` (conteneurs), `kube-state-metrics` (objets Kubernetes),
  `blackbox_exporter` (sondes HTTP/TCP/ICMP externes). **Pushgateway** existe
  pour les jobs batch courts qui meurent avant un scrape.
- **TSDB + PromQL** : stockage local optimisé pour le temps (rétention
  typique : jours à mois), pas une base de logs ni de traces. Pour l'archivage
  long, on utilise `remote_write` / Thanos / Mimir.
- **Grafana visualise** : il ne collecte rien, il interroge les data sources
  (Prometheus, Loki, Tempo, SQL…), applique des variables, des seuils et des
  annotations. Les dashboards se versionnent en JSON dans le repo
  ([[observability|SRE §35]]).

Configuration minimale côté Prometheus :

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "api"
    metrics_path: /metrics
    static_configs:
      - targets: ["api:8080"]
```

La métrique spéciale **`up`** vaut `1` si la cible répond au scrape, `0` sinon :
c'est le premier réflexe quand des métriques disparaissent — une cible down
n'expose plus rien, donc l'absence de données peut être le symptôme.

## 1.3 PromQL : les réflexes de base

Un sélecteur choisit des séries par nom et labels :
`http_requests_total{job="api",status="500"}`. Un **instant vector** est la
valeur maintenant ; un **range vector** (`...[5m]`) est la fenêtre de valeurs
nécessaire à `rate()`, `increase()` ou `avg_over_time()`.

| Écriture | Ce que ça calcule | À retenir |
|---|---|---|
| `rate(counter[5m])` | débit moyen par seconde sur 5 min | uniquement sur un counter ; fenêtre ≥ 4× le scrape interval |
| `increase(counter[5m])` | augmentation totale sur la fenêtre | pratique pour « combien sur les 5 dernières minutes » |
| `irate(counter[5m])` | débit sur les 2 derniers points | réactif mais bruité ; debug ponctuel, pas alertes |
| `sum by (label) (...)` | agrège en conservant le label | sans `by`, toutes les séries sont fusionnées |
| `histogram_quantile(0.99, ...)` | percentile d'un histogramme | agréger d'abord les buckets par `le` |
| `avg_over_time(gauge[5m])` | moyenne d'une jauge | pour les gauges, pas `rate()` |

```promql
# Requêtes par seconde, tous endpoints confondus
sum(rate(http_requests_total[5m]))

# Requêtes par seconde et par route
sum by (route) (rate(http_requests_total[5m]))

# Top 5 des routes les plus demandées
topk(5, sum by (route) (rate(http_requests_total[5m])))

# Taux d'erreur 5xx en pourcentage
100 * sum(rate(http_requests_total{status=~"5.."}[5m]))
    / sum(rate(http_requests_total[5m]))

# Latence p99 à partir de l'histogramme
histogram_quantile(0.99,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m]))
)
```

Dans Grafana, remplacer `[5m]` par `[$__rate_interval]` : la variable choisit
automatiquement une fenêtre adaptée au scrape interval et au zoom courant, ce
qui évite les `rate()` vides quand on regarde une plage très courte.

## 1.4 Les 4 Golden Signals — vue d'ensemble

| Signal | Question | Métriques clés | Panneaux Grafana |
|---|---|---|---|
| **Traffic** | combien de demande le système reçoit-il ? | requêtes/s, octets/s, connexions | Stat, Time series, Table |
| **Errors** | quel pourcentage de requêtes échoue ? | taux d'erreur, codes HTTP | Stat, Time series, Table |
| **Latency** | combien de temps prennent les requêtes ? | p50/p90/p99, heatmap | Time series, Heatmap, Stat |
| **Saturation** | quelle marge reste-t-il avant la limite ? | CPU, mémoire, throttling, files | Gauge, Time series |

- **Traffic + Errors + Latency** = ce que **l'utilisateur subit** (symptômes).
- **Saturation** = ce qui **explique ou précède** la dégradation (cause et
  indicateur avancé).
- Les quatre se lisent du point de vue utilisateur, avec les **SLO** comme
  seuils de référence ([[monitoring|SRE §7]]).

Disposition typique du dashboard, avec les quatre rangées repliées :

```text
Dashboard : API Service
┌─ Status overview (toujours visible) ────────────────────────┐
│ State timeline UP/DOWN · Stats Req/s, Error %, p99           │
│ Gauges CPU, RAM, Disque · SLO compliance · Error budget      │
├─ ▸ Traffic (collapsed row)                                   │
├─ ▸ Errors (collapsed row)                                    │
├─ ▸ Latency (collapsed row)                                   │
└─ ▸ Saturation (collapsed row)                                │
```

## 1.5 Golden Signal 1 — Traffic (la demande)

**Ce que ça mesure :** le niveau de demande que le système doit gérer.
Métriques principales : **requêtes par seconde** et **trafic réseau**.

```promql
# Débit de requêtes global (toutes routes, tous statuts)
sum(rate(http_requests_total[$__rate_interval]))

# Détail par route et par code HTTP
sum by (route, status) (rate(http_requests_total[$__rate_interval]))

# Trafic réseau reçu (octets/s) par instance (node_exporter)
sum by (instance) (rate(node_network_receive_bytes_total[$__rate_interval]))

# Trafic réseau émis (octets/s)
sum by (instance) (rate(node_network_transmit_bytes_total[$__rate_interval]))
```

**Panneaux :** un `Stat` « Req/s » avec sparkline, un `Time series` par route
(ou par code), une `Table` des top routes ; le réseau en `Time series` séparé
par instance.

### Le trafic dans le temps (data par temps)

**Data par temps** = tracer la métrique sur une plage temporelle plutôt qu'une
photo isolée. « 420 req/s » ne dit rien sans savoir si c'est normal, si ça
monte ou si ça vient de s'effondrer : le panneau de référence est le
**Time series**.

- **Axe X = temps**, **axe Y = débit** (unité `req/s` ou `bytes/s`) ; la requête
  est une *range query* : PromQL renvoie une série de points sur la plage
  sélectionnée, pas une valeur unique.
- **Chaque point = une fenêtre glissante** : `rate(...[$__rate_interval])`
  calcule le débit à chaque pas ; la fenêtre règle le compromis
  bruit/réactivité (5 min lisse, 1 min plus réactif, jamais sous ~4× le scrape
  interval).
- **Granularité** : garder le pas du panneau (`Max data points`,
  `Min interval`) cohérent avec la fenêtre `rate` ; des points trop nombreux
  pour la fenêtre donnent des escaliers ou des trous.
- **Légende, unité, échelle** : légende `{{route}}`, `{{status}}` ou
  `{{instance}}` ; unité `req/s` ; axe Y à partir de 0 pour un débit ; empiler
  (`Stack`) seulement pour une composition (répartition par route), pas pour
  comparer des totaux.
- **Comparer** : `offset 1w` / `offset 1d` ou le time shift de Grafana pour
  superposer la semaine dernière ; les annotations de déploiement expliquent
  une rupture de pente.
- **Stat vs Time series** : le `Stat` est une photo (dernier point / instant
  query) pour l'overview ; le `Time series` est l'évolution pour diagnostiquer.
  L'un ne remplace pas l'autre : « combien maintenant » vs « depuis quand et
  comment ».

```promql
# Time series : trafic par route sur la plage de temps du dashboard
sum by (route) (rate(http_requests_total[$__rate_interval]))

# Superposition avec la même heure la semaine dernière
sum(rate(http_requests_total[$__rate_interval] offset 1w))
```

**Ce qu'on cherche :**

- **Chute brutale** : panne en amont (load balancer, DNS, gateway), déploiement
  cassé, erreur de routage — parfois plus grave qu'une hausse d'erreurs, car
  les requêtes n'atteignent même plus le service.
- **Pic soudain** : campagne, bot, retry storm, trafic reporté d'une région ;
  à corréler avec la latence et la saturation.
- **Comparaison** : même heure la semaine dernière (`offset 1w`) ou tendance
  horaire, pour distinguer un pic normal d'une anomalie.
- **Répartition** : top routes, méthodes, environnements ; un trafic total
  stable peut cacher l'effondrement d'une route critique.

**Pièges :** le trafic total inclut souvent les healthchecks, les retries et
les assets statiques — filtrer ou ventiler par route ; `rate()` sur une fenêtre
trop courte donne des trous ; une baisse de trafic n'est pas « bonne pour le
serveur » si l'utilisateur ne peut plus envoyer ses requêtes.

## 1.6 Golden Signal 2 — Errors (le taux d'échec)

**Ce que ça mesure :** le pourcentage de requêtes qui échouent.
Métriques principales : **taux d'erreur** et **codes de statut HTTP**.

```promql
# Ratio d'erreurs 5xx (0..1)
sum(rate(http_requests_total{status=~"5.."}[$__rate_interval]))
/ sum(rate(http_requests_total[$__rate_interval]))

# Pourcentage d'erreurs 5xx par route
100 * sum by (route) (rate(http_requests_total{status=~"5.."}[$__rate_interval]))
    / sum by (route) (rate(http_requests_total[$__rate_interval]))

# Répartition par code HTTP (table)
sum by (status) (rate(http_requests_total[$__rate_interval]))
```

**Panneaux :** `Stat` « Error rate % » avec seuils vert/orange/rouge, `Time
series` 5xx vs 4xx vs total, `Table` des routes et codes les plus en erreur,
annotations des déploiements sur les courbes.

**Ce qu'on cherche :**

- **5xx** = erreur côté service (exception, dépendance HS, timeout, pool DB
  épuisé) ; **4xx** = erreur côté client (requête invalide, auth, route
  absente) — à suivre séparément, car un pic de 4xx peut révéler un client
  cassé ou un contrat d'API modifié.
- **Erreurs implicites** : une réponse `200` avec un contenu vide, périmé ou
  dégradé ne casse aucun compteur HTTP. Les capter avec des métriques métier
  (`orders_failed_total`, `checkout_success_total`) ou des sondes synthétiques
  ([[observability|SRE §12.2]]).
- **Ratio plutôt que total** : 100 erreurs/min ne veulent pas dire la même
  chose selon qu'on sert 1 000 ou 100 000 requêtes/min.
- **Alerte** : sur la consommation de l'error budget / burn rate
  ([[error-budget|SRE §14]]), pas sur un seuil brut.

**Pièges :** diviser par un trafic nul donne `NaN` ou « no data » — exiger un
trafic minimum avant d'alerter et gérer l'absence de données (`or vector(0)`
pour le numérateur) ; les retries peuvent masquer des erreurs vues par
l'utilisateur ; mesurer aussi au bord (load balancer, gateway), pas seulement
dans l'application.

## 1.7 Golden Signal 3 — Latency (le temps de réponse)

**Ce que ça mesure :** le temps nécessaire pour compléter une requête, **vu de
l'utilisateur**. La latence est une **distribution**, pas un chiffre unique :
certaines requêtes passent par le cache, d'autres attendent la base ou un
service externe. Métriques principales : **temps de réponse aux percentiles**
(p50, p90, p95, p99, p99.9) et **heatmaps de latence**.

**Analogie :** la **moyenne**, c'est le temps de trajet annoncé par le GPS ; le
**p99**, c'est le bouchon dans lequel tu es réellement coincé un vendredi soir.
Les deux décrivent la même route, mais seul le second dit ce que vivent les
utilisateurs les plus mal servis.

### Pourquoi les percentiles plutôt que la moyenne

Une moyenne est une **somme divisée par un nombre** : quelques requêtes très
lentes suffisent à la tirer vers le haut, et inversement une majorité de
requêtes lentes peut être « lissée » par une valeur moyenne rassurante. Les
latences sont **asymétriques** (longue traîne) : la moyenne ne représente
l'expérience de presque personne.

| 100 requêtes | Latence | Total |
|---|---|---|
| 95 requêtes | 100 ms | 9 500 ms |
| 5 requêtes | 10 s | 50 000 ms |
| **Moyenne** | **595 ms** | semble acceptable… |
| **p50 / p95** | **100 ms** | expérience typique / courante |
| **p99** | **10 s** | la queue lente est bien là (ici 5 % des requêtes) |

| Mesure | Ce que ça représente | À retenir |
|---|---|---|
| Moyenne | somme / nombre | sensible aux extrêmes ou lisse la queue ; jamais un SLI |
| p50 | médiane | expérience typique ; ignore la moitié lente |
| p90 / p95 | queue courante | ralentissements fréquents |
| p99 | queue extrême | SLO courant : 1 % des requêtes au-delà |
| p99.9 | queue très rare | nécessite du trafic et des buckets fins ; bruité à faible volume |

- **p99 = 500 ms signifie** : 99 % des requêtes sont ≤ 500 ms, et 1 % sont
  au-delà — pas « 99 % des requêtes prennent 500 ms ». Le percentile est une
  **borne**, pas une moyenne.
- **Ventiler** : par route, statut, instance, version, environnement. Un p99
  global peut cacher une route secondaire catastrophique noyée sous le trafic
  des routes rapides.
- **Séparer succès et erreurs** : une erreur peut échouer très vite (fail
  fast) et faire baisser la latence ; on mesure la latence des requêtes
  **réussies**. Les timeouts sont des erreurs, pas des requêtes rapides.
- **Jamais de moyenne de percentiles** : `avg(p99)` n'a aucun sens
  mathématique — on agrège les buckets par `le` puis on applique
  `histogram_quantile`. De même, une moyenne de moyennes n'est pas la moyenne
  globale.
- **Côté serveur vs côté utilisateur** : la métrique serveur ignore le réseau,
  DNS, TLS, la file d'attente du proxy et le rendu client. Les sondes
  synthétiques et les traces permettent de décomposer latence réseau, file,
  application, base de données ([[observability|SRE §9]]).
- **SLO** : exprimer la cible en percentile (ex. « 99 % des requêtes réussies
  en moins de 500 ms »), alerter sur le p99 et le burn rate, pas sur la
  moyenne.

### PromQL des percentiles

```promql
# p50, p90, p95, p99, p99.9 (toutes requêtes)
histogram_quantile(0.50, sum by (le) (rate(http_request_duration_seconds_bucket[$__rate_interval])))
histogram_quantile(0.90, sum by (le) (rate(http_request_duration_seconds_bucket[$__rate_interval])))
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[$__rate_interval])))
histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket[$__rate_interval])))
histogram_quantile(0.999, sum by (le) (rate(http_request_duration_seconds_bucket[$__rate_interval])))

# p99 par route
histogram_quantile(0.99, sum by (le, route) (rate(http_request_duration_seconds_bucket[$__rate_interval])))

# Latence des seules requêtes réussies (2xx)
histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket{status=~"2.."}[$__rate_interval])))

# Pour comparaison seulement : moyenne = rate(_sum) / rate(_count) — pas un SLI
sum(rate(http_request_duration_seconds_sum[$__rate_interval]))
/ sum(rate(http_request_duration_seconds_count[$__rate_interval]))
```

**Panneaux :** `Time series` p50/p90/p99 (une courbe par percentile, légende
claire, unité `s` ou `ms`), `Heatmap` de la distribution (une bande par bucket
`le`), `Stat` p99 avec le seuil SLO en référence.

### Heatmap : lire la distribution dans le temps

La **heatmap** ne trace pas une ligne de percentile : elle montre la
**distribution complète** des latences à chaque instant. Axe X = temps, axe Y =
tranche de latence (buckets `le`), couleur = **densité** (nombre ou débit de
requêtes dans ce bucket). Une colonne verticale = la distribution des requêtes
à cet instant.

```promql
# Heatmap : une bande par bucket de latence
sum by (le) (rate(http_request_duration_seconds_bucket[$__rate_interval]))
```

```text
latence
  ^
  |                    ░░          <- queue lente (p99)
  |          ░░      ░░░░
  |  ████████████████████████      <- bande typique (p50)
  +------------------------------> temps
```

| Motif dans la heatmap | Interprétation | Action |
|---|---|---|
| Bande unique, étroite et stable | distribution homogène, latence maîtrisée | surveiller p99 et SLO ; rien d'anormal |
| Bande qui monte progressivement | dégradation lente : saturation, fuite mémoire, base qui ralentit, charge croissante | corréler CPU/mémoire/queues, trafic et déploiements ; capacity planning |
| Deux bandes (ou plusieurs) parallèles | distribution bimodale : cache hit/miss, route rapide vs lente, deux versions, deux instances | ventiler par route/statut/instance/version ; traiter le chemin lent |
| Bande haute qui apparaît par intermittence | timeout, retry, dépendance externe lente, pause GC, contention | chercher timeout/retry dans le code, traces, logs, métriques de la dépendance |
| Ligne horizontale fixe (ex. 1 s ou 5 s) | timeout, retry, rate limiting, délai artificiel | vérifier timeouts client/serveur, proxy, base, sleep de test |
| Étalement vertical / bruit | forte variance : mélange de routes, GC, contention CPU/disque | ventiler par route/instance, croiser avec p99 et saturation |
| Trous / disparition de la bande | plus de trafic, scrape manquant, redémarrage, panne | vérifier `up`, trafic et erreurs ; ne pas lire comme une amélioration |
| Masse dans le bucket `+Inf` | latences au-delà de la plus grande borne | ajouter des buckets autour du SLO (ou exponentiels) ; sinon p99 faux |
| Bande qui s'épaissit vers le haut pendant un pic de trafic | saturation : la demande pousse la queue au-delà de la capacité | regarder Saturation (CPU, throttling, files) ; scaling, limite ou backpressure |

- **La couleur est un débit, pas une latence** : une bande plus brillante peut
  simplement signifier plus de trafic. Toujours comparer avec le panneau
  Traffic pour distinguer un pic de charge d'une vraie dégradation.
- **Une heatmap se lit avec les percentiles** : la heatmap montre *où* est la
  masse et *quelle forme* a la distribution ; les courbes p50/p99 donnent la
  tendance chiffrée à mettre en alerte.
- **Buckets** : Prometheus expose des buckets **cumulatifs** (`le` = ≤ borne) ;
  Grafana Heatmap (mode buckets) affiche la densité par tranche. Caler les
  bornes autour du SLO (50 ms, 100 ms, 250 ms, 500 ms, 1 s, 2 s…) ou utiliser
  des buckets exponentiels ; trop peu de buckets rendent le p99 grossier, trop
  de buckets coûtent en cardinalité.
- **`histogram_quantile` interpole** entre les bornes : le p99 est une
  approximation, pas une valeur exacte. Si le p99 tombe dans `le="+Inf"`, les
  buckets sont trop grossiers.

**Pièges :** ne jamais moyenner des p99 par instance (`avg(p99)`) — agréger les
buckets par `le` puis appliquer `histogram_quantile` ; un `Summary` ne
s'agrège pas entre instances ; `rate()` sur les buckets, pas sur un compteur
brut ; les percentiles sont approximatifs, pas exacts ; un trou dans la
heatmap n'est pas une amélioration.

## 1.8 Golden Signal 4 — Saturation (la marge restante)

**Ce que ça mesure :** le degré d'utilisation des ressources limitées du
système. Métriques principales : **utilisation CPU**, **mémoire** et **taux de
throttling** — plus les files d'attente, le disque, les connexions DB, les
workers. La saturation est le seul golden signal qui est une **cause** (ou un
indicateur avancé) : les trois autres montrent ce que l'utilisateur subit.

**Analogie :** la jauge de carburant et la température moteur : une consommation
élevée n'est pas encore une panne, mais quand la réserve passe sous le seuil ou
que le moteur chauffe, il faut agir **avant** la panne. Pour la saturation, on
combine trois lectures : le `Gauge` donne la photo, la `State timeline` donne
l'état dans le temps, le `Time series` détaillé explique la tendance et la
cause.

```promql
# CPU utilisé (%) par instance (node_exporter)
100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[$__rate_interval])))

# Mémoire disponible (%) par instance
100 * node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes

# Espace disque disponible (%) par montage
100 * (1 - node_filesystem_avail_bytes / node_filesystem_size_bytes)

# Throttling CPU d'un conteneur (ratio de périodes throttlées)
sum by (container) (rate(container_cpu_cfs_throttled_periods_total[$__rate_interval]))
/ sum by (container) (rate(container_cpu_cfs_periods_total[$__rate_interval]))

# Prévoir un disque plein dans les 4 prochaines heures
predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[6h], 4 * 3600) < 0
```

### CPU : utilisation, saturation et throttling

- **CPU utilisé (%)** = `100 * (1 - taux d'inactivité)`. Pour un conteneur,
  comparer l'usage à **sa limite** (quota CPU), pas au CPU du nœud : un
  conteneur peut être throttlé alors que le nœud est loin d'être plein.
- **Ventiler par mode** : `user` et `system` = travail réel ; `iowait` = attente
  disque (souvent un problème d'I/O, pas de CPU) ; `steal` = vol de temps par
  l'hyperviseur (VM voisine bruyante) ; `softirq`/`irq` = réseau ; `idle` =
  marge.
- **Ventiler par cœur** : une moyenne sur 8 cœurs à 50 % peut cacher un cœur à
  100 % (un thread chaud, un GC, un spin loop). Le `Time series` par `cpu`
  révèle ce déséquilibre.
- **Le throttling est le signal direct** : un ratio de périodes CFS throttlées
  strictement positif signifie que le conteneur a dépassé son quota et a été
  mis en pause, même si le CPU du nœud est bas. C'est souvent la cause d'une
  latence qui grimpe sans que le CPU global n'ait l'air chargé.

```promql
# CPU par instance et par mode (% de la capacité totale)
100 * avg by (instance, mode) (rate(node_cpu_seconds_total{mode!="idle"}[$__rate_interval]))

# CPU par cœur (%) — repérer un cœur saturé
100 * (1 - rate(node_cpu_seconds_total{mode="idle"}[$__rate_interval]))
```

### Mémoire : disponible, cache et limites

- **`MemUsed` brut est trompeur** : Linux utilise la RAM libre comme cache
  disque (`Cached`, `Buffers`), compté comme « utilisée » mais récupérable en
  cas de besoin. L'indicateur de marge est **`MemAvailable`** (ou le working set
  d'un conteneur comparé à sa limite).
- **Mémoire d'un conteneur** : le `working set` (mémoire réellement utilisée,
  cache inclus mais borné) face à `container_spec_memory_limit_bytes` ; à la
  limite, le noyau tue le processus (**OOM kill**) sans que le nœud entier ne
  manque de RAM.
- **Signes de saturation** : `MemAvailable` qui s'effondre, swap utilisé qui
  monte, pression mémoire (PSI), défauts de page majeurs, OOM kills. Une fuite
  mémoire se voit sur un `Time series` long (tendance monotone), pas sur un
  `Gauge` instantané.
- **Prévoir** : `predict_linear` sur la mémoire disponible ou le disque permet
  d'anticiper un épuisement avant l'incident (capacity planning).

```promql
# Mémoire détaillée (Time series) : disponible, cache, buffers, swap utilisé
node_memory_MemAvailable_bytes
node_memory_Cached_bytes
node_memory_Buffers_bytes
node_memory_SwapTotal_bytes - node_memory_SwapFree_bytes

# Conteneur : working set en % de la limite mémoire (si une limite est définie)
100 * sum by (container) (container_memory_working_set_bytes)
    / sum by (container) (container_spec_memory_limit_bytes > 0)
```

### State timeline : vérifier l'état de saturation

La `State timeline` transforme des valeurs continues en **états discrets** et
les empile en lignes (une par instance, conteneur ou service) sur l'axe du
temps. Pour la saturation, elle répond à : « quelles instances sont en
warning/critical, et depuis quand ? », « le throttling est-il intermittent ou
permanent ? », « l'état est-il resté rouge après le déploiement ? ».

```promql
# État CPU par instance (%) — seuils vert/jaune/rouge dans le panneau
100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[$__rate_interval])))

# État mémoire par instance (%) — attention : ici la valeur basse est mauvaise
100 * node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes

# État throttling par conteneur (ratio 0..1)
sum by (container) (rate(container_cpu_cfs_throttled_periods_total[$__rate_interval]))
/ sum by (container) (rate(container_cpu_cfs_periods_total[$__rate_interval]))
```

- **Configurer les états** : `Value mappings` (`OK` / `WARN` / `CRIT`) ou
  `Thresholds` ; pour une métrique « disponible » (mémoire libre), inverser la
  logique des couleurs (rouge en bas, vert en haut) ; gris pour `No value`.
- **Limiter les lignes** : filtrer par `$service` / `$env` / `$instance` et
  afficher les instances critiques plutôt que tout le parc ; activer
  `Merge equal consecutive values` pour compacter les longues périodes stables.
- **Comparer les panneaux** : la `State timeline` montre l'**historique d'état**
  (qui, quand, combien de temps), le `Gauge` la **valeur instantanée**, le
  `Time series` la **tendance et la cause**.

| Panneau | Répond à | Usage saturation |
|---|---|---|
| **Gauge** | quelle est la valeur maintenant ? | photo CPU / mémoire / disque d'une instance ou d'un service |
| **State timeline** | quel est l'état, et depuis quand ? | `OK` / `WARN` / `CRIT` par instance/conteneur, flapping, durée d'incident |
| **Time series** | comment ça évolue, et pourquoi ? | tendance longue, ventilation par mode/instance, corrélation, zoom |

### Time series détaillé : tendances et troubleshooting

Le `Time series` détaillé est l'outil d'**analyse de tendance et de
troubleshooting** : il montre l'évolution, la pente, les ruptures et permet de
ventiler par instance, mode, cœur ou conteneur. Pour la saturation, ne pas se
limiter à une courbe agrégée « CPU global » : superposer les dimensions utiles
et croiser avec les autres signaux.

```promql
# CPU par instance et par mode (user, system, iowait, steal…)
100 * avg by (instance, mode) (rate(node_cpu_seconds_total{mode!="idle"}[$__rate_interval]))

# CPU par cœur (repérer un cœur à 100 %)
100 * (1 - rate(node_cpu_seconds_total{mode="idle"}[$__rate_interval]))

# Disque : temps passé en I/O (%) par device
100 * rate(node_disk_io_time_seconds_total[$__rate_interval])

# Throttling conteneur (ratio) — le temps de pause dû au quota CPU
sum by (container) (rate(container_cpu_cfs_throttled_periods_total[$__rate_interval]))
/ sum by (container) (rate(container_cpu_cfs_periods_total[$__rate_interval]))
```

**Configuration du panneau :**

- **Légende** : `{{instance}}`, `{{container}}`, `{{mode}}`, `{{device}}` pour
  identifier chaque courbe ; **unité** cohérente (`%`, `bytes`, `s`).
- **Seuils** : lignes horizontales warning/critical sur le panneau ; la courbe
  qui franchit la ligne raconte la dégradation.
- **Annotations** : déploiements, changements de config, incidents — une
  rupture de pente ou un step se lit avec l'événement correspondant.
- **Comparaison** : `offset 1w` / time shift, ou plage longue (24 h, 7 j, 30 j)
  pour distinguer un pic ponctuel d'une dérive (fuite mémoire, saturation
  progressive, trafic qui augmente).
- **Zoom et crosshair** : partager le curseur entre panneaux (Traffic, Errors,
  Latency, Saturation) et zoomer sur la fenêtre de l'incident ; corréler la
  saturation avec la latence et le trafic au même instant.
- **Troubleshooting** : une `Gauge` rouge → ouvrir la `State timeline` pour
  identifier l'instance et le début → ouvrir le `Time series` détaillé
  (mode/cœur/conteneur) → confirmer avec logs/traces ou événements OOM/kube,
  puis décider (scale, limite, optimisation, capacity planning).

**Pièges :** `rate()` ne s'applique pas aux jauges ; une moyenne CPU sur tous
les cœurs masque un cœur saturé ; le throttling conteneur est un signal plus
direct que le CPU du nœud ; ne pas pager sur un CPU élevé sans impact
utilisateur — ticket ou alerte de capacité ([[monitoring|SRE §23]]) ;
`MemUsed` brut est trompeur (cache) — utiliser `MemAvailable` ou le working set
vs limite ; une `State timeline` sur tout le parc est illisible — filtrer ;
un `Time series` sans ventilation par mode/instance ne dit pas pourquoi.

## 1.9 Couleurs, seuils et panneaux d'état — vert, jaune, rouge

**Définition rookie :** le **color panelling** associe chaque valeur à un état
visuel : **vert** = sain / conforme au SLO, **jaune** = warning / marge en
tension, **rouge** = critical / impact utilisateur, **gris** = pas de donnée ou
état inconnu. En haut du dashboard, un **panel tout-en-un** (status overview
toujours visible) — souvent une `State timeline` complétée de `Stat` et de
`Gauge` — donne l'état des systèmes en un coup d'œil ; les rangées repliées
servent ensuite au diagnostic.

**Analogie :** les **feux tricolores** d'un carrefour : vert « circulez »,
jaune « ralentissez et surveillez », rouge « arrêtez, incident ». Un panneau
d'état est le feu tricolore du système : on ne doit pas avoir à lire douze
courbes pour savoir s'il est vert, jaune ou rouge.

### 1.9.1 Les trois couleurs et leur direction

- **Un sens unique partout** : vert = conforme au SLO, jaune = warning /
  marge qui se réduit, rouge = SLO violé ou impact utilisateur. Le gris ou le
  bleu neutre = pas de donnée / non évalué — ne jamais afficher un panneau sans
  données en vert.
- **La direction dépend de la métrique** : pour un taux d'erreur ou une
  latence, la valeur **monte** vers le rouge ; pour un taux de succès ou un
  budget restant, elle **descend** vers le rouge. Un même « 80 » n'a pas le
  même sens pour un CPU (jaune) et pour une disponibilité (rouge).
- **Seuils ancrés dans les SLO** : les bornes warning/critical reprennent la
  cible et la marge définies par le SLO / burn rate ; le rouge signifie
  « l'utilisateur souffre ou le budget brûle », pas « CPU à 80 % »
  ([[monitoring|SRE §23]], [[dashboard|SRE §15]]).
- **Accessibilité** : la couleur ne doit jamais être le **seul** porteur
  d'information (daltonisme, écran dégradé, impression) — ajouter le texte
  (`OK`, `WARN`, `CRIT`), l'icône, la valeur et son unité, et vérifier le
  contraste en niveaux de gris.
- **Cohérence** : mêmes seuils et mêmes couleurs pour un même signal sur tous
  les dashboards ; pas de rouge « décoratif » ni de vert permanent qui endort
  l'on-call.

Exemples de seuils (à recalibrer sur les SLO du service) :

| Signal | Vert | Jaune (warning) | Rouge (critical) | Sens |
|---|---|---|---|---|
| Taux d'erreur 5xx | < 0,1 % | 0,1 % – 1 % | > 1 % | monte vers le rouge |
| Latence p99 | < 300 ms | 300 – 500 ms | > 500 ms | monte vers le rouge |
| Budget d'erreur restant | > 50 % | 20 – 50 % | < 20 % | descend vers le rouge |
| Saturation (ressource) | marge > 40 % | marge 20 – 40 % | marge < 20 % ou throttling | monte vers le rouge |

### 1.9.2 Color panelling dans Grafana

- Dans Grafana, les seuils se configurent dans **Field config → Thresholds**
  (base verte, paliers jaune et rouge), puis **Color scheme → From
  thresholds** ; le **Color mode** choisit où la couleur s'applique : `Value`
  (texte coloré), `Background` (fond coloré, lisible de loin), `None` (aucune
  couleur). Pour un panneau d'état, `Background` + texte explicite est le plus
  lisible.
- **No value** : configurer l'absence de données en gris et afficher « no
  data » ; ne pas laisser Grafana peindre un panneau vide en vert.
- **Unités et noms** : toujours afficher l'unité (`%`, `req/s`, `ms`) et le nom
  du panneau ; un grand `0.01` sans unité ne dit rien.
- **Value mappings** (pour les états discrets, notamment `State timeline`) :
  mapper `1` → `UP` (vert), `0` → `DOWN` (rouge), `-1` → `UNKNOWN` (gris) ;
  pour des états textuels, mapper directement `OK` / `DEGRADED` / `DOWN`.
- **Palettes par défaut** (rainbow/spectrum) : à éviter pour les jauges, elles
  ne portent pas de sens ; préférer des seuils explicites et une palette
  accessible.
- **Dashboards versionnés** : les seuils font partie du JSON relu en review,
  comme le code ([[observability|SRE §35.2]]).

### 1.9.3 Le panel tout-en-un : voir l'état des systèmes en un regard

Le **status overview** (rangée toujours visible en haut du dashboard, ou
« panel tout-en-un ») répond en moins de 5 secondes à : « le système est-il
vert, jaune ou rouge — et où ? ». Il combine trois panneaux complémentaires :

| Panneau Grafana | Ce qu'il montre | Usage idéal | Piège |
|---|---|---|---|
| **State timeline** | l'état de plusieurs séries dans le temps, en bandes colorées | voir d'un coup quels services/instances sont `UP` / `DOWN` / `DEGRADED` et quand l'état a changé | trop de lignes = illisible ; sans légende ou valeurs, la couleur ne dit pas quel état |
| **Gauge** | une valeur unique sur une échelle avec seuils | saturation / avancement : CPU, mémoire, disque, budget restant, taux d'erreur | ne montre pas la tendance ; échelle min/max et seuils explicites obligatoires |
| **Stat** (ex-`Singlestat`) | un grand chiffre coloré, avec sparkline optionnelle | KPI instantanés : req/s, error rate %, p99, SLO compliance, instances `UP` | sans nom, unité ni fenêtre temporelle, un grand chiffre est ambigu |

#### State timeline panel

Une ligne par service/instance, le temps en colonnes, chaque case colorée par
l'état. C'est le panneau idéal pour répondre à « qui est tombé, et depuis
quand ? » — par exemple le rollout d'un déploiement, une instance qui flappe,
ou un service dégradé pendant que les autres restent verts.

```promql
# État de chaque instance (1 = UP, 0 = DOWN)
up{job="api"}

# État d'erreur agrégé par service (à colorer par seuils)
sum by (service) (rate(http_requests_total{status=~"5.."}[$__rate_interval]))
/ sum by (service) (rate(http_requests_total[$__rate_interval]))
```

- Configurer les **Value mappings** (`1` → `UP` vert, `0` → `DOWN` rouge) ou
  les **Thresholds** ; activer **Merge equal consecutive values** pour
  compacter les périodes stables.
- Limiter le nombre de lignes : filtrer avec les variables `$service` /
  `$env`, afficher les instances ou les services critiques, pas tout le parc.
- La `State timeline` raconte l'**historique d'état** ; pour la valeur
  instantanée, préférer un `Stat` ou un `Gauge`.

#### Gauge panel

Une valeur unique sur une jauge (radiale ou linéaire) avec un min/max et des
seuils colorés. Parfait pour les ressources qui ont une limite naturelle :
CPU %, mémoire %, disque %, budget restant, taux d'erreur.

```promql
# Gauge : taux d'erreur 5xx (%)
100 * sum(rate(http_requests_total{status=~"5.."}[$__rate_interval]))
    / sum(rate(http_requests_total[$__rate_interval]))

# Gauge : CPU utilisé (%) par instance
100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[$__rate_interval])))
```

- Fixer **Min** et **Max** (souvent `0` et `100` pour un pourcentage) et
  afficher les seuils ; un gauge sans échelle fixe ou sans unité est
  ininterprétable.
- Un gauge ne montre **pas** de tendance : pour « depuis quand ça monte ? »,
  utiliser un `Time series` ou la sparkline d'un `Stat`.

#### Single stat panel (Stat)

Le panneau `Stat` (historiquement appelé `Singlestat`) affiche un grand
chiffre, coloré par seuils, avec en option une **sparkline** / un graphe de
tendance. C'est le panneau des KPI de tête : req/s, error rate %, p99, SLO
compliance, nombre d'instances `UP`.

```promql
# Stat : requêtes par seconde
sum(rate(http_requests_total[$__rate_interval]))

# Stat : instances UP
sum(up{job="api"})

# Stat : p99 (ms)
1000 * histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket[$__rate_interval])))
```

- Toujours préciser le **nom**, l'**unité**, le nombre de décimales et la
  fenêtre temporelle (instantané ou `last_over_time`) ; activer la
  sparkline/area pour donner la tendance sans ajouter un panneau.
- Pour plusieurs séries ou une distribution, préférer `Time series`, `Table`
  ou `Heatmap` ; le `Stat` est fait pour un chiffre clé (ou une petite liste
  répétée avec `Repeat by variable`).

#### Composition du status overview

```text
Status overview (toujours visible en haut du dashboard)
┌─ State timeline : api-1, api-2, api-3 (UP / DOWN) ──────────┐
├─ Stat : Req/s · Error rate % · p99 · SLO compliance          │
└─ Gauge : CPU % · Mémoire % · Disque % · Budget restant %     ┘
```

- La `State timeline` répond à **où** (quelle instance/service décroche) ;
  les `Stat` donnent l'**ampleur** (combien, quel taux, quelle latence) ;
  les `Gauge` montrent la **marge** restante.
- Ce status overview est le **panel tout-en-un** du dashboard : il reste
  visible, puis on ouvre les rangées repliées `Traffic`, `Errors`, `Latency`
  et `Saturation` pour diagnostiquer la cause.
- Si la place manque : une `State timeline` (une ligne par service) + trois
  `Stat` (trafic, erreurs, p99) + deux `Gauge` (CPU, mémoire) suffisent déjà
  à couvrir l'essentiel.

## 1.10 Le dashboard Grafana : rangées repliées et bonnes pratiques

Le dashboard se lit en deux niveaux : un **status overview** toujours visible
(panel tout-en-un, §1.9.3), puis les **quatre rangées repliées** `Traffic`,
`Errors`, `Latency`, `Saturation` pour le diagnostic.

Dans Grafana, une **row** est un conteneur logique de panneaux. **Collapsed
row** = la rangée est repliée par défaut (seul son titre reste visible) ; un
clic sur le titre l'ouvre pour enquêter. C'est le bon compromis : un écran
d'overview lisible en 5 secondes, et les détails à un clic.

Les rangées du dashboard Golden Signals :

| Rangée Grafana | Question | Panneaux | Métriques |
|---|---|---|---|
| **Status overview (toujours visible)** | l'état est-il sain, et où ? | State timeline, Stat, Gauge | `up`, req/s, error rate, p99, CPU, RAM, SLO |
| **Traffic (collapsed row)** | quelle demande le système gère-t-il ? | Stat Req/s, Time series par route, Table top routes | requêtes/s, trafic réseau |
| **Errors (collapsed row)** | quel pourcentage de requêtes échoue ? | Stat Error %, Time series par code, Table routes en erreur | taux d'erreur, codes HTTP |
| **Latency (collapsed row)** | combien de temps prennent les requêtes ? | Time series p50/p90/p99, Heatmap, Stat p99 | percentiles, distribution |
| **Saturation (collapsed row)** | quelle est l'utilisation des ressources ? | Gauge CPU/RAM, Time series throttling, Table instances | CPU, mémoire, throttling |

**Bonnes pratiques :**

1. **Status overview toujours visible** en haut : State timeline, Stat (req/s,
   error rate, p99) et Gauge (CPU, mémoire), plus SLO compliance et error
   budget — le reste en rangées repliées.
2. **Variables** : `$service`, `$env`, `$instance`, `$__rate_interval` — un
   dashboard réutilisable au lieu de dix copies.
3. **Ordre symptômes → causes** : Traffic, Errors, Latency puis Saturation ;
   chaque rangée répond à une question, chaque panneau à une sous-question.
4. **Seuils liés aux SLO** : pas de « CPU 80 % = rouge » arbitraire ; le rouge
   signifie impact utilisateur ou budget consommé ; couleurs vert/jaune/rouge
   cohérentes et accessibles (§1.9).
5. **Annotations** : déploiements, incidents, changements de config — une
   courbe qui grimpe à 14 h se lit avec le déploiement de 14 h.
6. **Liens runbooks** : chaque panneau d'alerte mène à l'action à faire
   ([[dashboard|SRE §15]]).
7. **Dashboards versionnés** : JSON dans le repo, reviewé comme du code
   ([[observability|SRE §35.2]]).

## 1.11 Pièges rookie

| Piège | Réalité |
|---|---|
| « Une métrique est un chiffre isolé » | Non : nom + labels + timestamp + valeur = série temporelle ; chaque combinaison de labels crée une série (attention à la cardinalité) |
| « Counter et gauge, c'est pareil » | Non : un counter monte toujours (et reset au redémarrage) → `rate` / `increase` ; une gauge monte et descend → valeur brute ou `avg_over_time` |
| « `rate()` marche sur une jauge » | Non : `rate()` s'applique aux counters ; pour une jauge, utiliser `avg_over_time`, `delta`, `deriv` ou la valeur brute |
| « `irate()` est meilleur car plus réactif » | Non : `irate` ne regarde que 2 points et oscille ; `rate` sur une fenêtre assez longue pour les dashboards et les alertes |
| « Une fenêtre `rate` de 10 s suffit » | Non : prévoir au moins ~4 intervalles de scrape (1 min pour 15 s) ; dans Grafana, `$__rate_interval` gère ça |
| « La moyenne de latence suffit » | Non : 95 requêtes à 100 ms + 5 à 10 s donnent une moyenne de 595 ms alors que le p99 est à 10 s ; privilégier p50/p90/p95/p99 + heatmap, et séparer succès et erreurs |
| « p99 = 500 ms veut dire que 99 % des requêtes prennent 500 ms » | Non : 99 % des requêtes sont ≤ 500 ms et 1 % sont au-delà ; le percentile est une borne, pas une moyenne |
| « On peut moyenner les p99 par instance » | Non : agréger les buckets par `le` puis appliquer `histogram_quantile` ; jamais `avg()` sur des quantiles |
| « `histogram_quantile` donne un p99 exact » | Non : c'est une approximation entre bornes ; caler les buckets autour du SLO et vérifier que le p99 ne tombe pas dans `+Inf` |
| « Une heatmap est une courbe de percentile » | Non : c'est la distribution complète (temps × buckets × densité) ; elle révèle les bandes bimodales, les timeouts fixes et les trous |
| « Un trou ou une bande plus sombre dans la heatmap = amélioration » | Non : un trou = absence de trafic, scrape manquant ou panne ; une bande plus brillante = souvent plus de débit ; croiser avec Traffic et `up` |
| « Le p99 suffit à tout diagnostiquer » | Non : la heatmap et la ventilation par route/statut/instance expliquent la forme de la distribution et la cause |
| « Erreur = 5xx seulement » | Non : 4xx = erreur client, 5xx = erreur serveur, et les 200 dégradés sont des erreurs implicites (métriques métier, sondes synthétiques) |
| « Un ratio d'erreurs sans trafic est fiable » | Non : dénominateur nul → `NaN` / no data ; exiger un trafic minimum et gérer l'absence de données (`or vector(0)`) |
| « CPU à 80 % = saturation » | Non : utilisation ≠ saturation ; regarder throttling, files d'attente, OOM, latence ; la saturation est le manque de marge |
| « La mémoire utilisée (`MemUsed`) est le bon indicateur » | Non : Linux compte le cache récupérable comme utilisé ; regarder `MemAvailable` ou le working set vs la limite, swap/PSI/OOM |
| « CPU global bas = pas de saturation » | Non : un cœur saturé, un conteneur throttlé ou un `iowait` élevé n'apparaissent pas forcément dans la moyenne ; ventiler par cœur, mode et conteneur |
| « Le throttling CPU est un détail » | Non : un conteneur throttlé est mis en pause malgré un nœud peu chargé ; c'est souvent la cause directe de la latence |
| « Un State timeline ne sert qu'aux UP/DOWN » | Non : il montre aussi les états de saturation `OK` / `WARN` / `CRIT` par instance/conteneur, le flapping et la durée d'un incident |
| « Un Time series agrégé suffit à diagnostiquer » | Non : ventiler par instance/mode/cœur/conteneur, croiser avec trafic/latence/erreurs et annotations de déploiement |
| « Un Gauge suffit pour surveiller la saturation » | Non : le Gauge est une photo ; la tendance (fuite mémoire, saturation progressive) se lit sur un `Time series` long |
| « Prometheus stocke les logs » | Non : Prometheus = métriques (TSDB) ; logs → Loki, traces → Tempo/Jaeger ; les dimensions infinies vont dans logs/traces |
| « Un dashboard tout vert rassurant » | Non : sans seuils SLO, fraîcheur des données, annotations et runbooks, il peut mentir ou endormir l'on-call |
| « La couleur suffit pour communiquer l'état » | Non : ajouter texte, icône, valeur et unité ; penser daltonisme, contraste et impression en niveaux de gris |
| « Vert = bon et rouge = mauvais dans le même sens partout » | Non : la direction dépend de la métrique (erreur/latence montent vers le rouge, succès/budget descendent vers le rouge) ; définir les seuils par panneau |
| « Un Gauge montre une tendance » | Non : c'est une photo instantanée ; l'évolution se lit sur un `Time series` (ou la sparkline d'un `Stat`) |
| « Un State timeline avec 50 lignes est lisible » | Non : filtrer par service/environnement, limiter les lignes, mapper les états (`UP` / `DOWN`) et fusionner les valeurs consécutives égales |
| « Un Stat sans unité ni fenêtre est clair » | Non : afficher nom, unité, seuil et période ; sans contexte, un grand chiffre trompe |
| « Le panel tout-en-un remplace les rangées détaillées » | Non : le status overview donne l'état et l'ampleur ; les rangées repliées expliquent la cause (traffic, errors, latency, saturation) |
| « Un panneau sans données est vert » | Non : configurer `No value` en gris et afficher « no data » ; l'absence de données est un signal à part entière |

## 1.12 En une ligne

> **En une ligne :** une métrique est une série temporelle nommée et étiquetée (counter, gauge, histogram, summary) que Prometheus scrape et que PromQL interroge ; Grafana la lit dans le temps (`Time series`, `rate`, `$__rate_interval`) et l'affiche avec des seuils vert/jaune/rouge cohérents — un status overview tout-en-un (`State timeline` + `Gauge` + `Stat`) donne l'état des systèmes d'un coup d'œil, puis les rangées repliées Traffic (req/s, réseau), Errors (% et codes HTTP), Latency (percentiles p50/p90/p99 plutôt que moyenne, heatmap des distributions) et Saturation (CPU, mémoire, throttling — State timeline pour l'état, Time series détaillé pour tendances et troubleshooting) expliquent le pourquoi.

---

**Liens :** [[monitoring|SRE §7 — Golden Signals]] · [[observability|SRE §16 et §35 — PromQL, Prometheus & Grafana]] · [[dashboard|SRE §15 — Dashboard SLO]]
