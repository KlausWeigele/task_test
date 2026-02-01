# Checkpoint Rewinding

## What is it?

**Checkpoints** are automatic snapshots of your code state in Claude Code. They function like a local "undo system" that lets you quickly return to any previous point in your session.

### How It Works
- Claude Code creates a snapshot **before every file change**
- Snapshots are session-specific (not global)
- They persist across session resumes
- Default retention: 30 days

### Key Benefit
You can pursue ambitious changes without fear of losing work. If something breaks, just rewind.

## Why use it?

- **Experiment freely**: Try different approaches without commitment
- **Quick recovery**: Undo broken changes instantly
- **Compare approaches**: Test multiple implementations
- **Safe refactoring**: Make large changes with a safety net
- **Iterative development**: Fast feedback loops with easy rollback

## Prerequisites

- Claude Code installed
- An active session with some changes

## Tutorial

### Step 1: Understand Automatic Checkpoints

Checkpoints are created automatically:

| Event | Checkpoint Created? |
|-------|---------------------|
| Before each file edit by Claude | ✅ Yes |
| Before each user prompt | ✅ Yes |
| Session end | ✅ Yes |
| Session resume | ✅ Preserved from before |

**Limitations**: Bash commands (`rm`, `mv`, `cp`) and external changes are NOT tracked.

### Step 2: Open the Rewind Menu

**Method 1: Keyboard shortcut (fastest)**
```
Esc + Esc  (press Escape twice)
```

**Method 2: Command**
```
/rewind
```

You'll see a list of checkpoints with timestamps and change previews.

### Step 3: Choose What to Rewind

The menu offers three options:

**A. Rewind Conversation Only**
- Resets chat history to earlier point
- Keeps current code unchanged
- Use when: Claude's response was wrong but code is fine

**B. Rewind Code Only**
- Reverts all file changes
- Keeps conversation history
- Use when: Code broke but conversation was useful

**C. Rewind Both (Conversation + Code)**
- Restores both to earlier state
- Complete reset to that point
- Use when: Want to try a completely different approach

### Step 4: Select a Checkpoint

Navigate the list and select the checkpoint you want. Changes take effect immediately.

### Step 5: Continue Working

After rewinding:
- You can explain what went wrong
- Ask Claude to try a different approach
- Your conversation context is preserved (if you kept it)

## Examples

### Example 1: Exploring Alternative Implementations

```
Scenario: Testing different architecture approaches

1. Claude implements Approach A
2. You test → doesn't perform well
3. Esc + Esc → Rewind code
4. "Let's try Approach B instead"
5. Claude implements Approach B
6. Compare and choose the better one
```

### Example 2: Recovering from Broken Refactor

```
Scenario: Large refactoring breaks tests

1. Claude makes extensive changes
2. Tests fail - something is broken
3. Esc + Esc → Rewind code
4. "The refactoring broke authentication. Let's be more careful about..."
5. Claude tries again with better approach
```

### Example 3: Iterative Feature Development

```
Scenario: Building a feature through iterations

1. Claude implements Version 1
2. You test and give feedback
3. Claude implements Version 2
4. Version 2 is worse than Version 1
5. /rewind → Go back to Version 1
6. "Let's modify Version 1 slightly instead..."
```

### Example 4: Safe Experimentation

```
Scenario: Trying experimental patterns

1. "Let's try using React Query for this"
2. Claude implements the change
3. Doesn't fit well with existing code
4. Esc + Esc → Rewind code
5. "Actually, let's stick with the current pattern"
```

## Tips & Best Practices

### Use Checkpoints Actively, Not Just for Errors

Don't wait for things to break. Use rewinding proactively:
- "Let me see how that looks... nope, rewind"
- "Try this pattern... interesting, but rewind and try another"

### Git is Your Partner, Not Replacement

```
Checkpoints: Local session undo (short-term)
Git: Permanent version history (long-term)

Workflow:
1. Work with Claude, use checkpoints to experiment
2. When satisfied → git commit
3. Checkpoints for experimentation, git for permanence
```

### Ask for Plans Before Big Changes

```
# Instead of:
> Refactor everything

# Better:
> Show me a plan for the refactoring first.
> We can proceed step by step so we can rewind if needed.
```

### Understand Limitations

**Works**: File edits by Claude
**Doesn't work**:
- Bash command effects (`rm`, `mv`, `cp`)
- External changes (other editors, git operations)

### Use Clear Prompts for Better Checkpoint Descriptions

```
# Vague (unclear checkpoint)
> Fix the code

# Clear (descriptive checkpoint)
> Fix the authentication bug in the login flow
```

### Multiple Rewinds Are Possible

You can rewind multiple times:
1. Rewind to Checkpoint C
2. Realize you went too far back
3. Open rewind menu again
4. Go to Checkpoint B (between A and C)

### Combine with Plan Mode

```
Workflow for safe large changes:

1. Shift+Tab twice → Enter Plan Mode
2. Claude creates a plan (read-only)
3. You approve the plan
4. Claude implements
5. If wrong → /rewind and try a different plan
```

### Session Resuming Preserves Checkpoints

```
Day 1: Work with Claude, create several checkpoints
       → Session ends

Day 2: claude --continue [session-id]
       → All Day 1 checkpoints still available
       → Can rewind to any point
```

## Summary

| Aspect | Details |
|--------|---------|
| **Automatic** | Created before every file change |
| **Access** | `Esc + Esc` or `/rewind` |
| **Options** | Rewind code, conversation, or both |
| **Retention** | 30 days by default |
| **Limitations** | Bash commands and external changes not tracked |
| **Best use** | Active experimentation, not just error recovery |

**Key takeaway**: Checkpoints are a safety net for bold experimentation. Use them proactively to try different approaches without fear.

## Next Steps

After mastering Checkpoint Rewinding, explore:
- [Plan Mode](01_learn-plan-mode.md) - Plan before implementing for fewer rewinds
- [Subagent Chaining](07_learn-subagent-chaining.md) - Isolate experimental work in subagents
