# WIP Limits

**Last reviewed:** 2026-03-20
**Review cadence:** Quarterly

## Current Limits

| Column | WIP limit | Notes |
|---|---|---|
| **Ready** | 16 | Upper bound — if this grows beyond the limit, stop refining and focus on delivery. |
| **In Dev** | 7 | Goal: not everyone starts something new at once. |
| **UX Review** | 3 | If this column backs up, devs should help prepare review materials or swarm on other stages. |
| **Testing** | 3 | Shared responsibility — if testing backs up, anyone on the team should pull a testing task before starting new dev work. |
| **TQA** | 3 | A growing queue here signals the team needs to invest more in test automation. |
| **SO Approval** | 3 | Keep this low — items waiting for approval are idle inventory. If this backs up, escalate. |

Per-person soft limit: **2 items** across In Dev + UX Review + Testing combined. Having 3 means something is being neglected.

> These are starting points. Tune them based on flow metrics — if cycle time is growing, lower the limits.

## What Happens When a Limit Is Breached

1. **Stop starting new work.** Do not pull another item.
2. **Help finish something.** Look at items closest to Done — can you review, pair, test, or unblock?
3. **If the breach persists after standup**, discuss as a team whether to:
   - Swarm on the oldest in-progress item
   - Drop or park a lower-priority item
   - Escalate a blocker (see [blockers.md](../pull-policies/blockers.md))

## Expedite Exception

Expedite items bypass WIP limits by definition — but the team should still be aware of the cost. Every expedite item displaces standard work. If expedites are frequent, that's a systemic problem to address at the retrospective.

---

*Changelog:*
| Date | Change |
|---|---|
| 2026-03-20 | Initial version — limits are placeholders, tune after 2–4 weeks of data |
| 2026-03-30 | Updated with actual WIP limits from the Jira board |
