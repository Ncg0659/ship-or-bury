# 🪦 ship-or-bury

**Your half-finished project gets one verdict: ship it this week, or give it a proper funeral.**

```
You: ship or bury?

Agent:
🪦 BURY: PetMatch

        ________________________
       /                        \
      |        R. I. P.          |
      |        PetMatch          |
      |   Nov 2025 - Dec 2025    |
      |                          |
      |  Four themes. No pets.   |
      |__________________________|

Cause of death: the shelter API closed public access (noted in match.js), and
the matching itself was never written: match() returns an empty list.
Survived by: themes.js, a small theme switcher you can reuse anywhere.
Lesson: get one real result from the data source before building the login.
Checked: ran match() · Only read: login.js, themes.js
```

And when the project deserves to live:

```
🚢 SHIP: tipsy

Why: it already splits a bill correctly. `tipsy.py 120 4` prints 33.0.
One thing blocks the promise: the tip is stuck at 10%.

Finish line: "I can split a bill with any tip from the terminal."
1. Read the tip from the command line (tipsy.py)
2. Show a usage line when the numbers are missing (tipsy.py)

Overboard: PDF export, currency conversion, themes
Checked: ran two bills · Only read: the empty export and currency functions
```

## Why?
You don't have a motivation problem. You have eleven open projects and no decision. Agents make starting almost free, so the pile grows faster. This skill does the part nobody likes: it looks at the evidence and decides.

## What it does
- 🔍 **Looks first.** Git history, code and a real run where possible, before any opinion
- ⚖️ **One verdict.** SHIP or BURY, never "it depends"
- 🏁 **A short finish line.** At most 5 small tasks, and the rest goes overboard
- 🧱 **Holds the line.** New ideas wait until the first version ships
- 🪦 **A gravestone worth sharing.** Funny epitaph, true cause of death
- 🌍 **Any language.** Türkçe dahil: "bitireyim mi, bırakayım mı?"

**It never deletes, moves or archives anything.** A burial is a decision, not an `rm -rf`. Say "dig it up" whenever you like.

## Install

**Claude Code**
```bash
git clone https://github.com/Ncg0659/ship-or-bury.git
mkdir -p ~/.claude/skills
cp -r ship-or-bury/skills/ship-or-bury ~/.claude/skills/
```

**claude.ai**: zip `skills/ship-or-bury` and upload it as a custom skill.

## Use
Open the project and say one of these:

| Say | You get |
|---|---|
| `ship or bury?` | A verdict on this project |
| `ship or bury these: ./app1 ./app2 ./app3` | A table, and the one to ship first |
| `dig it up` | The project comes back for a second look |

## The Graveyard 🪦
Buried something? Add its epitaph to [`GRAVEYARD.md`](GRAVEYARD.md) with a PR. Shipped something instead? Even better, there is a section for that too.

## More from the same author
- [excuse-mode](https://github.com/Ncg0659/excuse-mode): a ridiculous excuse before every perfectly finished task
- [beginner-mode](https://github.com/Ncg0659/beginner-mode): makes coding agents safe for people who can't read code yet

## License
MIT
