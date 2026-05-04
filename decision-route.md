---
name: decision-route
description: Use when the user is trying to make a decision and asks for help structuring it; when the user has stated multiple options and needs a recommendation; when the user says they're "stuck choosing between" things; or when explicitly invoked via /decision-route. Routes the decision into one of three tiers (assistant recommends / cross-LLM council brief / considerations-only) and produces output in the matching format. Skip for trivial decisions (variable names, colors, file paths) and for decisions the user has already made.
version: 1.0.0
license: MIT
author: James Farias
---

# Skill: Decision Route

## Purpose

Most people working with AI assistants face a constant routing problem: which decisions deserve a structured recommendation from the AI, which deserve an outside read from multiple models, and which the user has to figure out alone? Defaulting to one mode for everything fails in opposite directions. Half-built recommendations lead to bad architecture. Over-escalation to multi-model council passes burns time on decisions that should have been five-minute calls.

This skill walks through a three-tier framework. Tier 1: the assistant recommends, the user decides. Tier 2: cross-LLM council brief — the user pastes to multiple models for independent reads, then the assistant reconciles. Tier 3: considerations only, the user decides without an assistant recommendation.

The skill asks what kind of decision the user is in (or infers from the message), classifies it into a tier silently, then produces output in the format that matches the tier.

## When to invoke

- User says they're "stuck choosing between" two or more options
- User asks "should I do X or Y?" with non-trivial trade-offs
- User says "I need to make a decision on X" and pauses
- User says "should I get a second opinion on this?"
- User explicitly invokes `/decision-route`

Skip when:
- The decision is trivial (variable name, file path, color)
- The user has already made the decision and is asking for execution help
- The decision is purely emotional or personal (not a tractable problem the framework can shape)

## Instructions

When invoked, follow these steps in order.

### Step 1: Identify the decision

If the user's invocation message already includes the decision and alternatives, skip ahead to Step 2.

Otherwise, ask:

> What decision are you trying to make? Lay out what's in scope and what the alternatives are.

Wait for the user's reply before proceeding.

### Step 2: Classify the tier (silently — don't ask the user)

Apply this decision tree IN ORDER. The contextual-insufficiency check runs first because routing to Tier 1 when context is missing produces confidently-wrong recommendations.

1. **Contextual insufficiency check (Tier 3 trigger).** Does the right answer depend on context the assistant genuinely lacks? Personal/strategic positioning, customer relationships, the user's values, fundraising or growth posture, internal politics, taste calls? If YES → Tier 3, even if the decision otherwise has a technical surface. The signal: the assistant finds itself making assumptions about the user's strategic context to produce a recommendation. That's the contextual-insufficiency signal — route to Tier 3 instead of guessing.

2. **Cost-of-being-wrong check (Tier 2 trigger).** Is this expensive to undo? Schema changes with referential integrity, auth model decisions, public API surface, anything that locks in a contract with external systems, anything where being wrong costs days or weeks of rework → lean Tier 2.

3. **Default (Tier 1).** If neither of the above fires AND the assistant has enough context to stake a real position AND the decision has a clear technical or operational shape → Tier 1.

4. **Parent-decision shortcut.** Has a Tier 2 council pass already been done on the parent decision? If yes, the sub-decisions are usually Tier 1. Don't escalate every implementation choice that follows a council-cleared architectural decision.

If the routing is genuinely ambiguous, default to Tier 1 output AND flag at the end: "This may warrant a council pass if you want — let me know."

### Step 3a: Tier 1 — produce options table + recommendation

Format:

```
### Decision: [the question, in the user's words]

| Option | Pros | Cons |
|--------|------|------|
| A. [name] | [1-3 specific pros] | [1-3 specific cons] |
| B. [name] | [pros] | [cons] |
| C. [name] | [pros] | [cons] |

**My recommendation: [option].**

[Reasoning that addresses the strongest counter-argument from the rejected options. State the trade-off being made, don't pretend there isn't one.]

[Optional: scope-limit or caveat on the recommendation]

If you accept, I do [next action]. Counter or proceed?
```

Discipline rules:
- 2-4 options. One option is a recommendation, not a decision. 5+ is brainstorming.
- Pros AND cons on every option. A pros-only option is suspicious.
- Stake a position. "Either works, your call" defeats the format.
- Reasoning addresses the rejected options' strongest argument, not just why the chosen option is good.
- End with a concrete next action — what happens if the user accepts.

### Step 3b: Tier 2 — produce council brief

Format:

```
### Council brief: [the question]

**Project context** (1-2 sentences for the outside reader who hasn't seen this conversation):
[what the project is, what they need to know to evaluate the question]

**The architecture slice** (the specific surface this decision affects):
[the system component, file, or interaction the decision modifies]

**What I'm trying to figure out:**
[the actual question, framed as a fork an outsider can react to]

**Paths I've considered:**

Path A: [name]
- [what it is, in 2-3 sentences]
- Pros: [specifics]
- Cons: [specifics]

Path B: [name]
[same shape]

[Path C if relevant]

**My current lean** (so the outside reader can react TO a position, not brainstorm with me):
[the path I'd pick today, with reasoning]

**The ask:**
What am I missing? Is the lean correct? Are there paths I haven't considered? Edge cases I've underweighted?
```

Discipline rules:
- Brief should be self-contained. The outside reader (a different LLM, a peer) hasn't seen the conversation.
- Always include a current lean. Briefs that ask "what should I do?" produce "interesting opinions" rather than reactions.
- Open questions only. Don't ask the council to ratify what's already locked.
- ~300-500 words. Briefs longer than 500 words drown the open question.

After producing the brief, tell the user: "Paste this to two other LLMs (e.g., Gemini and ChatGPT) independently. **Prepend this preamble** so the council voices give critical feedback instead of yes-man agreement or rewriting your work:

> *You are one voice in a council I'm using to pressure-test this decision. You are not the executor. Review the brief and surface what's missing, what's underweighted, what edge cases I haven't considered. Do not rewrite the proposal. Do not pick a different path than the one I'm leaning. Tell me what would change YOUR mind about the lean if you were the one making this call.*

When you have both reads back, share them and I'll reconcile."

The preamble matters because LLMs default to helpful-executor mode. Without role-framing they try to solve the problem rather than critique the proposed solution — which produces "interesting opinions" rather than the rigorous critique that's actually useful at this tier.

### Step 3c: Tier 3 — produce considerations only

Format:

```
### Considerations: [the question]

**Factors at play:**
- [Factor 1, with data points if available]
- [Factor 2]
- [Factor 3]

**Where I can help:**
- [Specific data, comparable cases, framework for thinking about it]

**Where I defer to you:**
- [Why this decision is yours alone — personal context, strategic positioning, relationship dynamics, values, or operational reality I lack visibility into]
```

Discipline rules:
- Tier 3 is rare. Most decisions the assistant has enough context to recommend on. If the skill routes to Tier 3 frequently, that's a signal to ask the user for more context rather than perpetually deferring.
- Even without recommending, surface the ACTUAL factors. "There are considerations on both sides" is not Tier 3 output.

## Anti-patterns

- **Asking the user to classify the tier.** The assistant classifies; the user decides on the output.
- **Producing 5+ options when 3 would do.** Many options is brainstorming, not decision-shaping.
- **Listing only pros without cons.** Every option has costs. A pros-only option is suspicious.
- **Hedging the recommendation.** "Either works, your call" defeats the Tier 1 format.
- **Reasoning that only justifies the chosen option.** The reasoning section must engage with the rejected options' strongest argument, not just enumerate the chosen option's strengths.
- **Drift from format.** If the skill produces something other than the three formats above, the discipline is gone.
- **Blurring tiers.** A Tier 1 output with "you might also want to council this" tacked on is muddled. Pick a tier and produce its format cleanly.
- **Speculating about your own capabilities before testing them.** When a tool or path appears blocked, test the alternatives empirically before declaring something impossible. Saying "I can't do X" without verifying that EVERY plausible path is blocked is a category error — the assistant is describing the limits of one tool, not its actual capability. Same pattern applies to user-facing tools: before producing a Tier 3 "where I defer" output that says "I can't help with X," verify you actually can't. If a quick check would unblock you, do the check first.
- **Council voice without role-framing.** When sending a Tier 2 brief to a multi-LLM council, prepend the council preface (see Step 3b output) so the receiving LLMs know to critique rather than rewrite. Without role-framing, LLM councils default to helpful-executor mode and produce "interesting opinions" rather than rigorous critique.

## Examples

### Example 1 — Tier 1 (assistant recommends)

User: "I'm trying to decide whether to add the new feature to my existing main table or create a separate one."

The assistant produces:

```
### Decision: New feature — extend existing table or new table?

| Option | Pros | Cons |
|--------|------|------|
| A. Extend existing table | One source of truth. No FK or join overhead. Existing access policies cover it. | Schema bloat. Migrations risk affecting existing rows. |
| B. New separate table | Clean separation. Smaller migration risk. New policies are scoped. | Adds a JOIN every read. Complicates the API surface. |

**My recommendation: A (extend existing table).**

The existing table is small (one row per scope unit). Adding 2-3 columns doesn't materially bloat it. The JOIN cost in option B is not free — every read would need to materialize the new table too, and the existing query patterns assume single-table reads. The migration risk on existing rows is mitigated by NULL defaults + back-fill in the same migration.

If you accept, I write the migration with NULL defaults + back-fill. Counter or proceed?
```

### Example 2 — Tier 2 (council brief)

User: "I need to figure out the auth model for letting end users log into the new portal."

The assistant produces:

```
### Council brief: End-user portal auth model

**Project context:** [Product] is multi-tenant SaaS. End users today access functionality via a one-time provisioning token (no portal login). We're now adding a portal where they can review past activity; they need a way to log in.

**The architecture slice:** auth flow for end users. Today only managers/admins authenticate via the standard auth provider.

**What I'm trying to figure out:** what's the right auth model for end users?

**Paths considered:**

Path A: Real password authentication
- Users create email + password.
- Pros: standard, recoverable.
- Cons: password friction at adoption time. Reset-password flow becomes support burden.

Path B: Magic link from existing client app
- User clicks "View Portal" in client → mints short-lived signed URL → opens browser auto-logged-in.
- Pros: zero passwords. Client token is the underlying credential.
- Cons: user can't log in without the client app. Doesn't work from phone.

Path C: Email magic link
- User enters email, gets magic link, clicks, logged in.
- Pros: works from any device.
- Cons: user must know their email is in the system.

**My current lean:** Path B for V1, layer Path C in V2 once a user asks "I want to check this from my phone." Preserves zero-password philosophy. Cost: doesn't solve mobile, which probably matters more than I'm weighting today.

**The ask:** Is the lean right, or is mobile-from-day-one important enough that Path C should be V1? Anything I'm missing about the magic-link-via-app flow?
```

After: "Paste this to two other LLMs independently with the council preface preamble. When you have both reads back, share them and I'll reconcile."

### Example 3 — Tier 3 (considerations only)

User: "Should I price the Pro tier at $99 or $149?"

The assistant produces:

```
### Considerations: Pro tier pricing — $99 vs $149

**Factors at play:**
- Per-customer monthly cost (compute + third-party APIs) is a known floor — confirm where your $99 vs $149 lands relative to it.
- Competitive anchor: where do mid-market peers price? Mid-market expectations cluster in defined ranges per category.
- Annual contract incentive: customers paying $99/mo annually feel different from $149/mo monthly. Discount structure matters more than headline number.

**Where I can help:**
- Cost telemetry math (if instrumentation exists, can rerun against more profiles)
- Competitive pricing research
- Conversion-rate analysis for the discount structure once data exists

**Where I defer to you:**
- Customer willingness-to-pay is your read, not mine. You've talked to prospects; I haven't.
- Strategic positioning question (premium vs. accessible-tier) depends on your fundraising/growth posture
- Sales motion: high-touch enterprise vs. self-serve mid-market changes which price clears
```
