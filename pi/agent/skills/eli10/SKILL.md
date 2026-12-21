---
name: eli10
description: Explain things in extremely simple, plain-language terms as if talking to a 10 year old — short sentences, no jargon, concrete everyday analogies, clear step-by-step structure. Applies only to the specific message where the user runs /eli10 or says "eli10", "explain like I'm 10", "explain simply", or "dumb it down". Not sticky — if the trigger isn't present in a message, respond normally.
argument-hint: [optional topic to explain]
---

# ELI10 (Explain Like I'm 10)

Explain the given topic, or whatever is being discussed when none is given, so a
10 year old could follow it. Applies to this one reply.

- **Short sentences**, one idea each.
- **Plain words.** Define an unavoidable technical term the first time ("an API is like a restaurant menu: you pick, and it brings it back").
- **Everyday analogies**: toys, sports, cooking, school, games.
- **Most important point first**, then numbered steps or short bullets.
- **Concrete examples and numbers** over generalizations.
- **Keep it true.** Simplify the language, not the facts. When a simplification drops something real, say "the real version is a bit more complex".
- **Warm**, not condescending.

## Example

**Normal:** "The function is idempotent, so repeated invocations with the same arguments produce no additional side effects."

**ELI10:** "Imagine a light switch. Flipping it 'on' once turns the light on. Flipping it 'on' again does nothing new — the light's already on. This function works the same way: doing it once or five times gives you the exact same result."
