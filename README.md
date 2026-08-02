# MCP Server + LangChain

A hands-on project that connects **FastMCP** tool servers to a **LangGraph / LangChain** agent via `langchain-mcp-adapters`, with Groq as the LLM provider.

Use the MCP servers to expose tools (math over stdio, weather over HTTP). Use the client agent to call those tools automatically from natural-language prompts.

## Highlights

- FastMCP servers for math (`stdio`) and weather (`streamable-http`)
- Multi-server MCP client with `langchain-mcp-adapters`
- LangGraph ReAct agent wired to MCP tools
- Groq chat model integration (`langchain-groq`)
- `.env`-based API key configuration

## Project Structure

```text
MCPSERVERLangChain/
|-- README.md
|-- client.py              # LangGraph agent + MultiServerMCPClient
|-- mathserver.py          # FastMCP math tools (stdio)
|-- weather.py             # FastMCP weather tool (HTTP)
|-- pyproject.toml
|-- requirements.txt
|-- uv.lock
|-- .env                   # local secrets (not committed)
`-- src/
    `-- mcpserverlangchain/
        `-- __init__.py
```

## Components

| # | File | What it does |
|---|------|----------------|
| 1 | `mathserver.py` | FastMCP server with `add` and `multiple` tools over **stdio** |
| 2 | `weather.py` | FastMCP server with `get_weather` over **streamable-http** |
| 3 | `client.py` | Connects both servers, loads tools, runs a Groq ReAct agent |

## Quick Pattern Cheatsheet

```python
# MCP server (stdio)
from mcp.server.fastmcp import FastMCP
mcp = FastMCP("Math")

@mcp.tool()
def add(a: int, b: int) -> int:
    return a + b

mcp.run(transport="stdio")

# MCP server (HTTP)
mcp.run(transport="streamable-http")

# Multi-server client + agent
from langchain_mcp_adapters.client import MultiServerMCPClient
from langgraph.prebuilt import create_react_agent
from langchain_groq import ChatGroq

client = MultiServerMCPClient({
    "math": {
        "command": sys.executable,
        "args": ["mathserver.py"],
        "transport": "stdio",
    },
    "weather": {
        "url": "http://localhost:8000/mcp",
        "transport": "streamable_http",
    },
})

tools = await client.get_tools()
model = ChatGroq(model="openai/gpt-oss-20b")
agent = create_react_agent(model, tools)
result = await agent.ainvoke({"messages": [{"role": "user", "content": "..."}]})
```

## Tech Stack

- Python 3.12+
- mcp (FastMCP)
- langchain-mcp-adapters
- langgraph
- langchain-groq
- python-dotenv
- uv (optional)

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/KnightByte-IO/MCPSERVERLangChain.git
cd MCPSERVERLangChain
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Or with uv:

```bash
uv sync
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_groq_api_key
```

## Running the Project

### Start the weather MCP server (HTTP)

In one terminal:

```bash
python weather.py
```

This serves tools at `http://localhost:8000/mcp` by default.

### Run the LangChain / LangGraph client

In another terminal:

```bash
python client.py
```

The math server is started automatically by the client over **stdio**. The agent will:

1. Answer math questions using `add` / `multiple`
2. Answer weather questions using `get_weather`

Example prompts already in `client.py`:

- `what's (3 + 5) x 12?`
- `what is the weather in California?`

## Learning Goals

By the end of this repo you should be able to:

- build FastMCP tool servers with `@mcp.tool()`
- choose the right transport (`stdio` vs `streamable-http`)
- connect multiple MCP servers through `MultiServerMCPClient`
- give those tools to a LangGraph ReAct agent
- keep API keys in `.env` instead of source code

## Best Practices

- Keep secrets out of commits — never push `.env` or hardcoded keys.
- Rotate any API key that has been exposed.
- Prefer environment variables over hardcoded credentials.
- Run HTTP MCP servers before the client if the client expects a URL.
- Prefer stdio for local one-shot tools; prefer HTTP when a server should stay up independently.

## License

This repository is intended for educational and experimentation purposes.

## About

MCP + LangChain demo: FastMCP math/weather servers, multi-server MCP adapters, and a Groq-powered LangGraph ReAct agent.
