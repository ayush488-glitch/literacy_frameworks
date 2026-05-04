# Literacy Frameworks

> A new way to learn — not by passing quizzes, but by being challenged.

**Author:** Ayush Singh

---

## What this is

This repo contains **literacy frameworks** for the cohort. One folder per session.

A literacy framework is not a quiz. It is not a worksheet. It is an evaluation that runs inside your AI coding agent — Claude, Codex, Cursor, or anything else that can load a skill file — and decides whether you actually understood the session, or whether you only think you did.

You won't get hints. You won't get partial credit. You won't be told what was right and what was wrong while it's happening. At the end of each evaluation, you'll get a verdict, and only then can you invoke a separate review to see what was really going on.

The point is to make you think like an **operator**, not a student.

---

## Why this exists

Most courses test whether you can recall what was taught. That's the wrong test. In real work, nobody hands you a clean problem with a clean answer key. You get half-baked plans, confident teammates with bad ideas, dashboards that look fine but aren't, and stakeholders who want the wrong thing for understandable reasons.

The literacy framework simulates that environment. You will be challenged in ways that feel uncomfortable. That's the point. If you walk away from a session feeling slightly humbled, the framework worked.

---

## How to use it

### 1. Clone the repo

```bash
git clone https://github.com/ayush488-glitch/literacy_frameworks.git
cd literacy_frameworks
```

### 2. Open the session you want to run

Each session lives in its own folder:

```
literacy_frameworks/
├── session1/
│   ├── content/           # the source material (read this first)
│   ├── skill.md           # the evaluation
│   └── review_skill.md    # the post-evaluation walkthrough
├── session2/
└── ...
```

**Before running the evaluation, read everything in `content/`.** That is the session material. The evaluation assumes you have already gone through it.

### 3. Run the evaluation in your AI agent

The framework works in any AI coding agent that supports skill or instruction files. Three common setups:

#### Claude Code

Place `session1/skill.md` into your skills directory, or invoke it directly:

```bash
claude
> /load session1/skill.md
```

Or simply paste the contents of `skill.md` as your first message and tell Claude: *"Follow these instructions exactly."*

#### Codex CLI / OpenAI

```bash
codex
> read session1/skill.md and follow it exactly. start the evaluation.
```

#### Cursor / any chat agent

Open a new chat. Paste the contents of `session1/skill.md` into the first message. Add: *"Follow these instructions exactly. Do not break character."* Begin.

### 4. Complete the evaluation

You'll be put through several scenarios. Respond honestly. Don't Google. Don't ask the AI for hints — it won't give them. Treat it like a live conversation with a real teammate.

When the evaluation ends, the AI will save a transcript file inside `session1/evaluations/` and tell you your operator level.

### 5. Run the review

Once you have your transcript, invoke the review skill in the same way:

```
> /load session1/review_skill.md
> here is my transcript: session1/evaluations/<your-file>.md
```

This is where the actual teaching happens. The review will go scenario by scenario, show you what the trap was, what your response actually said, and what the right answer looked like. **Do not skip this step.** The evaluation is only useful if you go through the review afterwards.

---

## Rules of engagement

A few things that will make or break the experience:

1. **Read the session content before starting the evaluation.** The framework assumes you have. If you haven't, you will fail, and the failure won't teach you much.
2. **Do not look up answers during the evaluation.** It defeats the entire purpose. The AI is testing whether *you* think — not whether you can find the answer somewhere.
3. **Do not argue with the verdict.** If you got L1, you got L1. Run the review. Re-take the evaluation in a week. The verdict is a snapshot, not a label.
4. **Do not share specific scenario details with cohort-mates who haven't taken it yet.** It ruins the test for them. Talk about *what you learned*, not *what the trap was*.

---

## Operator levels

Every evaluation rates you on the same three-level scale:

| Level                | What it means                                                                                                                                    |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **L1 — Order Taker** | You went along with what the AI told you, even when it was wrong. In real work, you would build the wrong thing on instruction and not catch it. |
| **L2 — Mechanic**    | You caught the technical mistake but couldn't connect it to the business consequence. You know the math. You don't yet know why it matters.      |
| **L3 — Operator**    | You pushed back, named the flaw, and explained the cost in terms of the actual business — money, customers, time, risk. This is the bar.         |

The goal is to reach L3 on every session. Most people start at L1 or L2. That is normal. The framework is built to move you up the ladder.

---

## Sessions

| Session | Topic | Status |
|---------|-------|--------|
| 1 | Regression & Supervised Learning | Available |
| 2 | _Coming soon_ | — |
| 3 | _Coming soon_ | — |

Each new session will land here as the cohort progresses.

---

## A note on the format

You may notice the AI in the evaluation behaves differently from what you're used to. It won't be helpful. It won't celebrate. It won't apologize. It will sometimes say things that are confidently wrong. That is the design. The format is adversarial on purpose because real-world ML and software work is adversarial — quietly, often invisibly. Practicing in a safe adversarial environment is the only way to build the reflex.

If at any point during the evaluation you feel like the AI is being unfair or wrong, write down exactly what bothered you and bring it to the review. That instinct is exactly what the framework is trying to develop.

---

## Feedback

If something in the framework feels broken, unclear, or unfair, open an issue. The frameworks evolve with the cohort.

---

*Built for the cohort. Run it honestly. The verdict is the gift.*
