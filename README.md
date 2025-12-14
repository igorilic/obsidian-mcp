# Obsidian MCP Server

An MCP (Model Context Protocol) server for integrating AI assistants with your Obsidian vault. Supports both stdio and HTTP/SSE transports for maximum compatibility.

## Features

- **Session Reports**: Automatically save coding session summaries with metadata
- **Note Management**: Create, read, append, and search notes
- **Daily Notes Integration**: Append to daily notes automatically
- **TODO Tracking**: Create and manage TODOs with priorities and due dates
- **Backlink Discovery**: Find notes that link to a specific note
- **Smart Linking**: Get suggestions for related notes based on keywords
- **Dual Transport**: Supports both stdio (direct) and HTTP/SSE (networked) modes

## Quick Start with Docker (Recommended)

The easiest way to run the server is with Docker Compose:

```bash
# Clone the repository
git clone https://github.com/igorilic/obsidian-mcp.git
cd obsidian-mcp

# Create your environment file
cp .env.example .env

# Edit .env and set your vault path
# OBSIDIAN_VAULT_HOST_PATH=/path/to/your/obsidian/vault

# Start the server
docker compose up -d

# Verify it's running
curl http://localhost:9111/health
```

The server will be available at `http://localhost:9111/mcp`.

## Installation (Local)

### Prerequisites

- Node.js 18+
- npm or pnpm

### Steps

```bash
git clone https://github.com/igorilic/obsidian-mcp.git
cd obsidian-mcp
npm install
npm run build
```

## Client Setup

### Claude Code (CLI)

Claude Code supports HTTP transport natively. Add to your global config at `~/.claude.json`:

```json
{
  "mcpServers": {
    "obsidian": {
      "type": "http",
      "url": "http://localhost:9111/mcp"
    }
  }
}
```

Or for stdio transport (direct, no Docker):

```json
{
  "mcpServers": {
    "obsidian": {
      "type": "stdio",
      "command": "node",
      "args": ["/path/to/obsidian-mcp/dist/index.js"],
      "env": {
        "OBSIDIAN_VAULT_PATH": "/path/to/your/obsidian/vault"
      }
    }
  }
}
```

After adding, restart Claude Code or run `/mcp` to reconnect.

---

### Claude Desktop

Claude Desktop only supports stdio transport, so we use `mcp-remote` as a bridge for HTTP servers.

**Config location**: `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS)

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "npx",
      "args": ["mcp-remote", "http://localhost:9111/mcp"]
    }
  }
}
```

Or for stdio transport (direct, no Docker):

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "node",
      "args": ["/path/to/obsidian-mcp/dist/index.js"],
      "env": {
        "OBSIDIAN_VAULT_PATH": "/path/to/your/obsidian/vault"
      }
    }
  }
}
```

Restart Claude Desktop after changes.

---

### VS Code

#### With Continue Extension

[Continue](https://continue.dev/) supports MCP servers. Add to your Continue config (`.continue/config.json`):

```json
{
  "experimental": {
    "modelContextProtocolServers": [
      {
        "transport": {
          "type": "stdio",
          "command": "node",
          "args": ["/path/to/obsidian-mcp/dist/index.js"],
          "env": {
            "OBSIDIAN_VAULT_PATH": "/path/to/your/obsidian/vault"
          }
        }
      }
    ]
  }
}
```

For HTTP transport:

```json
{
  "experimental": {
    "modelContextProtocolServers": [
      {
        "transport": {
          "type": "sse",
          "url": "http://localhost:9111/mcp"
        }
      }
    ]
  }
}
```

#### With Cline Extension

[Cline](https://github.com/cline/cline) supports MCP. Add to Cline's MCP settings:

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "node",
      "args": ["/path/to/obsidian-mcp/dist/index.js"],
      "env": {
        "OBSIDIAN_VAULT_PATH": "/path/to/your/obsidian/vault"
      }
    }
  }
}
```

---

### JetBrains IDEs (WebStorm, IntelliJ, PyCharm, etc.)

#### With AI Assistant Plugin

JetBrains AI Assistant supports MCP servers. Configure in **Settings → Tools → AI Assistant → MCP Servers**:

**For HTTP transport:**
- URL: `http://localhost:9111/mcp`

**For stdio transport**, add to your IDE's MCP configuration:

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "node",
      "args": ["/path/to/obsidian-mcp/dist/index.js"],
      "env": {
        "OBSIDIAN_VAULT_PATH": "/path/to/your/obsidian/vault"
      }
    }
  }
}
```

---

### Zed

Zed has built-in MCP support. Add to your Zed settings (`~/.config/zed/settings.json`):

```json
{
  "language_models": {
    "mcp_servers": {
      "obsidian": {
        "command": "node",
        "args": ["/path/to/obsidian-mcp/dist/index.js"],
        "env": {
          "OBSIDIAN_VAULT_PATH": "/path/to/your/obsidian/vault"
        }
      }
    }
  }
}
```

For HTTP transport with Zed (if supported):

```json
{
  "language_models": {
    "mcp_servers": {
      "obsidian": {
        "url": "http://localhost:9111/mcp"
      }
    }
  }
}
```

---

### Cursor

Cursor supports MCP servers. Add to your Cursor MCP config:

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "node",
      "args": ["/path/to/obsidian-mcp/dist/index.js"],
      "env": {
        "OBSIDIAN_VAULT_PATH": "/path/to/your/obsidian/vault"
      }
    }
  }
}
```

---

### Windsurf

Windsurf supports MCP. Add to your config:

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "node",
      "args": ["/path/to/obsidian-mcp/dist/index.js"],
      "env": {
        "OBSIDIAN_VAULT_PATH": "/path/to/your/obsidian/vault"
      }
    }
  }
}
```

---

### Generic HTTP Client

For any client supporting HTTP/SSE MCP transport:

- **Endpoint**: `http://localhost:9111/mcp`
- **Health check**: `http://localhost:9111/health`
- **Protocol**: MCP over Streamable HTTP (SSE responses)
- **Required headers**: `Accept: application/json, text/event-stream`

Example initialization request:

```bash
curl -X POST http://localhost:9111/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2024-11-05",
      "capabilities": {},
      "clientInfo": {"name": "my-client", "version": "1.0.0"}
    }
  }'
```

---

## Transport Modes

### HTTP/SSE Transport (Default for Docker)

Best for:
- Multiple clients connecting simultaneously
- Networked/remote access
- Containerized deployments

```bash
# Using Docker
docker compose up -d

# Or manually
MCP_TRANSPORT=http MCP_HTTP_PORT=3000 node dist/index.js
```

### Stdio Transport (Default for local)

Best for:
- Direct integration with IDEs
- Single client usage
- Lower latency

```bash
OBSIDIAN_VAULT_PATH=/path/to/vault node dist/index.js
```

---

## Available Tools

### `write_session_report`

Write a comprehensive session report after completing work.

```typescript
{
  title: string;           // Short title (required)
  summary: string;         // Brief summary (required)
  details?: string;        // Detailed description
  files_changed?: string[]; // List of modified files
  next_steps?: string[];   // Follow-up TODOs
  tags?: string[];         // Tags for categorization
  project?: string;        // Project name
  folder?: string;         // Subfolder in Claude-Sessions
}
```

### `write_note`

Create or overwrite a note at a specific path.

```typescript
{
  path: string;            // Relative path (required)
  content: string;         // Markdown content (required)
  title?: string;          // Note title
  tags?: string[];         // Tags
  frontmatter?: object;    // Additional frontmatter
}
```

### `append_to_note`

Append content to an existing note.

```typescript
{
  path: string;            // Note path (required)
  content: string;         // Content to append (required)
  add_timestamp?: boolean; // Add timestamp (default: true)
}
```

### `append_to_daily_note`

Append to today's daily note.

```typescript
{
  content: string;         // Content (required)
  section?: string;        // Section header (e.g., "## Claude Sessions")
  daily_folder?: string;   // Folder for daily notes (default: "Daily Notes")
}
```

### `search_notes`

Search notes by content, tags, or folder.

```typescript
{
  query: string;           // Search query (required)
  tags?: string[];         // Filter by tags
  folder?: string;         // Limit to folder
  limit?: number;          // Max results (default: 20)
}
```

### `read_note`

Read a note's content and frontmatter.

```typescript
{
  path: string;            // Note path (required)
}
```

### `list_recent_notes`

List recently modified notes.

```typescript
{
  limit?: number;          // Number of notes (default: 20)
  folder?: string;         // Limit to folder
}
```

### `find_backlinks`

Find notes linking to a specific note.

```typescript
{
  note_name: string;       // Note name without .md (required)
}
```

### `create_todo`

Create a TODO item.

```typescript
{
  task: string;            // Task description (required)
  project?: string;        // Project tag
  priority?: string;       // "high" | "medium" | "low"
  due_date?: string;       // YYYY-MM-DD format
  context?: string;        // Additional context
  todo_file?: string;      // Target file (default: "TODOs.md")
}
```

### `link_notes`

Get suggestions for related notes.

```typescript
{
  keywords: string[];      // Keywords to search (required)
  content?: string;        // Content to analyze
  limit?: number;          // Max suggestions (default: 10)
}
```

---

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `OBSIDIAN_VAULT_PATH` | Path to Obsidian vault | Required |
| `MCP_TRANSPORT` | Transport mode: `stdio` or `http` | `stdio` |
| `MCP_HTTP_PORT` | HTTP server port (when using http transport) | `3000` |

---

## Vault Structure

The server creates/uses this structure:

```
Your Vault/
├── Claude-Sessions/           # Session reports
│   ├── project-name/         # Per-project folders
│   │   └── 2024-01-15-1430-feature-complete.md
│   └── 2024-01-15-1200-quick-fix.md
├── Daily Notes/              # Daily notes (configurable)
│   └── 2024-01-15.md
└── TODOs.md                  # TODO items
```

---

## Development

```bash
# Watch mode
npm run dev

# Build
npm run build

# Run with stdio
OBSIDIAN_VAULT_PATH=/path/to/vault npm start

# Run with HTTP
MCP_TRANSPORT=http npm start

# Docker build
docker compose build

# Docker logs
docker compose logs -f
```

---

## Troubleshooting

### "Server not initialized" error

This usually means the MCP client has a stale session. Solutions:
- **Claude Code**: Run `/mcp` to reconnect
- **Claude Desktop**: Restart the app
- **Docker**: Run `docker compose restart`

### Connection refused

Ensure the server is running:
```bash
curl http://localhost:9111/health
```

### Permission denied writing notes

If using Docker, ensure the vault is mounted with write access (`:rw` not `:ro`).

### MCP tools not appearing

1. Check the server logs: `docker compose logs`
2. Verify the configuration path is correct
3. Restart your IDE/client

---

## License

MIT
