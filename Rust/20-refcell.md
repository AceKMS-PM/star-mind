---
tags: [rust, memoire, refcell, mutabilite, runtime]
---

# 20. RefCell<T> — mutabilité dynamique, vérifiée à l'exécution

**Définition rookie :** `RefCell<T>` est une cellule d'**intériorité**
(*interior mutability*) : elle permet de **modifier** la valeur `T` qu'elle
contient à travers une simple référence partagée `&RefCell<T>` — là où `&T`
interdit normalement toute mutation. Pour cela, `RefCell` garde un
**compteur d'emprunts à l'exécution** : `.borrow()` prête en lecture (plusieurs
à la fois), `.borrow_mut()` prête en écriture (un seul, exclusif). Les règles
sont les mêmes que `&T` / `&mut T`, mais elles ne sont plus vérifiées à la
compilation : une violation provoque un **panic** à l'exécution (ou renvoie
`Err` avec `try_borrow()` / `try_borrow_mut()`).

**Analogie :** une salle de réunion avec un **registre de badges** à
l'accueil. Le compilateur, lui, vérifie les plans avant la construction du
bâtiment (emprunts statiques). Ici, l'architecte ne peut pas savoir à
l'avance combien de personnes viendront ni quand : un **gardien** tient le
compteur à la porte, à l'exécution. Plusieurs badges « lecture » sont
possibles ; un seul badge « travaux » est exclusif ; si quelqu'un demande un
badge incompatible pendant qu'un autre est encore dans la salle, le gardien
**crie** (*panic*). Le badge se rend en quittant la salle (quand le garde
`Ref` / `RefMut` est détruit).

## 20.1 Le problème : muter derrière un `&T`

En Rust, une fonction qui reçoit `&mut T` annonce clairement qu'elle modifie
la valeur, et le **compilateur** vérifie tous les emprunts avant de produire
le binaire ([[13-references|§13]]) :

```rust
let mut total = 0;
total += 1;                 // ok : `let mut`
fn ajouter(x: &mut i32) { *x += 1; }
ajouter(&mut total);        // ok : un seul emprunt exclusif
```

Dès qu'on n'a qu'un `&T` — parce qu'on partage la valeur, parce qu'elle est
derrière un `Rc<T>` ([[10-rc|§10]]) ou parce qu'une méthode prend `&self` — la
mutation directe est refusée :

```rust
fn lire(x: &i32) {
    *x += 1;                // ERROR: cannot assign to `*x`, behind a `&`
}
```

`RefCell<T>` résout ce blocage en déplaçant la vérification **dans le
compteur** : la valeur devient modifiable « de l'intérieur », même derrière
`&T`.

```rust
use std::cell::RefCell;

let x = RefCell::new(0);        // pas besoin de `let mut x`
*x.borrow_mut() = 42;           // emprunt exclusif, le temps de l'expression
println!("{}", *x.borrow());    // 42 — emprunt partagé le temps de l'expression
```

Point clé : `x` n'est **pas** `mut`. C'est le garde renvoyé par `borrow_mut()`
qui doit être `mut` quand on veut écrire à travers lui (`*garde = ...`).

## 20.2 Compile-time vs runtime : la règle d'emprunt déplacée

`RefCell` ne supprime pas la règle « plusieurs `&` **ou** un seul `&mut`,
jamais les deux » : il la vérifie **à l'exécution** au lieu de la compilation.
Un compteur interne suit l'état :

| État courant | `borrow()` | `borrow_mut()` | `try_borrow_mut()` |
|---|---|---|---|
| libre (0 emprunt) | OK (`Ref`) | OK (`RefMut`) | `Ok(RefMut)` |
| partagé (n `Ref`) | OK (n+1) | ❌ panic | `Err(BorrowMutError)` |
| exclusif (1 `RefMut`) | ❌ panic | ❌ panic | `Err(BorrowMutError)` |

```rust
use std::cell::RefCell;

let cell = RefCell::new(vec![1, 2, 3]);
let r1 = cell.borrow();         // emprunt partagé actif
let r2 = cell.borrow();         // ✅ plusieurs lectures possibles
// let m = cell.borrow_mut();   // 💥 panic: already borrowed
drop(r1);
drop(r2);                       // les gardes sont libérés
cell.borrow_mut().push(4);      // ✅ plus aucun emprunt actif
```

**Pourquoi un panic plutôt qu'une erreur de compilation ?** Parce que la
décision dépend du **déroulement à l'exécution** : branches `if`, ordre
d'appels, callbacks, contenu d'une collection… Le compilateur ne peut pas
savoir à l'avance si deux emprunts se chevaucheront. `RefCell` déplace donc le
contrôle au runtime — avec un **coût** (incrément/décrément du compteur à
chaque emprunt) et un **risque** (le programme compile mais peut paniquer).

| | `let mut` / `&mut T` | `RefCell<T>` |
|---|---|---|
| Vérification | à la **compilation** | à l'**exécution** |
| Violation | erreur de compilation | **panic** (ou `Err` avec `try_*`) |
| Coût | zéro | compteur inc/dec à chaque emprunt |
| Structure des emprunts | connue statiquement | peut dépendre du runtime |
| Visibilité | mutation visible dans la signature (`&mut`) | mutation cachée derrière `&self` |
| Threads | selon `Send` / `Sync` | **mono-thread** (`!Sync`) |

## 20.3 Syntaxe et gardes : `borrow`, `borrow_mut`, `try_borrow*`

`RefCell<T>` expose trois familles d'opérations (plus des raccourcis comme
`get_mut(&mut self)` quand on a déjà un accès exclusif, ou `into_inner(self)`
qui consomme la cellule) :

- **`.borrow()`** → `Ref<'_, T>` : emprunt **partagé**. Plusieurs `borrow()`
  simultanés sont permis. Le garde se lit comme `&T` (auto-déréférencement :
  `*g`, `g.len()`, etc.).
- **`.borrow_mut()`** → `RefMut<'_, T>` : emprunt **exclusif**. Le garde se
  modifie comme `&mut T`. La variable qui le porte doit être `mut` pour
  écrire à travers `*` :
  ```rust
  let mut g = cell.borrow_mut();
  *g = nouvelle_valeur;       // remplace tout le T
  // ou : g.push(42);         // méthode via DerefMut
  // ou : (*g).champ = 1;     // champ d'un struct
  ```
- **`.try_borrow()` / `.try_borrow_mut()`** → `Result<Ref<T>, BorrowError>` /
  `Result<RefMut<T>, BorrowMutError>` : au lieu de paniquer, rendent une
  erreur que l'on peut traiter (`match`, `if let`) ou propager avec `?` / `?`
  + conversion ([[05-erreurs-result|§5]], [[12-ok-or|§12]]).
  ```rust
  match cell.try_borrow_mut() {
      Ok(mut g) => *g = nouvelle_valeur,
      Err(_) => eprintln!("emprunt déjà en cours, modification ignorée"),
  }
  ```

**La forme verbeuse typique** — c'est normal, `RefCell` ajoute un garde et un
déréférencement explicite :

```rust
let mut garde = cell.borrow_mut();
*garde = nouvelle_valeur;
// `garde` reste actif jusqu'à sa fin de portée : il faut qu'il libère
// l'emprunt exclusif avant tout autre borrow() / borrow_mut().
```

Le garde `Ref` / `RefMut` n'est pas une copie : c'est un **prêt temporaire**
avec un `Drop` qui décrémente le compteur. Un piège fréquent est de croire
qu'il disparaît à la fin de la ligne ; il vit jusqu'à la fin de sa **portée
lexicale** (ou jusqu'à `drop(garde)`).

## 20.4 Le piège du garde vivant trop longtemps

Comme en emprunt classique, ce qui compte c'est **combien de temps le garde
reste en vie**, pas seulement le moment où il est créé :

```rust
let cell = RefCell::new(vec![1, 2, 3]);

// ❌ Le garde `r` reste vivant jusqu'à la fin du bloc…
let r = cell.borrow();
// … et `borrow_mut` est demandé pendant qu'il existe encore :
// cell.borrow_mut().push(4);   // 💥 panic: already borrowed

// ✅ Forme courte : le garde temporaire meurt à la fin de l'expression
cell.borrow_mut().push(4);

// ✅ Forme explicite : un bloc délimite la durée de l'emprunt
{
    let mut g = cell.borrow_mut();
    g.push(5);
} // g est détruit ici, l'emprunt exclusif est rendu

println!("{:?}", cell.borrow()); // [1, 2, 3, 4, 5]
```

Cas classiques de panic **sans faute apparente** :

- garder `let g = cell.borrow();` dans une variable puis appeler une fonction
  qui fait elle-même `cell.borrow_mut()` (réentrance, callback, méthode
  imbriquée) ;
- itérer sur `cell.borrow()` tout en modifiant la même cellule dans la boucle ;
- deux gardes de sens différents dans la même expression ou la même portée.

Réflexe : **garder les emprunts courts**. Si un conflit est plausible (pas un
bug de programmation), préférer `try_borrow()` / `try_borrow_mut()` pour
transformer le panic en `Result` géré.

**Règle pratique — pas d'emprunt en variable sans `drop` ou sortie de scope :**
un emprunt stocké dans une variable reste actif tant qu'on ne l'a pas rendu
explicitement (`drop(g)`) ou que l'on n'est pas sorti de sa portée. Pour une
modification simple, **modifier directement depuis la donnée** sans garder de
variable :

```rust
// ✅ Directement sur la donnée : le garde temporaire meurt à la fin de la ligne
*cell.borrow_mut() = vec![10, 20];
cell.borrow_mut().push(30);
let n = cell.borrow().len();

// ✅ Plusieurs opérations sous le même emprunt : bloc court, garde libéré en sortie
{
    let mut g = cell.borrow_mut();
    g.push(40);
    g.push(50);
} // g est détruit ici

// ✅ Ou drop explicite si le garde est dans une variable
let g = cell.borrow();
println!("{}", g.len());
drop(g);                  // l'emprunt est rendu ici
```

## 20.5 `Rc<RefCell<T>>` — plusieurs propriétaires, une même donnée mutable

`Rc<T>` seul partage la **propriété** mais ne donne que `&T` : impossible de
modifier la valeur par un `Rc::clone` ([[10-rc|§10]]). En mettant un
`RefCell<T>` **à l'intérieur** du `Rc`, chaque propriétaire obtient un
`&RefCell<T>` et peut donc appeler `.borrow_mut()` : plusieurs `Rc::clone`
peuvent modifier la **même** donnée.

```rust
use std::{cell::RefCell, rc::Rc};

let valeur = Rc::new(RefCell::new(String::from("initial")));
let a = Rc::clone(&valeur);       // même allocation, pas une copie
let b = Rc::clone(&valeur);

a.borrow_mut().push_str(" + a");  // modification via `a`
println!("{}", *b.borrow());       // "initial + a" — `b` voit la même donnée

*b.borrow_mut() = String::from("remplacé par b"); // remplacement via `b`
assert_eq!(valeur.borrow().as_str(), "remplacé par b");
```

Les points à retenir :

- **Une seule donnée** : `Rc::clone` ne duplique pas le `RefCell` ni son
  contenu ; les trois poignées (`valeur`, `a`, `b`) pointent vers le même bloc
  sur le tas, avec `Rc::strong_count(&valeur) == 3`.
- **Mutation visible par tous** : ce que `a` écrit derrière `borrow_mut()`,
  `b` et `valeur` le lisent immédiatement.
- **Pas de mutation simultanée** : les règles d'emprunt restent vérifiées à
  l'exécution, globalement pour tous les propriétaires. Si `a` garde un
  `borrow()`, `b.borrow_mut()` panique ; si `a` garde un `borrow_mut()`, tout
  `borrow()` ou `borrow_mut()` d'un autre propriétaire panique tant que le
  garde n'est pas relâché (`drop` ou fin de portée, §20.4).
- **Mono-thread uniquement** : `Rc` n'est ni `Send` ni `Sync`, et `RefCell`
  est `!Sync` (impossible à partager par `&` entre threads) ; pour plusieurs
  threads, `Arc<Mutex<T>>` / `Arc<RwLock<T>>` ([[23-threads-arc-mutex|§23]]).
- **Cycles** : comme tout `Rc`, un cycle de `Rc<RefCell<...>>` fuit ; utiliser
  `Weak` pour les liens retour ([[10-rc|§10.6]]).

C'est le motif classique de l'**état partagé mutable** en Rust mono-thread :
graphes, arbres, registres de callbacks, caches et closures qui doivent toutes
modifier la même valeur.

## 20.6 Quand l'utiliser : dynamique, pas composant statique

`RefCell` est idéal quand le **besoin de mutation** n'est pas connu
statiquement — quand la structure des emprunts dépend de l'exécution :

- **état partagé mono-thread** : plusieurs poignées doivent modifier la même
  valeur → `Rc<RefCell<T>>` (graphes, arbres, registres de callbacks,
  observateurs, caches, état d'interface) — voir [[10-rc|§10]].
- **méthode `&self` qui doit muter** : un composant reçoit `&self` de
  multiples appelants, mais son état interne change (compteur, cache,
  journal) :
  ```rust
  use std::cell::RefCell;

  struct Compteur {
      total: RefCell<i32>,
  }

  impl Compteur {
      fn new() -> Self {
          Self { total: RefCell::new(0) }
      }

      fn ajouter(&self, n: i32) {      // `&self`, pas `&mut self` !
          *self.total.borrow_mut() += n;
      }

      fn lire(&self) -> i32 {
          *self.total.borrow()
      }
  }
  ```
- **données dynamiques** : graphe dont les liens changent, interpréteur avec
  environnement mutable, machine à états, cache mémoïsé, doubles de test.
- **closures** qui partagent un état mutable dans un même thread
  (`Rc<RefCell<...>>` cloné entre closures, voir [[10-rc|§10]]).

À l'inverse, **ne pas** utiliser `RefCell` pour un **composant statique** ou
une mutation dont le compilateur peut prouver la validité : si `let mut` et
`&mut T` suffisent, ils sont gratuits et l'erreur de compilation vaut mieux
qu'un panic à l'exécution. De même, `RefCell` n'est **pas** thread-safe
(`!Sync`) : pour plusieurs threads, utiliser `Arc<Mutex<T>>` ou
`Arc<RwLock<T>>` ([[23-threads-arc-mutex|§23]]).

## 20.7 `Cell` / `RefCell` / `Mutex` / `RwLock` — le tableau de choix

| | `Cell<T>` | `RefCell<T>` | `Mutex<T>` | `RwLock<T>` |
|---|---|---|---|---|
| Valeur | `Copy` (entier, bool, pointeur…) | tout type `T` | tout type `T` | tout type `T` |
| Accès | `get` / `set` (copie la valeur) | `borrow()` / `borrow_mut()` (gardes) | `lock()` (garde) | `read()` / `write()` |
| Conflit | aucun conflit possible | **panic** (ou `Err` avec `try_*`) | bloque (ou `try_lock`) | bloque |
| Threads | mono-thread (`!Sync`) | mono-thread (`!Sync`) | multi-thread | multi-thread |
| Coût | remplacement simple | compteur runtime | verrou atomique/OS | verrou lecture/écriture |
| Usage typique | compteur, drapeau `Copy` | `Vec`, `String`, struct partagé via `Rc` | état partagé entre threads | lectures fréquentes entre threads |

Pour un simple compteur ou un drapeau `Copy`, `Cell<T>` est plus léger et ne
panique jamais : `cell.set(cell.get() + 1)`. Dès qu'il faut prêter une
référence à une valeur non-`Copy` (`Vec`, `String`, struct), c'est `RefCell`.

## 20.8 Pièges rookie

| Piège | Réalité |
|---|---|
| « `RefCell<T>` supprime les règles d'emprunt » | Non : ce sont les mêmes règles, vérifiées à l'exécution → panic (ou `Err` avec `try_*`) |
| « Il faut écrire `let mut cell = RefCell::new(...)` » | Non : `borrow()` / `borrow_mut()` prennent `&self` ; c'est le **garde** `let mut g = cell.borrow_mut()` qui a besoin de `mut` pour `*g = ...` |
| « `let mut x = cell.borrow_mut(); x = nouvelle_valeur;` remplace le contenu » | Non : `x` est le garde `RefMut<T>`, pas `T` ; écrire `*x = nouvelle_valeur` |
| « Un `borrow()` se termine au point-virgule de la ligne » | Non : le garde vit jusqu'à la fin de sa portée (ou `drop(g)`); garder un `borrow()` puis demander `borrow_mut()` → panic |
| « `RefCell` vérifie les emprunts à la compilation » | Non : il les déplace à l'exécution, avec un coût de compteur et un risque de panic ; `&mut T` vérifie à la compilation |
| « `RefCell` est thread-safe » | Non : `!Sync`, réservé au mono-thread ; pour plusieurs threads : `Arc<Mutex<T>>` / `Arc<RwLock<T>>` (§11) |
| « Les cycles de `Rc<RefCell<T>>` sont libérés automatiquement » | Non : les cycles de `Rc` fuient toujours ; utiliser `Weak` pour les liens retour (§10.6) |
| « `borrow_mut()` ne peut pas paniquer dans du code correct » | Si : un callback, une méthode réentrante ou un garde oublié peut déclencher le conflit à l'exécution ; `try_borrow_mut()` si le conflit est plausible |
| « `RefCell` est toujours mieux que `&mut` » | Non : par défaut `let mut` / `&mut T` (gratuit, erreur à la compilation) ; `RefCell` seulement pour la mutation dynamique derrière `&T` / `Rc` |
| « `borrow()` et `borrow_mut()` dans la même expression, c'est sans risque » | Non : l'ordre d'évaluation et les temporaires peuvent se chevaucher → panic ; séparer en variables/blocs ou copier la valeur d'abord |
| « Chaque `Rc::clone` copie la donnée du `RefCell` » | Non : tous les clones partagent le même `RefCell` (§20.5) ; une modification via l'un est immédiatement vue par les autres |

## 20.9 En une ligne

> **En une ligne :** `RefCell<T>` = mutabilité **à l'exécution** derrière un `&T` : `.borrow()` (plusieurs lectures) et `.borrow_mut()` (un seul, avec `let mut g = cell.borrow_mut(); *g = nouvelle_valeur;`, ou directement `cell.borrow_mut().push(...)` sans garde en variable) déplacent les règles d'emprunt du compilateur vers un compteur runtime — **panic** (ou `try_borrow*`) en cas de conflit, garde à relâcher par `drop` ou fin de portée, `!Sync`, idéal pour l'état dynamique partagé mono-thread : dans `Rc<RefCell<T>>`, plusieurs `Rc::clone` peuvent modifier la même donnée (jamais en même temps), pas pour remplacer `&mut T` statique ni `Mutex` multi-thread.
