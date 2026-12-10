## What it does

`cte-adhd` (Clear Technical English, shaped for a reader with ADHD) shapes how the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) writes a reply: whatever you have to do or decide comes first, and the explanation is clear enough to understand on the first pass.
It does not trade accuracy for brevity.
An explanation gets longer when a detail is needed to keep it correct, and an uncertain detail is stated as unknown, together with what would verify it.

## When to reach for it

Type `/cte-adhd`, or the agent reaches for it automatically when a task fits.

| Situation | What to do |
| --- | --- |
| The agent is about to explain something, report progress or results, or ask you to act or decide | Nothing: the agent loads `cte-adhd` on its own |
| An explanation is confusing, jargon-heavy, or vague | Type `/cte-adhd` and ask for it again |
| A message lost you, and you need the missing context and your project's vocabulary | Use [wait-what](https://aihero.dev/skills-wait-what) instead |

## The action first, then the first pass

The skill has two leading ideas.

**The action first.** When you have something to do or decide, the reply opens with it and repeats it as its last line, with the explanation in between, so the action never gets lost inside the explanation:

```
**Your move:** approve the changes (diff below).

<the explanation>

Next: reply "commit" to commit and push.
```

When you have nothing to do, the first line is the answer or the result.
Multi-step work comes as numbered steps, each update says where things stand ("step 3 of 5 done: schema updated"), time estimates use concrete units, finished work is stated in concrete terms, and a separate issue waits until the current point is done.

**The first pass.** The explanation between those lines follows rules that each remove one reason to read twice:

- One main idea per sentence.
- A technical term is kept when it is the correct term, and defined the first time it appears.
- An acronym is expanded the first time it appears.
- Each action names its actor: the component that performs it.
- Steps appear in the order they happen.
- Confirmed behaviour, assumptions, and recommendations stay separate.

The shape bends when it should: a full explanation when you ask for one, a confirmation before anything destructive, and 2 to 4 ranked options when you ask for options.
Before sending, the agent checks that the first and last lines alone tell you what happened and what to do next.

## Common questions

**Why "ADHD" in the name?**
The reply shape comes from the `i-have-adhd` skill, which shapes output for a reader with a small working memory and trouble starting tasks.
It helps anyone who loses the action inside a long explanation, or loses track across a long session.
It lives here rather than in a separate mode because the agent loads this skill every time it explains something or reports progress, so the shape stays in force all session instead of fading.

**How is this different from `wait-what`?**
`wait-what` repairs a message after it failed to land, and you have to fire it by hand.
`cte-adhd` works upfront: the agent applies it while it writes, so fewer messages need repair.

**Does it make the agent write in ASD-STE100 Simplified Technical English?**
No.
It follows the general goals of clear technical writing, but it does not certify formal ASD-STE100 compliance.

## It's working if

- You understand an explanation without reading it twice.
- When you have to act or decide, the first line says so and the last line repeats it, so you never dig through the explanation to find it.
- In a long task, each update says which step it is on, so you never scroll back to find out.
- Each acronym and unfamiliar term is defined the first time it appears.
- You can tell which statements the agent confirmed and which it assumes.
- Explanations stay accurate: the agent says what it does not know instead of dropping the detail.

## Where it fits

`cte-adhd` is a reach-for-it-anytime standalone.
Its nearest neighbour is [wait-what](https://aihero.dev/skills-wait-what), because that skill repairs the explanations `cte-adhd` did not prevent.
When you're unsure which skill fits a moment, [ask-matt](https://aihero.dev/skills-ask-matt) routes you over the whole set.
