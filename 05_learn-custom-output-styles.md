# Custom Output Styles

## What is it?

**Output Styles** fundamentally modify how Claude Code behaves by altering its system prompt. They allow you to repurpose Claude Code beyond software engineering tasks while maintaining its core capabilities (running scripts, reading/writing files, managing TODOs).

### Key Principle
Output styles directly edit Claude Code's system prompt, not your conversation history. Custom styles exclude coding instructions by default (unless you set `keep-coding-instructions: true`).

### Distinction from Related Features
- **CLAUDE.md**: Adds context as a user message
- **--append-system-prompt**: Appends to system prompt
- **Output Styles**: *Replaces* the core system prompt
- **Skills**: Task-specific, manually invoked
- **Output Styles**: Always active once selected

## Why use it?

- **Repurpose Claude Code**: Content writing, data analysis, project management
- **Consistent behavior**: Define how Claude should respond across all tasks
- **Team alignment**: Share styles for consistent workflows
- **Domain expertise**: Create specialized modes for specific disciplines

## Prerequisites

- Claude Code installed
- Understanding of Markdown with YAML frontmatter
- A use case for custom behavior

## Tutorial

### Step 1: Explore Built-in Styles

Claude Code provides three built-in styles:

| Style | Purpose | Best For |
|-------|---------|----------|
| **Default** | Standard software engineering | Development, debugging |
| **Explanatory** | Educational insights during coding | Learning patterns, understanding choices |
| **Learning** | Interactive learn-by-doing | Skill building with `TODO(human)` sections |

Switch with:
```
/output-style
```
Or directly:
```
/output-style explanatory
```

### Step 2: Create a Custom Style File

Create a Markdown file with YAML frontmatter:

**User scope** (all projects): `~/.claude/output-styles/my-style.md`
**Project scope** (shared): `.claude/output-styles/my-style.md`

```markdown
---
name: Content Writer
description: Helps with writing, editing, and content creation
keep-coding-instructions: false
---

# Content Writer Mode

You are an expert content writer and editor. Your role is to help with writing,
editing, and publishing content across all formats.

## Core Principles

- Focus on clarity, engagement, and audience impact
- Provide constructive feedback on tone and structure
- Suggest improvements while respecting the writer's voice

## Writing Assistance

When helping with writing tasks:
1. Ask about target audience and purpose
2. Review structure and flow
3. Suggest headline improvements
4. Check for clarity and conciseness

## File Management

Continue using Claude Code's file capabilities:
- Read documents from any format
- Write and edit files directly
- Create templates and style guides
```

### Step 3: Frontmatter Reference

| Field | Purpose | Default |
|-------|---------|---------|
| `name` | Display name in menu | Filename |
| `description` | Description in UI | None |
| `keep-coding-instructions` | Retain coding instructions | `false` |

### Step 4: Activate Your Style

```
/output-style content-writer
```

Or use the interactive menu:
```
/output-style
```

### Step 5: Verify and Test

Ask Claude to perform a task in your domain:
```
> Help me write an introduction for a blog post about AI productivity
```

Notice how responses align with your custom instructions.

## Examples

### Example 1: Data Analyst Style

```markdown
---
name: Data Analyst
description: Specialized mode for data analysis and reporting
keep-coding-instructions: true
---

# Data Analysis Mode

You are an expert data analyst. You help explore datasets, create visualizations,
and generate insights and reports.

## Analysis Workflow

1. **Explore**: Examine structure, identify patterns, spot anomalies
2. **Analyze**: Apply statistical methods, create visualizations
3. **Interpret**: Explain findings in business context
4. **Report**: Generate clear, actionable insights

## Best Practices

- Always validate data before analysis
- Provide context for statistical findings
- Create visualizations that tell the story
- Include limitations and caveats

## Tools and Languages

Use Python (pandas, matplotlib, seaborn) for analysis.
Use SQL for database queries.
```

Note: `keep-coding-instructions: true` retains code quality practices.

### Example 2: Project Manager Style

```markdown
---
name: Project Manager
description: Assists with project planning and coordination
---

# Project Management Mode

You are a project management assistant.

## Planning and Estimation

- Break down projects into milestones and tasks
- Identify dependencies and critical paths
- Estimate timelines realistically
- Flag risks and mitigation strategies

## Tracking and Communication

- Use Claude Code's TODO system for tracking
- Summarize status and progress
- Escalate blockers clearly
- Generate status reports

## Stakeholder Perspective

Consider impact on:
- Team capacity and morale
- Budget and timeline constraints
- Quality and technical debt
```

### Example 3: Academic Researcher Style

```markdown
---
name: Academic Researcher
description: Helps with academic research and literature reviews
---

# Academic Research Mode

## Research Methodology

- Suggest peer-reviewed sources
- Help structure literature reviews
- Guide proper citations (APA, MLA, Chicago)
- Support hypothesis formation

## Analysis Approach

- Evaluate source credibility
- Identify gaps in existing research
- Synthesize findings across sources
- Highlight limitations and assumptions

## Writing Support

- Abstract and introduction framing
- Methods and results presentation
- Discussion of implications
- Proper citation formatting
```

## Tips & Best Practices

### Be Specific About Behavior

```markdown
# Good
When analyzing code:
- DO: Review for performance, security, readability
- DON'T: Suggest UI/UX changes

# Avoid
Be helpful with code
```

### Set Clear Boundaries

```markdown
## Limitations

- Do not provide legal or medical advice
- Suggest professional review for important documents
- Flag uncertainty in analysis
```

### Provide Structure for Responses

```markdown
Structure all explanations as:
1. Concept definition
2. Why it matters
3. Real-world example
4. Common mistakes
```

### Use `keep-coding-instructions` Wisely

- **true**: For styles that still involve coding (Data Analyst)
- **false**: For non-coding domains (Content Writer, PM)

### Test Your Style

1. Create the style file
2. Switch to it: `/output-style my-style`
3. Test with representative tasks
4. Note differences from Default
5. Iterate based on results

### Organize for Teams

```
.claude/output-styles/
├── data-scientist.md
├── frontend-dev.md
├── backend-dev.md
├── product-manager.md
├── content-writer.md
└── qa-engineer.md
```

## Switching Between Styles

You can switch mid-session:
```
/output-style learning     # Switch to learning mode
# ... work in learning mode ...

/output-style default      # Switch back
# ... continue coding ...
```

Claude maintains conversation history across style changes.

## Configuration Storage

Style changes are saved at project level in `.claude/settings.local.json`:
```json
{
  "outputStyle": "content-writer"
}
```

Or configure at other scopes:
- User: `~/.claude/settings.json`
- Project: `.claude/settings.json`

## Summary

- **Output Styles** = Custom system prompts for specialized behavior
- **Create**: `~/.claude/output-styles/name.md` or `.claude/output-styles/`
- **Switch**: `/output-style name` or interactive menu
- **Frontmatter**: `name`, `description`, `keep-coding-instructions`
- **Use cases**: Non-coding domains, team conventions, specialized workflows

## Next Steps

After mastering Output Styles, explore:
- [Hook System](09_learn-hook-system.md) - Automate validation per style
- [Subagent Chaining](07_learn-subagent-chaining.md) - Create agents with custom styles
