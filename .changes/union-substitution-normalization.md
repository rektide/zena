## compiler

### Fixed

- Type substitution now normalizes union types consistently across the type
  model and codegen, so collapsing `never`, duplicate members, nested unions,
  boolean literals, or ownership handles produces the same canonical type and
  generic specialization as direct type annotations.
