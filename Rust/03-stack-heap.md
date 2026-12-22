---
tags: [rust, memoire, stack, heap]
---

# 3. Stack vs heap — où vivent les valeurs

**Définition rookie :** la **pile** (*stack*) alloue et libère automatiquement
en LIFO à l'entrée/sortie de chaque bloc ; taille connue à la compilation,
ultra-rapide, ~8 Mo par thread. Le **tas** (*heap*) est la mémoire dynamique
demandée par `Box`, `Vec`, `String` : allouée à l'exécution, libérée quand le
propriétaire meurt (`Drop`).

**Analogie :** la **pile** = le plan de travail d'un cuisinier : on y pose les
ingrédients du plat en cours, on les enlève en fin de recette (ordre LIFO,
place limitée). Le **tas** = l'entrepôt : on y réserve de la place à la
demande, avec un ticket de retrait (`Box`/`Vec`) et on la rend quand le
propriétaire a fini.

Deux zones mémoire, deux comportements.

| | pile (*stack*) | tas (*heap*) |
|---|---|---|
| Allocation | automatique, à l'entrée du bloc | demandée par le code (`Box`, `Vec`, `String`…) |
| Libération | automatique, à la sortie du bloc (`Drop`) | automatique, quand le propriétaire meurt (`Drop`) |
| Taille | connue à la compilation | dynamique |
| Vitesse | très rapide (décalage du pointeur de pile) | plus lent (allocateur, recherche de bloc) |
| Adresse | instable (change au fil des appels) | stable tant que la valeur vit |
| Limite | ~8 Mo par thread (*stack overflow* au-delà) | la RAM disponible |

- Chaque **thread** a sa propre pile ; le tas est partagé — d'où `Arc` ([[11-arc|§11]]).
- Une valeur peut vivre sur la pile et **pointer** vers le tas : une `String`
  stocke sur la pile trois mots (pointeur, longueur, capacité) et son contenu
  UTF-8 sur le tas. `size_of::<String>() == 24` sur 64 bits.
- Un **déplacement** (*move*) d'une `String` ne copie que ces trois mots ; le
  buffer du tas reste au même endroit. Un `.clone()` alloue et **copie** le
  contenu — c'est là que le coût apparaît.
- `Box<T>` : « mets cette valeur sur le tas, je garde un pointeur unique ».
  Utile pour les gros objets, les types récursifs, et pour éviter un
  *stack overflow* sur un gros tableau local.
- `&T` ne dit **rien** sur l'emplacement de `T` : la donnée peut être sur la
  pile ou sur le tas, la référence pointe dessus dans les deux cas.

```rust
let petit = [0u8; 16];                  // 16 octets sur la pile
let gros = Box::new([0u8; 1_000_000]);  // 1 Mo sur le tas, 8 octets (pointeur) sur la pile
```

Erreurs concrètes :
- récursion profonde (parsing, arbres) → pile saturée ; augmenter la pile du
  thread ou passer à une boucle/itérateur ;
- gros tableau local (`[u8; 10_000_000]`) → overflow à l'exécution (le
  compilateur n'avertit que parfois) ;
- enum récursive sans `Box`/`Vec` → taille infinie, refus de compilation.

Rust n'a **pas de ramasse-miettes** : la libération est déterministe, à la fin
du scope du propriétaire (ou au dernier `drop` d'un `Arc`, [[11-arc|§11]]). Performance
prévisible, pas de pauses GC — mais il faut penser en termes de propriété dès
la conception.

## Pièges rookie

| Piège | Réalité |
|---|---|
| « Un GC libère ma mémoire » | Non : `Drop` déterministe en fin de scope |
| « `&T` pointe forcément vers le tas » | Non : pile ou tas selon la donnée |
| « Un gros tableau local est sur le tas » | Non : sur la pile → stack overflow ; `Box`/`Vec` pour le tas |
| « Déplacer un `String` copie son texte » | Non : 3 mots copiés (pointeur, longueur, capacité) ; `.clone()` alloue et copie |
| « `Box::new([0; 1_000_000])` évite la pile » | La valeur est construite avant d'être déplacée ; préférer `vec![0; n].into_boxed_slice()` (§9) |
| « `Rc`/`Arc` copient la donnée » | Non : ils dupliquent un pointeur + un compteur (§10, §11) |

## En une ligne

> **En une ligne :** pile = automatique, rapide, taille fixe (~8 Mo/thread) ; tas = dynamique via `Box`/`Vec`/`String`, libéré de façon déterministe au `Drop` du propriétaire — un move ne copie que les pointeurs, `.clone()` copie le contenu.
