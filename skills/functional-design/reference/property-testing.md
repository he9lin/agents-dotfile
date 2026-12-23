# Property-based testing for the functional core

Pure core functions are ideal for property tests: no mocks, no setup, and generators explore the inputs you didn't think of. Use them alongside a few example-based tests that document the important cases.

## When

Add property tests when adding or changing pure functions that parse, validate, calculate, transform, combine or transition state. Skip them for thin glue and for shell code.

## Library by stack

Pick from the stack in the project's `docs/agents/PROJECT.md`:

| Stack | Library |
|---|---|
| Elixir | StreamData (`ExUnitProperties`) |
| TypeScript / Effect | fast-check (or Effect's `Arbitrary` derived from `Schema`) |
| Python | Hypothesis |
| Rust | proptest |
| F# / .NET | FsCheck |
| Scala / ZIO | ZIO Test generators (`Gen`, `check`) |

## Generators

- Build generators for domain types, not raw primitives: generate a `CheckNumber`, a `PaymentMethod` union with all its cases, a valid `Payment` record. Reuse the smart constructors so generated values are always valid.
- For invalid input (parsers, validators), generate raw values separately and check the constructor rejects exactly the invalid ones.
- Bias toward edges: empty collections, zero, boundaries, very large values, duplicate keys, unicode, time zone and DST boundaries.

## Properties that pay off

| Property | Example |
|---|---|
| Round-trip | `parse(render(x)) == x`; `decode(encode(x)) == x` |
| Invariant preserved | every transition keeps the state machine in a legal state; totals stay non-negative |
| Idempotence | `normalize(normalize(x)) == normalize(x)`; applying the same command twice equals once |
| Order independence | combining in any order gives the same result, when the domain says it should |
| Oracle | the optimized version equals a simple, obviously correct version |
| Interpreter agreement | `run` and `describe` agree on what a model does |
| Metamorphic | adding an item never decreases the subtotal |

## When a property fails

Read the shrunk counterexample first. Turn it into an example-based regression test, then fix the code (or the property, if it encoded a wrong belief about the domain, and update CONTEXT.md through domain-modeling).
