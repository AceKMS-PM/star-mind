---
tags: [rust, sommaire]
---

# Concepts Rust — aide-mémoire langage

Fiche générale sur le langage, découpée en **notes autonomes** dans `Rust/` :
le socle (types, collections, mémoire, motifs) puis les mécanismes de
conception (erreurs, traits, généricité, organisation du code). Pas un cours
complet : chaque note va droit au mécanisme, avec les raisons de conception et
les pièges qui comptent. Chaque note suit le même moule (Définition rookie,
Analogie, pièges rookie, En une ligne).

Fil conducteur : le socle du langage ([[01-types|§1]]–[[04-match-conditions|§4]]),
les erreurs ([[05-erreurs-result|§5]], [[16-erreurs-personnalisees|§16]]–[[18-thiserror-anyhow|§18]]),
l'abstraction ([[06-traits|§6]]), les closures ([[21-closures|§21]]),
les itérateurs ([[22-iterators|§22]]),
le passage de paramètres ([[07-copy-reference|§7]],
[[13-references|§13]]), l'organisation du code ([[08-modules|§8]],
[[14-cargo|§14]], [[15-lib-main|§15]]), le partage en mémoire
([[09-box|§9]]–[[11-arc|§11]]), la mutabilité dynamique ([[20-refcell|§20]]),
la concurrence ([[23-threads-arc-mutex|§23]]) et ses traits marqueurs
([[24-send-sync|§24]])
et la généricité ([[19-generiques|§19]]).

## Sommaire des notes

- §1 — [[01-types|Types — valeurs, tailles, conversions]]
- §2 — [[02-collections|Collections — Vec, HashMap, slices et itérateurs]]
- §3 — [[03-stack-heap|Stack vs heap — où vivent les valeurs]]
- §4 — [[04-match-conditions|match et conditions — if, if let, motifs]]
- §5 — [[05-erreurs-result|Gestion des erreurs — Result, ?, match, .map_err(), .expect()]]
- §6 — [[06-traits|Traits — le contrat abstrait]]
- §7 — [[07-copy-reference|Copy vs référence — quand passer par valeur, quand emprunter]]
- §8 — [[08-modules|Modules, pub, et imports (use)]]
- §9 — [[09-box|Box<T> — propriété unique et allocation sur le tas]]
- §10 — [[10-rc|Rc<T> — shared ownership par reference counting (mono-thread)]]
- §11 — [[11-arc|Arc<T> — partage entre threads]]
- §12 — [[12-ok-or|.ok_or() / .ok_or_else() — pont Option<T> → Result<T, E>]]
- §13 — [[13-references|Références, emprunts et sucre syntaxique du point]]
- §14 — [[14-cargo|Cargo — package, crate, module : trois niveaux distincts]]
- §15 — [[15-lib-main|lib.rs vs main.rs — bibliothèque vs binaire]]
- §16 — [[16-erreurs-personnalisees|Erreurs personnalisées — un enum, pas une String]]
- §17 — [[17-from|impl From — la conversion qui fait marcher ? tout seul]]
- §18 — [[18-thiserror-anyhow|thiserror / anyhow — générer au lieu d'écrire]]
- §19 — [[19-generiques|Génériques — écrire une fois, compiler par type concret]]
- §20 — [[20-refcell|RefCell<T> — mutabilité dynamique, vérifiée à l'exécution]]
- §21 — [[21-closures|Closures et Fn / FnMut / FnOnce — capturer et appeler une fonction]]
- §22 — [[22-iterators|Itérateurs — paresse, adaptateurs et consommation]]
- §23 — [[23-threads-arc-mutex|Threads, Arc et Mutex — concurrence et état partagé]]
- §24 — [[24-send-sync|Send et Sync — les traits marqueurs de la concurrence]]
