---
tags: [rust, types, conversions]
---

# 1. Types — valeurs, tailles, conversions

**Définition rookie :** un **type** dit au compilateur ce que la valeur *est*
et ce qu'on peut en faire ; sa **taille** est connue à la compilation (sauf
types dynamiques comme `str` / `[T]` derrière un pointeur). Rust ne convertit
jamais implicitement entre types numériques.

**Analogie :** des bocaux étiquetés dans un atelier : un `u8` (0–255), un
`i32` (positif/négatif), un `f64` (à virgule)… On ne verse pas un bocal dans
un autre sans dire **comment** (`as`, `From`, `TryFrom`) — pas de conversion
silencieuse.

Tout est typé et vérifié à la compilation ; aucune conversion implicite entre
types numériques (contrairement à C ou Python), ce qui élimine une classe
entière de bugs silencieux.

## Scalaires

| Type | Contenu | Taille | Usage typique |
|---|---|---|---|
| `i8`…`i128` | entiers signés | 1 à 16 octets | valeurs bornées |
| `u8`…`u128` | entiers non signés | 1 à 16 octets | octets, compteurs |
| `isize` / `usize` | entier de la taille d'un pointeur | 8 octets (64 bits) | index, longueurs |
| `f32` / `f64` | flottants IEEE-754 | 4 / 8 octets | calculs (`f64` par défaut) |
| `bool` | `true` / `false` | 1 octet | conditions |
| `char` | caractère Unicode (scalaire) | **4 octets** | un caractère, pas un octet |
| `()` | l'unité, valeur vide | 0 octet | retour sans valeur |

- `usize` est le type des **index** (`v[i]` exige `usize`) et des longueurs
  (`len()` renvoie `usize`) : c'est le seul type qui peut adresser toute la
  mémoire.
- `char` ≠ `u8` : `'é'` est un `char` (4 octets), `b'\xe9'` un `u8`. Une
  `String` n'est **pas** une suite de `char` — elle est encodée en UTF-8, donc
  `s[0]` ne donne pas un `char` (cf. [[02-collections|§2]]).
- Littéraux : `_` comme séparateur (`1_000_000`), bases `0xFF` / `0o755` /
  `0b1010`, suffixe de type (`42u8`, `1.5f32`). Un entier sans indication est
  inféré `i32`.

## Débordement d'entiers

En **debug**, un dépassement (`255u8 + 1`) **panique** ; en **release**, il
« enroule » silencieusement (255 + 1 → 0), sauf si `overflow-checks = true`.
Ce n'est pas une erreur à laisser filer : quand le cas est possible, choisir
explicitement `checked_add` (`Option`), `saturating_add` (borne à la valeur
max) ou `wrapping_add` (enroulement assumé).

## Conversions

- `as` — cast **brut**, non vérifié : tronque, enroule, change de signe
  (`300 as u8 == 44`, `-1i8 as u8 == 255`). À réserver aux conversions
  élargissantes sûres (`u8 as u32`) et au bit-twiddling maîtrisé.
- `From` / `Into` — conversions **infaillibles** (`u8 → u32`,
  `&str → String`) : `u32::from(octet)`, `let s: String = "x".into();`.
- `TryFrom` / `TryInto` — conversions **faillibles** (`i64 → u32`) : renvoient
  `Result`, s'utilisent avec `?` (`u32::try_from(x)?`).

Règle : `as` seulement si l'invariant est évident ; sinon `From`/`TryFrom`, qui
refusent de compiler ou de tronquer en silence.

## `String` vs `&str`, alias et *newtype*

- `&str` : **vue empruntée** sur du texte UTF-8 (pointeur + longueur). C'est
  ce que prend une fonction qui se contente de lire.
- `String` : texte **possédé**, alloué sur le tas, redimensionnable.
- `str` (sans `&`) : type non dimensionné (*unsized*) — ne peut exister que
  derrière une référence ou un pointeur.

```rust
type Metres = f64;      // synonyme : AUCUNE vérification supplémentaire
struct UserId(u64);     // newtype : type distinct, zéro coût à l'exécution
```
Le *newtype* empêche de passer un identifiant au mauvais endroit (le
compilateur distingue `UserId` de `u64` et de tout autre `struct`) sans coût
mémoire. L'alias `type`, lui, ne protège de rien.

## Pièges rookie

| Piège | Réalité |
|---|---|
| « Rust convertit comme C/Python » | Non : `let x: u64 = 1u32;` ne compile pas, conversion explicite requise |
| « `usize` = `u64` » | Non : `usize` = taille d'un pointeur (8 o sur 64 bits, 4 sur 32) ; réservé aux index/longueurs |
| « `char` = 1 octet » | Non : 4 octets (scalaire Unicode) ; un octet = `u8` |
| « En release l'overflow est une erreur » | En debug : panic ; en release : enroulement silencieux (sauf `overflow-checks`) |
| « `as` est une conversion sûre » | Non : tronque/enroule sans avertir ; préférer `From` / `TryFrom` |
| « `type A = B` crée un type » | Non : alias transparent. Pour un type distinct : `struct A(B);` (newtype) |
| « `String` s'indexe par caractère » | Non : `s[0]` n'existe pas (UTF-8) ; utiliser `.chars()` (§2) |

## En une ligne

> **En une ligne :** les types portent la taille et l'invariant — `usize` pour les index, `char` ≠ `u8`, conversions explicites (`as` brut, sinon `From` / `TryFrom`), et le newtype pour distinguer deux `u64`.
