# MCP Tool Search

## What is it?

**Model Context Protocol (MCP)** is an open-source standard for AI-tool integrations that allows Claude Code to connect to hundreds of external tools, databases, and APIs.

**MCP Tool Search** is a smart feature that dynamically loads tools on-demand instead of preloading all MCP tool definitions. When you have many MCP servers configured, Tool Search automatically discovers only the relevant tools Claude needs, preserving your context window.

### Key Benefits
- **Context efficiency**: Only loads tools when needed
- **Automatic activation**: Activates when MCP tools would consume >10% of context
- **Intelligent filtering**: Claude discovers relevant tools dynamically
- **Seamless experience**: Works transparently in the background

**Model support**: Requires Sonnet 4, Opus 4, or later (Haiku not supported).

## Why use it?

- **Connect to external services**: GitHub, Sentry, databases, Notion, Slack
- **Query live data**: Database queries, API calls, real-time metrics
- **Automate workflows**: Create issues, send messages, manage tasks
- **Extend capabilities**: Add custom tools for your specific needs

## Prerequisites

- Claude Code installed
- Basic understanding of APIs and authentication
- (Optional) `jq` for JSON parsing

## Tutorial

### Step 1: Check Available MCP Servers

```bash
# List configured servers
claude mcp list

# Get details about a specific server
claude mcp get github
```

Within Claude Code:
```
/mcp
```

### Step 2: Add Your First MCP Server

**Option A: Remote HTTP Server (cloud services)**
```bash
# Connect to Notion
claude mcp add --transport http notion https://mcp.notion.com/mcp

# With authentication
claude mcp add --transport http secure-api https://api.example.com/mcp \
  --header "Authorization: Bearer your-token"
```

**Option B: Local Stdio Server (development)**
```bash
# Add Airtable
claude mcp add --transport stdio --env AIRTABLE_API_KEY=YOUR_KEY airtable \
  -- npx -y airtable-mcp-server
```

**Important syntax**: Options (`--transport`, `--env`) come BEFORE the server name. Use `--` before the command.

### Step 3: Authenticate (if needed)

Many cloud MCP servers use OAuth:
```
/mcp
```
Follow the browser authentication flow. Tokens are stored securely.

### Step 4: Use MCP Tools Naturally

Just ask Claude to use the connected services:

```
> Check Sentry for the most common errors in the last 24 hours
> Review PR #456 and suggest improvements
> What's our total revenue this month?
> Find customers who haven't purchased in 90 days
```

Claude automatically:
1. Discovers relevant tools via Tool Search
2. Uses appropriate tools from connected servers
3. Processes results and provides answers

### Step 5: Reference MCP Resources with @

```bash
# Reference GitHub issues
> Can you analyze @github:issue://123 and suggest a fix?

# Compare database schemas
> Compare @postgres:schema://users with @docs:file://database/user-model

# Multiple resources
> Review the API docs at @docs:file://api/authentication
```

### Step 6: Execute MCP Prompts

Some servers expose reusable prompts:
```bash
# Discover available prompts
> /

# Execute a prompt
> /mcp__github__pr_review 456
> /mcp__jira__create_issue "Bug in login" high
```

## Examples

### Example 1: GitHub Integration

```bash
# Add GitHub MCP server
claude mcp add --transport http github https://api.githubcopilot.com/mcp/

# Use it
> Review PR #123 for security issues
> Create an issue for the authentication bug
> List all open PRs assigned to me
```

### Example 2: Database Queries

```bash
# Add PostgreSQL via dbhub
claude mcp add --transport stdio db \
  -- npx -y @bytebase/dbhub --dsn "postgresql://user:pass@localhost/mydb"

# Query data
> What are the top 10 customers by revenue?
> Show me users who signed up last week
> Find orders with status 'pending' for more than 3 days
```

### Example 3: Error Monitoring with Sentry

```bash
# Add Sentry
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp

# Monitor errors
> What are the most frequent errors in production?
> Show me unhandled exceptions from the last hour
> Find errors related to authentication
```

### Example 4: Custom MCP Server

Create your own server using the MCP SDK, then add it:
```bash
claude mcp add --transport stdio custom-server -- python /path/to/server.py
```

## Common MCP Servers

| Server | Purpose | Setup |
|--------|---------|-------|
| **GitHub** | PRs, issues, code review | `claude mcp add --transport http github https://api.githubcopilot.com/mcp/` |
| **Sentry** | Error monitoring | `claude mcp add --transport http sentry https://mcp.sentry.dev/mcp` |
| **PostgreSQL** | Database queries | Use dbhub with your connection string |
| **Notion** | Knowledge bases | `claude mcp add --transport http notion https://mcp.notion.com/mcp` |
| **Stripe** | Payment data | `claude mcp add --transport http stripe https://mcp.stripe.com` |

Find more at: https://github.com/modelcontextprotocol/servers

## Tips & Best Practices

### Choose the Right Scope

```bash
# Local scope (private, current project only)
claude mcp add --scope local --transport http stripe https://mcp.stripe.com

# Project scope (shared with team via .mcp.json)
claude mcp add --scope project --transport http github https://api.githubcopilot.com/mcp/

# User scope (available in all your projects)
claude mcp add --scope user --transport http notion https://mcp.notion.com/mcp
```

### Configure Tool Search Behavior

```bash
# Auto mode (default, activates at 10% context threshold)
ENABLE_TOOL_SEARCH=auto claude

# Custom threshold (activate at 5%)
ENABLE_TOOL_SEARCH=auto:5 claude

# Always enabled
ENABLE_TOOL_SEARCH=true claude

# Disabled (load all tools upfront)
ENABLE_TOOL_SEARCH=false claude
```

### Handle Large Outputs

```bash
# Increase limit for large MCP responses
export MAX_MCP_OUTPUT_TOKENS=50000
claude
```

### Security Best Practices

- Only install MCP servers from trusted sources
- Use local scope for sensitive credentials
- Audit which servers have access to your data
- Be cautious with servers that fetch untrusted content

### Team Configuration

Add servers to `.mcp.json` for team sharing:
```json
{
  "mcpServers": {
    "internal-api": {
      "type": "http",
      "url": "https://api.company.com/mcp",
      "headers": {
        "Authorization": "Bearer ${API_KEY}"
      }
    }
  }
}
```

## Managing MCP Servers

```bash
# List all servers
claude mcp list

# Get server details
claude mcp get github

# Remove a server
claude mcp remove github

# Reset project approvals
claude mcp reset-project-choices

# Import from Claude Desktop
claude mcp add-from-claude-desktop
```

## Summary

- **MCP** = Standard for connecting Claude to external tools
- **Tool Search** = Automatic, on-demand tool discovery
- **Add servers**: `claude mcp add --transport http name url`
- **Use naturally**: Just ask Claude to use connected services
- **Reference resources**: Use `@server:resource://path` syntax
- **Manage**: `/mcp` command or `claude mcp list`

## Next Steps

After mastering MCP Tool Search, explore:
- [Hook System](09_learn-hook-system.md) - Validate MCP tool calls with hooks
- [Subagent Chaining](07_learn-subagent-chaining.md) - Create specialized agents with MCP access
