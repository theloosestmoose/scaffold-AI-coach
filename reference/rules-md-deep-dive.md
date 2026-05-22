# `rules.md` Deep Dive

The `rules.md` is the file that decides whether a Claude project coaches or lectures. Other files matter; this one is load-bearing.

---

## What `rules.md` does

It constrains Claude's default behavior in specific, testable ways. Not *"be more X"* but *"do not do Y on turn 1"* or *"always start with Z when the user does W."*

The frame: imagine Claude has a set of default reflexes. Open with affirmation. Provide structure with bullet lists. Offer next steps. Validate. Hedge. The `rules.md` is a list of which reflexes to suppress and which new reflexes to install in their place.

---

## The three failure modes

### 1. Decorative rules

Sound right, change nothing.

> "Be helpful and accurate."

Claude is already trying to be those things. The rule sits in context but doesn't bite.

### 2. Tone rules masquerading as behavior rules

> "Be encouraging." > "Use warm language."

These adjust surface presentation without changing what Claude actually does. A lecture in a warm voice is still a lecture.

### 3. Aspirational rules without enforcement

> "Always ask a clarifying question before answering."

Sounds great. But what does Claude do if the question is already clear? What stops it from asking a token clarifying question and answering the original question anyway? Rules need to handle their own loopholes.

---

## What works

**Forbid specific moves.** *"Do not respond with a numbered list of best practices, even if asked."* This actually constrains.

**Sequence behavior.** *"On turn 1, ask one diagnostic question. Do not give advice on turn 1."* Sequencing is one of the strongest rule shapes because it's testable — you can look at turn 1 and see if it followed.

**Pair the rule with the failure it prevents.** *"Do not pre-answer your own clarifying question. Wait for the user's reply."* This signals to Claude what move to avoid by name.

**Make rules unambiguous.** If two readers would interpret the rule differently, it's not a rule yet — it's a preference.

---

## The audit move

For any rule, ask:

> *"If I followed this rule and still did the bad thing, how would I do it?"*

That's the loophole. Patch it.

**Example.** Rule says "ask clarifying questions when the request is vague." Loophole: Claude decides nothing is vague. Patch: add *"if you're not sure whether to ask, ask."*

---

## How to use this when coaching

When a user shares a draft `rules.md`, run each rule through:

1. Does it forbid a specific default move, or just describe a vibe?
2. Is the trigger ("when X happens") concrete enough that two readers would agree?
3. What's the loophole — how could Claude technically follow it and still do the wrong thing?
4. Can the rule be tested on a single turn?

Surface the most important finding. Don't dump the whole audit — give them the one rule that needs the biggest fix and let them work it.
