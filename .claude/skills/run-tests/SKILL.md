---
name: run-tests
description: Run the full test suite and fix any failures at the root cause
disable-model-invocation: true
allowed-tools: Bash(npm test) Bash(npm test:*) Bash(npm run test) Bash(npm run test:*) Bash(npm run lint) Bash(npm run lint:*) Bash(npm run typecheck) Read Edit Grep Glob
---

Run the full verification loop for this repo.

1. Run `npm test` (or `npm run test` — whichever `package.json` defines).
2. If anything fails:
   - Read the failing test file and the code under test.
   - Identify the **root cause**, not the symptom. Do not loosen assertions
     or delete tests to make them pass.
   - Fix the code (or the test, if the test is genuinely wrong and you can
     explain why).
   - Re-run until green.
3. Run `npm run lint`. Fix any violations.
4. Report:
   - Which tests failed and what the root cause was.
   - What you changed.
   - Final status of the suite.

Do not commit. Stop after reporting — the user decides whether to commit.
