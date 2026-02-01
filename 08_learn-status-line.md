# Status Line Customization

## What is it?

The **status line** is a customizable line at the bottom of the Claude Code interface, similar to terminal prompts (PS1) in bash or zsh. It displays real-time contextual information about your session and updates dynamically as you work.

### What It Shows
- Model name and version
- Current working directory
- Context window usage
- Lines added/removed
- Git branch
- Active background tasks
- Custom metrics you define

## Why use it?

- **Real-time feedback**: Monitor session state without commands
- **Context awareness**: Track token usage before hitting limits
- **Cost monitoring**: See lines changed and model used
- **Git integration**: Always know your current branch
- **Custom metrics**: Add CPU, RAM, or project-specific info

## Prerequisites

- Claude Code installed
- Basic shell scripting (bash) or Python
- `jq` installed for JSON parsing

## Tutorial

### Step 1: Use the Built-in Setup

The easiest way to configure your status line:

```
/statusline
```

This launches an interactive assistant. You can describe what you want:
```
/statusline show the model name in orange
/statusline include git branch information
/statusline display context window usage percentage
```

### Step 2: Manual Configuration

Add to `~/.claude/settings.json`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh",
    "padding": 0
  }
}
```

### Step 3: Create Your Status Line Script

Create `~/.claude/statusline.sh`:

```bash
#!/bin/bash
# Read JSON input from stdin
input=$(cat)

# Extract values using jq
MODEL=$(echo "$input" | jq -r '.model.display_name')
CURRENT_DIR=$(echo "$input" | jq -r '.workspace.current_dir')
DIR_NAME=$(basename "$CURRENT_DIR")

# Output the status line
echo "[$MODEL] $DIR_NAME"
```

Make it executable:
```bash
chmod +x ~/.claude/statusline.sh
```

### Step 4: Available Data Fields

Claude Code provides JSON data to your script via stdin:

**Session & Model:**
- `model.display_name` - Short name (e.g., "Opus")
- `model.id` - Full identifier
- `version` - Claude Code version
- `session_id` - Unique session ID

**Directory:**
- `workspace.current_dir` - Current directory
- `workspace.project_dir` - Project root
- `cwd` - Working directory

**Context Window:**
- `context_window.used_percentage` - Usage % (0-100)
- `context_window.remaining_percentage` - Remaining %
- `context_window.context_window_size` - Total size
- `context_window.current_usage.input_tokens` - Current input
- `context_window.current_usage.output_tokens` - Current output

**Cost & Metrics:**
- `cost.total_cost_usd` - Session cost
- `cost.total_lines_added` - Lines added
- `cost.total_lines_removed` - Lines removed
- `cost.total_duration_ms` - Session duration

**Tasks:**
- `active_tasks` - Number of running background tasks

### Step 5: Add Colors

Use ANSI color codes:

```bash
#!/bin/bash
input=$(cat)

MODEL=$(echo "$input" | jq -r '.model.display_name')
CTX_PCT=$(echo "$input" | jq -r '.context_window.used_percentage')

# Colors
CYAN='\033[36m'
BLUE='\033[34m'
RESET='\033[0m'

printf "${CYAN}${MODEL}${RESET} | ${BLUE}${CTX_PCT}%%${RESET} ctx"
```

**Common Colors:**
```bash
\033[31m  # Red
\033[32m  # Green
\033[33m  # Yellow
\033[34m  # Blue
\033[35m  # Magenta
\033[36m  # Cyan
\033[38;5;214m  # Orange (256-color)
\033[0m   # Reset
```

### Step 6: Add Git Integration

```bash
#!/bin/bash
input=$(cat)

MODEL=$(echo "$input" | jq -r '.model.display_name')
CURRENT_DIR=$(echo "$input" | jq -r '.workspace.current_dir')
DIR_NAME=$(basename "$CURRENT_DIR")

# Get git branch
GIT_BRANCH=""
if git rev-parse --git-dir > /dev/null 2>&1; then
    BRANCH=$(git branch --show-current 2>/dev/null)
    if [ -n "$BRANCH" ]; then
        GIT_BRANCH=" | \033[35m$BRANCH\033[0m"
    fi
fi

printf "\033[36m%s\033[0m in \033[33m%s\033[0m%s" "$MODEL" "$DIR_NAME" "$GIT_BRANCH"
```

## Examples

### Example 1: Minimal Status Line

```bash
#!/bin/bash
input=$(cat)

MODEL=$(echo "$input" | jq -r '.model.display_name')
DIR=$(basename "$(echo "$input" | jq -r '.workspace.current_dir')")

echo "[$MODEL] $DIR"
```

**Output:** `[Opus] task_test`

### Example 2: Context-Aware Status

```bash
#!/bin/bash
input=$(cat)

MODEL=$(echo "$input" | jq -r '.model.display_name')
CTX_PCT=$(echo "$input" | jq -r '.context_window.used_percentage' | cut -d. -f1)
LINES_ADD=$(echo "$input" | jq -r '.cost.total_lines_added')
LINES_DEL=$(echo "$input" | jq -r '.cost.total_lines_removed')

printf "\033[36m%s\033[0m | \033[34m%d%%\033[0m ctx | \033[32m+%d/-%d\033[0m" \
    "$MODEL" "$CTX_PCT" "$LINES_ADD" "$LINES_DEL"
```

**Output:** `Opus | 42% ctx | +156/-23`

### Example 3: Full-Featured Status

```bash
#!/bin/bash
input=$(cat)

# Extract data
MODEL=$(echo "$input" | jq -r '.model.display_name')
DIR=$(basename "$(echo "$input" | jq -r '.workspace.current_dir')")
CTX_PCT=$(echo "$input" | jq -r '.context_window.used_percentage' | cut -d. -f1)
LINES_ADD=$(echo "$input" | jq -r '.cost.total_lines_added')
LINES_DEL=$(echo "$input" | jq -r '.cost.total_lines_removed')
TASKS=$(echo "$input" | jq -r '.active_tasks // 0')

# Git branch
GIT_INFO=""
if git rev-parse --git-dir > /dev/null 2>&1; then
    BRANCH=$(git branch --show-current 2>/dev/null)
    [ -n "$BRANCH" ] && GIT_INFO=" [\033[35m$BRANCH\033[0m]"
fi

# Build status line
printf "\033[36m%s\033[0m in \033[33m%s\033[0m%s | \033[32m+%d/-%d\033[0m | \033[34m%d%%\033[0m ctx" \
    "$MODEL" "$DIR" "$GIT_INFO" "$LINES_ADD" "$LINES_DEL" "$CTX_PCT"

# Show tasks if any
[ "$TASKS" -gt 0 ] && printf " | \033[36m%d tasks\033[0m" "$TASKS"
```

**Output:** `Opus in task_test [main] | +156/-23 | 42% ctx | 2 tasks`

### Example 4: Python Implementation

```python
#!/usr/bin/env python3
import json
import sys
import os
import subprocess

data = json.load(sys.stdin)

model = data['model']['display_name']
current_dir = os.path.basename(data['workspace']['current_dir'])
context_pct = int(data['context_window']['used_percentage'])

# Get git branch
git_branch = ""
try:
    branch = subprocess.check_output(
        ['git', 'branch', '--show-current'],
        text=True, stderr=subprocess.DEVNULL
    ).strip()
    if branch:
        git_branch = f" | {branch}"
except:
    pass

print(f"[{model}] {current_dir}{git_branch} ({context_pct}%)")
```

## Tips & Best Practices

### Keep It Concise
Status line should fit on one line. Avoid clutter.

### Use Visual Indicators
- Emojis (if terminal supports): 📁, 🌿, ✓, ⟳
- ANSI colors for different information types
- Consistent color scheme

### Performance Matters
- Script runs every 300ms
- Cache expensive operations
- Avoid slow external commands

### Test Your Script
```bash
# Make executable
chmod +x ~/.claude/statusline.sh

# Test with mock data
echo '{
  "model": {"display_name": "Opus"},
  "workspace": {"current_dir": "/test/dir"},
  "context_window": {"used_percentage": 50},
  "cost": {"total_lines_added": 10, "total_lines_removed": 5}
}' | ~/.claude/statusline.sh
```

### Debug Tips
- Check script is executable
- Verify output goes to stdout (not stderr)
- Test jq queries in isolation
- Check `~/.claude/logs/` for errors

### Accessibility
Don't rely only on color:
```bash
# Good: Text labels
printf "CPU:15%% RAM:35%%"

# Less accessible: Only colored numbers
printf "\033[31m15\033[0m \033[32m35\033[0m"
```

## Disabling the Status Line

Remove the `statusLine` section from `settings.json` or set to an invalid type.

## Summary

- **Configure**: `/statusline` or `settings.json`
- **Script location**: `~/.claude/statusline.sh`
- **Data format**: JSON via stdin
- **Key fields**: model, context_window, cost, active_tasks
- **Output**: First line of stdout becomes status line
- **Colors**: ANSI escape codes supported
- **Update rate**: Every 300ms (rate limited)

## Next Steps

After mastering Status Line, explore:
- [Hook System](09_learn-hook-system.md) - Automate workflows with hooks
- [Subagent Chaining](07_learn-subagent-chaining.md) - Show active agents in status
