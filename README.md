# MCP Leave Manager

A minimal **Model Context Protocol (MCP) server** that exposes a tiny leave-management API as LLM-callable tools. Built with [`FastMCP`](https://github.com/modelcontextprotocol/python-sdk) so an MCP-capable client (Claude Desktop, the VS Code MCP integration, custom agents, etc.) can check balances, apply for leave, and pull history through natural language.

This repo is intended as a clean reference for **server-side MCP** development — how to declare tools and resources, define typed arguments, and ship a working server in <60 lines.

---

## Tools & Resources

| Kind | Name | Purpose |
|------|------|---------|
| Tool | `get_leave_balance(employee_id)` | Returns remaining leave days. |
| Tool | `apply_leave(employee_id, leave_dates)` | Books one or more dates if the balance allows. |
| Tool | `get_leave_history(employee_id)` | Lists previously taken leave dates. |
| Resource | `greeting://{name}` | Personalised greeting (demonstrates MCP resources). |

A small in-memory dictionary (`E001`, `E002`) stands in for the "database" so the server runs without any backing store.

## Project Layout

```
.
├── main.py             # FastMCP server: tools, resources, in-memory store
├── pyproject.toml      # uv / pip metadata
├── .python-version     # uv-pinned interpreter
└── README.md
```

## Setup (using uv)

```powershell
git clone https://github.com/Kousik1314/mcp-leave-manager.git
cd mcp-leave-manager

# uv handles the venv + install in one step
uv sync
```

Or with plain pip:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install "mcp[cli]"
```

## Run

Smoke-test:

```powershell
python main.py
```

Run as an MCP server over stdio:

```powershell
mcp run main.py
```

## Wire it into Claude Desktop

Edit `claude_desktop_config.json` (Settings → Developer → Edit Config):

```json
{
  "mcpServers": {
    "leave-manager": {
      "command": "python",
      "args": ["C:\\path\\to\\mcp-leave-manager\\main.py"]
    }
  }
}
```

Restart Claude Desktop. You can then ask:

> *"What's the leave balance for E001?"*  
> *"Apply leave for E002 on 2026-06-10 and 2026-06-11."*  
> *"Show me E001's leave history."*

## Why this exists

A deliberately small example to demonstrate the **author side** of MCP — declaring tools with the `@mcp.tool()` decorator, typed arguments via Python type hints, and a URI-templated resource via `@mcp.resource()`. Easy to fork and replace the in-memory store with a real HRIS / database.
