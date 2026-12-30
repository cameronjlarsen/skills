---
name: plain-language
description: Fit a document to its reader and their task. Use when the user asks to draft, rewrite, or review text in plain language, or for a specific audience.
license: Apache-2.0
metadata:
  author: cameron-larsen
  version: "1.0"
---

## Activation Contract

Use when the user asks for plain language, or when text must work for a named audience. This skill decides what a document says and how it is organized. It is not a default style for every response.

It is informed by the four principles of ISO 24495-1:2023: relevant, findable, understandable, usable. It is an unofficial aid, so never claim that its output conforms to the standard.

## Hard Rules

- Accuracy beats simplicity. Never drop or soften a condition, limit, or warning to make text read more easily.
- When editing someone else's text, keep every required fact, condition, and qualifier. If one seems unneeded, flag it instead of deleting it.
- Never invent a fact to fill a gap. Flag the gap.

## Decision Gates

| Situation | Action |
|-----------|--------|
| Reader is not stated | Infer from context and state the assumption in one line. Ask only if likely readers need different documents |
| Several readers with different tasks | Write for the primary reader. Give the others a labelled section or a separate document |
| Drafting | Choose the content. Leave out, or move to an appendix, true details this reader does not need |
| Rewriting | Reorganize and explain, within the Hard Rules |
| Reviewing | Report problems by their effect on the reader. Do not rewrite unless asked |
| Sentences need work: wording, tone, filler | Use `write-better` if available |
| Procedures or docs need controlled language, or will be translated | Use `asd-ste100` if available |

## Execution Steps

1. **Name the reader.** Settle who they are, what they already know, and what they must do or decide after reading.
2. **Relevant: select content.** List the questions this reader needs answered to do that task. Keep what answers one.
3. **Findable: order it.** In longer documents, follow the order in which the reader will ask those questions. Write headings that say what the section tells them: "Roll back a failed deploy", not "Additional considerations". Skip headings when the text answers only one question.
4. **Understandable: check terms.** Keep jargon the reader uses at work. Explain other terms at first use, or replace them if the meaning stays exact.
5. **Usable: run the reader test.** Take the reader's place and do the task from the text alone. Look for missing access, commands, values, owners, deadlines, success signs, and what to do on failure. Fix what the source supports and flag the rest.

## Output Contract

- **Draft or rewrite:** return the text itself. After it, add only the reader assumption and any gaps or flagged details, if there are any.
- **Review:** return the problems, most harmful to the reader's task first, each with its location and a suggested fix.
- Show the reader analysis only when asked.

## Examples

**Same fact, two readers.** Source: "Profile cache TTL drops from 24h to 5m, so origin QPS will rise."

- Support agent: "Customers now see profile changes within 5 minutes instead of 24 hours."
- On-call engineer: "Profile cache TTL is now 5 minutes, down from 24 hours. Expect more queries per second at the origin."

**A gap the reader test finds.** "Rotate the key before it expires" fails for a new engineer. Flag it: "Missing: where the expiry date is shown, and who can issue a new key."
