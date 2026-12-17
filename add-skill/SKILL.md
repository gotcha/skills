---
name: add-skill
description: Install or scaffold skills using configurable repository paths. Use for "add skill X", "install a skill from github", "vendor a skill", or "scaffold a new skill". Vendors a GitHub skill with UPSTREAM provenance (or scaffolds a blank one with --new), registers it in Home Manager, commits and pushes, then tells the user to run nhswitch.
---

# add-skill

## Resolve paths

Resolve these environment overrides at the start of each invocation. The defaults preserve the original macOS setup:

```sh
SKILLS_REPO="${SKILLS_REPO:-$HOME/co/skills}"
AGENT_SKILLS_DIR="${AGENT_SKILLS_DIR:-$HOME/.agents/skills}"
NIX_DARWIN_REPO="${NIX_DARWIN_REPO:-$HOME/.config/nix-darwin}"
SKILLS_MODULE="${SKILLS_MODULE:-$NIX_DARWIN_REPO/skills.nix}"
PSTACK_REPO="${PSTACK_REPO:-$HOME/co/poteto-mode-port}"
```

Use these resolved paths in every operation below. Before modifying `$SKILLS_MODULE`, verify that it exists. If it does not exist, stop and report the missing path.

Home Manager manages `$AGENT_SKILLS_DIR` through `$SKILLS_MODULE`. Every entry there is an out-of-store symlink into a live checkout. Authored and vendored single skills live in `$SKILLS_REPO`. The pstack collection lives in `$PSTACK_REPO` and is **not** managed by this skill.

## Vendor from GitHub: `add-skill <url> [rev]`

1. **Resolve the source.** Clone `owner/repo` (shallow; check out `rev` if given, default branch otherwise). The repo root may itself be the skill (`SKILL.md` at root), or the skill may live in a subdir — handle `https://github.com/<owner>/<repo>/tree/<rev>/<path>` URLs. The chosen dir must contain `SKILL.md` with frontmatter `name`.
2. **Vendor.** Copy the skill dir (excluding `.git`) to `$SKILLS_REPO/<name>`.
   - If `$SKILLS_REPO/<name>` exists **with** an `UPSTREAM` file, this is an update: delete its contents and re-copy. The git diff shows what upstream changed.
   - If it exists **without** `UPSTREAM`, refuse: that is an authored skill, not a vendored one.
3. **Record provenance.** Write `$SKILLS_REPO/<name>/UPSTREAM`:
   ```
   url: <canonical https url, including subdir path if any>
   rev: <full commit sha actually vendored>
   date: <YYYY-MM-DD>
   ```
4. **Register.** Add `"<name>"` to the list that registers skills from `$SKILLS_REPO` in `$SKILLS_MODULE`. Keep the list sorted.
5. **Commit and push** in `$SKILLS_REPO`: `Vendor <name> from <owner/repo>@<short-sha>` (updates: `Update <name> to <short-sha>`).
6. **Print** `Run nhswitch to activate <name>.` — never run `nhswitch` yourself.

## Scaffold a blank skill: `add-skill --new <name>`

1. Create `$SKILLS_REPO/<name>/SKILL.md`: frontmatter `name: <name>`, one-line `description` marked TODO, empty body.
2. Same tail as vendoring: register in `$SKILLS_MODULE`, commit (`Add <name> skeleton`), push, print the `nhswitch` reminder.

## Rules

- Edit skill content in `$SKILLS_REPO`, never through the `$AGENT_SKILLS_DIR` symlinks.
- Updates are the vendor flow re-run at a new rev; `UPSTREAM` keeps the last vendored sha honest.
- pstack skills (`poteto-mode`, `principle-*`, `swarm`, ...) are edited in `$PSTACK_REPO`, not vendored here.
