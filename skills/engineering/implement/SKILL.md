---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Before that final full test-suite run, deslop your diff by every check in [DESLOP.md](DESLOP.md).

Once done, commit your work to the current branch.

Then call the Skill tool with "nabil-skills:code-review" (plain "code-review" in a harness without plugin names) to review the work. Commit any fixes on top.
