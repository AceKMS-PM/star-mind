---
tags: [sre, on-call, playbook, incident-response, kodecloud]
---

# Incident Response — on-call & playbooks

## 24. Incident Response — on-call et playbooks

**Définition rookie :** l'incident response est l'organisation qui fait réagir **la bonne personne, avec les bonnes instructions, en peu de temps**. Deux briques : la **structure on-call** (qui est en ligne, qui escalade) et les **playbooks** (quoi faire, étape par étape).

**Analogie :** les pompiers. La garde (on-call) : qui dort au poste, qui remplace. Le protocole (playbook) : en cas d'incendie de type X, voici les étapes, voici qui prévenir, voici où couper le gaz. Personne n'improvise un plan à 3 h du matin.

### 24.1 Structure on-call — la garde

**Rôles de garde (peuvent se répartir entre personnes) :**

| Rôle | Fonction |
|---|---|
| **On-call primaire** | reçoit les pages, ack, applique les playbooks |
| **On-call secondaire (backup)** | prend le relais si le primaire ne répond pas (escalade auto), aide en escalade |
| **Incident Commander (IC)** (activé sur incident majeur) | coordonne sans « réparer » : délégue, arbitre, décide (§5.3 ([[incidents]])) |
| **Comms lead** (si l'incident dure/public) | communique aux stakeholders et utilisateurs |

**Règles d'un bon on-call :**
- **Rotation claire** : une semaine (ou selon taille), planifié à l'avance, avec le backup connu des deux côtés.
- **Handover écrit** : à chaque rotation, transfert des incidents ouverts, alertes bruitées, changements récents à surveiller.
- **Charge proportionnée** : une rotation qui réveille > 2-3 nuits par semaine brûle l'équipe (toil de garde) — signal à traiter (§2 ([[sre-kodecloud]])).
- **Équitable et documenté** : le calendrier est public, les exceptions (congés) sont couvertes.
- **Escalade en chaîne, avec délais** : primaire (5 min d'ack) → secondaire (5 min) → lead d'équipe → manager. Chaque saut est automatique (le paging tool le fait), jamais à l'improviste.

### 24.2 Playbooks — le mode d'emploi de la panne

**Définition :** un playbook (ou runbook) est un document **écrit avant l'incident** qui permet à une personne correctement motivée de gérer un type d'incident sans improviser.

**Structure d'un playbook (les 5 sections) :**

**1. Trigger condition — quand s'active-t-il ?**
- L'alerte exacte qui déclenche (nom de l'alerte, seuil, durée) : ex. « `ErrorRateCritical` : 5xx > 1 % pendant 10 min ».
- Les conditions de NON-activation (pour éviter de dérouler ce playbook à tort).

**2. Impact — ce que l'utilisateur subit**
- Ce qui ne marche pas, pour qui, la gravité (sev1/sev2…) : ex. « les utilisateurs ne peuvent pas payer — perte de revenus directe ».
- Le lien avec le SLO violé (§1 ([[sli-slo-framework]])) et la criticité du service (§13.2 ([[sli-slo-framework]])).

**3. Steps-by-step — les actions dans l'ordre**
- Des étapes **numérotées et impératives**, chacune vérifiable :
  ```
  1. Vérifier le dernier déploiement : `kubectl rollout status ...` (si < 1 h → rollback §19 ([[change-deployment]]))
  2. Vérifier la dépendance DB : dashboard X, latence < 100 ms attendue
  3. Si DB lente : activer le mode dégradé (flag `degraded-mode`)
  4. Sinon : scale-out des workers (runbook capacités §22.5 ([[capacity-planning]]))
  5. Confirmer la récupération : sonde synthétique verte + p99 < seuil pendant 15 min
  ```
- Les **commandes à copier-coller** (prêtes, testées), pas des descriptions vagues.
- Les points de décision explicites (« si A → aller à 5 ; si B → aller à 7 »).

**4. Links to dashboards & information**
- Le dashboard de l'incident (§15 ([[dashboard]])), les traces/logs (§9 ([[observability]])), le registre des changements (§19.2 ([[change-deployment]])), le status page, le canal de coordination (Slack/salon dédié).
- Chaque étape pointe vers son outil — un playbook sans liens force à chercher pendant que ça brûle.

**5. Escalation criteria & contacts**
- **Quand escalader** : conditions écrites (ex. « si non récupéré en 30 min », « si impact > X % d'utilisateurs », « si donnée corrompue suspectée »).
- **Vers qui** : noms/canaux précis avec horaires de disponibilité (owner du service, expert DB, on-call de l'infra, direction si sev1).
- La règle : **escalade tôt plutôt que tard** — attendre de s'épuiser avant d'appeler l'expert est l'erreur classique.

**Et le 6e ingrédient : recovery & test**
- **Recovery** : le playbook se termine par les critères de récupération (métriques à la baseline, sondes vertes, budget restant) et les actions post-incident (post-mortem requis ? §21.2 ([[change-deployment]]), cleanup des mesures temporaires).
- **Test** : un playbook non testé est un document mort. Tester régulièrement : **game days** (déclencher volontairement le scénario en staging, voire prod contrôlée), exécuter les étapes en réel, corriger ce qui a changé. Après chaque incident réel, le playbook est **mis à jour avec ce qu'on a appris** (§5.4 ([[incidents]])) — c'est le produit du post-mortem.

### 24.3 Le standard de qualité d'un playbook

| Critère | Test |
|---|---|
| Actionnable | quelqu'un d'autre que l'auteur peut-il l'exécuter ? |
| À jour | date de dernière validation + révisé après chaque incident |
| Rapide à trouver | indexé par nom d'alerte (l'alerte pointe vers son playbook) |
| Testé | exécuté dans un game day récent |
| Bref | 1-2 pages ; les détails vivent dans les dashboards/liens, pas dedans |

> **En une ligne :** l'on-call définit **qui** (primaire, backup, IC, chaîne d'escalade automatique) ; le playbook définit **quoi** — trigger + impact + étapes numérotées + liens + critères d'escalade + critères de récupération — et il ne vaut que s'il est **testé** et mis à jour après chaque incident.

---

## 29. Structure de réponse — le modèle IMAG (Incident Management At Google)

**Définition rookie :** IMAG est le système de gestion d'incidents de Google, adapté de l'**ICS** (Incident Command System), le standard américain pour gérer les urgences physiques (feux de forêt, séismes — créé par les pompiers en 1968). L'idée centrale : un incident majeur se gère comme une urgence réelle — **structure claire, rôles définis, communication centralisée** — pas comme une improvisation en canal Slack.

**Analogie :** la caserne de pompiers. Quand le feu est gros, on n'a pas « tout le monde qui fait tout » : il y a un **chef d'agrès** (IC) qui coordonne, un **opérateur radio** (CL) qui informe, et des **pompiers** (OL + équipe) qui éteignent. C'est exactement la structure IMAG transposée à l'informatique.

### 29.1 Les 3Cs — le cœur du modèle

Tout le système IMAG repose sur trois responsabilités du gestionnaire d'incident :

| 3C | Signification | En pratique |
|---|---|---|
| **Coordinate** | organiser les efforts des équipes qui répondent | attribuer les tâches, séquencer, arbitrer |
| **Communicate** | faire circuler l'information dans les deux sens | updates régulières aux stakeholders, point d'entrée unique |
| **Control** | garder la maîtrise de la situation | décider du rythme, des priorités, des escalades |

### 29.2 Les rôles IMAG — la hiérarchie

```
        Incident Commander (IC)
        ├── Communications Lead (CL)
        └── Operations Lead (OL)
                └── répondants techniques
```

| Rôle | Fonction | Ne fait PAS |
|---|---|---|
| **Incident Commander (IC)** | coordonne la réponse (3Cs), décide du rythme, arbitre, déclenche les escalades | « réparer » lui-même |
| **Communications Lead (CL)** | updates régulières aux stakeholders, point de contact des communications entrantes, status page | toucher au système |
| **Operations Lead (OL)** | dirige les répondants techniques : mitigation, minimisation de l'impact utilisateur, résolution | gérer la communication ou la coordination |

- **Pourquoi séparer :** on ne peut pas investiguer sérieusement si on répond au stakeholder toutes les 5 minutes, ni coordonner si on est la tête dans les logs. Chaque rôle protège la concentration des autres.
- **Le déclencheur devient IC (par défaut)** : la personne qui déclare l'incident prend le rôle d'IC — ou délègue immédiatement pour continuer l'investigation en OL.
- **Centralisation de la communication (war room)** : tous les répondants se réunissent en un seul lieu — physique ou virtuel (canal dédié, salon incident) — pour communiquer en temps réel. Pas de threads privés parallèles.

### 29.3 Le cycle de vie de l'incident (5 phases)

1. **Detection & Declaration** — trier, décider si on **déclare** un incident et sa **sévérité** (P0–P3, §25).
2. **Mitigation** — réduire l'impact utilisateur **vite** : workarounds, rollback, bascules de trafic (l'objectif est d'arrêter le saignement, pas de comprendre).
3. **Investigation** — collecter logs, traces, métriques pour identifier la **cause racine** (§9, §19.1).
4. **Resolution** — implémenter et **vérifier** le fix permanent ; confirmer la santé du service (métriques à la baseline, sondes vertes).
5. **Post-Incident** — post-mortem **blameless**, documentation des leçons, mise à jour des runbooks (§5.4, §24.2).

> **Mitigation ≠ Resolution :** la mitigation (rollback, failover) rend le service à nouveau utilisable **sans comprendre le problème** ; la résolution le corrige pour de bon. Confondre les deux fait soit traîner l'impact (on cherche la cause avant de couper), soit masquer le bug (on rollback et on oublie).

### 29.4 La déclaration — le point d'entrée

```
Identifier un incident potentiel (alertes, users)
   → une réponse formelle est-elle requise ?
        ├── non → fin (traité comme ticket)
        └── oui → assigner un Incident Commander
                  → déclarer l'incident + assigner la sévérité (§25)
                  → assembler l'équipe de réponse
```

- **Un incident n'existe officiellement qu'à partir de sa déclaration** (IC assigné + sévérité). Avant ça, c'est une alerte de plus.
- Déclarer **tôt** est moins coûteux que déclarer tard : on peut toujours redescendre la sévérité (§25.2), pas rattraper le temps perdu.

### 29.5 Exemple de timeline IMAG (incident paiement)

```
14:15 — Alertes multiples → incident potentiel identifié et déclaré
14:20 — IC assigné, sévérité fixée (P1)
14:25 — Équipe assemblée ; IC fixe le rythme des updates ;
        CL commence les status updates ; OL rassemble les répondants
14:45 — Mitigation : rollback initié, trafic basculé sur les backups,
        service partiellement rétabli
15:30 — Rollback terminé, paiements vérifiés, service rétabli
(+ post-mortem blameless sous 48 h, §5.4)
```

> **En une ligne :** IMAG transpose la gestion d'urgence à l'IT — les **3Cs** (coordinate, communicate, control) portés par une hiérarchie **IC → CL + OL**, un cycle en 5 phases (déclarer → mitiger → investiguer → résoudre → post-incident) et une communication centralisée en war room.


---

**Liens :** [[incidents]] · [[monitoring]]
