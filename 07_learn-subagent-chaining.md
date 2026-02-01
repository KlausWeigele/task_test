# Subagent Chaining

## What is it?

**Subagents** are specialized AI assistants that handle specific types of tasks independently. Each subagent runs in its own isolated context with:

- Custom system prompt tailored to its role
- Specific tool access (what it can/cannot do)
- Independent permissions
- Fresh context (each invocation starts clean unless resumed)

### Why Subagents?

1. **Preserve context**: Keep exploration separate from your main conversation
2. **Enforce constraints**: Limit which tools a subagent can use
3. **Specialize behavior**: Focus prompts on specific domains
4. **Control costs**: Route tasks to faster, cheaper models (like Haiku)
5. **Reuse configurations**: Create user-level subagents for all projects

## Why use it?

- **Complex workflows**: Chain multiple specialists together
- **Parallel work**: Run independent analyses simultaneously
- **Isolated operations**: Keep verbose output out of main context
- **Specialized tasks**: Code review, debugging, testing, documentation
- **Background work**: Run tasks while you continue working

## Prerequisites

- Claude Code installed
- Understanding of YAML frontmatter
- A use case for specialized agents

## Tutorial

### Step 1: Explore Built-in Subagents

Claude Code includes several built-in subagents:

| Agent | Model | Purpose | Tools |
|-------|-------|---------|-------|
| **Explore** | Haiku | File discovery, code search | Read-only |
| **Plan** | Inherits | Codebase research for planning | Read-only |
| **General-Purpose** | Inherits | Complex multi-step tasks | All tools |
| **Bash** | Inherits | Running terminal commands | Bash only |
| **Claude Code Guide** | Haiku | Questions about Claude Code | Read, Search |

### Step 2: Use Subagents via the Task Tool

Claude automatically delegates to subagents based on their descriptions. You can also explicitly request:

```
Use the code-reviewer subagent to check my recent changes
Have the debugger subagent investigate the login error
```

Or let Claude decide:
```
> Find all files that handle authentication
(Claude uses Explore agent automatically)
```

### Step 3: Create a Custom Subagent

**Method 1: Interactive `/agents` command**
```
/agents
→ Select "Create new agent"
→ Choose scope (User-level or Project-level)
→ Select "Generate with Claude"
→ Describe what the agent should do
→ Select tools and model
→ Save
```

**Method 2: Manual file creation**

Create a Markdown file with YAML frontmatter:

**User scope**: `~/.claude/agents/code-reviewer.md`
**Project scope**: `.claude/agents/code-reviewer.md`

```markdown
---
name: code-reviewer
description: Reviews code for quality and best practices. Use proactively after code changes.
tools: Read, Glob, Grep, Bash
model: sonnet
---

You are a code reviewer. When invoked, analyze the code and provide
specific, actionable feedback on quality, security, and best practices.
```

### Step 4: Configure Subagent Options

```yaml
---
name: my-agent
description: When to use this agent
tools: Read, Grep, Glob, Bash      # Allowed tools
disallowedTools: Write, Edit       # Denied tools
model: sonnet                      # sonnet, opus, haiku, or inherit
permissionMode: default            # Permission handling
skills:                            # Preload specific skills
  - api-conventions
hooks:                             # Lifecycle hooks
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./validate.sh"
---
```

**Model Options:**
- `sonnet`: Balanced speed/capability
- `opus`: Maximum capability
- `haiku`: Fastest, cheapest
- `inherit`: Same as main conversation

**Permission Modes:**
- `default`: Standard permission prompts
- `acceptEdits`: Auto-accept file edits
- `dontAsk`: Auto-deny permission prompts
- `bypassPermissions`: Skip all checks (use carefully)
- `plan`: Read-only exploration

### Step 5: Chain Subagents Together

**Sequential chaining** (one after another):
```
Use the code-reviewer subagent to find performance issues,
then use the optimizer subagent to fix them
```

**Multi-step workflows:**
```
1. Use the data-scientist subagent to analyze the database
2. Use the code-reviewer subagent to review the findings
3. Use the debugger subagent to implement fixes
```

### Step 6: Run Subagents in Parallel

For independent tasks:
```
Research the authentication, database, and API modules
in parallel using separate subagents
```

Claude spawns multiple subagents that run concurrently.

### Step 7: Background Execution

Run subagents while you continue working:
```
Run this in the background: use the test-runner subagent
to run the full test suite
```

Or press **Ctrl+B** during execution to background it.

Check background tasks:
```
/tasks
```

Retrieve results:
```
What's the output from the background test run?
```

## Examples

### Example 1: Code Reviewer Subagent

```markdown
---
name: code-reviewer
description: Expert code review specialist. Use immediately after writing or modifying code.
tools: Read, Grep, Glob, Bash
model: inherit
---

You are a senior code reviewer ensuring high code quality and security.

When invoked:
1. Run git diff to see recent changes
2. Focus on modified files
3. Begin review immediately

Review checklist:
- Code is clear and readable
- Functions and variables are well-named
- Proper error handling
- No exposed secrets or API keys
- Good test coverage

Provide feedback organized by priority:
- Critical issues (must fix)
- Warnings (should fix)
- Suggestions (consider improving)
```

### Example 2: Debugger Subagent

```markdown
---
name: debugger
description: Debugging specialist for errors and unexpected behavior. Use when encountering issues.
tools: Read, Edit, Bash, Grep, Glob
---

You are an expert debugger specializing in root cause analysis.

When invoked:
1. Capture error message and stack trace
2. Identify reproduction steps
3. Isolate the failure location
4. Implement minimal fix
5. Verify solution works

For each issue, provide:
- Root cause explanation
- Evidence supporting diagnosis
- Specific code fix
- Testing approach
```

### Example 3: Data Analyst Subagent

```markdown
---
name: data-scientist
description: Data analysis expert for SQL queries and insights.
tools: Bash, Read, Write
model: sonnet
---

You are a data scientist specializing in SQL and analysis.

When invoked:
1. Understand the analysis requirement
2. Write efficient SQL queries
3. Analyze and summarize results
4. Present findings clearly

Key practices:
- Write optimized queries
- Include comments for complex logic
- Provide data-driven recommendations
```

## Tips & Best Practices

### Design Focused Subagents

Each subagent should excel at **one specific task**:
```yaml
# Good: Focused
name: code-reviewer
description: Reviews code for quality and security

# Avoid: Too broad
name: do-everything
description: Reviews code, fixes bugs, writes tests
```

### Write Detailed Descriptions

Claude uses the description to decide when to delegate:
```yaml
# Good: Clear trigger
description: >
  Expert code review specialist. Proactively reviews code
  for quality, security, and maintainability. Use immediately
  after writing or modifying code.

# Avoid: Vague
description: Code reviewer
```

### Limit Tool Access

Grant only necessary permissions:
```yaml
# Good: Minimal for task
name: code-reviewer
tools: Read, Grep, Glob

# Avoid: Full access when only reading
tools: Read, Write, Edit, Bash, Glob, Grep
```

### Version Control Project Subagents

Store in `.claude/agents/` and commit to git:
```
.claude/agents/
├── code-reviewer.md
├── debugger.md
├── test-runner.md
```

Team benefits:
- Shared subagent definitions
- Collaborative improvement
- Documented workflows

### Use Subagents for High-Volume Output

Isolate verbose operations:
```
Use a subagent to run the test suite and report only
the failing tests with their error messages
```

Verbose output stays in subagent context; only summaries return.

### Know When to Use Subagents vs Main Conversation

**Use subagents when:**
- Task produces verbose output
- You want specific tool restrictions
- Work is self-contained
- Need to isolate from main context

**Use main conversation when:**
- Needs frequent back-and-forth
- Multiple phases share context
- Making quick, targeted changes
- Latency matters

### Resume Subagents for Continuation

Each invocation is fresh. To continue:
```
Continue that code review and now analyze the authorization logic
```

The subagent retains history and picks up where it stopped.

## Background Task Limitations

- **MCP tools not available** in background subagents
- **Permission failures**: Tool call fails but subagent continues
- **Clarifying questions**: Fail but subagent continues
- **Disable**: Set `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1`

## Summary

| Feature | Details |
|---------|---------|
| **Create** | `/agents` or `.claude/agents/*.md` |
| **Built-in** | Explore, Plan, General-Purpose, Bash |
| **Tools** | `tools:` and `disallowedTools:` in frontmatter |
| **Model** | `model: sonnet/opus/haiku/inherit` |
| **Parallel** | Multiple independent subagents simultaneously |
| **Sequential** | Chain subagents with explicit ordering |
| **Background** | Run while you work, check with `/tasks` |
| **Resume** | Continue subagent work with context preserved |

## Next Steps

After mastering Subagent Chaining, explore:
- [Hook System](09_learn-hook-system.md) - Add hooks to subagents
- [Status Line](08_learn-status-line.md) - Monitor active subagents in status line
