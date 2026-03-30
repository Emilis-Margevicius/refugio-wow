# Pull Principles

**Last reviewed:** 2026-03-20
**Review cadence:** Quarterly

## Why We Use a Pull-Based System

In a push-based system, work is assigned to people regardless of their current load. This leads to growing queues, frequent context switching, and items aging on the board — giving the illusion of progress while slowing actual delivery.

In a pull-based system, work moves forward only when the next person has capacity and actively takes it. This keeps work-in-progress low, reduces wait times, and lets the team maintain a sustainable pace.

| | Push | Pull |
|---|---|---|
| **Who decides when work starts?** | A manager or upstream process assigns it | The person doing the work selects it |
| **What happens when everyone is busy?** | Work piles up and wait times grow silently | New work stays in the backlog visibly until capacity opens |
| **Effect on WIP** | WIP grows unchecked | WIP stays within agreed limits |
| **Feedback speed** | Slow — problems hide in large queues | Fast — small queues surface blockers quickly |

The short version: **stop starting, start finishing.**

## How Pull Works on Our Board

Our board has multiple handoff points: In Dev → UX Review → Testing → TQA → SO Approval → Done. Each transition is a pull.

1. **Signal capacity.** When you finish a task (or are blocked and can't progress), look at the column to your left for the next item to pull. A UX reviewer pulls from In Dev, any team member pulls from UX Review into Testing, TQA pulls from Testing, and so on.
2. **Respect WIP limits.** Do not pull new work if your column is at its WIP limit. Instead, help unblock something already in progress — pair, review, swarm.
3. **Pull by priority order.** Pull the topmost eligible item: expedite class first, then by age (oldest first). See [prioritisation.md](./prioritisation.md) for the full order.
4. **Don't push onto others.** Never move an item into someone else's column. If your dev work is done, leave the item ready for UX Review — don't assign it to a reviewer. Let them pull it.
5. **Make blockers visible immediately.** Flag the item and raise it at the next standup (or sooner if urgent). A blocked item that nobody knows about is worse than an empty column.

## What This Means Day-to-Day

- You are trusted to manage your own workload. Nobody assigns tasks to you.
- It is okay — and expected — to have moments where you are not starting something new. Use that time to help finish something already in flight.
- If the board looks stuck, that is a signal to swarm, not to start more work.

---

*Changelog:*
| Date | Change |
|---|---|
| 2026-03-20 | Initial version |
