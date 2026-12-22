---
tags: [rust, threads, arc, mutex, concurrence, send, sync]
---

# 23. Threads, Arc et Mutex — concurrence et état partagé

**Définition rookie :** un **thread** est un flux d'exécution lancé en
parallèle du thread principal avec `thread::spawn`. Comme chaque thread peut
survivre à la fonction qui l'a créé, les données qu'il utilise doivent être
possédées (`move`) ou vivre assez longtemps (`thread::scope`). Pour partager
une donnée entre threads :

- **`Arc<T>`** partage la **propriété** (compteur de références atomique) —
  lecture seule via `&T` ;
- **`Mutex<T>`** protège l'**accès mutable** : un seul thread détient le verrou
  à la fois, les autres attendent ;
- **`Arc<Mutex<T>>`** combine les deux : plusieurs threads possèdent le même
  verrou et donc le même état mutable.

Le compilateur vérifie tout ça à la compilation avec les traits marqueurs
**`Send`** (transférer la propriété à un autre thread) et **`Sync`** (partager
une référence `&T` entre threads).

**Analogie :** un **compte bancaire** partagé entre plusieurs guichets.
`Arc` = plusieurs guichets pointent vers le même compte (ils ont chacun une clé
du local, pas une copie du compte) ; `Mutex` = le **verrou de la salle des
coffres** : un seul guichet peut entrer et modifier le solde à la fois, les
autres font la queue. `Arc<Mutex<T>>` = le local partagé avec sa serrure. Un
**canal `mpsc`** = le passe-plat : on ne partage pas le compte, on envoie des
ordres à un seul guichet qui les traite.

## 23.1 Créer un thread — `thread::spawn`

`thread::spawn` prend une closure et renvoie un **`JoinHandle<T>`** : un ticket
qui permet d'attendre la fin du thread et de récupérer sa valeur de retour.

```rust
use std::thread;

let handle = thread::spawn(|| {
    println!("bonjour depuis un thread");
});

handle.join().unwrap(); // attend la fin du thread
```

- Les threads tournent **en même temps** : l'ordre d'affichage et l'entrelacement
  ne sont pas garantis. `join()` bloque jusqu'à la fin du thread.
- La closure passée à `spawn` doit être **`FnOnce() -> T + Send + 'static`** et
  le type de retour `T` doit être **`Send + 'static`** (voir §23.7).
- Si le thread **panique**, le panic est contenu dans ce thread : `join()`
  renvoie `Err(...)` et le thread principal peut continuer.

```rust
use std::thread;

let handle = thread::spawn(|| {
    panic!("boum");
});

assert!(handle.join().is_err()); // le panic est rattrapé côté join
```

- Si on laisse tomber le `JoinHandle` sans `join()`, le thread devient
  **détaché** : il continue en arrière-plan, et si le thread principal termine,
  le processus s'arrête sans l'attendre.

## 23.2 `move`, `'static` et `thread::scope`

Sans `move`, une closure **emprunte** les variables locales. Or un thread peut
vivre plus longtemps que la fonction qui l'a créé : le compilateur exige donc
`'static`. Le mot-clé **`move`** règle ça en transférant la **propriété** des
variables capturées dans la closure :

```rust
use std::thread;

let donnees = vec![1, 2, 3];
let handle = thread::spawn(move || {
    let somme: i32 = donnees.iter().sum();
    somme
});

let resultat = handle.join().unwrap();
assert_eq!(resultat, 6);
```

- Après le `spawn`, `donnees` appartient au thread : impossible de l'utiliser
  dans le thread principal (sauf si le type est `Copy`).
- Pour **partager** une donnée entre plusieurs threads, on ne clone pas la
  donnée : on clone un `Arc` (un pointeur) avant chaque `spawn` (§23.3).
- `move` déplace aussi une closure qui capture une **référence** : si on
  capture `&donnees`, la référence doit vivre assez longtemps — d'où l'erreur
  classique « closure may outlive the current function » sans `'static`.

**`thread::scope`** (Rust 1.63+) permet d'emprunter des variables locales sans
`'static` : le scope garantit que tous les threads créés à l'intérieur sont
**rejoints avant de rendre la main**.

```rust
use std::thread;

let donnees = vec![1, 2, 3];
let somme = thread::scope(|s| {
    let handle = s.spawn(|| donnees.iter().sum::<i32>());
    handle.join().unwrap()
});
assert_eq!(somme, 6);
```

Ici la closure emprunte `donnees` par référence, sans `move` ni `'static` :
c'est le scope qui garantit que `donnees` reste vivant assez longtemps.

## 23.3 `Arc<T>` — partager la propriété entre threads

Rappel du [[11-arc|§11]] : `Arc<T>` (*Atomically Reference Counted*) est le
`Rc<T>` multi-thread. Chaque `Arc::clone(&x)` incrémente un compteur
**atomique** et renvoie une nouvelle poignée vers la **même** valeur ; la
dernière poignée libère la valeur. `Arc<T>` ne donne que des `&T` : il ne rend
pas `T` modifiable.

```rust
use std::sync::Arc;
use std::thread;

let config = Arc::new(vec![1, 2, 3]);
let mut handles = Vec::new();

for _ in 0..3 {
    let config = Arc::clone(&config); // clone la poignée, pas le Vec
    handles.push(thread::spawn(move || config.iter().sum::<i32>()));
}

for h in handles {
    assert_eq!(h.join().unwrap(), 6);
}
```

- `Arc::clone(&config)` est **superficiel** : pointeur + compteur atomique.
  `(*config).clone()` copierait réellement le `Vec`.
- `Arc<T>` est `Send + Sync` seulement si `T: Send + Sync` ; il ne rend pas
  `T` magiquement thread-safe.
- `Rc<T>` est refusé à la compilation dans un thread (`Rc` n'est pas `Send`) :
  son compteur non atomique provoquerait des courses. Voir [[10-rc|§10]].

## 23.4 `Mutex<T>` — protéger l'accès mutable

`Mutex<T>` (*mutual exclusion*) est un **verrou** : `lock()` attend que le
verrou soit libre, puis renvoie un **`MutexGuard<T>`**. Le garde se comporte
comme une référence mutable vers `T` et **libère le verrou automatiquement
quand il est détruit** (`Drop`, en fin de portée).

```rust
use std::sync::Mutex;

let compteur = Mutex::new(0);
{
    let mut garde = compteur.lock().unwrap();
    *garde += 1;
} // le verrou est libéré ici (drop du garde)

assert_eq!(*compteur.lock().unwrap(), 1);
```

- `lock()` renvoie un `Result<MutexGuard<T>, PoisonError<...>>` : `unwrap()`
  est fréquent ; `try_lock()` ne bloque pas et renvoie `WouldBlock` si le verrou
  est déjà pris.
- **Portée courte** : tout le temps passé avec le garde est du temps où les
  autres threads attendent. Ne pas garder un verrou pendant une I/O lente, un
  calcul long, ou à travers un `.await` (en async, un garde `std::sync::Mutex`
  n'est en plus pas `Send`).
- **Pas réentrant** : re-locker le même `Mutex` depuis le même thread alors
  qu'on détient déjà le garde provoque un **deadlock**. Restructurer le code ou
  utiliser `try_lock()`.
- **Empoisonnement (poisoning)** : si un thread panique en tenant le verrou,
  le mutex devient *poisoned*. `.lock().unwrap()` panique ensuite ; on peut
  récupérer la donnée avec `unwrap_or_else` sur l'erreur et `into_inner()`, si
  elle est cohérente, ou laisser le panic se propager. Voir [[05-erreurs-result|§5]].
- `Mutex<T>` est `Send + Sync` si `T: Send` : le verrou lui-même est partagé
  entre threads, mais seul un thread à la fois accède à `T`.

## 23.5 `Arc<Mutex<T>>` — l'état partagé mutable

C'est **le** motif standard pour une donnée mutable partagée entre threads :
`Arc` répartit la propriété du verrou, `Mutex` protège la donnée.

```rust
use std::sync::{Arc, Mutex};
use std::thread;

let compteur = Arc::new(Mutex::new(0));
let mut handles = Vec::new();

for _ in 0..10 {
    let compteur = Arc::clone(&compteur); // clone AVANT le move
    handles.push(thread::spawn(move || {
        let mut garde = compteur.lock().unwrap();
        *garde += 1;
    })); // le garde est détruit ici : verrou libéré
}

for h in handles {
    h.join().unwrap();
}

assert_eq!(*compteur.lock().unwrap(), 10);
```

Les étapes à ne pas rater :

1. Créer `Arc::new(Mutex::new(valeur))`.
2. Pour chaque thread, faire `let x = Arc::clone(&compteur);` **avant** le
   `move` : sinon le `move` déplace l'`Arc` original dans le premier thread et
   les suivants ne compilent pas (`borrow of moved value`).
3. Dans le thread, `lock().unwrap()` puis utiliser le garde ; le garde tombe en
   fin de portée, le verrou est libéré.
4. `join()` tous les threads avant de lire le résultat final.

`Arc<RefCell<T>>` **ne compile pas** entre threads : `RefCell` n'est pas `Sync`
(voir [[20-refcell|§20]]). `Rc<RefCell<T>>` reste réservé au mono-thread.

## 23.6 `RwLock<T>` et canaux `mpsc`

### `RwLock<T>` — plusieurs lecteurs ou un seul écrivain

`RwLock<T>` (*read-write lock*) distingue les **lectures** (plusieurs threads
peuvent lire en même temps) des **écritures** (exclusives). Utile quand les
lectures dominent largement les écritures.

```rust
use std::sync::RwLock;

let config = RwLock::new(vec![1, 2, 3]);
{
    let lecture = config.read().unwrap(); // plusieurs lecteurs possibles
    assert_eq!(lecture.len(), 3);
} // verrou de lecture libéré

{
    let mut ecriture = config.write().unwrap(); // un seul écrivain
    ecriture.push(4);
} // verrou d'écriture libéré

assert_eq!(config.read().unwrap().len(), 4);
```

| Critère | `Mutex<T>` | `RwLock<T>` |
|---|---|---|
| Accès simultané | un seul thread, lecture ou écriture | plusieurs lecteurs **ou** un seul écrivain |
| Méthodes | `lock()` | `read()`, `write()` |
| Coût | plus simple, sections courtes | plus lourd, risque de famine des écrivains |
| Usage typique | compteur, cache, écritures fréquentes | configuration lue partout, rarement modifiée |

Les deux se partagent avec `Arc` : `Arc<RwLock<T>>` est le pendant lecture
dominante de `Arc<Mutex<T>>`. Comme `Mutex`, `RwLock` renvoie des gardes
(`RwLockReadGuard` / `RwLockWriteGuard`) qui libèrent le verrou au `Drop` et
peuvent être empoisonnés par un panic.

### Canaux `mpsc` — partager en communiquant

Plutôt que de partager un état mutable avec un verrou, on peut **envoyer des
messages** à un thread qui possède seul la donnée. `std::sync::mpsc` fournit un
canal **multi-producteur, mono-consommateur** : `tx.clone()` crée d'autres
émetteurs, `rx.recv()` attend un message.

```rust
use std::sync::mpsc;
use std::thread;

let (tx, rx) = mpsc::channel();
let mut handles = Vec::new();

for i in 0..3 {
    let tx = tx.clone();
    handles.push(thread::spawn(move || {
        tx.send(i).unwrap();
    }));
}

drop(tx); // sinon le canal reste ouvert et rx.recv() attendrait indéfiniment

let mut recus: Vec<i32> = Vec::new();
for _ in 0..3 {
    recus.push(rx.recv().unwrap());
}
for h in handles {
    h.join().unwrap();
}
recus.sort();
assert_eq!(recus, vec![0, 1, 2]);
```

- `send` et `recv` renvoient un `Result` : `recv` échoue quand **tous les
  émetteurs** sont détruits (déconnexion du canal).
- `sync_channel(n)` crée un canal **borné** : `send` bloque quand le tampon est
  plein, ce qui fournit une contre-pression naturelle.
- Alternative à `Arc<Mutex<T>>` quand la donnée n'a pas besoin d'être lue par
  tous : un worker possède l'état, les autres envoient des messages. C'est
  souvent plus simple et moins sujet aux deadlocks.

## 23.7 `Send` et `Sync` — la vérification à la compilation

Vue d'ensemble ici ; traitement détaillé (auto traits, table complète,
`PhantomData`, `unsafe impl`, async) : [[24-send-sync|§24]].

Ce sont des **traits marqueurs** (sans méthode) que le compilateur implémente
automatiquement quand c'est sûr :

| Trait | Signification | Question |
|---|---|---|
| **`Send`** | la **propriété** d'une valeur peut être transférée à un autre thread | « puis-je donner `T` à un thread ? » |
| **`Sync`** | une **référence `&T`** peut être partagée entre threads | « puis-je prêter `&T` à plusieurs threads ? » |

`T: Sync` équivaut à `&T: Send`. La plupart des types sont `Send + Sync`
(`i32`, `String`, `Vec<T>` si `T` l'est), mais pas tous :

| Type | `Send` | `Sync` | Pourquoi |
|---|---|---|---|
| `Rc<T>` | non | non | compteur de références non atomique |
| `RefCell<T>` | oui si `T: Send` | non | emprunts vérifiés à l'exécution, pas de verrou |
| `Cell<T>` | oui si `T: Send` | non | mutation intérieure non synchronisée |
| `Arc<T>` | oui si `T: Send + Sync` | oui si `T: Send + Sync` | compteur atomique, mais `T` partagé par `&T` |
| `Mutex<T>` | oui si `T: Send` | oui si `T: Send` | le verrou sérialise l'accès à `T` |
| `RwLock<T>` | oui si `T: Send` | oui si `T: Send + Sync` | plusieurs lecteurs simultanés |

Conséquences pratiques :

- `thread::spawn` exige une closure **`Send + 'static`** et un retour
  **`Send + 'static`** ; un `Rc` capturé dans une closure `move` est refusé à la
  compilation.
- `thread::scope` retire l'exigence `'static` (emprunts locaux autorisés) mais
  garde l'exigence `Send`.
- `Arc<Mutex<T>>` est `Send + Sync` si `T: Send` : c'est ce qui permet de le
  passer à plusieurs threads.
- Pour rendre un type maison `Send`/`Sync`, on évite d'y mettre des champs
  `Rc`/`RefCell` non protégés ; les `unsafe impl` sont réservés aux types dont
  on prouve la sûreté (rare).

## 23.8 Pièges rookie

| Piège | Réalité |
|---|---|
| « `spawn` attend le thread à la fin du programme » | Non : sans `join()`, le thread est détaché et le processus peut se terminer avant lui ; `join()` attend et récupère le résultat |
| « `move` copie les données » | Non : `move` transfère la propriété dans la closure ; pour partager entre threads, cloner un `Arc` (pointeur), pas la donnée |
| « On peut capturer une référence locale dans `thread::spawn` » | Non : `spawn` exige `'static` ; utiliser des données possédées avec `move` ou `thread::scope` pour emprunter |
| « `Arc<T>` permet de modifier `T` » | Non : `Arc<T>` ne donne que `&T` ; pour muter : `Arc<Mutex<T>>` ou `Arc<RwLock<T>>` |
| « `Rc<RefCell<T>>` suffit pour partager entre threads » | Non : `Rc` n'est pas `Send`, `RefCell` n'est pas `Sync` ; erreur à la compilation ; utiliser `Arc<Mutex<T>>` |
| « On peut passer `&compteur` directement à plusieurs threads » | Non avec `spawn` : il faut une propriété par thread ; cloner l'`Arc` avant chaque `move` |
| « `Arc::clone` copie la donnée » | Non : incrément atomique + pointeur ; pour une copie réelle : `(*arc).clone()` |
| « `lock()` renvoie directement `T` » | Non : il renvoie un `MutexGuard<T>` (dans un `Result`) qui deref vers `T` et libère le verrou au `Drop` |
| « Un `Mutex` est réentrant » | Non : re-locker depuis le même thread en gardant le garde = deadlock ; restructurer ou utiliser `try_lock()` |
| « Un panic dans un thread libère proprement le mutex » | Non : le mutex est empoisonné ; `.lock().unwrap()` panique ensuite ; `into_inner()` permet de récupérer |
| « `Mutex` protège les accès même sans `lock()` » | Non : tout accès à la donnée passe par le garde ; le compilateur l'impose via l'API de `Mutex` |
| « `RwLock` est toujours plus rapide que `Mutex` » | Non : il a un coût ; si les écritures sont fréquentes ou les sections courtes, `Mutex` est souvent plus simple et plus rapide ; risque de famine |
| « `Send` et `Sync` sont synonymes » | Non : `Send` = transférer la propriété ; `Sync` = partager `&T` ; `RefCell` est `Send` (si `T: Send`) mais pas `Sync` |
| « `thread::spawn` exige `Sync` pour toutes les captures » | Non : il exige `Send + 'static` ; `Sync` intervient quand on partage des références entre threads |
| « Les canaux sont inutiles si on a `Arc<Mutex<T>>` » | Non : envoyer des messages à un seul propriétaire évite les verrous et souvent les deadlocks ; c'est souvent plus simple |
| « `drop(tx)` est optionnel » | Non : si le thread principal garde un émetteur, `rx.recv()` peut attendre indéfiniment au lieu de voir la déconnexion |
| « `Arc<Mutex<T>>` est gratuit » | Non : atomicité, verrouillage et contention ont un coût ; réduire la section critique, éviter un verrou global, préférer atomics/canaux quand c'est possible |

## 23.9 En une ligne

> **En une ligne :** `thread::spawn` (ou `thread::scope`) lance des threads avec des captures `Send` (et `'static` pour `spawn`) ; `Arc<T>` partage la propriété en lecture seule via un compteur atomique, `Mutex<T>` (ou `RwLock<T>`) protège l'accès mutable par un garde qui libère le verrou au `Drop`, et `Arc<Mutex<T>>` est le motif standard d'état partagé mutable — vérifié à la compilation par `Send`/`Sync`, avec deadlocks, poison et contention à gérer à l'exécution.
