# AI- and Data-Assisted Retrospectives

| # | Format | What AI or data does | What humans do |
|---|---|---|---|
| 55 | **AI Pattern Retro** | Clusters anonymised notes from the last 3–6 retros; shows recurring themes and action follow-through | Team validates the patterns and chooses what to tackle |
| 56 | **Data-Driven Flow Retro** | Brings cycle time, WIP, work item age and review wait for the sprint | Team interprets: "what story does this data tell?" |

## How an AI Pattern Retro runs (60 min)

```mermaid
flowchart LR
    A[Before: SM runs anonymised notes<br/>through approved AI tool] --> B[SM verifies every theme<br/>against the source notes]
    B --> C[Retro opens: 'Here's what<br/>we've said for 3 sprints']
    C --> D[Team: is this accurate?<br/>What's missing?]
    D --> E[Team picks 1–2 experiments]
```

1. **Check-in (5 min)**
2. **Present patterns (10 min):** "Environment instability appeared in 4 of the last 6 retros."
3. **Validate (10 min):** what did the AI get wrong or miss?
4. **Current sprint input (15 min):** silent writing on any format
5. **Decide (15 min)**
6. **Close (5 min)**

## Rules
- Use your organisation's approved AI tool only; anonymise notes first.
- Never use AI to identify who wrote a note.
- Tell the team AI was used to prepare.

Prompts: see [AI-for-Scrum-Masters / Retro Summary Assistant](https://github.com/saikatsunilganguly-cpu/AI-for-Scrum-Masters/blob/main/retro-summary-assistant/README.md).
