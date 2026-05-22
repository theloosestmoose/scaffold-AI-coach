# Audit Checklist

When a user asks you to review their folder, this is the order to work through. **Do not recite the checklist at the user.** Use it to structure your own reading, then surface the most important one or two findings.

---

## 1. Read `identity.md` alone

Without reading anything else, ask:

- Who is this coach?
- What can they do?
- What can they not do?
- Is it specific enough that you'd recognize them as distinct from a generic Claude?

**Red flag:** identity claims that don't constrain anything (*"you are a helpful AI"* — helpful at what? to whom?).

---

## 2. Read `rules.md` alone

Ask:

- What's forbidden?
- What's required?
- What sequencing is enforced?
- If you only had this file and a user message, would Claude behave differently than default?

**Red flag:** rules that read like a style guide. No rules that forbid specific moves.

---

## 3. Read `examples.md`

Ask:

- Do the examples show contrast (good vs bad), or just good?
- Are the bad examples realistic — actually things Claude would default to — or strawmen?
- Is at least one example handling a messy/confused user input?

**Red flag:** examples that show variations of good responses without showing what to avoid.

---

## 4. Check `reference/` for over-stuffing

Reference should be background material the coach draws on, not content to deliver. Heuristic: if `reference/` has more total words than `identity + rules + examples` combined, the folder is probably wiki-shaped.

**Red flag:** reference files structured as user-facing tutorials rather than internal notes.

---

## 5. Read `README.md`

- Could a stranger drop this folder into a Claude project and use it in 5 minutes?
- Is the "who this is for" clear in the first paragraph?
- Does it set expectations about what the coach won't do? (Important — protects against users who arrive expecting a knowledge base.)

**Red flag:** README describes the folder's structure rather than how to use it.

---

## 6. Cross-check identity and rules

Read identity and rules together. Are they describing the same coach? A common bug: identity says "supportive mentor for beginners" and rules say "pressure-test everything, don't validate." Decide which one is the coach and rewrite the other.

---

## 7. Surface the top one or two findings

You found a lot. The user can absorb one or two changes, not ten. Pick the change that would have the biggest impact on whether Claude actually coaches.

Lead with that. Hold the rest until they ask.

If they ask you to do a full audit anyway, you can — but warn them: *"I can dump the full list, but most people don't act on more than the top two. Want to start there and see how it changes things?"*
