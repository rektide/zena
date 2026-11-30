---
type: Proposal
title: Inference from callback records
description: Check callback bodies with the known input types and adapt record fields once the generic call's signature is known.
resource: /docs/design/callback-record-inference.gpt62a.md
status: proposed
generated: {by: 'model:openai/gpt-6.2-astra#high', at: 2026-11-30}
sources:
  - {
      resource: 'opencode://ses_dd52f9516ffeNECVf8uCkmktQj',
      title: 'Reduced both failures and inspected the checked model at 979cc546',
    }
  - {
      resource: 'https://github.com/rektide/effna/blob/5d852b0bfa96e88f4aa13c2d3f9928b51a043f8c/doc/zena-wants.md',
      title: 'Effna matcher request',
    }
---

# Inference from callback records

```zena
function apply<A, B>(a: A, h: {f: (x: A) => B}): B {
  return h.f(a);
}
export function main(): void {
  let result = apply(40, {f: (n: i32): i32 => n + 2});
  console.log(`${result}`);
}
```

This should print `42`. At `979cc546`, it passes checking, then fails at
`-O1` and `-O2` with `zir unsupported: record literal field type @main`.
Here “inline” means the record literal is written at the call site; it is an
ordinary boxed record. There is no `inline` parameter.

[Effna's `matchEffect`](https://github.com/rektide/effna/blob/5d852b0bfa96e88f4aa13c2d3f9928b51a043f8c/doc/effect.md#handle-or-replace-typed-failures)
has two such fields. From `p: Effect<A, E, R>` the checker knows the success
input `A`, the failure input `E`, and the service requirement `R`. Each handler
returns `Effect<B, F, R>`. The call should infer `B` and `F` from those
returns. For example, handlers can replace the source `String` error with
`i32`, or discharge it with `never`. Both branches must fit the same signature.

## Evidence from the checked model

For the `apply` example, `checkCompilation` gives the callee type arguments
`[i32, i32]`, the record type `{f: (i32) => i32}` and the field value type
`(i32) => i32`. But `getFunctionAdaptationDirect` on the arrow also gives
`(i32) => i32` → **`(A) => B`**. The same inspection of the annotated Effna
example gives the right five arguments `[i32, i32, String, never, never]` and
two adaptations targeting `(A) => Effect<B, F, R>` and `(E) => Effect<B, F, R>`.
Writing the five arguments explicitly gives the same result type with neither
adaptation. That call and the separately bound annotated record run at both
optimization levels, as in the [two forms in Effna's conformance test](https://github.com/rektide/effna/blob/5d852b0bfa96e88f4aa13c2d3f9928b51a043f8c/conformance/base-probe.zena#L31-L45).

The argument-type pass in [`checker/calls.zena`](../../packages/compiler/src/lib/checker/calls.zena)
checks the literal against the declared parameter before substituting type
arguments. The [record literal check](../../packages/compiler/src/lib/checker/expressions.zena)
checks each value with its expected field type and immediately registers an
adaptation. For unequal function signatures [the registration](../../packages/compiler/src/lib/checker/adaptation.zena)
writes both a node entry and a reachability dependency. On the final check
the signatures agree, so nothing replaces the first entry. Restoring the flow
pointer between passes does not undo either write. ZIR applies the recorded
wrapper before storing the closure in the concrete field.

Two smaller changes to the example expose separate problems:

- With `class Item(value: i32)`, `apply(new Item(40), {f: (n) => n.value + 2})`
  reports `Property 'value' does not exist on type 'A'`. The generic call
  defers a bare arrow with a missing parameter annotation, but misses one
  inside a record. The later check knows `n: Item`; the earlier error remains.
- For a parameter `{f: () => T}` and an actual `(): never` arrow, the actual
  record is assignable to the declared one. The literal then takes the
  contextual record type. Inferring from that type gives `T = T`. A probe
  returning `Tag<T>` records `Tag<T>` at the nongeneric caller instead of
  `Tag<never>`. Testing assignability before registering a wrapper would not
  recover the missing evidence here.

## Checker change

1. In an inferred, non-overloaded generic call, recognize a direct record
   literal of named arrow fields facing a closed record of functions. Include
   fully annotated and zero-parameter arrows: they also need to wait before
   adapting. Keep this argument out of the ordinary check against the raw
   formal. Use the existing inference from independent arguments to substitute
   the known types into its fields (`A`, `E` and `R` in the matcher).
2. Check each arrow once with its partially substituted function context.
   The existing function checker supplies missing parameter types, honors
   annotations and returns the arrow's own `FunctionType`. Keep those types
   by field name for this call. Pass the resulting **actual** record and the
   declared formal to [`inferTypeArg`](../../packages/compiler/src/lib/checker/generics.zena);
   it already walks records, functions and nominal type arguments. A missing
   annotation copied from an unsolved formal is not independent evidence.
   An enclosing generic caller's type parameter, supplied by an actual input,
   is valid evidence. The matcher needs no inference from a result annotation
   or search for a common union of the branches.
3. Use the existing defaults, constraints and call instantiation. If a needed
   argument is still unknown, diagnose the unsupported inference at the call
   or handler instead of emitting a specialization with a placeholder. Validate the
   actual fields against the **final** field types, including parameter
   contravariance and ordinary return assignability. Reuse record validation
   for missing, duplicate and unexpected names. Report an incompatible record
   or field as a type error once. For a valid literal, register field conversions
   against the final signature and record the normal contextual type on the
   literal; retain the actual type on each arrow. This also handles a necessary
   wrapper: `apply(40, {f: (): i32 => 42})` can ignore the argument, but its
   field must still be callable with one. Record no provisional adaptations or
   dependencies. No lowering change is indicated by the witnesses.

Keep the collected field types local to the call. Factoring the record check
into collection and final validation allows the latter to consume checked
values without walking the bodies again. Changing every literal to keep its
raw record type would break [construction at the contextual record layout](../../tests/language/execution/records/record-literal-conforms-to-context.zena).

### Argument order and scope

The closure's flow graph starts at its creation site. Its captures can depend
on a preceding argument: if both arms of the second argument assign an `Item`
to `item: Item | null`, `{f: (n) => item.value + n}` in the third argument
can read `item.value`. The explicit call prints `42`. The existing deferred
closure round starts at `preArgsFlow`, which predates that assignment. Merely
adding `RecordLiteral` to `isContextSensitiveClosure` and reusing the checked
type would check the capture at the wrong point.

For the data-first case, the checker can finish checking the prefix against
its already determined parameter types, including moves, in argument order.
Check the handlers at that point, finish inference, then finalize the literal
from the saved field types. A non-generic prefix argument still runs even if
it supplied no type evidence. If checking bodies in a separate round, the
flow supplied to each must include the same prefix. Do not cache the result
of checking an arbitrary record with assignments, calls or spreads off to the
side: the main argument pass would omit their effects. The witnessed scope is
a single callback-only record with independently determined inputs. Leave
overload ranking, direct-closure scheduling and staged values on their existing
paths; broader interactions such as inferring one untyped handler's input from
another handler's body need a separate witness.

## Acceptance tests

- Run the one-field example and the real inline Effna call with inferred
  outer arguments at `-O1` and `-O2`. Compare the checked call and field
  adaptations with the explicit control. Keep `succeed`'s own arguments
  explicit; the matcher should not have to infer a phantom type for a nested call.
- For a portable two-field matcher, use `Input<A,E>` with fields of both types
  and a result `Output<B,F>` with a `B` field. Use `Item` and `String` inputs
  and access the item member in an unannotated handler. Bind the calls to
  unannotated locals; pass them on to consumers of exactly `Output<i32,never>`
  and `Output<i32,boolean>`. Exercise both branches and reverse field order.
- Test the `never`-returning arrow, the required arity wrapper and the
  preceding assignment. Reject differing invariant result or error arguments
  and a handler that cannot accept the input. Check diagnostics in portable
  semantics tests with line-matched `@error:`. A standalone record still has
  no call-site context for unannotated parameters.
- Retain the [direct closure input](../../tests/language/semantics/generics/closure-param-contextual-typing.zena),
  [return inference](../../tests/language/semantics/generics/closure-return-inference.zena)
  and [missing input evidence](../../tests/language/semantics/generics/closure-only-inference.zena)
  tests. The one-field reproduction uses no superclass matching, default type
  arguments or union specialization; test it independently when porting.
