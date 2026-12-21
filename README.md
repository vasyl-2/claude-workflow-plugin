***

**CLIENT REPOSITORY NOTICE**

**Prepared for: Some**

This repository is provided as a starter project for your team to own, manage,
and modify based on your training. Going forward, your team is fully responsible
for all maintenance, customization, and support of this codebase.

| | |
|---|---|
| **Version** | Plugin v1.3.1 — Compatible with Workflow System v2.4.0 |
| **Support Contact** | Johann Beukes (j.beukes@svitla.com) |
| **Original Creator** | Johann Beukes (johann@red-blue.ai) — Attribution only, not for support |
| **License** | Apache 2.0 — See LICENSE and NOTICE files |

**DISCLAIMER**: This software is provided "AS IS" without warranties of any kind,
express or implied. There are no guarantees of fitness for any particular purpose.
Your team is solely responsible for determining its appropriateness for your use.
See the LICENSE file for complete terms.

***

# Claude Workflow Plugin

![Plugin](https://img.shields.io/badge/Plugin-1.3.1-green) ![Workflow System](https://img.shields.io/badge/Workflow_System-2.4.0-blue) ![License](https://img.shields.io/badge/License-Apache_2.0-yellow)

A Claude Code plugin that sets up and manages the Claude Workflow System in your projects. This plugin acts as an installer - it fetches the workflow system from GitHub and configures it in your target project.

## Table of Contents

- [Overview](#overview)
- [What's New in 1.3.0](#whats-new-in-130)
- [What's New in 1.2.0](#whats-new-in-120)
- [Installation](#installation)
- [Commands Reference](#commands-reference)
- [Quick Start Guide](#quick-start-guide)
- [Creating Custom Variants](#creating-custom-variants)
- [How It Works](#how-it-works)
- [Troubleshooting](#troubleshooting)
- [Development](#development)

---

## Overview

The Claude Workflow Plugin provides a streamlined way to set up the Claude Workflow System in any project. Instead of manually cloning repositories or running scripts, you simply install the plugin once and then run setup commands in any project directory.

### Key Features

- **One-time installation**: Install the plugin once, use it across all your projects
- **Interactive setup**: Guided prompts help you choose the right configuration
- **Variant selection**: Choose from multiple project-type variants (base, Next.js, etc.)
- **Create custom variants**: Build variants for unsupported project types (Swift, Flutter, Rust, etc.)
- **Project integrations**: Configure Linear, Coda, and GitHub during setup
- **Auto-update notifications**: Get notified when new versions are available
- **Update support**: Keep your workflow installation current with the latest changes
- **Status checking**: Verify your installation and see what's configured

### Important Distinction

**The plugin is the installer, NOT the installed content.**

When you run `/claude-workflow:setup`, the plugin:
1. Fetches the workflow system from GitHub
2. Copies only the `base/` and `variants/` content to your project
3. Does NOT copy the plugin itself or other installer components

Your project receives:
- `.claude/commands/` - Workflow commands
- `.claude/agents/` - AI agents
- `.claude/tasks/` - Orchestration tasks
- `.github/workflows/` - CI/CD workflows
- `docs/` and `knowledge/` - Documentation structure
- `CLAUDE.md` - Project guidance

Plus `.claude/workflow-manifest.json`, which records which layer every installed file came from.

The layout is **flat**. Base and variant components sit side-by-side in those same three
directories, installed by basename. Your project never gets a `.claude/variants/` folder or any
per-variant subfolder — that per-variant shape belongs to the `claude-workflow` repository, where
it is the unit a pull request reviews.

---

## What's New in 1.3.0

### Variant Components Install Flat (Bug Fix)

Creating a custom variant during setup could leave a repo-shaped **variant folder** in your project
at `.claude/variants/<name>/`, instead of installing its agents, commands, and tasks into
`.claude/agents/`, `.claude/commands/`, and `.claude/tasks/`. Claude Code does not read components
from nested folders, so a custom variant's agents and commands were installed but never usable.

**Now**: every variant component is installed flat, by basename - exactly like the base layer:

```
.claude/
├── agents/        base agents + variant agents, side-by-side
├── commands/      base commands + variant commands, side-by-side
└── tasks/         base tasks + variant tasks, side-by-side
.github/workflows/ base workflows + variant workflows
```

### Two Shapes, One Manifest

The distinction that was missing before:

| | Shape | Why |
|---|---|---|
| **Repository** (`claude-workflow`) | `variants/<name>/` - self-contained folder | It is the unit a pull request reviews and versions |
| **Your project** | merged flat directories | It is the only layout Claude Code loads from |

What keeps them distinguishable in a project is **`.claude/workflow-manifest.json`**, which records
`baseVersion`, the variant's identity and origin, `baseExclusions`, and every installed file tagged
`"layer": "base"` or `"layer": "variant"`.

So a custom variant has **no folder anywhere**. You author its components into the flat directories;
the manifest remembers which ones are yours. When you are ready to contribute, `/SubmitVariant`
reads the manifest, materializes a temporary `variants/<name>/` folder in repo shape, opens the PR,
and deletes the temporary folder. Nothing repo-shaped lingers on your machine.

### Your Variant Folder Is Never Deleted

If a project was set up with 1.2.x or earlier and has a `.claude/variants/` folder:

```
/plugin update claude-workflow@test-internal-workflows
/claude-workflow:update
```

The update merges those components into the flat directories so they become active - using
no-overwrite copies, so a stale nested file can never clobber a newer one - and then **leaves the
folder in place**. It is your content, quite possibly untracked in git; removing it is your call
once you have confirmed the merge. `/claude-workflow:status` reports the layout so you can check at
a glance.

---

## What's New in 1.2.0

### Variant-Aware Base Component Filtering

Previously, when installing a variant (e.g., `nextjs-development`), base commands that hardcoded routing to the generic `code-writer` agent were installed alongside the variant's specialists, so Claude followed those references instead of using `react-component-writer` or `nextjs-specialist`.

**Now**: the variant supplies its own `ImplementFeature`, `FixBug`, and `RefactorCode`, each carrying an Agent Routing table that sends work to the specialists. The base copies of those same-named commands are excluded so they cannot overwrite the variant's versions.

**Base agents are not deleted.** `code-writer` stays installed and remains the right choice for generic code no specialist covers — build scripts, config, plain utility modules. Routing, not removal, is what makes a specialist get used. (Removing it would also strand `GenerateTests` and the `context-loader` task, which reference it and are not excluded.)

```
Variant-Aware Installation:
  Variant 'nextjs-development' provides specialized agents.
  Base components skipped (replaced by variant):
    Commands: ImplementFeature, FixBug, RefactorCode → variant versions
    Tasks:    feature-workflow, bug-workflow → variant versions
    Agents:   none excluded — base agents stay; variant commands route to specialists
```

### Legacy Installation Upgrade

Existing installations (pre-1.2.0) can be upgraded:
1. Update the plugin: `/plugin update claude-workflow@test-internal-workflows`
2. Run `/claude-workflow:update` in your project
3. The update detects the legacy layout and applies variant-aware filtering

### Status Report Enhancements

The status command now shows:
- **Agent Routing** status (variant-aware vs legacy)
- **Base Exclusions** listing (which components were replaced by variant)
- Recommendations for legacy installations

---

## Installation

### Method 1: From Plugin Marketplace (Recommended)

First, add the Svitla Systems workflows marketplace to Claude Code:

```
/plugin marketplace add https://github.com/vasyl-2/claude-workflow-plugin.git
```

Then install the plugin:

```
/plugin install claude-workflow@test-internal-workflows
```

### Method 2: Local Development/Testing

If you've cloned the repository locally:

```bash
claude --plugin-dir /path/to/claude-workflow-plugin
```

### Updating the Plugin

When you see an update notification:

```
/plugin update claude-workflow@test-internal-workflows
```

Or reinstall:
```
/plugin uninstall claude-workflow
/plugin install claude-workflow@test-internal-workflows
```

### Verify Installation

After installation, verify the plugin is available:

```
/claude-workflow:status
```

If you see the status output (even if it says "Not Installed"), the plugin is working correctly.

---

## Commands Reference

### `/claude-workflow:setup`

**Description**: Set up the Claude Workflow System in the current project directory.

**Usage**:
```
/claude-workflow:setup
```

**Process**:
1. Checks for plugin updates (notifies if available)
2. Checks for git (required for fetching from GitHub)
3. Detects if this is a fresh setup or update/replace
4. Fetches the latest workflow system from GitHub
5. Presents available variants for selection (including "Create New Variant")
6. Asks for project name and description
7. Copies and configures all workflow components
8. Configures project integrations (Linear, Coda, GitHub)
9. Generates customized CLAUDE.md

**Options during setup**:
- **Fresh setup**: Creates new `.claude/` directory structure
- **Update**: Syncs new components while preserving your customizations
- **Replace**: Backs up existing setup and performs fresh install

**Variant options**:
- **base**: Core workflow system for any project type
- **nextjs-development**: For Next.js projects
- **Create New Variant**: Build a custom variant for your project type

---

### `/claude-workflow:update`

**Description**: Update an existing workflow installation to the latest version.

**Usage**:
```
/claude-workflow:update
```

**Options**:
- **Full update**: Updates all components (commands, agents, tasks, workflows)
- **Selective update**: Choose specific components to update
- **Preserve customizations**: Your local changes are preserved by default

Also checks for plugin updates and notifies if new version available.

---

### `/claude-workflow:variants`

**Description**: List all available project variants.

**Usage**:
```
/claude-workflow:variants
```

**Output**: Displays each variant with:
- Name and description
- Project type it's designed for
- Components included (agents, commands, tasks)
- Option to create custom variants

**Current Variants**:

| Variant | Type | Description |
|---------|------|-------------|
| `base` | Generic | Core workflow system for any project type |
| `nextjs-development` | Next.js | Full-stack Next.js with App Router, React, TypeScript |

---

### `/claude-workflow:status`

**Description**: Check the current workflow installation status.

**Usage**:
```
/claude-workflow:status
```

**Output includes**:
- Plugin version (with update notification if available)
- Workflow version (with update notification if available)
- Installation status (Not Installed / Partial / Installed / Full Setup)
- Detected variant
- Component counts (commands, agents, tasks, workflows)
- Project integrations status (GitHub, Linear, Coda)
- Directory structure verification
- Session status (if any active sessions)
- Available commands list
- Recommendations

---

### `/claude-workflow:check-update`

**Description**: Manually check for plugin updates.

**Usage**:
```
/claude-workflow:check-update
```

**Output**: Shows current vs latest version and update instructions.

---

## Quick Start Guide

### Step 1: Install the Plugin

In Claude Code, add the marketplace and install the plugin:

```
/plugin marketplace add https://github.com/vasyl-2/claude-workflow-plugin.git
/plugin install claude-workflow@test-internal-workflows
```

### Step 2: Navigate to Your Project

```bash
cd /path/to/your/project
```

### Step 3: Run Setup

```
/claude-workflow:setup
```

Follow the interactive prompts:

1. **Setup Type** (if `.claude/` exists):
   - Update - Sync new components
   - Replace - Fresh install with backup
   - Cancel - Abort

2. **Select Variant**:
   - `base` - For any project type
   - `nextjs-development` - For Next.js projects
   - `Create New Variant` - For unsupported project types

3. **Project Information**:
   - Project name (defaults to directory name)
   - Project description

4. **Project Integrations**:
   - GitHub (auto-detected)
   - Linear team and project
   - Coda document and page

### Step 4: Configure GitHub (Optional)

If you want CI/CD workflows for automated code review:

1. Go to your GitHub repository Settings
2. Navigate to Secrets and variables → Actions
3. Add `ANTHROPIC_API_KEY` with your API key

### Step 5: Start Using Workflows

Run your first workflow command:
```
/StartSession
```

---

## Creating Custom Variants

Don't see a variant for your project type? Create one during setup!

### During Setup

1. Run `/claude-workflow:setup`
2. Select **"Create New Variant"**
3. Provide variant details:
   - Name (e.g., `swift-ios`, `flutter-mobile`)
   - Description
   - Project type
4. Setup continues with your new variant

### Where the Variant Lives

**Nowhere special — that is the point.** Its components are authored straight into your project's
flat directories, exactly where an installed variant's components live:

| Component | Written to |
|---|---|
| specialist agents | `.claude/agents/<name>.md` |
| custom commands | `.claude/commands/<Name>.md` |
| custom tasks | `.claude/tasks/<name>.md` |
| CI workflows | `.github/workflows/<name>.yml` |

Each one is recorded in `.claude/workflow-manifest.json` with `"layer": "variant"`, which is what
distinguishes your handful of files from the ~60 base files beside them. There is no variant folder
in your project, and nothing is staged outside it.

### After Setup

Add or edit components in `.claude/` as you normally would. Anything you add is picked up at submit
time: `/SubmitVariant` treats every file that is not part of the base layer as variant-owned, and
any base file whose content you changed as a variant override — so you do not have to remember to
register new work.

### Contributing Your Variant

```
/SubmitVariant your-variant-name
```

This reads the manifest, materializes a temporary `variants/<name>/` folder in the shape the
repository expects (generating its `manifest.json` and `README.md`), opens a pull request, and then
**deletes the temporary folder**. Your project's own files are untouched, and nothing repo-shaped
is left on your machine.

All contributions go through branches and pull requests — never a direct push to main.

---

## How It Works

### Architecture

```
Claude Code Plugin System
         │
         ▼
┌─────────────────────────────┐
│   claude-workflow plugin    │  ← Installed in Claude Code
│   (installer/manager)       │
│   Version: 1.3.1            │
└─────────────────────────────┘
         │
         │ Fetches from GitHub
         ▼
┌─────────────────────────────┐
│  vasyl-2/claude-workflow  │  ← GitHub Repository
│  ├── base/                  │
│  ├── variants/              │
│  ├── scripts/ (NOT copied)  │
│  └── docs/ (NOT copied)     │
└─────────────────────────────┘
         │
         │ Copies base/ + selected variant/
         ▼
┌─────────────────────────────┐
│     Your Project            │  ← Target Project
│  ├── .claude/               │
│  │   ├── commands/          │  base + variant, flat
│  │   ├── agents/            │  base + variant, flat
│  │   ├── tasks/             │  base + variant, flat
│  │   └── settings.json      │
│  ├── .github/workflows/     │
│  ├── docs/                  │
│  ├── knowledge/             │
│  └── CLAUDE.md              │
└─────────────────────────────┘
        (no .claude/variants/ - ever)
```

Plus `.claude/workflow-manifest.json`, recording the layer each installed file came from. A custom
variant has no folder: its components live in the flat directories, tagged `variant` in the
manifest. `/SubmitVariant` builds the repo-shaped folder on demand and removes it afterwards.

### Version Checking

The plugin checks for updates by fetching the remote `plugin.json`:
- Compares local version (1.3.1) with remote version
- Notifies if update available
- Provides update instructions

### What Gets Copied

**Base layer (filtered by variant)**:
- Commands, agents, and tasks from `base/` — minus any excluded by the active variant
- 2 GitHub workflows (code-review, security-review) — always included
- Project templates and directory structure

**Variant layer (if selected)**:
- Specialized agents, commands, and tasks that replace excluded base components
- Variant-specific CLAUDE.md template with agent routing section

**With base-only install**: All 29 commands, 10 agents, 21 tasks installed
**With variant install**: same-named base components are skipped so the variant's versions win — e.g., the Next.js variant supplies `ImplementFeature`, `FixBug`, `RefactorCode`, `feature-workflow`, `bug-workflow`. Base *agents* are all retained; the variant's commands route work to its specialists and fall back to `code-writer` for generic code.

**Never copied**:
- `scripts/` - Python installation scripts
- `docs/` - Repository documentation (not project docs)
- A variant's `manifest.json` / `README.md` - authoring metadata; the project records its variant
  in `.claude/workflow-manifest.json` (setup also sets `project.variant` in `.claude/settings.json`
  for existing tooling)
- The variant directory itself - components are flattened, so no `.claude/variants/` is created

---

## Troubleshooting

### Plugin Not Found

**Symptom**: Commands like `/claude-workflow:setup` aren't recognized

**Solutions**:
1. Verify plugin installation: `/plugin list`
2. Re-add marketplace and reinstall:
   ```
   /plugin marketplace add https://github.com/vasyl-2/claude-workflow-plugin.git
   /plugin install claude-workflow@test-internal-workflows
   ```

### Update Notification But Can't Update

**Symptom**: See update available but `/plugin update` doesn't work

**Solutions**:
1. Uninstall and reinstall:
   ```
   /plugin uninstall claude-workflow
   /plugin install claude-workflow@test-internal-workflows
   ```

### Git Clone Fails

**Symptom**: "Failed to clone repository" error during setup

**Solutions**:
1. Check internet connection
2. Verify git is installed: `git --version`
3. Check GitHub access

### Project Has a `.claude/variants/` Folder

**Symptom**: After setup, a custom variant's agents and commands are not available, and the
project contains `.claude/variants/<name>/`

**Cause**: Installed by plugin 1.2.x or earlier, which could leave the variant source tree in the
project instead of flattening its components. Claude Code does not load components from nested
folders.

**Solution**:
```
/plugin update claude-workflow@test-internal-workflows
/claude-workflow:update
```
The update merges those components into `.claude/agents|commands|tasks` using no-overwrite copies,
records them as variant-owned in the manifest, and **leaves the folder in place** — it is your
content, so removing it is your call once you have confirmed the merge. Verify with
`/claude-workflow:status`; it should report `Layout: ✓ Flat`.

### Project Integrations Not Working

**Symptom**: Can't configure Linear or Coda during setup

**Solutions**:
1. Ensure MCP servers are configured for Linear/Coda
2. Skip during setup, configure later with `/SetupProjectMeta`

---

## Development

### Plugin Structure

```
claude-workflow-plugin/
├── .claude-plugin/
│   ├── plugin.json      # Plugin manifest (version 1.3.1)
│   └── marketplace.json # Marketplace config
├── commands/
│   ├── setup.md         # Main setup command
│   ├── update.md        # Update command
│   ├── variants.md      # List variants
│   ├── status.md        # Status check
│   └── check-update.md  # Version check
├── agents/
│   └── workflow-setup.md # Intelligent setup agent
├── CHANGELOG.md         # Version history
└── README.md            # This file
```

### Testing Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/vasyl-2/claude-workflow-plugin.git
   ```

2. Run Claude Code with the plugin:
   ```bash
   claude --plugin-dir /path/to/claude-workflow-plugin
   ```

3. Test in a sample project directory

### Contributing

Contribution guidelines live in the workflow repository:
[CONTRIBUTING.md](https://github.com/vasyl-2/claude-workflow/blob/main/CONTRIBUTING.md).

Note which repository a change belongs in:
- **This repo** (`claude-workflow-plugin`) — the installer: setup/update/status commands and the
  layout rules they enforce.
- **`claude-workflow`** — the installed content: base commands, agents, tasks, and the variants.

---

## Requirements

| Component | Requirement |
|-----------|-------------|
| Claude Code | Latest version with plugin support |
| Git | Required for fetching from GitHub |
| Internet | Required during setup (fetches from GitHub) |

---

## Support

- [GitHub Issues](https://github.com/vasyl-2/claude-workflow-plugin/issues)
- [Main Workflow Repository](https://github.com/vasyl-2/claude-workflow)
- [Changelog](CHANGELOG.md)
