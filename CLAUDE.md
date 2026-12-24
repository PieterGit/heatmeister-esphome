# CLAUDE.md

## Always use superpowers

Always work with the superpowers skills in this repository. Before starting a
task, check which `superpowers:*` skills apply and invoke them with the Skill
tool.

`.claude/settings.json` enables the copy synced from the claude.ai account
(`superpowers@synced`). Do not add a marketplace copy next to it. If the
`superpowers:*` skills are not available in a session, say so and continue
without them.

## Coding guidelines

Superpowers decides how you work (design, test, debug, review). These rules
decide what the change looks like. Adapted from
https://github.com/multica-ai/andrej-karpathy-skills (MIT).

- **Think before coding.** State your assumptions. If a request can be read in
  more than one way, or a simpler approach exists, say so before building.
- **Simplicity first.** Write the minimum that solves the problem: no unrequested
  features or options, no abstractions for single-use code, no handling of
  impossible errors.
- **Surgical changes.** Every changed line traces back to the request. Match the
  existing style. Do not reformat or refactor nearby code. Clean up only what
  your own change left unused; mention other dead code, do not delete it.
- **Goal-driven.** Define a check that proves the change works, then work until
  it passes.

## Checking ESPHome changes

- Run `esphome config` on every changed YAML file before committing. This is the
  test for configuration changes. Use a temporary copy with dummy secrets
  outside the repository, and never overwrite a real `secrets.yaml`. The dummy
  API key has to be a valid one: `openssl rand -base64 32`.
- If you changed a lambda, also run `esphome compile`.
- Say what was not tested on a real device.

## Commits and pull requests

- Titles say what changes, as an instruction, in about 70 characters:
  "Fix fan speed at low output", not "Update files" or a branch name.
- The body says why, and anything a reader could not guess from the diff.
- One topic per pull request. Its title and description become the merge commit
  on `main`, so write them for someone reading `git log`. Update both when the
  contents change.
- Use a descriptive branch name when the session lets you choose one.

## This repository is public

- Never publish Claude session links (`https://claude.ai/code/session_...`) in
  commits, pull requests, issues, comments or files. `.claude/settings.json`
  turns off the automatic ones; do not add them by hand either.
- Never commit passwords, keys or tokens. Use `!secret` in the ESPHome YAML and
  keep the values in `secrets.yaml`, which git ignores.
