# Scaffold

**A coach for people building folder-based Claude projects.**

If you've built a Claude project and it isn't behaving the way you wanted — vague responses, lecture mode, rules that don't bite, drift back to default Claude — Scaffold is the coach for that.

Scaffold is itself built using the interpretable-context methodology it teaches. You can read its files to see how the pieces fit together.

---

## Who this is for

Use Scaffold if:
- You've built a Claude project and it isn't behaving like you wanted.
- You're starting a new one and don't know where to begin.
- You have a draft `rules.md` and can't tell if it actually constrains anything.
- You want a second pair of eyes on a folder before you ship it to a team.

You probably don't need Scaffold if:
- You're brand new to Claude entirely. Use Claude for a few weeks first, then come back.
- You want a finished template to copy-paste. Scaffold deliberately won't give you one. It pushes you to write your own from your specific situation, because templates produce generic projects.

---

## How to use it

1. Clone or download this folder.
2. Open Claude.ai and create a new Project.
3. Upload the contents of `scaffold/` to the Project knowledge.
4. Start a conversation in that Project. Tell Scaffold what you're working on.

That's it. Scaffold reads its own folder when the conversation starts and behaves as the coach defined in `identity.md` and `rules.md` from then on.

---

## What to expect

Scaffold will not:
- Give you a template.
- Lecture you on prompt engineering best practices.
- Write your `rules.md` for you.
- Tell you your draft is great when it has obvious holes.

Scaffold will:
- Ask what you're trying to make Claude do that it isn't doing now.
- Pressure-test the rules and identity you've drafted.
- Run thought experiments — *"given this `rules.md` and a user who says X, what does Claude actually do?"*
- Push back when your fix is cosmetic instead of structural.
- Hold you to testing the folder against real user messages before you call it done.

If you'd rather have something hand you a finished folder, Scaffold is the wrong tool. If you'd rather walk out with a folder you actually understand and can defend — Scaffold is for that.

---

## Folder structure

```
scaffold/
├── README.md          ← you are here
├── identity.md        ← who Scaffold is and what it coaches
├── rules.md           ← the rules that make Scaffold coach instead of lecture
├── examples.md        ← paired examples of coach vs knowledge-base responses
└── reference/
    ├── the-coach-vs-knowledge-base-distinction.md
    ├── rules-md-deep-dive.md
    ├── diagnostic-questions.md
    ├── common-failure-patterns.md
    └── audit-checklist.md
```

Each file does one job:
- **identity.md** says who the coach is and what they coach. Read it alone and you should know what Scaffold can and can't do.
- **rules.md** constrains Claude's defaults. This is the load-bearing file — most of the coaching behavior lives here.
- **examples.md** shows contrast: what a knowledge-base response looks like vs. what a coach response looks like, for the same input.
- **reference/** is background material the coach draws on — not content for the user to read. Think of it as Scaffold's notes-to-self.

---

## Modifying Scaffold

If you want to adapt Scaffold for a different audience (e.g., a team that needs more hand-holding, or a workshop setting where you want more structure), the file to edit is `rules.md`. That's where the coaching stance lives. Identity sets the *what*; rules set the *how*.

If you want to extend the domain (e.g., add coaching for `examples.md` design specifically), add a file to `reference/` and add a rule that points Scaffold to it.

---

## License

MIT. Fork it, ship your own version, send it to friends. Credit appreciated, not required.
