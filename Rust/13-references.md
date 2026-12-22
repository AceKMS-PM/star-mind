---
tags: [rust, references, borrow]
---

# 13. Références, emprunts et sucre syntaxique du point

**Définition rookie :** `&T` est une **référence empruntée** : elle donne
accès à une valeur sans en prendre la propriété. `&mut T` permet de la
modifier, mais seule et exclusivement. Le *borrow checker* vérifie qu'aucune
référence ne survit à sa donnée et qu'on a soit plusieurs `&`, soit un seul
`&mut`, jamais les deux.

**Analogie :** le **badge visiteur** : `&T` = badge lecture seule (plusieurs
personnes peuvent regarder en même temps) ; `&mut T` = badge « travaux »
exclusif (un seul à la fois, et personne ne lit pendant ce temps). Le badge
expire avant que la salle soit fermée ou déménagée.

- `v = valeur` (sans `Copy`, cf. [[07-copy-reference|§7]]) → `v` est le **propriétaire** de la
  donnée.
- `r = &v` (ou `&mut v`) → `r` contient l'**adresse mémoire** de `v`, pas une
  copie de la valeur. C'est une référence : le compilateur garantit qu'elle
  reste toujours valide (contrairement à un pointeur C brut, cf.
  CONCEPTS_CLANG.md §4). Une référence ne peut pas survivre à sa donnée — le
  vérificateur d'emprunts (*borrow checker*) le garantit à la compilation
  (version vérifiée à l'exécution : [[20-refcell|§20]]).
- `*r` → **déréférencement** : accède directement à la valeur située à cette
  adresse, nécessaire pour la lire ou la remplacer avec `=`.

Le point `.` est du sucre syntaxique, mais il agit **dans les deux sens**, pas
seulement en déréférençant :
- **Auto-déréférencement** : `r.champ` / `r.methode()` devient
  `(*r).champ` / `(*r).methode()` — évite d'écrire l'astérisque à chaque accès.
- **Auto-référencement** : à l'appel d'une méthode, le compilateur ajoute
  automatiquement `&`, `&mut`, ou `*` selon ce qu'exige la signature (`&self`,
  `&mut self`, ou `self`) — c'est pour ça que `vec.push(x)` s'écrit pareil que
  `vec` soit `Vec<T>` ou `&mut Vec<T>` : le `.` s'ajuste automatiquement des
  deux côtés.

Ce mécanisme (regroupé sous le nom *auto-ref/auto-deref*) ne se limite pas
aux références `&`/`&mut` : tout type qui implémente le trait `Deref`
(`Box<T>`, `Rc<T>`, `Arc<T>` — cf. [[11-arc|§11]]) en bénéficie aussi via `.`, ce qui
explique qu'on appelle des méthodes de `T` directement sur un `Arc<T>` sans
jamais écrire `(*arc).methode()`.

Règles d'emprunt à retenir : à un instant donné, soit **plusieurs `&`**, soit
**un seul `&mut`** — jamais les deux mélangés sur la même donnée. C'est ce qui
rend les data races impossibles sans verrou.

## Pièges rookie

| Piège | Réalité |
|---|---|
| « Une référence = un pointeur C » | Non : elle ne peut pas pendre ; la durée de vie est vérifiée à la compilation |
| « On peut avoir `&` et `&mut` en même temps » | Non : le borrow checker refuse (sauf champs/portées disjoints) |
| « `*r` modifie la référence » | `*r` atteint la valeur pointée ; pour changer de cible, `&mut` |
| « Il faut écrire `(*r).champ` » | Non : auto-déréférencement / auto-référencement via `.` (ci-dessus) |
| « `&mut T` est `Copy` » | Non (deux copies d'un accès exclusif) ; `&T` l'est |
| « Retourner une référence vers une variable locale » | Impossible : le compilateur refuse (durée de vie) |

## En une ligne

> **En une ligne :** `&T` = accès partagé (plusieurs à la fois), `&mut T` = accès exclusif (un seul, sans `&` concurrent) — le borrow checker garantit durée de vie et absence de data race à la compilation.
