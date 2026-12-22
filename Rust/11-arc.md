---
tags: [rust, memoire, arc, threads]
---

# 11. Arc<T> — partage entre threads

**Définition rookie :** `Arc<T>` (*Atomically Reference Counted*) est le
`Rc<T>` des **threads multiples** : plusieurs propriétaires partagent la même
valeur sur le tas, le compteur de références est **atomique** (chaque
incrément est indivisible, donc pas de course entre threads), et la valeur est
libérée quand le dernier `Arc` meurt.

**Analogie :** `Rc` = le compteur de clés d'une colocation, tenu sur un
tableau non verrouillé par un seul gérant ; `Arc` = le même comptoir mais avec
un **tourniquet atomique** : deux agents peuvent valider une clé en même temps
sans jamais perdre le compte. Un peu plus lent, mais sûr en agence partagée.

Un programme multi-thread (ou un pool de tâches async) exécute plusieurs flux
**en même temps**. Une donnée « normale » en Rust n'a qu'un seul propriétaire
à la fois — impossible de la partager telle quelle entre plusieurs threads.

`Arc<T>` (*Atomically Reference Counted*) permet à plusieurs parties du
programme de posséder la **même donnée en mémoire** simultanément :
```rust
let config = Arc::new(Config::load()?);
let config_pour_le_thread = Arc::clone(&config); // ne duplique PAS Config,
                                                  // duplique juste un compteur
                                                  // de références léger
```
Toutes les copies pointent vers la même instance réelle ; un compteur
atomique (sûr même avec accès concurrent multi-thread) garde trace du nombre
de propriétaires actifs. Libéré de la mémoire quand ce compteur atteint zéro.

`Rc<T>` est l'équivalent **non** thread-safe (mono-thread uniquement) : moins
coûteux, mais le compilateur refuse de le faire traverser un thread (`Rc<T>`
n'est pas `Send`).

→ Traitement complet, `RefCell` et `Weak` : [[10-rc|§10]] et [[20-refcell|§20]].
→ Threads, `Arc<Mutex<T>>`, `RwLock`, canaux et `Send` / `Sync` :
[[23-threads-arc-mutex|§23]].
→ Détail des traits `Send` et `Sync` : [[24-send-sync|§24]].

`Arc<T>` ne rend pas la donnée modifiable : pour **écrire** en concurrence, il
faut `Arc<Mutex<T>>` (ou `RwLock<T>` si les lectures dominent). Lecture seule
partagée → `Arc<T>` seul suffit.

## Pièges rookie

| Piège | Réalité |
|---|---|
| « `Arc` rend `T` modifiable » | Non : `Arc<T>` ne donne que `&T` ; pour muter : `Arc<Mutex<T>>` / `Arc<RwLock<T>>` |
| « `Arc` = `Rc` sans coût » | Même rôle, mais incrément atomique plus coûteux ; `Rc` suffit en mono-thread |
| « `Arc<T>` est `Send` quel que soit `T` » | Seulement si `T: Send + Sync` ; sinon refus à la compilation |
| « Le cycle d'`Arc` est libéré » | Non : même fuite que `Rc` ; `Weak` (`Arc::downgrade`) pour les liens retour (§10.6) |
| « `Arc::clone` copie la config » | Non : pointeur + compteur ; pour une copie réelle, `(*arc).clone()` |
| « `Mutex` dans `Arc` verrouille tout » | C'est le `Mutex` qui protège la donnée ; `Arc` ne fait que la partager |

## En une ligne

> **En une ligne :** `Arc<T>` = shared ownership **multi-thread** par comptage atomique — `Arc::clone` partage un pointeur, le dernier libère ; la mutation passe par `Arc<Mutex<T>>` / `Arc<RwLock<T>>`, et `Weak` casse les cycles.
