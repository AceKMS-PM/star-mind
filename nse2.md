# NSE2 — notes de session

---

## Traditional firewall (fiche)

> **Définition rookie :** le firewall « traditionnel », c'est le firewall de la **génération précédente** (stateless ou stateful, voir [[firewall-generations]]) qui travaille uniquement sur le **réseau** : IP, ports, protocole (le [[five-tuple]]). Il filtre le trafic **à la frontière** du réseau — le périmètre — sans regarder le contenu ni savoir *qui* est derrière l'IP.

**Analogie :** le gardien du parking d'un immeuble. Il regarde la plaque d'immatriculation (IP), le type de véhicule (protocole) et la porte d'entrée visée (port). Il ne sait pas **qui** conduit, ni **ce qu'il y a dans le coffre**. Si quelqu'un entre avec une plaque autorisée, il passe partout — le gardien ne revérifie rien à l'intérieur.

## 1. Ce qu'un firewall traditionnel fait (et ne fait pas)

```
Internet ──► [ FIREWALL TRADITIONNEL ] ──► Réseau interne
              filtre sur :                 règle unique pour tout
              - IP source/destination      l'intérieur
              - ports                      ("inside = trusted")
              - protocole
              - état de connexion (stateful)
```

**Ce qu'il regarde :**
- Le **5-tuple** (IP src/dst, ports src/dst, protocole)
- L'**état** de la connexion (table d'état, s'il est stateful)

**Ce qu'il NE regarde PAS :**
- Le **contenu** du paquet (payload, application) → pas de DPI
- L'**identité** de l'utilisateur → il ne connaît que l'IP, pas la personne
- L'**application** → `443/tcp` = « du HTTPS », qu'il s'agisse du web, d'un tunnel SSH ou d'exfiltration de données
- Le trafic **interne** → une fois derrière le firewall, les machines se font souvent confiance

## 2. L'architecture typique

Le firewall traditionnel incarne le modèle du **château fort** (voir [[perimeter-vs-zerotrust]]) :

| Élément | Rôle |
|---------|------|
| **Zone interne** (inside/LAN) | réseau de confiance — peu ou pas de filtrage |
| **Zone externe** (outside/WAN) | Internet — tout le filtrage se fait ici |
| **DMZ** | zone tampon pour les serveurs exposés (web, mail) — accès depuis l'extérieur autorisé seulement vers la DMZ |
| **Règles** | « inside peut joindre outside », « outside ne joint que la DMZ sur 80/443 », « deny all » par défaut |

```
        Internet
           │
   ┌───────┴───────┐
   │   FIREWALL    │
   └───┬───────┬───┘
       │       │
     DMZ      LAN
   (serveurs) (postes de travail — confiance totale)
```

**Exemples de firewalls traditionnels :** ACL sur routeur Cisco (stateless), iptables/conntrack, pf (BSD), UFW (voir [[ufw]]).

## 3. Pourquoi ça ne suffit plus

| Faiblesse | Conséquence |
|-----------|-------------|
| Filtrage **par IP et port** | le trafic malveillant passe par les ports autorisés (443) |
| Aveugle au **contenu** | malware, SQLi, exfiltration passent « dans le tunnel HTTPS autorisé » |
| Aveugle à l'**identité** | n'importe qui sur une IP autorisée passe (vol de session, poste compromis) |
| Confiance interne | une fois dedans, **mouvement latéral** libre (voir [[assumed-breach]]) |
| Nuage / télétravail | le périmètre explose : SaaS, VPN, mobile — il n'y a plus « une » frontière |
| Règles statiques | pas d'analyse comportementale, pas de threat intelligence |

> Le scénario d'attaque classique : un poste du LAN est compromis (phishing, voir [[social-engineering]]) → l'attaquant est **derrière** le firewall → plus aucun filtrage interne → mouvement latéral → le firewall traditionnel n'a rien vu.

## 4. Traditional firewall vs NGFW

| | Traditional (2e gen) | NGFW (4e gen) |
|--|----------------------|---------------|
| **Regarde** | 5-tuple + état | 5-tuple + état + contenu + identité |
| **Application** | non (juste le port) | oui (application awareness) |
| **Utilisateur** | non (juste l'IP) | oui (user-based policies) |
| **HTTPS** | aveugle | SSL/TLS inspection |
| **Menaces connues** | non | IPS + threat intelligence |
| **Modèle** | château fort (périmètre) | segmenté, appliqué au flux |

⚠️ « Traditional » ne veut pas dire « inutile » : le stateful reste le **socle** de tout firewall, y compris du NGFW (qui est un stateful + des capacités en plus). Et pour du filtrage simple et rapide, ça suffit toujours.

## 5. Pièges rookie

| Piège | Réalité |
|-------|---------|
| « Mon firewall me protège » | Il protège la **frontière**, pas l'intérieur — voir [[perimeter-vs-zerotrust]] |
| « Derrière le firewall = de confiance » | C'est exactement l'hypothèse que le Zero Trust remet en cause |
| « Le firewall bloque les malwares » | Non : il bloque des **ports/IP** ; il faut un NGFW/IPS/antivirus pour le contenu (voir [[malware]]) |
| « Stateful = traditionnel = dépassé » | Le stateful est la base du NGFW lui-même ; « dépassé » concerne l'**usage exclusif** du filtrage réseau |
| « Un seul firewall suffit » | Défense en profondeur : firewall + segmentation interne + IPS + monitoring |

## 6. En une ligne

> Le firewall traditionnel filtre le flux **réseau** (IP, port, protocole, état) à la **frontière** du périmètre — efficace pour bloquer des ports, aveugle au contenu, à l'application et à l'identité, d'où sa complémentarité (pas son remplacement) avec le NGFW et le Zero Trust.

*Liens logiques : les générations de firewalls → [[firewall-generations]] · le 5-tuple filtré → [[five-tuple]] · règles concrètes → [[ufw]] · périmètre vs Zero Trust → [[perimeter-vs-zerotrust]] · hypothèse de compromission interne → [[assumed-breach]]*

---

## Complément — le NGFW agit sur les couches 3, 4 et 7

C'est **la** différence fondamentale : le firewall traditionnel ne voit que la couche **réseau (3)** et une partie du **transport (4)** via le 5-tuple. Le NGFW, grâce au **DPI (Deep Packet Inspection)**, remonte jusqu'à la couche **application (7)**.

### Ce que chaque couche donne au NGFW

| Couche OSI | Le NGFW y voit | Ce qu'il peut en déduire |
|------------|----------------|--------------------------|
| **3 — Réseau** | IP source/destination | qui parle à qui (segmentation, géolocalisation, listes noires) |
| **4 — Transport** | ports, protocole, **en-têtes TCP** (flags, séquences) | état de la connexion, SYN flood, scans de ports, ports utilisés par des apps non prévues |
| **7 — Application** | **en-têtes applicatifs + corps (body)** du flux | quelle application réellement, requêtes HTTP, payloads, malwares, commandes C2, exfiltration |

### DPI — Deep Packet Inspection : headers **et** body

```
Paquet TCP vu par le firewall :

┌──────────────────────────────────────────────────┐
│  En-tête IP      → couche 3  (les 2 firewalls)   │
│  En-tête TCP     → couche 4  (les 2 firewalls)   │
│  ────────────────────────────────────────────────│
│  Payload / Body  → couche 7  (NGFW seulement)    │
│    - en-tête applicatif : "GET /login HTTP/1.1"  │
│      Host, User-Agent, Content-Type…             │
│    - corps : paramètres POST, cookies,           │
│      fichiers, données exfiltrées…               │
└──────────────────────────────────────────────────┘
```

**Le firewall traditionnel s'arrête à la ligne du milieu.** Le DPI lui, ouvre le payload et le passe dans des moteurs de détection (signatures, heuristique, analyse protocolaire).

### Ce que ça permet concrètement

- **Application awareness** : distinguer « HTTPS générique » vs « SSH sur le port 443 » vs « client WhatsApp » — même port, applications différentes
- **Détection applicative** : SQLi, XSS, path traversal dans le corps des requêtes HTTP
- **Malware / C2** : signatures dans le payload, détection de trafic de command-and-control
- **Exfiltration** : volume et contenu anormal sortant, même sur un port autorisé
- **Contrôle applicatif** : « Alice peut utiliser YouTube, mais sans upload de fichiers »

### Nuances à garder en tête

| Nuance | Réalité |
|--------|---------|
| « Le DPI voit tout » | Pas le trafic **chiffré** : il faut la **SSL/TLS inspection** (le NGFW déchiffre avec un MITM légitime, sinon il ne voit que le SNI/métadonnées) |
| « DPI = gratuit » | Non : le DPI coûte en **latence et CPU**, d'où le prix des NGFW |
| « DPI = analyse du contenu » | Le DPI analyse aussi la **structure** du protocole (conformité aux RFC) — un flux qui viole le protocole est suspect même sans signature |
| « Le NGFW remplace le WAF » | Complémentaire : le WAF est spécialisé HTTP (voir [[sheets]]), le NGFW est transversal |

### En une ligne (complément)

> Le firewall traditionnel filtre ce que **dit** l'enveloppe (couche 3-4) ; le NGFW grâce au DPI lit **la lettre** — en-têtes et corps applicatifs (couche 7) — et c'est là qu'il attrape ce que le 5-tuple laisse passer.

---

## Complément — contrôler par application, pas par port

**Le cœur du changement de paradigme :** l'ancien firewall filtre par **port**. Pour « empêcher » une application, il doit bloquer le port qu'elle utilise — et donc bloquer **toutes** les applications qui transitent par ce port, bonnes et mauvaises. Le NGFW, avec son inspection couche 7, identifie **l'application elle-même** et décide par application.

### Le problème du filtrage par port

```
Port 443 autorisé (obligatoire : c'est le web) :
┌─────────────────────────────────────────────┐
│  sur le port 443, on ne sait pas c'est :    │
│    ✔ Microsoft 365        ← nécessaire      │
│    ✔ Google Workspace     ← nécessaire      │
│    ✘ WhatsApp Web         ← prohibited      │
│    ✘ tunnel SSH sortant   ← dangereux       │
│    ✘ exfiltration HTTPS   ← attaque         │
└─────────────────────────────────────────────┘

Firewall traditionnel : tout le 443 passe → il ferme les yeux
NGFW : identifie l'app dans le flux → laisse/distingue/bloque PAR application
```

**Cas d'école :** pour bloquer BitTorrent, l'ancien firewall bloquait les ports 6881-6999. BitTorrent a simplement **migre vers 443** (et du chiffrement). Seule l'inspection applicative détecte le protocole BitTorrent quel que soit son port.

### Les capacités NGFW (au-delà du DPI)

| Capacité | Rôle |
|----------|------|
| **Application control** | filtrer par application identifiée (pas par port) : autoriser, refuser, ou autoriser avec limites (ex. YouTube sans upload) |
| **Segmentation interne** | des firewalls/espaces entre les zones internes : LAN séparé du serveur, serveurs entre eux — le mouvement latéral devient impossible (voir [[assumed-breach]]) |
| **Access control** | décisions d'accès par identité (utilisateur, groupe, appareil) et non par IP seule |
| **SSL/TLS inspection** | déchiffrer le trafic HTTPS pour l'inspecter, puis le rechiffrer vers le serveur (MITM légitime) — sans ça, le DPI est aveugle sur ~90 % du web |
| **Sandboxing** | exécuter les fichiers suspects (pièces jointes, téléchargements) dans une VM jetable pour observer leur comportement avant de les laisser passer |
| **Capacités IA/ML** | analyse comportementale : baseline du trafic normal, détection d'anomalies, scoring de risque, identification d'applis inconnues (évasion de protocole) |
| **Threat intelligence** | flux d'IOCs (IP, domaines, hash de malwares) intégrés aux règles |

### Le piège du « port fiable »

| Piège | Réalité |
|-------|---------|
| « 443 est un port de confiance » | C'est le port préféré des attaquants : malware-over-HTTPS, C2, exfiltration — car tout le monde l'autorise |
| « Bloquer le port = bloquer l'app » | Non : l'app change de port (BitTorrent → 443, C2 → DNS tunneling sur 53, voir [[dns]]) |
| « Autoriser un port = autoriser ce service » | Non : rien n'empêche de faire du SSH sur le 443 — seul le DPI détecte la supercherie |

---

## Complément — anatomie d'une règle de firewall

Toute règle, du plus vieil iptables au dernier NGFW, se décompose en **composants** et une **action** :

```
┌────────────────────────────────────────────────────────┐
│  RÈGLE =                                               │
│                                                        │
│  SI  source      (IP / zone / utilisateur)             │
│  ET  destination (IP / zone / utilisateur)             │
│  ET  protocole   (TCP / UDP / ICMP…)                   │
│  ET  port        (dst 443, 22, any…)                   │
│      + service/app  (NGFW : "YouTube", "SSH")          │
│      + planning / schedule (NGFW : horaires)           │
│  ALORS  <action>                                       │
│                                                        │
│  Les règles s'évaluent DANS L'ORDRE :                  │
│  première correspondance gagne (top-down)              │
└────────────────────────────────────────────────────────┘
```

### Les composants

| Composant | Traditional | NGFW |
|-----------|-------------|------|
| **Source** | IP / subnet | + utilisateur/groupe, zone |
| **Destination** | IP / subnet | + zone, FQDN (nom de domaine) |
| **Protocole** | TCP/UDP/ICMP | idem |
| **Port** | port/ports | + application (couche 7) |
| **Action** | allow / deny | + inspect, authenticate, etc. |
| **Log** | optionnel | log + tags + annotation (traçabilité) |

### Les champs additionnels (NGFW)

Au-delà des 5 composants de base, le NGFW enrichit la règle avec des champs que le firewall traditionnel n'a pas — c'est là que se joue le filtrage « intelligent » :

| Champ additionnel | Ce qu'il ajoute | Exemple |
|-------------------|-----------------|---------|
| **User policies (identité)** | la règle s'applique à un **utilisateur/groupe**, pas à une IP — l'IP change (DHCP, mobile), l'identité non | `from "HR-group"` plutôt que `from 192.168.1.0/24` (l'utilisateur s'authentifie : SSO, LDAP, captive portal) |
| **Application / App-ID** | la règle vise une **application** identifiée au lieu d'un port | `app "YouTube"` au lieu de `port 443` |
| **Service / App-sous-fonction** | filtrer au sein d'une application : autoriser la lecture mais pas l'upload | `YouTube allow, file-upload deny` |
| **Header / Body (couche 7)** | inspecter le contenu applicatif : en-têtes HTTP (Host, User-Agent, URL) et corps (paramètres POST, fichiers) | bloquer `POST /upload` vers X, filtrer un User-Agent suspect, détecter SQLi dans le body |
| **TLS/SSL profile** | si le trafic est chiffré : **déchiffrer (inspect)** ou laisser chiffré — avec la CA interne qui signe | `ssl-inspect "inbound-employees"` — sans ce champ, le DPI ne voit que le SNI du handshake |
| **Zone / interface** | d'où vers où (inside → outside, DMZ) | `from LAN-zone to WAN-zone` |
| **URL profile / catégories** | filtrer par catégorie de site web (phishing, malware, gambling…) | `url-category "phishing" → deny` |
| **Threat profile** | quel moteur de détection appliquer au flux | antivirus, IPS signatures, spyware, wildcard |
| **Schedule / planning** | fenêtre temporelle d'application | `app "YouTube" allow 12h-14h` |
| **QoS / shaping** | limiter la bande passante d'une app | `streaming → 10 Mbps` |
| **Log + tagging** | journalisation enrichie et traçabilité | `log yes, tag "audit-2026"` |

### Exemple NGFW complet (pseudo-langage)

```
rule: "HR social media"
  source        : group "HR"           ← user policy
  destination   : any
  zone          : LAN → WAN
  application   : "Facebook", "YouTube" ← App-ID, pas port 443
  url-category  : social-networking
  header/body   : inspect HTTP          ← analyse couche 7
  tls           : decrypt (CA interne)  ← voir le contenu chiffré
  threat profile: antivirus + URL filtering
  schedule      : 12:00-14:00 uniquement
  action        : allow, QoS 5 Mbps
  log           : yes, tag "social-audit"
```

**Comparaison avec l'équivalent traditionnel :**
```
# Traditionnel — tout ce que tu peux écrire :
allow tcp from 192.168.1.0/24 to any port 443
# → tout le 443 passe, pour tout le monde, tout le temps, sans voir le contenu
```

### Les actions

| Action | Effet | Nuance |
|--------|-------|--------|
| **Allow** | le trafic passe | souvent avec inspection applicative en NGFW |
| **Deny** | le trafic est refusé | pas de réponse au paquet |
| **Drop / Reject** | variante du refus | **Drop** : paquet silencieusement jeté (l'émetteur attend le timeout) · **Reject** : réponse active (ICMP port unreachable / TCP RST) — plus propre pour l'intérieur, plus discret pour l'extérieur |
| **Authenticate** | exige une identification avant de décider | le NGFW demandant l'utilisateur (Captive Portal, SSO) pour appliquer des règles basées sur l'identité |
| **Log** | journaliser l'événement | s'applique à toute règle (allow **et** deny) — sans log, pas de détection ni d'audit |

**Exemple concret :**

```
# NGFW (pseudo-langage) :
rule 1: from "HR-group" to "internet" app "Facebook"      → deny   + log
rule 2: from "HR-group" to "internet" app "web-browsing"  → allow  + log
rule 3: from any to "internal-dmz"                        → authenticate
rule 4: from any to any                                   → deny   + log   # default deny
```

### Ordre des règles — first-match behavior

**Le principe :** les règles s'évaluent **de haut en bas**, et la **première qui correspond gagne** (first-match) — l'évaluation s'arrête là. L'ordre n'est donc pas un détail de présentation : il **détermine le comportement réel** du firewall.

```
Règle 1 : deny  "Facebook"  pour "HR-group"   ← spécifique
Règle 2 : allow "web-browsing" pour "HR-group" ← générale

✅ Cet ordre marche : Facebook est bloqué, le reste du web passe.

Règle 1 : allow "web-browsing" pour "HR-group" ← générale
Règle 2 : deny  "Facebook"  pour "HR-group"   ← jamais évaluée !

❌ Ordre inversé : la règle générale matche en premier
   (Facebook EST du web-browsing) → la règle deny est
   "shadowed" (masquée) → Facebook passe.
```

### La règle d'or : du plus spécifique au plus général

```
   ┌─ 1. allow/deny SPÉCIFIQUES   (une app, un user, une destination)
   │  2. allow GÉNÉRIQUES          (web-browsing pour un groupe)
   │  3. deny EXPLICITES           (logs des catégories interdites)
   └─ 4. default deny              (deny all any any — toujours en bas)
```

**Pourquoi le spécifique en haut :** une règle spécifique (app « Facebook », user « HR ») matche un sous-ensemble de ce qu'une règle générale matche. Si la générale est au-dessus, elle « capture » le trafic avant que la spécifique ne soit vue.

### Les erreurs classiques liées à l'ordre

| Erreur | Conséquence |
|--------|-------------|
| Règle générale **au-dessus** d'une spécifique | la spécifique est **masquée** (shadowed) → jamais appliquée, mais personne ne le voit |
| Pas de **default deny** en bas | selon la plateforme, le comportement par défaut varie (souvent deny implicite, mais mieux vaut l'écrire) |
| Règles **redondantes** (doublons) | incompréhensibles à l'audit, ralentissent l'évaluation |
| Règles **trou** (permissive en milieu de liste) | contournent toutes les deny en dessous |
| Insertion en **fin de liste** par réflexe | la nouvelle règle est après le deny all → inappliquée |

### Les outils anti-erreurs

Les NGFW modernes détectent ces problèmes automatiquement :
- **Shadowed rule detection** : « cette règle n'est jamais atteinte »
- **Unused rule detection** : règle dont les compteurs de hits sont à zéro depuis X mois → à supprimer
- **Rule hit counters** : prouve qu'une règle est réellement utilisée
- **Best practice advisor** : Palo Alto « Policy Optimizer », FortiGate « Rule usage »

### En une ligne (complément)

> Ordre des règles = ordre de priorité : du **spécifique en haut** au **général en bas**, avec le **default deny** en dernier — car en first-match, une règle jamais atteinte est une règle morte, et une règle trop large en haut est une porte ouverte.

---

## Complément — le deny implicite

**Principe :** derrière le « deny all » explicite se cache une vérité importante : **tout firewall refuse par défaut ce que aucune règle n'autorise**. C'est le **deny implicite** (implicit deny).

```
Trafic arrive → compare aux règles de haut en bas
             → une règle matche ? → appliquer (allow ou deny)
             → AUCUNE règle ne matche ?
                → deny implicite (automatique, invisible)
```

| | Explicit deny | Implicit deny |
|--|---------------|---------------|
| **Visible** | oui, dans la liste des règles | non, elle n'existe pas dans la liste |
| **Journalisable** | oui (log + annotation) | souvent **non** (pas de règle à logger) |
| **Contrôlable** | on choisit l'action, le log | aucun contrôle |
| **Position** | en bas de liste | après tout le reste, par défaut du moteur |

**Pourquoi écrire le deny explicite alors qu'il est implicite ?**
- **Visibilité** : le trafic bloqué par le deny implicite est souvent **invisible dans les logs** — on ne sait pas ce qu'on a bloqué
- **Compteurs** : les hit counters ne marchent que sur des règles explicites
- **Audit** : « que fait le firewall ? » exige une liste lisible, sans règle fantôme

> Bonne pratique : le **default deny explicite + log** en dernière règle. On ne s'appuie jamais sur le deny implicite seul.

### En une ligne (complément)

> Le deny implicite refuse automatiquement tout ce qu'aucune règle n'autorise — mais invisible et non journalisé ; on l'écrit donc explicitement avec log pour voir ce qu'on bloque.

---

## Complément — user auth sur les NGFW : l'identity-based access

**Le problème :** une IP n'est pas une personne. Avec le DHCP, le VPN, le BYOD, l'IP change et plusieurs users partagent un poste. Les user policies du NGFW exigent donc de savoir **qui** est derrière le flux → **identity-based auth**.

```
Flux arrive → NGFW : « qui es-tu ? »
            → authentification (un ou plusieurs facteurs)
            → identité résolue → appliquer les règles user/group
```

### Les facteurs d'authentification

| Facteur | Ce que c'est | Exemples |
|---------|--------------|----------|
| **Quelque chose que tu SAIS** | secret mémorisé | mot de passe, PIN |
| **Quelque chose que tu POSSÈDES** | objet/token physique ou logiciel | smartphone (push), token TOTP, badge, **certificat** |
| **Quelque chose que tu ES** | biométrie | empreinte, visage (FIDO2/WebAuthn) |
| **MFA** = 2 facteurs minimum de catégories **différentes** | mot de passe + code TOTP ≠ MFA si les deux sont « ce que tu sais » | password + app d'authentification |

### Où sont les identités : LDAP / AD

```
┌──────────────┐   auth (login + password + MFA)   ┌──────────────┐
│    NGFW      │ ◄──────────────────────────────►  │  LDAP / AD   │
│              │   vérification des credentials    │ (référentiel │
│              │   résolution des groupes          │  identités)  │
└──────────────┘                                   └──────────────┘
```

- **AD (Active Directory)** : le référentiel d'identité de l'entreprise Windows — users, groupes, passwords (Kerberos)
- **LDAP** : le protocole standard pour interroger ce référentiel (AD est un serveur LDAP)
- Le NGFW **ne stocke pas** les credentials : il **délègue** la vérification au LDAP/AD, puis récupère l'appartenance aux groupes (ex. « HR », « IT ») pour appliquer ses règles
- Alternative : **SAML/OIDC** avec un IdP (Azure AD/Entra ID, Okta)

### SSO (Single Sign-On)

**Principe :** l'utilisateur s'authentifie **une fois** (à l'ouverture de session, ou auprès de l'IdP), et toutes les applications/le firewall réutilisent cette identité — sans re-saisie.

- Mécanismes : **SAML**, **OIDC**, Kerberos (AD), ou agent sur le poste qui transmet le login au NGFW
- Avantage : l'identité circule → les user policies s'appliquent **sans friction** (sans captive portal à chaque connexion)
- En entreprise : le poste est joint au domaine → la session Windows == l'identité

### Certificate-based auth

**Principe :** l'identité est prouvée par un **certificat X.509** posé sur l'appareil (ou l'utilisateur), signé par la CA de l'entreprise (voir [[pki]], [[ca-trust]]).

```
Client → présente son certificat → NGFW vérifie :
        - signé par la CA de confiance ?
        - non expiré ?
        - pas révoqué ? (CRL/OCSP)
        → identité extraite du champ Subject (user/group)
```

| | Credentials (login/pass) | Certificat |
|--|--------------------------|------------|
| **Vol de cred** | phishable (voir [[social-engineering]]) | le certificat **ne quitte pas** l'appareil |
| **MFA natif** | non (il faut ajouter un 2e facteur) | « ce que tu possèdes » = déjà un facteur |
| **Révocation** | changer le mot de passe | CRL / OCSP (révoquer le certificat) |
| **Usage** | partout | 802.1X réseau, VPN, machines (device cert) |

### User & group access policies

```
rule: "dev → prod interdit"
  user/group : "IT-devs"        ← identité, pas IP
  destination: zone "PROD"
  action     : deny + log

rule: "IT-devs → prod, avec auth MFA"
  user/group : "IT-devs"
  destination: zone "PROD"
  action     : authenticate (MFA) puis allow
```

> C'est le socle du **Zero Trust** : « qui es-tu, de quel appareil, pour quoi » — jamais « quelle IP » (voir [[perimeter-vs-zerotrust]], [[zero-trust-access-rbac]], [[authentication]]).

### En une ligne (complément)

> L'identity-based auth du NGFW remplace « l'IP de confiance » par « la personne vérifiée » : credentials délégués à un LDAP/AD, SSO pour la friction zéro, MFA pour le facteur unique, certificats pour le poste — et les politiques s'appliquent aux **utilisateurs et groupes**, pas aux adresses.

---

## Complément — détection des malwares : signature vs comportement vs threat intelligence

### 1. Signature-based detection

**Principe :** comparer ce qu'on observe (fichier, flux, paquet) à une **base de signatures** — des empreintes de malwares connus, maintenues par le vendeur.

```
Fichier/flux → hash ou motif binaire → base de signatures → match ? → bloque
```

| Forces | Faiblesses |
|--------|------------|
| Très précis (peu de faux positifs) | **aveugle sur le zero-day** (jamais vu → pas de signature) |
| Rapide, peu de ressources | les **polymorphes/packers** changent d'empreinte à chaque variante |
| Simple à opérer (mise à jour) | détection **réactive** : il faut d'abord être infecté quelque part pour créer la signature |

> **Zero-day** : un malware exploitant une faille inconnue, sans signature existante. La signature ne peut rien — par définition, elle n'existe pas encore.

### 2. Behavior-based detection

**Principe :** ne plus regarder **ce que c'est** (empreinte), mais **ce que ça fait**. Un malware, même inconnu, se comporte toujours de façon suspecte.

```
Signaux comportementaux typiques :
- un document Word qui lance powershell          ← inhabituel
- un process qui injecte du code dans un autre   ← technique malware
- écriture dans des centaines de fichiers en 30s ← ransomware (chiffrement)
- connexion à un domaine récemment créé          ← C2
- modifie la MBR / les clés de run du registre   ← persistance
```

- Implémenté par **heuristique**, **machine learning**, ou **sandboxing** (exécuter le suspect dans une VM jetable et observer)
- **Détecte les zero-days** (le comportement trahit, pas la signature)
- Contrepartie : plus de **faux positifs** (une sauvegarde légitime peut ressembler à un ransomware)

### 3. Threat intelligence — la détection en majorité grâce à elle

**Principe :** la détection moderne n'est pas « le pare-feu qui trouve tout tout seul » : elle **consomme des flux d'IOCs** (Indicators of Compromise) produits par des milliers de sources.

```
Ce que la TI fournit au NGFW/EDR :
- IP / domaines de C2 connus           → bloqués au bord
- Hashes de malwares connus            → bloqués/quotarantaine
- URLs / URLs de phishing actives      → filtrées
- Signatures / règles (Snort, YARA)    → chargées dans les moteurs
- TTPs (techniques des attaquants)     → nourrissent la détection comportementale
```

- Sources : vendeurs (Palo Alto Unit 42, FortiGuard), CERT nationaux, ISACs sectoriels, OSINT, partage communautaire (MISP, STIX/TAXII)
- C'est **réactif** aussi, mais le partage **massif et rapide** fait qu'un malware vu quelque part est bloqué partout quelques heures plus tard
- **AI/ML** : nécessaire pour traiter le volume (des millions d'IOCs/jour), corréler, scorer, et détecter les anomalies de comportement à l'échelle

### Comparatif

| | Signature | Comportement | Threat intelligence |
|--|-----------|--------------|---------------------|
| **Zero-day** | ❌ | ✅ | partiellement (variantes connues) |
| **Faux positifs** | rares | plus fréquents | rares (indications confirmées) |
| **Réactivité** | lente (cycle vendor) | temps réel | rapide (partage) |
| **Coût CPU** | faible | élevé (ML, sandbox) | faible (lookup) |
| **Rôle** | filet de base | détection du nouveau | le **volume** de la détection |

### En une ligne (complément)

> La signature reconnaît ce qu'on **a déjà vu** (impuissant face au zero-day), le comportement reconnaît ce qui **agit comme un malware** (attrape le nouveau, mais bruite), et la threat intelligence alimente les deux avec les IOCs du monde entier — la détection réelle est la **combinaison des trois**.

---

## Complément — les actions face à un malware détecté

Détecter n'est qu'une moitié du travail : le NGFW/EDR peut ensuite **agir**. Les actions se classent en deux familles : **sur le trafic/la connexion** (niveau réseau) et **sur le contenu/l'objet** (fichier, session, machine).

### Les actions

| Action | Ce qu'elle fait | Niveau | Nuance |
|--------|-----------------|--------|--------|
| **Drop** | jeter le paquet **silencieusement** (pas de réponse) | paquet | l'émetteur attend le timeout — discret, ralentit les scans |
| **Block** | refuser la **communication** avec l'objet/source de façon persistante (IP, domaine, app, fichier) | flux / objet | plus large qu'un drop ponctuel : une **règle** est créée |
| **Reject** | refuser **avec réponse active** (TCP RST / ICMP unreachable) | paquet | propre vers l'intérieur (le client sait tout de suite), bruyant vers l'extérieur |
| **Terminate** | couper la **connexion en cours** (la session TCP établie) | session | le flux déjà autorisé est interrompu dès la détection en milieu de session |
| **Redirect** | renvoyer le flux vers autre chose : page de blocage, **sandbox**, portail d'auth | flux | ex. URL filtering → page « site bloqué », ou fichier suspect → sandbox pour analyse |
| **Alert** | notifier l'admin / le SIEM / le SOC **sans bloquer** | détection | pour les événements à voir mais pas à couper (risque de faux positifs, trafic métier critique) |
| **Log** | enregistrer l'événement (qui, quoi, quand, verdict) | traçabilité | la base de tout : alerte, forensics, audit, conformité — s'accumule avec les autres actions |
| **Quarantine** | isoler l'objet (fichier en zone d'attente) ou la **machine** (VLAN de quarantaine) | objet / hôte | réversible : analyse approfondie ou restauration après verdict |

### Comment elles s'articulent

```
Détection d'un malware dans un flux HTTPS :
  1. TERMINATE  → la session coupée immédiatement (stopper la menace)
  2. BLOCK      → l'IP/domaine/hash ajouté à la blocklist (persistence)
  3. QUARANTINE → le fichier mis en sandbox/quarantaine
  4. LOG        → l'événement journalisé
  5. ALERT      → le SOC notifié (si sévérité suffisante)
  6. REDIRECT   → (client) renvoyé vers la page de blocage
```

**Une seule détection déclenche souvent plusieurs actions** — c'est le principe d'une **security profile** (antivirus, IPS, anti-spyware sur un NGFW) : tu configures par signature/catégory, l'action à prendre (ex. block + alert + log).

### Le choix de l'action : réponse graduée

| Situation | Action adaptée |
|-----------|----------------|
| Scan de ports / bruit de fond | **Drop** (silencieux) + log |
| Fichier suspect joint à un mail | **Redirect → sandbox** avant livraison |
| Malware confirmé dans un flux | **Terminate + block + quarantine** |
| Comportement anormal, confirmé incertain | **Alert + log** (laisser le SOC décider) |
| Machine compromise dans le LAN | **Quarantine** (isoler dans un VLAN d'attente) |
| Domaine C2 connu (threat intel) | **Block + log** |

> Nuance : **alert sans block** laisse le trafic passer (mode « detect only » — utile en phase de déploiement pour évaluer les faux positifs avant de passer en « prevent »).

### En une ligne (complément)

> Drop et reject coupent le **paquet** (silencieux vs bavard), terminate coupe la **session**, block empêche **l'objet/source durablement**, quarantine **isole** fichier ou machine, redirect **réoriente** vers sandbox ou portail — et alert + log font le travail **intelligible** : voir ce qui s'est passé et prévenir les humains.

---

## Complément — le sandboxing en détail

**Principe :** exécuter un objet suspect (fichier joint, pièce de mail, téléchargement) dans un environnement **jetable et isolé** (VM/conteneur sans accès réel au réseau ni aux données) et **observer son comportement** avant de le laisser atteindre la cible.

```
Fichier arrive (mail / téléchargement)
   │
   ▼
Sandbox (VM jetable, simulée : faux réseau, faux fichiers, faux user)
   │  on observe pendant quelques minutes :
   │   - tentatives de connexions sortantes (C2 ?)
   │   - écriture / chiffrement de fichiers (ransomware ?)
   │   - persistence (clés de registre, services, cron)
   │   - injection de code, élévation de privilèges
   │   - anti-analyse (détecte la VM et s'endort ?)
   ▼
Verdict : propre → livré · suspect/malveillant → quarantine + block
```

**Pourquoi c'est fort :** c'est la seule façon d'observer un **zero-day** *avant* l'infection — pas de signature nécessaire, on regarde ce qu'il *fait*.

**Pourquoi c'est contournable :** les malwares font de l'**anti-analyse** — ils dorment quelques jours (delayed execution), vérifient la présence d'une VM, ne s'activent qu'avec une interaction utilisateur. Réponse : sandboxes à VM transparente, délai d'exécution, inspection mémoire.

> Sur NGFW : le flux est mis en **hold** (le user attend quelques secondes), le fichier analysé, puis livré ou bloqué. C'est le complément du **redirect → sandbox** vu dans les actions.

---

## Complément — le NGFW seul est insuffisant : la défense en profondeur

Le NGFW est fort **au bord du réseau** (flux entrant/sortant). Mais il a des angles morts structurels :

| Angle mort du NGFW | Pourquoi il ne voit pas |
|--------------------|--------------------------|
| Trafic **interne** (machine à machine) | il filtre les flux qui le **traversent**, pas le LAN interne (sauf segmentation) |
| Menace **déjà dans** le poste | un malware qui a déjà infecté une machine agit localement, hors du flux réseau |
| **Chiffré de bout en bout** | si pas de SSL inspection, le DPI est aveugle |
| **Email** | le mail arrive par un chemin spécifique (MX) — le phishing entre avant d'atteindre un flux filtré |
| L'**humain** | le firewall ne filtre pas la gullibilité : un clic sur un lien malveillant a tout déclenché |
| USB / poste off-réseau | pas de flux réseau du tout à inspecter |

→ D'où le **layered defense** (défense en profondeur) : chaque couche rattrape les angles morts des autres.

### 1. EDR (Endpoint Detection & Response)

**Principe :** un agent **sur chaque poste/serveur** qui surveille le **comportement local** — processus, fichiers, registre, mémoire, connexions — et permet de **répondre**.

```
NGFW voit : un flux HTTPS vers un domaine suspect
EDR voit  : le process qui a initié, qu'il injecte du code,
            qu'il chiffre les fichiers, qu'il persiste au reboot
```

- **Detection** : détection comportementale locale (malware déjà exécuté, zero-day)
- **Response** : **isoler la machine** (network quarantine), tuer un process, supprimer la persistence, restaurer
- **Telemetry** : envoie tout au **SIEM/XDR** pour corrélation
- Le EDR complète le NGFW exactement là où il est aveugle : **à l'intérieur de la machine**
- Cousin : **EDR ≠ antivirus** — l'antivirus est passif et signatural, l'EDR est comportemental + réponse + forensics

### 2. Email filtering

**Principe :** le mail est le **vecteur n°1** de la plupart des intrusions (phishing, spear phishing, pièces jointes malveillantes). Il doit être filtré **avant** d'atterrir dans la boîte du user.

```
Mail entrant → passerelle de sécurité email ( Secure Email Gateway )
   - anti-spam, anti-phishing (URLs, domaines spoofés, SPF/DKIM/DMARC)
   - pièces jointes → sandbox avant livraison
   - URL rewriting (re-vérification au clic)
   - détection de Business Email Compromise (impersonation)
```

- **SPF / DKIM / DMARC** : les 3 standards anti-spoofing d'expéditeur (voir [[social-engineering]])
- Le phishing passe **par le mail**, pas par le réseau → le NGFW seul ne peut rien
- Lié au **redirect → sandbox** vu plus haut : la pièce jointe est analysée avant livraison

### 3. User awareness (formation des utilisateurs)

**Principe :** la couche que **rien ne remplace** : un user formé reconnaît le phishing avant même que la technique le filtre.

- **Training** régulier : reconnaître phishing, pretexting, BEC, les signes (urgence, URL, expéditeur)
- **Simulations de phishing** : tester les users avec des mails de phishing contrôlés → mesurer, cibler la formation sur ceux qui cliquent
- **Culture** : le user qui signale un mail suspect **en quelques secondes** est souvent plus efficace qu'un produit de détection
- Objectif : transformer le maillon faible (le user qui clique) en **capteur** (le user qui signale)

### La chaîne complète (défense en profondeur)

```
Couche réseau    : NGFW (DPI, App-ID, IPS) + segmentation
Couche email     : Secure Email Gateway (sandbox, SPF/DKIM/DMARC)
Couche endpoint  : EDR (comportement local, isolation)
Couche humain    : user awareness (training + simulations)
Couche détection : SIEM / SOC (corrélation des logs de toutes les couches)
Couche réponse   : quarantine, block, terminate, restore
```

> **Le raisonnement clé :** chaque couche a un angle mort (le NGFW ne voit pas dans la machine, l'EDR ne voit pas le réseau, le mail-filter ne voit pas le USB, rien ne voit l'humain). La défense en profondeur n'est pas « empiler des produits », c'est **combiner des couches dont les angles morts ne se recouvrent pas**.

### En une ligne (complément)

> Le sandboxing analyse un suspect **avant** l'infection (le seul anti-zero-day préventif) — mais le NGFW seul filtre le réseau et pas la machine, ni le mail, ni l'humain : l'EDR couvre l'endpoint, l'email gateway couvre le vecteur n°1, le user awareness couvre la couche que la technique n'attrapera jamais, et le tout est corrélation au SOC.

---

## Complément — le web filtering par catégories (ex. FortiGuard)

**Principe :** au lieu de filtrer par IP/URL un par un, le NGFW classe le web en **catégories** (gambling, phishing, malware, social, streaming…) maintenues par une **base de données cloud** du vendeur, et on autorise/refuse par catégorie.

```
URL demandée  →  le NGFW interroge la base du vendeur (FortiGuard, Blue Coat…)
              →  catégorie de l'URL : "social-networking", "phishing", "news"…
              →  la policy par catégorie décide : allow / block / warn / monitor
```

### FortiGuard (Fortinet) — exemple concret

- Fortinet maintient un **service cloud** (FortiGuard Web Filtering) qui classe des milliards d'URLs en ~90 catégories
- Chaque URL est évaluée par l'IA + des équipes humaines, mise à jour en continu
- Le firewall interroge le service **en temps réel** (lookup par URL, cache local) — la base n'est pas stockée chez toi, elle est **consommée comme un service**
- Certaines catégories sont critiques et toujours bloquées (malware, phishing) ; les autres (streaming, shopping, réseaux sociaux) relèvent de la **politique d'entreprise**
- Équivalents concurrents : Cisco Umbrella (ex-OpenDNS, par DNS), Blue Coat (Symantec/Broadcom), Zscaler

**Modes de filtrage par catégorie :**

| Mode | Effet |
|------|-------|
| **Allow** | passe sans rien dire |
| **Block** | refuse + page de blocage (redirect) |
| **Warn** | page d'avertissement, l'utilisateur peut forcer (traçable) |
| **Monitor** | laisse passer mais **log** — idéal pour mesurer avant de bloquer |

### Le workflow de configuration

```
1. LICENCE        → activer la souscription (FortiGuard web filter license)
                     sans licence : pas de lookup, pas de catégories
2. IDENTIFICATION → savoir QUI navigue (user auth) pour appliquer
                     des policies par utilisateur/groupe
3. PROFILS        → créer le web filter profile :
                     catégories bloquées / autorisées / monitorées
4. POLICY         → attacher le profil à une règle de firewall
                     (source = groupe, zone, horaires)
5. TEST           → vérifier le comportement réel, mesurer, ajuster
```

**Étape 1 — Licence :** le filtrage par catégories est un **abonnement** (partie des licences NGFW/UTM). Sans lui, le firewall retombe au filtrage par IP/URL manuel.

**Étape 2 — Identification / auth :** une policy par catégorie peut être **générique** (tout le LAN) ou **identity-based** (par groupe). Pour cette dernière, le NGFW doit **résoudre l'identité du user** avant d'évaluer la règle — c'est là qu'entre le travail fait plus haut :

```
Méthodes de résolution d'identité au moment du flux :
- SSO (session AD/Kerberos, agent sur le poste)   → transparent, pas de re-saisie
- LDAP/AD direct (le NGFW interroge le référentiel)
- Captive portal (la première navigation redirigée vers un login)
- Certificate-based (802.1X, certificat du poste)
- Fallback si non identifié → policy "unauthenticated" (souvent restrict)
```

> Point clé : **une règle identity-based s'applique à l'identité, jamais à l'IP** — si le user n'est pas identifié (proxy anonyme, VPN), il tombe dans la catégorie « non authentifié », généralement traitée comme non fiable. C'est la logique « authenticate » des actions vue précédemment.

**Étape 3 — Profil de filtrage :** la matrice de catégories :

```
                    ┌─────────────────────────────────────┐
  Exemple RH        │ malware, phishing  → BLOCK (non négociable)
                    │ gambling, adult    → BLOCK
                    │ social-networking  → ALLOW 12h-14h (schedule)
                    │ streaming, music   → ALLOW + QoS limité
                    │ news, business     → ALLOW
                    │ uncategorized      → MONITOR (trou dangereux !)
                    └─────────────────────────────────────┘
```

**Étape 4 — Policy :** le web filter profile s'attache à une règle de firewall (comme l'anatomie de règle vue plus haut) :

```
rule: "RH web"
  user/group : "HR"
  service    : web (HTTP/HTTPS) + ssl-inspect
  profile    : "webfilter-HR"      ← le profil de catégories
  action     : allow + log
```

**Étape 5 — Test :** le filtrage se vérifie **en conditions réelles** :
- accéder à un site de chaque catégorie (un gambling, un phishing, un blog)
- vérifier la **page de blocage** et le **log** (quelle règle a matché ?)
- vérifier l'identité dans les logs (c'est bien « alice (HR) », pas l'IP)
- tester HTTPS **et** HTTP (le SSL inspection marche-t-il ?)
- vérifier les hit counters de la policy et ajuster (faux positifs, catégories trop larges)

### Pièges rookie

| Piège | Réalité |
|-------|---------|
| « Sans licence le filtrage marche en mode dégradé » | Non : **sans lookup, pas de catégorie** — tout retombe au filtrage manuel par IP |
| « uncategorized = allow par défaut » | La catégorie « non classée » est le **trou** préféré des sites malveillants récents → monitor + review |
| « HTTPS rend le filtrage par URL impossible » | Sans SSL inspection, le NGFW voit le **SNI** du handshake (le domaine) — suffisant pour la catégorie, pas pour l'URL exacte |
| « Le DNS filtering remplace le web filtering » | Complémentaire : le DNS filtering (Umbrella) bloque à la **résolution**, le web filtering à la **connexion** — un site peut résoudre et être bloqué au flux |
| « Bloquer une catégorie règle tout » | Les catégories sont larges : un blog de news d'entreprise peut tomber dans « personal blogs » — d'où le monitor d'abord, block ensuite |

### En une ligne (complément)

> Le web filtering par catégories externalise le classement du web à une base cloud (FortiGuard…) consommée via une licence ; il se configure dans l'ordre **licence → identification des users (auth) → profils de catégories → policy → test**, et c'est l'**auth** qui décide quel profil s'applique à qui.

### En une ligne (complément)

> Une règle = **qui** (source) → **où** (destination) → **comment** (protocole, port/app) → **quoi faire** (allow, deny/drop/reject, authenticate) + **log** — et dans un NGFW, « qui » et « comment » incluent l'utilisateur et l'application, pas seulement l'IP et le port.

---

## Complément — IPS vs firewall

> **Définition rookie :** le firewall **décide qui a le droit de parler** (access control par règles) ; l'IPS **analyse le contenu de la conversation** et bloque les **attaques** qui se cachent dans un trafic pourtant autorisé. L'un contrôle l'accès, l'autre inspecte les menaces — dans un flux déjà permis.

**Analogie :** le firewall, c'est le videur à la porte : il regarde la liste d'invités et laisse entrer ou non. L'IPS, c'est la caméra + l'agent de sécurité **à l'intérieur** qui repère quelqu'un en train de voler — même si sa présence à la porte était autorisée.

### La différence fondamentale

```
Firewall (règle de flux) :
  "172.16.0.0/16 → internet :443/tcp  → ALLOW"
  → décision binaire sur le FLUX, avant/après l'établissement
  → ne voit pas ce que contient la conversation

IPS (inline, analyse le contenu) :
  le flux 443 est AUTORISÉ par le firewall → passe par l'IPS
  → l'IPS inspecte les paquets en profondeur (signatures, anomalies)
  → "ce pattern = exploit Log4Shell" → drop le paquet, reset la session
```

**Le point clé :** une attaque peut **emprunter un flux autorisé** (HTTPS, DNS, une app métier). Le firewall a dit « allow » et ne regardera plus ; l'IPS regarde **ce qui circule dedans**.

### IPS vs IDS — la distinction de base

| | IDS (Intrusion **Detection** System) | IPS (Intrusion **Prevention** System) |
|--|--------------------------------------|----------------------------------------|
| **Mode** | **passif** : copie le trafic (port mirroring/span) | **inline** : le trafic passe **à travers** lui |
| **Action** | **alerte** seulement (détection) | **blocage** en temps réel (prévention) |
| **Risque d'erreur** | un faux positif = juste une alerte bruyante | un faux positif = un **flux métier coupé** |
| **Latence** | aucune (hors chemin) | ajoute de la latence (dans le chemin) |
| **Échec** | échoue silencieusement | peut **couper le réseau** (single point of failure, nécessite bypass/failopen) |

> IDS = le détecteur de fumée qui sonne ; IPS = le système qui coupe le gaz en même temps.

### Tableau comparatif — firewall vs IPS

| | Firewall | IPS |
|--|----------|-----|
| **Question posée** | « ce flux est-il **autorisé** ? » | « ce contenu est-il **malveillant** ? » |
| **Regarde** | 5-tuple, état, app, user (policy) | contenu des paquets, patterns d'attaque, anomalies de protocole |
| **Décision** | allow / deny par **règle** | allow / drop / reset par **signature ou anomalie** |
| **Connaissance requise** | ta **politique** (qui peut parler à qui) | la **menace** (signatures, TTPs, threat intel) |
| **Position** | à la frontière, décide **avant** le flux | inline, inspecte **pendant** le flux |
| **Échoue si** | règle trop permissive | zero-day sans signature (→ détection comportementale/VM) |
| **Analogie** | le videur à la porte | l'agent qui surveille dans la salle |

### Ce que l'IPS détecte que le firewall ne peut pas

- **Exploits applicatifs** dans un flux autorisé : SQLi, XSS, buffer overflow, path traversal
- **Scans et reconnaissances** (port scans, fingerprinting) qui ne violent aucune règle de flux
- **Fragments/protocole malformés** : evasion par fragmentation, paquets incohérents avec la RFC
- **Malware / C2** : signatures du trafic de command-and-control sur un port pourtant légitime
- **DoS / flood** applicatifs : SYN flood, slowloris — le state table du firewall subit, l'IPS **mitige**

### Comment ils s'articulent (et où ils vivent)

```
                   ┌─────────────────────────────────────┐
                   │  NGFW moderne = les DEUX intégrés   │
                   └─────────────────────────────────────┘

Internet ──► [ FIREWALL : policy allow/deny ]
                  │  flux autorisé
                  ▼
             [ IPS : inspection des menaces ]   ← "security profile"
                  │  contenu sain
                  ▼
              Réseau interne
```

- Historiquement : deux boîtes distinctes (firewall + appliance IPS, ex. Snort/Suricata en IDS, Sourcefire)
- Aujourd'hui : l'IPS est une **fonctionnalité intégrée** au NGFW — une « security profile » attachée à une règle de firewall (cf. l'anatomie de règle vue plus haut : le champ **threat profile**)
- Le workflow reste dans cet ordre : **la policy autorise le flux** → **l'IPS inspecte ce qui passe dedans**. Un flux refusé par la policy n'atteint jamais l'IPS.
- Et la boucle de réponse : l'IPS déclenche les actions déjà cataloguées (drop, terminate, block, alert, log)

### Tuning — le vrai métier de l'IPS

| Concept | Ce que c'est |
|---------|--------------|
| **Faux positifs** | signature légitime détectée à tort → flux métier bloqué (le danger n°1 de l'IPS inline) |
| **Faux négatifs** | attaque non détectée (évasion, obfuscation) |
| **Tuning** | passer les règles sensibles en **monitor** d'abord (detect only), mesurer, puis activer **block** — même logique que le web filtering vu plus haut |
| **Inline vs tap mode** | en phase de déploiement : mode tap/monitor (comportement IDS), puis passage en inline |
| **Rule sets** | Snort rules, Suricata rules, signatures vendor (FortiGuard IPS…) |

### Pièges rookie

| Piège | Réalité |
|-------|---------|
| « Le firewall remplace l'IPS » | Non : le firewall refuse des **flux**, l'IPS bloque des **attaques dans des flux autorisés** |
| « L'IPS remplace le firewall » | Non : l'IPS ne fait pas d'access control (zones, user policies, NAT) — il présume que la policy a déjà parlé |
| « IDS = IPS avec alerte » | Presque, mais pas seulement : IDS est **hors chemin** (pas de latence, pas de coupure) ; l'IPS inline est un risque opérationnel |
| « IPS inline = zéro risque » | Un faux positif **coupe le métier** — d'où bypass/failopen, et le monitor-before-block |
| « Le NGFW fait tout ça seul » | Oui, il **intègre** IPS + firewall — mais chaque fonction reste distincte dans la configuration (policy vs security profile) |

### En une ligne

> Le firewall applique **ta politique** (qui a le droit de communiquer), l'IPS applique **la connaissance des menaces** (ce qui circule dans une communication autorisée) — IDS alerte depuis le bord du chemin, IPS bloque dans le chemin, et le NGFW moderne fusionne les deux : la règle autorise le flux, le security profile l'inspecte.

---

## Complément — le protocol decoder dans l'IPS

> **Définition rookie :** un protocol decoder, c'est le **traducteur** de l'IPS : il prend le flux binaire (fragments TCP, paquets reconstitués) et le **démonte protocole par protocole** (HTTP, DNS, SMB, FTP…) pour en extraire des champs exploitables. Les signatures ne matchent pas sur des octets bruts — elles matchent sur les **champs décodés**.

**Analogie :** tu ne peux pas chercher un mot dans un livre si le livre t'arrive en tranches dans le désordre, emballé dans plusieurs boîtes, avec un mauvais code postal. Le decoder, c'est celui qui **déballe, remet dans l'ordre, et assemble les pages** avant que quelqu'un puisse lire et chercher.

### Pourquoi c'est indispensable

```
Ce que voit l'IPS à l'entrée :
  - des fragments IP désordonnés (fragmentation, retransmission)
  - des segments TCP morcelés : une requête HTTP sur 4 paquets
  - de la désynchronisation (débit asymétrique, perte)
  - du trafic chiffré, compressé, encodé (base64, chunked…)

Ce que la signature a besoin :
  "alert http (http_uri; content:"../../etc/passwd";)"
  → elle cherche dans le champ URI DÉCODÉ, pas dans des octets bruts
```

**Sans decoder, la signature matche sur des octets bruts** : elle raterait un exploit réparti sur 3 paquets, caché par un fragment IP, ou encodé — c'est l'**évasion**.

### La chaîne de traitement de l'IPS

```
1. DEFRAGMENTATION IP     → réassemble les fragments IP (anti-evasion)
2. STREAM REASSEMBLY TCP  → reconstruit le flux applicatif au-delà
                             des frontières de paquets TCP
3. NORMALISATION          → élimine les ambiguïtés (TTL, options TCP,
                             encodage) pour que attaquant et IPS
                             voient LA MÊME chose
4. PROTOCOL DECODERS      → démonte chaque protocole applicatif
                             en champs structurés :
        HTTP  → method, URI, headers, body, status
        DNS   → qname, qtype, flags, réponse
        SMB   → commandes, noms de fichiers, pipes
        FTP   → commandes, ports en mode passif
        SMTP, TLS, SNMP, RDP… (un decoder par protocole)
5. SIGNATURES / ANOMALIES → matchent sur les champs décodés
```

### Ce que le decoder permet (concrètement)

| Capacité | Grâce au decoder |
|----------|------------------|
| **Signatures sur champs** | `http_uri`, `dns_query`, `smb_filename`… au lieu de `content:"..."` sur des octets |
| **Détection multi-paquets** | l'exploit réparti sur 3 segments TCP est reconstitué puis matché |
| **Anti-évasion** | encodage double, `%2e%2e/` décodé en `../`, fragmentation réassemblée — l'attaquant ne peut plus se cacher dans la structure |
| **Détection de protocole malformé** | un flux qui *prétend* être HTTP mais viole la RFC → suspect (voir le DPI : conformité protocolaire) |
| **App-ID** | reconnaître l'application réelle (SSH sur 443) = d'abord **decoder** le contenu pour l'identifier |
| **Inspecteur ciblé** | le decoder HTTP ne s'occupe que des champs HTTP → plus rapide et plus précis qu'une recherche globale |

### Le decoder face aux évasions (le vrai enjeu)

Les attaquants exploitent les **ambiguïtés d'interprétation** : si l'IPS et le serveur final « lisent » le flux différemment, l'attaque est invisible pour l'un et fatale pour l'autre.

| Technique d'évasion | Contre-mesure du decoder |
|---------------------|--------------------------|
| **Fragmentation IP** (répartir l'attaque entre fragments) | défense contre l'overlap de fragments (règles de priorité : premier vu / dernier gagne) + réassemblage |
| **TCP segmentation anormale** (1 octet par segment, overlap) | stream reassembly + politique d'overlap déterministe |
| **Encodage URL** (`%2e%2e%2f`, double encoding) | normalisation : décodage multiple avant matching |
| **Petite fenêtre TCP / out-of-order** | réassembly complet du stream |
| **Exploit split sur plusieurs requêtes** | détection multi-paquet, suivi de session |
| **Protocole sur port non standard** | app detection : decoder le contenu, pas le port |

> La phrase clé des fabricants : l'IPS doit voir le flux **exactement comme le serveur final le verra**. Tout l'art du decoder est de supprimer les ambiguïtés qui permettraient à l'attaquant de faire diverger les deux lectures.

### Pièges rookie

| Piège | Réalité |
|-------|---------|
| « La signature cherche dans les octets bruts » | Non : elle matche sur les champs **décodés** (http_uri, dns_query…) — sinon elle raterait tout flux fragmenté/encodé |
| « Le decoder connaît tous les protocoles » | Non : un protocole inconnu ou propriétaire passe en analyse générique — d'où les flux mal inspectés sur les apps exotiques |
| « Reassembly = optionnel » | Sans stream reassembly, **tout exploit multi-paquets passe** — c'est l'anti-évasion de base |
| « Le décodage suffit » | Il fournit des champs ; les moteurs (signatures, anomalies, heuristique, ML) font le verdict — le decoder est l'étage du dessous |
| « Chiffré = decoder useless » | Sur TLS, l'IPS decode le **handshake** (SNI, certificats, version, JA3) — le payload ne passe au decoder que si SSL inspection est activé |

### En une ligne (complément)

> Le protocol decoder est l'étage mécanique de l'IPS : défégmenter, réassembler, normaliser, **démonter chaque protocole en champs** — parce qu'une signature sur des octets bruts rate tout flux fragmenté, encodé ou multi-paquets, et que toute la puissance de détection (signatures, App-ID, anti-évasion) s'applique sur ce que le decoder a reconstruit.

---

## Complément — SD-WAN

> **Définition rookie :** SD-WAN (Software-Defined WAN) = piloter le **réseau étendu par logiciel** : au lieu d'une topologie fixe câblée sur du MPLS cher, on **agrège plusieurs liens** (MPLS, fibre, 4G/5G, xDSL) et le routeur **choisit le chemin par application**, en temps réel, selon des règles centralisées.

**Analogie :** le WAN traditionnel, c'est une seule autoroute à péage imposée (tout le trafic prend le MPLS). SD-WAN, c'est un GPS d'entreprise : il connaît plusieurs routes (péage, nationales, déviers), sait où est le trafic en temps réel, et envoie **le cargo (ERP) par l'autoroute fiable** et **le streaming par la route rapide mais moins fiable**.

### Le problème que ça résout

| | WAN traditionnel (MPLS) | SD-WAN |
|--|-------------------------|--------|
| **Lien** | un MPLS dédié, coûteux, long à provisionner | plusieurs liens Internet bon marché + MPLS si besoin |
| **Routage** | statique, par route/prefixe | **dynamique, par application** (App-aware routing) |
| **Cloud** | le trafic SaaS fait un détour : branch → HQ → Internet (**backhauling**) | sortie Internet locale (**local breakout**) |
| **Provisioning** | CLI box par box, semaines | **centralisé** : le contrôleur pousse les policies partout |
| **Panne de lien** | bascule manuelle ou routage lent | bascule **transparente** en quelques secondes |

```
WAN traditionnel :
  Branch ──MPLS──► HQ ──► Internet ──► SaaS    (le détour = backhauling)

SD-WAN :
  Branch ──► Internet ──► SaaS                 (local breakout)
       └─► MPLS ──► HQ      (trafic interne critique : ERP, Voix)
```

### Les composants

| Composant | Rôle |
|-----------|------|
| **Edge** | le routeur SD-WAN en agence : fait le tunneling (overlay), le choix de chemin |
| **Controller** | le cerveau central : policies, orchestration, visibilité (zero-touch provisioning) |
| **Overlay** | les tunnels chiffrés (IPsec) entre les edges par-dessus n'importe quel transport |
| **Underlay** | les liens physiques réels : MPLS, fibre, 4G/5G, LTE |

### Le cœur : application-aware path selection

```
Policy (centralisée) :
  "VoIP / ERP"   → lien MPLS (fiable, latence basse)      [SLA critique]
  "Office 365"   → lien fibre locale (sortie directe)    [cloud, bulky]
  "YouTube"      → lien le moins cher + limite QoS        [non critique]

Le edge mesure en continu chaque lien : latence, perte, jitter
→ le flux est routé par application selon le chemin qui respecte le SLA
→ si le MPLS se dégrade : bascule automatique sur la 4G, sans perdre la session
```

- **Basé sur le même App-ID** que le NGFW (Fortinet : App Control ; Palo Alto : App-ID) — on reconnaît les fondations déjà vues
- **FEC / packet duplication** : dupliquer les paquets VoIP sur deux liens pour la fiabilité
- **Sécurité intégrée** : les SD-WAN modernes embarquent NGFW, IPS, web filtering sur le même edge

### Pourquoi ça s'est imposé

1. **Le cloud a cassé le WAN** : les apps ne sont plus au siège (SaaS, IaaS) → le backhauling vers HQ est un goulot coûteux et lent
2. **Le coût** : MPLS cher, Internet bon marché — on remplace ou on complète
3. **Le télétravail** : des milliers de branches + users distants à provisionner vite
4. **La visibilité** : le contrôleur central voit tout le trafic, par application, par lien

---

## Complément — SASE (Secure Access Service Edge)

> **Définition rookie :** SASE (prononcé « sassy »), Gartner 2019 = **fusionner le réseau et la sécurité en un service cloud unique** : au lieu d'un stack d'appliances au siège + VPN pour les distants, les fonctions réseau (SD-WAN) et sécurité (SWG, CASB, ZTNA, FWaaS) sont délivrées **depuis des PoPs cloud**, partout, au plus près du user.

**Analogie :** le modèle appliance, c'est chaque usine qui installe ses propres machines (filtres, vidéosurveillance, portes blindées) dans ses bâtiments. SASE, c'est **louer un service de sécurité universel** : où que soit l'employé (bureau, domicile, aéroport), il passe par le même « aéroport sécurisé » le plus proche, avec les mêmes contrôles.

### Le changement de modèle

```
AVANT (hub & spoke + appliances) :
  user distant ──VPN──► appliance au siège ──► app cloud
  (le trafic fait le détour + la charge est sur le VPN concentrator)

SASE (edge cloud) :
  user ──► PoP SASE le plus proche (sécurité appliquée) ──► app (cloud ou on-prem)
  (pas de détour, sécurité au plus près, même partout)
```

### Les briques de SASE

| Brique | Ce qu'elle fait | Équivalent vu avant |
|--------|-----------------|---------------------|
| **SD-WAN** | la partie **réseau** : chemins optimisés par application | — (la brique réseau de SASE) |
| **ZTNA** (Zero Trust Network Access) | accès par application et par **identité**, pas par réseau : pas de VPN, l'app est invisible d'Internet | [[zero-trust-access-rbac]], l'identity-based auth |
| **SWG** (Secure Web Gateway) | web filtering par catégories, anti-malware, contrôle des uploads | le web filtering FortiGuard |
| **CASB** (Cloud Access Security Broker) | visibilité et contrôle sur les **SaaS** (qui accède à quoi dans le cloud, shadow IT, DLP) | l'App-ID appliquée au cloud |
| **FWaaS** (Firewall as a Service) | le NGFW **en cloud**, sans appliance | toute la fiche NGFW |
| **+** | DLP, sandboxing, threat intelligence, IPS | les capacités NGFW déjà vues |

### SASE vs le modèle traditionnel

| | Traditionnel (appliance) | SASE (cloud) |
|--|--------------------------|--------------|
| **Sécurité** | à la frontière du siège | distribuée, au plus près du user (PoPs) |
| **User distant** | VPN vers le siège (détour) | PoP local → app directe |
| **Apps** | majoritairement on-prem | majoritairement cloud (SaaS) → le modèle s'inverse |
| **Provisioning** | acheter, installer, clusteriser des boxes | abonnement, policies centralisées (même logique que les licences NGFW) |
| **Cohérence** | chaque site a sa stack, les règles divergent | **une policy partout** (bureau, domicile, mobile) |
| **Le périmètre** | un château fort (physique) | aucun périmètre → **identité** comme fondation |

### Le lien avec tout ce qu'on a vu

- **SASE est la conséquence logique du Zero Trust** : le périmètre est mort (cloud + télétravail) → la sécurité se fonde sur l'**identité**, pas sur la localisation ([[perimeter-vs-zerotrust]])
- **SD-WAN est la moitié réseau** de SASE ; les briques de sécurité (SWG, CASB, ZTNA, FWaaS) sont des versions cloud des fonctions NGFW qu'on a déjà détaillées
- L'**identity-based auth** (LDAP/AD, SSO, MFA, certificats) devient le socle : SASE décide par **utilisateur + appareil + application**, jamais par IP
- Le **web filtering, l'IPS, le sandboxing, la threat intelligence** — toutes ces fonctions sont simplement délivrées depuis le PoP au lieu de l'appliance

### Pièges rookie

| Piège | Réalité |
|-------|---------|
| « SD-WAN = SDN » | SDN est le concept général (réseau piloté par logiciel) ; SD-WAN est son application au **WAN** d'entreprise |
| « SD-WAN remplace la sécurité » | Non : SD-WAN route ; sans les briques de sécurité, c'est un réseau rapide mais nu — d'où l'intégration NGFW/IPS sur les edges, et SASE au-delà |
| « SASE = un produit unique » | Non : c'est un **modèle d'architecture** ; les vendeurs assemblent les briques avec des maturités différentes (souvent SD-WAN + ZTNA solides, CASB/DLP variables) |
| « SASE tue le VPN définitivement » | Le VPN reste pour certains cas (accès admin réseau complet) ; le ZTNA remplace le VPN d'accès **utilisateur à applications** |
| « SASE = moins de sécurité car dans le cloud » | Non : la policy est **uniforme partout** (contrairement à des appliances dont la config diverge) — mais il faut faire confiance au vendeur (certificats, logs, transit des données) |

### En une ligne (complément)

> **SD-WAN** remplace le MPLS figé par des chemins choisis par application sur plusieurs liens ; **SASE** va plus loin en délivrant réseau + sécurité (ZTNA, SWG, CASB, FWaaS) comme un **service cloud au plus près du user** — les deux sont des réponses au même déplacement : les apps sont partie dans le cloud et les users aussi, donc le périmètre et l'appliance ne sont plus le bon endroit pour la sécurité.
