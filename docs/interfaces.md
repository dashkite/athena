# Athena Interfaces

This document defines the architectural boundaries for `@dashkite/athena`.
For complete signatures and parameter descriptions, read [Reference](reference.md) and [README](../README.md).

## Public Interface

The public interface contains the rules engine classes, evaluators, registry modules, and extension protocols exported to external consumers via `@dashkite/athena`.
Callers and external callback or evaluator implementations at this boundary are untrusted.
Public entry points MUST enforce invocation preconditions via `@dashkite/generic` dispatch and fail fast on unknown actions or invalid rule registrations, while callers integrating external evaluators, delegators, or state hooks MUST treat values returned by custom protocol methods as untrusted external outputs.

- **Primary Rules Engine ([`Athena`](reference.md#athena), default and named export)**:
  - [`Athena.make`](reference.md#make): Constructs a new engine instance configured with optional `initialize`, `clone`, and `equal` state lifecycle hooks.
  - [`conditions`](reference.md#conditions) and [`condition`](reference.md#condition): Registers dictionaries or individual condition predicates (accepting `{ name, run, when }` objects, 2-tuples, or 3-tuples).
  - [`actions`](reference.md#actions) and [`action`](reference.md#action): Registers dictionaries or individual state-mutating action callbacks (accepting `{ name, run, when }` objects, 2-tuples, or 3-tuples).
  - [`rules`](reference.md#rules): Binds action or derived condition names to prerequisite condition lists conforming to the [`Rule Schema`](reference.md#rule-schema), failing fast when a referenced target is unregistered.
  - [`each`](reference.md#each): Creates a scoped [`Aggregator`](reference.md#aggregator) bound to a collection selector function for element-wise rule compilation.
  - [`start`](reference.md#start): Evaluates rules reactively as a generator or async generator yielding `rule`, `change`, and `done` events, supporting `"sync"` or `"async"` modes, custom evaluators, and iterator delegation.
  - [`run`](reference.md#run): Evaluates rules to fixed-point equilibrium and returns the final state (or a Promise resolving to it) in `"sync"` or `"async"` mode.
- **Collection Macro Builder ([`Aggregator`](reference.md#aggregator))**:
  - `conditions`, [`condition`](reference.md#condition-1), and [`action`](reference.md#action-1): Registers local item-scoped predicates and compiles iterative collection actions into synthetic `<name>:has-targets` parent conditions and engine rules.
- **Built-In Evaluators and Rule Registries (`SyncEvaluator`, `AsyncEvaluator`, `Rules`, `Conditions`, `Actions`)**:
  - `SyncEvaluator` and `AsyncEvaluator`: Fixed-point evaluation engines (`make`, `if`, `then`, `run`, `start`) exported for direct selection or custom evaluator composition.
  - `Rules`, `Conditions`, and `Actions`: Underlying rulebase, negated-condition closure, and action registry modules re-exported at the package root.
- **Evaluator, Delegator, and State Lifecycle Protocols**:
  - Custom `evaluator` implementations passed to `start` or `run` (`evaluator.make(engine, state)` returning an object with `start(delegator)` and `run()`), `delegator` iterables or async iterables consumed via `yield from`, and custom `initialize`, `clone`, and `equal` hooks supplied to `Athena.make`: Values returned by external protocol implementations cross into the evaluation loop as untrusted outputs and must satisfy state snapshot and equality invariants enforced at the caller integration boundary.

## Internal Interfaces

Internal interfaces represent cross-module boundaries between Athena subsystems inside `src/`.
Callers at these boundaries are trusted.
These methods and combinators assume upstream dispatch contracts are satisfied and MUST NOT duplicate defensive runtime guards.

- **Rule, Condition, and Action Subsystems (`src/rules.coffee`, `src/conditions.coffee`, `src/actions.coffee`)**:
  - `Rules` (`src/rules.coffee`): Exposes `defaults`, `make`, and `register` to initialize engine state descriptors and bind rules to registered actions or derived condition predicates.
  - `Conditions` (`src/conditions.coffee`): Exposes `register`, `condition`, `parse` (handling `!` logical negation prefixes), `lookup`, and `closure` (computing deduplicated transitive prerequisite chains).
  - `Actions` (`src/actions.coffee`): Exposes `register` to merge action dictionaries into `engine.actions`.
- **Macro Compilation and Fixed-Point Evaluation (`src/aggregator.coffee`, `src/evaluators.coffee`)**:
  - `Aggregator` (`src/aggregator.coffee`): Expands `.each(selector)` rules into standard `Conditions` and `Rules` entries backed by `state.__` per-pass item tracking sets.
  - `SyncEvaluator` and `AsyncEvaluator` (`src/evaluators.coffee`): Execute synchronous zero-tick and asynchronous `await`-driven fixed-point loops over `engine.rules`, cleaning up transient `state.__` metadata upon convergence.
- **Dispatch Predicates and Continuation Combinators (`src/helpers.coffee`)**:
  - `arity`, `deferrable`, `negate`, `cat`, `assign`, `tuple`, `hasEvaluator`, `isSync`, `isAsync`, `isIterable`: Shared thenable-aware continuation combinators, collection mutators, and `@dashkite/generic` parameter predicates consumed by `src/index.coffee`, `src/conditions.coffee`, `src/actions.coffee`, and `src/aggregator.coffee`.

## Boundary Evolution

Boundaries are fluid during active development.
Authors MAY adjust boundaries between internal and public categories provided they update the Contract Triad in lockstep:
1. Update Code: Add boundary precondition validation (or protocol boundary checks) when promoting an internal symbol to public, or remove redundant defensive guards when demoting a public symbol to internal.
2. Update Tests: Add or update boundary rejection tests and postcondition assertions in the corresponding test module.
3. Update Documentation: Update both `docs/interfaces.md` and `docs/reference.md`.
