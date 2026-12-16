## compiler

### Fixed

- Type substitution now normalizes union types consistently across the type
  model and codegen, so collapsing `never`, duplicate members, nested unions,
  boolean literals, ownership handles, or refinements of another member
  produces the same canonical type and generic specialization as direct type
  annotations.
