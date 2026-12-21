---
description: Check if a newer version of the Claude Workflow plugin is available
---

# Check for Plugin Updates

You are checking if there's a newer version of the Claude Workflow plugin available.

## Process

### Step 1: Get Current Plugin Version

The current plugin version is defined in the plugin configuration. Read and remember it.

Current plugin version: **1.3.1**

### Step 2: Fetch Remote Version

Fetch the latest plugin.json from GitHub to check the remote version:

```bash
PLUGIN_JSON=$(gh api repos/vasyl-2/claude-workflow-plugin/contents/.claude-plugin/plugin.json --jq '.content' 2>/dev/null | base64 -d 2>/dev/null)
[ -z "$PLUGIN_JSON" ] && PLUGIN_JSON=$(curl -sf https://raw.githubusercontent.com/vasyl-2/claude-workflow-plugin/main/.claude-plugin/plugin.json 2>/dev/null)
[ -z "$PLUGIN_JSON" ] && PLUGIN_JSON='{"version": "unknown"}'
echo "$PLUGIN_JSON"
```

Parse the JSON response to extract the `version` field.

### Step 3: Compare Versions

Compare the current version (1.3.1) with the remote version.

- If remote version > current version: Update is available
- If remote version = current version: Plugin is up to date
- If remote version < current version: You have a newer version (development)
- If remote version is "unknown": Could not check (network issue)

### Step 4: Display Result

**If update available:**
```
╔════════════════════════════════════════════════════════════╗
║  Plugin Update Available!                                   ║
║                                                             ║
║  Current version: 1.3.1                                     ║
║  Latest version:  X.Y.Z                                     ║
║                                                             ║
║  To update, run:                                            ║
║    /plugin update claude-workflow@test-internal-workflows         ║
║                                                             ║
║  Or reinstall:                                              ║
║    /plugin uninstall claude-workflow                        ║
║    /plugin install claude-workflow@test-internal-workflows        ║
╚════════════════════════════════════════════════════════════╝
```

**If up to date:**
```
✓ Claude Workflow plugin is up to date (version 1.3.1)
```

**If network error:**
```
⚠ Could not check for updates. Check your network connection.
  Current version: 1.3.1
```

## What's New Section

If an update is available, also try to fetch and display the latest changes:

```bash
CHANGELOG=$(gh api repos/vasyl-2/claude-workflow-plugin/contents/CHANGELOG.md --jq '.content' 2>/dev/null | base64 -d 2>/dev/null)
[ -z "$CHANGELOG" ] && CHANGELOG=$(curl -sf https://raw.githubusercontent.com/vasyl-2/claude-workflow-plugin/main/CHANGELOG.md 2>/dev/null)
printf '%s' "$CHANGELOG" | head -50
```

Show the most recent changelog entries if available.
