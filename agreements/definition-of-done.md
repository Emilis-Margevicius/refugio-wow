# Definition of Done

**Last reviewed:** 2026-03-20
**Review cadence:** Quarterly

## Purpose

An item is "done" when it is truly finished — deployed, verified, and safe to leave alone. This is the exit gate before the Done column. No item moves to Done unless every criterion below is met.

## Checklist

Each criterion maps to one or more board columns. An item is not Done until all are met.

### In Dev
- [ ] **Code complete** — all acceptance criteria are satisfied
- [ ] **Feature switch in place** — the change is gated behind a feature switch, deployed off by default (expand-and-contract pattern). This is mandatory, no exceptions
- [ ] **Expand phase verified** — the new code path works correctly when the switch is enabled, and the old code path is unaffected when the switch is disabled
- [ ] **Code reviewed** — PR approved by at least one other team member

### UX Review
- [ ] **UX approved** — user-facing behaviour reviewed and approved by UX (with the feature switch enabled in review environment)

### Testing (shared responsibility — any team member, not the author)
- [ ] **Manually tested** — exploratory and acceptance testing passed, no regressions found

### TQA
- [ ] **Automated tests written and passing** — Selenium tests, API tests, or other automated tests covering the change are merged and green
- [ ] **No known defects** — no open bugs introduced by this change

### SO Approval
- [ ] **Service Owner approved** — SO has signed off on the rollout plan

### Done
- [ ] **Deployed to production** — the code is live (behind the feature switch). "Done" means in production, not "merged to main"
- [ ] **Contract phase planned** — if the change replaces old behaviour, there is a follow-up card to remove the old code path and the feature switch once the rollout is confirmed stable

## Expand-and-Contract Reminder

Every change follows this lifecycle:

1. **Expand** — deploy new code alongside the old, gated by a feature switch (off by default)
2. **Enable** — turn the switch on incrementally (canary → percentage → full rollout)
3. **Contract** — once stable, remove the old code path and the feature switch

The item is "done" after step 1 (expand). Steps 2 and 3 are tracked as separate cards. The contract card should be created before the original item is moved to Done.

---

*Changelog:*
| Date | Change |
|---|---|
| 2026-03-20 | Initial version |
