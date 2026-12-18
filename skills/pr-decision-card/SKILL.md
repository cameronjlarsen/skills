---
name: pr-decision-card
description: >-
  Use when reviewing a PR, diff, or branch to build a risk-gated, mental-model
  decision card (defaults to standalone HTML; optionally publishes to a Grok Bot
  Page or host Artifact).
---
# PR Decision Card

Build a risk-gated, mental-model review card for a pull request, diff, or branch.

## 1. Risk gate first
Before building a card, classify the change:
- **Low risk** (tests, wiring, renames, tiny read-only wrappers outside critical/core domains, clean CI): **skip the card** unless the user explicitly asked for one. Return a 1-2 line verdict in chat: risk level, what changed, anything automated bots missed (usually "nothing"), and a recommendation.
- **Medium or High risk**, or **critical domain code** (money paths, calculations, auth, data integrity, public contracts — unless truly trivial): **build a card**.

## 2. Verify reachability (no theoretical bugs)
Read the full diff, linked issue/work item, existing bot comments, and the real callers, validators, schema/DB constraints, and sibling code in the repo.
- **Focus on what automated review bots missed.** Do not repeat bot threads as a findings list.
- **Prove reachability first.** Before calling anything a bug, trace actual callers, validators, and constraints to confirm it can physically happen.
- **Drop unreachable issues.** If a bot thread is unreachable or a false positive, mark it as noise in the 1-line bot rollup so the reviewer ignores it.
- **Separate unseen prod-data guesses.** If something only breaks if production has a certain data shape you cannot verify, never call it a bug. Either drop it or put it in a 1-line unverified data note.
- **Assume companion PRs release together** unless told otherwise; flag real contract mismatches (names, types, nullability, routes), not deploy order.

## 3. Card structure (4 tight sections)
Keep the card scannable in one sitting. Do not repeat the same finding across sections.

### 1. Risk and net-new signal
- **Risk tier** (`High` / `Medium` / `Low`) + one-line reason.
- **Verdict** (`Approve` / `Ask <author>` / `Needs your eyes`) + compact PR metadata (repo, author, tip commit, CI, votes, clickable PR and issue links).
- **What the bots missed:** ONLY net-new, reachability-verified issues. If none, write "Nothing verified beyond the automated checks."
- **Bot threads (1-line rollup):** One line summarizing existing bot threads (e.g., "1 verified reachable bug (#123), 1 partial fix (#124), 2 style nits").

### 2. Shape of the change (mental model first)
- **Routes, interfaces, and DTOs:** Compact view of new/changed endpoints, request/response shapes, and key service interfaces with exact signatures.
- **End-to-end call stack:** Visual call tree or flow diagram tracing one main request or transaction from entrypoint to persistence/side effects, clearly marking `[NEW]` vs `[EXISTING]` calls.

### 3. Importance-first walkthrough (2-4 chapters)
Order chapters by importance so the reviewer can stop after any chapter having seen what matters most:
1. Heart of the change first.
2. Downstream consequences and guardrails next.
3. Collapse wiring, DI, config, and routine tests into one short trailing line ("Safe to skip").

For each chapter:
- Clear concept or question heading (never a filename paraphrase).
- 2-4 short plain sentences: what it does, why it is shaped this way, and what it changes.
- A focused code or interface excerpt (just enough to picture the mechanism, not every line) with clickable source line links.

### 4. Where to look
- 2-3 clickable line links with one sharp question each (only spots that genuinely need human judgment).
- Optional pinned comment draft(s) ONLY if something warrants asking. Mark clearly as **Draft only** — never post comments or vote unless the user explicitly asks.

## 4. Prose discipline
Optimize for understanding with the fewest words possible. Every word must earn its place.
- Short sentences, plain active verbs ("blocks", "skips", "writes", "checks", "returns").
- Sentence-case headings. No em dashes. No repeating the same point twice.
- Cut AI filler and inflated abstractions ("orchestrates", "leverages", "surface area", "parity alignment", "contract boundary", "ensures").
- Mark every claim as verified or inferred when not directly proven from code.

## 5. Output format
- **Default — standalone HTML:** Write one self-contained `.html` file (inline CSS, clean single-column layout, readable code blocks, clean call-stack visual, clickable source links, zero external dependencies) so it opens directly in any browser. Save it to disk and return the file path or link.
- **Optional — Page or Artifact:** When the user asks for an interactive Page or Artifact (or when running inside Grok Bot where native Pages are the standard review surface), publish the exact same 4-section layout using the host's Page/Canvas or Artifact tool instead of HTML, and return the link in 1-2 lines.
