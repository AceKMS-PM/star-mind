---
tags: [sre, incidents, post-mortem, priority, kodecloud]
---

# Incidents — cycle de vie, post-mortems, priorités

## 4. Incidents & Post-Mortems

*Voir §5 pour le cycle de vie complet d'un incident (cassage → détection → réponse → actions).*

### 4.1 Incident

- **Incident** : événement qui dégrade le service (panne, latence, erreurs).

### 4.2 Post-Mortem (blameless)

- **Post-mortem (blameless)** : analyse après incident, sans blâmer les personnes, pour identifier les causes racines et les actions correctives.
- **Objectif** : transformer chaque incident en **amélioration systémique** (runbooks, monitoring, automatisation, tests).

**Structure d'un post-mortem :**
1. Résumé de l'incident (quoi, quand, impact).
2. Timeline des événements.
3. Cause racine (root cause).
4. Ce qui a bien fonctionné / mal fonctionné.
5. Actions correctives (avec propriétaires et deadlines).


---

## 5. Cycle de vie d'un incident — comment un service casse, se détecte, se répond

### 5.1 Comment un service casse (failure modes)

Un service tombe rarement d'un coup : il se **dégrade** avant de casser. Causes typiques :

| Cause | Exemple |
|-------|---------|
| **Changement** (n°1 des causes) | déploiement buggy, config modifiée, migration |
| **Saturation** | CPU, mémoire, disque, connexions DB, file descriptors |
| **Dépendance en panne** | DB lente, API tierce timeout, DNS down |
| **Erreurs en cascade** | un composant lent → threads bloqués → saturation → tout tombe |
| **Environnement** | OOM killer, kernel panic, perte réseau, coupure datacenter |

**Patterns de rupture :**
- **Sudden** : crash process, perte réseau → détectable immédiatement.
- **Progressive** : fuite mémoire, disque qui se remplit, latence qui grimpe → demande du monitoring de tendance.
- **Intermittent** : race condition, réseau flaky → la plus dure à diagnostiquer.

### 5.2 Comment savoir qu'il est cassé (détection)

**Les 4 golden signals** (Google SRE) :

| Signal | Question | Exemple |
|--------|----------|---------|
| **Latency** | combien de temps pour répondre ? | p99 > 1 s |
| **Traffic** | combien de requêtes ? | rps en chute ou pic anormal |
| **Errors** | combien échouent ? | taux 5xx > 1 % |
| **Saturation** | combien de ressources utilisées ? | CPU > 90 %, disque > 85 % |

**Sources de détection :**
- **Monitoring/Alertes** : seuils sur les golden signals (Prometheus, CloudWatch…).
- **Symptom vs cause** : alerter sur ce que **voit l'utilisateur** (latence, erreurs) pas sur les causes (CPU haut ≠ incident). « Servez-vous des pagеurs pour les symptômes. »
- **Users as detectors** : si les utilisateurs signalent avant tes alertes → ton monitoring a un gap.

**Règle :** une alerte doit être **actionnable** (si on est pagé la nuit, il faut pouvoir agir).

### 5.3 Comment répondre (incident response)

**Objectifs dans l'ordre : 1) arrêter le saignement, 2) restaurer le service, 3) préserver les preuves, 4) comprendre.**

1. **Déclarer l'incident** : qui est Incident Commander (IC), qui communique, qui investigue.
2. **Stabiliser** : rollback du dernier change, failover, scale-up, feature flags off, rate limiting.
   - Le **rollback** est la première action la plus efficace (60-80 % des incidents = un changement récent).
3. **Diagnostiquer** : logs, métriques, traces, timeline des changements récents.
4. **Communiquer** : status page, canal dédié, mises à jour régulières aux parties prenantes.
5. **Résoudre** puis confirmer la récupération (métriques revenus à la normale).

**Rôles (Google style) :**
- **Incident Commander** : coordonne, ne « répare » pas.
- **Ops Lead / Investigateur** : actions techniques.
- **Comms Lead** : communication interne/externe.

### 5.4 Actions prises (remédiation & apprentissage)

**Pendant :** rollback, failover, mitigation, escalation vers l'expert du composant.

**Après (le plus important) :**
1. **Post-mortem blameless** (dans les 48 h) :
   - Timeline, impact (utilisateurs, SLA), cause racine (5 whys), déclencheur.
   - Ce qui a bien/mal fonctionné (détection, réponse, communication).
2. **Action items** : chaque cause racine → action concrète avec **owner** et **deadline** :
   - Technique : fix du bug, monitoring manquant, test, automatisation.
   - Process : runbook, checklist de déploiement, changement de politique.
3. **Suivi** : les action items traçables et revues (sinon l'incident se répète).
4. **Amélioration continue** : chaque incident doit rendre le système **plus difficile à casser** (detection plus rapide, réponse plus simple, blast radius plus petit).


---

## 25. Incident Priority Levels — P0, P1, P2, P3

**Définition rookie :** la **priorité d'incident** (P0–P3) classe la gravité pour décider **à quelle vitesse on réagit, qui s'en occupe et ce qu'on interrompt**. Sans niveaux, tout est urgent — donc rien ne l'est : l'équipe court dans tous les sens et les vrais feux brûlent.

**Analogie :** l'urgence hospitalière. Le triage décide : P0 = réanimation immédiate, P1 = soin urgent, P2 = consultation du jour, P3 = rendez-vous normal. Le même mal de tête n'a pas le même poids selon le patient — et c'est le triage qui décide, pas le patient qui crie le plus fort.

### 25.1 Les 4 niveaux

| Niveau | Définition | Exemples | Réponse |
|---|---|---|---|
| **P0 — Critique** | service **down ou inutilisable** pour tout le monde ; perte de données ; sécurité compromise | site entier down, paiements impossibles pour tous, fuite de données, corruption de DB | **immédiate** : page + IC activé + toutes les mains ; freeze des changes ; communication stakeholders immédiate |
| **P1 — Majeur** | fonctionnalité clé **dégradée pour beaucoup** ; contournement difficile ou absent | checkout lent (p99 ×10), login intermittent, une région down | **rapide** : page on-call ; fix en priorité absolue de l'équipe ; résolution visée en heures |
| **P2 — Modéré** | fonctionnalité dégradée pour **certains**, ou secondaire pour tous ; **contournement existe** | images qui ne chargent pas, erreur sur une page non critique, latence sur fonctionnalité secondaire | **dans les heures ouvrées** : ticket priorisé ; pas de page la nuit |
| **P3 — Mineur** | cosmétique ou sans impact utilisateur réel ; gêne technique | typo, log bruité, alerte à recalibrer, bug visuel mineur | **backlog** : traité avec le travail normal ; jamais en urgence |

### 25.2 Les critères de triage (comment choisir le niveau)

Quatre questions dans l'ordre :

1. **Combien d'utilisateurs sont impactés ?** (tous / beaucoup / quelques-uns / quasi aucun)
2. **Quelle partie du service ?** (cœur métier / fonctionnalité secondaire / cosmétique)
3. **Un contournement existe-t-il ?** (aucun / partiel / facile)
4. **Les données sont-elles en danger ?** (perte/corruption → P0 minimum, quel que soit le volume)

- **En cas de doute, prendre le niveau le plus élevé** puis redescendre si confirmé (on remonte rarement, on redescend souvent).
- **La priorité est réévaluée en continu** : un P2 qui s'aggrave → P1 ; un P1 contourné → P2. La gravité évolue, le ticket aussi.

### 25.3 Ce que le niveau déclenche (le contrat de réponse)

| | P0 | P1 | P2 | P3 |
|---|---|---|---|---|
| Canal d'alerte | page immédiate (nuit incluse) | page | ticket | backlog |
| Personnes mobilisées | IC + on-call + expert du composant | on-call + lead informé | l'équipe quand planifiée | qui peut |
| **Freeze des changes** (§21.3 ([[change-deployment]])) | oui, total | oui, sauf fixs du P1 | non | non |
| Communication stakeholders | immédiate + périodique | dès que connu | à la prise en charge | non |
| **Post-mortem requis** (§21.2 ([[change-deployment]])) | toujours (complet) | oui (complet) | si récurrence | non |

> **En une ligne :** P0 = tout le monde ne peut rien faire (page + IC + freeze + post-mortem), P1 = beaucoup sont dégradés sans contournement (page, heures), P2 = certains sont touchés avec contournement (heures ouvrées), P3 = le backlog — et en cas de doute on prend le niveau le plus élevé, en réévaluant à chaque évolution.


---

## 30. Post-mortem blameless — apprendre sans blâmer

**Définition rookie :** un post-mortem blameless est l'analyse écrite d'un incident **après coup**, dont la règle centrale est : **on ne cherche pas un coupable, on cherche une cause système**. L'incident est le produit d'un **processus** qui a permis l'erreur humaine — pas d'une personne fautive.

**Analogie :** le rapport d'accident d'avion. Quand un avion se crashe, l'enquête ne conclut jamais « le pilote était nul, virons-le » : elle détermine pourquoi le système (checklists, cockpit, procédures) a **permis** l'erreur — et on corrige le système. Résultat : l'aviation est devenue le transport le plus sûr du monde. C'est exactement l'esprit blameless.

### 30.1 Pourquoi « blameless » (et pas juste « post-mortem »)

| Avec blâme | Sans blâme (blameless) |
|---|---|
| chacun cache ses erreurs → moins d'infos | tout le monde raconte tout → diagnostic complet |
| on chasse un bouc émissaire → la vraie cause reste | on chasse la cause racine → le bug meurt |
| peur de la prochaine fois → on dissimule les petits incidents | les petits incidents remontent → on corrige avant le grand |
| l'erreur devient honte → personne ne s'engage à améliorer | l'erreur devient **donnée** → l'amélioration est naturelle |

> **Le raisonnement fondateur :** si une personne a fait une erreur, c'est que le **système** l'a rendue possible (pas de garde-fou, procédure ambiguë, alerte manquante). Changer la personne sans changer le système = **la prochaine personne répétera l'erreur**. Le blâme ne corrige rien, il déplace le problème.

### 30.2 Quand et qui

- **Quand :** dans les **48 h** suivant l'incident (les souvenirs sont frais, la timeline est reconstruite avant de s'effacer).
- **Qui écrit :** idéalement **pas** l'incident commander ni le répondant principal (trop proches pour être factuels) ; une personne de l'équipe avec les données réunies.
- **Qui participe :** tous les intervenants + les propriétaires des composants concernés.
- **Qui lit :** l'équipe d'abord, puis largement diffusé — les leçons d'une équipe servent aux autres (Google publie ses post-mortems publiquement).
- **Quoi d'abord :** les **action items de stabilité avant d'écrire** — mais ne pas sauter l'écriture (sans document, pas d'apprentissage durable).

### 30.3 La structure d'un post-mortem blameless

1. **Titre + métadonnées** : date, auteurs, statut, sévérité (P0–P3, §25), services touchés, durée de l'incident.
2. **Résumé en 2-3 phrases** : que s'est-il passé, quel impact, quelle cause racine — lisible par un manager en 30 secondes.
3. **Impact** : utilisateurs touchés, requêtes échouées, revenus perdus, SLA/SLO violés, durée (détection → rétablissement).
4. **Timeline** : horodatée, factuelle — détection, déclaration, IC, actions, mitigation, rétablissement (avec les temps clés : **TTD** time to detect, **TTM** time to mitigate, **MTTR**).
5. **Cause racine(s)** : la chaîne causale (5 whys : « pourquoi ? » ×5 jusqu'au système) — jamais « erreur humaine » comme conclusion finale.
6. **Ce qui a bien / mal fonctionné** : détection rapide ? rollback propre ? communication claire ? — la même honnêteté pour les deux.
7. **Chance (luck)** : quel facteur chance a limité les dégâts — et ne pas compter dessus la prochaine fois.
8. **Action items** : chaque cause → action concrète, **owner**, **deadline** (§5.4) — sinon le post-mortem est une décoration.

### 30.4 Le langage blameless (la pratique concrète)

| ❌ Blâmant | ✅ Blameless |
|---|---|
| « Jean a déployé sans tester » | « Le déploiement a été fait sans test automatisé préalable — le processus ne l'exigeait pas » |
| « L'on-call n'a pas répondu » | « La page n'a pas été acquittée en 5 min — l'escalade automatique n'était pas configurée » |
| « Quelqu'un a supprimé la DB » | « La procédure de suppression permettait de toucher la prod sans confirmation » |

- **Sujets impersonnels** : « le déploiement », « le système », « la procédure » — jamais « il/elle a ».
- **Les questions utiles** : « qu'est-ce qui a rendu cette erreur probable ? », « quels garde-fous manquaient ? », « comment la détection pourrait-elle précéder l'impact utilisateur ? »

### 30.5 Les pièges (quand le blameless devient un théâtre)

| Piège | Correctif |
|---|---|
| « Le blameless est écrit mais l'ambiance blâme » (promotions, bonus) | la direction doit le montrer : le premier incident assumé honnêtement doit être **valorisé**, pas sanctionné |
| Post-mortems écrits et jamais lus | diffusion + action items suivies dans le backlog (revue périodique) |
| Seulement les P0 analysés | les P2 récurrents sont des mines d'or — analyser les répétitions |
| Action items « écrire un test » sans owner | chaque action a un nom et une date, sinon elle meurt |
| « Erreur humaine » comme conclusion | c'est un signal que l'analyse s'est arrêtée trop tôt — continuer les 5 whys |

> **En une ligne :** le post-mortem blameless transforme l'incident en **donnée d'ingénierie** — 48 h après, sans coupable, avec la timeline, les 5 whys et des action items avec owners — parce qu'une erreur humaine est toujours un **défaut de système** à corriger, pas une personne à punir.

---

## 31. Root Cause Analysis (RCA) — de l'incident à la vraie cause

**Définition rookie :** la RCA est la méthode structurée pour remonter du **symptôme** (« le site est lent ») à la **cause racine** (« le processus de déploiement permettait une config incohérente ») — puis corriger le système pour que le problème ne revienne pas. Elle alimente directement le post-mortem (§30).

**Analogie :** la mauvaise herbe au jardin. Couper la tige (traiter le symptôme) : elle repousse. Déterrer la **racine** (RCA) : elle meurt. La plupart des « bugs récurrents » sont des tiges recoupées — on n'a jamais déterré la racine.

### 31.1 Les 6 étapes de la RCA

**1. Define the problem — définir le problème**

- Décrire **objectivement** ce qui se passe : quoi, où, quand, comment observé — sans hypothèse de cause.
- Formulation type : « Depuis le 03/12 14:15, les paiements échouent pour 30 % des utilisateurs (erreurs 5xx), détecté par l'alerte `PaymentErrorRateCritical`. »
- **Piège :** mélanger le problème et sa cause dans l'énoncé (« le serveur DB est mal configuré » est déjà une hypothèse, pas un problème).
- **Quantifier :** combien d'utilisateurs/requêtes concernés ? depuis quand exactement ? (le timeline de §30.3 sert ici).

**2. Collect Data — collecter les données**

- Tout ce qui entoure l'incident **pendant et autour** de la fenêtre : métriques (§7), logs, traces (§9), configs, déploiements récents (§19.1), tickets support, changements d'infrastructure.
- **Fenêtre large** : la cause racine précède souvent le symptôme de longtemps (un changement de 3 jours, un remplissage progressif de disque).
- **Voir aussi ce qui N'a PAS changé** : éliminer les hypothèses est aussi précieux que les confirmer.
- Conserver les preuves avant qu'elles ne tournent (rotation des logs, instances remplacées) — préserver pendant l'incident (§5.3).

**3. Identify factors — identifier les facteurs contributifs**

- Énumérer **tous les facteurs** qui ont permis ou aggravé le problème — pas seulement le déclencheur.
- **Le déclencheur (trigger)** vs **les conditions** : un déployé buggy (trigger) sur un système sans test automatisé ni canary (conditions). Les deux sont des facteurs.
- Outils de structuration :
  - **5 Whys** : demander « pourquoi ? » en chaîne jusqu'à atteindre un défaut de processus (§30.3).
  - **Fishbone / Ishikawa** : classer les facteurs par famille (méthode, machine, personnes, mesure, environnement, matériaux) pour ne rien oublier.
  - **Timeline comparative** : superposer les événements système aux changements récents.

**4. Identify the root cause — la racine**

- La racine est le facteur le plus en amont **sur lequel on peut agir** : souvent un défaut de processus, d'outil ou de garde-fou — pas une personne (§30.4).
- Critère de validation : **« si cette cause disparaît, le problème ne peut plus se reproduire ? »** — si non, on n'a pas la racine, on a encore un symptôme.
- RAS : il peut y avoir plusieurs racines (une technique + une de monitoring + une de process) — toutes méritent une action item.

**5. Solution — définir les solutions**

- Une solution par racine/facteur, avec l'effort et l'impact attendus :
  - **Corrective** : réparer maintenant (fix du bug).
  - **Préventive** : empêcher la répétition (test, garde-fou, checklist, validation de config).
  - **Détective** : détecter plus tôt (alerte, dashboard, sonde).
- Prioriser par le coût du risque : la racine la plus dangereuse d'abord — mais plusieurs petites actions rapides valent mieux qu'un grand plan.

**6. Implement & monitor — implémenter puis surveiller**

- **Implémenter** : chaque solution devient une **action item avec owner et deadline** (§5.4, §30.3) — trackée dans le backlog, revue périodiquement.
- **Surveiller** : après implémentation, vérifier que ça marche :
  - le symptôme initial ne réapparaît pas (surveiller le SLI concerné),
  - l'alerte/le test ajouté se déclenche bien (test du garde-fou, §24.2),
  - le taux de récurrence du type d'incident baisse sur les semaines suivantes.
- **Si le problème revient :** la RCA était incomplète — recommencer avec les nouvelles données (la récurrence est une donnée, pas une fatalité).

### 31.2 Récapitulatif du flux

```
Définir (quoi, où, quand, combien)
   → Collecter (métriques, logs, configs, changements — fenêtre large)
   → Facteurs (trigger + conditions ; 5 whys, fishbone)
   → Racine (« disparaît-elle → le problème disparaît ? »)
   → Solutions (corrective / préventive / détective)
   → Implémenter (action items : owner + deadline)
   → Surveiller (récurrence ? garde-fous actifs ?) ── sinon, recommencer
```

> **En une ligne :** la RCA est un tunnel en 6 étapes — définir, collecter, facteurs, racine, solutions, implémenter + surveiller — dont l'issue n'est pas un coupable mais un **système corrigé** dont on a vérifié que le problème ne revient plus.

---

**Liens :** [[incident-response]] · [[error-budget]] · [[monitoring]]
