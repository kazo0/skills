# skills

Agent skills I use day to day, shared for anyone who wants them. Each skill is a
folder under [`skills/`](skills) with a `SKILL.md`, so it works with Claude Code
and with any agent that reads the open `SKILL.md` format (Codex, Copilot, Kimi
Code, and others).

| Skill | What it does |
|---|---|
| [`deep-pr-review`](skills/deep-pr-review/SKILL.md) | Deep, evidence-backed review of one PR or a stack of PRs. Runs one independent reviewer per PR, builds and tests each head, reproduces every blocking finding against a base-branch control, then posts one review per PR with inline comments, left **pending** by default. |

## Install

### Claude Code (plugin marketplace)

```
/plugin marketplace add kazo0/skills
/plugin install deep-pr-review@kazo0-skills
```

### Any agent (`skills` CLI)

```
npx skills add kazo0/skills
```

### By hand

Copy or symlink a skill folder into your agent's skills directory, for example:

```
git clone https://github.com/kazo0/skills.git
ln -s "$PWD/skills/skills/deep-pr-review" ~/.claude/skills/deep-pr-review
```

## Requirements

- **deep-pr-review** expects `git`, an authenticated [`gh`](https://cli.github.com/)
  CLI, and Python 3 (for `post_review.py`). It runs reviewers as sub-agents, so it
  works best in an agent that has them (Claude Code's `Agent` tool).

## See also

- [kazo0/cerulean](https://github.com/kazo0/cerulean): an icy, non-sycophantic response style.

## License

[MIT](LICENSE)
