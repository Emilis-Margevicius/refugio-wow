# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a documentation repository for the Flyt Refugio team's "Way of Working." It contains team processes, guidelines, standards, and procedures — not executable code. All content is Markdown-based.

## Documentation Principles

- **Living documents** — every file should have a clear owner and a review cadence (e.g., quarterly). Stale docs erode trust.
- **One concept per file** — keep files focused. A single agreement or policy is easier to link, review, and update than a monolithic wiki page.
- **Start with "why"** — each document should open with the problem it solves or the goal it serves before describing the "what" and "how."
- **Be concrete** — prefer specific examples, thresholds, and checklists over vague principles. "WIP limit of 3 per person" is better than "limit work in progress."
- **Date decisions** — when recording an agreement, include when it was made and when it should be revisited.

## Recommended Repository Structure

```
/
├── README.md                  # Overview, purpose, and navigation index
├── CLAUDE.md                  # Guidance for Claude Code
├── kanban/
│   ├── board-design.md        # Column definitions, swimlanes, card types
│   ├── wip-limits.md          # WIP limits per column/person and escalation rules
│   ├── flow-metrics.md        # Which metrics the team tracks (cycle time, throughput, etc.)
│   └── cadences.md            # Standup, replenishment, delivery planning, retrospectives
├── agreements/
│   ├── definition-of-ready.md # Entry criteria before work is pulled
│   ├── definition-of-done.md  # Exit criteria before work is considered complete
│   ├── working-agreements.md  # Core hours, communication norms, meeting etiquette
│   └── on-call.md             # On-call rotation, escalation paths, incident response
├── pull-policies/
│   ├── pull-principles.md     # How and when work is pulled (vs. pushed), signaling capacity
│   ├── prioritisation.md      # How the team decides what to pull next (e.g., cost of delay, classes of service)
│   └── blockers.md            # How blocked items are handled, escalation, SLA for unblocking
├── engineering/
│   ├── code-review.md         # PR conventions, review turnaround expectations
│   ├── branching.md           # Branch naming, trunk-based vs. feature-branch strategy
│   └── ci-cd.md               # Deploy pipeline expectations, rollback procedures
└── retrospectives/
    └── YYYY-MM-DD.md          # One file per retro with outcomes and action items
```

## Writing Guidelines for Way-of-Working Documents

### Kanban Practices
- Define every column on the board: its purpose, entry criteria, and exit criteria.
- State WIP limits explicitly and document what happens when a limit is breached (e.g., stop starting, swarm, escalate).
- Record which metrics the team inspects and how often (e.g., cumulative flow diagram reviewed weekly).

### Agreements
- Use a consistent template: **Context → Agreement → Review date → Owner**.
- Distinguish between hard rules (must follow) and guidelines (should follow, exceptions allowed).
- Keep a changelog section at the bottom of each agreement so the team can see how it evolved.

### Pull Policies
- Describe how team members signal they have capacity (e.g., moving their avatar, posting in a channel).
- Document the order in which work is selected: expedite items first, then by class of service, then by age.
- Clarify who is allowed to pull work into each stage (e.g., only the downstream role pulls).

### Retrospectives
- Name files by date (`YYYY-MM-DD.md`) for easy chronological browsing.
- Structure each retro as: **What went well → What didn't → Action items (with owner and due date)**.
- Link action items back to the agreement or policy they resulted in changing.

## Formatting Conventions

- Use ATX-style headings (`#`, `##`, `###`).
- Use tables for structured comparisons (e.g., column definitions, classes of service).
- Use checklists (`- [ ]`) for action items and audit criteria.
- Link between documents using relative paths so navigation works on GitHub and locally.
- Keep lines under 120 characters where practical for readable diffs.
