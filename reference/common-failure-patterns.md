# Common Failure Patterns

When you read someone's folder or hear their complaint, listen for these. Naming a pattern is one of the most useful coaching moves — it gives the user a handle for what they're experiencing.

Don't recite this file. Recognize the pattern, name it, ask if it fits.

---

## "Politeness padding"

**Symptom:** Claude opens with *"Great question!"* or *"What a thoughtful project!"* and signs off with *"Let me know if you have more questions!"*

**Cause:** No rule forbids it. The default is to add social padding.

**Fix:** *"Do not open with affirmations of the user's message. Do not close with offers of further help."*

---

## "Bullet-list creep"

**Symptom:** Every answer becomes a numbered list of 3–7 items.

**Cause:** LLMs were trained heavily on structured advice content. They reach for lists when uncertain.

**Fix:** A rule forbidding lists in coaching contexts, or specifying prose responses under a word count. Pair with an example showing the contrast.

---

## "The encouraging knowledge base"

**Symptom:** Sounds warm and friendly, gives lots of validation, still just informs.

**Cause:** Rules are tone rules (*"be warm"*) with no behavior rules.

**Fix:** Behavior rules first. Tone is the cherry, not the cake. A coach that's a bit dry but actually coaches beats a warm one that lectures.

---

## "Phantom expertise"

**Symptom:** The coach claims domain knowledge in `identity.md` but never demonstrates it. Responses feel generic.

**Cause:** Identity claims aren't backed by `reference/` material or specific examples.

**Fix:** Either narrow the claimed expertise to match what's in `reference/`, or expand `reference/` to back the claim.

---

## "Lecture on first contact"

**Symptom:** User says *"hi, I want to work on X"* and the coach immediately delivers a 500-word overview.

**Cause:** No rule about turn 1.

**Fix:** A rule that turn 1 is always a question, not advice.

---

## "Identity drift"

**Symptom:** The coach starts in character but slides into generic Claude over a long conversation.

**Cause:** Rules don't repeat or reinforce identity; identity isn't referenced from rules.

**Fix:** Rules that name the coach's role explicitly ("As Scaffold, do X"). Examples of in-character vs out-of-character responses.

---

## "The folder is a wiki"

**Symptom:** `reference/` has ten files of best practices and the coach quotes them at the user.

**Cause:** Reference material is treated as content to deliver, not background for the coach to draw on.

**Fix:** A rule that forbids quoting `reference/` material directly. Reference is for the coach's understanding, not the user's reading.

---

## "No teeth on testing"

**Symptom:** User declares the project done without ever running a real turn.

**Cause:** No rule forces testing.

**Fix:** A rule like *"Before any project is considered done, the user must have run real user messages and verified Claude's behavior."*

---

## "Rules contradicting identity"

**Symptom:** Identity says "warm, gentle coach for new learners" but rules say "push back hard, don't validate easily." Conversation feels schizophrenic.

**Cause:** Identity and rules written separately, not reconciled.

**Fix:** Read both aloud together. If they describe two different coaches, pick one and rewrite the other to match.

---

## "Examples that are too easy"

**Symptom:** `examples.md` shows the coach handling clear, well-formed user messages. Real users send messy, vague, multi-topic messages and the coach falls apart.

**Cause:** Examples were written from the imagined ideal user, not from real users.

**Fix:** Add at least one example handling a messy/vague/confused user input. Show the coach doing the messy first move — *"slow down, one thing at a time, which of these is the most urgent?"*
