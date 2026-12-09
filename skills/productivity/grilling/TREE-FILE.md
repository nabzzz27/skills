# Tree file

The **tree file** keeps the design tree and every settled decision on disk, so they outlast `/compact`, a new session, and the conversation itself. `/to-spec` and a later session can read it.

Write it to `.scratch/<feature-slug>/grill-tree.md`, the folder where a local-tracker spec for the same feature would live. Create it as soon as the user confirms the topics. Rewrite it after each round's answers, before you ask the next round, so the file and the tree at the top of the round always match. When the session ends, tell the user the file's path.

## Format

~~~markdown
# Design tree: <feature>

Updated after round <n>.

```mermaid
flowchart TD
  root["<feature>"]
  root --> t1["<Topic A>"]
  t1 --> q1["Q1 <title><br/>(a) <chosen option>"]:::decided
  t1 --> q3["Q3 <title>"]:::asked
  q3 --> w1["<title>"]:::waiting
  root --> t2["<Topic C>"]:::notstarted
  classDef decided fill:#d3f9d8,stroke:#2b8a3e
  classDef asked fill:#fff3bf,stroke:#e67700
  classDef waiting fill:#f1f3f5,stroke:#868e96,stroke-dasharray:4 3
  classDef notstarted fill:#ffffff,stroke:#adb5bd
```

## Decisions

- **Q1 · <Topic A> › <title>:** (a) <chosen option>. Why: <the user's reason, or the recommendation they accepted>. <One-way | Two-way> door.

## Open

- **Q3 · <Topic A> › <title>:** asked in round <n>.
- **<title>:** waits on Q3.
~~~

Quote every Mermaid label, so punctuation in a title cannot break the diagram. Keep the node IDs stable between rewrites (`q<number>` for a numbered question), so the diagram changes only where the tree changed.

**Decisions** is the record of the session: one entry per settled question, in the user's terms. Record the reason the user gave whenever they gave one, since it is the part a later session cannot reconstruct.
