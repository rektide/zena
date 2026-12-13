## compiler

### Added

- Inferred generic calls, methods, and `new` expressions defer record literals
  containing arrow fields so other arguments provide callback parameter types
  and callback return types infer remaining type arguments.

### Fixed

- Record literals checked during generic inference no longer register
  provisional field adaptations against unsolved type parameters or replace
  actual field types such as `() => never` with the uninstantiated parameter
  type.
- Deferred closures and callback records in generic calls now see assignments,
  narrowings, and moves from already-solved preceding arguments.
