# teach-technical-concept

Turn finished technical work into a lesson you can learn from in ten minutes and defend to a reviewer.

Point it at a pull request, a branch, a commit range, an eval run, or something an agent just built.
The agent reads all of it, picks the 3 to 5 ideas that carry the work, and writes one self-contained HTML file.
The lesson opens with the bottom line: what changed, why it matters, and whether it is safe to ship.
The few terms you must know come next, bolded with hover definitions and pinned in a glossary rail.
Each idea gets a diagram, the real before/after lines and inputs, a plain-English walkthrough, and a check question that explains every answer.
A required proof section covers how the work was tested, a risk table, what was deferred, the assumptions, and what was not tested, with every piece of evidence labeled as a deterministic proof, a live sample, an adversarial critique, or residual judgment.
The file has no external dependencies, so it opens offline from disk years later.

Built on Geoffrey Litt's explain-diff idea ([essay](https://www.geoffreylitt.com/2026/07/02/understanding-is-the-new-bottleneck.html), [prompt](https://gist.github.com/geoffreylitt/a29df1b5f9865506e8952488eac3d524)).

## When to use it

- Before you review, merge, or ship a change you did not write.
- After an agent finishes a build and you need to own what it did.
- Before you defend a change to a reviewer, a lead, or a team adopting it.
- When a sprawling PR needs a mental model before line-by-line review.

## Install

`teach-technical-concept` ships in the `zg` plugin with the rest of zg-skills. Pick one route per agent; mixing them installs every skill twice.

```
# Claude Code
claude plugin install zg --marketplace zghockey17/zg-skills

# Codex
codex plugin marketplace add zghockey17/zg-skills && codex plugin add zg@zg-skills

# Any agent that reads SKILL.md files (Cursor, Copilot, OpenCode, and others)
npx skills@latest add zghockey17/zg-skills -g -s teach-technical-concept
```

In Claude Code the skill is `/zg:teach-technical-concept`. Inside a session, `/plugin install zg --marketplace zghockey17/zg-skills` does the same as the first command.

## Usage

```
teach me PR 482
walk me through main...feature/retry-queue, I know Python but not Go
walk me through what you just built and how you tested it
```

The agent reports the bottom line, the absolute path of the HTML file, and the one thing to watch after the change ships.

## Settings

Every setting has a default, so none is required. Set one in your request or in your agent instructions file (`CLAUDE.md`, `AGENTS.md`):

- **Output folder.** Default: the repo's `scratch/`, `.scratch/`, or `notes/` folder if one exists, otherwise your temp directory.
- **Reader.** Default: a capable engineer new to this codebase and language. Example: "Teach lessons for a product manager who reads SQL but not TypeScript."
- **House style.** Default: a fresh palette per lesson. Name your colors or fonts and the agent swaps the theme tokens in `assets/lesson-template.html`, keeping the structure.

The lesson is never committed unless you ask.

## Uninstall

Claude Code: `claude plugin uninstall zg`. Codex: `codex plugin remove zg@zg-skills`. `npx skills`: `npx skills@latest remove teach-technical-concept -g`.

## License

MIT. See `LICENSE` at the repository root.
