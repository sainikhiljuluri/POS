## Why

<!-- What problem does this solve? Link the issue / incident / request. -->

## What changed

<!-- Bullet the behavior change, not the line-by-line diff. -->

## Test plan

- [ ] `npm run typecheck` passes
- [ ] `npm run lint` passes
- [ ] `npm test` passes
- [ ] New/changed behavior is covered by a test
- [ ] For domain changes: ≥ 90% line coverage on touched files
- [ ] For UI changes: verified in dev server + included screenshot/video
- [ ] For DB changes: migration is reversible OR documented as forward-only

## Risk / rollback

<!-- What happens if this breaks in prod? How do we revert? -->

## Security checklist (delete if not applicable)

- [ ] No secrets, keys, or PII in diff
- [ ] No PAN, CVV, track data, or PIN anywhere in the change
- [ ] Inputs from external sources (hardware, network, user) are validated
- [ ] Permission / deny rules in `.claude/settings.json` untouched OR change reviewed by 2
- [ ] New dependency: justified in the PR body, lockfile committed

## Fiscal / audit checklist (delete if not applicable)

- [ ] Receipt numbering remains gap-free monotonic
- [ ] Audit log entries remain append-only (no UPDATE/DELETE)
- [ ] Idempotency key handling unchanged or reviewed
