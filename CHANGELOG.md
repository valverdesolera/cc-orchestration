# Changelog

All notable changes to `cc-orchestration` are documented here. Format roughly follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

For the canonical changes summaries (with full rationale and references to specific CLAUDE.md sections), see `docs/REQUIREMENTS_SPEC.md`. This file is the at-a-glance index.

---

## [3.2.17] — 2026-10-13

### Changed
- **22 specialist agents now pin `model: opus` instead of `model: sonnet`.** Planning and research: `requirements-product-analyst`, `external-documentation-researcher`, `codebase-researcher`, `parallel-research-coordinator`, `implementation-planner`, `architecture-enforcer`, `data-architect`. Implementation and test: `coding-agent`, `test-agent`, `refactor-cleanup-agent`. Review and gates: `code-reviewer`, `documentation-reviewer`, `performance-reviewer`, `pre-push-guardian`. Bug-finding: `backend-bug-finder`, `frontend-bug-finder`. Git, PR and worktree: `git-version-control-agent`, `merge-conflict-resolver`, `pr-creator`, `pr-reviewer`, `worktree-manager`. Environment: `environment-doctor`.
- **The six forked `run-*` skills inherit the change.** `run-backend-bug-finder`, `run-frontend-bug-finder`, `run-pr-review`, `run-pre-push-guardian`, `run-documentation-review` and `run-environment-doctor` fork into the agents above and set no model of their own.

### Why
- **Frontmatter `model:` wins over everything except a per-dispatch argument.** It takes precedence over both main-session inheritance and any configured default subagent model, so every specialist — including the planner, coding agent and reviewers that gate quality — ran on Sonnet even when the main session ran on Opus. Only an explicit per-dispatch `model` argument overrode it, which depended on the orchestrator remembering to pass it.

### Notes
- `comment-policy-checker` intentionally stays on Haiku; it is a pattern-matching gate. `engineering-orchestrator` and `meta-architecture-reviewer` were already Opus. `effort:` levels are unchanged.
- Expect higher per-cycle token cost, most visibly in fan-out steps (`plan-review-cycle`, parallel research). A per-dispatch `model` argument still overrides the frontmatter when a cheaper model is wanted for a specific call.

### Post-update steps
1. `/plugin marketplace update`
2. `/plugin update`
3. **Restart Claude Code**

## [3.2.16] — 2026-07-29

### Fixed
- **`guard-git-and-dangerous-bash.sh` inspected the wrong repository.** All nine git inspections — staged files, author identity, forbidden/temp artifacts, AI attribution, and the outgoing-commit scan — ran in the hook's own working directory, ignoring the repository the inspected command actually targeted. A `cd <other-repo> && git commit` failed with a spurious "no staged files found for commit"; more seriously, whenever it did not block, every one of those checks was validating an unrelated tree, so the guard was giving false assurance for any repo outside the session's project directory. The hook now resolves the target from a leading `cd` or a `git -C` and enters it before inspecting. Resolution fails closed in three cases: a command naming more than one distinct directory (so the check cannot be pointed at a decoy while the real operation goes elsewhere), any use of `--git-dir`/`--work-tree` (which can decouple the inspected tree from the operated one), and a target directory that cannot be entered.
- **`git -C <repo> commit` skipped every commit check.** Both inspection blocks were gated on the literal substrings `"git commit"` and `"git push"`, which `git -C <dir> commit` does not contain — so staged-file, forbidden-artifact, author-identity and AI-attribution checks were all silently bypassed. Both gates now use a form-tolerant pattern. This was pre-existing, but the repo-targeting fix above makes cross-repo commits practical and would have made the bypass far easier to reach.

### Why
- Found while fixing 3.2.15: committing the changelog entry for that release from a session whose project directory was a different repo was refused as "no staged files found", despite three files being staged. Investigating the false positive surfaced the wider correctness problem — the guard had never been checking the right tree in that situation.

### Notes
- Repo resolution is gated to commands the hook actually inspects, so ordinary commands are unaffected: `mkdir -p new && cd new && npm init` and any command merely containing the text `--git-dir` still pass.
- Verified with a 13-case matrix: the previously-broken `cd <repo> && git commit` and `git -C <repo> commit` now inspect correctly and block on staged Markdown; ambiguous multi-directory targets, `--git-dir` redirects and unenterable targets all fail closed; non-git and read-only-git commands (`npm test`, `echo --git-dir`, `git status`) are unaffected.

### Known related issues, not fixed here
- **Only the first line of a command reaches the guard.** `command` is extracted with `sed -n '1p'`, so a `Co-Authored-By: Claude` trailer on a later line of a multi-line `-m` string is invisible to the attribution check. Previously masked by the wrong-repo bug; now reachable and worth a follow-up.
- The Markdown placement guard still blocks edits to this repo's own `CHANGELOG.md`, since it sits at the repo root rather than under `docs/ignored/`.

### Post-update steps
1. `/plugin marketplace update`
2. `/plugin update`
3. **Restart Claude Code**

## [3.2.15] — 2026-07-29

### Fixed
- **`guard-edit-path-policy.sh` blocked every Markdown write outside the project directory.** The final rule requires Markdown to live under `docs/ignored/`, but it matched on `rel_path`, which stays absolute whenever the target sits outside `CLAUDE_PROJECT_DIR`. Those paths fell through to the catch-all `*.md` arm and were refused — making it impossible to write Markdown anywhere outside the repo, including the user's own Claude memory store at `~/.claude/projects/<project>/memory/*.md`. The placement rule is inherently repo-relative, so it is now applied only when the target resolves inside the project. Every other guard (team-visible config, env/secrets, `.module-context.md`, per-agent scoping) remains unconditional.

### Why
- Direct follow-on to the Windows path normalization in 3.2.14. Surfaced when a session tried to persist infrastructure learnings to the maintainer's Claude memory folder and was refused by a repo-hygiene rule that has no jurisdiction outside the repo. Verified with six cases: out-of-project Markdown allowed; in-project stray Markdown still blocked; `docs/ignored/**` still allowed; `secrets/` and `.env` still blocked both inside and outside the project; non-Markdown outside the project unaffected.

### Known related issues, not fixed here
- **`guard-git-and-dangerous-bash.sh` has the same class of bug.** All nine of its git inspections (staged files, author identity, forbidden artifacts, AI attribution, outgoing-commit scan) run in the hook's own working directory, ignoring the repository the inspected command actually targets. A `cd <other-repo> && git commit` therefore fails with a spurious "no staged files found for commit". A fix must resolve the target from a leading `cd` or `git -C` and fail closed when a command names more than one distinct directory, so the target cannot be spoofed by chaining `cd` into a second repo.
- **The Markdown guard blocks edits to this repo's own `CHANGELOG.md`**, which sits at the repo root rather than under `docs/ignored/`. Maintaining the changelog requires `CLAUDE_ALLOW_MARKDOWN_OUTSIDE_IGNORED=1`.

### Post-update steps
1. `/plugin marketplace update`
2. `/plugin update`
3. **Restart Claude Code**

## [3.2.14] — 2026-07-24

### Fixed
- **`new-worktree.sh` wrapper aborted mid-setup on Windows when `rsync` is absent.** The generated wrapper copied `.worktreeinclude` directories with `rsync -a --ignore-existing`, but `rsync` does not ship with Git-for-Windows and the wrapper runs under `set -euo pipefail` — so on Windows it aborted immediately after `git worktree add`, before copying env files or applying `skip-worktree` to `.mcp.json`, leaving a half-configured worktree with no explanation. Now guarded by `command -v rsync`, falling back to `cp -rn "$src/." "$dst/"` (equivalent for this use: recursive, never clobbers existing files), with a warning to stderr if the destination still doesn't exist.
- **New worktrees were never auto-bootstrapped.** The wrapper's final step runs `install_repo_bootstrap.sh` inside the new worktree, but looked for it only at `$script_dir/../install_repo_bootstrap.sh`. The bootstrap actually deploys itself to `$state_dir/install_repo_bootstrap.sh` — the same directory as the wrapper, not the parent — so this step silently no-opped since it was introduced. Now iterates two candidates (`$script_dir/install_repo_bootstrap.sh` first, then the old `../` path for older layouts) and runs the first executable one.

### Why
- Both bugs live inside the `<<'WRAP'` heredoc in `bootstrap/install_repo_bootstrap.sh` that generates `new-worktree.sh`. Confirmed on the maintainer's Windows machine: worktree creation had to be manually completed with a temporary `rsync` shim, and no worktree had ever been auto-bootstrapped.

### Post-update steps
1. `/plugin marketplace update`
2. `/plugin update`
3. **Restart Claude Code**
4. Re-run `install_repo_bootstrap.sh` in each repo to regenerate `new-worktree.sh` — the wrapper is generated, not shipped, so existing worktree scripts won't pick up the fix until the installer runs again.

## [3.2.12] — 2026-05-25

### Added
- **New specialist agent: `environment-doctor`.** Read-only agent that verifies the user's runtime environment — installed plugins, MCP server health, CLI tool versions, and required-vs-optional dependencies — against the canonical `reference/recommended-plugins.json`. Returns a structured `HEALTHY / DEGRADED / BLOCKING_ISSUES` verdict with exact remediation commands. Models the same `architecture-enforcer` pattern but for environment instead of code.
- **New skill: `run-environment-doctor`.** Forked-subagent skill (per `disable-model-invocation: true` + `context: fork`) so users can run `/run-environment-doctor` on demand to trigger a full environment sweep.
- **Orchestrator allowlist + guard-agent-spawn hook allowlist** extended to permit dispatching the new agent (prose list + hook `$allowed` string, kept in sync per the v3.2.7 drift-prevention pattern).
- **Orchestrator default workflow** gains step 16: dispatch `environment-doctor` on demand (when the user reports tooling issues, just ran `/plugin update`, or asks `/cco-doctor`). Not automatic on every workflow.
- **CLAUDE.md section 20.5** points at `environment-doctor` for the full health sweep, complementing the per-agent probe-before-use pattern.

### Why
- The plugin already had `architecture-enforcer` (verifies code architecture) but no read-only verifier for the runtime environment. After the live MCP probe in v3.2.10/3.2.11 surfaced that the maintainer's own installed plugin was multiple versions behind, it was clear the workflow needed a structured way to catch this class of drift proactively.

### Agent count
- 23 —> 24 specialists. Meta-architecture-reviewer threshold (re-baselined to 25 in v3.2.8) is still not exceeded.

### Post-update steps
1. `/plugin marketplace update`
2. `/plugin update`
3. **Restart Claude Code**
4. Verify: dispatch `/run-environment-doctor` (or ask the orchestrator to check the environment).

## [3.2.11] — 2026-05-25

### Fixed
- **Searching agents defaulted to `Grep`/`Read` instead of specialist code-intelligence MCPs.** Empirical probes (codebase-researcher asked "find all callers of `block`"; code-reviewer asked to cross-reference agent names) confirmed both agents used `Grep` + `Read` and `Glob` + `Read` respectively — neither reached for `serena`, `tree-sitter`, `srclight`, `codeql`, `codanna`, or `codegraphcontext` despite CLAUDE.md §4 routing them there. Root cause: §4 lives in shared CLAUDE.md context but the 7 searching agents' OWN prompts had zero mention of any specialist code-intel MCP, so they reached for the tools their prompt listed (Read/Grep/Glob).
- Added a `## Code-intelligence tool ladder (per CLAUDE.md §4)` section to each of: `codebase-researcher`, `code-reviewer`, `backend-bug-finder`, `frontend-bug-finder`, `performance-reviewer`, `pr-reviewer`, `architecture-enforcer`. The ladder maps each task type (symbol refs, call graphs, AST queries, static analysis, deep-index search, function discovery) to the canonical MCP and explicitly states Grep/Read/Glob are appropriate only for exact-text / known-file / MCP-degraded cases.
- Added a `## Tools Used (REQUIRED in output)` section to each of those 7 agents so the orchestrator can audit tool selection post-dispatch and catch grep-default regressions in future.
- CLAUDE.md §4 closing paragraph now explicitly names this as a failure mode and points at the per-agent tool ladder.

### Post-update steps
1. `/plugin marketplace update`
2. `/plugin update`
3. **Restart Claude Code**

## [3.2.10] — 2026-05-25

### Added
- **`google-developer-knowledge` MCP routing in §3.** The `google-developer-knowledge` MCP (HTTP, registered at `https://developerknowledge.googleapis.com/mcp`) was already connected on at least one of the maintainer's machines and served real content for Google Cloud, Firebase, Android, Chrome, Go, Gemini, TensorFlow, and web.dev — but CLAUDE.md §3 routed those topics to the generic "Google Cloud / AWS / other vendors" row, which fell through to context7 / WebSearch. Added a dedicated row that routes Google ecosystem topics to `google-developer-knowledge` FIRST. The generic vendor row now lists only `AWS / Stripe / Twilio / other vendors without a dedicated plugin yet` to avoid stale guidance. Mirrored the change in:
  - `plugins/claude-code-orchestration/CLAUDE.md` §3 routing table + the explanatory paragraph at lines 61-64.
  - `plugins/claude-code-orchestration/skills/official-docs-first/SKILL.md` routing table.
  - `plugins/claude-code-orchestration/reference/recommended-plugins.json` `additional_mcps_no_plugin_yet` array (and bootstrap copy).
  - `docs/REQUIREMENTS_SPEC.md` routing summary + dependency list.
  Surfaced by the live MCP health check (the MCP was healthy and serving content but no agent routing existed for it).

### Post-update steps
1. `/plugin marketplace update`
2. `/plugin update`
3. **Restart Claude Code**

## [3.2.9] — 2026-05-25

### Fixed
- **`hooks/post-edit-policy-check.sh` self-flag bug.** The hook scans edited files for forbidden patterns (Claude/AI attribution, ticket IDs, plan references, etc.) but did not exempt the plugin's own hook scripts — which intentionally embed those literals as `grep` regex needles. Editing any of the 4 affected hooks (`post-edit-policy-check`, `guard-git-and-dangerous-bash`, `guard-mcp-mutations`, `guard-edit-path-policy`) caused the hook to fire on its own body and emit a noisy PostToolUse warning. Fixed by exempting `*/hooks/*.sh` after normalizing Windows backslashes to forward slashes via `tr` (parameter-expansion `${var//\//}` doesn't handle literal backslashes correctly in bash). Surfaced by the live workflow health-check `code-reviewer` dispatch.

### Post-update steps
1. `/plugin marketplace update`
2. `/plugin update`
3. **Restart Claude Code**

## [3.2.8] — 2026-05-25

### Changed
- **`meta-architecture-reviewer.md` §7(b) thresholds re-baselined.** Previous thresholds (agents > 18, skills > 14) were calibrated against v2's smaller agent surface and were firing OVERLOADED on the legitimate v3.x growth: 23 specialists + 18 skills. New thresholds: agents > 25, skills > 20. Both the inspection rule and the output-format template are updated. A note in the rule itself reminds future maintainers to re-baseline again when the orchestrator approaches the new bounds.

### Verified clean (no edit needed)
- **`docs/INSTALL.md` recommended-plugin table** — audited per the meta-reviewer §10 spot-check recommendation. The inline table at L110-125 matches `reference/recommended-plugins.json` exactly (15 plugins, same order). L127 correctly defers fallback-behavior details to the canonical JSON. No drift.

### Post-update steps
1. `/plugin marketplace update`
2. `/plugin update`
3. **Restart Claude Code**

## [3.2.7] — 2026-05-25

### Fixed
- **`hooks/guard-agent-spawn.sh` allowlist drift (LATENT CRITICAL).** The hook's `allowed=` shell variable was missing the 5 agents added in v2 (`architecture-enforcer`, `data-architect`, `comment-policy-checker`, `parallel-research-coordinator`, `meta-architecture-reviewer`) — same regression class as the v3.2.6 `tools: Agent(...)` bug, just at the hook layer. The hook was effectively inert in 3.2.6 because the caller-detection logic only triggers when `agent_type` is populated in the tool input (which it currently isn't), but the drift was a timebomb: if Claude Code starts populating that field, dispatch of those 5 agents would silently fail. Fixed by extending both the `allowed=` list and the `case "$caller_base"` block that blocks specialists from nested-dispatching. Also added a drift-warning comment pinning the list to `engineering-orchestrator.md`'s prose. Surfaced by the v3.2.6 meta-architecture-reviewer audit (its first run after shipping the new §13/§14 rules).
- **Forbidden-pattern regex drift across the 5 enforcement layers.**
  - `post-edit-policy-check.sh` matched ANY `Co-authored-by:` line (over-broad — flagged legitimate human co-authoring in vendored files). Narrowed to `Co-authored-by:.*(claude|anthropic|gpt|copilot)` to match the bootstrap commit-msg and `comment-policy-checker` agent regex. Also broadened `generated with AI` to `generated with (AI|claude|gpt)`.
  - bootstrap pre-push hook's AI-attribution regex was `(co-authored-by:.*(claude|anthropic)|generated with claude|...)` — narrower than the commit-msg hook's `(co-authored-by:.*(claude|anthropic|gpt|copilot)|generated with (claude|ai|gpt)|...)`. Broadened pre-push to match. The 5 layers now have consistent AI-attribution coverage.
  - Added an explanatory comment to bootstrap's commit-msg hook explaining why ticket-ID patterns are INTENTIONALLY not blocked in commit messages (CLAUDE.md §14 explicitly allows `Refs: ABC-123` trailers) while they ARE blocked in code comments. Prevents future "consistency fixes" from accidentally breaking the intentional asymmetry.

### Changed
- **`agents/architecture-enforcer.md`** — added inline fallback note for when `feature-dev@claude-plugins-official` is not installed (report `DRIFT_REQUIRES_HUMAN_REVIEW` and defer greenfield design to human input). Closes the §11 graceful-degradation gap surfaced by the meta-architecture-reviewer.
- **`agents/data-architect.md`** — added inline fallback note for when neither `context7@claude-plugins-official` nor `microsoft-docs@claude-plugins-official` is installed (use WebSearch with `site:` filters, label as degraded). Closes the same §11 gap.
- **`skills/root-cause-convergence/SKILL.md`** — added explicit "Iteration limits" section: max 3 finder dispatch cycles before mandatory human escalation. Brings this skill in line with the loop-bounds discipline already documented for the implementation feedback loop (§5) and the plan/parallel-research cycles (§9, §4).

### Known limitations and future work (carried over)
- Eleven SKILL.md files are ≤16 body lines (most are 4-line checklists referenced by one bug-finder agent each). Candidates for inlining into the parent agents. Deferred to a separate refactor release because consolidation needs care to preserve the documented per-bug-class output structures.
- `CLAUDE.md` is 393 lines (threshold 200). Move §3/§4/§10/§11/§20/§20.5 reference tables to `reference/*.md`. Significant edit; deferred to its own release.
- Orchestrator's "Allowed specialist agents:" prose list is 23 (threshold 18) and its `skills:` block is 18 (threshold 14). Both overloaded per the meta-architecture-reviewer thresholds; the threshold may need re-baselining for v3.x.

### Post-update steps
1. `/plugin marketplace update`
2. `/plugin update`
3. **Restart Claude Code**

## [3.2.6] — 2026-05-25

### Fixed
- **Orchestrator dispatch was completely broken in Claude Code 2.1.150** due to `engineering-orchestrator.md`'s `tools: Agent(name1, name2, ...)` allowlist using bare agent names. Plugin agents register under scoped identifiers (`claude-code-orchestration:codebase-researcher`), and the parenthetical allowlist's bare names did not resolve against those scoped names — the allowlist filtered the dispatch set to empty, blocking every `Agent` tool call from the orchestrator including the built-in `general-purpose`. Fix: drop the parenthetical, declare `tools: Agent, Read, Grep, Glob, Bash, PowerShell, Skill` (matches every Anthropic plugin agent's pattern). Anthropic's own official plugins (`feature-dev` 3 agents, `pr-review-toolkit` 6 agents) never use the `Agent(...)` allowlist form — they declare bare tool names only.

  **Behavior change you should know about:** the previous tool-level enforcement of "the orchestrator can only spawn these 23 specialists" is now prose-only — enforced by the "Allowed specialist agents:" line in the orchestrator's system prompt + the `meta-architecture-reviewer` audit. If you need hard tool-level enforcement, add `permissions.deny: ["Agent(forbidden-agent-name)"]` rules to your user-scope `~/.claude/settings.json` per Anthropic's "Disable specific subagents" documentation. Plugin-shipped agents cannot ship hooks (per the plugins-reference docs), so hook-based enforcement must live at user scope, not in this plugin.

  **You must restart Claude Code for this fix to take effect.** Plugin agent definitions are read at session start.

- **Documented the underlying platform constraint** that motivated the fix: per Anthropic's official sub-agents documentation, "**subagents cannot spawn other subagents**" (stated three times in three different sections). Only the main-thread agent (the orchestrator, by default) can invoke the `Agent` tool. This rule was previously implicit in the plugin's design but not stated — leading several agent descriptions and CLAUDE.md sections to imply nested dispatch was possible. New CLAUDE.md §25 makes the constraint explicit and cross-links from §4 (parallel research), §9 (plan review cycle), and other workflows that fan out.

### Changed
- **`parallel-research-coordinator.md`** — description rewritten to "read-only planner/synthesizer." Frontmatter `disallowedTools` now includes `Agent` (was `Edit, Write, NotebookEdit`). Body preamble explicitly states "you cannot dispatch — the orchestrator does." The agent's algorithm was already correct (its Round 2 algorithm step already said "The orchestrator spawns N codebase-researcher subagents"); only the surrounding language needed clarifying.
- **`engineering-orchestrator.md`** — workflow step 3 (parallel research) reworded to make explicit that the orchestrator runs the cycle and dispatches the `codebase-researcher` subagents directly. `parallel-research-coordinator` is invoked as a planning/synthesis input, not as a dispatch handoff. The "Allowed specialist agents:" prose list now includes all 23 specialists (previously had 18; the 5 added in v2 — `architecture-enforcer`, `data-architect`, `comment-policy-checker`, `parallel-research-coordinator`, `meta-architecture-reviewer` — were missing from the prose copy even though the tool-level allowlist had them).
- **`parallel-codebase-research-cycle/SKILL.md`** and **`plan-review-cycle/SKILL.md`** — description fields and round-by-round text reworded to make "the orchestrator spawns/dispatches" subject explicit. Previously the skills used passive voice ("Spawn three independent reviewer subagents") that read as if the skill or coordinator did the spawning. Skills run in the calling thread's context — when invoked from a subagent the dispatch instructions silently no-op, so the explicit subject matters.
- **`CLAUDE.md`** — §4 (parallel research paragraph and code-exploration table footer) and §9 (plan review cycle) reworded to attribute dispatching to the orchestrator. New §25 documents the platform constraint with citations, cross-references, and footguns (user/project agent shadowing of plugin scope).
- **`meta-architecture-reviewer.md`** — §7 audit rewritten: (a) flag any agent with `tools: Agent(...)` parenthetical form as the bad-pattern smell that caused this bug; (b) count the orchestrator's PROSE "Allowed specialist agents:" list instead of the (now non-existent) tool-level allowlist. New §13 audit: nested-dispatch claims grep across non-orchestrator agents (catches future regressions where a contributor writes "this agent will dispatch X" in a subagent body). New §14 audit: plugin-agent frontmatter field whitelist per the official plugins-reference (`hooks`, `mcpServers`, `permissionMode` are silently ignored when set on plugin-shipped agents).
- **`docs/REQUIREMENTS_SPEC.md`** — A23 (parallel-research-coordinator description), AC-6.13 (acceptance criterion), and OQ10 (open question — RESOLVED in this release) updated to reflect the corrected design. OQ10 in particular predicted the problem (overlapping subagent names) but the actual issue turned out to be more fundamental: bare names in the allowlist did not resolve at all, regardless of overlap.
- **Version sync**: `plugin.json` was at 3.2.5 (matched `marketplace.json`). Both bump to 3.2.6 together. The installed cache may still show 3.2.3 for users who haven't run `/plugin update` since 3.2.4 — they'll need both `/plugin marketplace update` AND `/plugin update` to reach 3.2.6.

### Second-pass review (same release)
After the dispatch fix landed, an audit of the modified files found additional issues, all fixed in this same release:

- **Stale CLAUDE.md section cross-references** — `agents/data-architect.md` cited "database safety in §8" (§8 is Greenfield vs. brownfield; correct is §19). `agents/comment-policy-checker.md` cited "Change discipline §5" (§5 is the feedback loop; correct is §13). Both fixed.
- **`agents/pr-creator.md` workflow numbering** — two consecutive steps numbered "6" (the renumber from `6, 6, 7, 8, 9` to `6, 7, 8, 9, 10` was applied).
- **Passive-voice dispatch wording in shared skills** — `skills/implementation-feedback-loop/SKILL.md`, `skills/root-cause-convergence/SKILL.md`, `skills/plan-review-cycle/SKILL.md` line 67, `CLAUDE.md` §5 step list, and `agents/parallel-research-coordinator.md` rounds 3/5 all had wording that implied a non-orchestrator agent dispatches the next step. All reworded so the orchestrator is the explicit dispatcher, consistent with §25.
- **CLAUDE.md §25 reinforced with verified primary-source citations** — added the exact quote "A fork cannot spawn further forks" from the official sub-agents docs, plus the documented behavior of `disable-model-invocation: true` ("prevents the skill from being preloaded into subagents") which makes the plugin's 5 `run-*` skills safe by construction.
- **`agents/meta-architecture-reviewer.md` §14 extended** — formerly audited only agent frontmatter against the 11-field whitelist. Now also audits skill frontmatter against the documented 15-field whitelist (`name`, `description`, `when_to_use`, `argument-hint`, `arguments`, `disable-model-invocation`, `user-invocable`, `allowed-tools`, `model`, `effort`, `context`, `agent`, `hooks`, `paths`, `shell`) per <https://code.claude.com/docs/en/skills>. Canonical reference written to `docs/ignored/AnthropicClaudeCodeSkillsDocumentation.md` (gitignored).
- **CHANGELOG self-fact-check** — original 3.2.6 entry cited "line 24" of `parallel-research-coordinator.md`; after the `disallowedTools: Agent` edit shifted lines, the quoted text is no longer at line 24. Replaced with a line-number-free reference ("its Round 2 algorithm step") to prevent future drift.

### Verification
The investigation supporting this release is recorded at `docs/ignored/workbooks/subagent-dispatch-platform-constraint/Investigation.md` (~530 lines). It cites every claim against primary sources (Anthropic docs URLs + file paths + line numbers), logs the open questions that remain (scoped-name allowlist behavior, plugin-scope `settings.json` `agent` field documentation gap, hooks/ audit), and provides a reviewer checklist. The investigation was performed by a single sequential session — the very bug under investigation blocked parallel subagent verification — so the workbook structure prioritizes independent re-verifiability of every finding.

### Post-update steps
1. `/plugin marketplace update`
2. `/plugin update`
3. **Restart Claude Code** (plugin agent files are read at session start)
4. Verify dispatch works: `@agent-claude-code-orchestration:codebase-researcher` in the typeahead, or ask the orchestrator to run a codebase-researcher on a small task

### Known limitations and future work
- Whether `tools: Agent(claude-code-orchestration:name1, ...)` (scoped names inside the parenthetical) would have worked is unverified — no Anthropic docs example uses this form, no Anthropic plugin uses it. If hard enforcement returns as a need, this is the first thing to test.
- The plugin relies on Claude Code honoring the `agent` key from a plugin-scope `settings.json` to auto-activate `engineering-orchestrator` as the main thread. This is observed working but not explicitly documented by Anthropic. Fallback if it ever breaks: `claude --agent engineering-orchestrator`.
- A separate audit pass over the `implementation-feedback-loop`, `root-cause-convergence`, and `documentation-refresh` skill bodies is recommended to ensure they also explicitly attribute dispatching to the orchestrator. Not blocking; tracked as Rec 4 in the investigation workbook.

---

## [3.2.5] — 2026-05-24

### Added
- **Bootstrap now adds `.srclight/` to the repo's `.git/info/exclude` automatically.** Completes the v3.2.4 fix: srclight's index/embeddings directory is now ignored locally in every bootstrapped repo, with no manual `git update-index` or hand-editing required. Matches the treatment of every other plugin-private pattern (`docs/ignored/`, `CLAUDE.md`, `CLAUDE.local.md`, `.worktreeinclude`, `.claude-personal/`, archive globs). Existing bootstrapped repos pick up the new pattern on the next `install_repo_bootstrap.sh` run.

---

## [3.2.4] — 2026-05-24

### Fixed
- **Bootstrap `post-commit` / `post-checkout` hooks: srclight no longer dirties the repo's tracked `.gitignore`.** srclight's `index` command unconditionally appends `.srclight/` to `<repo>/.gitignore` (see `srclight/cli.py::_ensure_gitignore`). The hooks now snapshot `.gitignore` before invoking srclight and restore it byte-for-byte after, so the repo's tracked `.gitignore` is never modified. Keep `.srclight/` in `.git/info/exclude` (local-only) instead. Aligns with `gitignore-local-hygiene` skill guidance ("Never add a pattern that the team would also want excluded — that belongs in `.gitignore`. `.git/info/exclude` is for personal-only patterns.") and with how the bootstrap already handles every other plugin-private pattern.
- **Bootstrap `post-commit` / `post-checkout` hooks: removed bogus `--incremental` flag from `srclight index` invocation.** srclight 0.8.1 has no `--incremental` flag (`srclight index` accepts only `--db` and `--embed`). The flag caused srclight to exit with "No such option" every commit/checkout, silently swallowed by `2>/dev/null || true`. Net effect was that the hooks ran but srclight never actually indexed.

---

## [3.2.3] — 2026-05-24

### Fixed
- **README.md and INSTALL.md** described `/cco-update` as a "one-step shortcut"; it was reframed to verifier-only in 3.2.2 but the user-facing docs were never updated. Now both correctly describe `/cco-update` as a verifier and tell the user to run `/plugin marketplace update` + `/plugin update` themselves.
- **INSTALL.md §9** told the user "To pull updates later: `/cco-update`." — misleading for the same reason. Replaced with the actual two-step flow plus a pointer to §5 for the fallback re-install sequence.
- **plugins/.../reference/README.md** referenced `INSTALL.md §3.1` which no longer exists after the v3.2.1 INSTALL.md rewrite. Updated to point at §4 ("Recommended companion plugins"). Also corrected `_recommendedPlugins` → `_recommendedPluginsSource` to match `plugin.json`.

### Added
- **`LICENSE`** at repo root (MIT, matching the license declared in `plugin.json`). Closes the legal ambiguity gap of having a public repo with no license file.
- **`CHANGELOG.md`** at repo root (this file). Consolidates version history that was previously only buried in `REQUIREMENTS_SPEC.md`.

---

## [3.2.2] — 2026-05-24

### Changed
- **`/cco-update` reframed as verifier-only**. Discovered after shipping v3.2.1 that Claude cannot programmatically invoke Claude Code's built-in slash-commands (`/plugin marketplace update`, `/plugin update`) from inside a custom slash-command. The command now honestly describes what it does: read the installed plugin version, the local marketplace HEAD, and the GitHub remote; produce a comparison table; and tell the user the exact commands to run if out of date. No more pretending to be a one-step shortcut.
- **CI: `actions/checkout` bumped v4 → v5** in `.github/workflows/auto-tag.yml`. Silences the Node 20 deprecation warning. No functional change.

### Added
- **`.gitignore`: `.claude/`** — local Claude Code session state that appears when this repo is opened in Claude Code. Distinct from the plugin's `.claude-plugin/` (which is and should remain committed).

---

## [3.2.1] — 2026-05-24

### Changed
- **Bootstrap** — Cross-platform Python 3 detection. The script now tries `python3` first, falls back to `python` (verifying it's Python 3.x), and on Windows Git Bash auto-creates a `python3.exe` shim alongside `python.exe` when only `python` is available. Fails fast with a platform-specific install command if no Python 3 is found.
- **Bootstrap** — `<github-owner>` placeholder replaced with `valverdesolera` in `--print-plugins` output and the "Next steps" message, now that the repo is public.
- **Bootstrap** — Final-message tip pointing users at the new `/cco-update` slash-command for easier updates.
- **Repo went public.** Eliminated the entire auth flow (SSH keys, PATs, collaborator invites) for cloning, installing, and updating across machines.
- **README.md rewritten** as a 30-second-install landing page with current layout (no more outdated `marketplace/` path; reflects restructured root-level `.claude-plugin/`).
- **INSTALL.md rewritten** around the simple case first, with per-OS notes (macOS / Linux / Windows-Git-Bash) and a focused troubleshooting section.

### Added
- **`/cco-update` custom slash-command** — initially shipped as a "one-step shortcut" that wraps `/plugin marketplace update` and `/plugin update`. (See 3.2.2 for the honest reframing — it turned out Claude cannot invoke built-in slash-commands from a custom one.)
- **CI: GitHub Actions auto-tag workflow** (`.github/workflows/auto-tag.yml`) watches `plugin.json` and `marketplace.json` on push to main; verifies both versions agree; auto-creates and pushes the matching `vX.Y.Z` tag. Idempotent. Eliminates manual `git tag` + `git push` step.

---

## [3.2.0] — 2026-05-24

### Changed (CLAUDE.md parity pass against the user's external global engineering rules)
- **§3** — Added verification-status discipline: unverified external behavior must be labeled UNVERIFIED in pre- and post-implementation responses; not hidden, not a hard stop.
- **§4** — Added "prefer reusing existing utilities and abstractions" as an explicit positive directive in codebase research.
- **§5 step 8** — Lint and type-check are now first-class loop gates alongside tests; the agent reports which gates ran and which were not configured.
- **§11** — Post-implementation response now requires: "Summary of Documentation Changes" (rationale, not just file list), "Tests / Lint / Type-Check Results" (replaces the generic "Validation Run"), "Rule Compliance Self-Check", and explicit inclusion of UNVERIFIED claims in Remaining Risks.
- **§13** — Added "prefer the simplest solution that matches confirmed requirements and current architecture" as a positive directive; complexity must be justified by a confirmed requirement.
- **§15** — Expanded "Canonical per-dependency documentation" subsection: `<CanonicalName>Documentation.md` naming, one-file-per-dependency, check-before-create, required-contents schema, on-change and on-removal rules. Pulled out of the `documentation-refresh` skill into the narrative authority so every agent sees it on every session.

---

## [3.1.0] — 2026-05-23

### Added
- **Bootstrap `clean_stale_personal_config()` function**. Reads `~/.claude.json`, backs it up to `~/.claude.json.backup-pre-cc-orchestration` (one-time, never overwritten), and removes the known-stale `microsoftLearn` MCP entry that duplicates `microsoft-docs@claude-plugins-official`. Generalizable — add new stale entry names to the `STALE_MCP_ENTRIES` array as duplicates surface.
- **Meta-architecture-reviewer agent** — read-only agent that audits the plugin itself for overlap, drift, and unclear handoffs.

### Changed
- **Repo restructured for GitHub-direct install.** `.claude-plugin/marketplace.json` moved to root; `plugins/claude-code-orchestration/...` underneath; `bootstrap/` and `docs/` are root-level siblings. Enables `/plugin marketplace add <owner>/<repo>` without any `--source` indirection.

---

## [3.0.0] — 2026-05-23

### Added
- **Single source of truth for the 15-plugin list** — `reference/recommended-plugins.json`. CLAUDE.md §21, INSTALL.md, `bootstrap/install_repo_bootstrap.sh --print-plugins`, and `plugin.json` `_recommendedPluginsSource` all reference it. Eliminates the 4-way drift in v2.
- **Graceful degradation** — each agent now documents what it falls back to when an official plugin isn't installed (`fallback_when_missing` field in the reference JSON).
- **Hard gates for plan finalization** — `implementation-planner` requires `Limitations.md` (3+ entries) and `EdgeCases.md` (1+ per stage, human-confirmed) plus a `plan-review-cycle` round plus a `Parallelization-Decision` plus mode declaration plus no-drift confirmation plus a not-over-engineered check before producing `Plan-Final.md`.
- **Pre-implementation response template** (CLAUDE.md §10) now includes Edge Cases and Limitations sections; orchestrator waits for explicit confirmation of Assumptions + Edge Cases + Parallelization.
- **Postman MCP section** (CLAUDE.md §20.6) — explicit install/use guidance for MCPs without an official plugin yet.
- **Workbook path decision** (CLAUDE.md §20.7) — documented why this plugin uses `docs/ignored/workbooks/<slug>/` over the original `docs/temp/<team>/` path.

### Changed
- **Consolidated review pipeline** to ONE policy reviewer + ONE bug-finder pass per loop iteration (CLAUDE.md §5). No more 5-reviewer pile-up. Loop bounded by 5 review-fix iterations and 3 validation-fix iterations with escalation.

---

## [2.x] and earlier

See `docs/REQUIREMENTS_SPEC.md` §v2 supplement (and prior version notes inside the spec) for the v2 architecture: the introduction of `architecture-enforcer`, `data-architect`, `comment-policy-checker`, `parallel-research-coordinator`; the `greenfield-vs-brownfield`, `plan-review-cycle`, `parallel-codebase-research-cycle`, `parallelization-decision`, `pr-merge-conflict-wait`, `assumption-validation-tests`, `official-docs-first`, `gitignore-local-hygiene` skills; the new SG10–SG16 guardrails; the plan-folder-organization convention; and the local git hygiene story.

---

## Versioning policy

- **MAJOR** — breaking changes to the engineering ruleset, agent contracts, or repo structure.
- **MINOR** — additive: new agents, new skills, new rules, new commands.
- **PATCH** — bug fixes, doc corrections, dependency bumps, no behavior change for end users.

Version is declared in three places and kept in sync by CI:
- `plugins/claude-code-orchestration/.claude-plugin/plugin.json` → `version`
- `.claude-plugin/marketplace.json` → `metadata.version` and `plugins[0].version`
- `docs/REQUIREMENTS_SPEC.md` → version header

When a version-bump commit lands on `main`, `.github/workflows/auto-tag.yml` automatically creates and pushes the matching `vX.Y.Z` tag.
