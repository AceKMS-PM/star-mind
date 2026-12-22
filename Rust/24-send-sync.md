---
tags: [rust, threads, send, sync, concurrence, traits]
---

# 24. Send et Sync — les traits marqueurs de la concurrence

**Définition rookie :** `Send` et `Sync` sont deux **traits marqueurs** :
ils n'ont aucune méthode et servent seulement à donner une information au
compilateur. `Send` autorise le **transfert de propriété** d'une valeur vers
un autre thread ; `Sync` autorise le **partage d'une référence** `&T` entre
threads. Le compilateur les implémente **automatiquement** (auto traits) pour
un type dont tous les champs les implémentent, et s'en sert pour refuser à la
compilation les partages qui pourraient provoquer une **course de données**
(*data race*).

**Analogie :** `Send` = le **déménagement** : puis-je emporter ce meuble dans
une autre pièce ? `Sync` = la **salle de lecture** : plusieurs personnes
peuvent-elles recevoir une clé de la même salle et y lire en même temps sans
se gêner ? Un meuble peut être déménageable (`Send`) sans être lisible par
plusieurs personnes à la fois (`!Sync`) ; une salle de coffres avec serrure
(`Mutex<T>`) est partageable (`Sync`) parce que l'accès y est sérialisé.

## 24.1 Pourquoi deux traits ?

Le compilateur Rust interdit les **courses de données** : deux threads
accèdent à la même mémoire, au moins un écrit, sans synchronisation. Deux
situations différentes sont à distinguer :

| Situation | Ce qui est transféré | Trait requis |
|---|---|---|
| Déplacer une valeur dans un thread | la **propriété** de `T` | `T: Send` |
| Partager une valeur entre threads | une **référence** `&T` | `T: Sync` |

- `Send` = « je peux donner cette valeur à un autre thread » (comme un `move`
  dans `thread::spawn`).
- `Sync` = « je peux prêter `&T` à plusieurs threads en même temps » ; c'est
  équivalent à `&T: Send`.

```rust
use std::thread;

let donnees = vec![1, 2, 3]; // Vec<i32> est Send
let handle = thread::spawn(move || donnees.iter().sum::<i32>());
assert_eq!(handle.join().unwrap(), 6);
```

`Send` n'implique pas `Sync`, et inversement :

- `Cell<T>` et `RefCell<T>` sont `Send` (si `T: Send`) mais **pas `Sync`** :
  on peut les déplacer dans un thread, pas les partager par `&`.
- `MutexGuard<'_, T>` n'est **pas `Send`** mais peut être `Sync` (si
  `T: Sync`) : il reste lié au thread qui détient le verrou.

## 24.2 Définitions et équivalences

| Trait | Formulation | Question |
|---|---|---|
| `Send` | `T: Send` | puis-je transférer la propriété de `T` à un autre thread ? |
| `Sync` | `T: Sync` | puis-je partager `&T` entre plusieurs threads ? |

Règles à retenir :

- `T: Sync` **équivaut** à `&T: Send`.
- `&T` est `Send` et `Sync` si `T: Sync`.
- `&mut T` est `Send` si `T: Send`, et `Sync` si `T: Sync`.
- `Send` et `Sync` sont des **auto traits** : un struct est `Send` si tous ses
  champs le sont, `Sync` si tous ses champs le sont ; idem pour les enums.
- Ce sont aussi des **unsafe traits** : les implémenter à la main
  (`unsafe impl Send for ...`) est une promesse que le code respecte les
  invariants de concurrence.

## 24.3 Auto traits : comment le compilateur décide

Le compilateur dérive `Send` et `Sync` **par composition** : un type est
`Send` si tous ses champs sont `Send`, `Sync` si tous ses champs sont `Sync`.
Les enums suivent la même règle sur toutes leurs variantes ; les types
génériques comme `Box<T>`, `Vec<T>` ou `Option<T>` propagent les contraintes
de `T`.

```rust
use std::rc::Rc;
use std::sync::Mutex;

struct Config {
    nom: String,
    port: u16,
} // Send + Sync : String et u16 le sont

struct CacheLocal {
    valeurs: Rc<Vec<u8>>,
} // !Send et !Sync : Rc l'est aussi

struct EtatPartage {
    compteur: Mutex<u64>,
} // Send + Sync : Mutex<u64> l'est

fn exige_send<T: Send>() {}
fn exige_sync<T: Sync>() {}

exige_send::<Config>();
exige_sync::<Config>();
exige_send::<EtatPartage>();
exige_sync::<EtatPartage>();
// exige_send::<CacheLocal>(); // ERROR: Rc<Vec<u8>> n'est pas Send
```

Conséquence : un seul champ `Rc<T>` ou `RefCell<T>` contamine tout le type :

- `Rc<T>` est `!Send` et `!Sync` → tout struct qui en contient un l'est aussi.
- `RefCell<T>` est `Send` (si `T: Send`) mais `!Sync` → le struct peut être
  déplacé dans un thread, mais pas partagé par `&`.
- `Mutex<T>` est `Send + Sync` si `T: Send` → il rétablit la synchronisation.

## 24.4 Table des types courants

| Type | `Send` | `Sync` | Pourquoi |
|---|---|---|---|
| `i32`, `bool`, `String` | oui | oui | valeurs sans partage non synchronisé |
| `Vec<T>`, `Box<T>`, `Option<T>` | oui si `T: Send` | oui si `T: Sync` | possèdent `T` |
| `&T` | oui si `T: Sync` | oui si `T: Sync` | partager `&T` revient à partager `T` |
| `&mut T` | oui si `T: Send` | oui si `T: Sync` | transfert de propriété / lecture partagée |
| `Rc<T>` | non | non | compteur de références non atomique |
| `Arc<T>` | oui si `T: Send + Sync` | oui si `T: Send + Sync` | compteur atomique, mais `&T` partagé |
| `Cell<T>` | oui si `T: Send` | non | mutation intérieure non synchronisée |
| `RefCell<T>` | oui si `T: Send` | non | emprunts vérifiés à l'exécution, non synchronisés |
| `UnsafeCell<T>` | oui si `T: Send` | non | primitive de mutation intérieure |
| `Mutex<T>` | oui si `T: Send` | oui si `T: Send` | le verrou sérialise l'accès |
| `RwLock<T>` | oui si `T: Send` | oui si `T: Send + Sync` | plusieurs lecteurs simultanés |
| `MutexGuard<'_, T>` | non | oui si `T: Sync` | lié au thread qui tient le verrou |
| `RwLockReadGuard` / `RwLockWriteGuard` | non | oui si `T: Sync` | idem, libère le verrou au `Drop` |
| `mpsc::Sender<T>` | oui si `T: Send` | oui si `T: Send` | émetteurs clonables et partageables |
| `mpsc::Receiver<T>` | oui si `T: Send` | non | un seul consommateur |
| `*const T`, `*mut T` | non | non | pas de garantie de synchronisation |
| `PhantomData<T>` | oui si `T: Send` | oui si `T: Sync` | transmet les propriétés de `T` |
| `AtomicUsize`, `AtomicBool`… | oui | oui | opérations atomiques |

## 24.5 Où le compilateur les exige

| API | Contrainte | Ce que ça implique |
|---|---|---|
| `thread::spawn(f)` | `F: FnOnce() -> T + Send + 'static`, `T: Send + 'static` | la closure et sa valeur de retour peuvent traverser un thread ; pas d'emprunt local |
| `thread::scope` + `s.spawn(f)` | `F: FnOnce() -> T + Send`, `T: Send` | emprunts locaux possibles, mais **toujours `Send`** |
| `Arc<T>` | `Send` et `Sync` si `T: Send + Sync` | partager `&T` entre threads exige `T: Sync` |
| `Mutex<T>` | `Send` et `Sync` si `T: Send` | le verrou rend un `T` non `Sync` partageable |
| `tokio::spawn` / futures | future `Send + 'static` | aucun `Rc`, `RefCell`, `MutexGuard` tenu à travers un `.await` |

Quelques conséquences pratiques :

- `thread::scope` **ne relâche pas** l'exigence `Send` : il retire seulement
  `'static`. Un `Cell` capturé par référence reste refusé (car `&Cell` n'est
  pas `Send`), un `Rc` capturé par valeur aussi.
- `Arc<RefCell<T>>` ne compile pas entre threads : `RefCell` est `!Sync`, donc
  `Arc<RefCell<T>>` n'est pas `Send`. Utiliser `Arc<Mutex<T>>` ou
  `Arc<RwLock<T>>` ([[23-threads-arc-mutex|§23]]).
- En async, garder un `MutexGuard` de `std::sync::Mutex` à travers un
  `.await` rend le future `!Send` ; libérer le verrou avant le point d'attente
  ou utiliser un mutex async (`tokio::sync::Mutex`).

```rust
use std::cell::Cell;
use std::thread;

fn main() {
    let compteur = Cell::new(0);
    thread::scope(|s| {
        s.spawn(|| compteur.set(1));
        // ERROR: `&Cell<i32>` cannot be sent between threads safely
    });
}
```

## 24.6 Implémenter ou refuser `Send` / `Sync`

### Refuser : `PhantomData`

Les implémentations négatives (`impl !Send for MonType {}`) ne sont pas
stables pour les types utilisateur. Pour rendre un type volontairement
`!Send` / `!Sync`, on ajoute un champ marqueur zéro-coût :

```rust
use std::marker::PhantomData;
use std::rc::Rc;

struct InterditAuxThreads {
    valeur: i32,
    _marqueur: PhantomData<Rc<()>>, // !Send + !Sync, sans donnée réelle
}
```

`PhantomData<Rc<()>>` n'occupe aucune place à l'exécution ; il ne sert qu'à
transmettre les propriétés de `Rc` au type englobant.

### Autoriser : `unsafe impl`

À l'inverse, on peut **forcer** `Send` ou `Sync` avec `unsafe impl` quand on
encapsule une ressource brute (`*mut T`, handle FFI) et qu'on garantit
soi-même la synchronisation :

```rust
struct IdentifiantBrut(*mut u8);

// Promesse à ne faire que si le type ne donne jamais accès au pointeur
// sans synchronisation (ou si l'API FFI garantit qu'il est thread-safe).
// unsafe impl Send for IdentifiantBrut {}
// unsafe impl Sync for IdentifiantBrut {}
```

En pratique, on écrit rarement `unsafe impl` soi-même : on compose plutôt avec
`Arc`, `Mutex`, `RwLock` ou les types atomiques (`AtomicUsize`, `AtomicBool`…).
Une implémentation `unsafe impl Send` ou `Sync` erronée provoque des
**data races**, donc un comportement indéfini.

## 24.7 Pièges rookie

| Piège | Réalité |
|---|---|
| « `Send` et `Sync` sont synonymes » | Non : `Send` = transférer la propriété ; `Sync` = partager `&T` ; `Cell`, `RefCell` et `Receiver` sont `Send` mais `!Sync`, `MutexGuard` est `!Send` mais peut être `Sync` |
| « Un type `Sync` est forcément `Send` » | Non : les deux traits sont indépendants ; `MutexGuard` est `!Send` et peut être `Sync` |
| « `Send` garantit que le programme est thread-safe » | Non : c'est une garantie de non-course sur la mémoire ; un `Mutex` peut deadlock, et une logique mal ordonnée reste fausse |
| « `thread::scope` accepte les types `!Send` » | Non : il retire `'static`, pas `Send` ; `Rc` ou `&Cell` restent refusés |
| « `RefCell` est `!Send` » | Non : `RefCell<T>` est `Send` si `T: Send`, mais `!Sync` ; on peut le déplacer dans un thread, pas le partager |
| « `Arc<T>` rend n'importe quel `T` partageable » | Non : `Arc<T>` n'est `Send` et `Sync` que si `T: Send + Sync` ; `Arc<RefCell<T>>` ne passe pas |
| « `Mutex<T>` exige `T: Sync` » | Non : `Mutex<T>` est `Send + Sync` si `T: Send` ; c'est justement son rôle de rendre un `T` non `Sync` partageable |
| « `Rc` peut être envoyé dans un thread si on ne le clone pas » | Non : `Rc<T>` est `!Send` à cause de son compteur non atomique ; le compilateur refuse |
| « `unsafe impl Send` est anodin » | Non : c'est une promesse de sûreté ; une implémentation fausse provoque des data races, donc un comportement indéfini |
| « `impl !Send` est disponible partout » | Non : les implémentations négatives ne sont pas stables pour les types utilisateur ; utiliser `PhantomData<Rc<()>>` |
| « Un future async est toujours `Send` » | Non : il l'est si toutes les valeurs conservées à travers un `.await` le sont ; `Rc`, `RefCell` et `MutexGuard` le rendent `!Send` |
| « `MutexGuard` peut être déplacé dans un autre thread » | Non : il est `!Send` ; le verrou doit être libéré dans le thread qui l'a acquis |
| « `Sync` veut dire immuable » | Non : `Mutex<T>` et `AtomicUsize` sont `Sync` tout en permettant une mutation synchronisée |
| « `Send` et `Sync` se vérifient à l'exécution » | Non : tout est vérifié à la compilation ; ces traits n'ont aucun coût d'exécution en eux-mêmes |

## 24.8 En une ligne

> **En une ligne :** `Send` autorise le transfert de propriété vers un autre thread, `Sync` autorise le partage de `&T` entre threads (`T: Sync` équivaut à `&T: Send`) ; ce sont des auto traits vérifiés à la compilation et dérivés des champs — `Rc` et `RefCell` bloquent le partage, `Mutex` et `RwLock` le sécurisent, et `Arc<T>` n'est `Send + Sync` que si `T` l'est déjà.
