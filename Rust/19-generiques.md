---
tags: [rust, generiques, traits]
---

# 19. Génériques — écrire une fois, compiler par type concret

**Définition rookie :** un **générique** (`<T>`) est un paramètre de type
remplacé à la compilation par le type concret utilisé : Rust compile une copie
spécialisée par type (**monomorphisation**), zéro coût à l'exécution. Les
**bornes** (`T: Display`) déclarent ce que `T` sait faire.

**Analogie :** un **moule à gâteau** : le moule (fonction / struct générique)
décrit la forme ; la pâte (le type concret) est coulée à la compilation, et
chaque pâte a droit à son propre gâteau (copie monomorphisée). Le moule ne
peut utiliser que les accessoires prévus pour lui (les bornes).

Un paramètre de type `T` est une **variable de type** : inconnue à l'écriture
du code, remplacée par un type réel à chaque utilisation. Rust n'efface pas
les types à l'exécution (contrairement à Java) : chaque usage concret produit
une **copie spécialisée** du code, compilée séparément — c'est la
**monomorphisation**. D'où le « zéro coût » des génériques.

## Où placer `<T>` — les quatre emplacements

```rust
// 1. fonction
fn first<T>(items: &[T]) -> Option<&T> { items.first() }

// 2. struct / enum (comme Result<T, E> et Option<T> du std)
struct Page<T> { items: Vec<T>, total: usize }

// 3. impl (les paramètres de la struct se redéclarent)
impl<T> Page<T> {
    fn len(&self) -> usize { self.items.len() }
}

// 4. trait générique (plusieurs impls possibles pour un même type cible)
trait Convertir<T> { fn convertir(self) -> T; }
```

## Trait générique vs type associé — lequel choisir

| | paramètre de type `trait Foo<T>` | type associé `trait Foo { type Bar; }` |
|---|---|---|
| Plusieurs impls du trait pour le même `Self` | **oui** (`impl From<A> for E`, `impl From<B> for E`) | **non** (un seul `Bar` par impl) |
| Au site d'appel | paramètre explicite ou inféré | souvent déduit du contexte |
| Exemples du std | `From<T>` (§17), `Add<Rhs>` | `FromStr::Err`, `Deref::Target`, `Iterator::Item` |
| Quand l'utiliser | plusieurs combinaisons légitimes | relation 1–1 : le type est **déterminé** par l'impl |

Règle : si pour un même type `Self` il n'y a qu'une seule réponse possible,
type associé ; si plusieurs réponses coexistent (comme les multiples `From`
d'une erreur), paramètre de type.

## Bornes (*bounds*) — ce que `T` a le droit de faire

Dans le corps d'une fonction générique, on ne peut appeler sur une valeur de
type `T` que ce que les **bornes** garantissent. Sans borne, seuls le
déplacement et le `drop` sont permis — pas même `.clone()` ni `{}` au
`println!`.

```rust
use std::fmt::Display;

// borne inline
fn show<T: Display>(x: T) { println!("{x}"); }

// plusieurs bornes, ou clause `where` quand la signature s'allonge
fn parse_all<T>(raw: &[String]) -> Result<Vec<T>, T::Err>
where
    T: std::str::FromStr,
{
    raw.iter().map(|s| s.parse()).collect()
}
```

- **Bornes sur l'impl** : `impl<T: Display> Page<T> { fn show(&self) { ... } }`
  → la méthode n'existe que si `T: Display`. On peut avoir plusieurs blocs
  `impl` pour le même type avec des bornes différentes, tant que les méthodes
  ne se recouvrent pas (pas de spécialisation en Rust stable).
- **Bornes sur la struct** (`struct Page<T: Display>`) : à éviter — la borne
  devient obligatoire pour *tous* les usages, y compris ceux qui n'appellent
  jamais `show`. Préférer les bornes sur les `impl` et les fonctions.
- Chaque fonction/`impl` redéclare les bornes dont il a besoin : une borne
  posée sur un autre `impl` n'allège pas la signature d'ici (pas de
  propagation implicite entre blocs).
- `#[derive(Debug, Clone)]` sur une struct générique génère les impls avec la
  borne sur `T` (`impl<T: Debug> Debug for Page<T>`) — pratique, mais parfois
  trop restrictif si `T` n'est utilisé qu'indirectement ; on peut alors écrire
  l'impl à la main.

Exemple d'utilisation du trait `Storage` du [[06-traits|§6]] sans générique, puis avec :

```rust
fn import<S: Storage>(store: &mut S, entries: &[(&str, &str)]) {
    for (key, value) in entries {
        store.put(key, (*value).to_string());
    }
}
```

## `impl Trait` — le sucre syntaxique

- **En position d'argument** : `fn show(x: impl Display)` ≡
  `fn show<T: Display>(x: T)`. Plus court, mais impossible de nommer `T` ni
  de préciser le type au turbofish. Bon pour un paramètre ponctuel, moins
  lisible dès qu'on enchaîne les bornes.
- **En position de retour** : `-> impl Iterator<Item = u32>` annonce « un type
  concret précis, que je ne veux pas nommer ». Indispensable pour renvoyer une
  chaîne d'adaptateurs qu'on ne peut pas écrire :
  ```rust
  fn pairs_up_to(n: u32) -> impl Iterator<Item = u32> {
      (0..n).filter(|x| x % 2 == 0)
  }
  ```
  Le type reste **opaque** pour l'appelant : il ne connaît que le trait. Et
  toutes les branches `return` doivent renvoyer le **même** type concret —
  sinon erreur de compilation ; dans ce cas seulement, passer à
  `-> Box<dyn Iterator<Item = u32>>`.
- `async fn` est lui-même du sucre : le type de retour réel est un
  `impl Future<Output = T>` anonyme, différent pour chaque fonction — c'est
  aussi pourquoi les `async fn` de traits posent problème aux trait objects
  (voir plus bas).

## Le turbofish `::<>` — quand l'inférence ne suffit pas

```rust
let n     = "42".parse::<u32>()?;
let v     = iter.collect::<Vec<_>>();
let map   = HashMap::<String, Vec<u32>>::new();
let req   = serde_json::from_str::<Config>(&body)?;
```

Quand le type n'apparaît nulle part en entrée, le compilateur ne peut pas
deviner ; deux solutions : annoter la variable (`let v: Vec<u32> = ...`), ou
préciser le paramètre au site d'appel avec `::<...>`. `.into()` est le cas
d'école de l'ambiguïté — annoter le type cible (`let s: String = x.into();`)
plutôt que d'attendre une conversion magique.

## Monomorphisation vs `dyn Trait` — statique vs dynamique

| | générique `T: Trait` | trait object `Box<dyn Trait>` / `&dyn Trait` |
|---|---|---|
| Résolution | à la compilation, **statique** | à l'exécution, **vtable** |
| Coût | nul (inlining possible) | saut indirect, pas d'inlining |
| Taille du binaire | une copie par type concret | une seule copie du code |
| Collection hétérogène | impossible (`Vec<T>` est homogène) | oui (`Vec<Box<dyn Trait>>`) |
| Méthodes génériques / `async fn` dans le trait | oui | **non** (objet non *dyn-compatible*) |
| Choix du type | connu à l'écriture (ou propagé par un générique) | peut découler de la config/exécution |

Un trait n'est utilisable derrière `dyn` que s'il est *dyn-compatible* : pas
de méthode générique, pas de `-> Self`, pas de `async fn` non boxée, pas de
constante associée. On peut exclure une méthode de l'exigence avec
`where Self: Sized`.

⚠️ **Lien avec [[06-traits|§6]]** : `Storage` ne contient que des méthodes synchrones, donc
`Box<dyn Storage>` fonctionne. Dès qu'un trait contient des `async fn`, il
**n'est plus** dyn-compatible (chaque implémentation renverrait un type de
futur différent, impossible à mettre dans une même vtable) : `Arc<dyn
MonTrait>` ne compile pas tel quel. Trois issues :
1. rester concret, ou générique sur le type appelant ;
2. la crate `async-trait` (`#[async_trait]`) qui boxe les futurs et rétablit
   la compatibilité `dyn` (coût : une allocation par appel) ;
3. énumérer les implémentations (`enum AnyStorage { Memory(...), File(...) }`).

Leçon pratique : un paramètre de type qui n'est **jamais** instancié avec deux
types différents est une abstraction prématurée. Les génériques servent aux
frontières qui doivent réellement varier (implémentations interchangeables,
fixtures de test) ; sinon, préférer le type concret.

## Génériques de lifetimes et de constantes (bref)

- Les **lifetimes** sont aussi des paramètres génériques :
  `struct Iter<'a, T>`, `fn longest<'a>(a: &'a str, b: &'a str) -> &'a str`.
  La plupart du temps élidées (cf. [[13-references|§13]]) ; on ne les écrit que quand le
  compilateur ne peut pas les déduire.
- Les **const generics** sont des valeurs connues à la compilation,
  utilisables dans le type : `struct Buf<const N: usize> { data: [u8; N] }`,
  ou les tableaux `[T; N]` du langage. À réserver aux tailles qui font partie
  du type (buffers fixes, matrices), pas pour remplacer un champ `usize`.

## Pièges et réflexe de décision

- **« Generic soup »** : chaque générique coûte en lisibilité des signatures
  et en messages d'erreur — le réserver aux frontières qui doivent réellement
  varier (stockage, fixtures de test, utilitaires sur conteneurs).
- Erreur de compilation typique : *« the trait bound `X: Y` is not satisfied »*
  → il manque une borne sur le `impl`/la fonction, ou un `impl From` ([[17-from|§17]]).
- Un générique ne dispense pas de la cohérence : `impl<T: Trait> MonTrait for
  T` (impl *blanket*) entre en conflit avec toute impl plus spécifique du même
  trait — même mécanisme que le conflit `From<T> for T` du [[17-from|§17]].
- `.clone()`, `.into()`, `{}` dans `format!` : à l'intérieur d'un générique,
  chacun exige sa borne (`T: Clone`, `T: Into<...>`, `T: Display`).

## Pièges rookie

| Piège | Réalité |
|---|---|
| « Le générique coûte à l'exécution » | Non : monomorphisation (spécialisation + inlining) ; le coût est dans la taille du binaire |
| « La borne sur `T` vaut pour toute la struct » | Non : chaque `impl` / fonction redéclare ses bornes |
| « Mettre la borne sur la struct » | À éviter : force la borne pour tous les usages, même ceux qui n'en ont pas besoin |
| « `impl Trait` en argument = trait object » | Non : c'est un générique anonyme ; `Box<dyn Trait>` = dispatch dynamique |
| « `dyn Trait` accepte `async fn` » | Non : pas dyn-compatible ; `async-trait` ou type concret (§6) |
| « `collect()` devine le type » | Non sans cible : annotation ou turbofish `collect::<Vec<_>>()` |
| « Paramètre de type et type associé sont équivalents » | Non : paramètre = plusieurs impls possibles ; type associé = un seul par impl |

## En une ligne

> **En une ligne :** génériques = code écrit une fois, spécialisé par type à la compilation (zéro coût) ; les bornes disent ce que `T` peut faire, `impl Trait` anonymise un paramètre, et `dyn Trait` réserve le choix du type à l'exécution.
