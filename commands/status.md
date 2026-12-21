---
description: Check the status of Claude Workflow System installation in the current project
---

# Workflow Status Check

You are checking the status of the Claude Workflow System in the current project.

## Pre-flight: Check for Plugin Updates

Current plugin version: **1.3.1**

```bash
# gh first: it authenticates, so this works when the repo is private.
# curl only as a fallback for when gh is absent (a bare `gh ... | base64 -d || curl`
# would never reach the fallback -- base64 exits 0 on the empty input).
PLUGIN_JSON=$(gh api repos/vasyl-2/claude-workflow-plugin/contents/.claude-plugin/plugin.json --jq '.content' 2>/dev/null | base64 -d 2>/dev/null)
[ -z "$PLUGIN_JSON" ] && PLUGIN_JSON=$(curl -sf https://raw.githubusercontent.com/vasyl-2/claude-workflow-plugin/main/.claude-plugin/plugin.json 2>/dev/null)
REMOTE_VERSION=$(printf '%s' "$PLUGIN_JSON" | grep -o '"version": "[^"]*"' | cut -d'"' -f4)
```

Note if an update is available (will be shown in the status report).

## Status Check Process

### Step 1: Check Installation

Verify the following directories and files exist:

**Required:**
- `.claude/` directory
- `.claude/commands/` directory
- `.claude/agents/` directory
- `.claude/tasks/` directory

**Optional but expected:**
- `CLAUDE.md`
- `.github/workflows/`
- `docs/planning/`
- `knowledge/`
- `.claude/settings.json`

### Step 2: Determine Installation Status

Based on what exists:

- **Not Installed**: No `.claude/` directory
- **Partial**: `.claude/` exists but missing components
- **Installed**: All required directories present
- **Full Setup**: All required + optional components present

### Step 3: Check Versions

**Workflow System Version:**
Read `baseVersion` from `.claude/workflow-manifest.json`. Fall back to `.claude/.workflow-version`
(written by `init-project.py`), then to `.claude/VERSION`. A script-installed project has the first
two but no `.claude/VERSION`, so reading only that file would show an empty version.
Fetch latest from GitHub (the workflow repo is private, so use `gh` CLI which authenticates):
```bash
WF_VERSION=$(gh api repos/vasyl-2/claude-workflow/contents/base/VERSION --jq '.content' 2>/dev/null | base64 -d 2>/dev/null)
[ -z "$WF_VERSION" ] && WF_VERSION=$(curl -sf https://raw.githubusercontent.com/vasyl-2/claude-workflow/main/base/VERSION 2>/dev/null)
echo "$WF_VERSION"
```
Note: `gh api` is preferred because it works with private repos. The `curl` fallback is for cases where `gh` is not available or the repo is public.

**Plugin Version:**
Compare current (1.3.1) with remote version fetched earlier.

### Step 4: Detect Variant

Read `.claude/workflow-manifest.json` - it is the authoritative record of the install:
- `variant.name`, `variant.origin` (`repo` or `custom`), `variant.description`
- `baseVersion`
- `baseExclusions`
- `components`, where each entry carries `"layer": "base"` or `"layer": "variant"`

If the manifest is absent, this is a pre-1.3.0 or script-based install. Fall back to
`.claude/settings.json` (`project.variant`, `installation.baseExclusions`), then
`.claude/.workflow-version`, then detection from installed variant agent filenames. Note in the
report that no manifest is present and that `/claude-workflow:update` will write one.

### Step 4b: Check Base Exclusions

If a variant is detected, check for `baseExclusions` (manifest first, then
`.claude/settings.json`):
- If present: note which base components were excluded and replaced by variant
- If absent (pre-1.2.0 installation): flag as "legacy installation — base exclusions not applied"
  - Recommend running `/claude-workflow:update` to apply variant-aware filtering

This tells the user whether their installation is using the optimized variant-aware layout or the
legacy layout where base and variant components may conflict.

### Step 4c: Check Installed Layout

The workflow system is installed **flat**: every command, agent, and task sits directly in
`.claude/commands/`, `.claude/agents/`, or `.claude/tasks/`. The repository keeps each variant in
its own `variants/<name>/` folder, but that is an authoring and review shape - a project never
mirrors it, and Claude Code does not load components from nested folders.

```bash
# Legacy variant source tree (installed by plugin versions before 1.3.0)
[ -d .claude/variants ] && echo "LEGACY: .claude/variants/ present"

# Per-variant subfolders inside the flat component directories
for p in .claude/agents .claude/commands .claude/tasks; do
  [ -d "$p" ] && find "$p" -mindepth 1 -type d
done
: # keep the block's exit status clean - both checks are informational
```

Both checks are guarded so they exit cleanly when the layout is healthy - an unguarded
`find .claude/tasks ...` on a project without that directory exits non-zero and reads like a
failure when nothing is wrong. Absence of output means the layout is flat.

If either check reports something, flag the installation as **Layout: ⚠ Nested** and recommend
`/claude-workflow:update`, which merges those files into the flat directories. Note that the update
does **not** delete anything - removing the folder afterwards is the user's decision. Otherwise
report **Layout: ✓ Flat**.

### Step 5: Check Project Metadata

Read `.claude/settings.json` and check for `projectMetadata` section:
- Linear: Check if teamId/projectId configured
- Coda: Check if docId/pageId configured
- GitHub: Check if repo configured

### Step 6: Count Components

Count files in each directory:
- Commands: Count `.md` files in `.claude/commands/`
- Agents: Count `.md` files in `.claude/agents/`
- Tasks: Count `.md` files in `.claude/tasks/`
- Workflows: Count `.yml` files in `.github/workflows/`

### Step 7: Display Status Report

Format and display:

```
╔═══════════════════════════════════════════════════════════════════════════╗
║                    Claude Workflow System Status                           ║
╚═══════════════════════════════════════════════════════════════════════════╝

Plugin Version:    1.3.1 ✓ (up to date)
                   or: 1.3.1 → X.Y.Z available (run /claude-workflow:check-update)

Workflow Version:  {installed} ✓ (up to date)
                   or: {installed} → X.Y.Z available (run /claude-workflow:update)

Installation:      ✓ Installed
Variant:           nextjs-development (origin: repo)
                   or: swift-ios (origin: custom - not yet submitted)
Manifest:          ✓ .claude/workflow-manifest.json ({N} base + {M} variant components)
                   or: ○ Absent (pre-1.3.0 install - /claude-workflow:update will write one)
Layout:            ✓ Flat (.claude/agents, .claude/commands, .claude/tasks)
                   or: ⚠ Nested (.claude/variants/ found - run /claude-workflow:update)
Agent Routing:     ✓ Variant-aware (base exclusions applied)
                   or: ⚠ Legacy (run /claude-workflow:update to optimize)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Components:
  Commands:        {N} installed ({base_count} base + {variant_count} variant)
  Agents:          {N} installed ({base_count} base + {variant_count} variant)
  Tasks:           {N} installed ({base_count} base + {variant_count} variant)
  Workflows:       2 installed

Variant components (from the manifest, "layer": "variant"):
  Agents:          swift-specialist.md
  Commands:        CreateView.md
  (a custom variant's components live here, not in a variant folder;
   /SubmitVariant builds the repo-shaped folder on demand)

Base Exclusions (replaced by variant):
  Agents:          none excluded (base agents stay; variant commands route to specialists)
  Commands:        ImplementFeature, FixBug, RefactorCode → variant versions
  Tasks:           feature-workflow, bug-workflow → variant versions

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Project Integrations:
  GitHub:          ✓ Configured (owner/repo-name)
  Linear:          ✓ Configured (Team / Project)
  Coda:            ○ Not configured

  To configure: /SetupProjectMeta

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Directory Structure:
  ✓ .claude/commands/
  ✓ .claude/agents/
  ✓ .claude/tasks/
  ✓ .github/workflows/
  ✓ docs/planning/
  ✓ knowledge/prd/
  ✓ CLAUDE.md

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Session Status:
  Active Session:  None
  Last Session:    2026-01-15 10:30

Available Commands:
  /StartSession, /EndSession, /ImplementFeature, /FixBug,
  /CreateVariant, /SubmitVariant, /SetupProjectMeta...
  (Run a command to see its usage)
```

### Step 8: Provide Recommendations

Based on status, recommend actions:

**If plugin update available:**
```
Recommendation: Update the plugin to get new features
  /plugin update claude-workflow@test-internal-workflows
```

**If workflow update available:**
```
Recommendation: Update workflow components
  /claude-workflow:update
```

**If project metadata not configured:**
```
Recommendation: Configure project integrations
  /SetupProjectMeta
```

**If variant installed but no base exclusions (legacy installation):**
```
Recommendation: Optimize agent routing for your variant
  Your installation has both generic base agents and specialized variant agents.
  This can cause Claude to use generic agents instead of your variant's specialists.
  Run /claude-workflow:update to apply variant-aware filtering.
```

**If a legacy `.claude/variants/` or nested component folder was found:**
```
Recommendation: Merge the legacy layout
  Your project has a variant source tree at .claude/variants/. Claude Code does not load
  commands or agents from there, so those components are installed but not active.
  Run /claude-workflow:update - it copies them into .claude/{agents,commands,tasks} and
  records them as variant-owned in the manifest.

  Nothing is deleted: the folder stays until you remove it yourself.
```

**If missing components:**
```
Recommendation: Repair installation
  /claude-workflow:setup (select Update)
```

**If not installed:**
```
Claude Workflow System is not installed in this project.

To install:
  /claude-workflow:setup
```
