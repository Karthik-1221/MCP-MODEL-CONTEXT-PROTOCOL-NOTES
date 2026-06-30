# 🔌 MCP Framework Notes — Beginner to Advanced

> A structured learning resource for the **Model Context Protocol (MCP)** — covering fundamentals through advanced concepts, with verified, runnable Python code at every step.

The Model Context Protocol is an open standard, created by Anthropic and released in November 2024, that standardises how AI applications connect to external tools, data sources, and systems. This repo distills the core concepts into a practical, example-driven reference for developers building MCP servers and clients.

---

## 📋 Table of Contents

1. [Introduction to MCP](#1-introduction-to-mcp)
2. [MCP Architecture](#2-mcp-architecture)
3. [Transport Agnostic Communication](#3-transport-agnostic-communication)
4. [Authentication and Permissions](#4-authentication-and-permissions)
5. [Setting up an MCP Server](#5-setting-up-an-mcp-server)
6. [Setting up an MCP Client](#6-setting-up-an-mcp-client)
7. [Message Flow and Context Management](#7-message-flow-and-context-management)
8. [Multi-turn Conversations in MCP](#8-multi-turn-conversations-in-mcp)
9. [Error Handling and Debugging](#9-error-handling-and-debugging)
10. [Tool Chaining and Structured Data](#10-tool-chaining-and-structured-data)
11. [Streaming Responses](#11-streaming-responses)
12. [Real-world Applications](#12-real-world-applications)
13. [Best Practices for MCP Development](#13-best-practices-for-mcp-development)
14. [Next Steps](#-next-steps)

---

## 1. Introduction to MCP

**MCP (Model Context Protocol)** is an open, standardised protocol that lets AI applications (like Claude Desktop, Claude Code, or any LLM-powered app) connect to external tools, data sources, and services in a consistent way — instead of every integration being a one-off, custom-built bridge.

Before MCP, connecting an LLM to your company's database, GitHub, or internal APIs meant writing bespoke "tool calling" code for every single integration, for every single AI application. MCP changes this by defining a **standard interface**: build one MCP server for your data source, and any MCP-compatible client (Claude, ChatGPT, Cursor, and others) can use it immediately.

### Why MCP Matters

- **Write once, use everywhere** — an MCP server you build works across Claude Desktop, Claude Code, IDEs, and any other MCP-compatible host
- **Separation of concerns** — the application providing context (the server) is decoupled from the application using that context (the LLM/client)
- **Standardised primitives** — every MCP server exposes the same three building blocks: Tools, Resources, and Prompts
- **Security boundary** — servers control exactly what data and actions they expose; the LLM never gets direct, unrestricted access to your systems
- **Growing ecosystem** — thousands of community MCP servers exist for GitHub, Slack, databases, file systems, and more

### MCP's Three Core Primitives

| Primitive | Analogy | Purpose |
|-----------|---------|---------|
| **Tools** | POST endpoint | Functions the LLM can call to perform actions or computations |
| **Resources** | GET endpoint | Data the LLM can read to load into its context |
| **Prompts** | Reusable template | Pre-built, parameterised interaction patterns |

```python
# A taste of what's coming — a complete (if minimal) MCP server
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Demo")

@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b

if __name__ == "__main__":
    mcp.run()
```

**Explanation:** `FastMCP` is the high-level, decorator-based interface for building MCP servers in Python. The `@mcp.tool()` decorator turns a plain Python function into an MCP tool — the function's type hints automatically generate the input schema, and the docstring becomes the tool's description shown to the LLM. We'll unpack every part of this in the sections that follow.

---

## 2. MCP Architecture

MCP follows a **client-server architecture** built on JSON-RPC 2.0 messaging. Understanding the roles of each component is essential before writing any code.

### The Three Roles

| Role | Description | Examples |
|------|-------------|----------|
| **Host** | The AI application the user interacts with | Claude Desktop, Claude Code, an IDE |
| **Client** | Lives inside the host; manages one connection to one MCP server | Built into Claude Desktop/Code automatically |
| **Server** | Exposes tools, resources, and prompts | A server you build for GitHub, your database, etc. |

A single host can run **multiple MCP clients simultaneously** — one per connected server. For example, Claude Desktop might have one client connected to a GitHub MCP server and another connected to a Slack MCP server at the same time.

### Communication Flow

```
┌─────────────────────────────────────────────────────────┐
│  HOST (e.g., Claude Desktop)                             │
│                                                          │
│   ┌──────────────┐         ┌──────────────┐            │
│   │  MCP Client A │         │  MCP Client B │            │
│   └───────┬──────┘         └───────┬──────┘            │
└───────────┼────────────────────────┼────────────────────┘
            │ JSON-RPC 2.0           │ JSON-RPC 2.0
            ▼                        ▼
   ┌─────────────────┐      ┌─────────────────┐
   │  MCP Server A    │      │  MCP Server B    │
   │  (e.g., GitHub)  │      │  (e.g., Database) │
   └─────────────────┘      └─────────────────┘
```

### A Typical Request Cycle

1. User asks the host a question requiring external data
2. Host's LLM determines a tool call is needed
3. Host asks its MCP client to request the tool list (if not already cached)
4. Client sends a `list_tools` request to the server
5. Server responds with its available tools
6. Host sends the query + available tools to the LLM
7. LLM decides to call a specific tool with specific arguments
8. Host asks the client to execute that tool call
9. Client sends a `call_tool` request to the server
10. Server executes the tool and returns the result
11. Result flows back: server → client → host → LLM
12. LLM generates its final response using the tool result

```python
# Conceptual illustration of the request cycle using the SDK
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client
import asyncio

async def demonstrate_flow():
    server_params = StdioServerParameters(command="python", args=["server.py"])

    # Step 1-2: spawn the server process and connect
    async with stdio_client(server_params) as (read, write):
        async with ClientSession(read, write) as session:
            # Step 3-5: handshake + capability discovery
            await session.initialize()
            tools = await session.list_tools()
            print("Available tools:", [t.name for t in tools.tools])

            # Step 8-10: execute a specific tool
            result = await session.call_tool("add", arguments={"a": 3, "b": 4})
            print("Tool result:", result.content[0].text)

asyncio.run(demonstrate_flow())
```

**Explanation:** `stdio_client()` spawns the server as a subprocess and gives you `read`/`write` streams for communication. `ClientSession` wraps these streams and provides high-level async methods (`initialize()`, `list_tools()`, `call_tool()`) that handle the JSON-RPC message formatting for you — you never construct raw protocol messages by hand.

---

## 3. Transport Agnostic Communication

MCP is **transport agnostic** — the protocol itself (JSON-RPC 2.0 messages) is the same regardless of how those messages physically travel between client and server. The SDK supports three primary transports.

| Transport | Use Case | How It Works |
|-----------|----------|---------------|
| **stdio** | Local servers, Claude Desktop, Claude Code | Server runs as a subprocess; communicates via standard input/output |
| **Streamable HTTP** | Remote servers, web deployments | Server runs independently; client connects over HTTP |
| **SSE (Server-Sent Events)** | Older remote transport (being phased toward Streamable HTTP) | One-way server-to-client event stream over HTTP |

### stdio Transport (Local)

```python
# server.py — runs as a subprocess, communicates over stdin/stdout
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Local Server")

@mcp.tool()
def get_local_time() -> str:
    """Get the current local time."""
    from datetime import datetime
    return datetime.now().isoformat()

if __name__ == "__main__":
    mcp.run()   # defaults to stdio transport
```

```python
# client.py — spawns server.py as a subprocess
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client
import asyncio

async def main():
    params = StdioServerParameters(command="python", args=["server.py"])
    async with stdio_client(params) as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()
            result = await session.call_tool("get_local_time", {})
            print(result.content[0].text)

asyncio.run(main())
```

**Explanation:** With stdio, there's no network involved — the client literally starts the server as a child process and pipes data through standard input/output. This is the standard transport for Claude Desktop and Claude Code, where the server runs on the same machine as the host.

### Streamable HTTP Transport (Remote)

```python
# server.py — runs as a standalone HTTP server
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Remote Server", json_response=True)

@mcp.tool()
def get_weather(city: str) -> str:
    """Get current weather for a city."""
    return f"The weather in {city} is sunny, 24°C."

if __name__ == "__main__":
    mcp.run(transport="streamable-http")   # serves over HTTP
```

```python
# client.py — connects to the running HTTP server
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client
import asyncio

SERVER_URL = "http://127.0.0.1:8000/mcp"

async def main():
    async with streamablehttp_client(SERVER_URL) as (read, write, get_session_id):
        async with ClientSession(read, write) as session:
            await session.initialize()
            result = await session.call_tool("get_weather", {"city": "Hyderabad"})
            print(result.content[0].text)

asyncio.run(main())
```

**Explanation:** With `streamable-http`, the server runs independently (like any web server) and the client connects via a URL instead of spawning a process. This is necessary for remote/cloud-hosted MCP servers that multiple clients across different machines need to reach.

---

## 4. Authentication and Permissions

When MCP servers are exposed remotely (over HTTP), authentication becomes essential — you don't want anyone on the internet calling your tools. MCP supports **OAuth 2.1** for remote server authorisation.

```python
# Conceptual client-side OAuth flow using the SDK's auth helpers
from mcp.client.auth import OAuthClientProvider, TokenStorage
from mcp.shared.auth import OAuthToken, OAuthClientInformationFull

class InMemoryTokenStorage(TokenStorage):
    """Minimal in-memory token storage for demonstration."""
    def __init__(self):
        self.tokens: OAuthToken | None = None
        self.client_info: OAuthClientInformationFull | None = None

    async def get_tokens(self) -> OAuthToken | None:
        return self.tokens

    async def set_tokens(self, tokens: OAuthToken) -> None:
        self.tokens = tokens

    async def get_client_info(self) -> OAuthClientInformationFull | None:
        return self.client_info

    async def set_client_info(self, client_info: OAuthClientInformationFull) -> None:
        self.client_info = client_info
```

**Explanation:** `TokenStorage` is an abstract interface the SDK provides — you implement how tokens are persisted (in-memory for testing, a database or secure keychain for production). The SDK then handles the OAuth 2.1 authorisation code flow, PKCE, and token refresh automatically using your storage implementation.

### Local (stdio) Servers Don't Need OAuth

Since stdio servers run as a local subprocess on the user's own machine, the operating system's process boundaries are the security mechanism — there's no network exposure, so OAuth isn't required for purely local tools.

### Permission Scoping at the Tool Level

A simpler, very common pattern for permission control is **input validation and scoped credentials within your tool functions themselves**:

```python
from mcp.server.fastmcp import FastMCP
import os

mcp = FastMCP("Scoped Server")

ALLOWED_DIRECTORIES = {"/home/user/documents", "/home/user/projects"}

@mcp.tool()
def read_file(file_path: str) -> str:
    """Read a file's contents. Restricted to allowed directories only."""
    abs_path = os.path.abspath(file_path)

    if not any(abs_path.startswith(allowed) for allowed in ALLOWED_DIRECTORIES):
        raise ValueError(
            f"Access denied: {file_path} is outside allowed directories"
        )

    with open(abs_path, "r") as f:
        return f.read()
```

**Explanation:** Even without OAuth, your tool functions are the last line of defence. Always validate inputs and restrict what a tool is permitted to touch — never assume the LLM will only request "safe" operations. Raising a clear `ValueError` here also lets the calling LLM understand why the request failed and potentially retry with different input.

---
## 5. Setting up an MCP Server

Building an MCP server means exposing **Tools**, **Resources**, and **Prompts** that a client can discover and use. The `FastMCP` class is the recommended high-level API — it uses Python decorators to register each capability with minimal boilerplate.

```bash
pip install mcp
```

### Tools — Functions the LLM Can Call

```python
# server.py
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("My First Server")

@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b

@mcp.tool()
def search_products(query: str, max_results: int = 5) -> list[str]:
    """
    Search the product catalog by keyword.

    Args:
        query: The search term to look for
        max_results: Maximum number of results to return
    """
    catalog = ["Widget Pro", "Widget Lite", "Gadget X", "Gizmo 3000"]
    matches = [p for p in catalog if query.lower() in p.lower()]
    return matches[:max_results]

if __name__ == "__main__":
    mcp.run()
```

**Explanation:** Each `@mcp.tool()` decorated function becomes callable by the LLM. FastMCP inspects the **type hints** (`a: int`, `query: str`) to automatically build a JSON Schema describing the tool's expected arguments — this is what the LLM sees to understand how to call it correctly. The **docstring** becomes the tool's description. You never write JSON Schema by hand.

### Resources — Data the LLM Can Read

```python
@mcp.resource("greeting://{name}")
def get_greeting(name: str) -> str:
    """Get a personalized greeting"""
    return f"Hello, {name}!"

@mcp.resource("config://app-settings")
def get_app_settings() -> str:
    """Static resource — no parameters, fixed URI"""
    import json
    return json.dumps({"theme": "dark", "language": "en"})
```

**Explanation:** Resources are read-only — think of them like a GET endpoint. The `{name}` syntax in `"greeting://{name}"` creates a **templated resource**: the SDK automatically parses the URI and passes `name` as a function argument. Resources are used to load information *into* the LLM's context, as opposed to tools, which are used to *perform actions*.

### Prompts — Reusable Interaction Templates

```python
@mcp.prompt()
def greet_user(name: str, style: str = "friendly") -> str:
    """Generate a greeting prompt"""
    styles = {
        "friendly": "Please write a warm, friendly greeting",
        "formal":   "Please write a formal, professional greeting",
        "casual":   "Please write a casual, relaxed greeting",
    }
    return f"{styles.get(style, styles['friendly'])} for someone named {name}."
```

**Explanation:** Prompts are pre-built, parameterised templates that server authors design with domain expertise — instead of every user writing ad-hoc prompts, the server provides a tested, high-quality template. In client applications, prompts typically appear as slash commands or autocomplete options.

### Running Your Server

```bash
# Run directly
python server.py

# Run with the MCP Inspector for interactive testing (recommended during development)
mcp dev server.py
# Opens a browser UI where you can manually test tools, resources, and prompts
```

---

## 6. Setting up an MCP Client

The client is the **communication bridge** — it lives inside a host application and manages the connection to one specific MCP server.

```python
# client.py
import asyncio
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

async def main():
    # Define how to launch the server
    server_params = StdioServerParameters(
        command="python",       # the executable to run
        args=["server.py"],     # arguments (the server script)
        env=None                # optional environment variables
    )

    # Spawn the server process and connect
    async with stdio_client(server_params) as (read, write):
        async with ClientSession(read, write) as session:
            # Perform the MCP handshake — required before any other calls
            await session.initialize()

            # Discover what the server offers
            tools = await session.list_tools()
            print("Available tools:", [t.name for t in tools.tools])

            # Call a tool
            result = await session.call_tool("add", arguments={"a": 3, "b": 4})
            print("Tool result:", result.content[0].text)

            # Read a resource
            greeting = await session.read_resource("greeting://Karthik")
            print("Resource content:", greeting)

if __name__ == "__main__":
    asyncio.run(main())
```

**Explanation:** `stdio_client()` is an async context manager — it spawns the server as a subprocess and yields `read`/`write` streams once the connection is established, then automatically cleans up the subprocess when the `with` block exits. `ClientSession` wraps these streams with high-level, typed methods. `session.initialize()` performs the MCP handshake (protocol version negotiation and capability exchange) and **must** be called before any other session method.

### Building a Reusable Client Class

```python
import asyncio
from contextlib import AsyncExitStack
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

class MCPClient:
    """A reusable wrapper around a single MCP server connection."""

    def __init__(self):
        self.session: ClientSession | None = None
        self.exit_stack = AsyncExitStack()

    async def connect(self, server_script: str):
        is_python = server_script.endswith(".py")
        command = "python" if is_python else "node"

        server_params = StdioServerParameters(command=command, args=[server_script])

        stdio_transport = await self.exit_stack.enter_async_context(
            stdio_client(server_params)
        )
        read, write = stdio_transport
        self.session = await self.exit_stack.enter_async_context(
            ClientSession(read, write)
        )
        await self.session.initialize()

        tools = await self.session.list_tools()
        print("Connected. Tools:", [t.name for t in tools.tools])

    async def call_tool(self, name: str, arguments: dict):
        return await self.session.call_tool(name, arguments)

    async def cleanup(self):
        await self.exit_stack.aclose()


async def main():
    client = MCPClient()
    try:
        await client.connect("server.py")
        result = await client.call_tool("add", {"a": 10, "b": 20})
        print(result.content[0].text)
    finally:
        await client.cleanup()

asyncio.run(main())
```

**Explanation:** `AsyncExitStack` manages the lifecycle of both the subprocess connection and the session together — when `cleanup()` calls `exit_stack.aclose()`, both are torn down cleanly in reverse order, even if an error occurred. This pattern is the standard way to build a long-lived client class that other parts of your application can call into.

---

## 7. Message Flow and Context Management

MCP messages follow the **JSON-RPC 2.0** specification — every request has a method name and parameters, and every response has a matching ID linking it back to its request.

```python
# What's happening under the hood when you call session.call_tool()
# (You never write this directly — the SDK generates it for you)

# Request sent to server:
{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/call",
    "params": {
        "name": "add",
        "arguments": {"a": 3, "b": 4}
    }
}

# Response received from server:
{
    "jsonrpc": "2.0",
    "id": 1,
    "result": {
        "content": [{"type": "text", "text": "7"}],
        "isError": False
    }
}
```

**Explanation:** The `id` field links each response to its originating request, allowing multiple requests to be in flight concurrently without confusion. The SDK's `ClientSession.call_tool()` method constructs this exact JSON-RPC request, sends it, waits for the matching response, and returns it as a typed `CallToolResult` object — so your Python code only ever deals with native objects, never raw JSON.

### Managing Context Across a Session

Once a `ClientSession` is initialised, it stays alive for the duration of your `with` block — meaning you can make multiple calls using the same connection without re-handshaking each time.

```python
async def multi_step_workflow():
    async with stdio_client(server_params) as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()   # handshake happens ONCE

            # Multiple calls reuse the same established session
            tools     = await session.list_tools()
            resources = await session.list_resources()
            prompts   = await session.list_prompts()

            result1 = await session.call_tool("add", {"a": 1, "b": 2})
            result2 = await session.call_tool("add", {"a": result1.content[0].text, "b": 5})
```

**Explanation:** The session object itself is your "context" — it holds the connection state, negotiated capabilities, and any pending requests. As long as you're inside the `async with ClientSession(...)` block, you can freely chain calls and even pass the result of one call as input to another, as shown above.

---
## 8. Multi-turn Conversations in MCP

In real applications, a single user question often requires the LLM to call **multiple tools sequentially** — using the result of one call to inform the next. This is handled by a loop on the **host** side, not inside MCP itself: MCP just provides the tool-calling mechanism.

```python
import asyncio
import json
from anthropic import Anthropic
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

anthropic = Anthropic()

async def run_conversation(session: ClientSession, user_message: str):
    # Discover available tools and convert to Claude's tool format
    mcp_tools = await session.list_tools()
    claude_tools = [
        {
            "name": tool.name,
            "description": tool.description,
            "input_schema": tool.inputSchema
        }
        for tool in mcp_tools.tools
    ]

    messages = [{"role": "user", "content": user_message}]

    while True:
        response = anthropic.messages.create(
            model="claude-sonnet-4-6",
            max_tokens=1024,
            messages=messages,
            tools=claude_tools
        )

        messages.append({"role": "assistant", "content": response.content})

        if response.stop_reason != "tool_use":
            # Claude is done — extract and return final text
            final_text = "".join(
                block.text for block in response.content if block.type == "text"
            )
            return final_text

        # Claude wants to call one or more tools
        tool_results = []
        for block in response.content:
            if block.type == "tool_use":
                # Delegate the actual execution to the MCP server
                result = await session.call_tool(block.name, block.input)
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": result.content[0].text,
                    "is_error": result.isError
                })

        messages.append({"role": "user", "content": tool_results})
        # Loop continues — Claude may call more tools using these results


async def main():
    server_params = StdioServerParameters(command="python", args=["server.py"])
    async with stdio_client(server_params) as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()
            answer = await run_conversation(
                session,
                "What is 15 plus 27, and then multiply that result by 3?"
            )
            print(answer)

asyncio.run(main())
```

**Explanation:** This pattern connects Claude's tool-use loop directly to an MCP server. The `while True` loop continues as long as Claude's `stop_reason` is `"tool_use"` — each iteration may call one or more MCP tools via `session.call_tool()`, feed the results back to Claude, and let Claude decide whether it needs another tool call or has enough information to answer. The MCP server itself is stateless between calls; **conversation state lives in the `messages` list on the host side**.

---

## 9. Error Handling and Debugging

MCP has built-in conventions for representing tool execution errors — distinguishing between a **protocol-level failure** (the request itself was malformed) and a **tool-level failure** (the tool ran but encountered an error, like invalid business logic input).

### Tool-Level Errors

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Robust Server")

@mcp.tool()
def divide(a: float, b: float) -> float:
    """Divide a by b."""
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b

@mcp.tool()
def get_user(user_id: int) -> dict:
    """Fetch a user by ID."""
    users = {1: {"name": "Karthik"}, 2: {"name": "Alice"}}
    if user_id not in users:
        raise ValueError(f"User with id={user_id} not found")
    return users[user_id]
```

```python
# Client side — checking for errors
result = await session.call_tool("divide", {"a": 10, "b": 0})

if result.isError:
    print(f"Tool failed: {result.content[0].text}")
    # → "Tool failed: Error executing tool divide: Cannot divide by zero"
else:
    print(f"Result: {result.content[0].text}")
```

**Explanation:** When a tool function raises any exception, FastMCP automatically catches it, sets `result.isError = True`, and puts a formatted error message in `result.content`. This is verified, real behaviour — you don't need to manually construct error responses; just raise standard Python exceptions with clear messages, and FastMCP handles the protocol-level formatting. **Always raise exceptions with descriptive messages** — that text is what the LLM sees and uses to potentially retry with corrected input.

### Debugging with the MCP Inspector

```bash
# Launch your server with the visual debugger attached
mcp dev server.py
```

This opens a browser-based UI where you can:
- See all registered tools, resources, and prompts
- Manually invoke any tool with custom arguments and see the raw response
- Test resource reads without writing any client code
- Verify your schemas look correct before connecting a real LLM client

### Client-Side Connection Error Handling

```python
import asyncio
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

async def safe_connect(server_script: str):
    server_params = StdioServerParameters(command="python", args=[server_script])
    try:
        async with stdio_client(server_params) as (read, write):
            async with ClientSession(read, write) as session:
                await session.initialize()
                return session
    except FileNotFoundError:
        print(f"Server script not found: {server_script}")
    except ConnectionError as e:
        print(f"Failed to connect to server: {e}")
    except Exception as e:
        print(f"Unexpected error during connection: {e}")
    return None
```

**Explanation:** Connection-level failures (the server script doesn't exist, the subprocess crashes on startup) are distinct from tool-level errors and surface as standard Python exceptions during `stdio_client()` or `session.initialize()`. Wrap your connection logic accordingly so a bad server doesn't crash your entire host application.

---

## 10. Tool Chaining and Structured Data

Real workflows often require **chaining multiple tool calls** where the output of one feeds into the input of the next — and ensuring tools return well-structured, predictable data the LLM (and your code) can rely on.

```python
from mcp.server.fastmcp import FastMCP
from pydantic import BaseModel

mcp = FastMCP("Structured Server")

# Pydantic models give you automatic validation AND structured output
class WeatherResult(BaseModel):
    city: str
    temperature_c: float
    condition: str

@mcp.tool()
def get_weather(city: str) -> WeatherResult:
    """Get current weather conditions for a city."""
    # In real code: call a weather API
    return WeatherResult(city=city, temperature_c=24.5, condition="Sunny")

@mcp.tool()
def get_current_datetime() -> str:
    """Get the current date and time in ISO format."""
    from datetime import datetime
    return datetime.now().isoformat()

@mcp.tool()
def add_days(date_str: str, days: int) -> str:
    """Add a number of days to an ISO-format date string."""
    from datetime import datetime, timedelta
    dt = datetime.fromisoformat(date_str)
    return (dt + timedelta(days=days)).isoformat()
```

**Explanation:** Returning a **Pydantic model** instead of a plain dict or string gives FastMCP enough information to generate a structured output schema automatically — clients and LLMs can rely on the shape of `WeatherResult` being consistent every time. This is far more robust than returning loosely-formatted strings that need to be re-parsed.

### Chaining Pattern on the Client Side

```python
async def plan_trip(session: ClientSession, city: str, days_from_now: int):
    # Step 1: get current date
    now_result = await session.call_tool("get_current_datetime", {})
    current_date = now_result.content[0].text

    # Step 2: use that date as input to the next tool
    future_result = await session.call_tool(
        "add_days",
        {"date_str": current_date, "days": days_from_now}
    )
    future_date = future_result.content[0].text

    # Step 3: get weather for the destination
    weather_result = await session.call_tool("get_weather", {"city": city})

    return {
        "trip_date": future_date,
        "weather_forecast": weather_result.content[0].text
    }
```

**Explanation:** This is **manual** tool chaining — your application code explicitly sequences the calls. In an LLM-driven agentic workflow (like the conversation loop in Section 8), the LLM itself decides the chaining order based on the user's request; here, you're hardcoding a known sequence, which is appropriate when the workflow steps are fixed and predictable.

---

## 11. Streaming Responses

For long-running tools or large outputs, streaming lets the client receive **incremental progress updates** rather than waiting for the entire operation to complete.

```python
from mcp.server.fastmcp import FastMCP, Context

mcp = FastMCP("Streaming Server")

@mcp.tool()
async def process_large_dataset(file_path: str, ctx: Context) -> str:
    """Process a large dataset, reporting progress as it goes."""
    total_rows = 1000

    for i in range(0, total_rows, 100):
        # Report progress back to the client in real time
        await ctx.report_progress(
            progress=i,
            total=total_rows,
            message=f"Processed {i}/{total_rows} rows"
        )
        # ... actual processing work would happen here ...

    await ctx.report_progress(progress=total_rows, total=total_rows, message="Complete")
    return f"Successfully processed {total_rows} rows"
```

**Explanation:** Injecting a `Context` parameter (FastMCP recognises this by type, not by name) gives your tool function access to `ctx.report_progress()`, which sends incremental progress notifications back to the client over the same connection — useful for long-running operations like large file processing, batch API calls, or multi-step data pipelines where the user benefits from seeing live progress rather than a frozen UI.

### Streamable HTTP for Network Streaming

When using the `streamable-http` transport (covered in Section 3), responses can also be streamed incrementally over the HTTP connection itself — this is what allows remote MCP servers to support the same kind of responsive, real-time interaction as local stdio servers, without waiting for a complete response to be buffered before sending.

---

## 12. Real-world Applications

MCP unlocks several practical patterns that are becoming standard in production AI systems.

### AI Assistants with Tool Access

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("Assistant Tools")

@mcp.tool()
def send_email(to: str, subject: str, body: str) -> str:
    """Send an email on the user's behalf."""
    # integrate with an email API (SendGrid, SES, etc.)
    return f"Email sent to {to}"

@mcp.tool()
def create_calendar_event(title: str, date: str, duration_minutes: int) -> str:
    """Create a calendar event."""
    # integrate with Google Calendar / Outlook API
    return f"Event '{title}' created on {date}"

@mcp.tool()
def search_company_wiki(query: str) -> list[str]:
    """Search the internal company knowledge base."""
    # integrate with Confluence, Notion, or similar
    return [f"Result for: {query}"]
```

This pattern — exposing real business actions as tools — is how products like Claude Desktop become genuine productivity assistants rather than just chatbots.

### RAG Pipelines via MCP

```python
@mcp.tool()
def search_documents(query: str, top_k: int = 5) -> list[dict]:
    """
    Search the document knowledge base using semantic similarity.
    Returns the most relevant chunks for the given query.
    """
    # In real code: embed the query, search ChromaDB/Pinecone/etc.
    results = [
        {"text": "Relevant chunk 1...", "source": "report.pdf", "page": 3},
        {"text": "Relevant chunk 2...", "source": "report.pdf", "page": 7},
    ]
    return results[:top_k]
```

**Explanation:** Wrapping a RAG retrieval system as an MCP tool means **any** MCP-compatible host can query your document knowledge base — not just one specific chatbot you built. The retrieval logic (chunking, embeddings, vector search) lives entirely on the server side, decoupled from whichever LLM application is consuming it.

### Database & API Integrations

The broader pattern across all real-world MCP servers: wrap an existing system (database, SaaS API, internal microservice) behind a small set of well-designed tools, and any MCP host instantly gains the ability to query and act on that system — without bespoke integration code per AI application.

---

## 13. Best Practices for MCP Development

A checklist distilled from the patterns above:

- **Use descriptive tool names and docstrings** — the LLM relies entirely on the name, description, and parameter names to decide when and how to call your tool. Vague names like `process()` lead to misuse; `calculate_monthly_payment()` is unambiguous.

- **Validate inputs and raise clear errors** — as shown in Section 9, exceptions become the error message the LLM sees. A clear `ValueError("user_id must be positive")` lets the LLM self-correct; a generic crash does not.

- **Keep tools focused and composable** — prefer several small, single-purpose tools (`get_current_datetime`, `add_duration`) over one giant tool that tries to do everything. This mirrors the Unix philosophy and lets the LLM combine tools creatively for tasks you didn't explicitly anticipate.

- **Use Pydantic models for structured output** — as in Section 10, returning typed models instead of loose strings gives both the LLM and any downstream code a reliable, predictable shape to work with.

- **Choose the right transport for the job** — stdio for local/desktop integrations (Claude Desktop, Claude Code), Streamable HTTP for remote/multi-user deployments that need OAuth and network access.

- **Test with the MCP Inspector before connecting a real client** — `mcp dev server.py` catches schema and logic issues early, without needing a full LLM conversation loop to debug.

- **Scope permissions defensively** — as shown in Section 4, never assume the LLM will only request safe operations; your tool functions are the actual security boundary.

- **Don't over-engineer authentication for local tools** — OAuth adds real complexity that's simply unnecessary for stdio servers running on the user's own machine; reserve it for genuinely remote, multi-tenant deployments.

- **Log on the server side** — since stdio servers communicate over stdout (which carries protocol messages), use a separate logging mechanism (write to stderr or a log file) rather than `print()` to stdout, which would corrupt the JSON-RPC stream.

---

## 🚀 Next Steps

You now have a solid, verified foundation in MCP — from architecture through production patterns. Here's where to go from here:

- 🔧 **Build a real server** — wrap something you actually use (a personal API, a local tool, a database) as an MCP server and connect it to Claude Desktop
- 🧪 **Use the MCP Inspector constantly** — `mcp dev server.py` should be your default workflow while iterating on tool design
- 📖 **Official documentation** — [modelcontextprotocol.io](https://modelcontextprotocol.io) for the full specification, and [github.com/modelcontextprotocol/python-sdk](https://github.com/modelcontextprotocol/python-sdk) for SDK reference and examples
- 🔌 **Explore the server registry** — thousands of community MCP servers already exist (GitHub, Slack, databases, file systems) — browse before building your own from scratch
- 🤝 **Try FastMCP's advanced features** — component versioning, granular authorization, and OpenTelemetry instrumentation for production-grade servers
- 💬 **Open a GitHub Discussion** — found an error, have a cleaner pattern, or want to add a topic? All contributions welcome!
- ⭐ **Star the repo** — if these notes helped you, a star helps others discover this resource

---

<div align="center">

Made with 🔌 by [Karthik Boodidha](https://www.linkedin.com/in/karthik-boodidha)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/karthik-boodidha)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Karthik-1221)
[![Portfolio](https://img.shields.io/badge/Portfolio-FF6B35?style=flat-square&logo=codeforces&logoColor=white)](https://codebasics.io/portfolio/Karthik-Boodidha)
[![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white)](https://www.kaggle.com/boodidhakarthik)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtube.com/@learndatasciencewithkarthik)

</div>
