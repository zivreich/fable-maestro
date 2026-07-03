# Fable Maestro

A [Claude Code](https://claude.com/claude-code) skill that makes Claude Fable 5 delegate like a maestro: **Fable plans, briefs, and reviews every diff — Opus writes the code — Sonnet runs the errands.** Quality first; Fable-quota savings fall out of the structure.

## Why

Fable 5 burns subscription limits roughly **2x faster than Opus 4.8** — and by default every subagent a Fable session spawns *inherits Fable*, so token-heavy implementation work silently runs at the most expensive tier. Yet what makes Fable worth driving with is judgment: decomposition, architecture, review. Opus writes excellent code when handed a precise brief.

Fable Maestro codifies that split:

| Work | Runs on |
|---|---|
| Planning, briefs, cross-file integration, reviewing every diff, final synthesis | **Fable** (your session) |
| All code that lands — features, fixes, refactors, tests, migrations | **Opus** subagents |
| Read-only chores — codebase search, doc lookups, running tests/builds and reporting | **Sonnet** subagents |
| Anything at all | never **Haiku** |

Three hard rules do most of the work:

- **Sonnet never edits files.** If a "simple" chore turns out to need an edit, it reports back and the edit goes up-tier. You never wonder whether landed code came from a weaker model.
- **Nothing lands unread.** Fable reads every diff a builder produces — the actual diff, not the agent's report — before anything is called done.
- **Escalate up, never down.** High stakes (auth, payments, data integrity), one-way doors (migrations, public API shapes), or fuzzy specs raise the routing floor. The most critical code stays with Fable itself, with Opus doing adversarial *verification* instead of construction.

It also knows when **not** to delegate: tiny well-specified edits and pure Q&A stay inline, because a brief + spawn + review round trip costs more than just doing them.

## Install

```bash
npx skills add zivreich/fable-maestro
```

Or clone directly:

```bash
git clone https://github.com/zivreich/fable-maestro ~/.claude/skills/fable-maestro
```

That's it. The skill auto-triggers on substantive coding tasks in any session you drive with Fable (`/model fable`). No configuration, no dependencies.

## Verified behavior

Benchmarked with paired with-skill / without-skill runs on implementation, bug-fix, and trivial-edit tasks (assertions checked programmatically from each run's delegation log):

- Implementation was routed to an Opus builder; the orchestrator reviewed both changed files against its brief before reporting done.
- Sonnet agents were used only for read-only test runs and scouting — zero file edits.
- The trivial single-file task was done inline with **zero** agents spawned (no over-delegation).
- A one-character bug fix pinned by a failing test was correctly judged "tiny" and fixed inline rather than paying an Opus round trip.

The trade: on medium tasks, delegation adds wall-clock time (a fixed orchestration overhead); in exchange, the expensive session model spends tokens only on planning and review. On large tasks the overhead amortizes and parallel builders can beat a single inline session.

## Related mode

For long grind sessions where even orchestration-level Fable spend is too much, Claude Code's advisor tool is the complementary setup: `/model opus` + `/advisor fable` runs Opus as the main model with Fable auto-consulted at key decision points. The skill mentions it; it doesn't switch it on.

## Credits

The orchestration skeleton (handoff packets, context firewall, report-vetting) is inspired by BuilderIO's `efficient-fable` skill and the community `frugal-fable` adaptation. Fable Maestro inverts their frugality-first philosophy into quality-first: Opus as the sole code-writer, no Haiku tier, mandatory diff review, and escalation *upward* on stakes, reversibility, and ambiguity.

## License

MIT
