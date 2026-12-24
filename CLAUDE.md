# CLAUDE.md

## Always use superpowers

Always work with the superpowers skills in this repository. Before starting a
task, check which `superpowers:*` skills apply and invoke them with the Skill
tool.

`.claude/settings.json` enables the copy synced from the claude.ai account
(`superpowers@synced`). Do not add a marketplace copy next to it. If the
`superpowers:*` skills are not available in a session, say so and continue
without them.

## This repository is public

- Never publish Claude session links (`https://claude.ai/code/session_...`) in
  commits, pull requests, issues, comments or files. `.claude/settings.json`
  turns off the automatic ones; do not add them by hand either.
- Never commit passwords, keys or tokens. Use `!secret` in the ESPHome YAML and
  keep the values in `secrets.yaml`, which git ignores.
