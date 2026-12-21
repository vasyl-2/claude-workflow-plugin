---
description: Set up Claude Workflow System in the current project - fetches from GitHub and configures based on your choices
---

# Claude Workflow Setup

You are setting up the Claude Workflow System in the current project directory.

## Pre-flight: Check for Plugin Updates

Before starting setup, check if a newer version of this plugin is available.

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
│  ℹ Plugin update available: 1.3.1 → {remote_version}        │
│  Run: /plugin update claude-workflow@test-internal-workflows      │
│  Continuing with setup...                                   │
╰─────────────────────────────────────────────────────────────╯
```

Then continue with setup (don't block on this).

## Setup Process

Follow these steps exactly:

### Step 1: Check Prerequisites

First, verify git is available by running:
```bash
git --version
```

If git is not installed, inform the user they need to install git first.

### Step 2: Determine Setup Type

Check if `.claude/` directory exists in the current working directory.

- If `.claude/` exists: This is an **update/replace** scenario
- If `.claude/` does not exist: This is a **fresh setup**

For update/replace, ask the user using AskUserQuestion:
- **Update**: Sync new components while preserving customizations
- **Replace**: Back up existing and do fresh install
- **Cancel**: Abort setup

### Step 3: Fetch Workflow System from GitHub

Clone or fetch the workflow system repository to a temporary location:

```bash
rm -rf /tmp/claude-workflow-setup
git clone --depth 1 https://github.com/vasyl-2/claude-workflow.git /tmp/claude-workflow-setup
```

If the clone fails, try fetching just the necessary files or inform the user of the network issue.

### Step 4: Select Variant

Read the variants from `/tmp/claude-workflow-setup/variants/` directory.

For each variant directory that contains a `manifest.json`, extract:
- Name
- Description
- Project type

Present the variants to the user using AskUserQuestion with options:
- **base** (Generic): Core workflow system without project-specific additions
- **nextjs-development**: Full-stack Next.js with App Router, specialized agents for React/API
- (Any other variants found in the repo)
- **Create New Variant**: Create a custom variant for your project type

**If user selects "Create New Variant":**

A custom variant has **no folder anywhere**. Its components are authored directly into the
project's flat structure, exactly where an installed variant's components live, and the
`.claude/workflow-manifest.json` written in Step 6d records which files belong to the variant.
The repo-shaped `variants/<name>/` folder is materialized only when the user runs
`/SubmitVariant`, and it is deleted again as soon as the PR is opened.

1. Ask for variant details using AskUserQuestion:
   - Variant name (lowercase, hyphens, e.g., "swift-ios", "flutter-mobile")
   - Description (e.g., "iOS development with Swift and SwiftUI")
   - Project type (e.g., "swift", "flutter", "rust", "go")

2. Note the details for Step 6d. Do **not** create any directory for the variant - not in the
   project, not in `$HOME`, not in `/tmp`. There is no variant source tree to create.

3. Author the variant's components straight into the project's flat directories, using the same
   destinations as any other component:
   - specialist agents -> `.claude/agents/<name>.md`
   - custom commands -> `.claude/commands/<Name>.md`
   - custom tasks -> `.claude/tasks/<name>.md`
   - CI workflows -> `.github/workflows/<name>.yml`

   At minimum, create one specialist agent for the project type at
   `.claude/agents/{name}-specialist.md`.

   These directories may not exist yet at this point in the flow. Either create them now
   (`mkdir -p .claude/agents .claude/commands .claude/tasks`), or hold the authored content and
   write it during Step 6c - both are fine, as long as the files end up in the flat directories
   and are listed in Step 6d's manifest.

4. Keep a running list of every file you author. Step 6d records each one with
   `"layer": "variant"`, which is what makes it distinguishable from the ~60 base files
   alongside it and what `/SubmitVariant` collects later.

5. Continue setup with this variant selected. Step 6a treats it like any other variant for base
   exclusions; Step 6c has nothing to copy for it (the files are already in place).

6. After setup completes, inform user:
   ```
   Custom variant '{name}' created.

   Its components live alongside the base components:
     .claude/agents/, .claude/commands/, .claude/tasks/
   and are tracked as variant-owned in .claude/workflow-manifest.json.

   There is no variant folder in your project - that is by design.

   To contribute it to the community:
   1. Add or edit components in .claude/ as you normally would
   2. Run /SubmitVariant {name} - it builds the variants/{name}/ folder the
      repository expects, opens the PR, and removes the temporary folder afterwards
   ```

### Step 5: Gather Project Information

Ask the user using AskUserQuestion:

1. **Project name**: Default to current directory name
2. **Project description**: Brief description of the project

### Step 6: Execute Setup

Based on the choices, copy files from the cloned repo to the current project.

**IMPORTANT**: Copy only the *contents* of `base/` and of the selected `variants/<name>/`, flattened
into the destinations in Step 6-0 below. Read Step 6-0 before copying anything. Never copy a
directory wholesale, and never copy the `plugin/` directory - the plugin is the installer, not part
of the installed workflow system.

Do NOT copy:
- `/tmp/claude-workflow-setup/plugin/` (this is the installer itself)
- `/tmp/claude-workflow-setup/scripts/` (Python scripts are an alternative installer, not project content)
- `/tmp/claude-workflow-setup/docs/` (repository documentation, not project docs)
- `/tmp/claude-workflow-setup/mcp-server/` (if exists)
- the variant directory itself, or its `manifest.json` / `README.md` (see Step 6-0)

Create directories if they don't exist:
- `.claude/commands/`
- `.claude/agents/`
- `.claude/tasks/`
- `.github/workflows/`
- `docs/planning/`
- `docs/specs/`
- `knowledge/prd/`
- `knowledge/architecture/`

#### Step 6-0: Installed Layout Rules (MUST follow exactly)

Everything installed into the project is **flat**. There is exactly one destination per component
type, and the base layer and the variant layer share it:

| Source (repo `base/` or `variants/<name>/`) | Destination in the target project |
|---|---|
| `commands/*.md` | `.claude/commands/<basename>.md` |
| `agents/*.md` | `.claude/agents/<basename>.md` |
| `tasks/*.md` | `.claude/tasks/<basename>.md` |
| `github-workflows/*.yml` | `.github/workflows/<basename>.yml` |
| `templates/*` | rendered to the destination named by the manifest/template (e.g. `CLAUDE.md`) |
| `manifest.json`, `README.md` | **not copied** - recorded in `.claude/workflow-manifest.json` instead |

The repository keeps each variant in its own `variants/<name>/` folder because that is the unit a
pull request reviews and versions. A **project** never mirrors that shape - it holds the merged
result plus the manifest that says which file came from which layer.

Hard rules:

- **NEVER create `.claude/variants/` in the target project**, and never any other per-variant
  folder under `.claude/` or inside `.claude/agents|commands|tasks`. Copy with the **basename
  only**, so each variant file sits side-by-side with the base files it complements or replaces.
- **NEVER copy a variant's `manifest.json` or `README.md` into the target project.**
- Never `cp -r` a variant directory into `.claude/`. Copy file-by-file into the flat directories.
- **Never delete a file the user may have authored.** Nothing in this command removes a directory
  the user created. Step 6-1 merges a legacy layout without destroying it; Step 6b's exclusions
  only skip copying, they do not delete.

Step 6g verifies the resulting layout.

#### Step 6-1: Merge a Legacy Variant Folder (before copying anything)

Installations made by plugin versions before 1.3.0 could leave a variant source tree at
`.claude/variants/<name>/`. Claude Code does not load components from nested folders, so those
components are present but inert.

Run this **before** Step 6b and 6c, so that the base and variant layers copied afterwards are the
authoritative version of any file that exists in both places:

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

Notes on this block, all deliberate:
- `cp -n` never overwrites an existing file, so a legacy nested copy can never clobber a newer
  flat one.
- The `-path` filters keep a variant's `templates/*.yaml` out of `.github/workflows/`.
- **The folder is not deleted.** It is the user's content, possibly untracked in git. Report it in
  Step 9 and let the user remove it once they are satisfied the merge is correct.
- Record any file merged here as `"layer": "variant"` in Step 6d - it did not come from base.

#### Step 6a: Determine Base Exclusions (Variant-Aware Filtering)

**This step is critical for ensuring variant agents are used instead of generic base agents.**

If a variant was selected (not "base"), read its `manifest.json` and check for:

1. **Explicit `baseExclusions`** field in the variant manifest:
   ```json
   {
     "baseExclusions": {
       "agents": [],
       "commands": ["ImplementFeature", "FixBug", "RefactorCode"],
       "tasks": ["feature-workflow", "bug-workflow"]
     }
   }
   ```
   If present, use this as the exclusion list.

2. **Automatic detection** (if no `baseExclusions` field is present):
   - Read the variant's `components.agents` array
   - Read the variant's `components.commands` array
   - Read the variant's `components.tasks` array
   - For each variant component, check if it has a `replaces` field (e.g., `"replaces": "code-writer"`)
   - Build the exclusion list from these `replaces` declarations

3. **Smart defaults** (if neither explicit exclusions nor `replaces` declarations exist):
   - If the variant defines ANY commands: check each variant command name against base command names — if names match, the base version is excluded (variant overlays it)
   - If the variant defines ANY tasks: same name-matching logic as commands
   - **Do not exclude base agents by inference.** An agent is excluded only when the variant
     says so explicitly via `baseExclusions.agents` or a `replaces` declaration. Base agents
     are general-purpose and stay installed - see the rationale below.

**Rationale**: exclusions exist for **same-named overlays**, not for replacing agents.

When a variant ships its own `ImplementFeature.md`, that is a different version of the same
command, so the base copy must not be installed over it. That is what the exclusion lists are
for.

Agents work differently. `code-writer` is a base agent and **stays installed** even when a
variant provides specialists like `react-component-writer` or `nextjs-specialist`. What makes a
specialist get used is **routing**, not deletion: the variant's own `ImplementFeature` /
`FixBug` / `RefactorCode` carry an Agent Routing table that prefers the specialists for work in
the variant's domain, and falls back to `code-writer` for generic code none of them covers -
build scripts, config, plain utility modules. The variant specialists themselves name
`code-writer` as a collaborator for exactly that work.

Removing `code-writer` would also break base components that are *not* excluded and that
reference it - `GenerateTests` and the `context-loader` task both do - leaving them pointing at
an agent that was never installed.

Build the final exclusion lists:
- `excluded_agents`: List of base agent filenames to skip
- `excluded_commands`: List of base command filenames to skip
- `excluded_tasks`: List of base task filenames to skip

Display to the user what will be excluded:
```
Variant-Aware Installation:
  Variant '{variant_name}' provides specialized agents.
  The following base components will be skipped (replaced by variant):
    Agents:   none excluded - base agents stay installed; the variant's commands route
              to its specialists and fall back to code-writer for generic work
    Commands: ImplementFeature, FixBug, RefactorCode → (variant versions)
    Tasks:    feature-workflow, bug-workflow → (variant versions)
```

#### Step 6b: Install Base Layer (with exclusions)

Copy base components, **skipping any that are in the exclusion lists**:

```
# Copy base commands, excluding variant-replaced ones
For each file in /tmp/claude-workflow-setup/base/commands/*:
  If filename (without .md) is NOT in excluded_commands:
    Copy to .claude/commands/

# Copy base agents, excluding variant-replaced ones
For each file in /tmp/claude-workflow-setup/base/agents/*:
  If filename (without .md) is NOT in excluded_agents:
    Copy to .claude/agents/

# Copy base tasks, excluding variant-replaced ones
For each file in /tmp/claude-workflow-setup/base/tasks/*:
  If filename (without .md) is NOT in excluded_tasks:
    Copy to .claude/tasks/

# Always copy GitHub workflows from base (no exclusion)
/tmp/claude-workflow-setup/base/github-workflows/* → .github/workflows/
```

Log the results:
```
Base layer installed:
  Commands: {N} of {total} (skipped {excluded_count} replaced by variant)
  Agents:   {N} of {total} (skipped {excluded_count} replaced by variant)
  Tasks:    {N} of {total} (skipped {excluded_count} replaced by variant)
  Workflows: {N} installed
```

#### Step 6c: Install Variant Layer (flattened)

**Skip this step entirely if the user chose `base`, or if the variant was created in Step 4** -
a custom variant's components were authored directly into the flat directories and there is
nothing to copy. (If you held that content rather than writing it in Step 4, write it now.)

For a variant selected from the repository, set `VARIANT_SRC` explicitly and fail loudly if it is
not there. Do not assume the path - shell state does not survive between commands, so assign it in
the same block that uses it:

```bash
VARIANT_SRC="/tmp/claude-workflow-setup/variants/{variant}"

if [ ! -d "$VARIANT_SRC" ]; then
  echo "ERROR: variant source not found at $VARIANT_SRC"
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

If that block reports the ERROR line, stop and tell the user - do not continue to Step 6d and do
not report a successful install.

Two passes decide what gets installed:
1. **Manifest pass** - every entry in the variant manifest's `components.agents`,
   `components.commands`, and `components.tasks`.
2. **Sweep pass** - the `find` loops above, which also pick up files the manifest does not list
   (custom variants are often authored faster than their manifest is updated).

`cp <file> ".claude/$d/"` copies **into** the flat directory by basename - that is what keeps the
layout flat even when a variant nests its sources. Never `cp -r "$VARIANT_SRC" .claude/`.

**If two variant files share a basename** (e.g. `agents/a.md` and `agents/sub/a.md`), only one can
win. Stop and tell the user which files collided rather than silently installing whichever sorts
last.

Do **not** copy `manifest.json`, `README.md`, or any other file from the variant root - variant
templates are handled in Step 6e.

#### Step 6d: Write the Installation Manifest

Write `.claude/workflow-manifest.json`. This is the project's single record of what was installed
and, critically, **which layer each file came from**. It is what lets `/SubmitVariant` later
reconstruct a `variants/<name>/` folder containing only the variant's own files, instead of the
~60 base files sitting beside them.

```json
{
  "schemaVersion": 1,
  "generatedBy": "claude-workflow-plugin 1.3.1",
  "baseVersion": "{contents of /tmp/claude-workflow-setup/base/VERSION}",
  "installedAt": "{ISO-8601 date}",
  "variant": {
    "name": "swift-ios",
    "origin": "custom",
    "description": "iOS development with Swift and SwiftUI",
    "projectType": "swift",
    "version": "1.0.0"
  },
  "baseExclusions": {
    "agents": [],
    "commands": ["ImplementFeature", "FixBug", "RefactorCode"],
    "tasks": ["feature-workflow", "bug-workflow"]
  },
  "components": {
    "agents": [
      { "file": "reviewer.md", "layer": "base" },
      { "file": "swift-specialist.md", "layer": "variant" }
    ],
    "commands": [
      { "file": "StartSession.md", "layer": "base" },
      { "file": "CreateView.md", "layer": "variant" }
    ],
    "tasks": [
      { "file": "session-management.md", "layer": "base" }
    ],
    "workflows": [
      { "file": "code-review.yml", "layer": "base" },
      { "file": "test-e2e.yml", "layer": "variant" }
    ]
  }
}
```

Rules for filling it in:
- List **every** file in the four component directories, with `layer` set to:
  - `base` — installed from the base layer
  - `variant` — installed from the variant layer (or authored in Step 4)
  - `local` — already present before this run and installed by neither layer, i.e. the user's own
    file. Never reclassify one of these: `/SubmitVariant` relies on the `local` tag to keep a
    private file out of a public pull request.
- `variant.origin` is `repo` for a variant selected from the repository, `custom` for one created
  in Step 4.
- For a base-only install, omit the `variant` key entirely and mark everything `base`.
- Files merged by Step 6-1 out of a legacy `.claude/variants/` folder are `variant`.
- Files outside those four directories (`CLAUDE.md`, `settings.json`, `docs/`, `knowledge/`) are
  not recorded — the manifest exists to track component layer provenance, not every written file.

**Provenance is derived, not just declared.** Later steps and other commands treat any file in
`.claude/{agents,commands,tasks}` that is *not* listed as `base` as variant-owned, and a listed
base file whose content no longer matches the base layer as a variant *override*. That way files
the user adds or edits months from now are picked up at submit time without anyone having to
remember to register them.

Also update `.claude/settings.json` so existing tooling keeps working, but keep the manifest as
the source of truth:
```json
{
  "project": { "variant": "swift-ios" }
}
```

#### Step 6e: Process Templates

For files ending in `.template`:
1. Read the template content
2. Replace `{{PROJECT_NAME}}` with the provided project name
3. Replace `{{PROJECT_DESCRIPTION}}` with the provided description
4. Write to the destination without the `.template` extension

#### Step 6f: Create CLAUDE.md

If CLAUDE.md doesn't exist or user chose replace:
- Use the variant's template if available
- Otherwise use base template
- Replace all template variables

**For variant installations**, append a section to CLAUDE.md documenting the agent routing:
```markdown
## Agent Routing

This project uses the **{variant_name}** variant. When performing coding tasks:
- Prefer the variant's specialists for work in their domain
- Variant agents: {list of variant agents with descriptions}
- Fall back to the base `code-writer` for generic code no specialist covers (build scripts,
  config, plain utility modules)
- Base agents retained for: review, testing, documentation, planning, analysis
```

#### Step 6g: Verify Installed Layout (required)

Verify the install against the Step 6-0 rules. Do not skip this step, and do not report success
without running it.

```bash
# 1. No per-variant subfolders inside the flat component directories (should print nothing).
for p in .claude/agents .claude/commands .claude/tasks; do
  [ -d "$p" ] && find "$p" -mindepth 1 -type d
done

# 2. Components landed.
echo "commands:  $(ls .claude/commands/*.md 2>/dev/null | wc -l)"
echo "agents:    $(ls .claude/agents/*.md 2>/dev/null | wc -l)"
echo "tasks:     $(ls .claude/tasks/*.md 2>/dev/null | wc -l)"
echo "workflows: $(ls .github/workflows/*.yml .github/workflows/*.yaml 2>/dev/null | wc -l)"

# 3. The manifest exists and parses.
[ -f .claude/workflow-manifest.json ] && echo "manifest: present" || echo "manifest: MISSING"
```

Each check is guarded so it exits cleanly on a healthy install - a bare
`find .claude/tasks ...` on a project without that directory exits non-zero and reads like a
failure when nothing is wrong.

Then verify the parts the counts above cannot see:

- **Every file listed in the manifest actually exists** at its flat destination. Total counts are
  useless for this: the base layer alone makes all of them non-zero, so an install where *zero
  variant components landed* would still look healthy. Check the `"layer": "variant"` entries
  specifically, by name.
- **If a variant was installed and the manifest lists no variant components**, that is a failed
  install. Say so plainly rather than reporting success.
- **`.claude/variants/` must not have been created by this run.** If Step 6-1 found a pre-existing
  one, it is still there by design - note it for Step 9. If one appeared that was not there
  before, something violated Step 6-0: move its files into the flat directories and report it.

### Step 7: Configure Project Integrations

Now configure project-specific integrations for Linear, Coda, and GitHub.

#### GitHub (Auto-detect):
```bash
git remote get-url origin 2>/dev/null || echo "No remote"
```
If a GitHub remote is detected, extract owner/repo and store in settings.

#### Linear Integration:
Ask the user using AskUserQuestion:
- **Configure Linear**: Set up Linear project for issue tracking
- **Skip for now**: Configure later with /SetupProjectMeta

If configuring Linear:
1. Use Linear MCP to list available teams
2. Let user select team
3. Use Linear MCP to list projects in that team
4. Let user select or create project
5. Store team and project IDs in settings

#### Coda Integration:
Ask the user using AskUserQuestion:
- **Configure Coda**: Set up Coda document for requirements
- **Skip for now**: Configure later with /SetupProjectMeta

If configuring Coda:
1. Use Coda MCP to list available documents
2. Let user select document
3. Use Coda MCP to list pages
4. Let user select or create requirements page
5. Store document and page IDs in settings

Update `.claude/settings.json` with the `projectMetadata` section:
```json
{
  "projectMetadata": {
    "linear": {
      "teamId": "...",
      "teamName": "...",
      "projectId": "...",
      "projectName": "..."
    },
    "coda": {
      "docId": "...",
      "docName": "...",
      "pageId": "...",
      "pageName": "..."
    },
    "github": {
      "repo": "owner/repo",
      "owner": "...",
      "name": "..."
    }
  }
}
```

If MCP servers are not available, inform user they can configure later with `/SetupProjectMeta`.

### Step 8: Cleanup

Remove the temporary clone:
```bash
rm -rf /tmp/claude-workflow-setup
```

This is the only thing setup deletes. Nothing inside the project is removed - including a legacy
`.claude/variants/` folder, if Step 6-1 found one.

### Step 9: Report Results

Provide a summary to the user:

1. **Files created**: List the main directories/files set up
2. **Variant installed**: Which variant was used
3. **Project integrations**: Show configured integrations status
   - GitHub: ✓ Configured (owner/repo) or ○ Not configured
   - Linear: ✓ Configured (team/project) or ○ Not configured
   - Coda: ✓ Configured (doc/page) or ○ Not configured
4. **Next steps**:
   - Review and customize `CLAUDE.md`
   - Add `ANTHROPIC_API_KEY` to GitHub secrets for CI workflows
   - Run `/SetupProjectMeta` if integrations were skipped
   - Run `/StartSession` to begin your first development session

5. **Installed layout**: state it explicitly, e.g.
   ```
   Layout:   flat (.claude/agents, .claude/commands, .claude/tasks)
   Manifest: .claude/workflow-manifest.json ({N} base + {M} variant components)
   ```

If Step 6-1 merged a legacy `.claude/variants/` folder, say so and hand the decision to the user:
```
Legacy layout merged:
  {N} components from .claude/variants/ are now active in .claude/{agents,commands,tasks}
  and recorded as variant-owned in the manifest.

  The .claude/variants/ folder was left in place - nothing was deleted. Once you have
  confirmed the merge looks right, you can remove it yourself:
    rm -rf .claude/variants
```

If a custom variant was created:
```
Your custom variant '{name}' is ready!
  Components: authored directly into .claude/agents, .claude/commands, .claude/tasks
  Tracked as: "layer": "variant" in .claude/workflow-manifest.json

There is no variant folder in your project - /SubmitVariant builds one on demand
when you are ready to open a PR, then removes it.

To contribute it to the community, run: /SubmitVariant {name}
```

## Error Handling

- If git clone fails: Suggest checking network connection or manually downloading
- If file copy fails: Report which files failed and suggest manual copy
- If directory creation fails: Check permissions
- If MCP not available: Skip integration, note it can be configured later

## Important Notes

- This command uses Claude's native Bash and file tools - no external scripts needed
- All operations happen in the current working directory
- Existing files are preserved unless user explicitly chooses "Replace"
- The setup is idempotent - can be run multiple times safely with "Update" option
- Custom variants have no folder: their components are authored into the flat directories and
  tracked as variant-owned in `.claude/workflow-manifest.json`. `/SubmitVariant` materializes the
  repo-shaped `variants/<name>/` folder on demand and deletes it after opening the PR.
- The installed layout is always flat: `.claude/{agents,commands,tasks}` plus `.github/workflows/`.
  The repository's per-variant folders are an authoring and review shape, not an install shape.
- This command never deletes anything inside the project. A legacy `.claude/variants/` folder is
  merged and reported, and removing it is left to the user.
