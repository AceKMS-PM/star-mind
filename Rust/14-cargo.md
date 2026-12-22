---
tags: [rust, cargo, package, crate]
---

# 14. Cargo — package, crate, module : trois niveaux distincts

**Définition rookie :** Cargo organise le code en trois niveaux : le
**package** (un `Cargo.toml`, unité de distribution), la **crate** (une unité
de compilation : `lib.rs` ou `main.rs`), le **module** (un découpage de
visibilité, `mod`). Un package porte au plus **une** crate bibliothèque et
autant de crates binaires qu'il veut.

**Analogie :** l'**immeuble / l'appartement / les pièces**. Le package =
l'immeuble (un seul `Cargo.toml`, livré ensemble) ; une crate = un appartement
autonome compilé d'un bloc (`main.rs` ou `lib.rs`) ; les modules = les pièces
et placards à l'intérieur (visibilité, pas de compilation séparée).

Trois unités différentes, emboîtées. Les confondre est la principale source
d'incompréhension quand on arrive d'un autre langage (où « module » et
« paquet » désignent souvent la même chose).

| Niveau | Défini par | Unité de… | Exemple |
|---|---|---|---|
| **Package** | `Cargo.toml` | distribution / versionnement (`cargo publish`, `Cargo.lock`) | `my-app` |
| **Crate** | une racine : `main.rs` ou `lib.rs` | **compilation** (une crate = un artefact produit par `rustc`) | binaire `my-app` + lib `my_app` |
| **Module** | `mod` + `pub` | **visibilité** / espace de noms | `core::store` |

- Un **package** = un `Cargo.toml`. Il contient **au plus une** crate de
  bibliothèque, et **autant de crates binaires qu'on veut** (`src/main.rs`,
  `src/bin/*.rs`, ou des sections `bin` de `Cargo.toml`).
- Une **crate** est ce que `rustc` compile d'un seul bloc. `src/main.rs` est
  la racine d'une crate binaire ; `src/lib.rs` la racine d'une crate de
  bibliothèque. Une crate est une **arborescence de modules**, pas un
  fichier.
- Un **module** n'est *jamais* compilé séparément : c'est un découpage de
  l'espace de noms (`crate::core::store`), entièrement résolu à la
  compilation, **sans aucun coût à l'exécution**. Pas d'équivalent d'un `.so`
  ou d'un `import` dynamique.

Détail qui surprend : dans le code, le tiret du nom de package devient un
underscore (`my-app` → `use my_app::...`), car un identifiant Rust ne peut pas
contenir de tiret.

Deux façons équivalentes de découper un dossier (la seconde, dite « 2018 »,
est préférée — elle évite une pile de fichiers `mod.rs` identiques) :

```text
// style 2015 (toujours valide)      // style 2018+
core/                                core.rs          ← contenu du module
└── mod.rs                           core/
    └── store.rs                         └── store.rs
```

Dans les deux cas, le module `core` se déclare une seule fois (`mod core;`),
et ses sous-modules se déclarent dans son fichier racine.

## Pièges rookie

| Piège | Réalité |
|---|---|
| « Crate = package » | Non : un package peut produire plusieurs crates (1 lib + N bins) |
| « Un module est compilé à part » | Non : aplati à la compilation, zéro coût à l'exécution |
| « `mod.rs` est requis » | Style 2018 : `core.rs` + `core/store.rs` équivaut à `core/mod.rs` + `core/store.rs` |
| « `my-app` s'importe `use my-app::...` » | Non : le tiret devient underscore → `use my_app::...` |
| « Un fichier `.rs` non déclaré est ignoré » | Warning *file not included in module tree* et non compilé ; il faut `mod` en cascade (§8) |
| « `Cargo.lock` ne sert jamais » | Pour un binaire : à commiter (versions reproductibles) ; pour une lib, les dépendants l'ignorent |

## En une ligne

> **En une ligne :** package = `Cargo.toml` (distribution), crate = une unité de compilation (`lib.rs` / `main.rs`), module = visibilité aplatie à la compilation — un package peut porter 1 lib et N bins.
