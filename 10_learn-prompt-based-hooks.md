# Prompt-Based Hooks

## What is it?

**Prompt-Based Hooks** are hooks that use LLM judgment to make decisions instead of fixed shell scripts. Instead of regex patterns or bash logic, you send the hook context to Claude for evaluation.

### Key Difference from Command Hooks

| Aspect | Command Hooks | Prompt Hooks |
|--------|---------------|--------------|
| **Execution** | Runs shell command | Calls Claude API |
| **Decision Making** | Regex, logic, scripting | AI reasoning |
| **Speed** | Instant (local) | 1-3 seconds (network) |
| **Capability** | Pattern matching | Context understanding |
| **Cost** | Zero | API token usage |

### When to Use Each

- **Command hooks**: Deterministic rules (block patterns, format files)
- **Prompt hooks**: Judgment calls (is this risky? is work complete?)
- **Agent hooks**: Complex verification (run tests, inspect multiple files)

## Why use it?

- **Context-aware decisions**: Evaluate changes semantically, not just by pattern
- **Multi-criteria checks**: Combine multiple factors in one decision
- **Dynamic evaluation**: Handle edge cases that resist simple rules
- **Task completion**: Verify all requested work is done before stopping

## Prerequisites

- Claude Code installed
- Understanding of the Hook System
- Familiarity with JSON configuration

## Tutorial

### Step 1: Understand Prompt Hook Structure

```json
{
  "hooks": {
    "EventName": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Evaluate this: $ARGUMENTS",
            "model": "claude-haiku-4-5-20251001",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

**Fields:**

| Field | Required | Description |
|-------|----------|-------------|
| `type` | Yes | Must be `"prompt"` |
| `prompt` | Yes | Prompt text; use `$ARGUMENTS` for input JSON |
| `model` | No | Model to use (default: Haiku) |
| `timeout` | No | Timeout in seconds (default: 30) |

### Step 2: Response Format

The LLM must return JSON:

```json
{
  "ok": true,
  "reason": "Optional explanation"
}
```

- `ok: true` = allow the action
- `ok: false` = block the action

### Step 3: Create a Stop Hook

Verify work is complete before Claude stops:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Analyze this conversation: $ARGUMENTS\n\nDetermine if:\n1. All user-requested tasks are complete\n2. Any errors need addressing\n3. Follow-up work is needed\n\nRespond with JSON: {\"ok\": true} to allow stopping, or {\"ok\": false, \"reason\": \"what remains\"}.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

### Step 4: Create a PreToolUse Hook

Evaluate safety of file edits:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Assess the risk of this edit: $ARGUMENTS\n\nConsider:\n- Is the file critical?\n- Are there better alternatives?\n- Is the change well-tested?\n\nRespond {\"ok\": true} if safe, or {\"ok\": false, \"reason\": \"why risky\"}.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

### Step 5: Supported Events

Prompt hooks work with these events:

- `PreToolUse` - Before a tool executes
- `PostToolUse` - After a tool completes
- `PermissionRequest` - When permission dialog appears
- `UserPromptSubmit` - When user submits a prompt
- `Stop` - When Claude finishes responding
- `SubagentStop` - When a subagent finishes

### Step 6: Use Different Models

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Complex evaluation: $ARGUMENTS",
            "model": "claude-opus-4-5-20251101",
            "timeout": 60
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Quick safety check: $ARGUMENTS",
            "model": "claude-haiku-4-5-20251001",
            "timeout": 20
          }
        ]
      }
    ]
  }
}
```

- **Haiku**: Fast, cheap - use for simple yes/no decisions
- **Sonnet**: Balanced - use for moderate complexity
- **Opus**: Powerful - use for nuanced analysis

## Examples

### Example 1: Task Completion Check

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Check if Claude should stop: $ARGUMENTS\n\nReview:\n1. Are all requested tasks done?\n2. Are there open issues?\n3. Does user need to review anything?\n\nRespond {\"ok\": true, \"reason\": \"ready\"} or {\"ok\": false, \"reason\": \"what's left\"}.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

### Example 2: Bash Command Safety

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Is this bash command safe? $ARGUMENTS\n\nCheck for:\n1. Destructive operations (rm -rf, DROP TABLE)\n2. Credential leaks\n3. Environment pollution\n\nRespond {\"ok\": true, \"reason\": \"safe\"} or {\"ok\": false, \"reason\": \"why unsafe\"}.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

### Example 3: Code Quality Gate

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Is this code change well-reasoned? $ARGUMENTS\n\nCheck:\n1. Does it match project conventions?\n2. Are critical files protected?\n3. Is testing needed?\n\nRespond {\"ok\": true} or {\"ok\": false, \"reason\": \"issues\"}.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

### Example 4: Permission Auto-Answer

```json
{
  "hooks": {
    "PermissionRequest": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Should this permission be granted? $ARGUMENTS\n\nEvaluate safety and necessity.\n\nRespond {\"ok\": true} to grant or {\"ok\": false, \"reason\": \"why denied\"}."
          }
        ]
      }
    ]
  }
}
```

### Example 5: Complete Project Configuration

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Evaluate bash command safety: $ARGUMENTS\n\n1. Modifies production data?\n2. Could leak credentials?\n3. Safer alternative exists?\n\nRespond {\"ok\": true, \"reason\": \"safe\"} or {\"ok\": false, \"reason\": \"why unsafe\"}.",
            "timeout": 30
          }
        ]
      },
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Is this code change reasonable? $ARGUMENTS\n\n1. Matches project conventions?\n2. Critical files protected?\n3. Testing needed?\n\nRespond {\"ok\": true} or {\"ok\": false, \"reason\": \"issues\"}.",
            "timeout": 30
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "prompt",
            "prompt": "Should Claude stop now? $ARGUMENTS\n\n1. All tasks done?\n2. Open issues?\n3. User review needed?\n\nRespond {\"ok\": true, \"reason\": \"ready\"} or {\"ok\": false, \"reason\": \"what's left\"}.",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

## Agent Hooks

For more complex verification that needs tools:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "agent",
            "prompt": "Verify all unit tests pass. Run the test suite and check results. $ARGUMENTS",
            "timeout": 120
          }
        ]
      }
    ]
  }
}
```

Agent hooks can:
- Run tools (Bash, Read, etc.)
- Perform multi-step verification
- Have longer timeouts

## Tips & Best Practices

### Performance Optimization

1. **Use Haiku for simple decisions**: Fast, cheap
2. **Use Opus only for complex reasoning**: Accurate but slower
3. **Set appropriate timeouts**: 30s for Haiku, 60s for Opus

### Prompt Engineering

1. **Be explicit about JSON format**:
   ```
   Always respond with ONLY valid JSON: {"ok": true/false, "reason": "..."}
   ```

2. **Include decision criteria**:
   ```
   Consider:
   1. File criticality
   2. Test coverage
   3. Project conventions
   ```

3. **Use $ARGUMENTS strategically**:
   ```
   Evaluate this: $ARGUMENTS
   ```

### Security Considerations

- Don't put secrets in prompts
- Monitor costs with `/cost` command
- Test prompts in isolation first

### Avoid Infinite Loops

For Stop hooks, check for recursion:
```
If stop_hook_active is true in $ARGUMENTS, respond {"ok": true} immediately.
```

### Combine with Command Hooks

```json
{
  "PreToolUse": [
    {
      "matcher": "Write",
      "hooks": [
        {
          "type": "prompt",
          "prompt": "Is this safe to write? $ARGUMENTS"
        },
        {
          "type": "command",
          "command": "npx prettier --check"
        }
      ]
    }
  ]
}
```

### Debug Mode

Enable verbose mode (`Ctrl+O`) to see hook execution:
```
[Hook] Stop hook evaluating...
[Hook] LLM response: {"ok": false, "reason": "tasks incomplete"}
```

## Permission System Interaction

- **Prompt hook says OK + permission mode allows**: Action proceeds
- **Prompt hook says NO**: Action blocked (security first)
- **In bypassPermissions mode**: Prompt hooks still fire and can block

## Cost Considerations

Each prompt hook call uses API tokens:
- Monitor with `/cost` command
- Use sparingly for frequently-fired events
- Haiku is cheapest for simple decisions

## Summary

| Aspect | Details |
|--------|---------|
| **Type** | `"prompt"` in hook config |
| **Response** | `{"ok": true/false, "reason": "..."}` |
| **Default model** | Haiku (fast, cheap) |
| **Default timeout** | 30 seconds |
| **Best for** | Context-aware, nuanced decisions |
| **Events** | PreToolUse, PostToolUse, Stop, PermissionRequest, etc. |

**Key takeaway**: Prompt-based hooks bring AI judgment to your workflow automation. Use them for decisions that require context understanding rather than pattern matching.

## Next Steps

After mastering Prompt-Based Hooks, explore:
- [Hook System](09_learn-hook-system.md) - Full hook system reference
- [Subagent Chaining](07_learn-subagent-chaining.md) - Complex multi-agent workflows
