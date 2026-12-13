## compiler

### Added

- Type parameter defaults may reference later type parameters when the default
  dependency graph is acyclic (for example, `function f<Out = T, T>(x: T)` or
  `class Pair<A = B, B = String>`). Circular and self-referential defaults are
  rejected at declaration time.
