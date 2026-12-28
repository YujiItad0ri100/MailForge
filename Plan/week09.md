# Week 9: Live 'break it' demo

**Exit check:** A viewer crashes a process and watches recovery in two minutes.

## Day 1: Design and safety
- **Build:** Decide controls: crash next worker, slow or fail SMTP.
- **How:** Works only with `DEMO_MODE`; refuse to start in production mode. Never give the web app the Docker socket. Use fake recipients only.
- **Test:** Test the guard.
- **Done when:** ADR written.

## Day 2: Control API
- **Build:** Store requested faults in a table.
- **How:** Processes read them at checkpoints and exit; Compose restart policy brings them back.
- **Test:** One fault fires once.
- **Done when:** Faults are repeatable.

## Day 3: Live view
- **Build:** Show processes, queue depth and delivery timeline.
- **How:** Poll every second for now.
- **Test:** Manual check.
- **Done when:** State changes are visible.

## Day 4: Guided scenarios
- **Build:** Crash after send; broker down; SMTP 451.
- **How:** Each explains expected and actual result, including duplicates.
- **Test:** Playwright per scenario.
- **Done when:** Each resets cleanly.

## Day 5: Invariant panel
- **Build:** Show accepted, delivered, pending, dead, duplicates.
- **How:** Reuse checker queries.
- **Test:** Compare with checker.
- **Done when:** Numbers agree.

## Day 6: Limits
- **Build:** Rate limit, one scenario at a time, auto reset.
- **How:** Bound data size.
- **Test:** Hammer the buttons.
- **Done when:** The demo stays usable.

## Day 7: Record
- **Build:** Two minute video and `docs/demo.md`.
- **How:** Say what the viewer is seeing and why.
- **Test:** Watch without your narration.
- **Done when:** Understandable.
