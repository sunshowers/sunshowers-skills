---
name: rust-hygiene
description: "The code hygiene rules Rain (sunshowers) applies when reviewing Rust: where items go, when a helper or wrapper is slop, how to model types and errors, naming, and what tests should assert. Use whenever writing or modifying Rust that Rain will review, before handing over a diff (your own or an agent's), and when reviewing Rust code or a Rust diff."
---

# Rust hygiene

These rules come from Rain's reviews and from review comments on Rain's pull requests. Each
one was flagged at least once as slop. Read them before writing Rust, and check your diff
against them before handing it over. A diff that compiles and passes tests can still fail
every rule here.

The rules are grouped by theme. The first group lists the mistakes that come up most often,
so start there.

## The usual suspects

These are the patterns that most often make code read as machine-written. Check every diff
for them.

1. **A trivial wrapper.** A function or closure whose body is a struct literal, one call,
   or a one-to-one match onto constructors adds a name to learn and a hop to follow, and
   buys nothing. Write the literal or the call at each site instead. This applies to test
   helpers too: `fn listed(entries) -> Status { Status::Listed { requests: entries } }`
   and `fn read(db, id) { db.get(id).await.expect(..) }` are both slop. A helper that
   computes something, such as offsetting a base timestamp, is fine.

2. **A free function that builds a value of one type.** If a function's job is to produce
   a `T`, put it on `T`: `T::new(..)`, or a named associated function such as
   `TqDecision::for_status(..)`. `fn request_status(..) -> RequestStatus` and
   `fn write_outcome(..) -> WriteOutcome` should be `RequestStatus::new` and
   `WriteOutcome::new`.

3. **Something spliced between a type and its impl.** A type's definition sits directly
   above its `impl` blocks. Never put other structs, enums, constants or helpers between
   `struct Foo` and `impl Foo`. Supporting types go after the main type's impls, grouped by
   what they're for. To check, list the top-level items in order and make sure each type is
   followed by its own impl. Order them as the type, then its inherent `impl`, then its
   trait impls.

4. **A one-hop method.** A method that only calls another method and matches on the result
   should be folded into its caller or its callee. Chains like
   `drive_with_timeout → Driver::drive → drive_request → drive_powering_off` make readers
   follow four hops to find one step.

5. **`Result` or `Either` for a split where neither side is an error.** If `Err` means
   "stop here and report this", the reader has to be told that. Write a named enum
   instead:

   ```rust
   enum WriteOutcome {
       Updated(Row),
       Stopped(Activity),
   }
   ```

6. **Scaffolding for a later change.** A one-variant enum, a placeholder variant, or a
   distinction that nothing in the current commit uses belongs in the commit that needs it.
   Every new item needs a caller in its own commit.

7. **Clever control flow.** Reach for the version where each case says what happens.
   Folding three identical lines into one by threading a `std::ops::ControlFlow` through a
   match, then acting on it later, is harder to read than the repetition it removes.

8. **A local enum standing in for a bool.** "Enums over bools" is about what a type tells
   its callers. Inside one function, a well-named `let mut located = false;` is clearer than
   a two-variant enum defined just for it. Better still, derive the value from data you
   already hold.

9. **A fix that adds when it could delete.** Many violations can be fixed either by adding
   a proper type or by deleting the distinction that needed one. Ask first whether the
   thing needs to exist at all: does any caller act differently on this variant, field,
   method or wrapper? If not, delete it. A fix that adds an item should say why deleting
   doesn't work.

## Placement and structure

- **Put `use` statements at module level**, never inside functions or test bodies, and
  keep them sorted. Test-only imports go in the test module.
- **Import types instead of path-qualifying them inline**: `DateTime<Utc>`, not
  `chrono::DateTime<chrono::Utc>`. Keep a path only where two names clash.
- **Keep lists alphabetical**: imports, dependencies, and similar lists.
- **Write one `let` per value.** Don't bind a tuple of unrelated values, as in
  `let (a, b) = (x(), y());`.
- **Reduce rightward drift** with an early `return` or with `.map_err(..)?`.
- **Bind a long `match` scrutinee with `let` first.** If the expression after `match`
  or `if let` wraps onto several lines, rustfmt opens the block with `) {`, which is
  hard to read. Write `let outcome = f(..);` and then `match outcome {`.
- **Wrap macro calls by hand to the configured width.** rustfmt doesn't format the
  arguments of macros that use non-standard syntax, such as slog's `info!(log, "msg";
  "key" => value)`, so these lines can run past `max_width` (80 columns in omicron).
  Put one argument per line, as rustfmt would for a function call.
- **Order items for a reader going top to bottom.** In an `impl`, put constructors first,
  then the operations in the order callers use them, with each method's helpers after it,
  caller before callee. A free helper that several methods share goes after the type's
  impls. When a later commit adds methods, fit them into this order instead of reshuffling
  what is there.
- **Put shared helpers in a shared module**, not in the module of their first caller.
- **Use a builder** once `new_x`, `new_x_with_y` and `new_x_with_z` start multiplying.
- **Don't build an intermediate collection only to drain it into another one.** If a
  function returns an `IdOrdMap` that its caller immediately empties into a second map,
  have it return a `Vec`, and insert once.
- **Don't chain `ToString`, `collect` and `join`.** Writing into a `String` with a
  separator allocates once:

  ```rust
  let mut sep = "";
  for member in members {
      swrite!(text, "{sep}{member}");
      sep = ", ";
  }
  ```

- **Be wary of adding `itertools` helpers** where a plain loop is as short.
- **When extracting code into a new crate, move it verbatim first**, then clean it up.
  Never keep two copies.
- **A new crate's `lib.rs` holds only `mod` lines and `pub use` re-exports.** Constants
  and types go in the module they belong to.

## Types and API design

- **Use newtypes and smart constructors** for domain values, not loose primitives, and
  prefer enums to bools in a public API or a field.
- **Make illegal states unrepresentable.** If two fields can only appear together, they
  belong in one enum variant. If a field is always equal to, or can be derived from,
  another, don't store it. Compute it with a method instead.
- **Don't encode an invariant only in a doc comment.** Put it in the return type, for
  example by returning `Option<Error>` from a check.
- **Match exhaustively.** Don't use a `_` wildcard on enums your crate owns, and don't use
  inline `matches!`. When a variant is added, the compiler should point at every place that
  needs a decision.
- **Find the guarantee before handling a state.** Ask how the state could happen. If a
  schema constraint, a compare-and-swap, or the type itself rules it out, rely on that
  guarantee rather than adding a check that can never fire. For example, don't re-check the
  state of a row that a compare-and-swap just wrote.
- **Treat corrupt external data as an error, not a panic.** If a database or a remote
  service returns data that breaks an invariant, such as duplicate rows or a value that
  violates a CHECK, fail the operation with an internal error. `expect` and `panic!` are
  for programmer errors only.
- **Use `IdOrdMap` (from iddqd) for id-keyed collections**, including internal state.
  Build literal maps with `id_ord_map! { a, b }`. `collect()` into an `IdOrdMap` silently
  keeps only one of two items with the same key.
- **Use named fields for complex wrappers.** A tuple struct is fine for a thin newtype,
  but a `Display` wrapper or anything holding more than one meaningful value gets named
  fields.
- **Gate test-only constructors** behind `#[cfg(test)]` or a `testing` feature.
- **Generate a mirrored fieldless enum with `strum::EnumDiscriminants`** rather than
  writing a second copy by hand. Keep one source of truth for related sets.
- **Don't use `impl Trait` in argument position.** Use a named generic parameter.

## Naming

- **A name says what a thing is.** Avoid `data`, `tmp`, `manager` and other vague names,
  and translate reviewer or agent jargon into the code's own vocabulary before it reaches
  the code.
- **Say which thing, and when.** `state_before` and `state_after` are clearer than a bare
  `state` and a `current_state`. A label like `moved concurrently to:` says what happened.
- **Don't reuse a word for something it already means nearby.** Don't call what one run of
  a task did its "outcome" if readers will take "outcome" to mean the final result.
  "Activity" says what it is.
- **Match the name to its neighbours.** If the surrounding code says `min_acks`, don't
  invent `acks_to_commit`. If a function is called `drive_waiting_for_trust_quorum`, call
  its result type `WaitingForTrustQuorumOutcome`.
- **Name variants after everything they cover**, not after one case.
- **Placeholders say what they are**, for example "unimplemented".
- **Give similar functions a suffix that tells them apart**, such as `_batched`, and don't
  add a third near-synonym type name.

## Errors, panics and logging

- **Error messages answer three questions:** what happened, why, and how to fix it.
- **Keep internal conditions out of operator-facing text**, and never put raw errors from
  lower layers, such as SQL or RPC error strings, in text an operator reads.
- **`expect`, `assert` and `panic` messages say what should hold**, not what went wrong:
  `.expect("each cubby is listed once")`, not `.expect("duplicate cubby")` or
  `.expect("cubby")`.
- **Pass an owned `String` to error constructors**: `Error::internal_error(format!(..))`,
  not `&format!(..)`.
- **Log levels mean something.** `error` needs attention, `warn` might, `info` is
  informational, and `debug` is for debugging. A condition the code retries automatically
  is rarely an `error`.
- **Check whether a type already logs its error chain** before wrapping it. A type that
  derives `SlogInlineError` does.

## Tests

- **Name new test modules `mod tests`**, start them with `use super::*;`, and don't
  re-import anything the parent module already imports.
- **Organize a test module by area.** Shared helpers come first, then one section per
  area, each with its own helpers and then its tests, labeled `// --- Area ---`. Don't
  order tests by which commit added them.
- **Assert whole values.** Compare the entire struct, row or status, not one field or
  `is_err()`. A test that checks only `.kind()` misses everything else.
- **Build expected values from the real code** where the test is about wiring. For
  example, build expected operator text by calling the real renderer, and test the wording
  itself in one snapshot test.
- **Use expectorate snapshots** for rendered text, and regenerate them on purpose.
- **Keep tests deterministic.** Don't sleep; synchronize explicitly.
- **Don't write table tests whose cases depend on state left by earlier cases.** Prove
  coverage of an enum with `strum::VariantArray`.
- **Write fixed UUIDs with `from_u128` and a hex literal** grouped with underscores, rather
  than parsing a string.
- **Default to declining a reviewer's "add a test"** unless the test adds real value.

## Comments and docs

Write comments and docs with the `rain-prose-style` skill. If the user's instructions say
how comments should be written (for example, as markers for the user to fill in), follow
them. In addition:

- **Docs match the code.** When you change behavior, fix the doc in the same change.
- **Don't say the same thing twice**, and remove leftovers from edits.
- **Name the referent** instead of writing "it" or "the config".
- **Say what happens next.** For each state, say whether it is final or retried.
- **Explain the design choices a reader will wonder about**, such as why a background
  task runs in passes.
- **Link each TODO to an issue.**

## Before you hand over a diff

1. Read the whole diff yourself, including any diff an agent produced. Passing clippy and
   tests says nothing about the rules above.
2. List the top-level items in each touched file in order, and check that every type is
   directly followed by its own impl.
3. Run `jj diff --stat` (or `git diff --stat`) before and after a round of fixes. If the
   fixes grew the code, check each addition against usual suspect 9.
4. Look for one-call helpers, one-hop methods, free functions that build a single type,
   one-variant enums, and `Either` or `Result` used for non-errors.
5. Grep for `expect`, `unwrap` and `panic!` in non-test code, and confirm that each one
   guards a programmer error rather than external data.
6. Build and test every commit you touched before it's pushed, and say plainly when a
   change hasn't been built.
