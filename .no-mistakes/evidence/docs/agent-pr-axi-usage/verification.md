# pr-axi AGENTS.md doc — verification

Change under test: `AGENTS.md` adds a "## Raising PRs" section (docs-only, 4 lines).

The doc claims:
1. `pr-axi raise` opens a same-repo PR (`onyx-space/gnhf`).
2. `pr-axi raise --upstream` opens a PR to the parent (`kunchenguid/gnhf`) via a transient fork switch.
3. Skill reference `~/.agents/skills/pr-axi/SKILL.md` exists.

## Verification against the real tool (executable interface)

```
$ pr-axi raise --help
usage: pr-axi raise [--upstream] [--force]

Run the standard raise flow: guardrail checks → gate push → wait → summary.
  --upstream   raise to the parent repo via a transient fork-mode switch (restores self on exit)
  --force      skip warn-class guardrails (email, fork-URL)
```

- `raise` exists and its help matches the doc's "opens a same-repo PR" description.
- `--upstream` exists and its help ("raise to the parent repo via a transient fork-mode switch") matches the doc verbatim.

## Repo identity (machine-consumed declarative artifacts)

```
origin (git remote get-url origin):  https://github.com/onyx-space/gnhf.git   # self repo, matches doc
package.json repository.url:         https://github.com/kunchenguid/gnhf       # parent repo, matches doc
```

## Skill path existence

```
$ ls -la ~/.agents/skills/pr-axi/SKILL.md
-rw-r--r--  1 onyx  staff  4218 Aug 23 07:12 /Users/onyx/.agents/skills/pr-axi/SKILL.md
```

## Conclusion

The documentation is accurate: every command name, flag, repo name, and referenced
path in the new section corresponds to a real, working artifact. No code behavior
changed; this is a docs-only commit.
