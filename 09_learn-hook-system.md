# Hook System

## What is it?

**Hooks** are user-defined shell commands or LLM prompts that execute automatically at specific points in Claude Code's lifecycle. Instead of relying on Claude to remember tasks like formatting code or validating commands, hooks deterministically enforce these actions.

### Key Principles
- **Deterministic execution**: Hooks always run when conditions are met
- **Lifecycle-based**: Fire at specific points (before edits, after commands, etc.)
- **Flexible control**: Can allow, deny, block, or modify actions
- **Multiple types**: Shell commands, LLM prompts, or full subagents

## Why use it?

- **Auto-formatting**: Format code after every edit
- **Safety guards**: Block dangerous commands
- **Notifications**: Alert when Claude needs input
- **File protection**: Prevent edits to critical files
- **Environment setup**: Configure variables at session start
- **Validation**: Check outputs before allowing them

## Prerequisites

- Claude Code installed
- Basic shell scripting knowledge
- Understanding of JSON
- `jq` installed for JSON parsing

## Tutorial

### Step 1: Understand Hook Events

Claude Code provides 12 hook events:

| Event | Fires When | Can Block? |
|-------|-----------|-----------|
| **SessionStart** | Session begins/resumes | No |
| **UserPromptSubmit** | User submits a prompt | Yes |
| **PreToolUse** | Before a tool executes | Yes |
| **PermissionRequest** | Permission dialog appears | Yes |
| **PostToolUse** | Tool completes successfully | No |
| **PostToolUseFailure** | Tool execution fails | No |
| **Notification** | Notification sent | No |
| **SubagentStart** | Subagent spawns | No |
| **SubagentStop** | Subagent finishes | Yes |
| **Stop** | Claude finishes responding | Yes |
| **PreCompact** | Before context compaction | No |
| **SessionEnd** | Session terminates | No |

### Step 2: Create Your First Hook

Add to `.claude/settings.json` in your project:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r '.tool_input.file_path' | xargs npx prettier --write"
          }
        ]
      }
    ]
  }
}
```

This auto-formats files after every edit with Prettier.

### Step 3: Understand Hook Structure

```json
{
  "hooks": {
    "EventName": [
      {
        "matcher": "ToolName",  // Optional: regex pattern
        "hooks": [
          {
            "type": "command",   // command, prompt, or agent
            "command": "script"  // Shell command to run
          }
        ]
      }
    ]
  }
}
```

### Step 4: Write a Hook Script

Create `.claude/hooks/protect-files.sh`:

```bash
#!/bin/bash
INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')

# Protected file patterns
PROTECTED=(".env" ".env.local" ".git/" "package-lock.json")

for pattern in "${PROTECTED[@]}"; do
  if [[ "$FILE_PATH" == *"$pattern"* ]]; then
    echo "Blocked: Cannot modify $FILE_PATH" >&2
    exit 2  # Exit code 2 = block the action
  fi
done

exit 0  # Exit code 0 = allow the action
```

Make it executable:
```bash
chmod +x .claude/hooks/protect-files.sh
```

Configure in settings:
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/protect-files.sh"
          }
        ]
      }
    ]
  }
}
```

### Step 5: Exit Codes

| Code | Meaning | Effect |
|------|---------|--------|
| **0** | Success | Action proceeds |
| **2** | Blocking error | Action blocked, stderr shown |
| **Other** | Non-blocking error | Warning shown, action proceeds |

### Step 6: Environment Variables

Available in hook scripts:

| Variable | Description |
|----------|-------------|
| `$CLAUDE_PROJECT_DIR` | Absolute project path |
| `$CLAUDE_ENV_FILE` | File to append exports (SessionStart only) |
| `$CLAUDE_CODE_REMOTE` | "true" in web, unset locally |

## Examples

### Example 1: Auto-Format Code

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r '.tool_input.file_path' | xargs npx prettier --write"
          }
        ]
      }
    ]
  }
}
```

### Example 2: Block Dangerous Commands

Script `.claude/hooks/block-dangerous.sh`:
```bash
#!/bin/bash
INPUT=$(cat)
COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command')

if echo "$COMMAND" | grep -qE 'rm -rf|DROP TABLE|--force'; then
  echo "Blocked: destructive command detected" >&2
  exit 2
fi

exit 0
```

Config:
```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-dangerous.sh"
          }
        ]
      }
    ]
  }
}
```

### Example 3: Desktop Notifications

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "*",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude needs attention\" with title \"Claude Code\"'"
          }
        ]
      }
    ]
  }
}
```

### Example 4: Environment Setup

Script `.claude/hooks/setup-env.sh`:
```bash
#!/bin/bash
if [ -n "$CLAUDE_ENV_FILE" ]; then
  echo 'export NODE_ENV=development' >> "$CLAUDE_ENV_FILE"
  echo 'export DEBUG=true' >> "$CLAUDE_ENV_FILE"
fi

echo "Environment configured."
exit 0
```

Config:
```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/setup-env.sh"
          }
        ]
      }
    ]
  }
}
```

### Example 5: Complete Project Setup

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|resume",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/setup-env.sh"
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/protect-files.sh"
          }
        ]
      },
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/validate-bash.sh"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r '.tool_input.file_path' | xargs npx prettier --write"
          }
        ]
      }
    ],
    "Notification": [
      {
        "matcher": "permission_prompt",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Permission needed\" with title \"Claude\"'"
          }
        ]
      }
    ]
  }
}
```

## Tips & Best Practices

### Use Absolute Paths
```bash
# Good: Uses environment variable
"command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/script.sh"

# Bad: Relative path may fail
"command": "./hooks/script.sh"
```

### Always Quote Variables
```bash
# Safe from word splitting
rm "\"$file_path\""
```

### Make Scripts Executable
```bash
chmod +x .claude/hooks/*.sh
```

### Test Scripts Manually
```bash
echo '{"tool_name":"Bash","tool_input":{"command":"ls"}}' | ./my-hook.sh
echo $?  # Check exit code
```

### Security Considerations
- Validate and sanitize all inputs
- Block path traversal attempts
- Protect sensitive files
- Don't expose secrets in error messages

### View Configured Hooks
```
/hooks
```
Opens interactive menu to see all hooks.

### Debug with Verbose Mode
Press **Ctrl+O** to see hook execution output.

### Limitations
- Default timeout: 10 minutes (configurable)
- `PostToolUse` cannot undo actions
- `PermissionRequest` doesn't fire in headless mode
- Hooks cannot trigger slash commands

## Hook Configuration Scopes

| Location | Scope |
|----------|-------|
| `~/.claude/settings.json` | All your projects |
| `.claude/settings.json` | Single project (shareable) |
| `.claude/settings.local.json` | Single project (gitignored) |
| Skill/Agent frontmatter | When component active |

## Summary

| Aspect | Details |
|--------|---------|
| **Config location** | `.claude/settings.json` |
| **Script location** | `.claude/hooks/*.sh` |
| **Exit code 0** | Allow action |
| **Exit code 2** | Block action |
| **Key events** | PreToolUse, PostToolUse, SessionStart |
| **View hooks** | `/hooks` command |
| **Debug** | Ctrl+O for verbose mode |

## Next Steps

After mastering the Hook System, explore:
- [Prompt-Based Hooks](10_learn-prompt-based-hooks.md) - LLM-powered decision making
- [Subagent Chaining](07_learn-subagent-chaining.md) - Add hooks to custom agents
