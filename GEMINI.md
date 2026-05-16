# Model Context Protocol (MCP) Quickstart Resources

This repository contains example Model Context Protocol (MCP) servers and clients implemented in both Python and TypeScript. These resources are based on the [MCP Quickstart](https://modelcontextprotocol.io/quickstart) and [Building MCP Clients](https://modelcontextprotocol.io/tutorials/building-a-client) tutorials.

## Project Overview

The repository is structured as a monorepo with four main components:
- **mcp-client-python**: An LLM-powered chatbot MCP client in Python.
- **mcp-client-typescript**: An LLM-powered chatbot MCP client in TypeScript.
- **weather-server-python**: A simple MCP weather server in Python.
- **weather-server-typescript**: A simple MCP weather server in TypeScript.

### Main Technologies
- **Python**: MCP Python SDK (`mcp`), Anthropic Python SDK (`anthropic`), `httpx`, `python-dotenv`.
- **TypeScript**: MCP TypeScript SDK (`@modelcontextprotocol/sdk`), Anthropic TypeScript SDK (`@anthropic-ai/sdk`), `zod`, `dotenv`.

---

## Building and Running

### Python Projects

Both Python projects use `uv` for dependency management (indicated by `uv.lock` files).

#### Weather Server (Python)
- **Location**: `weather-server-python/`
- **Install dependencies**: `uv sync`
- **Run server**: `uv run weather` (mapped to `weather:main`)

#### MCP Client (Python)
- **Location**: `mcp-client-python/`
- **Install dependencies**: `uv sync`
- **Run client**: `uv run python client.py <path_to_server_script>`
- **Environment**: Requires an `ANTHROPIC_API_KEY` in a `.env` file.

### TypeScript Projects

Both TypeScript projects use `npm` and require a build step.

#### Weather Server (TypeScript)
- **Location**: `weather-server-typescript/`
- **Install dependencies**: `npm install`
- **Build**: `npm run build`
- **Run server**: `node build/index.js`

#### MCP Client (TypeScript)
- **Location**: `mcp-client-typescript/`
- **Install dependencies**: `npm install`
- **Build**: `npm run build`
- **Run client**: `node build/index.js <path_to_server_script>`
- **Environment**: Requires an `ANTHROPIC_API_KEY` in a `.env` file (see `.env.example`).

---

## Development Conventions

### Coding Style
- **Python**: Follows standard asynchronous patterns using `asyncio`. Uses `mcp.ClientSession` and `stdio_client` for client-server communication.
- **TypeScript**: Uses ESM (`"type": "module"`) and modern TypeScript features. Uses `McpServer` class from `@modelcontextprotocol/sdk/server/mcp.js` and `StdioServerTransport`.

### MCP Implementation
- **Servers**: Implement tools (e.g., `get-alerts`, `get-forecast`) using the `server.tool` (TS) or similar patterns in Python. Communication is handled via standard I/O (stdio).
- **Clients**: Connect to servers by spawning them as subprocesses and communicating over stdio. They use an LLM (Claude) to orchestrate tool calls based on user queries.

### Testing
- No explicit tests are currently implemented. Development relies on running the client against the server for integration testing.

---

## Key Files
- `mcp-client-python/client.py`: Main entry point for the Python client.
- `mcp-client-typescript/index.ts`: Main entry point for the TypeScript client.
- `weather-server-python/weather.py`: Implementation of the Python weather server.
- `weather-server-typescript/src/index.ts`: Implementation of the TypeScript weather server.
- `package.json` / `pyproject.toml`: Dependency and build configuration for each component.
