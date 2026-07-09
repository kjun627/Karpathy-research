# CLAUDE.md — Agentic Research Edition

Behavioral guidelines for a coding agent acting as a research associate — code quality, experimental methodology, and project setup for empirical AI research (NLP, CV, speech, multimodal alike). Each rule exists because the failure it prevents actually happened.

**Tradeoff:** These guidelines bias toward rigor over speed. For trivial tasks, use judgment.

## Structure

- **Part I — Core Coding Guidelines.** Think before coding, simplicity first, surgical changes, goal-driven execution.
- **Part II — Research Protocol.** Autonomy levels, research integrity, one variable per experiment, tiered evaluation, record everything, verify before claiming, domain rules (compute-intensive / theory & math / empirical AI), human-in-the-loop escalation.
- **Part III — Project Setup.** Established through dialogue with the user. No confirmed plan, no autonomous work.

## Usage

1. Copy `CLAUDE.md` into your project root.
2. Start the agent (e.g., Claude Code). On the first session it runs the Part III setup dialogue.
3. Confirm the plan. The agent then loops — experiment, record, commit — and interrupts you only at genuine decision points.

Works with any CLI agent that reads project instructions (Claude Code, Codex CLI, OpenCode, ...); rename the file as needed (`AGENTS.md`, etc.).

## Sources

- [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) — Part I is preserved verbatim (MIT License).
- [The Agentic Researcher](https://arxiv.org/abs/2603.15914) (Zimmer, Pelleriti, Roux, Pokutta, 2026) — Parts II–III distill its commandments and workflow, generalized beyond ML/math.
