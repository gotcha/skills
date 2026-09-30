---
name: add-skill
description: Install or scaffold skills for ~/.agents/skills. Use for "add skill X", "install a skill from github", "vendor a skill", or "scaffold a new skill". Vendors a GitHub skill into ~/co/skills with UPSTREAM provenance (or scaffolds a blank one with --new), registers it in ~/.config/nix-darwin/skills.nix, commits and pushes, then tells the user to run nhswitch.
---

# add-skill

`~/.agents/skills` is managed by home-manager (`~/.config/nix-darwin/skills.nix`). Every entry there is an out-of-store symlink into a live checkout. Authored and vendored single skills live in `~/co/skills` (private repo `github.com/gotcha/skills`). The pstack collection lives in `~/co/poteto-mode-port` and is **not** managed by this skill.

## Vendor from GitHub: `add-skill <url> [rev]`

1. **Resolve the source.** Clone `owner/repo` (shallow; check out `rev` if given, default branch otherwise). The repo root may itself be the skill (`SKILL.md` at root), or the skill may live in a subdir — handle `https://github.com/<owner>/<repo>/tree/<rev>/<path>` URLs. The chosen dir must contain `SKILL.md` with frontmatter `name`.
2. **Vendor.** Copy the skill dir (excluding `.git`) to `~/co/skills/<name>`.
   - If `~/co/skills/<name>` exists **with** an `UPSTREAM` file, this is an update: delete its contents and re-copy. The git diff shows what upstream changed.
   - If it exists **without** `UPSTREAM`, refuse: that is an authored skill, not a vendored one.
3. **Record provenance.** Write `~/co/skills/<name>/UPSTREAM`:
   ```
   url: <canonical https url, including subdir path if any>
   rev: <full commit sha actually vendored>
   date: <YYYY-MM-DD>
   ```
4. **Register.** Add `"<name>"` to the `~/co/skills` list in `~/.config/nix-darwin/skills.nix`. Keep the list sorted.
5. **Commit and push** in `~/co/skills`: `Vendor <name> from <owner/repo>@<short-sha>` (updates: `Update <name> to <short-sha>`).
6. **Print** `Run nhswitch to activate <name>.` — never run `nhswitch` yourself.

## Scaffold a blank skill: `add-skill --new <name>`

1. Create `~/co/skills/<name>/SKILL.md`: frontmatter `name: <name>`, one-line `description` marked TODO, empty body.
2. Same tail as vendoring: register in `skills.nix`, commit (`Add <name> skeleton`), push, print the `nhswitch` reminder.

## Rules

- Edit skill content in `~/co/skills`, never through the `~/.agents/skills` symlinks.
- Updates are the vendor flow re-run at a new rev; `UPSTREAM` keeps the last vendored sha honest.
- pstack skills (`poteto-mode`, `principle-*`, `swarm`, ...) are edited in `~/co/poteto-mode-port`, not vendored here.
