# Prioritisation

**Last reviewed:** 2026-03-20
**Review cadence:** Quarterly

## How We Decide What to Pull Next

When you have capacity, pull the highest-priority eligible item from the column to your left. Priority is determined by **class of service** first, then by **age** within that class.

## Classes of Service

| Class | Description | Target lead time | Example |
|---|---|---|---|
| **Expedite** | Production incident or business-critical blocker. Bypasses WIP limits. | As fast as possible | Payments broken, data loss |
| **Fixed date** | Has an external deadline that cannot move. | Must finish before the deadline | Regulatory compliance, partner launch |
| **Standard** | Normal work with no special urgency. | Within team's typical cycle time | Features, improvements, non-urgent bugs |
| **Intangible** | Important long-term work with no immediate deadline. | Best effort, but must not starve | Tech debt, tooling, documentation |

## Pull Order

When choosing what to pull next:

1. **Expedite** — always first. There should be at most one expedite item on the board at a time. If there are two, escalate to decide which takes precedence.
2. **Fixed date** — pull these early enough to meet the deadline. Work backwards from the due date using the team's average cycle time, plus a buffer.
3. **Standard** — pull the oldest item (the one that has been waiting longest in the ready column).
4. **Intangible** — reserve some capacity for these so they don't starve indefinitely. A useful rule of thumb: at least one intangible item should be in progress at all times.

## When Multiple Items Have Equal Priority

If two items are the same class and the same age, consider:

- **Dependencies** — does pulling one unblock other work or other teams?
- **Size** — if roughly equal value, prefer the smaller item to improve flow.
- **Skill match** — it's fine to factor in who is available, but avoid always defaulting to comfort zone work.

## What We Don't Do

- We don't re-prioritise mid-flight. Once an item is pulled into work, finish it before starting the next thing (unless it becomes blocked).
- We don't stack-rank the entire backlog. Only the items in the ready column need to be in order. Upstream prioritisation happens at replenishment.

---

*Changelog:*
| Date | Change |
|---|---|
| 2026-03-20 | Initial version |
