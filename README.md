# Obsidian MCP Server

An MCP (Model Context Protocol) server for integrating Claude Code with your Obsidian vault. Automatically save session reports, manage TODOs, search notes, and more.

## Features

- **Session Reports**: Automatically save coding session summaries with metadata
- **Note Management**: Create, read, append, and search notes
- **Daily Notes Integration**: Append to daily notes automatically
- **TODO Tracking**: Create and manage TODOs with priorities and due dates
- **Backlink Discovery**: Find notes that link to a specific note
- **Smart Linking**: Get suggestions for related notes based on keywords

## Installation

### 1. Clone or copy to your preferred location

```bash
git clone <repo-url> ~/mcp-servers/obsidian-mcp
# or just copy the folder
cp -r obsidian-mcp ~/mcp-servers/
```

### 2. Install dependencies and build

```bash
cd ~/mcp-servers/obsidian-mcp
npm install
npm run build
```

### 3. Configure Claude Code

Add to your Claude Code MCP configuration (`~/.claude/claude_desktop_config.json` or similar):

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

Or for Docker-based setup:

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "-v", "/path/to/vault:/vault",
        "-e", "OBSIDIAN_VAULT_PATH=/vault",
        "obsidian-mcp"
      ]
    }
  }
}
```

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

**Example prompt**: "Write a session report for the auth refactoring we just completed"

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

## Usage with Claude Code

### Automatic Session Reports

Add to your project's `CLAUDE.md`:

```markdown
## Session Management

At the end of each significant task or when asked to wrap up:
1. Use `write_session_report` to document what was accomplished
2. Include all changed files in `files_changed`
3. Add any follow-up tasks to `next_steps`
4. Use appropriate tags for the project
```

### Example Prompts

```
"Save a session report - we finished implementing the OAuth flow"

"Search my notes for anything about database migrations"

"Add a TODO: Review PR #123 for security issues, high priority, due Friday"

"Append today's standup notes to my daily note"

"What notes link to my Architecture Decision Records?"
```

## Development

```bash
# Watch mode for development
npm run dev

# Build for production
npm run build

# Run directly
OBSIDIAN_VAULT_PATH=/path/to/vault npm start
```

## Configuration

### Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `OBSIDIAN_VAULT_PATH` | Absolute path to your Obsidian vault | Yes |

### Customizing Folders

You can customize folder names by passing parameters:
- `daily_folder` for daily notes location
- `todo_file` for TODO file location  
- `folder` for session report subfolders

## Tips

1. **Project Organization**: Use the `project` parameter to organize session reports by project
2. **Tags**: Use consistent tags across sessions for easy filtering in Obsidian
3. **Daily Notes**: Configure your daily notes folder to match your existing Obsidian setup
4. **Backlinks**: Session reports use `[[wikilinks]]` format for Obsidian compatibility

## License

MIT
