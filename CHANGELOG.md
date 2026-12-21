# Changelog

All notable changes to the Claude Workflow Plugin will be documented in this file.

## [1.3.1] - 2026-08-25

Version checks could not read a private repository, so every command that reported a remote
version reported nothing at all.

### Fixed
- Remote version lookups query `gh api` first and fall back to `curl` only when `gh` is absent.
  `raw.githubusercontent.com` returns 404 for a private repo, so the five commands that fetched
  through bare `curl` — `setup`, `update`, `check-update`, `variants`, and the plugin-version
  half of `status` — printed an empty version against any private install. `gh api` authenticates.
- The fallback is guarded by an emptiness test rather than `||`. Written as
  `gh api ... | base64 -d || curl ...`, the fallback can never run: `base64` exits 0 on the empty
  input a failed `gh` leaves behind, so the command substitution yields "" and reports success.
  `status`'s workflow-system lookup shipped in that shape since 2.2.x and had the same dead branch.
- `curl -f`, so an HTTP error is an empty result rather than the literal body `404: Not Found`
  being parsed as a version string.

## [1.3.0] - 2026-08-20

Variants have two shapes. The `claude-workflow` **repository** keeps each variant as
`variants/<name>/`, because that is the unit a pull request reviews and versions. Your **project**
gets the merged flat result - `.claude/{agents,commands,tasks}` and `.github/workflows/` - because
that is the only layout Claude Code loads from. A project never mirrors the repository shape.

### Fixed
- **No variant folder in your project.** Creating a custom variant during `/claude-workflow:setup`
  could write a repo-shaped tree into the project at `.claude/variants/<name>/` instead of
  installing its agents, commands, and tasks into the flat directories. Claude Code does not load
  components from nested folders, so those custom agents and commands were installed but never
  usable. Every variant component is now installed flat, by basename.
- **Setup and update never delete a file you may have authored.** A legacy `.claude/variants/`
  folder is merged into the flat directories with `cp -n` (so nothing newer is ever overwritten) and
  then **left in place**, with instructions for removing it yourself. An earlier draft of this
  release deleted that folder, which could have destroyed a half-authored variant.
  (Scope, stated precisely: `/claude-workflow:update` Step 7b does still remove base components that
  the active variant supersedes — that is deliberate, long-standing behaviour, listed under
  "Preserving Customizations" in the update command. What is new is that nothing removes a *variant*
  folder, a nested component folder, or any file the tool did not itself install.)
- **The repair runs before the copy steps.** Merging after copying would overwrite freshly-updated
  components with stale nested copies - a silent downgrade reported as a successful update.
- **A variant's `templates/*.yaml` no longer becomes a GitHub Actions workflow.** The YAML merge is
  scoped to `github-workflows/`.
- **Verification checks the variant's own files.** The old check counted all `.md` files, which the
  base layer alone makes non-zero - so an install where *zero variant components landed* looked
  healthy. Setup now verifies the manifest's `"layer": "variant"` entries by name.
- **Layout checks no longer report failure when the layout is fine.** `find` on a missing directory
  exits non-zero, and a glob that matches nothing makes `ls` exit 2 - both are normal states. Each
  check is now guarded.
- **Custom-variant install can no longer silently no-op.** `VARIANT_SRC` is assigned in the same
  block that uses it (shell state does not persist between commands) and the step fails loudly if
  the directory is missing.

### Added
- **`.claude/workflow-manifest.json`** - your project's record of what was installed: `baseVersion`,
  the variant's identity and origin (`repo` or `custom`), `baseExclusions`, and every file in the
  four component directories (`.claude/{agents,commands,tasks}`, `.github/workflows`) tagged
  `"layer": "base"`, `"layer": "variant"`, or `"layer": "local"` (a file that was already there and
  that neither layer installed — your own). This is what distinguishes your handful of variant files
  from the ~60 base files beside them. It tracks component provenance, not every written file:
  `CLAUDE.md`, `settings.json`, `docs/`, and `knowledge/` are not listed.
- **Explicit layout rules (Step 6-0)** and a **merge-before-copy legacy repair (Step 6-1)**.
- **Layout and manifest reporting in `/claude-workflow:status`** - `Layout: OK Flat` or `Nested`,
  the variant's origin, and the variant-owned component list.
- **Variant sweep on install** - components are installed from the manifest *and* a directory sweep,
  so a custom variant whose manifest arrays are still empty gets its files installed anyway.
- **Basename collision reporting** instead of silently keeping whichever file sorts last, for two
  variant sources that would land on the same flat filename. Both installer scripts keep the
  first-sorted file and report the other, so they agree on the winner.

### Changed
- **Base agents are no longer excluded when a variant is installed.** `code-writer` in particular
  stays: it is a base agent, the variant specialists reference it as a collaborator for generic
  work, and two base components that are *not* excluded (`GenerateTests`, the `context-loader` task)
  reference it by name — so removing it left dangling references. What makes a specialist get used
  is **routing**: each variant's `ImplementFeature`/`FixBug`/`RefactorCode` carries an Agent Routing
  table that prefers the specialists for work in the variant's domain and falls back to
  `code-writer` for generic code. Exclusions now apply only to same-named overlays (commands and
  tasks the variant replaces), which is the case where the base copy would otherwise overwrite the
  variant's version. This also makes the plugin and script install paths agree on the installed
  agent set.
- **A custom variant has no folder anywhere.** Its components are authored directly into the flat
  directories and tagged `variant` in the manifest. `/SubmitVariant` reads the manifest, builds a
  temporary `variants/<name>/` folder in repo shape, opens the PR, and deletes the temporary folder.
  Nothing repo-shaped persists on your machine between submissions.
- Setup's generated custom-variant manifest no longer references `base/schema/manifest.schema.json`
  (schemas are not installed into projects as of 1.2.2).
- The setup agent (`workflow-setup`) documents the two shapes and never proposes deleting user
  content.

### Compatibility
**Installation** works against any Workflow System version the setup command clones: the plugin
reads only `base/{commands,agents,tasks,github-workflows,templates,VERSION}` and
`variants/*/manifest.json`, writes the manifest itself, and invokes no Python.

The **round trip** is a different matter. `/SubmitVariant` is content the plugin installs *from the
clone*, and the manifest-driven version of it ships in Workflow System 2.4.0. Against an older
clone you get the older `/SubmitVariant`, which expects a variant directory to exist in the project
— so pair this release with 2.4.0 if you intend to contribute a variant back.

### Requirements unchanged
Still `git` + `curl` + Claude Code. The plugin is prompt-driven and requires no Python.

## [1.2.2] - 2026-06-29

### Changed
- **Workflow no longer ships JSON-schema files**: Reverted the `base/schema/*` install added in 1.2.1. The planning workflow does not depend on external JSON-schema files — the only state file that referenced one (`session-state.json`) now has its structure documented inline in the `session-management` task, and the unused `prd-state`/`cycle-state` schemas were removed upstream. Setup no longer creates a `.claude/schema/` directory.

## [1.2.1] - 2026-06-29

### Fixed
- **Base JSON schemas now installed**: Setup's base layer install (Step 6b) now copies `base/schema/*` to `.claude/schema/`, alongside GitHub workflows (no exclusion). Previously the schemas were never installed, leaving variant `manifest.json` `$schema` references dangling in the target project.

## [1.2.0] - 2026-02-26

### Added
- **Variant-aware base component filtering**: When installing a variant, the plugin now excludes base components that are replaced by the variant's specialized versions. This ensures Claude uses variant-specific agents (e.g., `react-component-writer`, `nextjs-specialist`) instead of the generic base `code-writer` agent.
- **`baseExclusions` manifest support**: Variant manifests can now include a `baseExclusions` field to explicitly declare which base agents, commands, and tasks should be skipped during installation.
- **Smart exclusion defaults**: Even without explicit `baseExclusions`, the plugin automatically detects overlap — if a variant provides coding agents, the base `code-writer` is excluded; if variant commands/tasks match base names, base versions are excluded.
- **Installation metadata**: Setup now records exclusion information in `.claude/settings.json` under `installation.baseExclusions` so updates respect the same filtering.
- **Agent routing section in CLAUDE.md**: Variant installations now include an "Agent Routing" section in CLAUDE.md that documents which variant agents to use for coding tasks.
- **Legacy installation detection**: Status command detects pre-1.2.0 installations with both base and variant agents, and recommends running update to apply variant-aware filtering.

### Changed
- **Setup Step 6 redesigned**: Now performs variant-aware filtering before copying base components, preventing generic agents from shadowing specialized variant agents.
- **Update command**: Now respects base exclusions during updates, preventing re-introduction of excluded base components. Also retroactively applies exclusions for pre-1.2.0 installations.
- **Status report**: Now shows "Agent Routing" status (variant-aware vs legacy) and lists which base components were excluded.
- **Variants display**: Now shows which base components each variant replaces, not just what it adds.

### Fixed
- **Variant agents underutilized**: Previously, base commands (`ImplementFeature`, `FixBug`, `RefactorCode`) and tasks (`feature-workflow`, `bug-workflow`) hardcoded routing to the base `code-writer` agent. When a variant was installed, Claude would follow these references and use the generic agent instead of the variant's specialized agents. The new filtering removes these base components when a variant provides replacements.

### How to Update
Existing users should update the plugin:

```
/plugin update claude-workflow@test-internal-workflows
```

After updating the plugin, run `/claude-workflow:update` in each project to apply variant-aware filtering to existing installations. This will remove superseded base components and record the exclusions.

## [1.1.0] - 2026-02-04 (Workflow System 2.0.0 compatibility)

### Workflow System Update
- **Compatible with Workflow System 2.0.0**: Running `/claude-workflow:setup` or `/claude-workflow:update` now installs the v2.0.0 base layer which includes the full PRD-to-Cycle planning workflow
- **New base layer content**: 23 commands (was 15), 10 agents (was 6), 18 tasks (was 12), 5 schemas (was 3)
- **New planning commands**: PRDIntake, PRDValidate, PRDEnrich, PRDFeasibility, PRDSequence, Breakdown, CyclePlan, CycleCommit, CycleStatus, CycleSummary, CycleRetro
- **New planning agents**: prd-validator, technical-analyst, cycle-planner, status-aggregator
- **Existing installations**: Run `/claude-workflow:update` to get the new planning workflow components

## [1.1.0] - 2026-01-17

### Added
- **Auto-update notifications**: Plugin now checks for updates and notifies users when a new version is available
- **Create New Variant**: During setup, users can now create custom variants for unsupported project types (Swift, Flutter, Rust, Go, etc.)
- **Project metadata configuration**: Setup now includes Linear, Coda, and GitHub integration configuration
- **New command**: `/claude-workflow:check-update` - Manually check for plugin updates
- **Version display**: All commands now show current plugin version and notify if updates are available

### Changed
- Setup process now includes Step 7 for configuring project integrations
- Variants command now shows option to create custom variants
- Status command now shows project integration status (Linear, Coda, GitHub)
- Update command now checks for and notifies about plugin updates separately from workflow updates

### How to Update
Existing users should update the plugin to get these new features:

```
/plugin update claude-workflow@test-internal-workflows
```

Or reinstall:
```
/plugin uninstall claude-workflow
/plugin install claude-workflow@test-internal-workflows
```

## [1.0.0] - 2026-01-15

### Initial Release
- `/claude-workflow:setup` - Set up workflow system in a project
- `/claude-workflow:update` - Update existing installation
- `/claude-workflow:variants` - List available variants
- `/claude-workflow:status` - Check installation status
- Support for base and nextjs-development variants
- Automatic fetching from GitHub repository
