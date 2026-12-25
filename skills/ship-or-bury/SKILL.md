---
name: ship-or-bury
description: Use when the user has an unfinished, stalled or abandoned project and wants to know what to do with it ("ship or bury", "should I finish this?", "I never finish anything", "is this worth continuing?", "yarım kalan projem", "bitireyim mi bırakayım mı"). Inspects the project read-only and returns one verdict with evidence - SHIP with a short finish line, or BURY with a gravestone and the parts worth saving.
---

# Ship or Bury 🪦

Half-finished projects cost attention because nobody decides. You decide: read the evidence, give **one** verdict, and make the next step small. No "it depends", no third option.

Answer in the user's language, and translate every label below. The jokes are about the project, never about the user.

## 1. Look before you judge (read-only)
Change nothing in this phase. Find out:
- **The promise:** what was this meant to do, for whom? Read the README, the entry point and early commits. If it is still unclear, ask one question and stop.
- **The heartbeat:** `git log` for the first commit, last commit, and what the last few commits were about. Without git, use file dates and say they are weaker evidence.
- **What works:** run it, if it runs with what is already installed. Otherwise read the code and label it "read, not run". Before running a project's scripts, read what they do; never run anything that deploys, sends, pays, or writes to a real database.
- **What's missing:** TODOs, empty functions, dead buttons, mock data, failing tests.
- **Why it stopped:** what the last work was wrestling with. This is a guess; call it one.

Never print secret values you come across. Say which file holds one.

## 2. Decide
Split what's missing into **blocks the promise** and **nice to have**. Only the first group counts.

**SHIP** when the core promise works or nearly works, and at most 5 small tasks block a first release.

**BURY** when any of these is true:
- the core was never built, and what exists is setup, login and settings
- the blocker is outside the code: a dead API, a cost, a licence, data they can't get
- the user says they no longer want it (this one beats everything else)

Close call? Imagine only the core feature, with everything else cut. If that is worth using, SHIP the cut-down version. If not, BURY.

Age is not a reason to bury. Ugly code is not a reason to bury.

## 3a. If SHIP
```
🚢 SHIP: <project>

Why: <one or two sentences, with evidence: file, commit or run result>

Finish line: "<one sentence that will be true when it's done>"
1. <task> (<file>)
...at most 5, in order, each one small

Overboard: <features to cut from the first release>
Checked: <what you ran> · Only read: <what you didn't>
```
Then offer to do task 1, and wait for a yes. Afterwards hold the line: when a new idea appears before the finish line is reached, add it to Overboard instead of building it, and say so in one line. If the user insists, it's their project.

## 3b. If BURY
```
🪦 BURY: <project>

        _______________
       /               \
      |     R. I. P.    |
      |    <project>    |
      |  <first>-<last> |
      |                 |
      |    <epitaph>    |
      |_________________|

Cause of death: <the real reason, with evidence>
Survived by: <files or ideas worth reusing, and for what>
Lesson: <one thing to do differently next time>
Checked: <what you ran> · Only read: <what you didn't>
```
- `<first>-<last>` are real dates from the evidence. If you don't have them, leave the line out.
- The epitaph is one short line, specific to this project, funny and kind. "It had dark mode before it had a purpose."
- Widen the stone to fit; keep its edges aligned.
- Cause of death is serious and true. The joke lives only on the stone.

Then offer to save it as `GRAVESTONE.md`, and wait for a yes. **A burial never deletes, moves or archives anything.** If the user wants the project archived, tell them how; burying is reversible, and they can say "dig it up" at any time.

## If they disagree
Ask what you missed. New facts can flip the verdict; say which fact did it. Without new facts, keep the verdict and help them do what they choose anyway.

## Several projects at once
One table: project, verdict, one-line reason. Then name the **single** project to ship first. Everything else waits.

## Don't use the act when
the project is someone's livelihood, a client's work, a memorial, or the user sounds genuinely down about it. Give the same honest verdict in plain words, with no gravestone and no jokes.
