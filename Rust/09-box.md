---
tags: [rust, memoire, box]
---

# 9. Box<T> — propriété unique et allocation sur le tas

**Définition rookie :** `Box<T>` est le pointeur intelligent le plus simple :
il **possède seul** une valeur stockée sur le **tas** (*heap*) et la libère
quand il sort du scope. Pas de compteur, pas de partage — juste un
propriétaire unique et une adresse. Trois usages : déplacer une valeur sur le
tas, éviter qu'un gros objet encombre la pile, et surtout rendre possible une
**structure récursive** (une valeur qui contient un autre exemplaire de son
propre type).

**Analogie :** un **carton de déménagement** avec un seul propriétaire. La
valeur est rangée dans le carton sur le tas ; la variable `Box` n'est que
l'**étiquette-adresse** collée sur le carton (8 octets sur 64 bits). Quand
l'étiquette disparaît (fin de scope), on jette le carton et son contenu —
personne d'autre ne le réclame. Pas de colocataire, pas de compteur de clés :
un seul propriétaire, comme une variable normale.

## 9.1 Pourquoi `Box<T>` ? — les trois cas

1. **Déplacer une valeur sur le tas** (gros objets, éviter le *stack
   overflow*) :
   ```rust
   let petit = 42i32;                  // 4 octets sur la pile
   let sur_tas = Box::new(42i32);      // 4 octets sur le tas + 8 octets (pointeur) sur la pile
   assert_eq!(*sur_tas, 42);           // `*` déréférence pour lire la valeur
   ```
2. **Structure récursive** — une `enum` ou `struct` qui contient un exemplaire
   d'elle-même doit passer par un pointeur de taille connue (sinon le
   compilateur refuse : taille infinie).
3. **Trait object** — `Box<dyn Trait>` possède une valeur de type concret
   effacé, dispatch dynamique (cf. [[19-generiques|§19]]).

## 9.2 Structures récursives — le cas d'école

Rust doit connaître la taille de chaque type **à la compilation**. Une liste
chaînée qui contient une liste chaînée a une taille infinie :

```rust
// ❌ ERROR[E0072]: recursive type `List` has infinite size
enum List {
    Cons(i32, List),
    Nil,
}

// ✅ La récursion passe par un `Box` : taille fixe (un pointeur, 8 octets)
enum List {
    Cons(i32, Box<List>),
    Nil,
}
```

Même principe pour un arbre :

```rust
struct Node {
    value: i32,
    left: Option<Box<Node>>,
    right: Option<Box<Node>>,
}
```

Un exemple complet qui se parcourt (pattern matching + auto-déréférencement,
[[13-references|§13]]) :

```rust
enum Tree {
    Leaf,
    Node { value: i32, left: Box<Tree>, right: Box<Tree> },
}

impl Tree {
    fn sum(&self) -> i32 {
        match self {
            Tree::Leaf => 0,
            Tree::Node { value, left, right } => value + left.sum() + right.sum(),
        }
    }
}

let arbre = Tree::Node {
    value: 2,
    left: Box::new(Tree::Node {
        value: 1,
        left: Box::new(Tree::Leaf),
        right: Box::new(Tree::Leaf),
    }),
    right: Box::new(Tree::Leaf),
};
assert_eq!(arbre.sum(), 3);
```

Autre bénéfice concret : **réduire la taille d'une enum** quand un variant
est beaucoup plus gros que les autres. La taille d'une enum = celle de son
plus gros variant ; boxer le gros variant ramène l'enum à la taille d'un
pointeur :

```rust
enum Message {
    Quit,
    Text(String),
    Gros([u8; 4096]),           // toute l'enum fait ≥ 4 Ko
}

enum Message {
    Quit,
    Text(String),
    Gros(Box<[u8; 4096]>),      // l'enum ne fait plus que la taille d'un pointeur
}
```

## 9.3 Single ownership — pas de partage

- `Box<T>` possède `T` comme une variable nue : **move semantics**. Après
  `let b = a;`, `a` n'est plus utilisable (pas de compteur, pas de copie).
- `b.clone()` est un **clone profond** du `T` (exige `T: Clone`) — pas un
  partage du pointeur. Pour partager sans copier : `Rc` ([[10-rc|§10]]) ou `Arc` ([[11-arc|§11]]).
- `Box<T>` implémente `Deref` **et** `DerefMut` : comme il est seul
  propriétaire, il peut donner `&mut T` — `*b += 1` et `b.push_str(...)`
  fonctionnent directement ([[13-references|§13]]).
- Libération **automatique et déterministe** à la fin du scope (`Drop`), comme
  tout propriétaire. `Box<T>` est `Send` / `Sync` si `T` l'est.
- `Box<T>` sert aussi à sortir un pointeur vers du code C (`Box::into_raw` /
  `Box::from_raw`, `unsafe`) ou à fuiter volontairement (`Box::leak`).

## 9.4 Box / Rc / Arc — qui possède quoi

| | `Box<T>` | `Rc<T>` | `Arc<T>` |
|---|---|---|---|
| Propriétaires | **1** | plusieurs | plusieurs |
| Compteur | aucun | non atomique | atomique |
| Threads | si `T: Send` | **non** (`!Send`) | oui (`T: Send + Sync`) |
| Clone | copie profonde (`T: Clone`) | partage le pointeur | partage le pointeur |
| Mutabilité via `*` | oui (`&mut T`) | non (`&T` seul) | non (`&T` seul ; `Mutex` pour muter) |
| Coût | pointeur seul | pointeur + inc/dec | pointeur + inc/dec atomique |

## 9.5 Pièges rookie

| Piège | Réalité |
|---|---|
| « `Box<T>` = pointeur C, on peut copier l'adresse » | Non : **propriétaire unique** ; `let b = a;` déplace et invalide `a` |
| « `Box::new` crée toujours la valeur sur le tas » | La valeur est construite **avant** d'être déplacée ; pour un gros tableau, `vec![0u8; 1_000_000].into_boxed_slice()` évite la pile |
| « `b.clone()` copie juste l'adresse » | Non : clone **profond** du `T` (exige `T: Clone`). Partager sans copier → `Rc` (§10) ou `Arc` (§11) |
| « `Box` rend `T` immuable » | Non : propriétaire unique → `DerefMut`, `*b` est modifiable |
| « Une liste chaînée se déclare directement récursive » | Il faut un pointeur (`Box`, `Option<Box<Node>>`), sinon `E0072` : taille infinie |
| « `Box` = allocation manuelle à libérer » | `Drop` automatique en fin de scope, comme pour toute variable |
| « `Box<dyn Trait>` est un générique » | Non : dispatch **dynamique** (vtable), cf. §19 |
| « `Box` est plus rapide que `T` inline » | Non : une indirection de plus. Il sert la flexibilité (taille fixe, récursion, gros objet) |

## 9.6 En une ligne

> **En une ligne :** `Box<T>` = **propriété unique** sur le tas — un pointeur de taille fixe (8 octets) vers une valeur `T` qu'il libère à sa mort ; sert à déplacer un gros objet sur le tas, réduire la taille d'un enum, et rendre possible une **structure récursive** (liste, arbre), sans compteur ni partage.
