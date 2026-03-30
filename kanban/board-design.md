# Board Design

**Last reviewed:** 2026-03-20
**Review cadence:** Quarterly

## Columns

| Column | Purpose | Entry criteria | Exit criteria |
|---|---|---|---|
| **Backlog** | Unrefined ideas and incoming requests. Not committed to. | Any team member or stakeholder can add items. | Item has been refined and meets the [Definition of Ready](../agreements/definition-of-ready.md). |
| **Ready** | Refined, prioritised items the team can pull. | Meets Definition of Ready. Ordered by [prioritisation policy](../pull-policies/prioritisation.md). | A developer with capacity pulls it. |
| **In Dev** | Actively being developed. Code is being written behind a feature switch. | Pulled by the developer doing the work. | All PRs are reviewed, approved, and merged. Feature switch is in place. |
| **UX Review** | Design/UX validation of the implemented change. | Dev work is complete and deployed (behind feature switch, enabled in a review environment). | UX has reviewed and approved the user-facing behaviour. If changes are needed, the item is flagged for rework in place (see Rework Policy below). |
| **Testing** | Manual / exploratory testing. The team shares this responsibility — any team member (not the author) can pull an item here. | UX review passed. | A team member other than the author confirms the acceptance criteria are met and no regressions found. |
| **TQA** | Test Quality Assurance — automated test coverage is written and passing. | Manual testing passed. | Automated tests (e.g., Selenium, API tests) are written, passing, and merged. |
| **SO Approval** | Service Owner sign-off before the feature switch is enabled for users. | Automated tests passing, all prior stages approved. | SO approves the rollout plan, or requests changes. |
| **Done** | Delivered and verified. Feature switch is confirmed working in production (off by default, ready for incremental rollout). | SO approval granted. Item meets the [Definition of Done](../agreements/definition-of-done.md). | N/A — items are archived periodically. |

The key rule: **every column must have a clear purpose and explicit entry/exit criteria.** If the team adds or removes columns, update this table.

## Rework Policy — Never Move Cards Backwards

Items always flow left to right. If an issue is found during UX Review, Testing, TQA, or SO Approval:

1. **The card stays in the column where the issue was found.** Do not move it back to In Dev.
2. **Flag the card as "Needs Rework"** using a tag, label, or visual indicator (e.g., red flag).
3. **The author fixes the issue** while the card remains in place. This makes it visible that the column has a stuck item consuming capacity.
4. **Once fixed, the person responsible for that column re-verifies.** The card continues forward only after passing again.

### Why no backwards movement?

- Moving cards back hides rework — the board looks like items are flowing when they're actually cycling.
- It breaks cycle time and stage time metrics — you can't tell how long Testing really takes if items keep leaving and re-entering.
- Keeping the card in place creates healthy pressure: if Testing is always full of flagged items, the team can see it and discuss at the retro why items are arriving with defects.

### What to track

- **Rework count** — how many times an item gets flagged per column. Track this on the card itself.
- **Rework rate** — percentage of items flagged in each column. A high rate in Testing suggests weak exit criteria for In Dev. A high rate in UX Review suggests design wasn't involved early enough.
- Review rework trends at the retrospective.

## Swimlanes

Use swimlanes to separate work by class of service (see [prioritisation.md](../pull-policies/prioritisation.md)):

| Swimlane | Content |
|---|---|
| **Expedite** | Production incidents and critical blockers. Max 1 item. |
| **Standard / Fixed date** | Normal feature work and deadline-driven items. |
| **Intangible** | Tech debt, tooling, documentation. At least 1 item should be in flight. |

## Card Colours

### Left-border colour (status indicator)

| Colour | Meaning |
|---|---|
| **Green** | Done in the current state — ready to be pulled to the next column. |
| **Blue** | An open pull request exists (expected for columns where a PR is normal). |
| **Purple** | An open pull request exists but is abnormal for the current state (e.g., PR still open in Testing or TQA). |
| **Red** | The issue was moved forward without completing all prior checklist items (e.g., Definition of Done criteria from a previous state were skipped). |

### Card background colour

| Colour | Meaning |
|---|---|
| **White** | Normal — the card is progressing without issues. |
| **Yellow** | Flagged — the story cannot progress, either because of a discovered bug or an external dependency. |

## Card Conventions

Each card should include:

- **Title** — short, descriptive, starts with a verb (e.g., "Add payment retry logic")
- **Class of service** — tag or label indicating expedite / fixed date / standard / intangible
- **Acceptance criteria** — what "done" looks like for this specific item
- **Feature switch name** — the switch that gates this change (mandatory, see [Definition of Done](../agreements/definition-of-done.md))
- **Size indicator** (optional) — T-shirt size or story points if the team finds it useful for forecasting

---

*Changelog:*
| Date | Change |
|---|---|
| 2026-03-20 | Initial version |
| 2026-03-30 | Added card colour definitions (left-border status indicators and flagged background) |
