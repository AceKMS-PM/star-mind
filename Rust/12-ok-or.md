---
tags: [rust, erreurs, option, result]
---

# 12. .ok_or() / .ok_or_else() — pont Option<T> → Result<T, E>

**Définition rookie :** `.ok_or(e)` / `.ok_or_else(...)` convertissent un
`Option<T>` en `Result<T, E>` : `Some(v)` → `Ok(v)`, `None` → `Err(e)`. C'est
le pont qui permet d'utiliser `?` et d'unifier l'absence (`None`) avec les
autres erreurs.

**Analogie :** un formulaire « case cochée / case vide ». `Option` dit
seulement *absent*, sans expliquer ; `ok_or` est le tampon qui appose sur la
case vide le **motif du refus** (« pièce manquante ») pour que le dossier
devienne un `Result` transmissible au service suivant.

Signatures (méthodes de `Option<T>`, consomment l'`Option`) :
```rust
fn ok_or<E>(self, err: E) -> Result<T, E>
fn ok_or_else<E, F>(self, f: F) -> Result<T, E> where F: FnOnce() -> E
```
- `Some(v)` → `Ok(v)` (la valeur est déplacée telle quelle).
- `None` → `Err(err)` avec l'erreur **que vous fournissez**.

Pourquoi ce pont est nécessaire ? `?` ne peut propager qu'un seul type à la
fois : soit `Result`, soit `Option`. Mais beaucoup d'API renvoient
`Result<Option<T>, E>` : `Err` = panne technique, `Ok(None)` = « pas trouvé »
(cas métier normal), `Ok(Some(v))` = trouvé. Pour unifier le tout en un seul
`Result<T, E>` utilisable avec `?`, il faut convertir le `None` en `Err` :

```rust
// Étape 1 : gérer l'erreur technique E1 → StoreError
let maybe: Option<String> = store.find(&key).await
    .map_err(|e| StoreError::Backend(e.to_string()))?;
//  ^ Result<Option<String>, E1> → Result<Option<String>, StoreError>
//  puis `?` : Err → return Err(...), Ok(opt) → on continue avec opt

// Étape 2 : transformer l'absence métier en erreur
let value: String = maybe.ok_or(StoreError::NotFound)?;
//  Some(value) → Ok(value) → `?` extrait value et continue
//  None        → Err(NotFound) → `?` fait return Err(NotFound) immédiatement
```

Enchaînement compact (même logique en une ligne) :
```rust
let value = store.find(&key).await
    .map_err(|e| StoreError::Backend(e.to_string()))?
    .ok_or(StoreError::NotFound)?;
```

`.ok_or(err)` vs `.ok_or_else(...)` :
- `.ok_or(StoreError::NotFound)` : `err` est évaluée **avant** l'appel, même
  si c'est `Some` (ok si c'est juste un variant d'enum sans allocation).
- `.ok_or_else(closure)` : la closure n'est exécutée que si `None` — à
  préférer si construire l'erreur coûte (allocation `String`, `format!`,
  appel de fonction).

Inverse : `.ok()` fait `Result<T, E>` → `Option<T>` (`Ok(v)` → `Some(v)`,
`Err(_)` → `None` en **perdant** l'erreur — à utiliser seulement quand le
détail de l'erreur n'a pas d'importance).

## Pièges rookie

| Piège | Réalité |
|---|---|
| « `.ok_or()` n'évalue rien si `Some` » | Si : l'argument est évalué avant l'appel ; pour du coûteux, `.ok_or_else(...)` |
| « `.ok()` inverse sans perte » | Non : il **jette** l'erreur (`Err → None`) ; seulement si le détail n'importe plus |
| « `?` sur un `Option` fabrique une erreur » | Non : il renvoie `None` ; la fonction doit renvoyer `Option` |
| « `ok_or` est comme `unwrap` » | Non : il ne panique pas, il fabrique une erreur typée (§5) |
| « On peut mélanger `Option` et `Result` avec `?` » | Non sans conversion ; `.ok_or(...)` est justement la conversion |

## En une ligne

> **En une ligne :** `.ok_or(e)` / `.ok_or_else(...)` transforment `Option<T>` en `Result<T, E>` (`None` → `Err(e)`) pour utiliser `?` — `ok_or_else` seulement si construire l'erreur coûte.
