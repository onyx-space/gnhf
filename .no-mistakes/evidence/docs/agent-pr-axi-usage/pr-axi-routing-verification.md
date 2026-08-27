# pr-axi PR-routing doc accuracy verification

The change adds a `## Raising PRs` section to `AGENTS.md`:
> PRs in this repo are routed through `pr-axi`: `pr-axi raise` opens a same-repo PR (onyx-space/gnhf), `pr-axi raise --upstream` opens a PR to the parent (kunchenguid/gnhf) via a transient fork switch.

## Verified facts (all match the documented behavior)

1. **Fork/parent relationship** — `gh api repos/onyx-space/gnhf`:
   ```
   {"fork":true,"full_name":"onyx-space/gnhf","parent":"kunchenguid/gnhf"}
   ```
2. **`pr-axi raise` (self)** — `pr-axi raise --help` confirms the default raises to the current repo's own remote; worktree `origin` = `https://github.com/onyx-space/gnhf.git`.
3. **`pr-axi raise --upstream`** — help text: `--upstream  raise to the parent repo via a transient fork-mode switch (restores self on exit)`.
4. **Parent URL mapping** — `~/.config/pr-axi/urls.json` maps `/Users/onyx/code/gnhf` → fork `onyx-space/gnhf`, parent `kunchenguid/gnhf`.
5. **Referenced skill exists** — `~/.agents/skills/pr-axi/SKILL.md` documents the identical self/upstream routing table.
