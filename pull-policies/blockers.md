# Blockers

**Last reviewed:** 2026-03-20
**Review cadence:** Quarterly

## What Counts as Blocked

An item is blocked when it **cannot move forward** due to a dependency outside the control of the person working on it. Examples:

- Waiting on a response from another team
- Waiting on access, credentials, or environment provisioning
- Waiting on a decision from a stakeholder
- A failing dependency or external service that prevents testing/deployment

An item is **not blocked** just because it's hard, unclear, or you need to think about it. If you can take any action to move it forward, it's not blocked — it might just need pairing or a spike.

**Issues found during Testing, UX Review, or TQA are not blockers** — they are rework. The fix is within the team's control. These items stay in the column where the issue was found, flagged as "Needs Rework" (see [Rework Policy](../kanban/board-design.md#rework-policy--never-move-cards-backwards)). A test failure only becomes a blocker if it reveals an external dependency the team cannot resolve (e.g., a missing API from another team).

## How to Handle a Blocker

### 1. Make it visible immediately

- Flag the item on the board (use your board's blocked indicator — tag, flag, or label).
- Add a short note to the card: **what** is blocking it, **who** or **what** you're waiting on, and **when** you raised it.

### 2. Communicate

- Post in the team channel so others are aware.
- If the blocker depends on another team, reach out to them directly — don't wait for the next standup.
- Mention it at the daily standup regardless, so the whole team has visibility.

### 3. Set an escalation clock

| Time blocked | Action |
|---|---|
| **0–1 day** | Owner attempts to resolve directly |
| **1–2 days** | Raise at standup, Scrum Master helps remove the impediment |
| **3+ days** | Escalate to management or the blocking team's lead |

Adjust thresholds for expedite items — escalate immediately if an expedite is blocked.

### 4. Don't just wait

While the item is blocked:

- Pull the next eligible item (if within WIP limits).
- If you're at your WIP limit, swarm on someone else's work — pair, review, test.
- Do not start work that exceeds the WIP limit just because your current item is blocked. The blocker is the problem to solve, not a reason to overload the system.

## Tracking and Learning

- Review the age and cause of blockers at each retrospective.
- Look for patterns: if the same team or dependency blocks us repeatedly, address it structurally (e.g., shared Slack channel, liaison role, API contract).
- Track **blocked time** as part of flow metrics to understand how much of our cycle time is wait time.

---

*Changelog:*
| Date | Change |
|---|---|
| 2026-03-20 | Initial version |
