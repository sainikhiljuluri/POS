---
name: new-feature
description: Plan and implement a new feature using the explore → plan → TDD → commit loop
disable-model-invocation: true
argument-hint: "<feature description>"
---

Implement this feature: $ARGUMENTS

Follow the full loop. Do not skip steps.

## 1. Explore (read-only)

- Identify the files and modules this feature will touch.
- Read each of them. Note existing patterns you should match.
- If domain rules are unclear, ask the user before proceeding.

## 2. Plan (write, do not implement)

Produce a written plan covering:
- Files to create or modify
- New types / schemas / migrations
- Test strategy — which behaviors get unit tests vs integration tests
- Edge cases (empty inputs, offline, hardware failure, concurrent writes)
- Rollback / feature-flag story if the change is risky

Wait for the user to approve the plan before writing code.

## 3. Implement (TDD)

For each piece of behavior:
1. Write a **failing** test that expresses the behavior.
2. Run it — confirm it fails for the right reason.
3. Write the minimum code to make it pass.
4. Refactor if needed.
5. Move to the next behavior.

## 4. Verify

- `npm test` — entire suite green
- `npm run lint` — clean
- If UI: run the dev server and exercise the feature in the browser

## 5. Summarize

Report what changed, what's tested, and what is intentionally left out. Do
not commit — the user decides.
