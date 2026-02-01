# Headless Mode

## What is it?

**Headless Mode** (also called the Agent SDK CLI) is a non-interactive way to run Claude Code programmatically. Instead of the interactive REPL where you chat with Claude, headless mode lets you:

- Send a single prompt and get a response
- Pipe content into Claude
- Integrate Claude into scripts, CI/CD pipelines, and automation
- Get structured, machine-parseable output (JSON)

Claude operates **autonomously**: you provide a prompt, Claude decides which tools to use and how to solve the problem, then returns the result.

## Why use it?

- **CI/CD Integration**: Automated code review, test fixes, documentation
- **Scripting**: Batch processing, automated refactoring
- **Pipelines**: Chain Claude with other tools
- **Automation**: Scheduled tasks, webhooks, triggers
- **Cost tracking**: Programmatic access to token usage

## Prerequisites

- Claude Code CLI installed
- Basic shell scripting knowledge
- `jq` installed for JSON parsing (recommended)

## Tutorial

### Step 1: Basic Headless Query

The primary flag is `-p` (or `--print`):

```bash
claude -p "Summarize this project"
```

This runs the query and outputs the response as text.

### Step 2: Get JSON Output

For machine parsing, use `--output-format json`:

```bash
claude -p "Summarize this project" --output-format json
```

Response structure:
```json
{
  "result": "The text response from Claude",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "usage": {
    "input_tokens": 1234,
    "output_tokens": 567
  },
  "stop_reason": "end_turn"
}
```

### Step 3: Pipe Content to Claude

```bash
# Analyze a file
cat logs.txt | claude -p "Analyze these logs for errors"

# Review git changes
git diff | claude -p "Review these changes for issues"

# Process command output
npm test 2>&1 | claude -p "Explain these test failures"
```

### Step 4: Control Tool Permissions

Auto-approve specific tools for automation:

```bash
claude -p "Fix failing tests" \
  --allowedTools "Bash,Read,Edit" \
  --output-format json
```

Use pattern matching for precise control:
```bash
claude -p "Create commits" \
  --allowedTools "Bash(git diff *),Bash(git commit *)" \
  --output-format json
```

### Step 5: Continue Conversations

```bash
# Get session ID from first call
session_id=$(claude -p "Analyze database schema" --output-format json | jq -r '.session_id')

# Continue the conversation
claude -p "Now identify performance issues" --resume "$session_id" --output-format json
```

### Step 6: Set Limits

```bash
# Limit API costs
claude -p "Analyze large codebase" --max-budget-usd 5.00

# Limit agentic turns (prevent infinite loops)
claude -p "Fix bugs" --max-turns 5
```

### Step 7: Streaming Output

For real-time token output:

```bash
claude -p "Write code" --output-format stream-json --verbose --include-partial-messages
```

Parse streaming with jq:
```bash
claude -p "Write a poem" --output-format stream-json --include-partial-messages | \
  jq -rj 'select(.type == "stream_event" and .event.delta.type? == "text_delta") | .event.delta.text'
```

## Examples

### Example 1: Automated Code Review (GitHub Actions)

```bash
#!/bin/bash
gh pr diff "$1" | claude -p \
  --append-system-prompt "Review for security and performance issues" \
  --output-format json | jq -r '.result'
```

### Example 2: Commit Message Generation

```bash
claude -p "Look at staged changes and create a commit message" \
  --allowedTools "Bash(git diff *),Bash(git log *),Bash(git status *)" \
  --output-format json | jq -r '.result'
```

### Example 3: Documentation Generation

```bash
claude -p "Generate comprehensive documentation for this codebase" \
  --allowedTools "Read,Bash(find *)" \
  --output-format json > docs.json
```

### Example 4: Structured Data Extraction

```bash
claude -p "Extract all function names from src/**/*.py" \
  --json-schema '{"type":"object","properties":{"functions":{"type":"array","items":{"type":"string"}}},"required":["functions"]}' \
  --output-format json | jq '.structured_output.functions'
```

### Example 5: Python Integration

```python
import subprocess
import json

def run_claude(prompt, output_format='json'):
    result = subprocess.run(
        ['claude', '-p', prompt, '--output-format', output_format],
        capture_output=True,
        text=True
    )
    return json.loads(result.stdout)

response = run_claude("Summarize this codebase")
print(response['result'])
print(f"Tokens used: {response['usage']['input_tokens']}")
```

## Tips & Best Practices

### Auto-Approve Only Necessary Tools
```bash
# Good: Minimal permissions
claude -p "Fix tests" --allowedTools "Bash,Read,Edit"

# Bad: Too permissive
claude -p "Fix tests" --allowedTools "*"
```

### Set Cost Limits for CI/CD
```bash
claude -p "Analyze codebase" --max-budget-usd 10.00
```

### Use --verbose for Debugging
```bash
claude -p "Review code" --verbose --output-format json
```

### Customize System Prompt
```bash
# Append to system prompt
claude -p "Review for vulnerabilities" \
  --append-system-prompt "Focus on OWASP Top 10 issues"

# Or replace entirely
claude -p "Optimize code" \
  --system-prompt "You are a performance engineer"
```

### Parse Output Safely
```bash
#!/bin/bash
response=$(claude -p "Analyze code" --output-format json)
result=$(echo "$response" | jq -r '.result // empty')

if [ -z "$result" ]; then
  echo "No result received"
  exit 1
fi
```

### Store Session IDs for Audit Trails
```bash
#!/bin/bash
log_claude() {
  local prompt="$1"
  local timestamp=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

  response=$(claude -p "$prompt" --output-format json)
  session_id=$(echo "$response" | jq -r '.session_id')

  echo "$timestamp | $session_id | $prompt" >> ~/.claude/audit.log
  echo "$response"
}
```

## CLI Reference

| Flag | Purpose | Example |
|------|---------|---------|
| `-p, --print` | Run non-interactively | `claude -p "query"` |
| `--output-format` | Output: text, json, stream-json | `--output-format json` |
| `--allowedTools` | Auto-approve tools | `--allowedTools "Bash,Read"` |
| `-c, --continue` | Resume most recent session | `claude -c -p "next"` |
| `-r, --resume` | Resume specific session | `--resume "session-id"` |
| `--append-system-prompt` | Add custom instructions | `--append-system-prompt "..."` |
| `--max-turns` | Limit agentic iterations | `--max-turns 5` |
| `--max-budget-usd` | Stop if cost exceeds limit | `--max-budget-usd 5.00` |
| `--verbose` | Show detailed output | `--verbose` |

## Summary

- **Primary flag**: `-p` for non-interactive execution
- **JSON output**: `--output-format json` for parsing
- **Pipe input**: `cat file | claude -p "analyze"`
- **Control permissions**: `--allowedTools`
- **Continue sessions**: `--resume "session-id"`
- **Set limits**: `--max-budget-usd`, `--max-turns`

## Next Steps

After mastering Headless Mode, explore:
- [Hook System](09_learn-hook-system.md) - Automate workflows with lifecycle hooks
- [Subagent Chaining](07_learn-subagent-chaining.md) - Delegate tasks to specialized agents
