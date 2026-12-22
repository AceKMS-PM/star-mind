---
tags: [rust, erreurs, enum, display]
---

# 16. Erreurs personnalisées — un enum, pas une String

**Définition rookie :** une erreur de domaine est un **type** — le plus
souvent une `enum` dont chaque variant décrit un cas avec ses données — qui
implémente `Display` (message humain), `Debug` (exigé par `?`, `unwrap`,
`main`) et `std::error::Error` (marqueur + `source()` optionnel).

**Analogie :** une **fiche d'incident typée** plutôt qu'un post-it griffonné
« ça a pas marché » : la fiche a des cases précises (cas, clé, valeur) qu'un
autre service peut traiter machinalement, et le message rédigé ne sert qu'à
la fin, pour l'humain.

Principe : une erreur de domaine est un **type**, pas un message. Le message
est fabriqué à l'affichage, jamais au moment où l'erreur est levée.

Pourquoi un `enum` plutôt qu'une `String` (ou `Box<dyn Error>`) partout :
- le `match` reste possible côté appelant, avec **exhaustivité vérifiée** par
  le compilateur (ajouter un variant casse la compilation partout où il faut
  le traiter — c'est une fonctionnalité, pas une gêne) ;
- on conserve les **données** (clé, valeur, chemin) au lieu d'une phrase déjà
  formatée, impossible à réexploiter ensuite ;
- pas besoin de comparer des sous-chaînes pour deviner « c'est quel genre
  d'erreur » ;
- le message destiné à l'utilisateur peut être choisi au dernier moment
  (traduction, formatage, logs) sans reconstruire l'erreur.

```rust
#[derive(Debug)]
pub enum StoreError {
    NotFound { key: String },              // ← données brutes, pas un message
    Invalid { key: String, reason: String },
    Backend(String),
}
```

`#[derive(Debug)]` n'est pas décoratif : dès qu'une erreur transite par `?`,
`unwrap()`, `expect()` ou le retour de `main()`, le type doit implémenter
`Debug` ([[05-erreurs-result|§5]]).

Deux traits à fournir (à la main ici, générés au [[18-thiserror-anyhow|§18]]) :

```rust
use std::fmt;

impl fmt::Display for StoreError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            StoreError::NotFound { key } => write!(f, "clé introuvable : {key}"),
            StoreError::Invalid { key, reason } => {
                write!(f, "clé {key} invalide : {reason}")
            }
            StoreError::Backend(detail) => write!(f, "erreur du stockage : {detail}"),
        }
    }
}

impl std::error::Error for StoreError {}
```

- **`Display`** = message destiné à l'**humain** (logs, corps de réponse).
  **`Debug`** = message destiné au **développeur** (détail technique).
- **`std::error::Error`** n'a aucune méthode obligatoire : il *marque* le type
  comme une vraie erreur (compatible `Box<dyn Error>`, avec `?` vers un type
  générique, et `source()` pour la chaîne de causes). Une ligne, aucun coût.
- `fn source(&self) -> Option<&(dyn Error + 'static)>` est optionnel, à
  renseigner quand un variant **encapsule** l'erreur d'origine au lieu de la
  réduire à une `String`. `Backend(String)` perd la cause racine ;
  `Backend(io::Error)` la garde mais expose le type externe dans vos variants —
  arbitrage conscient, pas un détail de style.

## Pièges rookie

| Piège | Réalité |
|---|---|
| « Une `String` d'erreur suffit » | Non : impossible à `match` par type ; construire le message à l'affichage |
| « `Debug` est optionnel » | Non : exigé par `?`, `unwrap`, `expect` et le retour de `main` |
| « `Display` = `Debug` » | Non : `Display` pour l'humain (log/réponse), `Debug` pour le développeur (diagnostic) |
| « `impl Error` a des méthodes obligatoires » | Aucune : c'est un marqueur ; `source()` est optionnel pour chaîner une cause |
| « `Database(String)` garde la cause » | Non : elle est perdue ; encapsuler l'erreur d'origine ou implémenter `source()` |
| « Un nouveau variant ne rien casse » | S'il est ajouté, tout `match` sans `_` cesse de compiler : c'est voulu (§4) |

## En une ligne

> **En une ligne :** une erreur = une `enum` typée avec ses données, `Display` pour l'humain, `Debug` obligatoire, `Error` comme marqueur — jamais une `String` qui interdit le `match`.
