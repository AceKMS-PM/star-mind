---
tags: [rust, match, conditions]
---

# 4. match et conditions — if, if let, motifs

**Définition rookie :** `if` prend un **`bool`** strict (aucune vérité
implicite) ; `match` est un aiguillage **exhaustif** qui compare une valeur à
des **motifs** (*patterns*) — le compilateur vérifie que tous les cas sont
couverts. `if let` / `while let` / `let ... else` traitent un seul motif sans
exiger cette exhaustivité.

**Analogie :** le **répartiteur de courrier**. `if` = une seule question
oui/non à un guichet. `match` = un tri par casiers : chaque type d'enveloppe a
son casier, et si un casier manque, le chef (le compilateur) refuse le
service **avant** l'ouverture — pas après une lettre perdue.

## `if` — des conditions, pas de « vérité » implicite

La condition d'un `if` doit être un `bool` : pas de `if 1`, `if ptr`, ni
`if Some(x)`. Aucune conversion implicite non plus (contrairement à C ou
Python).

```rust
let statut = if n > 0 { "positif" } else { "négatif ou nul" };
```
`if` / `else` est une **expression** : les deux branches doivent avoir le même
type ; un `if` sans `else` vaut `()`.

## `if let` / `while let` — motifs sans exhaustivité

Quand un seul cas nous intéresse :
```rust
if let Some(v) = map.get(&key) {
    println!("{v}");
}

while let Some(job) = queue.pop_front() {
    traiter(job);
}

// let ... else (Rust 1.65+) : sortie explicite si le motif ne correspond pas
let Some(config) = load_config() else {
    return Err(ConfigError::Missing);
};
```
`if let` ne vérifie **pas** l'exhaustivité : le cas non traité est simplement
ignoré. Sur un `Result`, cela revient à avaler l'erreur — à éviter hors des cas
volontaires.

## `match` — l'aiguillage exhaustif

```rust
let statut = match response {
    Response::Ok(v) if v > 0 => "positif",
    Response::Ok(0) => "zéro",
    Response::Ok(_) => "négatif",
    Response::Err(code) => return Err(StoreError::Backend(code.to_string())),
};
```
- Le compilateur exige des bras **exhaustifs** : chaque variante doit être
  couverte, sinon erreur de compilation. C'est le principal avantage sur
  `switch` — les oublis se voient à la compilation, pas en production.
- Chaque bras est une expression ; ils sont évalués **dans l'ordre**, le
  premier qui correspond gagne. Pas de *fallthrough* implicite.
- Motifs disponibles :
  - littéraux et plages : `0`, `1..=9`, `'a'..='z'` ;
  - tuples et structs : `(x, y)`, `Point { x: 0, y }`, `Point { x, .. }` ;
  - énumérations et déstructuration : `Some(v)`, `Err(e)`,
    `Event::Click { x, y }` ;
  - alternatives : `Response::Ok(_)` ou `Response::Empty` (en Rust, les motifs
    sont séparés par une barre verticale) ;
  - liaison : `n @ 1..=9` ;
  - joker : `_` (obligatoire s'il reste des cas) ;
  - gardes : `Some(n) if n.is_positive()`.
- `match` sur une **référence** est fréquent ; les motifs s'ajustent
  (`match &opt { Some(v) => ... }` donne `v: &T`) — déréférencer ou
  `.copied()` selon le besoin.
- `matches!(x, Some(_))` pour obtenir un `bool` sans écrire un `match`.

## `match` vs `if let` — lequel choisir

| | `match` | `if let` |
|---|---|---|
| Exhaustivité | vérifiée | non (le reste est ignoré) |
| Usage | `Result` / `Option` complets, enums | un seul cas, souvent un filtre |
| Lisibilité | peut s'alourdir avec `_` | plus court |

Règle : dès qu'on manipule un `Result` / `Option` dont l'échec doit être
**traité**, `match` (ou `?`, [[05-erreurs-result|§5]]). `if let` seulement quand les autres cas sont
réellement sans conséquence.

## Boucles

- `for x in iterable` — le cas normal (consomme l'itérateur, [[02-collections|§2]]).
- `while cond` — condition booléenne.
- `loop` — boucle infinie, **seule boucle qui renvoie une valeur** :
  `let n = loop { if cond { break 42; } };`.
- Étiquettes pour sortir d'une boucle imbriquée :
  `'outer: loop { ... break 'outer; }`.
- `break` / `continue` fonctionnent dans les trois formes.

## Pièges rookie

| Piège | Réalité |
|---|---|
| « `if 1` ou `if Some(x)` marche » | Non : condition strictement `bool` |
| « `match` laisse passer au bras suivant » | Non : pas de *fallthrough*, premier bras gagnant |
| « `if let Ok(v) = res` suffit » | L'erreur est ignorée ; `match` / `?` si elle compte |
| « Mettre `_` est plus propre » | Non : `_` masque les variantes futures ; l'exhaustivité est une fonctionnalité |
| « `match x` ne consomme pas `x` » | Si `x` n'est pas `Copy`, il est déplacé ; matcher `&x` |
| « `f64` se compare avec `==` » | Non : utiliser une tolérance (`(a - b).abs() < eps`) |
| « `break` hors boucle renvoie une valeur » | Seul `loop` peut renvoyer une valeur via `break v` |

## En une ligne

> **En une ligne :** `if` = un `bool` strict ; `match` = aiguillage exhaustif par motifs (premier bras gagnant) ; `if let` / `let else` pour un seul cas, en sachant que l'échec ignoré l'est vraiment.
