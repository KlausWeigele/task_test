# Extended Thinking

## What is it?

**Extended Thinking** allows Claude to allocate a portion of its output tokens to internal reasoning before generating a final response. Instead of jumping straight to an answer, Claude thinks through the problem step-by-step, exploring multiple approaches, analyzing edge cases, and self-correcting mistakes.

### How It Works
- Claude creates `thinking` content blocks containing internal reasoning
- This reasoning is separate from the final response text
- The thinking process is visible in verbose mode (Ctrl+O)
- Claude incorporates insights from reasoning into the final answer
- You pay for all thinking tokens used

## Why use it?

- **Complex architectural decisions**: Design system refactors, major code structure changes
- **Challenging bugs**: Tricky race conditions, memory leaks, hard-to-reproduce issues
- **Multi-step planning**: Breaking down complex features into implementation phases
- **Evaluating tradeoffs**: Weighing different technical approaches
- **Mathematical/logical analysis**: Complex algorithms, edge case analysis
- **Security analysis**: Deep security vulnerabilities, complex logic flaws

### When NOT to use it
- Simple refactoring or formatting tasks
- Basic code explanations
- Straightforward bug fixes with clear error messages
- File reading/writing tasks
- Quick boilerplate generation

## Prerequisites

- Claude Code installed
- Understanding of token costs (thinking uses additional tokens)
- Familiarity with verbose mode

## Tutorial

### Step 1: Enable Extended Thinking

**Option A: Toggle for current session**
```
Press Option+T (macOS) or Alt+T (Windows/Linux)
```

**Option B: Set as global default**
```bash
claude
> /config
# Toggle thinking mode from the menu
```

Or edit `~/.claude/settings.json`:
```json
{
  "alwaysThinkingEnabled": true
}
```

### Step 2: View Thinking Output

Press **Ctrl+O** to toggle verbose mode and see Claude's internal reasoning:

```
[Gray italic text showing Claude's thinking process]
Let me analyze this step by step...

1. First, I need to understand the current architecture
2. Then identify the pain points
3. Finally, propose a solution

[End of thinking - Final response in normal text]
```

### Step 3: Set a Thinking Budget

Control how many tokens Claude can use for reasoning:

```bash
# Limit thinking to 10,000 tokens
export MAX_THINKING_TOKENS=10000
claude
```

**Budget Recommendations:**

| Task Type | Suggested Budget | Rationale |
|-----------|------------------|-----------|
| Simple analysis | 1-5k tokens | Fast response, minimal reasoning |
| Medium complexity | 10-16k tokens | Good balance |
| Complex problems | 20-31k tokens | Deep analysis |
| Very large problems | 32k+ | Use batch processing |

### Step 4: Monitor Costs

Check token usage including thinking:
```
/cost
```

### Step 5: Toggle Off When Not Needed

```
Press Option+T / Alt+T again to disable
```

Or use `/toggle thinking` in the session.

## Examples

### Example 1: Complex Refactor Planning

```bash
claude --model opus
> Option+T  # Enable thinking
> I need to refactor our authentication system to use OAuth2
> Ctrl+O    # View the reasoning
```

Claude thinks through:
- Current architecture analysis
- Multiple implementation approaches
- Backward compatibility considerations
- Migration risks

### Example 2: Debugging a Difficult Issue

```bash
claude
> Option+T  # Enable thinking
> Here's the error: [paste stack trace]
> Ctrl+O    # View step-by-step analysis
```

Claude systematically:
- Analyzes the stack trace
- Forms hypotheses
- Eliminates possibilities
- Identifies root cause

### Example 3: Security Analysis

```bash
claude --model opus
> /config  # Enable thinking globally
> Review this authentication module for security issues
> Ctrl+O   # See detailed security analysis
```

## Tips & Best Practices

### Start with Minimum Budgets
Begin at 1-5k tokens and increase only if needed.

### Monitor Token Usage
Use `/cost` command to track thinking token consumption.

### Use for Bottlenecks Only
Don't enable for every interaction - reserve for complex problems.

### Provide Clear Context
Better context reduces thinking needed:
```
# Good
> Debug this authentication error. The user reports login
> fails after password reset. Here's the stack trace: [...]

# Less effective
> Fix auth bug
```

### Best Model for Thinking
Use `/model opus` when doing critical thinking work - Opus excels at deep reasoning.

### Follow Up Specifically
```
> That's good, but also consider rate limiting implications
```
Uses thinking more efficiently than restarting from scratch.

## Summary

| Aspect | Details |
|--------|---------|
| **Enable** | `Option+T` / `Alt+T` |
| **View thinking** | `Ctrl+O` (verbose mode) |
| **Configure** | `/config` or `alwaysThinkingEnabled` setting |
| **Budget** | `MAX_THINKING_TOKENS=10000` env var |
| **Check costs** | `/cost` command |
| **Best model** | Opus for complex reasoning |

**Key takeaway**: Extended Thinking transforms how you work with Claude Code on complex problems. Enable it for hard problems, disable for routine tasks.

## Next Steps

After mastering Extended Thinking, explore:
- [Plan Mode](01_learn-plan-mode.md) - Combine with thinking for thorough planning
- [Subagent Chaining](07_learn-subagent-chaining.md) - Delegate complex reasoning tasks
