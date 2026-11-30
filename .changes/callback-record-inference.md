## compiler

### Added

- Inferred generic calls can type unannotated callbacks in a trailing record
  literal from earlier arguments and infer type arguments from callback returns.

### Fixed

- Function wrappers for fields in an inferred callback record use the final
  signature, so passing annotated callbacks in the record compiles.
