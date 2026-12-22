---
tags: [rust, traits]
---

# 6. Traits — le contrat abstrait

**Définition rookie :** un **trait** est un contrat : une liste de méthodes
qu'un type promet d'implémenter. Le code qui en dépend ne connaît que le
contrat, pas le type concret — c'est le découplage de Rust, sans héritage de
classes.

**Analogie :** une **prise électrique standard** (le trait) : la lampe (le
code appelant) n'a besoin que de la prise ; chaque fabricant (type) s'engage à
fournir les bonnes broches (les méthodes). On branche n'importe quel appareil
conforme sans modifier la lampe.

Un `trait` décrit *ce qu'on peut faire* sans dire *comment* :

```rust
pub trait Storage {
    fn get(&self, key: &str) -> Option<String>;
    fn put(&mut self, key: &str, value: String);
}
```

Le code qui consomme le trait ne connaît que lui ; les implémentations
(stockage en mémoire, fichier, base de données, faux pour les tests) sont
interchangeables. C'est le mécanisme de découplage central du langage, plus
souple que l'héritage : une implémentation peut être ajoutée pour un type
qu'on ne possède pas, sans modifier sa définition.

Deux formes d'`impl` à ne pas confondre :
- `impl Type { fn ... }` → méthodes **inhérentes** (pas de trait en jeu) ;
- `impl Trait for Type` → une implémentation du contrat, exige que toutes les
  méthodes soient fournies (ou aient une implémentation par défaut).

Un trait peut fournir des **implémentations par défaut** ; un type peut les
surcharger s'il a besoin d'un comportement spécifique.

`async fn` dans un trait est supporté nativement depuis Rust 1.75 (avant, la
crate `async-trait` était nécessaire). Attention : un trait contenant des
`async fn` n'est **pas** dyn-compatible — voir [[19-generiques|§19]].

Cas particulier : les **closures** implémentent automatiquement des traits
standard `Fn`, `FnMut` et `FnOnce` — détail au [[21-closures|§21]].

## Pièges rookie

| Piège | Réalité |
|---|---|
| « trait = classe abstraite » | Pas de champs d'état dans un trait ; un type implémente plusieurs traits, sans hiérarchie |
| « Une méthode manquante passe » | Erreur de compilation, sauf méthode fournie avec implémentation par défaut |
| « `impl Trait for T` = héritage » | Non : aucun état hérité ; seule composition de traits via `: SuperTrait` |
| « On ne peut implémenter que ses propres types » | On peut implémenter un trait local pour un type externe (`From<io::Error> for MonErreur`), pas l'inverse (§17) |
| « `async fn` dans un trait est dyn-compatible » | Non : `Box<dyn Trait>` ne compile pas tel quel (§19) |
| « Le dispatch dynamique est gratuit » | Non : vtable + saut indirect ; préférer le générique quand le type est connu (§19) |

## En une ligne

> **En une ligne :** un trait = contrat de méthodes sans état : le code dépend du trait, les types fournissent les implémentations — et un trait local ou un type local est nécessaire pour implémenter (règle de l'orphelin).
