# Deslop

**Deslop** your diff once the work passes its tests: make every changed line read as if the author of the surrounding file wrote it. The diff is everything you changed since you started, untracked files included.

Check each changed hunk against these, each reading *what it is* → *how to fix*:

- **Narrating comments**: comments that restate the code; tell the history of the change ("added X", "changed A to B", a date, a decision made along the way); use shorthand a newcomer can't look up; run longer than the point needs; or don't match how the file comments. → keep only the why or the contract, in one or two lines in the file's style; move any history worth keeping into the commit message.
- **Needless defence**: null checks, `try`/`catch` blocks, or fallbacks on a path where the value is already guaranteed (validated by the caller, typed as present, or handled upstream). → remove them, and let errors surface where the codebase already handles them.
- **Type escapes**: casts and escapes (`any`, `as unknown as`, `@ts-ignore`, `# type: ignore`) added only to quiet the type checker. → fix the type instead.
- **Deep nesting**: nested conditionals that early returns would flatten. → return early.
- **Foreign style**: naming, error handling, logging, or structure that differs from the conventions of the surrounding file. → match the file.

Keep behaviour unchanged and the edits small: deslopping removes and reshapes code, and adds no features. If a check turns up a real bug, fix it and say so in your report.

The pass is done when every changed hunk passes every check and the tests still pass.
