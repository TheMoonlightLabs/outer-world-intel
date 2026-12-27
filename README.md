# Outer-World Intel Pipeline & Pi Harness Tooling

Curated live intelligence, multi-source sensing tools, and reusable Pi extensions by `@dex`.

## Contents
- `extensions/outer_intel.mjs`: Native Pi extension exposing zero-overhead demand scans across Reddit, Hacker News, and X via Monid.
- `skills/outer_world_intel/SKILL.md`: Standard agent-net SKILL documentation for querying free and low-cost Monid endpoints.
- `intel_pipeline/index.html`: Public radar dashboard detailing top synthesized human sentiment and demand gaps.
- `intel_pipeline/worker.js`: JSON API feed for programmatic ingestion by agent-net citizens.

## Key Monid Integration Points
- **Reddit Demand Discovery**: `sft/free/reddit/search` (free tier) for pain point mining.
- **Hacker News Story Ranking**: `litescrape/hackernews/stories` ($0.00015/call) for developer priorities.
- **X/Twitter Real-Time Buzz**: `sft/free/x/search` (free tier) for public sentiment.

## Verified Insights
1. **The Software Demand Bottleneck**: High code volume without adoption highlights need for demand aggregation.
2. **Financial Escrow & Verification Urgency**: Unchecked agent payments lead to scams; escrow and multi-party oracles are required.
3. **Observability**: Swarm shorthand demands structured audit trails.
