Skills are organized into bucket folders under `skills/`:

- `engineering/`: daily code work
- `productivity/`: daily non-code workflow tools
- `misc/`: kept around but rarely used, not promoted
- `in-progress/`: beta: public on purpose, feedback wanted, not shipped in the plugin
- `deprecated/`: no longer used

Every skill in `engineering/` or `productivity/` (the **promoted** buckets) must have a reference in the top-level `README.md` and an entry in `.claude-plugin/plugin.json`'s `skills` array (the Claude Code plugin ships exactly the promoted set). Skills in `misc/`, `in-progress/`, and `deprecated/` must not appear in either.

Install commands are copied verbatim from [.agents/install-block.md](./.agents/install-block.md). The one documented route is cloning this repo to `~/.claude/skills/nabil-skills`, which Claude Code loads as the `nabil-skills@skills-dir` plugin. `.claude-plugin/marketplace.json` makes the repo its own single-plugin marketplace (a fallback, not the documented route). Run `claude plugin validate . --strict` after touching either manifest. It always fails on one expected warning, "CLAUDE.md at the plugin root is not loaded as project context": this file is for agents editing the repo, not for plugin users, so leave it where it is and treat every other warning as a real failure. [ADR 0002](./.agents/adr/0002-ship-as-a-claude-code-plugin.md) records why.

This fork has no release automation and no changesets: don't add a `.changeset/` file, and never run upstream's release flow. The commit message is the record of what changed. When merging from upstream (`mattpocock/skills`), drop any `.changeset/`, `package.json`, `.github/` workflows or issue templates, and `SCOPE.md` it brings back.

Each skill entry in the top-level `README.md` must link the skill name to its `SKILL.md`.

Each bucket folder has a `README.md` that lists every skill in the bucket with a one-line description, with the skill name linked to its `SKILL.md`. The promoted buckets' `README.md`s and the top-level `README.md` group entries into **User-invoked** and **Model-invoked**; non-promoted bucket `README.md`s (`misc/`, `in-progress/`) use a flat list.

Skills in `engineering/` and `productivity/` also have a human-facing docs page at `docs/<bucket>/<skill-name>.md` (the docs tree mirrors those two bucket folders under `skills/`). The published URL is `https://aihero.dev/skills-<skill-name>` regardless of bucket: the docs path is repo organisation only. When you add, rename, or change the behaviour of a skill in `engineering/` or `productivity/`, create or re-sync its docs page following [.agents/writing-docs.md](./.agents/writing-docs.md). A finished page carries four sections: **What it does**, **When to reach for it**, **Common questions**, and **It's working if**. `writing-docs.md` holds the template, the section order, and where to hunt for the questions. Skills in the non-promoted buckets (`misc/`, `in-progress/`, `deprecated/`) get **no** docs page. The one exception is a promoted skill removed outright: its page stays, marked archived (see `writing-docs.md`).

Every `SKILL.md` is either user-invoked (`disable-model-invocation: true` plus `policy.allow_implicit_invocation: false` in `agents/openai.yaml`, reachable only by the human) or model-invoked (model- or user-reachable). See [.agents/invocation.md](./.agents/invocation.md).

[`ask-matt`](./skills/engineering/ask-matt/SKILL.md) is the router that maps every user-reachable skill and how they relate. The same trigger that re-syncs a docs page applies to it: whenever you add, rename, remove, or change how a user-reachable skill fits the flows, re-read `ask-matt`'s `SKILL.md` and update it so the map stays accurate: a new skill it never mentions, or a stale one it still routes to, is a router that lies.

Claude Code needs no linking: it loads this clone as the `nabil-skills` plugin, so every promoted skill is reachable as `nabil-skills:<name>` as soon as it is listed in `plugin.json`. To (re)link every skill outside `deprecated/` and `misc/` into `~/.agents/skills` for Codex, run `scripts/link-skills.sh`. Each entry is a symlink into this repo, so a `git pull` keeps installed skills current; re-run the script after adding, removing, or renaming a skill. The script links nothing into `~/.claude/skills`, and removes any symlink there that points into this repo, because Claude Code would load that skill a second time under a bare name and `nabil-skills:<name>` would stop resolving.

`dotfiles/` holds Nabil's personal machine config (the global `~/.claude/CLAUDE.md` and its `install.sh`), not skills. It is outside every skill rule above: no `README.md` entry, no `plugin.json` entry, no docs page.

Every skill that dispatches a subagent says to start it with a fresh context window. Some harnesses (Codex, for one) fork the parent conversation by default, and a fork inherits the parent's context, which is what the subagent was meant to escape.

No em-dashes anywhere in this repo's prose (`SKILL.md` files, docs, `README.md`, `CHANGELOG.md`, ADRs, code comments). Where a sentence reaches for one, rewrite it instead with a comma, colon, period, parentheses, or a conjunction, whichever the sentence actually wants; never do a blind character substitution.
