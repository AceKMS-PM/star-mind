---
tags: [rust, closures, fn, fnmut, fnonce, fonctions]
---

# 21. Closures et Fn / FnMut / FnOnce — capturer et appeler une fonction

**Définition rookie :** une **closure** est une fonction **anonyme** qui peut
**capturer** des variables de son environnement (les lire, les modifier ou en
prendre possession). En Rust, chaque closure a son propre type anonyme, et le
compilateur choisit les traits qu'elle implémente selon l'usage qu'elle fait
de ses captures :

- **`Fn`** : appelable plusieurs fois, sans modifier ses captures —
  `call(&self, ...)` ;
- **`FnMut`** : appelable plusieurs fois, en pouvant **modifier** ses
  captures — `call_mut(&mut self, ...)` ;
- **`FnOnce`** : appelable **une seule fois**, en consommant la closure —
  `call_once(self, ...)` — c'est le troisième nom que tu cherchais.

Hiérarchie à retenir : `Fn` implique `FnMut`, qui implique `FnOnce`. Une
closure qui ne fait que lire ses captures est donc utilisable partout où
`Fn`, `FnMut` ou `FnOnce` est demandé ; une closure `FnOnce` ne peut pas être
utilisée comme `FnMut` ou `Fn`.

**Analogie :** trois façons d'utiliser un carnet :

- `Fn` = **lire** une recette sans la modifier : on peut la consulter autant
  de fois qu'on veut, même à plusieurs (`&self`) ;
- `FnMut` = un carnet avec un **compteur** qu'on incrémente à chaque usage :
  on peut recommencer, mais il faut être seul à écrire (`&mut self`) ;
- `FnOnce` = un **ticket à usage unique** : on le déchire en l'utilisant,
  impossible de recommencer (`self` consommé).

## 21.1 Syntaxe d'une closure

Une closure s'écrit avec des barres verticales autour des paramètres, puis un
corps (expression ou bloc). Les types des paramètres sont souvent inférés :

```rust
let ajoute_un = |x| x + 1;                 // type inféré depuis l'usage
let ajoute_un = |x: i32| -> i32 { x + 1 }; // types explicites
assert_eq!(ajoute_un(2), 3);

let bonjour = || println!("bonjour");      // aucun paramètre
bonjour();
```

Différence avec `fn` : une closure peut **capturer** ce qui l'entoure ; une
fonction `fn` classique ne capture rien (elle ne voit que ses paramètres et
les éléments globaux / statiques). Le mot-clé **`move`** force la closure à
prendre **possession** (`T`) des variables capturées au lieu de les emprunter
— utile pour retourner une closure, la stocker, ou l'envoyer dans un thread :

```rust
let nom = String::from("Ada");
let saluer = move || println!("bonjour {nom}");
saluer(); // `nom` appartient maintenant à la closure
```

`move` ne veut **pas** dire « `FnOnce` » : il règle seulement la façon dont
les variables sont capturées (par valeur). Le trait implémenté dépend de ce
que le corps fait avec elles (§21.3).

## 21.2 Les trois traits : `Fn`, `FnMut`, `FnOnce`

Ce sont des **traits** de la bibliothèque standard (comme `Display` ou
`Iterator`, voir [[06-traits|§6]]), pas des pointeurs de fonction. Chaque
closure implémente automatiquement ceux que son corps permet :

| Trait | Méthode d'appel | Reçu | Nombre d'appels | Capture typique |
|---|---|---|---|---|
| `Fn` | `call(&self, ...)` | `&self` | illimité | lecture seule (`&T`) |
| `FnMut` | `call_mut(&mut self, ...)` | `&mut self` | illimité (séquentiel) | modifie une capture (`&mut T`) |
| `FnOnce` | `call_once(self, ...)` | `self` | **un seul** | consomme une capture (`T`) |

On utilise la syntaxe d'appel normale `f(...)` ; le compilateur choisit la
méthode (`call`, `call_mut`, `call_once`) selon le trait disponible et le
contexte :

```rust
let lire = || println!("ok");          // Fn
lire();
lire();

let mut total = 0;
let mut ajouter = |x: i32| total += x; // FnMut : capture `total` par &mut
ajouter(2);
ajouter(3);                            // deux appels possibles

let texte = String::from("bonjour");
let consommer = move || drop(texte);   // FnOnce : déplace `texte` hors du corps
consommer();
// consommer(); // ERROR: use of moved value: `consommer` (déjà consommée)
```

**Borne générique : choisir la moins restrictive qui suffit** (c'est-à-dire
accepter le plus de closures possible) :

| Borne | Accepte | Appel | À utiliser quand |
|---|---|---|---|
| `F: FnOnce(...)` | toutes les closures | une fois | un seul appel (`Option::map`, `thread::spawn`) |
| `F: FnMut(...)` | closures `Fn` et `FnMut` | plusieurs fois, peut muter | boucle / état interne (`Iterator::map`, `for_each`) |
| `F: Fn(...)` | closures `Fn` seulement | plusieurs fois, sans muter | rappel partageable, appelable via `&self` |

`Fn` est un **sous-trait** de `FnMut` (lui-même sous-trait de `FnOnce`) :
`trait Fn<Args>: FnMut<Args>` et `trait FnMut<Args>: FnOnce<Args>`. Donc une
closure `Fn` peut être passée à une fonction qui demande `FnMut` ou `FnOnce`,
mais l'inverse est faux.

**`fn` (minuscule) ≠ `Fn` (majuscule) :**

| Forme | Nature | Capture | Coût / dispatch |
|---|---|---|---|
| `fn(i32) -> i32` | pointeur de fonction (type concret) | aucune | pointeur, appel indirect |
| closure | type anonyme unique | possible | générique `F: Fn`, monomorphisation |
| `impl Fn(i32) -> i32` | paramètre / retour générique | possible | statique, zéro coût d'effacement |
| `Box<dyn Fn(i32) -> i32>` | closure effacée sur le tas | possible | allocation + vtable |

## 21.3 Comment le compilateur choisit le trait

C'est le **corps de la closure** qui décide, pas une annotation :

| Ce que fait le corps avec la capture | Capture par défaut | Trait minimal | Appel |
|---|---|---|---|
| lit seulement | `&T` | `Fn` | `f()` avec `let f` |
| modifie | `&mut T` | `FnMut` | `let mut f` ; `f()` emprunte `&mut f` |
| déplace / consomme | `T` | `FnOnce` | `f()` consomme `f` (une seule fois) |

Une closure qui implémente `Fn` implémente aussi `FnMut` et `FnOnce` ; une
closure `FnMut` implémente aussi `FnOnce`. Inversement, une closure `FnOnce`
n'implémente ni `FnMut` ni `Fn`.

```rust
fn repeter<F: FnMut()>(mut f: F, n: usize) { // `mut f` obligatoire pour appeler
    for _ in 0..n {
        f();
    }
}

let mut compteur = 0;
repeter(|| compteur += 1, 3);
assert_eq!(compteur, 3);
```

### `move` ne force pas `FnOnce`

```rust
let message = String::from("bonjour");
let dire = move || println!("{}", message); // capture par valeur, mais lit seulement
dire();
dire(); // ✅ compile : la closure est `Fn`, pas `FnOnce`

let texte = String::from("à consommer");
let consommer = move || drop(texte);        // déplace `texte` hors du corps
consommer();                                // ✅ une seule fois : `FnOnce`
```

## 21.4 Passer, stocker et retourner une closure

- **Paramètre générique** : `fn appliquer<F: Fn(i32) -> i32>(f: F, x: i32) -> i32 { f(x) }`
  ou le sucre `fn appliquer(f: impl Fn(i32) -> i32, x: i32) -> i32`. Chaque
  closure a un type différent : le générique est spécialisé à la compilation
  (monomorphisation, voir [[19-generiques|§19]]).
- **`Box<dyn Fn(...)>`** : à utiliser quand on doit **stocker** des closures
  de types différents dans un même `Vec`, un champ de struct, ou renvoyer une
  closure dont le type ne peut pas être nommé. On paie l'allocation + un appel
  indirect :
  ```rust
  let operations: Vec<Box<dyn Fn(i32) -> i32>> = vec![
      Box::new(|x| x + 1),
      Box::new(|x| x * 2),
  ];
  for op in operations {
      println!("{}", op(5)); // 6 puis 10
  }
  ```
- **Retourner une closure** : `impl Fn(...)` / `impl FnMut(...)` en type de
  retour, avec `move` pour que la closure possède ses captures (sinon elle
  emprunte des variables locales qui vont disparaître) :
  ```rust
  fn compteur() -> impl FnMut() -> usize {
      let mut n = 0;
      move || {
          n += 1;
          n
      }
  }

  let mut c = compteur();
  assert_eq!(c(), 1);
  assert_eq!(c(), 2);
  ```
- **Pointeur `fn`** : pour une fonction sans capture passée comme valeur ou
  stockée dans un tableau / une FFI :
  ```rust
  fn double(x: i32) -> i32 { x * 2 }
  let pointeur: fn(i32) -> i32 = double;
  assert_eq!(pointeur(3), 6);
  ```
  Une closure **sans capture** peut aussi se convertir en pointeur `fn`.

## 21.5 Où on les rencontre (et quel trait est demandé)

- `Option::map(f)` et `Result::map_err(f)` : `f: FnOnce` (un seul appel).
- `unwrap_or_else(f)` : `FnOnce` (appelé seulement si `None` / `Err`).
- `Iterator::map(f)`, `filter(f)`, `for_each(f)` : `FnMut` (appelé pour
  chaque élément ; peut maintenir un état). Détail des adaptateurs et de la
  paresse au [[22-iterators|§22]].
- `slice::sort_by_key(f)` / `sort_by(f)` : `FnMut` (comparaison répétée).
- `thread::spawn` avec une closure `move` : `FnOnce() -> T + Send + 'static` — la closure
  est **possédée** par le nouveau thread et exécutée une fois ; `move` est
  indispensable pour emporter ses données (voir `Arc` et `Mutex`,
  [[23-threads-arc-mutex|§23]]).
- **closures + état partagé mono-thread** : `Rc<RefCell<T>>` cloné dans
  plusieurs closures, chacune pouvant modifier la même valeur
  ([[20-refcell|§20]]) :
  ```rust
  use std::{cell::RefCell, rc::Rc};

  let compteur = Rc::new(RefCell::new(0));
  let incrementer = {
      let compteur = Rc::clone(&compteur);
      move || *compteur.borrow_mut() += 1
  };

  incrementer();
  incrementer();
  assert_eq!(*compteur.borrow(), 2);
  ```

## 21.6 Pièges rookie

| Piège | Réalité |
|---|---|
| « `FnOnce` est le trait des closures, `Fn` celui des fonctions » | Non : toutes les closures implémentent au moins `FnOnce` ; `Fn` / `FnMut` / `FnOnce` décrivent l'usage des captures (lire / modifier / consommer), pas le fait d'être une closure ou une `fn` |
| « `move` force la closure à être `FnOnce` » | Non : `move` force la capture par valeur (possession) ; si le corps ne fait que lire, la closure reste `Fn` (appelable plusieurs fois) ; `FnOnce` seulement si le corps déplace/consomme une capture |
| « Une closure `FnMut` s'appelle sans `mut` » | Non : l'appel emprunte `&mut self` ; il faut `let mut f = ...` (et `mut f` dans un paramètre générique `F: FnMut`) |
| « On peut appeler une `FnOnce` deux fois » | Non : le premier appel consomme la closure (`self`), le second ne compile pas (*use of moved value*) |
| « `fn` et `Fn` sont synonymes » | Non : `fn(i32) -> i32` est un pointeur de fonction sans capture ; `Fn` est un trait implémenté par les closures et les fonctions ; `fn` implémente `Fn` / `FnMut` / `FnOnce` |
| « Une closure `Fn` est forcément `Send` / `Sync` » | Non : `Fn` ne dit rien sur les threads ; pour traverser un thread, ajouter `+ Send + Sync` selon l'usage et capturer avec `move` |
| « `Box<dyn Fn>` est gratuit » | Non : allocation sur le tas + vtable + appel indirect ; préférer `impl Fn` / `F: Fn` quand le type est connu ; `Box<dyn Fn>` pour stocker des closures hétérogènes ou dans un champ |
| « Une closure capture toujours par copie » | Non : elle emprunte (`&T` ou `&mut T`) selon l'usage ; `move` force la prise de possession (`T`), pas une copie profonde si le type n'est pas `Copy` |
| « On peut retourner une closure qui emprunte une variable locale » | Non : il faut `move` pour qu'elle possède ses captures, sinon erreur de durée de vie ; voir l'exemple `compteur` (§21.4) |
| « Une closure `Fn` ne peut pas être passée là où `FnMut` est demandé » | Faux : `Fn` est un sous-trait de `FnMut`, donc une closure `Fn` satisfait aussi `FnMut` et `FnOnce` ; l'inverse est faux |
| « `FnOnce` est le trait le plus restrictif » | Non : c'est le plus permissif (toutes les closures l'implémentent) ; `Fn` est le plus restrictif (seulement celles qui ne mutent pas) |

## 21.7 En une ligne

> **En une ligne :** une closure capture son environnement et implémente `Fn` (lecture, appel illimité via `&self`), `FnMut` (mutation, appel illimité via `&mut self`) ou `FnOnce` (consommation, un seul appel via `self`) — `Fn` implique `FnMut` qui implique `FnOnce` ; `move` force la capture par valeur sans changer le trait ; `fn` est un pointeur sans capture, `Fn` / `FnMut` / `FnOnce` sont des traits ; accepter la borne la moins restrictive qui suffit.
