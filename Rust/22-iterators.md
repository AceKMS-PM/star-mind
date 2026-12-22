---
tags: [rust, iterators, iterator, lazy, ownership]
---

# 22. Itérateurs — paresse, adaptateurs et consommation

**Définition rookie :** un **itérateur** est un objet qui produit une séquence
de valeurs **une par une** via `next()`, qui renvoie `Some(valeur)` puis
`None` à la fin. En Rust, c'est le trait `Iterator` (`type Item; fn next(&mut
self) -> Option<Self::Item>`). Trois gestes à distinguer : **créer**
l'itérateur (`iter()`, `iter_mut()`, `into_iter()`), le **transformer** avec
des adaptateurs paresseux (`map`, `filter`…), puis le **consommer** (`for`,
`collect`, `sum`, `next()`…).

**Analogie :** un **tapis roulant** : `iter()` = regarder les pièces qui
passent sans les prendre ; `iter_mut()` = les modifier au passage ;
`into_iter()` = démonter la machine et emporter les pièces. Les adaptateurs
sont des **postes de la chaîne de montage** : ils ne tournent que si le moteur
(le consommateur) tire ; `next()` = demander la pièce suivante, `None` = fin
du tapis.

## 22.1 Le trait Iterator et `next()`

Le trait ne demande qu'une seule méthode à implémenter ; toutes les autres
(`map`, `filter`, `collect`, `sum`…) sont fournies par défaut :

```rust
pub trait Iterator {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
    // ... méthodes par défaut : map, filter, collect, sum, etc.
}
```

`next()` fait avancer l'état interne de l'itérateur : il prend `&mut self`,
donc l'itérateur doit être déclaré `mut`. Chaque appel tire **au plus une**
valeur ; à la fin, il renvoie `None` :

```rust
let v = vec![10, 20, 30];
let mut it = v.iter();

assert_eq!(it.next(), Some(&10));
assert_eq!(it.next(), Some(&20));
assert_eq!(it.next(), Some(&30));
assert_eq!(it.next(), None);
```

Un `for` n'est qu'une boucle sur `next()` : `for x in expr` déguise en
`let mut it = expr.into_iter(); while let Some(x) = it.next() { ... }` (voir
[[02-collections|§2]] pour les collections).

On peut aussi écrire son propre itérateur en implémentant `next()` :

```rust
struct Compteur {
    courant: u32,
    max: u32,
}

impl Iterator for Compteur {
    type Item = u32;

    fn next(&mut self) -> Option<u32> {
        if self.courant < self.max {
            self.courant += 1;
            Some(self.courant)
        } else {
            None
        }
    }
}

let valeurs: Vec<u32> = (Compteur { courant: 0, max: 3 }).collect();
assert_eq!(valeurs, vec![1, 2, 3]);
```

## 22.2 `iter()`, `iter_mut()`, `into_iter()` : qui possède quoi

C'est la distinction la plus importante en pratique : la méthode choisie
détermine le type d'élément (`&T`, `&mut T` ou `T`), le type d'emprunt, et ce
qu'il reste de la collection après.

| Appel | Élément produit | Propriété / emprunt | Collection après | `for` équivalent |
|---|---|---|---|---|
| `v.iter()` | `&T` | emprunt partagé | intacte, réutilisable | `for x in &v` |
| `v.iter_mut()` | `&mut T` | emprunt exclusif | modifiable, puis réutilisable | `for x in &mut v` |
| `v.into_iter()` | `T` | prend possession | **consommée**, inutilisable | `for x in v` |

```rust
let mut noms = vec![String::from("Ada"), String::from("Linus")];

for nom in noms.iter() {           // nom: &String
    println!("{nom}");
}
assert_eq!(noms.len(), 2);         // ✅ noms toujours utilisable

for nom in noms.iter_mut() {       // nom: &mut String
    nom.push('!');
}
assert_eq!(noms, vec![String::from("Ada!"), String::from("Linus!")]);

for nom in noms.into_iter() {      // nom: String, noms est déplacé
    drop(nom);
}
// println!("{}", noms.len());     // ❌ borrow of moved value: `noms`
```

Modifier une collection sur place avec `iter_mut()` :

```rust
let mut v = vec![1, 2, 3];
for x in v.iter_mut() {
    *x *= 2;
}
assert_eq!(v, vec![2, 4, 6]);
```

Le `for` utilise le trait **`IntoIterator`**, qui dit « ce type peut produire
un itérateur via `into_iter()` ». Les collections l'implémentent pour les
trois formes : `Vec<T>`, `&Vec<T>` et `&mut Vec<T>`. Conséquence :

```rust
let v = vec![1, 2, 3];
let r = &v;
let it = r.into_iter(); // Item = &i32 : emprunte, ne consomme pas v
// let it = v.into_iter(); // Item = i32 : consomme v
```

Depuis l'édition 2021, `tableau.into_iter()` produit les éléments `T` par
valeur ; dans les éditions antérieures, il produisait des `&T`.

## 22.3 Évaluation paresseuse : rien ne se passe avant le consommateur

Un adaptateur (`map`, `filter`, `take`…) ne parcourt rien : il retourne un
**nouvel itérateur** qui stocke la closure et attend qu'on lui demande des
éléments. Tant qu'aucun consommateur ne tire, aucun calcul n'a lieu :

```rust
let v = vec![1, 2, 3];
let mut it = v.iter().map(|x| {
    println!("calcul de {}", x);
    *x * 2
});

println!("aucun calcul n'a encore eu lieu");

assert_eq!(it.next(), Some(2)); // affiche "calcul de 1" une seule fois
assert_eq!(it.next(), Some(4)); // affiche "calcul de 2"
```

C'est ce qui permet des **itérateurs infinis** : on ne produit que ce que le
consommateur demande, et `take(n)` arrête la chaîne après `n` éléments :

```rust
let premiers: Vec<u32> = (0u32..)
    .filter(|n| *n % 2 == 0)
    .take(5)
    .collect();
assert_eq!(premiers, vec![0, 2, 4, 6, 8]);
```

La chaîne est compilée en une seule boucle, sans `Vec` intermédiaire (voir
[[19-generiques|§19]] pour la monomorphisation) :

```rust
let v = vec![1, 2, 3, 4];
let total: i32 = v
    .iter()
    .inspect(|x| println!("avant map : {x}"))
    .map(|x| *x * 2)
    .sum();
```

Attention : un itérateur infini suivi de `collect()` ne termine jamais (ou
sature la mémoire) ; il faut le borner avec `take(n)` ou utiliser un
consommateur qui s'arrête tôt (`any`, `find`, `next`).

## 22.4 `map` et les adaptateurs

`Iterator::map` applique une closure à chaque élément et produit les valeurs
transformées **à la demande** :

```rust
let v = vec![1, 2, 3, 4];
let pairs: Vec<i32> = v
    .iter()
    .map(|x| *x * 2)
    .filter(|n| *n % 2 == 0)
    .collect();
assert_eq!(pairs, vec![2, 4, 6, 8]);
```

`map` ne crée **pas** de nouvelle collection : il retourne un adaptateur
`Map<Self, F>`. C'est `collect()` qui alloue et remplit la `Vec` (ou la
`HashMap`, etc.). La closure passée à `map` est un `FnMut(Self::Item) -> B` —
voir [[21-closures|§21]] pour choisir `Fn` / `FnMut` / `FnOnce`.

Les principaux adaptateurs (tous paresseux) :

| Adaptateur | Effet | Exemple |
|---|---|---|
| `map` | transforme chaque élément | `.map(f)` |
| `filter` | garde ceux qui vérifient le prédicat | `.filter(predicat)` |
| `filter_map` | transforme et garde seulement les `Some` | `.filter_map(f)` |
| `flat_map` | transforme en itérateur puis aplatit | `.flat_map(f)` |
| `take` / `skip` | borne le début / saute des éléments | `.take(5)`, `.skip(2)` |
| `take_while` / `skip_while` | borne selon un prédicat | `.take_while(predicat)` |
| `chain` / `zip` | concatène deux itérateurs / apparie | `a.chain(b)`, `a.zip(b)` |
| `enumerate` | ajoute l'index | `.enumerate()` |
| `rev` | inverse si l'itérateur est double-ended | `.rev()` |
| `peekable` | permet `peek()` sans consommer | `.peekable()` |
| `inspect` | observe chaque élément sans le modifier | `.inspect(f)` |

`map` sur un `Option` ou un `Result` n'est **pas** un itérateur : c'est une
transformation immédiate de la valeur contenue, qui renvoie un `Option` ou un
`Result` :

```rust
let x = Some(2);
assert_eq!(x.map(|n| n + 1), Some(3)); // immédiat, pas de paresse ici
```

Pour travailler sur des références puis récupérer des valeurs possédées,
`.copied()` (types `Copy`) et `.cloned()` (types `Clone`) évitent une closure
qui déréférence ou clone chaque élément à la main :

```rust
let noms = vec![String::from("a"), String::from("bb")];
let longueurs: Vec<usize> = noms.iter().map(|s| s.len()).collect();
let clones: Vec<String> = noms.iter().cloned().collect();
assert_eq!(longueurs, vec![1, 2]);
assert_eq!(clones, noms);
```

## 22.5 Consommer un itérateur

Un **consommateur** parcourt l'itérateur et produit un résultat (ou un effet).
Il prend l'itérateur par valeur : après, l'itérateur est en général
inutilisable, sauf avec `.by_ref()`.

| Consommateur | Retour | Particularité |
|---|---|---|
| `for x in it` | `()` | boucle jusqu'à `None` |
| `collect()` | collection choisie | besoin du type cible |
| `sum()` / `product()` | total | type à préciser si ambigu |
| `count()` | `usize` | parcourt tout |
| `fold(init, f)` | accumulateur | fournit la valeur initiale |
| `reduce(f)` | `Option<T>` | pas de valeur initiale |
| `any(p)` / `all(p)` | `bool` | s'arrête dès que possible |
| `find(p)` | `Option<T>` | s'arrête au premier trouvé |
| `position(p)` | `Option<usize>` | index du premier trouvé |
| `min()` / `max()` | `Option<T>` | ordre total requis |
| `next()` | `Option<Item>` | avance d'un seul cran |

```rust
let v = vec![1, 2, 3, 4];

let somme: i32 = v.iter().sum();
let existe = v.iter().any(|&n| n == 3);       // true, s'arrête à 3
let index = v.iter().position(|&n| n == 3);   // Some(2)
let total = v.iter().fold(0, |acc, &n| acc + n);
let plus_grand = v.iter().max();              // Some(&4)
let pairs: Vec<i32> = v.iter().copied().filter(|n| n % 2 == 0).collect();
```

`collect()` a besoin du type cible : annotation sur la variable ou turbofish
`collect::<Vec<_>>()` ([[19-generiques|§19]]). Il peut aussi collecter une
liste de `Result` en un seul `Result`, en s'arrêtant à la première erreur :

```rust
let textes = ["1", "2", "x"];
let resultat: Result<Vec<i32>, _> = textes
    .iter()
    .copied()
    .map(|s| s.parse::<i32>())
    .collect();
assert!(resultat.is_err()); // s'arrête dès le "x"
```

Pour consommer seulement une partie puis continuer avec le même itérateur,
utiliser `.by_ref()` :

```rust
let mut it = 1..=5;
let debut: Vec<i32> = it.by_ref().take(2).collect();
let reste: Vec<i32> = it.collect();
assert_eq!(debut, vec![1, 2]);
assert_eq!(reste, vec![3, 4, 5]);
```

`for x in it` et `collect()` prennent l'itérateur par valeur : `it` est déplacé
et ne peut plus être utilisé après.

## 22.6 Retourner un itérateur et propriété en pratique

Une fonction peut retourner un itérateur sans nommer son type concret avec
`impl Iterator<Item = ...>`. Si l'itérateur emprunte un paramètre, il faut
relier les durées de vie ([[13-references|§13]]) :

```rust
fn pairs<'a>(v: &'a [i32]) -> impl Iterator<Item = i32> + 'a {
    v.iter().copied().filter(|n| *n % 2 == 0)
}

let valeurs = vec![1, 2, 3, 4];
let pairs: Vec<i32> = pairs(&valeurs).collect();
assert_eq!(pairs, vec![2, 4]);
```

Le `+ 'a` (souvent abrégé `+ '_`) est indispensable : sans lui, le compilateur
refuse de retourner un itérateur qui emprunte une donnée locale. Pour retourner
des itérateurs de types différents selon une condition, on efface le type avec
`Box<dyn Iterator<Item = ...>>`, au prix d'une allocation.

Un itérateur emprunte la collection tant qu'il vit. Avec `iter()`, impossible
de modifier la collection pendant le parcours ; avec `iter_mut()`, impossible
de la lire ou de l'emprunter une seconde fois :

```rust
let mut v = vec![1, 2, 3];
let it = v.iter();
// v.push(4); // ❌ emprunt mutable alors que `it` emprunte `v`
let somme: i32 = it.sum();
v.push(4);     // ✅ l'itérateur est consommé, l'emprunt est terminé
assert_eq!(somme, 6);
```

Enfin, `collect()` n'est pas obligatoire entre deux étapes : l'utiliser pour
immédiatement re-parcourir alloue une `Vec` inutile.

```rust
let v = vec![1, 2, 3];
// Inutile : alloue un Vec intermédiaire
let total: i32 = v.iter().map(|x| *x * 2).collect::<Vec<_>>().iter().sum();
// Mieux : une seule boucle paresseuse
let total: i32 = v.iter().map(|x| *x * 2).sum();
assert_eq!(total, 12);
```

## 22.7 Pièges rookie

| Piège | Réalité |
|---|---|
| « Un itérateur s'exécute dès sa création » | Non : les adaptateurs sont paresseux ; rien n'est calculé avant un consommateur (`collect`, `for`, `sum`, `next`…) |
| « `map` crée une nouvelle `Vec` » | Non : `Iterator::map` renvoie un adaptateur paresseux sans allocation ; c'est `collect()` qui alloue. Attention : `Option::map` et `Result::map` sont immédiats et ne sont pas des itérateurs |
| « `iter()` donne les valeurs possédées » | Non : `iter()` produit des `&T` ; pour obtenir des `T`, utiliser `into_iter()` ou copier/cloner explicitement (`.copied()`, `.cloned()`) |
| « `into_iter()` sur une `&Vec` consomme la `Vec` » | Non : `(&v).into_iter()` produit des `&T` et ne déplace rien ; c'est `v.into_iter()` sur une `Vec` possédée qui la consomme |
| « `for x in v` laisse `v` utilisable » | Non : `for x in v` appelle `v.into_iter()` et déplace `v` ; `for x in &v` emprunte |
| « `iter()` et `iter_mut()` peuvent cohabiter » | Non : un emprunt exclusif `iter_mut()` interdit tout autre emprunt tant que l'itérateur vit (§13) |
| « `next()` s'appelle sur un itérateur non `mut` » | Non : `next(&mut self)` modifie l'état interne ; il faut `let mut it = ...` |
| « Après `None`, `next()` renvoie toujours `None` » | Pas garanti par le trait : certains itérateurs peuvent repartir ; utiliser `.fuse()` si on veut la garantie (les itérateurs standard sont généralement `FusedIterator`) |
| « `collect()` devine toujours le type cible » | Non : il faut une annotation ou un turbofish (`collect::<Vec<_>>()`), voir §19 |
| « Un itérateur infini suivi de `collect()` est sûr » | Non : boucle infinie ou saturation mémoire ; combiner avec `.take(n)` ou un consommateur qui s'arrête tôt (`any`, `find`, `next`) |
| « `map` est le bon outil pour un effet de bord » | `map` sert à transformer et reste paresseux ; pour agir sur chaque élément, `for_each` est explicite (un `map` qui renvoie `()` produit des `Vec<()>` si on collecte) |
| « Un itérateur a toujours `.len()` » | Non : `size_hint()` est une estimation ; `len()` n'existe que sur les itérateurs `ExactSizeIterator` ; sinon `count()` parcourt tout |

## 22.8 En une ligne

> **En une ligne :** un itérateur produit des valeurs une par une via `next()`, ne travaille que lorsqu'un consommateur tire (paresse), et se crée avec `iter()` (emprunt `&T`), `iter_mut()` (emprunt `&mut T`) ou `into_iter()` (possession `T`, collection consommée) ; `map` et les autres adaptateurs se chaînent sans allocation jusqu'à `collect`, `for`, `sum` ou `next()`.
