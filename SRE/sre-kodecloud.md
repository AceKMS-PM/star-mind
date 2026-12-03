---
tags: [sre, kodecloud, reliability, devops, index]
---

# SRE — Site Reliability Engineering (cours KodeCloud)

> **Définition rookie :** le SRE (Site Reliability Engineering) est la discipline qui applique les **principes du génie logiciel** à la **fiabilité des systèmes**. Né chez Google, le SRE considère l'exploitation (ops) comme un problème logiciel à automatiser. Objectif : construire des systèmes **fiables, scalables et maintenables** sans noyer l'équipe sous les tâches manuelles.

**Analogie :** le SRE, c'est le **mécanicien de course** d'une équipe de F1. Il ne conduit pas la voiture (c'est le dev), mais il s'assure qu'elle ne casse pas en course, qu'elle est rapide, et qu'on peut la réparer en 2 secondes au stand. Il automatise tout ce qui peut l'être pour se concentrer sur l'amélioration.

---

## Les fiches du cours

| Fiche | Contenu |
|-------|---------|
| [[sli-slo-framework]] | SLO, framework SLI/SLO/SLA, types de SLI, établir les cibles |
| [[error-budget]] | 100 % impossible, seuils 50/75/100 %, politiques |
| [[monitoring]] | symptômes vs causes, golden signals, seuils warning/critical, alert design, burn rate (SLO-based alerting), routing & escalation |
| [[observability]] | observabilité, instrumentation, synthetic monitoring, PromQL, Grafana & Prometheus |
| [[dashboard]] | designer un dashboard SLO/SLI |
| [[incidents]] | comment un service casse, détection, réponse, priorités P0–P3, post-mortem blameless, RCA |
| [[incident-response]] | on-call, playbooks, modèle IMAG (3Cs, IC/CL/OL, cycle de vie) |
| [[system-design]] | simplicité, blast radius, dépendances (circuit breaker, fallback, bulkhead), chaos engineering + CMM Netflix |
| [[change-deployment]] | change management, Blue-Green/Canary/Feature flags, politique de change, production readiness, config management, CI/CD |
| [[capacity-planning]] | resource measurement, forecasting, seuils, ajustement up/down |
| [[sre-teams]] | centralized, embedded, consulting, hybrid |

---

## 0. Core Principles — la synthèse (frameworks → pratiques)

Récapitulatif des principes fondamentaux vus depuis le framework SLI/SLO/SLA :

| # | Principe | En une phrase |
|---|----------|---------------|
| 1 | **SLI / SLO / SLA** | SLI = métrique de l'expérience utilisateur ; SLO = cible interne sur le SLI ; SLA = engagement contractuel avec pénalités (SLA < SLO, toujours une marge). |
| 2 | **100 % impossible** | Ne jamais viser 100 % d'uptime : gérer le **risque** via l'error budget, pas la perfection. |
| 3 | **Error budget = arbitrage** | Budget disponible → ships et changes ; budget épuisé → freeze, focus stabilité. Décision data-driven, pas dev vs ops. |
| 4 | **SRE = software engineering sur la fiabilité** | Automatiser les ops, mesurer, décider data-driven, apprendre des incidents. |
| 5 | **SLE = fiabilité comme product feature** | Concilier fiabilité et expérience utilisateur : ce que l'utilisateur perçoit compte autant que la technique. |
| 6 | **Toil through automation** | Le toil (manuel, répétitif, automatisable) est l'ennemi ; max 50 % du temps, le reste en ingénierie ; simplifier avant d'automatiser. |
| 7 | **Monitoring = symptômes, pas causes** | Page sur les symptômes (ce que vit l'utilisateur), tickets sur les causes ; mesurer du point de vue utilisateur (blackbox + whitebox). |
| 8 | **4 Golden Signals** | Latency, Traffic, Errors, Saturation : les 4 symptômes à surveiller sur tout service, avec des seuils liés aux SLO. |
| 9 | **Incidents → Post-mortems blameless** | Chaque incident devient une amélioration systémique : rollback rapide, post-mortem sans blâme, action items suivies. |
| 10 | **Simplicity** | La complexité se déplace, elle ne disparaît pas : la porter dans le système, pas sur l'utilisateur. Ordre de résolution : 1) supprimer le problème, 2) utiliser l'existant, 3) ajouter de la complexité seulement si valeur ajoutée ET nécessaire. |
| 11 | **Observability** | Monitoring = questions connues ; observabilité = explorer l'imprévu via métriques + logs + traces (3 piliers complémentaires). |
| 12 | **Modèles d'équipe** | Centralized (expertise/cohérence), embedded (proximité), consulting (échelle/transfert), hybrid (pragmatisme) — objectif commun : rendre l'organisation fiabiliste. |
| 13 | **Types de SLI** | Availability (ça marche ?), latency (vitesse, p99), error (correcte, y compris implicite), throughput (échelle), saturation (marge restante) — des ratios mesurés côté utilisateur. |
| 14 | **Instrumentation + Synthetic** | Instrumenter = poser des capteurs dans le code (whitebox, pourquoi) ; synthétique = simuler l'utilisateur de l'extérieur (blackbox, ça marche vraiment ?). Les deux rendent les SLI mesurables. |
| 15 | **Établir les SLOs** | Trop haut = freeze + moins de features ; trop bas = trop de changes + instabilité. La cible vient des attentes clients, de la criticité du service, des données mesurées et des concurrents. |
| 16 | **Error budget policies** | 50 % consommé → ralentir features, pencher reliability ; 50–75 % → tests (même manuels) + investigation ; 75 % → minimiser les dégâts ; 100 % → fin des improvements, 100 % maintenance/reliability jusqu'à récupération. |
| 17 | **Dashboard SLO/SLI** | Vue utilisateur d'abord : SLO compliance + SLI + success rate du jour en haut, budget (total, burn rate, projection) au milieu, causes en bas ; couleurs sémantiques réservées, labels, liens runbooks, annotations. |
| 18 | **PromQL (rate, sum)** | rate = vitesse d'un counter, sum = agréger les instances (by/without), histogram_quantile = percentiles ; avec / et offset, les briques de tous les SLI, burn alerts et dashboards. |
| 19 | **Blast radius** | Tout casse — le design décide où et combien : cloisons (bulkheads), circuit breakers, timeouts, cellules, canary, feature flags pour limiter la portée d'une défaillance. |
| 20 | **Dependency management** | Circuit breaker (couper après N échecs, tester en semi-ouvert), fallback/graceful degradation (répondre moins plutôt que rien : cache → défaut statique → rejet propre), bulkhead (pools séparés, limites de concurrency) + timeouts et retries budgétisés. |
| 21 | **Change management** | ~70 % des incidents sont causés par un changement : changer petit et souvent, canary/gradual rollout, feature flags (kill-switch), vérifier avant/après (golden signals, sondes), registre des changes, freeze si budget épuisé, tester les rollbacks. |
| 22 | **Stratégies de déploiement** | Blue-Green = switch instantané sur deux envs (coût : infra doublée) ; Canary = exposé par paliers avec mesure (rayon contrôlé) ; Feature flags = déployer sans exposer (kill-switch) — combinables. |
| 23 | **Monitoring du déploiement** | Pendant : canary vs stable, golden signals, sondes, business metrics ; déclencheurs de rollback définis AVANT ; après : vigilance renforcée 1–2 h, annotations dashboards, jobs différés. |
| 24 | **Politique de change** | Matrice low/medium/high : chaque niveau définit fenêtre horaire, raison tracée, approbation (non / lead / lead+owner, 2 pour high), méthode (canary obligatoire sur medium+), vigilance, post-mortem requis ; freeze annoncés (budget épuisé, pic métier, incident) avec porte de secours pour les fixs de fiabilité. |
| 25 | **Capacity planning** | Mesurer les ressources (par composant, au pic), caractériser la charge (patterns, profils, unité de capacité), prévoir la croissance (scénarios, lead time), gérer les seuils (<70 % surveiller, >80 % agir) et ajuster dans les deux sens (scale up/down, autoscaling cadré, réduction délibérée). |
| 26 | **Thresholds & alerts** | Deux niveaux : warning (asynchrone, ticket, prévenir) et critical (page, en minutes, agir) — seuils ancrés dans le SLO/la baseline, durées conditionnelles pour éviter le picotage, action écrite d'avance (ack → impact → stabiliser → diagnostiquer → résoudre → documenter). |
| 27 | **Incident response (on-call + playbooks)** | On-call : primaire/backup/IC, rotation, handover écrit, escalade automatique en chaîne. Playbook : trigger condition, impact, étapes numérotées copiables, liens dashboards, critères d'escalade + contacts, critères de recovery — testé en game day, mis à jour après chaque incident. |
| 28 | **Priorités d'incident** | P0 down pour tous / données en danger (page + IC + freeze + post-mortem), P1 clé dégradée pour beaucoup sans contournement (page, heures), P2 certains avec contournement (heures ouvrées), P3 backlog ; en cas de doute prendre le plus élevé et réévaluer en continu. |
| 29 | **Alert design** | Filtre actionnable (le receveur peut agir et sait quoi — sinon ticket/info) ; symptômes pagés, causes en ticket (exception : lead time court) ; alerte unique enrichie (dashboard, playbook), conditionnée dans le temps, testée et recalibrée. |
| 30 | **SLO-based alerting** | On alerte sur le burn rate (= erreur actuelle / budget toléré), pas sur des seuils techniques : paliers 14.4×/6× → page, 3×/1× → ticket, chacun validé sur deux fenêtres (courte + longue) contre le picotage. |
| 31 | **Alert routing & escalation** | L'alerte suit : routing par ownership + sévérité vers le schedule de l'équipe (jamais vers une personne), puis escalade automatique à délais fixes si non-ack/non-résolu — silences de maintenance, déduplication, chaîne testée. |
| 32 | **IMAG (Incident Management At Google)** | Dérivé de l'ICS (pompiers) : les 3Cs (coordinate, communicate, control) portés par la hiérarchie IC → CL + OL ; cycle en 5 phases (déclarer → mitiger → investiguer → résoudre → post-incident) ; communication centralisée en war room ; mitigation ≠ resolution. |
| 33 | **Post-mortem blameless** | Analyse écrite sous 48 h, sans coupable : une erreur humaine = défaut de système. Structure : résumé, impact, timeline (TTD/TTM/MTTR), 5 whys, bien/mal, chance, action items avec owner + deadline ; langage impersonnel, leçons diffusées, « erreur humaine » en conclusion = analyse inachevée. |
| 34 | **Root Cause Analysis** | 6 étapes : définir le problème (sans hypothèse), collecter les données (fenêtre large, ce qui n'a PAS changé), identifier les facteurs (trigger + conditions, 5 whys, fishbone), la racine (« disparaît-elle → le problème disparaît ? »), solutions (corrective/préventive/détective), implémenter + surveiller la récurrence. |
| 35 | **Production readiness** | Checklist avant livraison : dépendances, tests de charge (pic + durée), smoke tests E2E, observabilité, rollback testé ; et l'évaluation du risque si ça casse : ce qui casse (blast radius), temps de fix (rollback vs hotfix), impact utilisateur, impact business — la grille go/no-go. |
| 36 | **Config management** | La config voyage par le pipeline : validée en repo (config as code, schema, secrets au coffre) → build + tests en dev → image conteneur immuable (digest) → staging (smoke + sondes) → prod (même artefact promu, canary/flags) ; jamais de modif à la main en prod, drift détecté, rollback = image N-1 + config N-1. |
| 37 | **CI/CD pipeline** | CI à chaque commit : lint → build (artefact immuable) → tests → validation config/sécurité → artefact versionné. CD : promotion dev → staging → prod via **gates écrites d'avance** (tests, sondes, SLI), canary/flags, rollback automatique ; pipeline rapide, déterministe, as code — elle exécute la politique de change et peut geler si budget épuisé. |
| 38 | **Grafana & Prometheus** | Prometheus : pull model (scrape /metrics), TSDB à labels, exporters, pushgateway pour les batchs, Alertmanager pour le routage ; Grafana : data sources + panels (time series, stat, gauge, heatmap), variables, annotations de déploiements, dashboards as code ; pièges : cardinalité, cible down = données manquantes, rétention. |
| 39 | **Chaos engineering** | Injecter volontairement des défaillances pour prouver la récupération : steady state mesuré → hypothèse → injection à rayon minimal avec abort switch → observation → action items. Types : pod kill, resource exhaustion, dépendance cassée, réseau, chaos de déploiement, game days. Règles : rayon croissant, jamais aux heures critiques, staging puis prod. |
| 40 | **Chaos Maturity Model (Netflix)** | Un plan 2D, pas une échelle : sophistication (élémentaire → expert : chaos continu intégré CI/CD) × adoption (dans l'ombre → attente culturelle). Sophistication sans adoption = projet de science ; adoption sans sophistication = dangereux ; ne jamais sauter d'étapes. |

**Le fil rouge :** tout est mesuré **du point de vue de l'utilisateur**, arbitré par l'**error budget**, et amélioré en **boucle** (mesurer → détecter → répondre → apprendre → durcir).

---

## 2. SRE — Site Reliability Engineering

**Définition :** le SRE est comme l'**ingénierie logicielle appliquée à la fiabilité des systèmes**. On traite l'exploitation (ops) comme un problème logiciel à automatiser.

- **Objectif** : s'assurer que les systèmes **fonctionnent, servent** et restent fiables **à travers les changements** (déploiements, montée en charge, incidents).
- **Approche** : automatiser le toil (travail manuel répétitif), mesurer avec des SLI/SLO, prendre des **décisions data-driven** pour améliorer la fiabilité.
- **Boucle d'amélioration** : incidents → post-mortems (blameless) → actions correctives → systèmes plus fiables.

**Principes clés :**
1. **Mesurer** la fiabilité (SLI/SLO).
2. **Automatiser** le toil.
3. **Gérer** l'error budget (trade-off vitesse vs fiabilité).
4. **Apprendre** des incidents (post-mortems blameless).

### Toil through automation

**Toil (définition Google SRE) :** travail manuel, répétitif, automatisable, sans valeur durable, qui croît proportionnellement au service. C'est l'ennemi n°1 du SRE.

**Critères pour identifier le toil** (un travail est du toil s'il est) :
- **Manuel** : une personne exécute une action à la main.
- **Répétitif** : même action encore et encore.
- **Automatisable** : une machine pourrait le faire.
- **Tactique** : interruption réactive, pas de stratégie derrière.
- **Sans valeur durable** : une fois fait, il ne reste rien d'utile.
- **Croissant avec la croissance** : plus de service = plus de toil.

**Pourquoi l'automatiser :**
- Libère du temps pour l'**ingénierie** (features, architecture, fiabilité).
- Réduit les **erreurs humaines** (cause majeure d'incidents).
- Rend le travail **scalable** : la taille du service peut croître sans que l'effort humain croisse pareil.
- Améliore la **rétention** : les ingénieurs quittent les jobs de toil.

**La règle des 50 % :** une équipe SRE ne devrait passer que ~50 % de son temps (max) sur du toil/opérations ; l'autre moitié en **développement** (automatisation, outils, fiabilité). Si le toil dépasse, on escalade : refuser les tickets de toil, rediriger vers les équipes produit.

**Hiérarchie de l'automatisation (du pire au mieux) :**
1. Toil manuel (fait à la main à chaque fois).
2. Automation **aidée** : scripts lancés à la main.
3. Automation **orchestrée** : pipeline déclenché, humain valide.
4. **Auto-remédiation** : le système détecte et corrige seul (self-healing).

> **Piège :** automatiser un processus **cassé** ne fait qu'accélérer le chaos. Simplifier d'abord, automatiser ensuite. Et ce n'est pas parce qu'on peut tout automatiser qu'il le faut : automatiser ce qui est fréquent, répétitif et à faible jugement.

---

## 3. SLE — Service Level Experience

**Définition :** le SLE **concilie fiabilité et expérience utilisateur** en faisant de la fiabilité un **product feature** (fonctionnalité produit), pas juste un objectif technique.

- L'utilisateur ne voit pas les SLI/SLO : il voit la **rapidité**, la **disponibilité** et la **fluidité** de l'application.
- Le SLE intègre la fiabilité dans la **roadmap produit** : une feature n'est pas « livrée » si elle dégrade l'expérience (latence, erreurs).
- **Trade-off** : parfois sacrifier une feature (vitesse de dev) pour préserver l'expérience (fiabilité).

> **SRE = fiabilité technique. SLE = fiabilité perçue par l'utilisateur.** Les deux doivent avancer ensemble.

---

## Structure du cours (à remplir au fil de l'avancement)

### Module 1 — Fondamentaux SRE
- [ ] Qu'est-ce que le SRE (vs DevOps)
- [ ] SLI / SLO / SLA / Error Budget
- [ ] SLE — Service Level Experience
- [ ] Toil (travail manuel répétitif) et élimination
- [ ] Monitoring vs Observability
- [ ] Incidents & Post-Mortems blameless

### Module 2 — Fiabilité et disponibilité
- [ ] Calcul de la disponibilité (nines)
- [ ] Error budget et politiques
- [ ] Post-mortem et culture blameless
- [ ] Chaos engineering (bases)

### Module 3 — Observabilité
- [ ] Les 3 piliers : métriques, logs, traces
- [ ] Golden signals (latence, trafic, erreurs, saturation)
- [ ] Alerting et on-call
- [ ] Dashboards et runbooks

### Module 4 — Automatisation et opérations
- [ ] Infrastructure as Code (IaC)
- [ ] CI/CD et déploiements progressifs (canary, blue/green)
- [ ] Gestion de la capacité et planification
- [ ] Incident response et gestion de crise

### Module 5 — Pratiques avancées
- [ ] SLO-based alerting
- [ ] Load balancing et haute disponibilité
- [ ] Disaster recovery et backups
- [ ] Performance et tuning

---

## Glossaire (à compléter)

| Terme | Définition courte |
|-------|-------------------|
| **SLI** | Service Level Indicator — métrique de fiabilité (ex. % requêtes réussies) |
| **SLO** | Service Level Objective — cible sur le SLI (ex. 99.9 %) |
| **SLA** | Service Level Agreement — contrat avec pénalités |
| **SLE** | Service Level Experience — concilier fiabilité et UX comme feature produit |
| **Error Budget** | marge d'erreur autorisée (100 % − SLO) |
| **Toil** | travail manuel, répétitif, automatisable, sans valeur durable |
| **MTTR** | Mean Time To Recovery — temps moyen de rétablissement |
| **MTBF** | Mean Time Between Failures — temps moyen entre pannes |
| **Observability** | comprendre l'état interne via métriques + logs + traces |
| **Golden Signals** | latency, traffic, errors, saturation |
| **Blameless** | post-mortem sans blâme des personnes |
| **Blast radius** | étendue des dégâts d'une défaillance — réduite par isolation, timeouts, canary, cellules |
| **Circuit breaker** | coupe les appels vers un service défaillant pour éviter la propagation |
| **Feature flag** | interrupteur logiciel d'une fonctionnalité — rollback instantané |
| **Cell-based architecture** | découper les utilisateurs en cellules indépendantes (1 cellule brûlée = 1/n impactés) |

---

## Notes de cours

*(Les notes détaillées seront ajoutées ici au fil de l'avancement du cours KodeCloud.)*

---

**Liens :** [[security-basics]] · [[system-building]] · [[docker]] · [[sli-slo-framework]] · [[error-budget]] · [[monitoring]] · [[observability]] · [[incidents]]