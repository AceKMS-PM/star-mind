---
tags: [sre, monitoring, alerting, golden-signals, kodecloud]
---

# Monitoring & Alerting

## 6. Monitoring — symptômes, pas seulement les causes

**Définition rookie :** le monitoring, c'est collecter et analyser des métriques pour savoir si le système **fait son travail** — pas seulement s'il est « allumé ».

### Symptom vs Cause — la distinction centrale

| | Symptôme | Cause |
|---|---------|-------|
| **C'est quoi** | ce que **l'utilisateur subit** | ce qui **provoque** le symptôme |
| **Exemple** | « le site est lent / erreur 500 » | « CPU à 100 % », « disque plein », « pool DB épuisé » |
| **Visible par** | l'utilisateur (dehors) | l'ingénieur (dedans) |
| **Alerte page ?** | **oui** (l'utilisateur est impacté) | rarement (tolérance/traitement asynchrone) |

> **Règle Google SRE : « Page on symptoms, alert on causes. »**
> - On **page** (réveil humain) sur les **symptômes** : l'utilisateur subit un problème MAINTENANT.
> - On **alerte** (ticket, email) sur les **causes** : disque qui se remplit à 80 % → ticket, pas réveil à 3 h du matin.
> - Une cause qui n'a pas encore de symptôme visible = **risque potentiel**, pas un incident.

**Pourquoi cette règle :**
- Alerter sur les causes → tempêtes d'alertes, fatigue du pager, alertes ignorées (« alert fatigue »).
- Le CPU peut être à 95 % sans que personne ne souffre (marge de conception) ; un disque plein à 100 % devient un symptôme (écritures échouent).
- L'utilisateur ne se plaint jamais d'un « pool de connexions épuisé » : il dit « ça ne marche pas ».

### La perspective utilisateur d'abord (user perspective)

- **Mesure ce que l'utilisateur vit**, pas ce que la machine ressent :
  - ❌ « le serveur répond en 5 ms » → ✅ « l'utilisateur reçoit sa page en < 1 s »
  - ❌ « uptime du process 99.99 % » → ✅ « % de requêtes servies avec succès »
- **Blackbox vs Whitebox** :
  - **Blackbox** (vue utilisateur) : sonder le service de l'extérieur comme un client (synthetic checks : requêtes HTTP réelles, transactions). Détecte les **symptômes réels**.
  - **Whitebox** (vue interne) : métriques exposées par le système (logs, métriques). Détecte les **causes** et permet le diagnostic.
  - Les deux sont nécessaires : **blackbox confirme l'impact utilisateur, whitebox explique la cause.**
- **Push vs Pull** : pour les jobs batch, la donnée fraîche est un symptôme (données de > 24 h = l'utilisateur voit des données périmées).

### Checklist d'un bon monitoring

1. **Peu d'alertes, très signalées** : chaque alerte actionnable et symptomatique.
2. **Golden signals couverts** : latence, trafic, erreurs, saturation (voir §5.2 ([[incidents]])).
3. **Sondes synthétiques** : tester le parcours utilisateur clé (login, checkout) depuis l'extérieur.
4. **Cause ≠ page** : causes en ticket, symptômes en page.
5. **SLO-driven alerting** : alerter sur la **vitesse de consommation de l'error budget** (burn rate), pas sur des seuils CPU arbitraires.
6. **Testé régulièrement** : une alerte jamais déclenchée est probablement cassée ; un PagerDuty jamais testé est un piège.


---

## 7. Les 4 Golden Signals en détail (latency, traffic, errors, saturation)

Les **4 golden signals** (Google SRE) sont les métriques à surveiller sur **tout service orienté utilisateur**. Elles mesurent des **symptômes**, pas des causes.

Mise en œuvre Prometheus/Grafana (métriques, PromQL, rangées du dashboard) : [[01-metriques-golden-signals|Grafana + Prometheus §1]].

### 7.1 Latency — le temps de réponse

**Définition :** le temps nécessaire pour servir une requête, **vu de l'utilisateur**.

- **Toujours séparer** : latence des requêtes **réussies** vs latence des requêtes **échouées** (une erreur peut répondre vite → fausse bonne latence moyenne).
- **Moyenne = piège** : la moyenne cache les queues lentes. Utiliser des **percentiles** (p50, p90, p99) : le p99 représente l'expérience des utilisateurs les plus mal servis (souvent les plus gros clients).
- **Alerte** : sur le p99 et le taux de requêtes lentes, pas sur la moyenne.

| Mesure | Utilité | Piège |
|--------|---------|-------|
| moyenne | tendance globale | masque la queue |
| p50 / médiane | expérience typique | ignore la moitié lente |
| p99 | expérience des mal servis | sensible au bruit |

> **Analogie :** l'autoroute. Le temps de trajet **moyen** est bon, mais toi tu es bloqué dans le bouchon du p99. C'est ton expérience qui compte.

### 7.2 Traffic — la demande

**Définition :** le volume de demande sur le service : requêtes/s, requêtes concurrentes, transactions/s, bande passante.

- Sert à **dimensionner** (capacity planning) et à **contextualiser** les autres signaux (une latence qui monte pendant un pic de trafic n'a pas la même cause qu'une latence qui monte à trafic constant).
- **Patterns à connaître** : trafic régulier, pics prévisibles (heures ouvrées, soldes), pics imprévisibles (viral).
- **Alerte** : écart anormal au pattern attendu (chute de trafic = panne en amont ou load balancer ; pic = risque de saturation).

### 7.3 Errors — le taux d'échec

**Définition :** la proportion de requêtes qui **échouent**, explicite (5xx) ou implicite (200 avec contenu faux).

- **Erreurs explicites** : codes HTTP 5xx, exceptions, timeouts.
- **Erreurs implicites** (les plus sournoises) : réponse 200 mais contenu incorrect, page vide, résultat incomplet, fallback dégradé. Elles ne cassent aucun graphique de code de statut.
- **Alerte** : sur le **taux** (ex. > 1 %), calculé côté utilisateur (SLI availability), pas uniquement sur les logs serveur.

> **Piège :** un service « vert » sur les 5xx peut échouer silencieusement via des 200 dégradés. Mesurer la **correction fonctionnelle**, pas juste le code HTTP.

### 7.4 Saturation — la saturation des ressources

**Définition :** le degré d'utilisation des **ressources limitées** du service : CPU, mémoire, disque, I/O, connexions DB, file descriptors, workers, queues.

- **Mesurer la ressource la plus contrainte** (le goulot d'étranglement), pas seulement CPU : une queue qui s'allonge est un signal plus précoce qu'un CPU haut.
- **Utilisation vs saturation** : à 80 % CPU le service fonctionne ; la saturation apparaît quand la **demande dépasse la capacité** (queue, latence qui explose).
- **Utiliser le "utility"** : combien de marge reste-t-il avant dégradation (prédire la panne, pas la constater).
- **Alerte** : sur les tendances (disque qui remplit, queue qui croît) et sur les seuils de saturation, en **ticket** sauf si l'impact utilisateur est imminent.

> **Analogie :** un restaurant. Traffic = le nombre de clients qui arrivent. Saturation = les tables et la cuisine. Tant qu'il y a des tables libres, tout va ; quand la file d'attente s'allonge (queue), la latence explose — avant même que la cuisine (CPU) soit à 100 %.

### 7.5 Les 4 signaux ensemble

```
Traffic (la demande)
   ↓ impacte
Saturation (les ressources)  →  Latency (les requêtes ralentissent)  →  Errors (les requêtes échouent)
   ↑                                        ↑
        tout se lit du point de vue de l'UTILISATEUR
```

- **Traffic + Saturation** = causes fréquentes → **Latency + Errors** = symptômes utilisateurs.
- Un monitoring complet couvre les 4 sur **chaque service critique**, avec des seuils liés aux **SLO**.


---

## 23. Setting Thresholds & Alerts — warning, critical, et les actions

**Définition rookie :** un **seuil** (threshold) est une valeur limite sur une métrique ; une **alerte** (alert) est ce qui se déclenche quand la limite est franchie. Deux niveaux de seuil suffisent à piloter : **warning** (prévenir : je regarde, je planifie) et **critical** (agir : c'est en train de casser, je déclenche l'action définie).

**Analogie :** la jauge de carburant. **Warning** = le voyant orange « il reste 10 % » — tu cherches une station sans paniquer. **Critical** = le voyant rouge + bip « réserve » — tu t'arrêtes **maintenant**, la règle d'action (sortir, chercher une station, prévenir l'accompagnateur) est déjà connue.

### 23.1 Les deux niveaux — warning vs critical

| | **Warning** | **Critical** |
|---|---|---|
| Signifie | tendance qui deviendra un problème | problème **en cours** (impact réel ou imminent) |
| Seuil type | ~70 % (ressource), burn lent (budget) | ~90 % / seuil SLO franchi, burn rapide |
| Réponse | **asynchrone** : ticket, à traiter en heures | **immédiate** : page/phone, à traiter en minutes |
| Qui | équipe, backlog | on-call / personne de garde |
| Erreur acceptable | mieux vaut un faux warning | **zéro faux critical toléré** (chaque page doit être actionnable) |

- **Le warning protège le critical** : si les warnings sont traités dans la journée, les criticals deviennent rares.
- **Séparation stricte** : un warning qui page = alert fatigue (§6) ; un critical en ticket = incident qui dort.

### 23.2 Comment fixer les seuils (pas au hasard)

1. **Partir du SLO/du budget, pas du chiffre rond** : le seuil critical d'erreur = le taux qui consomme le budget trop vite (burn rate, §14 ([[error-budget]])) ; « 50 % CPU » n'est pas une alerte si personne ne souffre.
2. **Ancrer dans la baseline mesurée** : warning = normal + marge observée (ex. p99 normal 80 ms → warning 150 ms, critical 300 ms si le SLO dit « < 500 ms pour 99 % »).
3. **Caler sur le lead time de la réponse** : le critical sonne assez tôt pour que l'action définie réussisse (une VM se monte en 5 min, un debug de fuite prend des heures — le seuil critical doit sonner avant que l'action ne devienne inutile).
4. **Durer, pas picoter** : condition temporelle (`> seuil pendant 10 min`) pour éviter les fausses alertes sur un pic passager.
5. **Recalibrer après chaque incident** : seuil trop tard ? trop tôt ? bruité ? — chaque incident est une donnée de calibration (§22.4 ([[capacity-planning]])).

### 23.3 Les actions au-delà du critical — la réponse écrite d'avance

Un critical **sans action définie** est du bruit. Pour chaque alerte critical, la règle : **le runbook est écrit avant** (§15.5 ([[dashboard]])) et contient, dans l'ordre :

1. **Acknowledge** : qui prend (on-call ack sous X min) — sinon escalade automatique au second.
2. **Confirmer l'impact utilisateur** : symptôme vu où ? (dashboard §15 ([[dashboard]]), sondes, utilisateurs) — distinguer « alerte technique » de « utilisateur impacté ».
3. **Stabiliser d'abord** (§5.3 ([[incidents]])) : rollback si un change est suspect, failover, scale-up, flag off — arrêter le saignement avant de comprendre.
4. **Diagnostiquer** : logs/traces/métriques (§9 ([[observability]])), timeline des changements récents (§19.1 ([[change-deployment]])).
5. **Escalader si bloqué** : l'owner du composant / incident commander (§5.3 ([[incidents]])) — l'escalade est un chemin normal, pas un échec.
6. **Résoudre, confirmer la récupération** : métriques revenues à la baseline, sondes vertes.
7. **Documenter** : timeline + post-mortem si requis (§21.2 ([[change-deployment]]) : medium → léger, high → complet blameless).

**Le chemin typique d'un critical traité :**
```
Critical (page) → ack (5 min) → impact confirmé → stabiliser (rollback/scale)
→ diagnostic → résolution → métriques vertes → ticket de suivi / post-mortem
```

### 23.4 Routage — où chaque alerte va

| Type | Canal | Exemple |
|---|---|---|
| **Critical (symptôme utilisateur)** | page (téléphone/SMS) | p99 violé, budget brûle vite, service down |
| **Critical technique sans impact visible** | page ou ticket selon politique | disque > 90 % (deviendra un symptôme → souvent page ou ticket urgent) |
| **Warning** | ticket / canal équipe, SLA de traitement en heures | queue qui croît, tendance budget à surveiller |
| **Info** | dashboard seulement | déploiement réussi, pic prévisible absorbé |

> **En une ligne :** deux seuils par métrique — **warning** (ticket, en heures : prévenir) et **critical** (page, en minutes : agir) — fixés depuis le SLO et la baseline, calés sur le lead time, avec une **action écrite d'avance** pour le critical : ack → confirmer l'impact → stabiliser → diagnostiquer → résoudre → documenter.


---

## 26. Alert Design — actionnable vs non-actionable, symptôme vs cause

**Définition rookie :** concevoir une alerte, c'est répondre à trois questions **avant** de la créer : **qui doit agir** (et peut-il agir ?), **à quelle vitesse** (page ou ticket, §23), et **sur quoi agir** (symptôme ou cause, §6). Une alerte qui ne passe pas ce filtre est du bruit — et le bruit tue la vigilance.

**Analogie :** un détecteur de fumée. Il ne s'allume pas quand le four chauffe (cause normale), il sonne quand il y a de la fumée où tu es (symptôme), et il s'accompagne d'une consigne (« évacuer par la sortie, ne pas prendre l'ascenseur »). Un détecteur qui sonne à chaque cuisson est débranché le premier jour — c'est exactement ce que fait l'équipe avec les fausses alertes.

### 26.1 Actionnable vs non-actionable — le filtre central

| | **Actionnable** | **Non-actionable** |
|---|---|---|
| Définition | celui qui reçoit l'alerte **peut faire quelque chose** — et sait quoi | rien à faire (ou rien que le receveur sache faire) |
| Test | « si je reçois ça à 3 h du matin, je fais quoi ? » — il faut une réponse | « je regarde, je ferme, je prie » |
| Valeur | chaque déclenchement mérite une action | le destinataire apprend à l'ignorer |

**Les 4 tests avant d'activer une alerte :**
1. **Y a-t-il une action ?** si la seule réponse est « on verra demain » → ticket/info, pas une alerte.
2. **Le receveur est-il le bon ?** une alerte d'expertise DB pagée à l'on-call d'app, sans playbooks (§24.2 ([[incident-response]])) → mauvais routage.
3. **Le moment est-il bon ?** une alerte à réparer « un jour » ne réveille personne (warning, §23).
4. **Est-ce doublon d'une autre ?** une panne génère 50 alertes de ses conséquences — n'exposer que la **racine pagée** ; le reste part en contexte (dashboard, ticket corrélé).

**Les bruiteurs classiques (à éliminer) :**
- Seuils arbitraires sur des causes non symptomatiques (CPU > 80 % sans impact).
- Alertes de « tout va bien » (heartbeat non traité comme absence de signal).
- Alertes éphémères picotantes sans durée minimale (§23.2).
- Alertes d'infra partagée pagées à chaque équipe, sans routing.

### 26.2 Symptom-based vs cause-based alerts — les deux familles

| | **Symptom-based** | **Cause-based** |
|---|---|---|
| Mesure | ce que **l'utilisateur subit** (dispo, latence, erreurs, fraîcheur — §6, §11 ([[sli-slo-framework]])) | l'état interne qui **provoque** (CPU, disque, queues, connexions) |
| Actionnable pour | **l'utilisateur est impacté** → page (peu importe la cause) | problème en train d'arriver → **ticket** (§23), sauf impact imminent |
| Volume | peu (1-2 par parcours critique) | plus nombreuses, mais en ticket |
| Exemple | « 5xx > 1 % sur checkout depuis 5 min » | « disque 85 % », « queue workers > 10 000 » |
| Le piège inverse | un symptôme sans cause pagée = on page sur des causes cachées | paguer les causes = réveils inutiles + symptômes ratés |

> **La règle déjà posée (§6), précisée ici : « Page on symptoms, alert on causes. »** Mais avec l'exception opérationnelle : une cause qui deviendra un symptôme **avant qu'on puisse agir** (lead time court) se traite comme un symptôme (page) — c'est le critère du lead time (§23.2) qui tranche.

**Le mariage des deux :**
- Les **symptômes** définissent **que** paguer (l'impact utilisateur).
- Les **causes** fournissent le **contexte de diagnostic** : visibles sur le dashboard (§15.5 ([[dashboard]])), jointes à la page (§24.2 ([[incident-response]]) : le playbook embarque les liens), jamais paguées isolément sans lien symptomatique.
- **L'alerte idéale : symptom-based, enrichie de sa cause probable** — « checkout : 5xx > 1 % (le change de 14 h est suspect, dashboard ici, playbook ici) ».

### 26.3 La checklist d'une alerte bien conçue

1. **Symptôme d'abord** : mesure l'impact utilisateur, pas la cause (sauf lead time court).
2. **Actionnable** : le receveur peut et sait agir (playbook lié).
3. **Au bon niveau** : page si impact réel/imminent, ticket sinon (§23).
4. **Unique** : la racine pagée, pas les 50 conséquences.
5. **Durable et conditionnée** : durée minimale, pas de picotage.
6. **Enrichie** : dashboard, playbook, runbook, corrélation de changes dans le message.
7. **Testée et recalibrée** : chaque fausse alerte ou alerte ignorée est une donnée de calibration (§23.2).

> **En une ligne :** une alerte se conçoit pour **celui qui la reçoit** — actionnable (il peut agir, il sait quoi), symptom-based quand l'utilisateur est impacté (page), cause-based en ticket pour prévenir — enrichie des liens, testée et recalibrée, sinon c'est du bruit et le bruit finit toujours débranché.

---

## 27. SLO-based alerting — burn rate et seuils de consommation

**Définition rookie :** l'alerting SLO-based consiste à alerter non pas sur des seuils techniques (CPU, disque), mais sur la **vitesse à laquelle on épuise l'error budget** — le **burn rate**. C'est la traduction directe des SLO en alertes : on ne page pas parce que « ça chauffe », on page parce que « le budget fond trop vite ».

**Analogie :** le réservoir d'une voiture sur l'autoroute. Le seuil technique = « la jauge est sous la moitié ». L'alerte SLO = « à cette vitesse de consommation, tu n'arriveras pas à destination » — 3 L/100 km sur le plat ne panique personne, 30 L/100 km en côte oui. Ce qui compte, c'est le **rythme**, pas le niveau.

### 27.1 Prérequis — définir les SLOs d'abord

L'alerting SLO-based n'existe pas sans SLO posés (voir [[sli-slo-framework]]) :

1. **Un SLI par parcours critique** (availability, latency — §11).
2. **Une cible SLO** (ex. 99.9 %) et sa **fenêtre de conformité** (ex. 28 jours glissants).
3. **Le budget qui en découle** : `error budget = 1 − SLO` (99.9 % → 0.1 %).

> Sur la fenêtre de 28 jours : un budget de 0.1 % = ~40 minutes de « mauvais service » autorisées au total. Tout le cadre d'alerte qui suit consiste à surveiller comment ces 40 minutes se consomment.

### 27.2 Le burn rate — la vitesse d'épuisement

```
burn rate = taux d'erreur ACTUEL / budget toléré (1 − SLO)
```

- **Burn rate = 1** : on consomme le budget au rythme « exact » → le budget s'épuise **en une fenêtre complète** (28 jours). C'est le rythme prévu, pas une urgence.
- **Burn rate = 14.4** : 14.4× plus vite → le budget s'épuise en **28 / 14.4 ≈ 2 jours**.
- **Burn rate = 6** → épuisé en ~5 jours. **Burn rate = 3** → ~10 jours. **Burn rate = 2** → ~14 jours.

**Exemple chiffré (SLO 99.9 %, budget 0.1 %) :**

| Taux d'erreur mesuré | Burn rate | Signification |
|---|---|---|
| 0.1 % | 1× | rythme normal, budget tient la fenêtre |
| 0.3 % | 3× | 3× trop vite → épuisé en ~10 jours |
| 0.6 % | 6× | ~5 jours |
| 1.44 % | 14.4× | ~2 jours — urgence |

> **Point clé :** le seuil d'alerte dépend du SLO, pas d'un chiffre universel. 1 % d'erreur sur un SLO 99 % (budget 1 %) = burn 1× (normal) ; le même 1 % sur un SLO 99.9 % = burn 10× (grave). **Le même taux d'erreur n'a pas la même signification selon la cible.**

### 27.3 Les seuils par taux de consommation (le standard Google SRE)

On définit des paliers : chaque palier lie une **part du budget consommable** dans une **durée**, au **burn rate** correspondant, à une **action** :

| Palier | Budget consommé | Burn rate | Fenêtre longue | Fenêtre courte | Action |
|---|---|---|---|---|---|
| 1 | **2 % en 1 h** | **14.4×** | 1 h | 5 min | **page** (urgence) |
| 2 | **5 % en 6 h** | **6×** | 6 h | 30 min | **page** |
| 3 | **10 % en 3 jours** | **1×** | 3 jours | 6 h | **ticket** |
| 4 (option) | **10 % en 6 h** | **3×** | 6 h | 30 min | **ticket** |

- **Lecture du palier 1 :** si on brûle 2 % du budget en 1 heure (au lieu de ~0.15 % attendu), on ira au mur en ~2 jours → quelqu'un doit agir maintenant.
- **Lecture du palier 3 :** brûler au rythme exact du budget sur 3 jours (~1×) n'est pas un incident, mais c'est une **tendance** à traiter en ticket avant que le mois ne tourne mal.

> **La règle du déclenchement : si le burn rate est trop rapide, l'alerte part.** Trop rapide = consommer une part du budget dans une durée bien plus courte que prévu (2 % en 1 h au lieu de 28 jours). L'alerte ne mesure pas « combien il reste » mais « à quelle vitesse ça fond » — passé le seuil du palier sur les deux fenêtres, elle se déclenche automatiquement, sans décision humaine.

### 27.4 La double fenêtre — anti-picotage

Chaque palier exige **deux fenêtres simultanées** (courte + longue) au-dessus du seuil :

```
ALERTE si burn rate > 14.4  SUR 5 min   ET   SUR 1 h
```

- **Pourquoi :** un pic bref (5 min de 5xx) peut brûler beaucoup sur la fenêtre courte sans être un incident durable → la fenêtre longue filtre.
- À l'inverse, une dégradation lente mais soutenue brûle sur les deux fenêtres → alerte légitime.
- C'est la même logique que les conditions temporelles (§23.2), appliquée au budget.

**En PromQL (exemple, SLO 99.9 %) :**
```
(
  sum(rate(http_requests_total{status=~"5.."}[5m]))
  / sum(rate(http_requests_total[5m]))
) / (1 - 0.999) > 14.4
AND
(
  sum(rate(http_requests_total{status=~"5.."}[1h]))
  / sum(rate(http_requests_total[1h]))
) / (1 - 0.999) > 14.4
```

### 27.5 Récapitulatif du design

1. **SLO posé** (SLI + cible + fenêtre) → budget calculé.
2. **Burn rate** = taux d'erreur / budget — la seule métrique à alerter (symptôme, §26.2).
3. **4 paliers** : 14.4×/6× → page ; 3×/1× → ticket (seuils ajustables selon la criticité).
4. **Double fenêtre** à chaque palier : réactivité + anti-picotage.
5. **Recalibrage** : si les pages sont toutes légitimes et les incidents ratés, ajuster les paliers — le budget reste l'arbitre (§14).

> **En une ligne :** on alerte sur la **vitesse de consommation du budget** — burn rate = erreur actuelle / budget toléré — avec des paliers (14.4×/6×/3×/1×) qui répondent « page ou ticket », chacun validé sur **deux fenêtres** pour réagir vite sans picoter.

---

## 28. Alert routing & escalation — l'alerte doit suivre

**Définition rookie :** une alerte déclenchée ne suffit pas : il faut qu'elle arrive **à la bonne personne** (routing) et qu'elle **remonte automatiquement** si elle n'est pas prise en charge (escalation). Le routing et l'escalation **suivent** le déclenchement — c'est la chaîne qui fait de l'alerte une action (§27).

**Analogie :** le standard d'un hôpital la nuit. L'appel arrive au **bon service** (cardiologie, pas pédiatrie = routing). Si personne ne décroche en 5 minutes, l'appel **basculera automatiquement** au chef de garde, puis à la direction (escalation). Personne ne dépend d'un humain qui « pense à transférer ».

### 28.1 Routing — où l'alerte part

Le routing est déterminé par des **règles déclarées** (dans l'outil de paging : PagerDuty, Opsgenie, Grafana OnCall…), jamais par l'improvisation :

| Règle de routing | Basée sur | Exemple |
|---|---|---|
| **Ownership** | le service/composant émetteur → son équipe | alerte `checkout-api` → schedule de l'équipe commerce |
| **Sévérité** | le niveau d'alerte (§23) | critical → page du primaire ; warning → ticket/canal |
| **Type** | symptom vs cause (§26.2) | symptôme → page ; cause → ticket du même schedule |
| **Source** | l'outil/l'étage émetteur | sonde synthétique → équipe web ; job batch → équipe data |

**Règles de routing saines :**
1. **Chaque alerte a un propriétaire** : une alerte sans schedule destinataire est interdite (elle finirait nulle part).
2. **Le schedule d'équipe, pas la personne** : on route vers une **rotation** (§24.1), jamais vers un individu (congés, départ).
3. **Une alerte, un destinataire** : pas de « page toutes les équipes » — la duplication épuise ; le contexte va aux autres via les dashboards/liens.
4. **Le dedans vs le dehors** : les causes d'infra (réseau, DC) routent vers l'équipe infra ; les symptômes du service routent vers l'équipe produit — l'escalade (§24.1) relie les deux si nécessaire.

### 28.2 Escalation — quand ça suit automatiquement

Une alerte pagée **non acquittée** (non-ack) doit remonter **toute seule**, selon une policy définie à l'avance :

```
Page primaire ──(5 min, non-ack)──► secondaire ──(10 min)──► lead ──(15 min)──► manager/directeur
```

- **Chaque saut a un délai** : typiquement 5–15 min par niveau selon la sévérité — P0/P1 courts, P2 plus tolérants.
- **L'escalade est automatique** : c'est l'outil qui remonte, pas « quelqu'un qui a vu ».
- **Ack ≠ résolu** : l'ack signifie « j'ai pris en main » ; si l'incident traîne, l'escalade de **résolution** peut aussi exister (non-résolu après X h → notify lead).
- **Escalade fonctionnelle** : au-delà du temps, une **condition** peut escalader (§24.2) : donnée corrompue, impact > X %, non récupéré en 30 min → l'expert du composant / IC, même si le primaire a ack.

### 28.3 Les garde-fous (pour que la chaîne reste vivante)

1. **Silences & maintenance** : possibilité de muter une alerte pendant une fenêtre de change planifiée (§21) — sinon chaque déploiement réveille l'on-call.
2. **Déduplication & regroupement** : 50 alertes du même incident = 1 page + 49 contextes liés (§26.1).
3. **Tester la chaîne** : une policy d'escalade jamais testée est un faux sentiment de sécurité — game day : envoyer une page test et vérifier qui est notifié et quand.
4. **Revue périodique** : chaque mois, auditer les routages (alertes orphelines, erreurs de destination, bruit) comme tout le toil de signal (§2).

> **En une ligne :** l'alerte déclenchée **suit** : routing par ownership + sévérité vers le schedule de l'équipe propriétaire, puis **escalade automatique** à délais fixes si non-ack ou non-résolu — le tout testé et audité, pour que « page » signifie toujours « quelqu'un compétent va agir ».


---

**Liens :** [[observability]] · [[dashboard]] · [[incidents]] · [[error-budget]]
