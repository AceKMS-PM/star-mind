---
tags: [rust, copy, references]
---

# 7. Copy vs référence — quand passer par valeur, quand emprunter

**Définition rookie :** `Copy` marque les types petits et copiables par
simple copie binaire (`u32`, `bool`, `char`, `&T`…) : les passer par valeur ne
les consomme pas. Les types non-`Copy` (`String`, `Vec`, structs) sont
**déplacés** par valeur : pour les prêter sans perdre la propriété, on passe
`&T`.

**Analogie :** une **plaque d'immatriculation** vs un **dossier papier**.
Un `u32` est une plaque : on la note et on redonne l'original sans
conséquence (`Copy`). Un `String` est un dossier : le donner = le remettre en
main propre, on ne l'a plus (move) ; le prêter = le montrer (`&str`).

Règle de passage de paramètres :
- Types **`Copy`** (petits, taille fixe : `u32`, `bool`, `char`, `Instant`,
  pointeurs…) → passés **par valeur**. Les dupliquer coûte autant que les
  référencer, donc pas de `&`.
  → `fn set_level(level: u8)`
- Types **non-`Copy`**, potentiellement volumineux (`String`, `Vec<T>`,
  structs complexes) → passés **par référence** (`&str`, `&Document`) pour
  éviter de déplacer (et donc de perdre) la donnée, ou d'en copier le contenu.
  → `fn save(document: &Document)`

Complément sur les arguments : passer un non-`Copy` par valeur **déplace** la
valeur (l'appelant ne peut plus l'utiliser) ; `&` emprunte sans déplacer.
`&str` plutôt que `&String` : une `&String` se convertit en `&str`
automatiquement (déréférencement), l'inverse est faux — accepter `&str`
élargit les appelants.

`Clone` n'est pas `Copy` : `Clone` est explicite (`.clone()`), peut être
coûteux, et n'est pas implicite dans les affectations.

## Pièges rookie

| Piège | Réalité |
|---|---|
| « `Clone` = `Copy` » | Non : `Copy` est implicite et gratuit (copie bit à bit) ; `.clone()` est explicite et peut allouer |
| « Passer un `String` par valeur, pas grave » | Si : c'est un move, l'appelant perd la variable |
| « `&String` est le bon paramètre » | Non : `&str` accepte `&String` (déréf) et les littéraux |
| « `&mut` se partage » | Non : un seul `&mut` à la fois, sans `&` concurrente (§13) |
| « Un type contenant `String` peut dériver `Copy` » | Non : tous les champs doivent être `Copy` |
| « `&mut T` est `Copy` » | Non (sinon deux copies d'un accès exclusif) ; `&T` l'est |

## En une ligne

> **En une ligne :** types `Copy` par valeur, non-`Copy` par référence (`&str`, `&T`) : un move transfère la propriété, un emprunt la prête sans la perdre — `Clone` n'est que la copie explicite.
