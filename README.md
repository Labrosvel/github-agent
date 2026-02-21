# GitHub Agent

A repository exploring **Model Context Protocol (MCP)** and its role in building intelligent AI agents.

---

## What is Model Context Protocol (MCP)?

**Model Context Protocol (MCP)** is an open standard developed by Anthropic that defines how AI models (like Claude) communicate with external tools, data sources, and services. It provides a unified interface that allows AI assistants to interact with the world beyond their training data — in a structured, secure, and extensible way.

Think of MCP as a **universal plug** that connects AI models to any tool or data source without requiring custom integrations for each one.

---

## Key Concepts

### 1. MCP Servers
MCP Servers are lightweight processes that expose **resources**, **tools**, and **prompts** to an AI model. Each server connects the AI to a specific capability — for example:
- A **GitHub MCP Server** gives the AI the ability to read/write repositories, issues, and pull requests.
- A **filesystem MCP Server** allows the AI to read and write local files.
- A **database MCP Server** enables the AI to query and update records.

### 2. MCP Clients
MCP Clients are the AI-side counterparts that communicate with MCP Servers. They send requests and receive structured responses. AI coding assistants like **Cursor** act as MCP clients.

### 3. Resources
Resources are data objects that an MCP server exposes — similar to REST API endpoints. They can represent files, database records, API responses, etc.

### 4. Tools
Tools are **callable functions** that the AI can invoke through an MCP server. Examples:
- `create_repository` — creates a new GitHub repo
- `list_issues` — fetches open issues from a repo
- `push_files` — commits and pushes files to a branch

### 5. Prompts
Prompts are reusable, parameterized templates that MCP servers can expose to guide AI behavior in specific contexts.

---

## How MCP Works

```
┌─────────────────────┐        MCP Protocol        ┌──────────────────────┐
│                     │ ◄─────────────────────────► │                      │
│   AI Model / Client │                             │     MCP Server       │
│   (e.g. Cursor)     │   JSON-RPC over stdio/HTTP  │  (e.g. GitHub MCP)   │
│                     │ ◄─────────────────────────► │                      │
└─────────────────────┘                             └──────────────────────┘
                                                             │
                                                             ▼
                                                    ┌──────────────────────┐
                                                    │   External Service   │
                                                    │   (e.g. GitHub API)  │
                                                    └──────────────────────┘
```

1. The AI model receives a user request.
2. It identifies which MCP tool to call (e.g. `create_repository`).
3. It sends a structured JSON-RPC request to the appropriate MCP Server.
4. The MCP Server calls the external API and returns a structured response.
5. The AI uses the response to continue fulfilling the user's request.

---

## Why MCP Matters

| Feature | Benefit |
|---|---|
| **Standardised** | One protocol works across all tools and AI models |
| **Secure** | Permissions and scopes are explicitly defined |
| **Composable** | Multiple MCP servers can be used simultaneously |
| **Extensible** | Anyone can build and publish an MCP server |
| **Model-agnostic** | Works with Claude, GPT, Gemini, and others |

---

## Popular MCP Servers

| Server | Description |
|---|---|
| `@modelcontextprotocol/server-github` | Interact with GitHub repos, issues, PRs |
| `@modelcontextprotocol/server-filesystem` | Read/write local files |
| `@modelcontextprotocol/server-postgres` | Query PostgreSQL databases |
| `@modelcontextprotocol/server-brave-search` | Web search via Brave |
| `@modelcontextprotocol/server-puppeteer` | Browser automation |

---

## Getting Started with MCP

### Prerequisites
- Node.js 18+
- A supported AI client (e.g. Cursor, Claude Desktop)

### Example: Adding GitHub MCP to Cursor

1. Open **Cursor Settings → MCP**
2. Add the following configuration:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "your_pat_here"
      }
    }
  }
}
```

3. Restart Cursor — the GitHub tools will now be available to the AI.

---

## Resources & Links

- [MCP Official Documentation](https://modelcontextprotocol.io)
- [MCP GitHub Organisation](https://github.com/modelcontextprotocol)
- [Anthropic Blog: Introducing MCP](https://www.anthropic.com/news/model-context-protocol)
- [MCP Server Registry](https://github.com/modelcontextprotocol/servers)

---

## License

MIT
