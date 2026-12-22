---
tags: [rust, erreurs, thiserror, anyhow]
---

# 18. thiserror / anyhow — générer au lieu d'écrire

**Définition rookie :** `thiserror` génère `Display`, `Error`, `source()` et
les `impl From` (via `#[from]`) pour vos enums d'erreur typées — pour les
bibliothèques. `anyhow` fournit `anyhow::Error`, une erreur opaque qui avale
n'importe quelle erreur avec `.context(...)` — pour les binaires et `main`.

**Analogie :** `thiserror` = des **formulaires pré-imprimés** (cases typées,
chaque refus a son code) ; `anyhow` = la **corbeille du bureau d'accueil** :
elle accepte tout et ajoute une étiquette « où ça a coincé » — pratique en
bout de chaîne, inutilisable pour trier par type.

Tout ce qui précède est du code mécanique : une crate le génère à la
compilation, sans coût à l'exécution.

```rust
#[derive(Debug, thiserror::Error)]
pub enum ConfigError {
    #[error("fichier de configuration : {0}")]
    Io(#[from] std::io::Error),        // ← génère `impl From<io::Error>`
    #[error("valeur invalide pour {key}")]
    Invalid { key: String },
    #[error("clé {0} absente")]
    Missing(String),
}
```

- `#[derive(Error)]` génère `Display` + `Error` ;
- `#[error("...")]` est le format string du `Display` ;
- `#[from]` génère l'`impl From` du [[17-from|§17]] **et** renseigne `source()` (le
  variant doit alors n'avoir qu'un seul champ) ;
- `#[source]` garde la cause sans générer le `From` (utile pour une conversion
  manuelle qui change de variant) ;
- `#[error(transparent)]` délègue l'affichage au champ encapsulé.

| | `thiserror` | `anyhow` |
|---|---|---|
| Pour qui | bibliothèques, `lib.rs`, code réutilisable | binaires, `main.rs`, scripts |
| Type | enums/structs **typés**, variants matchables | `anyhow::Error`, opaque, efface le type |
| `?` | seulement entre types ayant un `impl From` | sur absolument n'importe quelle erreur |
| Contexte | porté par les variants | `.context("lecture de la configuration")` |
| Mapping possible (`match`, réponses typées) | oui | non (ou via `downcast_ref::<ConfigError>()`, fragile) |

**`anyhow` est une erreur de conception dans une bibliothèque** : l'appelant
ne peut plus distinguer les cas, donc plus de `match` exhaustif — exactement
ce que le [[16-erreurs-personnalisees|§16]] cherche à conserver. Règle simple : `anyhow` aux **frontières**
(un `main`, un outil CLI qui affiche l'erreur et s'arrête), `thiserror`/enum
typé partout où quelqu'un doit **décider**.

```rust
use anyhow::Context;

fn main() -> anyhow::Result<()> {
    let config = Config::load()
        .context("chargement de la configuration")?;
    run(config)
}
```

## Récapitulatif — la chaîne complète d'une erreur

| Étape | Question à se poser | Mécanisme | § |
|---|---|---|---|
| Lever | quel cas, quelles données ? | variant d'`enum` (jamais une `String`) | 16 |
| Propager | même couche ? | `?` direct | 5 |
| Traverser | couches/types différents ? | `impl From` (ou `#[from]`) | 17 |
| Convertir à la main | mapping ambigu / variant contextuel ? | `.map_err(...)` | 5 |
| Afficher | log ou message utilisateur ? | `Display` | 16 |
| Terminer | vrai cas impossible ? | `.expect()` seulement là | 5 |

## Pièges rookie

| Piège | Réalité |
|---|---|
| « `anyhow` dans une bibliothèque » | Erreur de conception : l'appelant ne peut plus `match` ni mapper les cas |
| « `thiserror` alloue à l'exécution » | Non : tout est généré à la compilation (zéro coût) |
| « `#[from]` marche sur un variant à plusieurs champs » | Non : un seul champ, qui sert de `source()` et de cible au `From` |
| « `anyhow` interdit le typage » | `downcast_ref::<MonErreur>()` est possible, mais fragile ; préférer un enum là où on décide |
| « `anyhow::Result` est un type magique » | C'est `Result<T, anyhow::Error>` ; `?` convertit toutes les erreurs |
| « `.context(...)` écrase la cause » | Non : la chaîne de causes est conservée et affichée |

## En une ligne

> **En une ligne :** `thiserror` = enums d'erreur typées générées (bibliothèques) ; `anyhow` = erreur opaque + contexte en frontière (binaires) — jamais `anyhow` là où un appelant doit décider.
