## compiler

### Fixed

- Generic calls no longer trap when substituting `never` turns a parameter such
  as `Box<Reader | Rest>` into `Box<Reader>`.
