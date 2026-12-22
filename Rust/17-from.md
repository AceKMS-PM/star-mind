---
tags: [rust, erreurs, from, conversion]
---

# 17. impl From — la conversion qui fait marcher ? tout seul

**Définition rookie :** `From<T>` est le trait standard de conversion d'un
type vers un autre (`fn from(value: T) -> Self`). Implémenter `From` donne
`Into` gratuitement (impl standard), et c'est ce mécanisme que `?` utilise
pour convertir automatiquement le type d'erreur.

**Analogie :** un **adaptateur de prise** certifié : votre appareil
(`io::Error`) et la prise murale (`MonErreur`) n'ont pas le même format ;
`impl From` est l'adaptateur installé une fois pour toutes. Le `?` branche
alors l'appareil directement, sans que chaque fonction bricole son propre fil.

```rust
pub trait From<T> {
    fn from(value: T) -> Self;
}
```

Le std fournit l'implémentation inverse en *blanket* :
`impl<T, U> Into<U> for T where U: From<T>` → implémenter `From` donne `Into`
gratuitement. **On n'écrit donc jamais `impl Into`** : `From` est la forme
canonique, `Into` en est le sucre.

Rappel du [[05-erreurs-result|§5]] — `expr?` se désucre en :

```rust
match expr { Ok(v) => v, Err(e) => return Err(From::from(e)) }
```

Donc un `impl From` **est** littéralement le mécanisme qui autorise `?` à
traverser deux types d'erreur différents. Sans l'impl, le compilateur refuse :
*« the trait bound `ConfigError: From<io::Error>` is not satisfied »*.

```rust
impl From<std::io::Error> for ConfigError {
    fn from(e: std::io::Error) -> Self {
        ConfigError::Io(e)
    }
}

impl From<std::num::ParseIntError> for ConfigError {
    fn from(e: std::num::ParseIntError) -> Self {
        ConfigError::Invalid { key: "port".into() }
    }
}
```

Une fois ces impls en place, la conversion est automatique :

```rust
let text = std::fs::read_to_string(path)?;        // io::Error → ConfigError
let port: u16 = text.trim().parse()?;             // ParseIntError → ConfigError
```

**Une seule conversion par `?`.** Une « cascade » `io::Error → ConfigError →
AppError` ne se fait *pas* toute seule dans une fonction qui renvoie
`AppError` : `?` demande `From::from(io::Error)` et n'applique jamais deux
`From` à la suite. Soit la fonction appelée fait déjà la conversion (une
erreur par couche et `?` à la frontière), soit on écrit explicitement
`.map_err(ConfigError::from)?.map_err(AppError::from)?` — rarement souhaité.

**Règle de l'orphelin (*orphan rule*).** `impl From<X> for Y` n'est acceptée
que si au moins un des deux types appartient à votre crate :
- `impl From<io::Error> for ConfigError` ✅ (le type cible est local) — le cas
  courant et le seul vraiment utile ;
- `impl From<ConfigError> for io::Error` compile aussi (le type local apparaît
  en paramètre du trait) mais c'est à éviter : on apprend à une dépendance
  externe à absorber votre erreur métier.

**Ce qu'il ne faut pas faire** — un `impl<T: std::error::Error> From<T> for
AppError` générique. Il entre en conflit avec l'impl de cohérence du std
`impl<T> From<T> for T` (dès que `AppError: Error`, le cas `T = AppError` est
ambigu) et, même sans ce conflit, il rendrait *n'importe quelle* erreur
convertible : le cœur ne déciderait plus comment classer une erreur, ce qui
détruit l'intérêt de la hiérarchie. **Un `From` explicite par source**, à la
main.

**Où écrire l'impl** : à côté du type **cible** (celui qui convertit), car
c'est là qu'on connaît la signification du mapping. Corollaire : une couche
basse ne doit jamais connaître les erreurs d'une couche haute ; c'est la
couche haute qui convertit.

## Pièges rookie

| Piège | Réalité |
|---|---|
| « On écrit `impl Into` » | Non : `Into` vient du *blanket impl* du std dès que `From` existe ; `From` est canonique |
| « `?` enchaîne plusieurs `From` » | Non : une seule conversion par `?` ; les sauts de couche se gèrent en frontière |
| « On peut convertir n'importe quel type » | Règle de l'orphelin : il faut un type local ; `impl From<ErreurExterne> for MonErreur` ✅, l'inverse est à éviter |
| « Un `impl<T: Error> From<T> for AppError` générique » | Conflit avec `From<T> for T` du std + écrase la hiérarchie : un `From` explicite par source |
| « `From` peut échouer » | Non : `From` est infaillible ; pour échouer, `TryFrom` (§1) |
| « L'impl se place dans le type source » | Non : à côté du type **cible**, là où le sens du mapping est connu |

## En une ligne

> **En une ligne :** `impl From<E> for MonErreur` = conversion infaillible + `Into` gratuit + `?` automatique — une conversion par `?`, un `From` explicite par source, rangé à côté du type cible.
