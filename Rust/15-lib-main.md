---
tags: [rust, cargo, lib, bin]
---

# 15. lib.rs vs main.rs — bibliothèque vs binaire

**Définition rookie :** `main.rs` est la racine de la crate **binaire** :
elle contient `fn main()`, produit l'exécutable, et n'est importable par
personne. `lib.rs` est la racine de la crate **bibliothèque** : elle expose
des items `pub` importables par les autres crates, les tests d'intégration et
les benches.

**Analogie :** `lib.rs` = la **bibliothèque municipale** (on y emprunte des
outils, tout le monde peut y accéder) ; `main.rs` = le **guichet d'accueil** :
il utilise la bibliothèque, mais personne ne vient « importer » le guichet
lui-même. Sans bibliothèque, aucun test ne peut emprunter vos outils.

| | `src/main.rs` | `src/lib.rs` |
|---|---|---|
| Rôle | point d'entrée **exécutable** | racine de la crate **bibliothèque** |
| Contenu minimal | `fn main()` | aucun (juste des `pub mod ...`) |
| Importable par une autre crate | **non** | oui (`use my_app::...`) |
| Visible depuis `tests/` et `benches/` | **non** | oui |
| Nom de la crate | nom du package (ou section `bin` de `Cargo.toml`) | nom du package, `-` → `_` |

Points qui comptent :

- Une crate binaire **n'est pas** réutilisable : rien de ce qui est déclaré
  dans `main.rs` n'est importable, ni par un autre package, ni par
  `src/bin/autre.rs` du même package, ni par les tests d'intégration.
  `main.rs` est une **feuille** de l'arbre de dépendances, pas un nœud.
- Les tests d'intégration (`tests/*.rs`) et les benches sont compilés comme
  des crates séparées qui font `use <nom_du_package>::...` : ils ne voient
  **que** `lib.rs`. C'est la raison n°1 de mettre la logique dans la lib —
  sinon elle est tout simplement intestable.
- Un package peut fournir les deux en même temps, et c'est le montage
  recommandé : `lib.rs` porte la logique et les types publics, `main.rs`
  reste une coquille mince (lire les arguments, appeler `run`).

```rust
// src/lib.rs
pub mod core;
pub mod cli;

pub struct Args { /* ... */ }

pub fn run(args: Args) -> Result<(), AppError> { /* ... */ }
```

```rust
// src/main.rs
use my_app::{run, AppError, Args};  // ← la lib du MÊME package (cargo compile la lib d'abord)

fn main() -> Result<(), AppError> {
    let args = Args::parse(std::env::args().skip(1))?;
    run(args)
}
```

`fn main() -> Result<(), E>` est autorisé (via le trait `Termination`) : si
`Err`, Rust affiche le `Debug` de l'erreur et sort avec le code 1 — c'est la
version propre du « pas d'`unwrap()` dans `main` », qui exige donc `E: Debug`
(cf. [[16-erreurs-personnalisees|§16]]).

Binaires supplémentaires : un fichier `src/bin/seed.rs` devient
automatiquement une crate binaire à part entière (`cargo run --bin seed`),
capable elle aussi de `use my_app::...`. `cargo run` sans `--bin` choisit le
binaire `src/main.rs` s'il existe.

Réflexe de décision : « est-ce que je veux pouvoir appeler ça depuis un
test, un bench, un script ou un second binaire ? » → oui ⇒ `lib.rs`.

## Pièges rookie

| Piège | Réalité |
|---|---|
| « Les tests dans `main.rs` suffisent » | Tests unitaires oui (`#[cfg(test)]`), mais pas les tests d'intégration qui importent la crate |
| « `tests/` peut importer les fonctions de `main.rs` » | Non : seuls les items publics de `lib.rs` sont visibles |
| « `fn main()` ne peut pas renvoyer d'erreur » | Si : `fn main() -> Result<(), E>` (affiche `Debug`, code de sortie 1) |
| « Deux binaires dans le même package, impossible » | Si : `src/bin/*.rs` ou section `bin` de `Cargo.toml`, chacun voit la lib |
| « Une lib doit avoir un `main()` » | Non : `main` est inutile / refusé dans `lib.rs` |
| « `cargo run` choisit au hasard » | Il prend `src/main.rs` par défaut ; sinon préciser `--bin nom` |

## En une ligne

> **En une ligne :** la logique va dans `lib.rs` (importable et testable), `main.rs` reste une coquille qui lit les arguments et appelle la lib — `main() -> Result<(), E>` propage proprement l'échec.
