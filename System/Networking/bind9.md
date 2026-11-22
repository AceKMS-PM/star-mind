---
tags: [network, system, dns, bind9, linux, server, zone, named]
---

# BIND9 — serveur DNS sous Linux (fiche du jour)

> **Définition rookie :** BIND9 (Berkeley Internet Name Domain) est le serveur DNS de référence sous Linux. Il permet de faire tourner son **propre résolveur** et/ou son **propre serveur faisant autorité** pour un domaine (direct + inverse). C'est lui qui répond aux requêtes `dig` quand tu héberges ton DNS.

**Analogie :** BIND9, c'est l'**annuaire téléphonique de ton entreprise**. Tu l'installes, tu lui donnes la liste des noms et des numéros (zones), et il répond aux demandes. Si on lui demande un nom qu'il ne connaît pas, il peut soit aller chercher ailleurs (récursion/forwarders), soit répondre « inconnu ».

---

## 1. Installation (Debian/Ubuntu)

```bash
sudo apt update
sudo apt install bind9 dnsutils -y
```

- **bind9** : le démon `named`.
- **dnsutils** : les outils client (`dig`, `nslookup`, `named-checkconf`, `named-checkzone`).

Vérification :
```bash
named -v          # version de BIND
systemctl status bind9
```

---

## 2. Fichiers de configuration

| Fichier | Rôle |
|---------|------|
| `/etc/bind/named.conf` | point d'entrée (inclut les autres) |
| `/etc/bind/named.conf.options` | options globales : écoute, récursion, forwarders, ACL |
| `/etc/bind/named.conf.local` | déclaration des zones locales (direct + inverse) |
| `/etc/bind/db.*` | fichiers de zone (SOA, NS, A, PTR, …) |

> **Ne pas éditer `named.conf` directement** : il inclut `named.conf.options` et `named.conf.local`.

---

## 3. `named.conf.options` — écoute, récursion, forwarders

Fichier : `/etc/bind/named.conf.options`

```conf
options {
    directory "/var/cache/bind";

    // Qui peut interroger ce serveur
    allow-query { any; };                 // ou { 192.168.1.0/24; 127.0.0.1; };

    // Récursion : résoudre pour les clients (à désactiver sur un NS public)
    recursion yes;

    // Forwarders : serveurs vers lesquels déléguer les requêtes inconnues
    forwarders {
        8.8.8.8;       // Google
        1.1.1.1;       // Cloudflare
    };
    forward only;      // ou "first" (essaye les forwarders puis récursion directe)

    // Interfaces d'écoute
    listen-on { 127.0.0.1; 192.168.1.1; };
    listen-on-v6 { ::1; };

    // Sécurité de base
    allow-recursion { 192.168.1.0/24; 127.0.0.1; };
    dnssec-validation auto;
};
```

**Corrections / précisions :**
- `allow-query` contrôle **qui peut interroger** le serveur (lecture).
- `allow-recursion` contrôle **qui peut demander une résolution récursive** (à restreindre aux réseaux locaux pour éviter d'être un open resolver).
- `listen-on` = IPv4, `listen-on-v6` = IPv6. Sans `listen-on`, BIND écoute sur toutes les interfaces.
- `forward only` : ne résout que via les forwarders (pas de récursion directe). `forward first` (défaut) : essaie les forwarders, puis récursion directe si échec.

---

## 4. `named.conf.local` — zones locales (direct + inverse)

Fichier : `/etc/bind/named.conf.local`

```conf
// Zone directe (nom → IP)
zone "example.local" {
    type master;
    file "/etc/bind/db.example.local";
};

// Zone inverse (IP → nom) pour le réseau 192.168.1.0/24
zone "1.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/db.192.168.1";
};
```

**Règle de la zone inverse :** on inverse les octets du réseau. Pour `192.168.1.0/24` → `1.168.192.in-addr.arpa`. Pour `10.0.0.0/8` → `10.in-addr.arpa`.

---

## 5. Fichiers de zone (`db.*`)

### Zone directe — `/etc/bind/db.example.local`

```conf
$TTL 604800
@   IN  SOA  ns1.example.local. admin.example.local. (
            2026112201  ; Serial (AAAAMMJJNN)
            604800      ; Refresh
            86400       ; Retry
            2419200     ; Expire
            604800 )    ; Negative Cache TTL
;
@       IN  NS   ns1.example.local.
ns1     IN  A    192.168.1.10
web     IN  A    192.168.1.20
db      IN  A    192.168.1.30
mail    IN  A    192.168.1.40
www     IN  CNAME web.example.local.
```

### Zone inverse — `/etc/bind/db.192.168.1`

```conf
$TTL 604800
@   IN  SOA  ns1.example.local. admin.example.local. (
            2026112201  ; Serial
            604800      ; Refresh
            86400       ; Retry
            2419200     ; Expire
            604800 )    ; Negative Cache TTL
;
@       IN  NS   ns1.example.local.
10      IN  PTR  ns1.example.local.
20      IN  PTR  web.example.local.
30      IN  PTR  db.example.local.
40      IN  PTR  mail.example.local.
```

**Points clés (corrections) :**
- **SOA obligatoire** dans chaque fichier de zone (point de départ de la zone). Sans SOA, la zone est invalide.
- **NS obligatoire** : déclare le(s) serveur(s) de noms faisant autorité.
- **A** (IPv4) dans la zone directe : nom → IP.
- **PTR** (Pointer) dans la zone inverse : dernier octet → nom (résolution inverse). Ce n'est pas « PRT » et ce n'est pas de la « récursion » — c'est la résolution inverse.
- Les noms de domaine dans les fichiers de zone **doivent se terminer par un point** (`.`) pour être absolus (ex. `ns1.example.local.`). Sans le point, BIND ajoute l'origine de la zone.
- Le **Serial** doit être incrémenté à chaque modification (format AAAAMMJJNN) pour que les secondaires se mettent à jour.
- `$TTL` définit le TTL par défaut des enregistrements.

---

## 6. Vérification — named-checkconf et named-checkzone

### Vérifier la configuration globale

```bash
sudo named-checkconf
```
- Vérifie `named.conf` et tous les fichiers inclus (`named.conf.options`, `named.conf.local`).
- Aucune sortie = tout est OK. Une erreur indique le fichier et la ligne.

### Vérifier une zone

```bash
# Zone directe
sudo named-checkzone example.local /etc/bind/db.example.local

# Zone inverse
sudo named-checkzone 1.168.192.in-addr.arpa /etc/bind/db.192.168.1
```

Sortie attendue :
```
zone example.local/IN: loaded serial 2026112201
OK
```

### Appliquer les changements

```bash
sudo systemctl restart bind9
# ou, sans couper le service :
sudo rndc reload
```

---

## 7. Tests de résolution

```bash
# Résolution directe
dig @127.0.0.1 web.example.local
dig @192.168.1.10 web.example.local

# Résolution inverse (PTR)
dig -x 192.168.1.20 @127.0.0.1

# Résolution récursive (via forwarders)
dig @127.0.0.1 google.com
```

---

## 8. Troubleshooting

| Problème | Diagnostic | Solution |
|----------|-----------|----------|
| `named-checkconf` erreur | message indique fichier/ligne | corriger la syntaxe (accolades, points-virgules) |
| `named-checkzone` échoue | erreur de zone (SOA manquant, point manquant) | vérifier SOA, NS, points finaux |
| Service ne démarre pas | `journalctl -u bind9` | permissions, syntaxe, port 53 déjà pris |
| Port 53 déjà utilisé | `ss -tulnp \| grep :53` | `systemd-resolved` écoute sur 53 → désactiver ou changer de port |
| Résolution inverse échoue | PTR manquant ou mauvaise zone | vérifier le nom de zone inverse (octets inversés) |
| Changements non pris en compte | cache / serial non incrémenté | incrémenter le Serial + `rndc reload` |
| Permission denied sur les db | fichier non lisible par bind | `chown root:bind /etc/bind/db.*` + `chmod 644` |

### Commandes utiles

```bash
sudo journalctl -u bind9 -n 50        # logs du service
sudo rndc status                      # statut du démon
sudo rndc reload                      # recharger les zones
sudo rndc flush                       # vider le cache
ss -tulnp | grep named                # ports écoutés
```

---

## 9. Bonnes pratiques

- Toujours incrémenter le **Serial** après modification d'une zone.
- Restreindre `allow-recursion` aux réseaux de confiance (éviter open resolver).
- Utiliser `dnssec-validation auto` pour la validation DNSSEC.
- Séparer les rôles : un serveur récursif (interne) et un serveur faisant autorité (public) si possible.
- Sauvegarder `/etc/bind/` avant toute modification.
- Tester avec `dig +trace` pour vérifier la chaîne complète.

---

**Liens :** [[dns]] · [[troubleshooting]] · [[security-basics]]