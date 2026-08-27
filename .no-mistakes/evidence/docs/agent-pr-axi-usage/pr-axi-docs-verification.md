# Verification: AGENTS.md "Raising PRs" docs change

The change adds a `## Raising PRs` section to `AGENTS.md` documenting that PRs are
routed through `pr-axi` (`pr-axi raise` → same-repo, `pr-axi raise --upstream` → parent).

## 1. `pr-axi` CLI exists and exposes the documented surface

```
$ pr-axi --version
0.1.0

$ pr-axi --help
pr-axi - Route raise-PR to self or upstream via the no-mistakes pipeline + gh-axi
commands:
  ...
  raise        Run the standard raise flow (guardrails → gate push → wait → summary)
  ...

$ pr-axi raise --help
usage: pr-axi raise [--upstream] [--force]
Run the standard raise flow: guardrail checks → gate push → wait → summary.
  --upstream   raise to the parent repo via a transient fork-mode switch (restores self on exit)
  --force      skip warn-class guardrails (email, fork-URL)
```

The `--upstream` help text ("raise to the parent repo via a transient fork-mode switch
(restores self on exit)") matches the AGENTS.md phrasing ("transient fork switch").

## 2. Referenced skill path exists

```
$ ls ~/.agents/skills/pr-axi/SKILL.md
/Users/onyx/.agents/skills/pr-axi/SKILL.md   (4218 bytes)
```

## 3. Repo fork topology matches the documented self/parent claims

```
$ git remote -v
origin  https://github.com/onyx-space/gnhf.git (fetch/push)

$ gh repo view onyx-space/gnhf --json isFork,parent
{"isFork":true,"parent":{"owner":{"login":"kunchenguid"},"name":"gnhf"}}
```

So `pr-axi raise` targets `onyx-space/gnhf` (self, matching `origin`) and
`pr-axi raise --upstream` targets `kunchenguid/gnhf` (parent fork), exactly as documented.

## 4. Repo convention check (no em dashes)

The added line contains no em dash characters, consistent with the repo's
"No em dashes" convention.

## Conclusion

The documentation is accurate and the referenced skill path resolves. This is a
docs-only change; no runtime code path is affected.
