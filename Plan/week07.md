# Week 7: Formal model in TLA+

**Exit check:** The model checker verifies the protocol for a small configuration.

## Day 1: Learn basics
- **Build:** Install the TLA+ VS Code extension and TLC.
- **How:** Work through a small two-process example: states, actions, invariants.
- **Test:** Run TLC once.
- **Done when:** You can read a counterexample.

## Day 2: Model state
- **Build:** `model/Delivery.tla`: one delivery, two workers, a queue, a lease.
- **How:** Model attempts with a small bound and time as a lease-expired action.
- **Test:** `TypeOK` invariant.
- **Done when:** Model runs.

## Day 3: Actions
- **Build:** Publish, claim, send, save, ack, crash, redeliver, expire, sweep.
- **How:** Match the code; comment each action with its file.
- **Test:** Explore all states.
- **Done when:** No unintended deadlock.

## Day 4: Safety
- **Build:** Final states never change; only the lease owner saves.
- **How:** Add `SentAtMostOnce` separately and watch it fail.
- **Test:** Read the trace.
- **Done when:** You can show why external delivery is at-least-once.

## Day 5: Liveness
- **Build:** Every accepted delivery eventually finishes.
- **How:** Use weak fairness on relay, worker and sweeper, and bounded crashes.
- **Test:** Remove the sweeper: the property must fail.
- **Done when:** Sweeper is justified by the model.

## Day 6: Match code and model
- **Build:** Turn counterexamples into simulation tests.
- **How:** Fix any mismatch.
- **Test:** Run sim.
- **Done when:** Both agree.

## Day 7: Write up
- **Build:** `docs/model.md` with configuration and limits.
- **How:** Say it verifies the model, not the TypeScript.
- **Test:** Run TLC in CI.
- **Done when:** Reproducible.
