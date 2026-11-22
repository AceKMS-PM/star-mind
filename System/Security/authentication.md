---
tags: [security, authentication, mfa, totp, hotp, kba, context, location, behavior, token, inherence, biometric, know-do-have-is, sso, saml, oauth, oidc, fortinet]
---

# Authentification — méthodes, facteurs et tokens (fiche du jour)

> **Définition rookie :** l'authentification, c'est **prouver qui tu es** avant d'entrer. On distingue 3 familles de preuves (facteurs) : ce que tu **sais** (mot de passe), ce que tu **as** (token), ce que tu **es** (biométrie). Les méthodes ci-dessous sont les façons de combiner ces facteurs, du plus faible au plus fort.

**Analogie :** la porte d'un immeuble. Un mot de passe = le code de la porte (tout le monde peut le connaître). Un badge = une clé physique (tu dois l'avoir sur toi). La biométrie = ta tête/ton doigt (tu dois être là). La MFA = code + badge : voler l'un ne suffit pas.

---

## 0. Les 4 catégories : Know / Do / Have / Is

Au-delà des 3 facteurs classiques (knowledge/possession/inherence), on classe souvent les preuves en **4 catégories** selon ce que l'utilisateur fournit :

| Catégorie | C'est quoi | Facteur classique | Exemples |
|-----------|-----------|-------------------|----------|
| **Know** | ce que tu **sais** | knowledge | mot de passe, PIN, réponse secrète, KBA |
| **Have** | ce que tu **possèdes** | possession | badge, téléphone, token hardware/software, carte à puce |
| **Is** | ce que tu **es** | inherence | empreinte, visage, iris, voix, ADN |
| **Do** | ce que tu **fais** | comportement | frappe clavier, geste tactile, rythme de marche, signature |

> **MFA forte = combiner au moins 2 catégories DIFFÉRENTES** (ex. Know + Have, ou Have + Is). Deux mots de passe = 2 Know, ce n'est pas de la MFA.

**Hiérarchie de force (du plus faible au plus fort) :**
```
Know (devinable)  <  Do (imitable)  <  Have (volable)  <  Is (difficile à voler, mais pas révocable)
```

> **Limite de "Is" :** on ne peut pas changer son empreinte si elle est compromise → l'Is ne se révoque pas. D'où l'intérêt de combiner avec Have (token révocable) pour les actions critiques.

---

## 1. Les 3 facteurs d'authentification

| Facteur | C'est quoi | Exemples |
|---------|-----------|----------|
| **Knowledge (savoir)** | ce que tu connais | mot de passe, PIN, réponse à question secrète |
| **Possession (avoir)** | ce que tu possèdes | badge, clé USB, téléphone, token hardware |
| **Inherence (être)** | ce que tu es | empreinte digitale, visage, voix, iris |

> **MFA (Multi-Factor Authentication)** = combiner **au moins 2 facteurs de familles différentes** (pas 2 mots de passe). Le plus courant : mot de passe (knowledge) + code TOTP (possession).

---

## 2. Inherence-Based Authentication (biométrie)

**Définition :** prouver son identité par une **caractéristique biologique ou comportementale unique** à la personne. C'est le facteur **Is** (et partiellement **Do** pour le comportemental).

### Biométrie physiologique (Is pur)

| Modalité | Mesure | Usage | Précision |
|----------|--------|-------|-----------|
| **Empreinte digitale** | crêtes/valons du doigt | téléphone, PC, badge | très bonne, rapide |
| **Reconnaissance faciale** | géométrie du visage | Face ID, Windows Hello | bonne, sensible à la lumière |
| **Iris / rétine** | motifs de l'œil | aéroports, militaire | excellente, coûteuse |
| **Voix** | timbre/rythme | centres d'appel, smart speakers | moyenne, sensible au bruit |
| **Paume / veines** | réseau veineux | accès physique haute sécu | très bonne |

### Biométrie comportementale (Do)

Voir §6 (behavior-based) : frappe, geste, marche. C'est une **biométrie comportementale** = le facteur **Do**, souvent utilisée comme signal continu plutôt que comme preuve unique.

### Points clés

- **Enrôlement** : capture initiale du template (référence) → stocké localement ou sur serveur.
- **Comparaison** : le nouveau scan est comparé au template avec un seuil de tolérance (jamais identique à 100 %).
- **Faux positifs / faux négatifs** : trade-off sécurité vs confort (FAR vs FRR).
- **Liveness detection** : vérifier que c'est un vrai humain (pas une photo/masque) — anti-spoofing.
- **Stockage** : préférer le stockage **local** (Secure Enclave, TPM) plutôt que centralisé → limite l'impact d'une fuite.

> **Limite majeure :** la biométrie n'est pas révocable (on ne change pas son doigt). Si le template fuite, le facteur est compromis à vie. D'où la règle : biométrie + token révocable pour les actions critiques.

---

## 3. Knowledge-Based Authentication (KBA)

**Définition :** prouver son identité en répondant à des questions dont seules la personne légitime connaîtrait les réponses.

- **Statique** : questions pré-enregistrées (« nom de jeune fille de ta mère », « première voiture »). Fragile : réponses souvent publiques sur les réseaux sociaux.
- **Dynamique (out-of-wallet)** : questions générées à partir de données tierces (« quel prêt auto avez-vous contracté en 2019 ? »). Plus robuste, mais dépend de la base de données.

> **Limite :** le KBA est du *knowledge* pur → un seul facteur. Souvent utilisé comme *step-up* (authentification renforcée ponctuelle), pas comme MFA complète.

---

## 4. Context-Based Authentication (CBA)

**Définition :** l'authentification dépend du **contexte** de la tentative : appareil, réseau, heure, comportement. Pas de défi supplémentaire si le contexte est « normal » ; défi (MFA) si le contexte change.

**Signaux typiques :**
- Appareil reconnu / nouveau
- Réseau / IP / VPN
- Géolocalisation (voir §5)
- Heure habituelle de connexion
- Comportement (voir §6)

> **Avantage :** transparent pour l'utilisateur légitime. **Risque :** un attaquant qui imite le contexte (IP résidentielle, même device) peut contourner le défi.

---

## 5. Location-Based Authentication

**Définition :** utiliser la **position géographique** (GPS, IP géolocalisée, cellule radio) comme facteur de décision.

- **Géofencing** : autoriser/bloquer selon une zone (ex. connexion uniquement depuis la France).
- **Vélocité impossible** : rejeter si deux connexions depuis des lieux trop éloignés en trop peu de temps (ex. Paris puis Tokyo en 10 min).
- **Step-up par lieu** : connexion depuis un lieu inhabituel → demande MFA.

> **Limite :** la géolocalisation IP est approximative (VPN, proxy, mobile). Le GPS peut être spoofé sur un appareil compromis. À utiliser comme *signal*, pas comme preuve forte seule.

---

## 6. Behavior-Based Authentication (Behavioral Biometrics)

**Définition :** authentifier par la **manière** dont l'utilisateur interagit avec l'appareil : frappe au clavier (keystroke dynamics), gestes sur écran tactile, mouvements de la souris, rythme de marche (capteurs mobiles).

- Continu : évaluation permanente pendant la session, pas seulement au login.
- Transparent : l'utilisateur ne fait rien de spécial.
- Sert souvent de **signal de risque** (contexte) plutôt que de facteur principal.

> **Limite :** précision variable, dépend de la qualité des données et de la stabilité du comportement. Peut être contourné par un attaquant qui observe et imite.

---

## 7. Personal ID (identification personnelle)

**Définition :** preuve d'identité liée à une **personne physique** : carte d'identité, passeport, permis de conduire, numéro national (NIR, SSN).

- Utilisé pour l'**enrôlement** (création de compte) et le **KYC** (Know Your Customer).
- Souvent vérifié par scan de document + selfie (comparaison biométrique).
- N'est pas un facteur d'authentification récurrent : sert à établir l'identité initiale, puis on passe à un facteur récurrent (mot de passe + MFA).

> **Distinction :** *identification* = qui es-tu (personne) ; *authentification* = prouve que c'est bien toi maintenant.

---

## 8. Hardware & Software Tokens

**Définition :** dispositif (physique ou logiciel) qui génère un code à usage unique ou signe une requête de défi.

| Type | Forme | Exemples |
|------|-------|----------|
| **Hardware token** | objet physique dédié | YubiKey, RSA SecurID, carte à puce, clé FIDO2 |
| **Software token** | app sur téléphone/PC | Google Authenticator, Authy, Microsoft Authenticator, FreeOTP |

- **Hardware** : plus résistant au phishing (clé privée non extractible), mais coût et perte possible.
- **Software** : gratuit et pratique, mais dépend de la sécurité du téléphone (malware, sauvegarde cloud).

> **FIDO2 / WebAuthn** = standard moderne : la clé (hardware ou plateforme) signe un défi cryptographique lié au domaine → **phishing-resistant** (la clé refuse de signer pour un faux domaine).

---

## 9. TOTP vs HOTP

Les deux sont des **HOTP** (HMAC-based One-Time Password, RFC 4226) : un code à 6-8 chiffres calculé par `HMAC(secret, compteur)`.

| | **HOTP** (RFC 4226) | **TOTP** (RFC 6238) |
|---|---|---|
| Compteur | **événement** : s'incrémente à chaque génération | **temps** : timestamp / période (30 s par défaut) |
| Type de token | event-based | time-based |
| Resynchronisation | nécessaire si désynchronisé (compteur dérive) | auto (le temps fait foi) |
| Usage typique | anciens tokens hardware (RSA SecurID classique) | apps mobiles (Google Authenticator, Authy) |

**Formule simplifiée :**
```
HOTP(K, C) = truncate(HMAC-SHA1(K, C)) mod 10^6
TOTP(K, T) = HOTP(K, floor((T - T0) / X))   # X = période (30s), T0 = époque
```

- **Event-based (HOTP)** : le code change quand on appuie sur le bouton / génère. Risque : si l'utilisateur génère sans utiliser, le compteur dérive → resync.
- **Time-based (TOTP)** : le code change toutes les 30 s automatiquement. Plus simple, pas de resync, mais exige une horloge synchronisée (NTP).

---

## 10. SSO & SAML — Single Sign-On et fédération

**SSO (Single Sign-On) :** s'authentifier **une seule fois** auprès d'un IdP pour accéder à plusieurs applications sans se ré-authentifier.

**SAML 2.0 (Security Assertion Markup Language) :** standard XML pour échanger des assertions d'authentification entre un **IdP** (Identity Provider — authentifie et émet) et un **SP** (Service Provider — l'application).

### Flux Web Browser SSO (SP-initiated)

```
1. Utilisateur accède au SP sans session → SP génère un AuthnRequest
2. Redirection vers l'IdP (HTTP-Redirect) avec SAMLRequest
3. IdP authentifie (login + MFA) → génère une Response (assertion signée)
4. Envoi au SP via HTTP-POST (ACS URL)
5. SP valide signature/audience/validité → crée la session
```

### Sécurité SAML (points critiques)
- Toujours vérifier la **signature XML**, l'**audience**, la **validité temporelle** (`NotBefore`/`NotOnOrAfter`), et `InResponseTo`.
- Se méfier du **XML Signature Wrapping (XSW)** et du **replay** (cache des ID).
- HTTPS obligatoire pour tous les bindings.

### Exemple : Fortinet comme IdP (FortiAuthenticator)

- **FortiAuthenticator** = IdP SAML : gère les utilisateurs, applique les politiques, émet les assertions.
- **FortiToken** (Mobile/Hardware) = second facteur TOTP/HOTP.
- Flux : utilisateur → SP → redirection FortiAuthenticator → login + code FortiToken → assertion SAML signée → retour SP → session.

> Config : échanger les métadonnées (Entity ID, SSO URL, certificat X.509) entre IdP et SP ; mapper les attributs (email, groups).

---

## 11. Frameworks d'authentification (OAuth, OIDC, Kerberos, CAS)

| Protocole | Format | Usage typique |
|-----------|--------|---------------|
| **SAML 2.0** | XML | Web SSO entreprise, fédération B2B |
| **OAuth 2.0** | JSON/HTTP | délégation d'accès (API, mobile, « se connecter avec Google ») |
| **OpenID Connect (OIDC)** | JSON (sur OAuth 2.0) | authentification moderne, SSO web/mobile |
| **Kerberos** | binaire | réseau interne Windows (AD, intranet) |
| **CAS** | ticket | SSO universitaire/portails web |

> **Tendance :** OIDC remplace progressivement SAML pour les nouvelles apps (plus léger, JSON, mobile-friendly). SAML reste dominant en entreprise (legacy, fédération B2B).

---

## 12. Comparatif rapide

| Méthode / Protocole | Catégorie | Force | Faiblesse |
|---------|-----------|-------|-----------|
| Mot de passe seul | Know | faible | devinable, réutilisé |
| KBA | Know | faible | réponses publiques |
| CBA / location / behavior | contexte | moyen (signal) | spoofable, pas une preuve forte |
| Personal ID (KYC) | Is + Have | fort (enrôlement) | pas récurrent |
| Hardware token (FIDO2) | Have | très fort | coût, perte |
| Software token TOTP | Have | fort | phishing possible (code saisi) |
| Biométrie (empreinte/visage) | Is | fort | non révocable |
| MFA (password + TOTP) | Know + Have | fort | phishing du code (mitigé par FIDO2) |
| SSO (SAML/OIDC) | fédération | dépend de l'IdP | point unique de défaillance/attaque |

## 13. Bonnes pratiques

- Préférer **FIDO2/WebAuthn** quand possible (phishing-resistant).
- TOTP > HOTP pour le grand public (pas de resync).
- Toujours combiner avec rate limit + lockout + détection d'anomalies (CBA/location).
- Ne jamais utiliser le KBA comme seul facteur pour des actions sensibles.
- Sauvegarder les secrets TOTP (backup codes) hors ligne.
- Biométrie toujours accompagnée d'un facteur révocable (token) pour les actions critiques.
- Pour le SSO/SAML : vérifier signature + audience + validité temporelle + InResponseTo côté SP ; HTTPS obligatoire ; rotation des certificats planifiée.
- Préférer SP-initiated à IdP-initiated ; durée d'assertion courte (5 min max).

---

**Liens :** [[security-basics]] · [[security-best-practices]] · [[auth-vulns]] · [[protect-surface-pam]] · [[cryptography]]