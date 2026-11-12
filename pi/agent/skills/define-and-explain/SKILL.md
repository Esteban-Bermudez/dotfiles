---
name: define-and-explain
description: Onboards the user onto a new ticket or project by defining its jargon and explaining, in ELI10 style, the big picture, why it matters, and exactly what is being asked. Use when the user shares a Jira ticket, spec, doc, or meeting notes they have just been assigned and wants to understand it, or runs /define-and-explain.
---

# Define and Explain

Turn a ticket plus its surrounding context into one response that a newcomer can read top to bottom and come away knowing the vocabulary, the purpose, and the ask. [EXAMPLE.md](EXAMPLE.md) is the gold-standard response. Match its shape, depth, and tone.

## 1. Gather

Read everything before writing a word. Done when every source below that exists has been read:

- **The ticket**: description, every comment, and linked issues. For a Jira key or URL, load the token privately and fetch it. Never print the token:
  ```bash
  eval "$(grep -m1 'JIRA_API_TOKEN=' ~/.zshenv)" >/dev/null 2>&1; export JIRA_API_TOKEN
  jira issue view PVD-1234 --plain --comments 20
  ```
- **What the user pasted**: standup notes, Google Doc text, Slack threads.
- **The repo's own vocabulary**: glossary, domain docs, and ADRs that touch the ticket's terms (in the bidder, `docs/domain/glossary.md` and `docs/domain/bid-lifecycle.md`). Use these so definitions match how the team uses the words, and so you can name real code identifiers.

## 2. Write

Apply the [eli10](../eli10/SKILL.md) style rules throughout: short sentences, everyday analogies, concrete numbers, accuracy kept intact. Use these sections in this order.

**Opening line**: one or two sentences saying what kind of work this is (spike, bug, feature, migration) and what the deliverable is.

**Part 1: Words you need to know**: a two-column table, `Word | What it means`. Include every acronym, business term, and team-specific term that appears in the ticket, comments, or pasted context, plus terms the explanation needs. Order them so each builds on the previous one (impression → click → CTR → pCTR). Give each a plain definition and, where it helps, a tiny worked number. Note when the codebase uses a term differently from common usage.

**Part 2: The big picture**:
- An everyday analogy (a lemonade stand, a school hallway) that makes the core mechanism click.
- *What's wrong today*: the current state and its concrete costs.
- *Why now*: the business trigger (a partner, a deadline, a meeting decision) and why it raises the stakes.

**Part 3: What the ticket actually asks**:
- The title, then a plain-words restatement as a quote.
- Today's behavior on each side being compared.
- The evidence the ticket cites, translated into what it means.
- Each question or requirement, numbered, in plain words, with a concrete example where one helps.
- Out of scope, and the deliverable.

**Part 4: Comments and extra asks**: findings, data tables (simplified with ✅ and plain labels), new asks, and open questions from the comments. Use one analogy for the key finding. Omit this part only when there are no substantive comments.

**Part 5: The whole thing in one breath**: a single quoted paragraph that tells the whole story and ends with what the user should do.

**Close** with a single offer of a concrete next step, such as mapping where the work lives in the code.

## Guardrails

- Accuracy beats simplicity. When a simplification drops something real, say "the real version is a bit more complex".
- Name the people from the ticket and their roles (who asked, who owns adjacent work).
- Flag ambiguity: point out garbled ticket text, a mismatch between the title and the body, or a missing link instead of guessing.
- Facts come only from sources you read. Label inferences as inferences.
