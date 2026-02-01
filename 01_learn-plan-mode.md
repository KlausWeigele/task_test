# Plan Mode

## What is it?

**Plan Mode** is a read-only permission mode that allows Claude to safely analyze and explore your codebase before making any changes. It separates the discovery and planning phases from execution, giving you time to understand impact before committing to changes.

### Core Characteristics
- Claude can read files and perform search operations
- Claude **cannot** make direct edits to files
- Plans are created through analysis and can be edited before execution
- Perfect for complex refactoring, architectural changes, or exploring unfamiliar codebases

### Mode Comparison

| Mode | Can Read | Can Edit | Requires Approval |
|------|----------|----------|-------------------|
| **Normal Mode** | Yes | Yes | Per edit |
| **Auto-Accept Mode** | Yes | Yes | No (auto-approves) |
| **Plan Mode** | Yes | No | Not applicable |

## Why use it?

- **Safety first**: Understand implications before making changes
- **Complex refactoring**: Plan multi-file changes before execution
- **Code exploration**: Learn unfamiliar codebases without risk
- **Risk assessment**: Identify potential issues before they happen
- **Team alignment**: Review and approve plans before implementation

## Prerequisites

- Claude Code installed and configured
- A project to work with
- Basic familiarity with Claude Code's interactive mode

## Tutorial

### Step 1: Enter Plan Mode

You have several options:

**Option A: Start a new session in Plan Mode**
```bash
claude --permission-mode plan
```

**Option B: Toggle during an active session**
Press **Shift+Tab** twice to cycle to Plan Mode. You'll see `⏸ plan mode on` in the footer.

**Option C: Set as default in settings**
Edit `~/.claude/settings.json`:
```json
{
  "permissions": {
    "defaultMode": "plan"
  }
}
```

### Step 2: Request Analysis

Once in Plan Mode, ask Claude to analyze your codebase:

```
> I need to refactor our authentication system to use OAuth2.
> Create a detailed migration plan.
```

Claude will:
1. Explore all authentication-related files
2. Identify dependencies and impact areas
3. Propose a phased approach
4. Create a step-by-step plan

### Step 3: Refine the Plan

Ask clarifying questions:
```
> What about backward compatibility?
> How should we handle existing sessions?
> What are the potential risks?
```

Claude refines the plan with your feedback.

### Step 4: Edit the Plan Directly

Press **Ctrl+G** to open the plan in your default editor:
- Remove unnecessary steps
- Reorder priorities
- Add notes or clarifications
- Save and return to Claude Code

### Step 5: Approve and Execute

Once satisfied, approve the plan:
```
> Let's proceed with the plan
```

Claude may ask you to switch modes. Use **Shift+Tab** to change to Normal or Auto-Accept Mode for implementation.

### Step 6: Exit Plan Mode

- Press **Shift+Tab** to cycle back to Normal Mode
- Or exit the session with `Ctrl+C` or `/exit`

## Examples

### Example 1: Planning a Complex Refactor

```bash
claude --permission-mode plan
```

```
User: I need to refactor our authentication system to use OAuth2.

Claude: [Explores files, maps dependencies, proposes approach]

User: What about database migrations?

Claude: [Adds migration strategy to plan]

User: (Ctrl+G to edit plan, then save)

User: Let's proceed with the plan
```

### Example 2: Exploring an Unfamiliar Codebase

```bash
cd /path/to/new-project
claude --permission-mode plan
```

```
User: Give me a comprehensive overview of this codebase
      and create a plan for adding OAuth2 support
```

You get understanding first, changes later.

### Example 3: Multi-Feature Planning

```bash
claude --permission-mode plan -p "Plan implementation of:
user profiles, notifications, and activity tracking"
```

Claude creates a unified plan showing dependencies and recommended order.

## Tips & Best Practices

### Be Specific in Your Initial Request
```
# Good
> Refactor the payment processing module to support multiple gateways
> (Stripe, PayPal, Square) while maintaining backward compatibility.

# Avoid
> Refactor the payment stuff
```

### Use Ctrl+G to Edit Plans
Direct plan editing prevents wasted work and ensures alignment.

### Ask for Risk Assessment
```
> What are the potential risks with this approach?
> Which parts are most error-prone?
```

### Reference Specific Files
```
> Create a plan to refactor @src/auth/login.ts and @src/auth/logout.ts
```

### Combine with Extended Thinking
Enable thinking for complex planning sessions to get deeper analysis.

## Summary

- **Plan Mode** = read-only exploration and planning
- **Enter**: `Shift+Tab` (twice) or `--permission-mode plan`
- **Edit plans**: `Ctrl+G`
- **Exit**: `Shift+Tab` to cycle back
- Use for complex changes, unfamiliar codebases, and risk assessment

## Next Steps

After mastering Plan Mode, explore:
- [Extended Thinking](02_learn-extended-thinking.md) - For deeper reasoning during planning
- [Checkpoint Rewinding](06_learn-checkpoint-rewinding.md) - To experiment with different approaches
