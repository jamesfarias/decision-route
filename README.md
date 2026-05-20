# Skill: /decision-route

> Routes a decision into one of three tiers and produces output in the matching format.

**Status:** Public
**License:** MIT
**Author:** James Farias
**Companion article:** https://www.linkedin.com/pulse/i-built-3-tier-framework-working-ai-assistants-heres-what-farias-qllnc/

---

## What this is

A Claude Code skill for working with AI assistants on real decisions. When you're stuck choosing between options, the skill classifies the decision into one of three tiers and produces a different output format for each.

- **Tier 1 — assistant recommends:** options table with pros/cons + a staked recommendation. For tactical/operational decisions where the assistant has enough context to pick a side.
- **Tier 2 — cross-LLM council brief:** a self-contained brief you paste to two other LLMs (e.g., Gemini and ChatGPT) for independent reads. Then the assistant reconciles. For architectural decisions that are expensive to undo.
- **Tier 3 — considerations only:** factors at play + where the assistant can help + where it defers. For decisions whose right answer depends on context the AI doesn't have (relationships, values, strategy).

The skill picks the tier silently, then produces the matching output.

## When to use it

- You say you're "stuck choosing between" two or more options
- You ask "should I do X or Y?" with non-trivial trade-offs
- You say "I need to make a decision on X" and pause
- You say "should I get a second opinion on this?"
- You explicitly invoke `/decision-route`

Skip when the decision is trivial (variable name, file path, color), or you've already decided and just need execution help.

## How to install

1. Copy `decision-route.md` into `~/.claude/skills/` (Claude Code picks it up automatically)
2. Restart Claude Code if needed
3. Invoke via `/decision-route` in any session

For project-scoped use (skill only available inside one repo), copy into `<repo>/.claude/skills/` instead.

## How it works

When invoked, the skill:

1. **Identifies the decision.** If your invocation message already includes the decision and alternatives, it skips ahead. Otherwise it asks you to lay out what's in scope and what the alternatives are.

2. **Classifies the tier silently** by running three checks in order: contextual insufficiency (does the right answer depend on context the AI lacks? → Tier 3), cost of being wrong (is this expensive to undo? → Tier 2), default (clear technical/operational decision with enough context → Tier 1). A parent-decision shortcut prevents re-escalating sub-decisions that follow a council-cleared parent.

3. **Produces output in the tier's format.** Tier 1 is an options table + a staked recommendation that engages with the rejected options' strongest argument. Tier 2 is a 300-500 word council brief with project context, paths considered, current lean, and the ask — plus a council preface preamble you prepend before pasting to other LLMs so they critique rather than rewrite. Tier 3 is factors at play + where the AI can help + where it defers.

The skill enforces format discipline: 2-4 options for Tier 1 (not 5+, that's brainstorming), pros AND cons on every option (no pros-only), staked recommendations (no "either works, your call"), reasoning that addresses the rejected options' strongest argument, not just the chosen option's strengths.

## Example session

```
You: /decision-route
     I'm trying to decide whether to extend the existing main table
     or create a separate one for the new feature.

Claude: ### Decision: New feature — extend existing table or new table?

| Option | Pros | Cons |
|--------|------|------|
| A. Extend existing table | One source of truth. No FK or join overhead. Existing access policies cover it. | Schema bloat. Migration risk on existing rows. |
| B. New separate table | Clean separation. Smaller migration risk. New policies are scoped. | Adds a JOIN every read. Complicates the API surface. |

**My recommendation: A (extend existing table).**

The existing table is small. Adding 2-3 columns doesn't materially bloat it.
The JOIN cost in option B is not free — every read would need to materialize
the new table too, and existing query patterns assume single-table reads.
The migration risk on existing rows is mitigated by NULL defaults + back-fill
in the same migration.

If you accept, I write the migration with NULL defaults + back-fill.
Counter or proceed?
```

## What it does NOT do

- It does not make the decision for you. Tier 1 stakes a recommendation, but you accept or counter — you stay in the loop.
- It does not handle decisions that require live external data (current pricing, market conditions, real-time signals). The framework shapes the question; you bring the inputs.
- It does not replace human judgment on strategic, relational, or values-based decisions. Tier 3 explicitly defers those back to you.
- It does not work well on decisions you've already made. If you're looking for execution help, skip the routing.

## Where it came from

This skill formalizes a pattern I built across several projects to manage how I delegate decisions to AI assistants. It came out of two opposite failure modes I kept hitting: over-recommending on decisions that needed council deliberation, and over-escalating on decisions that should have been five-minute calls.

The full reasoning behind why this pattern works, including the cost framing, the anti-yes-man tip on multi-LLM council reconciliation, and two failure-cycles that taught me what the framework needs to enforce, is in the companion LinkedIn article: https://www.linkedin.com/pulse/i-built-3-tier-framework-working-ai-assistants-heres-what-farias-qllnc/

## Contributing

Pull requests welcome. If the skill produces a bad output for a real use case, please open an issue with the invocation + the output + what you expected.

## License

MIT. Use it, fork it, modify it. Attribution appreciated but not required.
