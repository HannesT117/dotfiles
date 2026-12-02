# Private Data

Private information never goes into a tracked file of a public or shared repository. That covers
code, docs, commit messages, PR texts and everything agents persist for themselves: rules, skills,
agent definitions, `CLAUDE.md` / `AGENTS.md`.

**Private** means anything about me or people around me that isn't already public on purpose:
names, email addresses, phone numbers, postal addresses, account or customer numbers, health,
finances, employer internals, private notes, and credentials of any kind.

- **Durable and private** → it belongs in the `personal` repo (`~/dotfiles/personal`, git-crypt
  encrypted, stowed like `shared/`). Agents have no write access there: draft the file and hand it
  to me.
- **Only needed locally** → untracked agent memory is fine; it never leaves the machine.
- **Generalise before writing** a rule or skill into a public repo: keep the lesson, drop the
  person, place and number it came from.
- **Unsure** → ask before committing, not after pushing. A pushed secret counts as leaked even
  after a force-push.
