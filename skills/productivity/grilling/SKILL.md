---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask up to **four** frontier questions in one round, give your recommended answer to each, then wait for the user's answers before the next round. Four keeps a round on about one screen now that each question carries context and trade-offs, and it matches the most questions Claude Code's question picker takes in one call. When the frontier holds more than four, ask the four that unblock the most later questions; the rest lead the next round.

## Topics

The first level of the design tree is its **topics**: the features, areas, or pieces of work the plan breaks into. Before the first round, list the topics, each with one line on what it covers and which part of the project it touches, and ask the user to confirm, rename, add, or drop them. Their answer settles the first level of the tree. When the plan has only one topic, skip this step and start with the first round.

## Round format

Open every round with the design tree in a `text` code block, so the user always sees where each question sits. Mark each node: ✅ decided (with the chosen answer), ❓ asked this round, ⏳ waiting on another answer, ⬜ not started. Collapse a finished topic to one line.

Then ask the round's questions, grouped by topic. Number questions across the whole session (Q1, Q2, and so on, continuing between rounds), so a number always means the same question and a later recap can cite it.

Format a round like so:

````
Round <n>

```text
<Topic A>
├─ ✅ Q1 <title> → (a) <chosen option>
├─ ❓ Q3 <title>                    ← this round
│  └─ ⏳ <title>                     (waits on Q3)
└─ ❓ Q4 <title>                    ← this round
<Topic B> ✅ (3 decided)
<Topic C> ⬜ not started
```

---

❓ **Q3 · <Topic A> › <question title>**: <question body>

- **What this is:** <the decision in plain words>
- **Where:** <the part of the project it touches>
- **Recap:** <earlier answers this builds on, citing their numbers>
- **Terms:** <a one-line definition of each term the question relies on>
- **Unblocks:** <the later questions waiting on this answer>

- (a) **<option label>** - <what this option means>
  - Gain: <what you get>
  - Cost: <what you pay or risk>
- (b) **<option label>** - <what this option means>
  - Gain: <what you get>
  - Cost: <what you pay or risk>

➡️ **(a)** - <your recommended answer and why>. <One-way | Two-way> door. You give up: <the cost of the recommended option>.

---

❓ **Q4 · <Topic A> › <question title>**: <question body>

- **What this is:** ...
- **Where:** ...

➡️ <your recommended answer>. If no: <what changes>.
````

### Context

Write each question's context bullets for a user who has forgotten the earlier discussion: after reading them, they can answer without asking you what the question is about. **What this is** and **Where** appear on every question. **Where** names the file, folder, feature, or service when the plan has code behind it, and the part of the plan otherwise. **Recap**, **Terms**, and **Unblocks** appear when they have content. Use the words from `GLOSSARY.md` when the repo has one.

### Options and trade-offs

When a question offers choices, label them `(a)`, `(b)`, `(c)` in order, each as its own list item with the option label bolded and its **Gain** and **Cost** nested beneath it. Your recommended answer must open with the label of the option you are recommending, so the user can answer the round by letter. Then say whether the decision is a **one-way door** (hard to undo) or a **two-way door** (easy to undo), and what the user gives up by taking your recommendation.

Word each question so "yes" accepts your recommended answer. A yes/no question ends its recommendation with **If no:** and what saying no would change.

## Between rounds

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. The _decisions_ are the user's: put each to them and wait.

When the user ran `/grill-with-docs`, or asks to keep the tree, also keep it in a **tree file** on disk, as [TREE-FILE.md](TREE-FILE.md) describes.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
