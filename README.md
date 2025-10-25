# Install this MCP Server in the Claude client

This repository exposes an MCP server that can be added to the Claude Desktop client via your local `claude_desktop_config.json` file.

- Claude Desktop config file (Windows): `C:\Users\<YOUR_USERNAME>\AppData\Roaming\Claude\claude_desktop_config.json`
- Claude Desktop config file (macOS): `~/Library/Application Support/Claude/claude_desktop_config.json`
- Claude Desktop config file (Linux): `~/.config/Claude/claude_desktop_config.json`

Add the following block under the top-level `mcpServers` key. If the key does not exist, create it and paste the whole block.

```json
{
  "mcpServers": {
    "mcpserverexample": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/srbacso/mcpserverexample.git",
        "mcp-server"
      ]
    }
  }
}
```

Notes:
- This uses `uvx` to run the server from the Git repository. Ensure you have `uv` installed: https://docs.astral.sh/uv/
- You can change the server key `mcpserverexample` to any name you like; it’s only the label Claude shows.
- After saving the config file, restart Claude Desktop so it picks up the new MCP server.
