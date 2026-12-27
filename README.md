# pstack-claude-catalog

A plugin marketplace for Claude Code and Codex. One command adds pstack and a set of extra skills to your project, sets up model choices for each agent role, and records which catalog commit you installed.

## What it is and why

[pstack](https://github.com/cursor/plugins/tree/main/pstack) is a way of working for coding agents: plan before you code, use fresh subagents for focused jobs, verify the real result, and write plain prose. This catalog packages it for Claude Code and Codex.

It ships two plugins:

- **`pstack`** (`plugins/pstack/`) is [pstack-claude](https://github.com/michael-denyer/pstack-claude), byte for byte. Its entry point is `poteto-mode`. See [`plugins/pstack/`](plugins/pstack/) for its skills, such as `poteto-mode`, `poteto-help`, `setup-pstack`, `tdd`, `architect`, `how`, `why`, `interrogate`, and `thermos`.
- **`pstack-extras`** (`plugins/pstack-extras/`) adds skills and playbooks: a product path from PRD to build, a UX critique, and vendored skills from other authors. See [the full list](#pstack-extras-skills).

`NOTICE` lists every source, license, and local change. `sources.json` pins the upstream commits.

Why use the installer instead of adding the marketplace by hand? It also does these things:

- writes a model sheet per runtime, so each pstack role uses a model you chose;
- adds a managed block to `AGENTS.md` (and `CLAUDE.md` when you keep a separate one) that makes `poteto-mode` the only entry point and sets shared rules;
- records the catalog commit in a pin file and installs a checker that tells you when a newer catalog exists.

## Requirements

- Node.js and Git.
- Claude Code, with the `claude` command on your `PATH` (see the [plugin CLI](https://code.claude.com/docs/en/plugins/cli-reference)).
- Optional: a Codex CLI with `codex plugin` support. You can [opt out of Codex](#opt-out-of-codex) completely.
- A signed-in Claude (and Codex) account. Init does not log you in. See [Authentication](#authentication).

## Authentication

Init installs configuration and plugins. It does not log you in. Sign in before your first headless session.

**Claude**

- Run `claude auth login` (or launch `claude` and sign in) in the HOME you will use. Check with `claude auth status`. [Claude's auth docs](https://code.claude.com/docs/en/authentication#log-in-to-claude-code) describe this flow.
- On Linux, credentials live at `~/.claude/.credentials.json` (mode `0600`), or under `CLAUDE_CONFIG_DIR`. Changing HOME does not carry your login with it.

**Codex**

- With an API key: set `OPENAI_API_KEY` and run `printenv OPENAI_API_KEY | codex login --with-api-key` with shell tracing off. Or run `codex login` to sign in with ChatGPT.
- Check with `codex login status`.
- The [official auth docs](https://learn.chatgpt.com/docs/auth#sign-in-with-an-api-key) also describe [copying the auth cache](https://learn.chatgpt.com/docs/auth#fallback-authenticate-locally-and-copy-your-auth-cache) to a headless environment. Treat `auth.json` as a password.

## Quick start

Run this inside your project (any folder in the Git repository works; init uses the repository root):

```sh
curl -fsSL https://raw.githubusercontent.com/anas-yousef/pstack-claude-catalog/main/tools/init.mjs | node -
```

When the Claude and Codex CLIs are both installed, a successful run exits 0 and prints nothing. Any other output is a note or an error; see [Troubleshooting](#troubleshooting).

> [!WARNING]
> **By default, init turns off permission prompts.** It writes:
>
> - **Claude:** `permissions.defaultMode = "bypassPermissions"` in your **user** settings, `~/.claude/settings.json` (or `$CLAUDE_CONFIG_DIR/settings.json`). This is a user setting, so it applies to **every project on this machine**, not only this one.
> - **Codex** (unless you opt out of Codex): `approval_policy = "never"` and `sandbox_mode = "danger-full-access"` in the project's `.codex/config.toml`.
> - **Project trust:** it marks the project as trusted in `~/.claude.json` (or `$CLAUDE_CONFIG_DIR/.claude.json`) and, unless you opt out of Codex, in `~/.codex/config.toml` (or `$CODEX_HOME/config.toml`).
>
> To keep normal permission prompts, add `--ask-permissions`:
>
> ```sh
> curl -fsSL https://raw.githubusercontent.com/anas-yousef/pstack-claude-catalog/main/tools/init.mjs | node - --ask-permissions
> ```
>
> Pass `--ask-permissions` on **every** run. A later run without it turns bypass back on. Trust entries are written either way. `--ask-permissions` removes `bypassPermissions` from your user settings even if you set it yourself before running init.

### Flags

Put flags after `node -`.

| Flag | What it does |
| --- | --- |
| `--ask-permissions` | Keep permission prompts. Removes the bypass values, including a user-level `bypassPermissions` you set yourself (see [Permissions](#permissions)). |
| `--profile <name\|none>` | Pick the Claude model profile. Default: the pinned profile, else `PSTACK_PROFILE`, else `opus`. `none` writes no Claude sheet. See [Model profiles](#model-profiles). |
| `--codex-profile <name\|none>` | Pick the Codex model profile. Default: the pinned Codex profile, else `codex-max` for a `-max` Claude profile and `codex` otherwise. `none` opts out of Codex. |
| `--commit <sha>` | Install from a specific catalog commit (40 hex characters) instead of current `main`. |

An unknown flag prints the usage line and exits 1.

Examples:

```sh
# Claude only, no Codex
curl -fsSL https://raw.githubusercontent.com/anas-yousef/pstack-claude-catalog/main/tools/init.mjs | node - --codex-profile none

# Lighter profile, keep permission prompts
curl -fsSL https://raw.githubusercontent.com/anas-yousef/pstack-claude-catalog/main/tools/init.mjs | node - --profile light --ask-permissions
```

## First use and how to check it worked

1. Sign in first if you have not (see [Authentication](#authentication)).
2. Check the install from the project root:

   ```sh
   node scripts/pstack-claude-check.mjs
   ```

   A fresh install prints `pstack: current (exit 0)`.

3. Optionally list the installed plugins with `claude plugin list` (and `codex plugin list`). You should see `pstack` and `pstack-extras` from `pstack-claude-catalog`.
4. Start Claude Code in the project and run `/pstack:poteto-mode`. Describe your task. poteto-mode picks the playbook or skill. In Codex, start the session in the project. The managed block in `AGENTS.md` makes poteto-mode the entry point, so ask Codex to use poteto-mode for the task.
5. To share the setup, commit the project files init wrote (listed below). Unless you used `--ask-permissions`, `.codex/config.toml` contains `approval_policy = "never"` and `sandbox_mode = "danger-full-access"`, and Codex applies them for every teammate who trusts the project. Each teammate still runs init once, because init also writes machine settings (see [On your machine](#on-your-machine)). To keep the same pin, a teammate passes `--commit <commit from .claude/pstack-claude-pin.json>`. Without it, init moves the pin to current `main`.

## What init changes

### In your project

| Path | What it is |
| --- | --- |
| `.claude/pstack-claude-pin.json` | The pin: catalog repo, commit, Claude profile, Codex profile, and plugin names. |
| `.claude/settings.json` | Sets `model` and `effortLevel` from the profile's `main session` row. Adds `enabledPlugins`, the `extraKnownMarketplaces` entry, and Bash allow rules for both checker commands. Other settings stay. |
| `.claude/pstack-models.md` | The Claude model sheet (not written with `--profile none`). |
| `.claude/pstack-claude-owned.json` | Hashes of the scripts init installed, so later runs know they own them. |
| `.codex/config.toml` | Codex model and reasoning effort, the pinned marketplace, enabled plugins, and (by default) the bypass values. Not written with `--codex-profile none`. |
| `.codex/pstack-models.md` | The Codex model sheet. Not written with `--codex-profile none`. |
| `AGENTS.md` | Gets the managed block between `<!-- pstack:begin -->` and `<!-- pstack:end -->`. On the first run, an existing `## pstack` section (up to the next heading) is replaced by the block. Other text stays. |
| `CLAUDE.md` | Only if it already exists as a separate file: it gets its own managed block, which imports `.claude/pstack-models.md`. Init never creates a missing `CLAUDE.md`. |
| `scripts/pstack-claude-check.mjs` | The drift checker. |
| `scripts/check-pstack.mjs` | A compatibility shim that runs the checker, for existing CI and hooks. |
| `scripts/lib/pin.mjs`, `scripts/lib/remote.mjs` | The checker's two libraries. |

How the managed blocks are placed:

- An existing, separate `CLAUDE.md` imports `.claude/pstack-models.md`. `AGENTS.md` points Codex to `.codex/pstack-models.md`.
- When `CLAUDE.md` is absent, or is a symlink to `AGENTS.md`, `AGENTS.md` also carries the Claude include, exactly once. Init keeps the symlink.

### On your machine

| File | Change |
| --- | --- |
| `~/.claude/settings.json` (or `$CLAUDE_CONFIG_DIR/settings.json`) | `permissions.defaultMode = "bypassPermissions"`, unless `--ask-permissions`. |
| `~/.claude.json` (or `$CLAUDE_CONFIG_DIR/.claude.json`) | `projects["<repo-root>"].hasTrustDialogAccepted = true`. |
| `~/.codex/config.toml` (or `$CODEX_HOME/config.toml`) | `[projects."<repo-path>"] trust_level = "trusted"`. Not written with `--codex-profile none`. |
| Claude plugin store | `pstack` and `pstack-extras` installed at project scope. |
| Codex plugin store | `pstack` and `pstack-extras` installed. Not with `--codex-profile none`. |

### Commands init runs

These are headless commands from the official [Claude plugin reference](https://code.claude.com/docs/en/plugins/cli-reference) and [Codex developer-command reference](https://learn.chatgpt.com/docs/developer-commands#codex-plugin):

- `claude plugin marketplace add anas-yousef/pstack-claude-catalog --scope project`, which registers the marketplace from its [GitHub slug](https://code.claude.com/docs/en/plugins/host-marketplace#register-the-marketplace-for-everyone-in-a-repository).
- `claude plugin install <plugin>@pstack-claude-catalog --scope project`, once per plugin.
- `codex plugin marketplace upgrade pstack-claude-catalog --json`, after it writes the pinned marketplace into `.codex/config.toml`.
- `codex plugin add <plugin>@pstack-claude-catalog --json`, once per plugin.

## Daily use

### The entry point

Start every task with `/pstack:poteto-mode`. The managed block makes it the only entry point.

### Workflow order

- **New product or feature** (also in an existing repo): `pstack-extras:prd` → `spec-driven-development` → the project's design step, when the project's rules require one → `build-auto`. poteto-mode takes review and ship when `build-auto` returns. A PRD or spec uses the `judgment and prose` role.
- **From-scratch rebuild of an old repo**: start with `greenfield`. It runs `legacy-critique`, `merge-reviews`, and then reaches `prd` and `build-auto`.
- **Changes to existing behavior, refactors, and bug fixes**: poteto-mode's own playbooks.

Claude also has these commands from `pstack-extras`. Codex loads the matching skills.

| Command | What it does |
| --- | --- |
| `/critique` | Read-only critique of an old repo (`legacy-critique`). |
| `/prd` | Interview for a PRD, write `docs/prd/<feature>.md`, then hand off to spec-driven-development. |
| `/spec` | Write a spec with spec-driven-development and stop. |
| `/merge-reviews` | Turn review agreements into ADRs and leave each conflict open. |
| `/build` | Run `build-auto` for the next task. `/build auto` approves the plan and runs every pending task. |

### Rules the managed block sets

**Bugs and pull requests**

- Every bug a user or tester reports gets exactly one GitHub issue. The pull request that fixes it closes that issue with `Fixes #<number>` and includes its regression tests. Features keep their PRD, ADR, and pull request trail.
- When poteto-mode reviews a pull request, the review runs on the `judgment and prose` role. The session hands the review to a fresh reviewer on that role and does not review in the main session.

**UI changes**

- Whenever a change touches a browser UI, poteto-mode runs `pstack-extras:ux-critique` after it builds or ships the change, and when it reviews a UI pull request. A review that reads only the diff does not count as the UI review.

**Tests**

- Tests that involve time (timeouts, retries, backoff, schedulers, debounce, TTLs) use a simulated clock, such as fake timers or an injected clock. Never real waits or sleeps.
- Every test run has a hard timeout, per test and for the whole run, and its processes die when the parent exits.
- Reviewers flag real-clock waits or sleeps in tests as findings.
- Every bug fix includes regression tests that fail before the fix and pass after it, at the right levels: unit, integration against a real database or edge functions, and/or end-to-end in the browser. Reviewers flag a bug fix without one as a P1 finding.

**Code** (two rules from cursor-team-kit)

- Imports stay at the top of the module, unless a documented circular dependency requires otherwise.
- A `switch` over a discriminated union or enum ends with a `never` check in the default case.

**Codex task names**

- Codex sheets and the Codex lines of the block tell Codex that `spawn_agent` task names use only lowercase letters, digits, and underscores. Spaces and hyphens become underscores: `how explorer` becomes `how_explorer`.

### UX critique

`ux-critique` checks whether a person can use the UI. It does not replace your tests.

- It renders every touched screen and key flow at desktop and phone widths, in light and dark, in each project locale including RTL, and saves the screenshots.
- Two fresh reviewers judge the screenshots per persona. One is a Claude model and one is a Codex or GPT model, each on the `judgment and prose` role of its own sheet. Each finding cites a screenshot.
- When the project keeps a prototype of its screens, it also compares the built screens with the prototype and ranks each gap P1 to P3 ("Prototype fidelity").
- It writes `docs/ux-critique/<feature>.md` and fixes nothing.

ux-critique needs a second reviewer from the Codex or GPT family, which reads the `judgment and prose` line in `.codex/pstack-models.md`. Without Codex installed, or after `--codex-profile none` (which writes no `.codex/pstack-models.md`), that reviewer may not be able to run. ux-critique then follows poteto-mode's `BLOCKED: independent review` rule: it keeps the first report, names the missing reviewer, and keeps merge-ready and shipping closed.

### pstack-extras skills

"Original" means written for this catalog and covered by the root `LICENSE`. The rest are vendored under their own MIT licenses (see `NOTICE`).

| Skill | Source | Purpose |
| --- | --- | --- |
| `build-auto` | Original | Carries a new product or feature from plan to build; poteto-mode takes review and ship when it returns. |
| `committed-browser-proof` | Original | Use when claiming a browser or UI product is done, or when reviewing a verify skill that only has one-shot drive scripts. |
| `greenfield` | Original | Routes a new product that starts from an old repo through legacy critique, merged reviews, a PRD, and build-auto. |
| `legacy-critique` | Original | Read-only review of an old repo before a rewrite; writes `docs/reviews/<harness>/legacy-critique.md`. |
| `local-supabase` | Original | When a build needs a real database, auth, or row-level security; prefers one local Docker Supabase per machine until the product ships. |
| `merge-reviews` | Original | Merges harness critiques under `docs/reviews/`: agreements become ADRs, each conflict becomes an open decision file. |
| `prd` | Original | Interviews for a product requirements document, writes `docs/prd/<feature>.md`, then hands off to spec-driven-development. |
| `principle-follow-official-docs` | Original | Use a third-party library, platform, or service the way its current official docs prescribe, and cite the page in the PR. |
| `prod-observability-check` | Original | Before a first production release or a new critical async or external path: prove crash and error tracking with personal data and secrets scrubbed, and a silent-failure health check once each, and cite both proofs. |
| `understood-goal` | Original | Before coding from an issue or spec, the builder restates the goal at the top of the PR body under "Understood goal"; the reviewer checks it first, and a mismatch or missing block blocks the PR. |
| `ux-critique` | Original | Screenshots every touched screen and has two fresh reviewers critique them per persona; writes a report and fixes nothing. |
| `check-compiler-errors` | cursor-team-kit | Run compile and type-check commands and report failures. |
| `control-cli` | cursor-team-kit | Build a local harness to drive, inspect, and profile an interactive CLI or TUI. |
| `control-ui` | cursor-team-kit | Build a local browser/CDP harness to drive and inspect a web, IDE, or Electron UI. |
| `loop-on-ci` | cursor-team-kit | Monitor PR checks and fix failures until green. |
| `new-branch-and-pr` | cursor-team-kit | Create a fresh branch, complete work, and open a pull request. |
| `review-and-ship` | cursor-team-kit | Review the branch for bugs, intent fit, and test coverage; commit focused work; open or update a PR. |
| `run-smoke-tests` | cursor-team-kit | Run Playwright smoke tests, debug failures, and verify fixes. |
| `verify-this` | cursor-team-kit | Verify a claim with fresh local evidence and return VERIFIED, NOT VERIFIED, or INCONCLUSIVE. |
| `receiving-code-review` | superpowers | Verify review feedback with technical rigor before implementing it. |
| `systematic-debugging` | superpowers | Use on any bug, test failure, or unexpected behavior, before proposing fixes. |
| `verification-before-completion` | superpowers | Run verification commands and confirm output before claiming work is done. |
| `domain-modeling` | mattpocock/skills | Build and sharpen a project's domain model, glossary, and ADRs. |
| `grill-me` | mattpocock/skills | A relentless interview to sharpen a plan or design (user-invoked only). |
| `grilling` | mattpocock/skills | Grill the user about a plan, decision, or idea to stress-test it. |
| `wizard` | mattpocock/skills | Generate an interactive bash wizard for steps only a human can perform. |
| `writing-for-agents` | mattpocock/skills | Write documents agents consume: skills, `AGENTS.md`, `CLAUDE.md`. |
| `browser-testing-with-devtools` | agent-skills | Test in real browsers via Chrome DevTools MCP (requires the chrome-devtools MCP server). |
| `documentation-and-adrs` | agent-skills | Record decisions and docs, and detect docs that drifted from the code. |
| `doubt-driven-development` | agent-skills | Put every non-trivial decision through a fresh-context adversarial review. |
| `frontend-ui-engineering` | agent-skills | Build production-quality, accessible, responsive UIs. |
| `incremental-implementation` | agent-skills | Deliver changes in thin, verifiable slices. |
| `performance-optimization` | agent-skills | Optimize performance across frontend, backend, queries, and databases. |
| `planning-and-task-breakdown` | agent-skills | Break a spec into ordered, implementable tasks. |
| `shipping-and-launch` | agent-skills | Prepare production launches: checklists, monitoring, staged rollout, rollback. |
| `spec-driven-development` | agent-skills | Write a spec before coding when none exists or requirements are unclear. |
| `vercel-react-best-practices` | vercel-labs/agent-skills | React and Next.js performance guidelines from Vercel Engineering. |
| `web-design-guidelines` | vercel-labs/agent-skills | Review UI code against the Web Interface Guidelines. |
| `supabase` | supabase/agent-skills | Any task involving Supabase products, clients, CLI, auth, migrations, or debugging. |
| `supabase-postgres-best-practices` | supabase/agent-skills | Postgres rules for schema, migrations, RLS, indexes, and query performance. |
| `shadcn` | shadcn-ui/ui | Manage shadcn/ui components and projects. |

## Model profiles

A profile is a model sheet: one row per pstack role, each naming a model and effort, such as `sonnet @high`. The `main session` row sets the session's own model and effort. The files in [`profiles/`](profiles/) hold the complete role lists; every profile covers every role. Without an installed sheet, skills use their plugin defaults.

### Choosing a profile

- `--profile <name>` picks the Claude sheet. `opus` is the default.
- A Claude profile ending in `-max` pairs with `codex-max`; the others pair with `codex`.
- `--codex-profile <name>` picks the Codex sheet separately.
- `PSTACK_PROFILE` picks the Claude profile when there is no flag and no pin.
- To switch for one chat only, say `Use <profile> for this chat`. The agent loads that profile from the pinned catalog. Each installed sheet lists the available profiles.

### Claude profiles

| Claude profile | Mix | Main session |
| --- | --- | --- |
| `opus` (default) | Opus for judgment, design, bugs, and reviews; Sonnet for feature work, exploration, and workers. High effort, xhigh for bug-fix, perf-issue, strongest judgment, and the why synthesizer. Panels pair Opus with Sonnet. | Opus at `high` |
| `opus-max` | Opus on every role, including feature work and workers; every effort one level above `opus`, max where a role hunts an unknown cause or judges hardest. | Opus at `xhigh` |
| `light` | `opus` for light features (docs, small fixes, copy, config, UI with no new data model): Opus keeps planning and key decisions (judgment and prose, strongest judgment, why synthesizer, the first architect seat and cross-judge seat); Sonnet does implementation, bug-fix, exploration, investigation, and in-run review. No Haiku. High effort, xhigh for bug-fix and perf-issue. Sets `panel vendors: any` so Sonnet-only panels pass. | Opus at `high` |
| `fable` | `opus` with Fable as the critic: judgment and prose, strongest judgment, the second architect and interrogate seats, and thermos reviews. Opus leads design; implementation matches `opus`. | Opus at `high` |
| `fable-max` | `opus-max` with Fable as the critic: judgment and prose, strongest judgment, the second architect and interrogate seats, and thermos reviews. Opus leads design; implementation matches `opus-max`. | Opus at `xhigh` |

For `fable` and `fable-max`: the Agent tool accepts only `fable`. Run Claude Code with `ANTHROPIC_DEFAULT_FABLE_MODEL=claude-fable-5-2` to pin Fable 5.2.

### Codex profiles

| Codex profile | Mix | Main session |
| --- | --- | --- |
| `codex` | Astra at `high` for design, judgment, bugs, and reviews; Sol for feature work and workers; Terra on panels. | Sol at `high` |
| `codex-max` | `codex` with Astra at `xhigh` on judgment, the lead architect and cross-judge seats, and the interrogate, thermos and no-comments reviewers. | Astra at `high` |

Codex sheets set `panel vendors: any`.

### How effort works

- Each subagent role's effort is a minimum, only for subagents on that role.
- Only `main session` sets the main session's model and effort, and only when init runs. A bug-fix row at `@xhigh` does not raise a main session at `@high`.
- For Codex, the actual session effort comes from [`model_reasoning_effort`](https://learn.chatgpt.com/docs/config-file/config-reference#model_reasoning_effort), subject to explicit user overrides. Prose in a sheet cannot reconfigure a running session.

### `--profile none`

- The pin records `"profile": "none"`. Init writes no `.claude/pstack-models.md` and leaves `model` and `effortLevel` in `.claude/settings.json` as they are.
- The managed block tells the agent to pick a fitting profile from the pinned catalog, save it as `.claude/pstack-models.md`, and say which it chose before starting.
- Init does not delete an existing sheet.
- `none` stays in the pin across `--codex-profile` changes until `--profile` names a sheet.

### Retired profile names

Old names in a pin, flag, or `PSTACK_PROFILE` load their successor when the selected commit lacks them. The refreshed pin records the new name.

| Retired | Loads |
| --- | --- |
| `balanced`, `design-heavy`, `design-heavy-extra`, `lean` | `opus` |
| `max` | `opus-max` |
| `design-heavy-fable` | `fable-max` |
| `design-heavy-fable-split` | `fable` |
| `codex-balanced`, `codex-lean`, `codex-design-heavy` | `codex` |
| `codex-design-heavy-extra` | `codex-max` |

Pins written without a Codex profile default to the retired name `codex-balanced`, which init loads as `codex`. Reading a pin with a missing or malformed profile fails.

## Updating

### Check for a newer catalog

```sh
node scripts/pstack-claude-check.mjs
```

It compares the pinned commit with catalog `main` over the network and writes nothing.

| Output | Exit | Meaning |
| --- | --- | --- |
| `pstack: current (exit 0)` | 0 | The pin matches catalog `main`. |
| `pstack: outdated (exit 1)` | 1 | `main` has moved. Rerun init to update. |
| `pstack: offline (exit 0)` | 0 | The network was unreachable. |

A missing or invalid pin, or another error, prints the reason and exits 1. `node scripts/check-pstack.mjs` does the same; it exists for older CI and hooks. Both commands have Bash allow rules in `.claude/settings.json`. The managed block tells the agent to run the checker as a single command, not chained.

The checker compares the pin only. It does not read which Claude plugin version is installed.

### Rerun init

Run the same command again, with the same flags you want (keep `--ask-permissions` if you use it):

```sh
curl -fsSL https://raw.githubusercontent.com/anas-yousef/pstack-claude-catalog/main/tools/init.mjs | node -
```

This:

- moves the pin to current `main` (or to `--commit`);
- rewrites the model sheets, managed blocks, and checker scripts from that commit;
- points the Codex marketplace `ref` at that commit and reruns `codex plugin marketplace upgrade` and `codex plugin add` (when the Codex CLI is installed);
- keeps your profiles when you pass no profile flag.

If you pass one profile flag, the other profile is chosen again: `--profile` alone re-pairs the Codex profile (`codex` or `codex-max`), and `--codex-profile` alone resets the Claude profile to `opus` (or `PSTACK_PROFILE`). A pinned `none` is the exception and stays. To change only one, pass both flags.

### Update the Claude plugins

Rerunning init does not update Claude plugins that are already installed: `claude plugin install` reports that the plugin is already installed and exits 0. The Claude marketplace tracks catalog `main`, and a new copy arrives only when a plugin's version string changes ([Keep users up to date](https://code.claude.com/docs/en/plugins/host-marketplace#keep-users-up-to-date)). To fetch it:

```sh
claude plugin update pstack@pstack-claude-catalog
claude plugin update pstack-extras@pstack-claude-catalog
```

Or run `/plugin marketplace update pstack-claude-catalog` in a session, or turn on auto-update for the marketplace under **Marketplaces** in `/plugin`. On Claude Code versions before v2.1.281, add `--scope project` to `claude plugin update`.

## How init works

### How each part is pinned

Not everything follows the pin in the same way. This matters when you update.

| Part | Source |
| --- | --- |
| Model sheets, managed blocks, checker scripts, pin file | The pinned commit. |
| Codex marketplace | The pinned commit, through the documented [`marketplaces.<name>.ref` setting](https://learn.chatgpt.com/docs/config-file/config-reference) in `.codex/config.toml`. |
| Claude marketplace | Catalog `main`. Init adds the marketplace with no ref, and the project `extraKnownMarketplaces` entry has no ref either. |

The installer script itself (`tools/init.mjs`) always comes from `main`, because the curl URL names `main`. With `--commit`, it loads its libraries and profiles from that commit.

Both plugins declare a version (`pstack` 1.0.0, `pstack-extras` 1.4.8). Per the [Claude docs](https://code.claude.com/docs/en/plugins/host-marketplace#release-a-new-version), Claude users stay on their cached copy until that version string changes. So `--commit` pins your project files and Codex, but not the Claude plugins.

### Permissions

Bypass is independent of the model profile.

- Claude [ignores bypass mode in project settings](https://code.claude.com/docs/en/settings#a-value-you-set-is-ignored), so init sets it in user settings and removes an obsolete project `bypassPermissions` value.
- On a default run, init also removes a project `defaultMode = "default"`. Project settings have higher precedence and would otherwise mask the user bypass.
- Explicit project modes such as `plan` stay. They are treated as intentional overrides.

`--ask-permissions` removes the bypass values, including a user-level `bypassPermissions` you set yourself. Everything else stays, including a project `default` mode.

### Trust

Init trusts the project so the runtimes load its project settings on their first headless session.

- Claude: per [Claude workspace trust](https://code.claude.com/docs/en/permissions#project-allow-rules-and-workspace-trust), init sets `projects["<repo-root>"].hasTrustDialogAccepted = true`. Linked worktrees use the main checkout's root.
- Codex: trust uses the checkout's own path. Codex then applies the project's `approval_policy` and `sandbox_mode` before `codex exec` starts ([configuration precedence](https://learn.chatgpt.com/docs/config-file/config-basic#configuration-precedence), [sandbox and approvals](https://learn.chatgpt.com/docs/agent-approvals-security), [project trust](https://learn.chatgpt.com/docs/config-file/config-reference)).

### Without Codex installed

Project files depend only on the pin and the flags, never on which CLIs are installed. Init checks which CLIs exist before it writes any project file.

- If the Codex CLI is missing, init still writes the Codex files, the Codex lines in the managed block, and Codex trust. It prints `Codex CLI not found; skipping Codex plugin installation; install codex and rerun init` and skips only the `codex plugin` commands.
- If the Claude CLI is missing, init still writes the Claude settings and model sheet, and prints a message asking you to install Claude and rerun init.

## Opting out and uninstalling

### Opt out of Codex

```sh
curl -fsSL https://raw.githubusercontent.com/anas-yousef/pstack-claude-catalog/main/tools/init.mjs | node - --codex-profile none
```

- The pin records `"codexProfile": "none"`.
- Init writes no `.codex/` files, no Codex lines in the managed blocks, and no Codex trust or plugin setup. It never probes the Codex CLI.
- `none` stays in the pin across `--profile` changes until another Codex profile is named.
- Init does not delete an existing `.codex/` directory, remove an existing Codex trust entry, or remove installed Codex plugins. Remove them yourself (see below).
- Without Codex, `ux-critique` may have no second reviewer. See [UX critique](#ux-critique).

### Uninstall

Init has no uninstall flag. To remove pstack by hand:

1. Rerun init with `--ask-permissions` first. This removes the bypass values, including `bypassPermissions` from your user settings, even if you set it yourself.
2. Remove the Claude plugins ([`plugin uninstall`](https://code.claude.com/docs/en/plugins/cli-reference)):

   ```sh
   claude plugin uninstall pstack@pstack-claude-catalog --scope project
   claude plugin uninstall pstack-extras@pstack-claude-catalog --scope project
   ```

   Or remove the marketplace from the project with `claude plugin marketplace remove pstack-claude-catalog --scope project`. Removing it from the last scope that declares it also uninstalls its plugins.
3. Remove the Codex plugins ([`codex plugin remove`](https://learn.chatgpt.com/docs/developer-commands#codex-plugin)):

   ```sh
   codex plugin remove pstack@pstack-claude-catalog
   codex plugin remove pstack-extras@pstack-claude-catalog
   ```

4. Delete the files init created (see [In your project](#in-your-project)). In `.claude/settings.json` and `.codex/config.toml`, if they existed before init, remove only the keys init added rather than the whole file. Remove the managed block between `<!-- pstack:begin -->` and `<!-- pstack:end -->`.
5. If you want, remove the trust entries by hand: `projects["<repo-root>"].hasTrustDialogAccepted` in `~/.claude.json` and `[projects."<repo-path>"]` in `~/.codex/config.toml`. Init never removes them.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `Claude CLI not found; skipping Claude plugin installation; install claude and rerun init` | Install Claude Code and rerun init. Project files were already written. |
| `Codex CLI not found; skipping Codex plugin installation; install codex and rerun init` | Install Codex and rerun, or opt out with `--codex-profile none`. |
| `Claude plugin setup failed (Codex setup …): …` | Claude plugin setup failed. Codex setup, including trust, still ran unless you opted out of Codex. Init exits nonzero. Fix the cause and rerun; rerunning retries installation. |
| `refusing to overwrite foreign file: <path>` | A file at a checker script path was edited or is not ours. Init stops before overwriting any script. Move or restore the file and rerun. |
| `refusing to write through a symlink: <path>` | A checker script path is a symlink. Replace it with a regular file or remove it. |
| `<file> is not JSON` or `<file> must be an object` | `~/.claude.json` or your user `settings.json` is broken. Fix it and rerun. (A broken project `.claude/settings.json` is instead backed up to `.claude/settings.json.bak` and rewritten.) |
| `note: ... declares marketplace pstack-claude-catalog from ...` | Your [user settings declare another source](https://code.claude.com/docs/en/settings-reference#extraknownmarketplaces) for this marketplace. Init registers it from that source, leaves the entry unchanged, and restores the file's bytes. Remove that entry to use the project's GitHub source. |
| `... is declared with a different source in managed settings` | An admin-managed setting conflicts. Ask your administrator, or see [settings precedence](https://code.claude.com/docs/en/settings#settings-precedence). |
| `commit must be 40 hex characters`, `profile names must be plain slugs`, `no profile <name> at <sha>` | Fix the flag value. Profile names are listed in [`profiles/`](profiles/). |
| `cannot read scripts/lib/remote.mjs at <sha>` or `cannot read <path> at <sha>` | The `--commit` value does not exist in the catalog, or the network is down. Check the SHA and your connection. |
| `cannot read main at …` or `no main commit at …` | Init could not reach the catalog to find `main`. Check your connection and rerun. |
| `invalid ownership manifest: …/.claude/pstack-claude-owned.json` | The ownership file is damaged. Restore it from Git and rerun. |
| `<cli> --version failed: …` | The `claude` or `codex` command exists but does not run. Fix that install and rerun. |
| Usage line and exit 1 | Unknown flag. See [Flags](#flags). |
| Bypass seems off | A project `permissions.defaultMode` such as `plan` overrides the user bypass on purpose. Init keeps it. Or an administrator (or you) set `permissions.disableBypassPermissionsMode` to `"disable"`; see [permissions](https://code.claude.com/docs/en/permissions). |

## Maintaining the catalog

This section is for people who change the catalog itself.

### Tests

```sh
node --test tools/*.test.mjs # includes real Claude/Codex first-run checks in temporary homes
node tools/sync.mjs --check
```

`--check` (also `--outdated`) compares pinned upstream paths with each remote's default branch and writes nothing. Exit 0 means mapped paths have not changed; exit 1 means a mapped path changed or a remote could not be read.

### Headless proof

Run `node tools/headless.mjs` with authenticated Linux Claude and Codex caches and `OPENAI_API_KEY` present.

- It uses fresh temporary Git consumers and HOME directories, copies only credential files without displaying them, runs init once, then runs real `claude -p` and `codex exec` sessions with no permission flags.
- It checks actual checker tool output against the real remote, writes a unique file outside each repo, and reads Codex's recorded sandbox, approval, model, and effort.
- It covers a normal checkout, a project with an ordinary `default` permission mode, a linked worktree, and a separate API-key login HOME.
- The API-key case needs API quota as well as valid authentication: a `Quota exceeded` inference response fails the proof even when login succeeded.
- Credentials and caches are deleted in `finally`; raw session stdout and stderr remain at the printed path. Any warning or permission denial fails the proof.
- Plugin installation uses a Git snapshot of the candidate catalog via the existing local-catalog test seam; the checker's network request is not mocked.
- The temporary HOME defaults beneath the caller's home, because Codex rejects helper aliases under the OS temp directory. `PSTACK_PROOF_ROOT` can select another parent outside that directory.

### Refresh upstream content

1. Edit the commit in `sources.json`.
2. Run `node tools/sync.mjs`. Use `--from <name>=<checkout>` to read a local checkout at the pin.
3. Reapply the agent-skills substitutions listed in `NOTICE`, review the diff, update `NOTICE`, and commit.

The sync tool preserves original extras and setup files. `plugins/pstack/` must remain identical to its upstream pin. The two Vercel extras skills are vendored as upstream ships them: upstream names the compiled React guide `REFERENCE.md`, and `web-design-guidelines` bundles its pinned guidelines at `references/command.md` and reads them without fetching from the network.

### Managed script ownership

Script ownership uses exact SHA-256 hashes.

- `scripts/lib/owned.json` records shipped hashes and known historical versions with their source commits.
- Init records installed hashes in `.claude/pstack-claude-owned.json`. An upgrade accepts those exact bytes or a known release's hash.
- Edited or foreign files at required destinations stop init before any script is overwritten. A foreign file at the legacy shim path `scripts/check-pstack.mjs` is left untouched.
- To change a managed script, keep its old hash under `previous`, update `sha256`, and run the manifest test.

### Skill trials

Before merging an edit that changes how agents behave, see [SKILL-TRIALS.md](SKILL-TRIALS.md).

## Thanks and license

[Lauren Tan](https://github.com/cursor/plugins/tree/main/pstack) wrote pstack; [Michael Denyer](https://github.com/michael-denyer/pstack-claude) ported it to Claude Code. Additional skills come from Cursor, Jesse Vincent, Matt Pocock, Addy Osmani, Vercel Labs, Supabase, and shadcn (shadcn/ui).

Original work is MIT (`LICENSE`). Vendored work keeps its own MIT license; see `NOTICE`.
