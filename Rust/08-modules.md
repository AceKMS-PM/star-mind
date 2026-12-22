---
tags: [rust, modules, pub, use]
---

# 8. Modules, pub, et imports (use)

**Définition rookie :** les **modules** découpent le code en espaces de noms
et contrôlent la **visibilité** : par défaut, tout est privé au module courant.
`mod` déclare un fichier / sous-module, `pub` expose, `use` importe un
raccourci de chemin.

**Analogie :** un **immeuble à appartements** : rien n'est visible depuis le
hall sauf ce qui est affiché sur la porte (`pub`) ; chaque appartement a un
numéro (le chemin `crate::core::store`) et `use` est un raccourci dans
l'annuaire. `pub(crate)` = « entre nous dans l'immeuble », `pub(super)` =
« étage seulement ».

Rien n'est visible entre modules par défaut. Deux obligations :

- Déclarer un fichier comme faisant partie de l'arborescence, en cascade,
  depuis la racine :
  ```rust
  // src/main.rs
  mod cli;
  mod core;
  // src/core/mod.rs
  pub mod store;
  pub mod config;
  ```
  Sans ça : warning *« file not included in module tree »* (rust-analyzer ne
  peut pas vous aider dessus) et le fichier n'est **pas compilé du tout**.
- Rendre `pub` ce qu'on veut exposer (structs, champs, fonctions), et
  `use crate::core::store::Store;` pour l'importer ailleurs.

Visibilité plus fine que `pub` tout court :
- `pub(crate)` → visible dans tout le package, invisible de l'extérieur ;
- `pub(super)` → visible seulement du module parent ;
- rien → privé au module courant.

Points (fichier) : `mod store;` dans `core/mod.rs` va chercher `core/store.rs`
ou `core/store/mod.rs` — le style de découpage est détaillé au [[14-cargo|§14]].

`use` ne « charge » rien à l'exécution : c'est un alias résolu à la
compilation (`use std::collections::HashMap;`, `use super::Config;`,
`use self::helper;`).

Un type privé utilisé dans une signature `pub` est refusé par le compilateur
(*private type in public interface*) : dès qu'une struct apparaît dans l'API
d'un autre module, elle doit être `pub` elle aussi.

## Pièges rookie

| Piège | Réalité |
|---|---|
| « Un fichier `.rs` est compilé automatiquement » | Non : sans `mod`, warning *file not included in module tree* et fichier non compilé (§14) |
| « `pub` sur le module suffit » | Il faut `pub` sur le module **et** sur l'item / le champ exposé |
| « `use` charge un fichier » | Non : alias de chemin résolu à la compilation ; c'est `mod` qui inclut le fichier |
| « `mod.rs` est obligatoire » | Style 2018 : `store.rs` + `store/` est équivalent (§14) |
| « Un type privé dans une signature `pub` passe » | Erreur *private type in public interface* |
| « `pub` = public partout » | Plus fin : `pub(crate)`, `pub(super)`, `pub(in chemin)` |

## En une ligne

> **En une ligne :** un module = des fichiers déclarés en cascade avec `mod` et une visibilité opt-in (`pub`, `pub(crate)`, `pub(super)`) ; `use` n'est qu'un raccourci de chemin résolu à la compilation.
