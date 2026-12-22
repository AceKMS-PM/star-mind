---
tags: [rust, collections, vec, hashmap]
---

# 2. Collections — Vec, HashMap, slices et itérateurs

**Définition rookie :** une **collection** stocke plusieurs valeurs d'un même
type. Trois formes de base : `[T; N]` (tableau de taille fixe, stocké sur
place), `&[T]` (slice = vue empruntée sur une séquence), `Vec<T>` (liste
dynamique sur le tas). `HashMap<K, V>` associe une clé à une valeur.

**Analogie :** des rangements : `[T; N]` = une boîte à 5 cases côte à côte,
`Vec<T>` = une cagette extensible, `&[T]` = une vitrine sur une rangée déjà
existante (on regarde, on ne possède pas), `HashMap` = des casiers avec
étiquettes (aucun ordre garanti), `BTreeMap` = un classeur classé
alphabétiquement.

## Tableaux, slices, `Vec`

| Type | Taille | Emplacement | Usage |
|---|---|---|---|
| `[T; N]` | fixe, connue à la compilation | inline (pile ou tas selon le contexte) | petite séquence fixe |
| `&[T]` | pointeur + longueur (*fat pointer*) | référence vers des données existantes | paramètre de fonction |
| `Vec<T>` | dynamique (longueur + capacité) | buffer sur le tas | la collection par défaut |

- `Vec<T>` gère une **longueur** (`len()`) et une **capacité**
  (`capacity()`) ; dépasser la capacité réalloue et copie → utiliser
  `Vec::with_capacity(n)` quand la taille est connue d'avance.
- Accès : `v[i]` **panique** si hors bornes ; `v.get(i)` renvoie `Option<&T>`
  (à combiner avec `.ok_or()`, [[12-ok-or|§12]]).
- Slices : `&v[1..3]`, `&v[..]` ; une `&Vec<T>` se convertit automatiquement
  en `&[T]`, d'où les signatures `fn somme(xs: &[i32])` — elles acceptent
  `Vec`, tableau et slice.
- Une `Vec` vide de type inconnu exige une annotation :
  `let v: Vec<u32> = Vec::new();` (aucune inférence possible).

## `HashMap`, `HashSet`, `BTreeMap`

- `HashMap<K, V>` exige `K: Eq + Hash` ; `get(&k)` renvoie `Option<&V>`.
  L'ordre d'itération est **non spécifié** (et peut changer d'une exécution à
  l'autre).
- `BTreeMap` / `BTreeSet` : triés, parcours déterministe, `O(log n)` au lieu
  d'`O(1)` — préférés dès qu'un ordre est attendu (affichage, sérialisation,
  tests).
- `HashSet<T>` : ensemble ; `insert` renvoie `bool` (déjà présent ou non).
- API `entry` pour « insérer si absent » sans double recherche :
  `map.entry(key).or_insert(0)`, ou `.and_modify(closure)` pour modifier une
  valeur déjà présente avant de l'insérer, puis `.or_insert(1)`.
- `VecDeque<T>` pour une file (FIFO) ou une pile aux deux bouts ;
  `LinkedList` presque jamais (mauvaise localité mémoire).

| Besoin | Type |
|---|---|
| séquence ordonnée, taille dynamique | `Vec<T>` |
| taille fixe connue | `[T; N]` |
| vue empruntée sur une séquence | `&[T]` |
| clé → valeur, ordre indifférent | `HashMap<K, V>` |
| clé → valeur, ordre trié | `BTreeMap<K, V>` |
| unicité | `HashSet<T>` / `BTreeSet<T>` |
| file / deque | `VecDeque<T>` |

## Itérateurs — paresseux par défaut

Vue détaillée (`next()`, `iter()` / `iter_mut()` / `into_iter()`, propriété et
paresse) : [[22-iterators|§22]].

Un itérateur ne fait rien tant qu'un **consommateur** ne le parcourt pas. Les
adaptateurs (`map`, `filter`, `take`, `skip`, `chain`, `zip`, `enumerate`,
`flat_map`, `rev`) s'enchaînent sans allocation intermédiaire : la chaîne est
compilée en une seule boucle, souvent inlinée.

```rust
let pairs: Vec<u32> = nums.iter()
    .filter(|&&n| n % 2 == 0)
    .map(|&n| n * n)
    .take(10)
    .collect();

let total  = nums.iter().sum::<u32>();
let existe = nums.iter().any(|&n| n == 3);
let index  = nums.iter().position(|&n| n == 3);
let somme  = nums.iter().fold(0, |acc, &n| acc + n);
```

- `iter()` → `&T`, `iter_mut()` → `&mut T`, `into_iter()` → `T` (consomme la
  collection). Erreur classique : itérer par référence puis vouloir la valeur
  possédée → `.copied()` / `.cloned()`, ou `into_iter()`.
- `.collect()` a besoin du type cible (sinon turbofish, [[19-generiques|§19]] :
  `collect::<Vec<_>>()`).
- `collect::<Result<Vec<_>, _>>()` s'arrête à la première erreur — pratique
  pour valider une liste.
- `for x in &v` itère sur des références, `for x in v` **consomme** `v` :
  après, `v` n'est plus utilisable.

## Pièges rookie

| Piège | Réalité |
|---|---|
| « `v[i]` est sûr » | Non : panique si hors bornes ; `v.get(i)` renvoie `Option<&T>` |
| « `HashMap` garde l'ordre d'insertion » | Non : ordre non spécifié ; `BTreeMap` pour un parcours trié |
| « `Vec::remove` est gratuit » | Non : décale tout (O(n)) ; `swap_remove` est O(1) mais casse l'ordre |
| « `collect()` devine le type » | Sans annotation ni turbofish : erreur (§19) |
| « `for x in v` laisse `v` utilisable » | Non : `into_iter` consomme ; `for x in &v` emprunte |
| « `String` = `Vec<char>` » | Non : encodage UTF-8 ; `chars()` / `char_indices()` |
| « `map.get("x")` exige une `&String` » | Non : `HashMap<String, V>` s'interroge par `&str` sans allouer |

## En une ligne

> **En une ligne :** `Vec` par défaut, `&[T]` pour emprunter, `HashMap` pour clé→valeur sans ordre, `BTreeMap` si trié ; itérateurs paresseux jusqu'à `collect()`, et `get()` dès que l'index peut sortir des bornes.
