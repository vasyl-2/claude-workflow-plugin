---
description: List available Claude Workflow System variants and their features
---

# List Workflow Variants

You are listing the available variants for the Claude Workflow System.

## Process

### Step 1: Check for Plugin Updates

Current plugin version: **1.3.1**

```bash
# gh first: it authenticates, so this works when the repo is private.
# curl only as a fallback for when gh is absent (a bare `gh ... | base64 -d || curl`
# would never reach the fallback -- base64 exits 0 on the empty input).
PLUGIN_JSON=$(gh api repos/vasyl-2/claude-workflow-plugin/contents/.claude-plugin/plugin.json --jq '.content' 2>/dev/null | base64 -d 2>/dev/null)
[ -z "$PLUGIN_JSON" ] && PLUGIN_JSON=$(curl -sf https://raw.githubusercontent.com/vasl-2/claude-workflow-plugin/main/.claude-plugin/plugin.json 2>/dev/null)
REMOTE_VERSION=$(printf '%s' "$PLUGIN_JSON" | grep -o '"version": "[^"]*"' | cut -d'"' -f4)
```

If a newer version is available, briefly note it:
```
ℹ Plugin update available (1.3.1 → X.Y.Z). Run /claude-workflow:check-update for details.
```

### Step 2: Fetch Variant Information

Clone the repository to get current variant information:

```bash
rm -rf /tmp/claude-workflow-variants
git clone --depth 1 https://github.com/vasyl-2/claude-workflow.git /tmp/claude-workflow-variants
```

### Step 3: Read Variant Manifests

For each directory in `/tmp/claude-workflow-variants/variants/`:
1. Check if `manifest.json` exists
2. Read and parse the manifest
3. Extract key information

### Step 4: Display Variants

Present the variants in a formatted table:

```
╔═══════════════════════════════════════════════════════════════════════════╗
║                        Available Workflow Variants                         ║
╠═══════════════════════════════════════════════════════════════════════════╣
║ Variant              │ Type     │ Description                              ║
╠══════════════════════╪══════════╪══════════════════════════════════════════╣
║ base                 │ generic  │ Core workflow system for any project     ║
║ nextjs-development   │ nextjs   │ Next.js with App Router, React, TS       ║
╚═══════════════════════════════════════════════════════════════════════════╝
```

For each variant, also show:
- **Agents**: List of specialized agents included
- **Commands**: List of additional commands
- **Base exclusions**: Which base components are replaced by this variant's specialists
- **Required dependencies**: What the project needs

### Step 5: Show Variant Details

For the `nextjs-development` variant, display:

```
nextjs-development (v1.0.0)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Type: Next.js / React / TypeScript

Specialized Agents (replace generic base agents):
  • nextjs-specialist - App Router patterns, server components
  • react-component-writer - Accessible React components
  • api-route-designer - RESTful API routes with validation

Specialized Commands (replace generic base commands):
  • /ImplementFeature - Variant version with Next.js routing
  • /FixBug - Variant version with Next.js diagnostics
  • /CreateComponent - Generate React components with tests
  • /CreateAPIRoute - Generate API routes with validation

Base Components Excluded:
  • ImplementFeature, FixBug, RefactorCode commands (variant versions used)
  • feature-workflow, bug-workflow tasks (variant versions used)

Project Structure Expected:
  • src/app/ - Next.js App Router
  • src/components/ - React components
  • src/lib/ - Utilities

Requirements:
  • next, react, react-dom, typescript
```

### Step 6: Show Create New Variant Option

After listing available variants, display:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Don't see a variant for your project type?

During /claude-workflow:setup, select "Create New Variant" to build a custom
variant for your technology stack (Swift, Flutter, Rust, Go, etc.)

A custom variant's components are authored straight into .claude/agents,
.claude/commands and .claude/tasks, and tracked as variant-owned in
.claude/workflow-manifest.json. Your project never gets a variant folder.

The repository stores each variant as variants/<name>/ because that is the unit
a pull request reviews - /SubmitVariant builds that folder on demand from the
manifest, opens the PR, and removes it again.

After creating your variant, you can contribute it to the community:
  /SubmitVariant your-variant-name

All contributions go through branches and pull requests for review.
```

If the current project has a manifest, also report its custom variant:

```bash
[ -f .claude/workflow-manifest.json ] && echo "manifest present"
```

Read `variant.name` / `variant.origin` from it and, when `origin` is `custom`, list the components
marked `"layer": "variant"` so the user can see what would be submitted.

### Step 7: Cleanup

```bash
rm -rf /tmp/claude-workflow-variants
```

### Step 8: Provide Next Steps

Tell the user:
```
To set up a project with a variant:
  /claude-workflow:setup

To check for plugin updates:
  /claude-workflow:check-update
```
