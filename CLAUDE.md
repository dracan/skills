# Writing skills

- Use the `skill-creator` skill when creating or changing a skill here.
- Keep skills simple: a short brief that tells the agent what I want, not a prescriptive step-by-step process. Trust the agent to work out the how.
- Keep them general. They get used across all kinds of projects, so don't tailor them to particular languages or frameworks.
- Don't build test projects or run evals unless I ask for them.

# Installing and releasing

- On my PC, `~/.claude/skills/public-core` and `public-openspec` are symlinks to `core/` and `openspec/` here, so edits are live without a plugin update. Only other installs need `claude plugin update`.
- When adding or changing a skill, update its row in `README.md` if needed, and bump the group's version in both its `.claude-plugin/plugin.json` and the root `.claude-plugin/marketplace.json`.
