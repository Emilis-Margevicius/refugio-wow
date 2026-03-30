# Flow Metrics

**Last reviewed:** 2026-03-20
**Review cadence:** Quarterly

## Metrics We Track

| Metric | What it tells us | How we measure it | Review frequency |
|---|---|---|---|
| **Cycle time** | How long an item takes from "In Dev" to "Done" | Start date → done date per item | Weekly |
| **Lead time** | How long from request to delivery (includes wait time in Backlog/Ready) | Created date → done date per item | Monthly |
| **Throughput** | How many items we complete per unit of time | Count of items moved to Done per week | Weekly |
| **WIP count** | How much work is active right now | Snapshot of In Dev through SO Approval columns | Daily (standup) |
| **Blocked time** | How much of cycle time is spent waiting | Time an item carries a blocked flag | Weekly |
| **Ageing WIP** | How long current in-progress items have been in flight | Days since each item entered In Dev | Daily (standup) |
| **Stage time** | How long items spend in each column | Time per column (In Dev, UX Review, Testing, TQA, SO Approval) | Weekly |

## How We Use Them

- **Standup:** Glance at ageing WIP and WIP count. Old items get attention first.
- **Weekly:** Review cycle time trend and throughput. Are we stable, improving, or degrading?
- **Monthly:** Review lead time and blocked time. Look for systemic patterns (e.g., always blocked on the same dependency).
- **Retrospective:** Bring data. "Cycle time increased 40% this period" is more actionable than "it felt slow." Pay attention to stage time — if items consistently stall in TQA or SO Approval, that's a systemic constraint to address.

## What We Don't Do

- We don't use metrics to compare individuals. These are team-level indicators.
- We don't set arbitrary targets (e.g., "cycle time must be under 3 days"). We track trends and respond to changes.
- We don't treat throughput as a productivity score. Finishing 20 trivial items is not better than finishing 5 valuable ones.

---

*Changelog:*
| Date | Change |
|---|---|
| 2026-03-20 | Initial version |
