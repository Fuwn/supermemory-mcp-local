# 🏠 Supermemory MCP (Local)

> Supermemory MCP, Rewritten From Scratch as a Minimal Local Process

## Setup

```bash
bun install
```

## Usage

```json
{
  "mcpServers": {
    "supermemory": {
      "command": "bun",
      "args": ["run", "/path/to/supermemory-mcp-local/index.ts"],
      "env": {
        "SUPERMEMORY_API_KEY": "sm_..."
      }
    }
  }
}
```

## Tools

- `memory` - Save or forget information
- `recall` - Search memories
- `listProjects` - List available projects
- `whoAmI` - Get current user information

## Prompts

- `context` - Get user profile for system context

## License

This project is licensed under the [MIT License](./LICENSE.txt).
