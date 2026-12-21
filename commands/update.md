---
description: Update an existing Claude Workflow System installation with the latest components from GitHub
---

# Claude Workflow Update

You are updating an existing Claude Workflow System installation in the current project.

## Pre-flight: Check for Plugin Updates

Before starting, check if a newer version of this plugin is available.

Current plugin version: **1.3.1**

```bash
# gh first: it authenticates, so this works when the repo is private.
# curl only as a fallback for when gh is absent (a bare `gh ... | base64 -d || curl`
# would never reach the fallback -- base64 exits 0 on the empty input).
PLUGIN_JSON=$(gh api repos/vasyl-2/claude-workflow-plugin/contents/.claude-plugin/plugin.json --jq '.content' 2>/dev/null | base64 -d 2>/dev/null)
[ -z "$PLUGIN_JSON" ] && PLUGIN_JSON=$(curl -sf https://raw.githubusercontent.com/vasyl-2/claude-workflow-plugin/main/.claude-plugin/plugin.json 2>/dev/null)
REMOTE_VERSION=$(printf '%s' "$PLUGIN_JSON" | grep -o '"version": "[^"]*"' | cut -d'"' -f4)
echo "Remote version: $REMOTE_VERSION"
```

If a newer version is available, display:
```
╭─────────────────────────────────────────────────────────────╮
│  ⚠ Plugin update available: 1.3.1 → {remote_version}        │
│                                                              │
│  The plugin itself has updates. To get new plugin features:  │
│  /plugin update claude-workflow@test-internal-workflows            │
│                                                              │
│  Continuing with workflow component update...                │
╰─────────────────────────────────────────────────────────────╯
```

Then continue with the update (don't block).

## Update Process

### Step 1: Verify Existing Installation

Check that `.claude/` directory exists. If not, inform the user:
"No existing workflow installation found. Use `/claude-workflow:setup` to create a new installation."

### Step 2: Detect Current Configuration

Read `.claude/settings.json` if it exists to determine:
- Current variant (if any)
- Custom configurations
- Project metadata settings

If settings.json doesn't exist, assume base installation.

### Step 3: Fetch Latest from GitHub

```bash
rm -rf /tmp/claude-workflow-update
git clone --depth 1 https://github.com/vasyl-2/claude-workflow.git /tmp/claude-workflow-update
```

### Step 4: Compare Versions

Check the VERSION file:
- Current: Read from `.claude/VERSION` if exists
- Latest: Read from `/tmp/claude-workflow-update/base/VERSION`

Report version information to user:
```
Workflow System Versions:
  Current: {installed_version}
  Latest:  {latest_version}

New in this version:
  • (list changes from remote CHANGELOG or VERSION notes)
```

### Step 5: Ask Update Scope

Use AskUserQuestion to ask what to update:

- **All components**: Commands, agents, tasks, and workflows
- **Commands only**: Just update commands
- **Agents only**: Just update agents
- **Tasks only**: Just update tasks
- **Workflows only**: Just update GitHub workflows

### Step 6: Perform Update (Variant-Aware)

**Before copying any files, determine base exclusions.** This ensures variant-replaced base components are not re-added during updates.

#### Step 6a: Load the Manifest and Base Exclusions

Read `.claude/workflow-manifest.json` if it exists. It is the authoritative record of what was
installed and which layer each file came from, and it carries `baseExclusions`.

If it does not exist (installed by 1.2.x or earlier, or by the Python scripts), fall back in this
order, then write a manifest at the end of the update so future runs have one:
1. `.claude/settings.json` -> `installation.baseExclusions`
2. `.claude/.workflow-version` (written by `init-project.py`) for the base version and variant name
3. Detect the variant from installed variant agent filenames

Reconstructing provenance for a pre-manifest install: treat every file that also exists in the
freshly cloned `/tmp/claude-workflow-update/base/` **with identical content** as `base`; treat
everything else in `.claude/{agents,commands,tasks}` as `variant`. State plainly in the report that
provenance was inferred, since a base file the user edited locally will be classified as variant.

If no exclusions are recorded, detect the active variant and build them:
1. Read the variant's `manifest.json` from `/tmp/claude-workflow-update/variants/{variant}/manifest.json`
2. Check for a `baseExclusions` field
3. Check for `replaces` declarations in variant components
4. Apply smart defaults: if variant commands/tasks match base names, exclude those base files.
   Do **not** exclude base agents by inference - an agent is excluded only when the variant says
   so explicitly. Base agents stay installed; the variant's commands route to its specialists
   and fall back to `code-writer` for generic work.

Display what will be excluded:
```
Variant-aware update:
  Active variant: {variant_name}
  Base components excluded (replaced by variant):
    Agents: {list}
    Commands: {list}
    Tasks: {list}
```

#### Step 6-1: Merge a Legacy Variant Folder (before copying anything)

Installations made before 1.3.0 could leave a variant source tree at `.claude/variants/<name>/`,
whose components are inert because Claude Code does not load from nested folders.

Run this **first**, before any copying. Order matters: merging first means the fresh base and
variant layers copied in Step 6b are the authoritative version of any file present in both places.
Doing it the other way round would overwrite freshly-updated files with stale nested copies.

```bash
if [ -d .claude/variants ]; then
  echo "Legacy layout found: .claude/variants/ - merging its components into the flat directories"
  for d in agents commands tasks; do
    mkdir -p ".claude/$d"
    find .claude/variants -type f -path "*/$d/*" -name '*.md' -exec cp -n {} ".claude/$d/" \; 2>/dev/null
  done
  mkdir -p .github/workflows
  find .claude/variants -type f -path "*/github-workflows/*" \( -name '*.yml' -o -name '*.yaml' \) \
    -exec cp -n {} .github/workflows/ \; 2>/dev/null
  echo "Merged. The .claude/variants/ folder has been left in place."
fi
```

All three details are deliberate:
- `cp -n` never overwrites, so a stale nested file cannot clobber a newer flat one.
- The `-path` filters keep a variant's `templates/*.yaml` out of `.github/workflows/`.
- **Nothing is deleted.** That folder is the user's content and may be untracked in git. Record the
  merged files as `"layer": "variant"` in the manifest, report the folder in Step 10, and let the
  user decide whether to remove it.

Also flatten any per-variant subfolder inside the component directories:

```bash
for p in .claude/agents .claude/commands .claude/tasks; do
  [ -d "$p" ] && find "$p" -mindepth 1 -type d
done
```

For each directory printed, **copy** the `.md` files inside it up into the parent component
directory using the same no-overwrite rule as above — `cp -n`, so a nested copy can never replace
a file that already exists flat:

```bash
# for each nested dir printed above, with its parent component dir
NESTED=".claude/agents/{nested_subfolder}"      # e.g. .claude/agents/swift-ios
COMPONENT=".claude/agents"
find "$NESTED" -type f -name '*.md' -exec cp -n {} "$COMPONENT/" \; 2>/dev/null
```

Do **not** delete the subfolder, even if it is now empty. Nothing in this command removes a
directory the user created; report it in Step 10 and let the user remove it.

#### Step 6b: Copy Updated Components (flattened)

Updates use the same **flat layout** as setup: one destination per component type, shared by the
base layer and the variant layer.

| Source | Destination |
|---|---|
| `base/commands/*.md`, `<variant>/commands/*.md` | `.claude/commands/<basename>.md` |
| `base/agents/*.md`, `<variant>/agents/*.md` | `.claude/agents/<basename>.md` |
| `base/tasks/*.md`, `<variant>/tasks/*.md` | `.claude/tasks/<basename>.md` |
| `base/github-workflows/*.yml`, `<variant>/github-workflows/*.yml` | `.github/workflows/<basename>.yml` |

Hard rules (identical to setup Step 6-0): never create `.claude/variants/` or any per-variant
subfolder; copy by **basename only**; never copy a variant's `manifest.json` or `README.md`.

Base layer:

```
# For each component type selected for update:
For each file in /tmp/claude-workflow-update/base/{type}/*:
  If filename (without .md) is NOT in the exclusion list for that type:
    Copy to .claude/{type}/   (basename only)
```

Variant layer. First read `variant.origin` from `.claude/workflow-manifest.json`:

- `origin: "custom"` (or no `variant` key at all) — **there is nothing to copy.** A custom
  variant's components live in the project's flat directories and are listed as
  `"layer": "variant"`. Skip the block below entirely and leave those files untouched.
- `origin: "repo"` — copy from the clone. A missing source directory is then a genuine **error**
  (the variant was renamed or removed upstream), not a no-op: the previous install's files still
  exist, so Step 7c would otherwise pass and the report would claim components were updated.

Set `VARIANT_SRC` in the same block that uses it — shell state does not persist between commands:

```bash
VARIANT_SRC="/tmp/claude-workflow-update/variants/{variant}"

if [ ! -d "$VARIANT_SRC" ]; then
  echo "ERROR: repository variant '{variant}' not found at $VARIANT_SRC"
  exit 1
fi

for d in agents commands tasks; do
  if [ -d "$VARIANT_SRC/$d" ]; then
    mkdir -p ".claude/$d"
    find "$VARIANT_SRC/$d" -type f -name '*.md' -exec cp {} ".claude/$d/" \;
  fi
done

if [ -d "$VARIANT_SRC/github-workflows" ]; then
  mkdir -p .github/workflows
  find "$VARIANT_SRC/github-workflows" -type f \( -name '*.yml' -o -name '*.yaml' \) \
    -exec cp {} .github/workflows/ \;
fi
```

If that block reports ERROR, stop and tell the user — do not continue to Step 7 and do not report a
successful update.

Never overwrite a file the manifest marks as `variant` (or `local`) with a base file of the same
name; the exclusion lists exist precisely to prevent that.

Use overlay strategy:
- New files are added
- Existing files are updated
- Local customizations in CLAUDE.md are preserved
- **Excluded base components are never re-added**

Important: preserve `.claude/settings.json`'s `projectMetadata`, and rewrite
`.claude/workflow-manifest.json` to reflect the new base version and the current file set,
keeping every existing `"layer": "variant"` classification.

### Step 7: Check Project Metadata

After updating, check if project metadata is configured:

```bash
grep -q '"projectMetadata"' .claude/settings.json 2>/dev/null
```

If project metadata is not configured, inform user:
```
New feature available: Project Integrations

Configure Linear, Coda, and GitHub integrations for your project:
  /SetupProjectMeta

This enables:
  • Issue tracking scoped to your Linear project
  • PRD storage in your Coda document
  • Automatic GitHub repository detection
```

### Step 7b: Clean Up Legacy Base Components

If this is upgrading a pre-1.2.0 installation (no `installation.baseExclusions` was found in Step 6a), **remove the superseded base files** that were previously installed alongside the variant:

```
# For each excluded agent:
For each agent_name in excluded_agents:
  If .claude/agents/{agent_name}.md exists:
    Remove it (replaced by variant agent)
    Log: "Removed base agent '{agent_name}' (replaced by variant)"

# For each excluded command:
For each command_name in excluded_commands:
  If .claude/commands/{command_name}.md exists:
    Remove it (replaced by variant command)
    Log: "Removed base command '{command_name}' (replaced by variant)"

# For each excluded task:
For each task_name in excluded_tasks:
  If .claude/tasks/{task_name}.md exists:
    Remove it (replaced by variant task)
    Log: "Removed base task '{task_name}' (replaced by variant)"
```

Display cleanup results:
```
Legacy installation upgraded to variant-aware layout:
  Removed {N} superseded base components
  Variant agents will now be used for coding tasks
```

### Step 7c: Verify the Layout

The legacy-layout merge already ran in Step 6-1, before any copying. Confirm the result:

```bash
# Whether a legacy folder is still present (informational - it is not an error).
[ -d .claude/variants ] && echo "note: .claude/variants/ present (merged, left in place)"

# Per-variant subfolders inside the flat directories (should print nothing).
for p in .claude/agents .claude/commands .claude/tasks; do
  [ -d "$p" ] && find "$p" -mindepth 1 -type d
done
: # keep the block's exit status clean - the checks above are informational
```

A healthy install prints nothing here and exits 0. Note the trailing `:` — without it, a bare
`[ -d ... ] && echo` as the last command exits 1 whenever the folder is absent, which is exactly
the healthy case, and reads as a failed verification.

Then confirm every file the manifest lists as `"layer": "variant"` still exists at its flat
destination. If a variant component is missing after an update, the exclusion lists or the copy
order went wrong - report it instead of declaring success.

### Step 8: Update Version Marker

Copy VERSION file to `.claude/VERSION`, and make sure `.claude/workflow-manifest.json` records
the same `baseVersion`:
```bash
cp /tmp/claude-workflow-update/base/VERSION .claude/VERSION
```

### Step 9: Cleanup

```bash
rm -rf /tmp/claude-workflow-update
```

### Step 10: Report Results

Show:
- Components updated
- New version installed
- Any new files that were added
- New commands available (if any)
- Reminder to review changes

```
Update Complete!

  Version: {old_version} → {new_version}

  Components updated:
    ✓ Commands ({N} files, {excluded} excluded by variant)
    ✓ Agents ({N} files, {excluded} excluded by variant)
    ✓ Tasks ({N} files, {excluded} excluded by variant)

  Variant-aware filtering:
    ✓ Base exclusions applied for '{variant_name}' variant
    Excluded: {list of excluded base components}

  Layout:
    ✓ Flat (.claude/agents, .claude/commands, .claude/tasks)
    Manifest: {N} base + {M} variant components

  (only when a legacy folder was merged:)
  Legacy layout merged:
    {N} components from .claude/variants/ are now active in .claude/{agents,commands,tasks}.
    The folder itself was left untouched - nothing was moved or deleted. Remove it yourself
    once you have confirmed the merge:
      rm -rf .claude/variants

  Next steps:
    • Review updated commands with /help
    • Run /claude-workflow:status to verify
```

## Preserving Customizations

The update process preserves:
- `CLAUDE.md` (never overwritten)
- Every file the manifest marks `"layer": "variant"`, including a custom variant's components
- A legacy `.claude/variants/` folder (merged, never deleted - removing it is the user's call)
- `.claude/settings.json` (merged, not replaced — both projectMetadata and installation sections preserved)
- Project metadata configuration
- Any custom agents/commands not from base/variant
- Variant-specific components: a **repo** variant's components are refreshed from the clone; a
  **custom** variant's components are left untouched (there is no source to refresh from)

The update process **removes** (only for legacy upgrades):
- Base components that are superseded by the active variant's specialized versions
- This is intentional — these base files cause Claude to use generic agents instead of variant specialists
