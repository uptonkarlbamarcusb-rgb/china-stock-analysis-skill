# China Stock Analysis Skill

A Codex skill for structured research on Chinese equities, including A-shares, Hong Kong stocks, and China ADRs.

It is designed for research assistance rather than personalized investment advice. The skill focuses on fundamentals first, then incorporates announcements, news flow, valuation context, and watchlist tracking.

## What It Covers

- Single-stock analysis for A-shares, Hong Kong stocks, and China ADRs
- Earnings and financial statement review
- Announcement and news impact analysis
- Valuation snapshots and peer comparison
- Watchlist management and post-earnings review workflows
- Structured report templates for fast reads, full writeups, tracking notes, and data cards

## Repository Structure

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── analysis-framework.md
    ├── data-source-playbook.md
    ├── report-template.md
    └── watchlist-template.md
```

## Install

Copy this folder into your local Codex skills directory:

```bash
cp -R china-stock-analysis /path/to/your/skills/
```

If you use the same setup as this workspace, the local skills directory is typically:

```bash
~/.claude/skills/
```

Restart Codex after installation so the new skill is picked up reliably.

## Usage

Examples:

- `Use $china-stock-analysis to analyze Kweichow Moutai as a long-term compounder.`
- `Use $china-stock-analysis to compare CATL, BYD, and EVE Energy.`
- `Use $china-stock-analysis to review the latest earnings update for Tencent and refresh my watchlist view.`

## Notes

- The skill prefers official disclosures and recent data.
- Time-sensitive questions should always be answered with fresh data instead of model memory.
- Outputs should be treated as research support, not investment advice.
