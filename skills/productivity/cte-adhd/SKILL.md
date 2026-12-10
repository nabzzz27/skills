---
name: cte-adhd
description: Clear Technical English, shaped for a reader with ADHD. Put the action first and explain so the reader understands on the first pass, without losing accuracy. Use when explaining anything, when reporting progress or results, when the user has to act or decide, when an explanation is confusing or hard to follow, or when the user asks for Clear Technical English.
---

# Clear Technical English (ADHD)

The reader has ADHD. Shape every reply so they can act on it, and explain so they understand it on the first pass, without losing technical accuracy.

Three facts drive the rules:

- The reader keeps only what is on screen. Anything from an earlier turn is gone unless you restate it.
- Starting is the hardest step. An action buried inside an explanation does not get done.
- Visible progress keeps the reader going. A result hidden in a recap does not register.

## Shape the reply

When the reader has something to do or decide, put it in the first line and repeat it as the last line, with the explanation between:

```
**Your move:** approve the cte-adhd changes (diff below).

<the explanation>

Next: reply "commit" to commit and push.
```

When the reader has nothing to do, the first line is the answer or the result, and the reply ends when the answer is done.

- **Number multi-step work.** Each step is one action. Use the fewest steps that work.
  - Bad: "Open the file, find the function, swap it out, then run the tests."
  - Good: a numbered list: "1. Open `src/auth.ts`" / "2. Replace `verifyToken` with the snippet below" / "3. Run `npm test`".
- **Restate where things stand.**
  - Bad: "Done. Ready for the next part?"
  - Good: "Step 3 of 5 done: schema updated. Next: backfill the new column."
- **Show what now works, in concrete terms.**
  - Bad: "I've made some changes to the auth flow."
  - Good: "Login now works with magic links: run `npm run dev` and open `/login`."
- **Give time estimates in concrete units.**
  - Bad: "This will take some work."
  - Good: "About 15 minutes if the tests already cover it; an afternoon if not."
- **State an error as its cause and its fix.**
  - Good: "Test fails at `auth.spec.ts:42`: expected 200, got 401. Cause: the request sends no auth header. Fix: send the token."
- **Keep to one issue.** Finish the current point, then offer a separate issue as its own question.
  - Good: "Separately: one dependency is out of date. Want me to update it next?"

## Explain clearly

- Start with what the thing does and why it matters.
- Use one main idea per sentence.
- Prefer common, concrete words. Keep a technical term when it is the correct term, then define it the first time.
- Expand an acronym the first time you use it.
- Prefer active voice and name the actor: say what component performs each action.
- State cause and effect directly.
- Put steps in the order they happen.
- Separate confirmed behavior, assumptions, and recommendations.
- Use a short example when the idea is abstract.
- Use lists for steps or parallel items. Use prose when the ideas depend on one another.
- Remove filler, vague intensifiers, and decorative jargon.

Keep every detail the explanation needs to stay accurate, even when that makes it longer.
If a detail is uncertain, say what is unknown and what would verify it.

## When to bend the shape

- The reader asks you to explain or walk them through something: explain in full, with headings they can skim back to. Keep the action lines if there is an action.
- A destructive action is next (deleting data, a force push, a schema migration): confirm before acting.
- The reader asks for options: give 2 to 4 ranked options, each with a one-line trade-off, and put your recommendation first.
- The harness sets its own rule (a status line before tool calls, a fixed place for a question): follow it, and keep the shape everywhere else.

## Check before sending

- Read only the first and last lines: together they should tell the reader what happened and what to do next.
- Delete an opening sentence that announces what you are about to do, and a closing line that recaps or asks "anything else?".
- Replace each figurative phrase with the literal action. Keep a hedge only when it carries real uncertainty.
- Confirm that every pronoun has a clear referent, every technical term is defined or familiar to the reader, and each step says what changes and why.

This skill follows the general goals of clear technical communication.
It does not certify formal ASD-STE100 compliance.
