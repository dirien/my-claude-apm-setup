# my-claude-apm-setup

My Claude Code and Codex setup, kept in one [Microsoft APM](https://microsoft.github.io/apm/) manifest.

Agent config has a way of scattering: settings in JSON, skills as loose markdown, hooks wired by hand, MCP servers pasted into more JSON, and a `CLAUDE.md` plus an `AGENTS.md` that slowly say different things. This repo puts all of it behind `apm.yml` and a `.apm/` folder. Run `apm install` and both agents come up the same way, on any machine.

It is self-contained. The guardrails are plain shell scripts under `scripts/`, so there is no extra tool or daemon to install — just APM, your language servers, and the tools you already use.

## What's in here

- 32 skills pulled from git and pinned to a commit (Go, CLI, DevOps, linting, repo hygiene, code review, security, plan grilling, prose humanizing, clarity and AI-slop checks, the official Pulumi skills, Terraform/OpenTofu, LSP-first code intelligence, TypeScript).
- Four local skills (`commit`, `docs-pr`, `pr`, `review`) and three subagents (`executor`, `librarian`, `reviewer`) under `.apm/`.
- One MCP server: Pulumi's hosted server.
- Four LSP servers (gopls, typescript, pyright, csharp), deployed as the `apm-lsp` plugin apm 0.29.1+ emits.
- Two guardrail hooks, as shell scripts in `scripts/`: a `PreToolUse` guard that blocks destructive Bash commands, and a `PostToolUse` hook that scans edited files for secrets and formats them.
- [rtk](https://github.com/rtk-ai/rtk) wired end to end: a `PreToolUse` hook that compresses command output before the agent reads it, plus a `lifecycle: post-install` step that fetches the pinned binary. See [rtk](#rtk-command-output-compression).
- A colored status line (directory, git branch, model, context use), installed by a second `lifecycle: post-install` step. See [Status line](#status-line).
- Instruction sources under `.apm/instructions/` that generate the agent context for both editors.

## Requirements

- [APM](https://microsoft.github.io/apm/) 0.37 or newer (`apm.lock.yaml` is lockfile v4, which older apm refuses; CI pins 1.0.0): `curl -sSL https://aka.ms/apm-unix | sh` or `brew install microsoft/apm/apm`
- `sh`, `python3`, and `grep` for the guardrail hooks (already on any dev box)
- The LSP binaries you want (`gopls`, `typescript-language-server`, `pyright`, `csharp-ls`) — APM writes the config but does not install them
- Optional formatters the post-edit hook uses when present: `gofmt`, `prettier`, `ruff`

## Quickstart

```bash
git clone https://github.com/dirien/my-claude-apm-setup
cd my-claude-apm-setup

apm install --frozen           # reproduce the pinned deps, wire .claude/ and .codex/
apm compile -t claude,codex    # generate the agent context (see below)

# then open the folder in Claude Code or Codex
```

## Use in another repo

You don't copy `.apm/` around. Depend on this repo as a single APM package and `apm install` pulls the whole thing — all skills, subagents, instructions, guardrail hooks, MCP, and LSP — into that repo's `.claude/`.

The entire consumer `apm.yml` is one dependency line:

```yaml
name: my-project
version: 1.0.0
targets:
  - claude
dependencies:
  apm:
    # '#' is the git-ref separator; '@' is reserved for the alias object-form.
    - dirien/my-claude-apm-setup#v0.7.0
includes: auto
```

```bash
apm install            # writes apm.lock.yaml + materializes .claude/
apm install --frozen   # reproducible install from the lock (use this in CI)
```

That single dependency materializes 35 skills into `.claude/skills/`, the three subagents into `.claude/agents/`, the `applyTo`-scoped instructions into `.claude/rules/`, the guardrail hooks into `.claude/apm-hooks.json` + `.claude/settings.json`, the MCP server into `.mcp.json`, and the LSP servers into the `apm-lsp` plugin under `.claude/skills/`.

Notes:

- **Pin it.** An unpinned dep installs the latest commit and drifts; `apm install` warns about it. Pin a tag (`#v0.7.0`) or a commit (`#<sha>`).
- **Generated vs vendored.** `apm_modules/` is auto-added to `.gitignore`. `.claude/` is generated — commit it, or gitignore it and run `apm install --frozen` in CI. Don't hand-edit `.claude/skills/*`; it is overwritten.
- **MCP.** `pulumi` configures automatically as a direct dep of this package. Nested a layer deeper it can be dropped unless re-declared or approved with `apm approve <pkg>` (apm 0.37 replaced `--trust-transitive-mcp` with it).

## How the agent context works

There is one source of truth for project rules: the files under `.apm/instructions/`. Each agent receives them through its own native mechanism, so nothing is written twice and the two can't drift.

| Agent | Where the rules land | Command |
| --- | --- | --- |
| Claude Code | a generated, gitignored `CLAUDE.md` that imports `AGENTS.md`, plus `.claude/rules/*.md` for `applyTo`-scoped rules | `apm install` |
| Codex | `AGENTS.md` (and `pkg/**/AGENTS.md` where the `applyTo` glob matches) | `apm compile -t claude,codex` |

Since apm 1.0, a global rule (no `applyTo`) lands only in `AGENTS.md`; Claude reads it through the generated `CLAUDE.md` import, so nothing is duplicated and `apm install` removes the old per-rule copies under `.claude/rules/`. A rule scoped with `applyTo: "pkg/**/*.go"` still gets its own file under `.claude/rules/`, placed next to the code it governs, so an agent working in a subtree loads only what applies there.

Edit an instruction file, run `make sync`, commit.

## Guardrail hooks

Two small POSIX shell scripts, wired to Claude Code and Codex through `.apm/hooks/guardrails.json`:

- `scripts/guard.sh` runs before every Bash call and blocks destructive commands (`rm -rf /`, `git push --force`, `git reset --hard`, `mkfs`, `dd if=`, and similar).
- `scripts/post-edit.sh` runs after every edit: it blocks a write that adds an obvious credential (AWS key, private key, `ghp_…`, `sk-…`, Slack token) and formats the file with `gofmt`, `prettier`, or `ruff` when the tool is installed.

Both read the hook JSON on stdin and exit 2 to block. Edit the patterns to taste.

## rtk — command output compression

[rtk](https://github.com/rtk-ai/rtk) is a CLI proxy that compresses command output before it
reaches the model. A `PreToolUse` hook rewrites Bash commands transparently (`git status` →
`rtk git status`), so the agent reads a condensed result without knowing rtk is involved.
Measured here: `git status` −85%, `git log -n 20` −61%, `ls -la` −61%. Filters cover git, ls,
grep, test runners and linters, plus `terraform`, `tofu`, `pulumi`, `kubectl`, `docker` and `aws`.

Both halves are declared in this repo, so there is no `rtk init` step:

- `.apm/hooks/rtk.json` installs the hook, which runs `scripts/rtk-hook.sh`. That script hands
  the hook input to `rtk hook claude`, a native subcommand — the legacy `rtk-rewrite.sh` script
  is deliberately **not** vendored (rtk deletes it on sight and nags daily about it, and it
  needs `jq`).
- `lifecycle: post-install` in `apm.yml` runs `scripts/install-rtk.sh`, which fetches the pinned
  release into `~/.local/bin`, SHA256-verified against the release's own `checksums.txt`.
  Linux and macOS, arm64 and x86_64.

**Lifecycle scripts are trust-gated**, so a fresh clone skips the binary install with a warning
until you run this once per machine:

```bash
apm lifecycle trust     # then: apm install
```

That gate is the opt-out: without it you still get every hook, skill and rule — just no token
savings, because the hook no-ops when the binary is absent. `RTK_VERSION` and `RTK_BIN_DIR`
override the pin and the install location.

The installer fetches the Apache-2.0 `rtk-oss` edition. Since rtk 1.0 the default `rtk` build
also links a BUSL-1.1 compression engine; the hook and every command filter ship in both, so
nothing here needs it. `RTK_EDITION=full` installs the engine build instead.

Safety: the hook only *rewrites*. It returns no `permissionDecision`, so it cannot auto-approve
anything, and it leaves destructive commands (`rm -rf /`, `git reset --hard`) untouched for
`guard.sh` to block. Claude Code merges concurrent hook verdicts most-restrictive-first, so the
guard's deny always wins.

**Worktree sessions skip the rewrite.** When the hook's `cwd` is inside a Claude Code worktree
(`.claude/worktrees/`, which `claude --worktree`, `EnterWorktree` and `isolation: worktree`
subagents all use), `scripts/rtk-hook.sh` passes the command through unchanged. Claude Code
isolates those sessions by refusing any command whose git use it can't verify from the command
text, and `rtk git status` puts a launcher in front of git, so every rewritten git command was
refused there ([rtk-ai/rtk#3864](https://github.com/rtk-ai/rtk/issues/3864)). The cost is no
compression inside worktree sessions; everywhere else rtk rewrites as before. rtk's own
`[hooks] exclude_commands` can't do this: it applies in every directory, and `git -C <path>`
slips past it ([rtk-ai/rtk#3838](https://github.com/rtk-ai/rtk/issues/3838)).

One cosmetic wart: rtk decides whether "a hook is installed" by looking for a settings.json
command that shell-splits to exactly `rtk hook claude`. Our entry runs it through
`scripts/rtk-hook.sh` so it degrades to a no-op when the binary is missing and skips worktrees,
which defeats that check — so rtk prints `[rtk] /!\ No hook installed` to stderr **once per
24h**. The hook works; the check is just fooled. Don't act on its advice: `rtk init -g`
registers a bare `rtk hook claude` in `settings.json`, which rewrites inside worktrees again.
A bare entry would also exit 127 on *every* Bash call for anyone who skipped
`apm lifecycle trust`.

## Status line

APM has no primitive for Claude Code's `statusLine` setting, so it ships as a
`lifecycle: post-install` step next to the rtk one. `scripts/install-statusline.sh` copies
`scripts/statusline.sh` to `~/.claude/apm-statusline.sh` and points `statusLine` in
`~/.claude/settings.json` at it:

```text
docs ⎇ main* │ Opus 5.5 │ 12% ctx
```

- The directory is bold blue and the model magenta.
- The branch is green when the tree is clean, and yellow with a trailing `*` when it is dirty.
- Context use is green, then yellow from 50%, then red from 80%.

It uses `jq` when present and falls back to `sed`. The installer never overwrites a
`statusLine` you configured yourself: it only writes the setting when it is missing or already
points at `apm-statusline.sh`. It is idempotent, so an environment that reseeds
`settings.json` on every start (a sandbox, say) can simply re-run it.

In a [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) `claude` sandbox (sbx 0.51+),
the workload sets its own `statusLine`, `/usr/local/bin/sbx-claude-hook claude-status`, which
feeds the Docker desktop app and draws nothing. The installer treats that one as replaceable,
and `apm-statusline.sh` forwards its input to the hook whenever the hook exists, so the
desktop app's session view keeps working next to the terminal status line. Like rtk, it is
trust-gated (`apm lifecycle trust`); `APM_STATUSLINE=0` skips it.

## Make targets

```
make install     # apm install
make sync        # regenerate agent context after editing .apm/instructions
make check       # validate primitives + fail if AGENTS.md / .claude/rules are stale
make ci-install  # apm install --frozen + apm audit --ci  (the npm-ci equivalent)
make sbom        # CycloneDX + SPDX SBOM of the agent dependencies, offline and reproducible
make bundle      # offline release zip so others skip cloning the skill repos
```

The GitHub Actions workflow in `.github/workflows/apm.yml` runs the install, audit, validate, and SBOM steps on every push, on a pinned apm (1.0.0) so the lockfile and the CLI that reads it move together.

## What's mine and what's borrowed

The four workflow skills, the vendored `humanizer` skill (copied from `blader/humanizer@772ddef`, upstream v5.0.2 — its skill sits at the repo root, a shape apm 0.27 stopped resolving as a dependency; 0.28 through 1.0.0 resolve it again, so the copy is a candidate for re-pinning), three agents, two guardrail hooks, the rtk hook and its installer, and the instruction files under `.apm/` live in this repo. rtk itself is upstream — this repo only pins and wires it. The 32 skills under `dependencies` come from `jeffallan/claude-skills`, `rshade/agent-skills`, `netresearch/agent-rules-skill`, `mattpocock/skills`, `wshobson/agents` (the `shellcheck-configuration` skill of its `shell-scripting` plugin), `pulumi/agent-skills` (the eight skills of its `pulumi/` plugin), `antonbabenko/terraform-skill` plus its recommended companion plugin `antonbabenko/agent-plugins/plugins/code-intelligence`, `sickn33/agentic-awesome-skills` (just its `typescript-expert` skill), `addyosmani/clarity`, and `FeedHive/ai-slop-detector`; `apm.lock.yaml` pins each to a commit and `apm install --frozen` reproduces them.

## Reading

- `docs/APM-ADOPTION.md` — which APM features this setup uses, which it skips, and why (each checked against `apm` 0.22).

## License

MIT. See `LICENSE`.
