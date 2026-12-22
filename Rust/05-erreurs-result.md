---
tags: [rust, erreurs, result]
---

# 5. Gestion des erreurs — Result, ?, match, .map_err(), .expect()

**Définition rookie :** `Result<T, E>` est une `enum` `Ok(T)` / `Err(E)` qui
rend l'échec **explicite dans le type**. `?` déballe et **propage** l'erreur en
terminant la fonction, avec conversion automatique par `From`. `unwrap` /
`expect` transforment l'échec en **panic**.

**Analogie :** un colis livré avec un **bordereau de suivi** : soit la
marchandise (`Ok`), soit un avis d'échec motivé (`Err`). `match` = ouvrir et
lire l'avis ; `?` = tamponner « transmis au service suivant » et renvoyer le
dossier ; `unwrap` = déchirer l'avis et crier (panic).

## Le type `Result<T, E>`
Un `enum` à deux variantes : `Ok(T)` (succès, contient la valeur) ou `Err(E)`
(échec, contient l'erreur). Une valeur de ce type est **toujours** l'un des
deux, jamais les deux en même temps, jamais « pas encore décidé ».

Tant qu'une valeur est de type `Result<T, E>`, le compilateur **interdit**
d'accéder directement aux champs de `T` — il faut d'abord « déballer » le
`Result`, d'une des façons ci-dessous. C'est ce qui force à traiter l'échec
au lieu de l'ignorer (pas de valeur d'erreur implicite comme en C, pas
d'exception non déclarée comme en Python).

## `match` — le déballage explicite
```rust
let text = match std::fs::read_to_string(path) {
    Ok(text) => text,
    Err(e) => return Err(ConfigError::Io(e)),
};
```
Force à gérer les deux cas (`Ok`/`Err`) explicitement. Peut aussi matcher des
combinaisons imbriquées en une seule fois :
```rust
match store.find(&key).await {
    Ok(Some(value)) => Ok(value),
    Ok(None) => Err(StoreError::NotFound),
    Err(e) => Err(StoreError::Backend(e.to_string())),
}
```

## `?` — propagation d'erreur / early return (désucrage + conversion `From`)
```rust
let text = std::fs::read_to_string(path)?;
```
Ce n'est pas juste un « déballage » : c'est un `match` + `return` prématuré
qui **termine toute la fonction** en cas d'erreur. Le `?` se désucre
exactement en :
```rust
let text = match std::fs::read_to_string(path) {
    Ok(valeur) => valeur,
    Err(e) => return Err(From::from(e)), // conversion via le trait `From`
};
```
→ L'écriture concrète de ces conversions (`impl From`) est détaillée au [[17-from|§17]].
- Si `Ok(valeur)` → `valeur` est extraite, le `Ok` disparaît, l'exécution
  **continue** à la ligne suivante.
- Si `Err(e)` → la fonction s'arrête **immédiatement** à cette ligne et
  renvoie `Err(From::from(e))` à son appelant. Le code en dessous n'est
  **jamais** exécuté.

**Deux conditions impératives pour que ça compile :**
1. La fonction qui contient le `?` doit elle-même renvoyer un `Result` (ou un
   `Option` — voir ci-dessous). On ne peut pas utiliser `?` dans une fonction
   qui renvoie `()`.
2. Le type d'erreur dans `Err(e)` doit être convertible via `From` vers le
   type d'erreur déclaré par la fonction. Sinon : *« couldn't convert the
   error to ... »*.

`?` fonctionne aussi sur `Option` (même mécanisme, autre type) :
```rust
let v = opt?; // Some(v) → v et on continue ; None → return None immédiatement
```
→ Le type de retour de la fonction doit alors être `Option`. On ne peut pas
mélanger `Result` et `Option` avec `?` dans la même fonction sans convertir
explicitement — d'où `.ok_or()` ([[12-ok-or|§12]]) pour passer de l'un à l'autre.

Différence avec `.unwrap()`/`.expect()` : `?` **propage** proprement l'erreur à
l'appelant (qui décidera quoi en faire) ; `unwrap()`/`expect()` **paniquent**
(déroulement de pile, arrêt du thread — ou avortement du processus selon la
configuration du profil).

## `.map_err()` — changer le type d'erreur avant `?`
Transforme le type d'erreur **avant** que `?` n'intervienne, quand aucune
conversion `From` automatique n'existe, ou quand le variant dépend du contexte :
```rust
let port: u16 = text.trim().parse()
    .map_err(|_| ConfigError::Invalid { key: "port".into() })?;
```

## `.expect("message")` — dangereux, réservé aux cas quasi impossibles
Déballe un `Result`/`Option` : panique (crash) si `Err`/`None`.
**Règle** : `.expect()` seulement quand l'échec est quasiment impossible en
usage normal (ex: parser une constante littérale du code). Dès qu'une erreur
est plausible (fichier absent, réseau coupé, saisie utilisateur...) →
`match`/`?`, jamais `.expect()`.

Dans un programme multi-thread, un panic peut être isolé au thread qui le
subit plutôt qu'arrêter tout le processus — mais ce n'est pas une garantie à
exploiter volontairement, juste un filet de sécurité.

## Pièges rookie

| Piège | Réalité |
|---|---|
| « `?` est un `unwrap` déguisé » | Non : il propage à l'appelant, sans panic |
| « `?` marche dans une fonction `()` » | Non : le type de retour doit être `Result` ou `Option` |
| « `?` convertit n'importe quelle erreur » | Seulement s'il existe un `impl From` vers le type de retour |
| « `?` enchaîne les conversions » | Non : une seule `From::from` par `?` (§17) |
| « `match` est du code verbeux inutile » | C'est le seul déballage exhaustif, avec des erreurs typées |
| « `.expect()` pour aller vite » | Réservé aux échecs quasi impossibles ; sinon propager |
| « `?` mélange `Option` et `Result` » | Non : convertir par `.ok_or()` (§12) |

## En une ligne

> **En une ligne :** `Result<T, E>` rend l'échec explicite ; `?` propage (une conversion `From` au plus) ; `match` traite les deux cas ; `.expect()` seulement quand l'échec est quasi impossible.
