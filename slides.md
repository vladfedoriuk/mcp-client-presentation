---
theme: unicorn
highlighter: shiki
lineNumbers: false
drawings:
  persist: false
transition: slide-left
---

# Beyond the Server

The Technical Challenges of Developing an MCP Client


<div class="pt-12">
  <span class="opacity-75">Vladyslav Fedoriuk</span>
</div>

---

# The AI Explosion

<div v-click class="flex justify-center">
<img src="/static/mcp-servers-meme.jpg" class="h-80 rounded shadow opacity-100 mx-auto" />
</div>

---

# What is MCP?

<div class="grid grid-cols-2 gap-8 items-center">
<div>
Think of MCP like a USB-C port for AI applications.
</div>
<div>
<img src="/static/mcp-simple-diagram.avif" class="rounded shadow mx-auto" />
</div>
</div>

---

# MCP Registries

<div class="grid grid-cols-2 gap-8 items-centers">
<div>
The MCP Registry is one of the most recent additions to the MCP Ecosystem.

GitHub is one of the earliest adopters.

<div class="p-4 mt-4 text-center bg-gray-100 rounded-lg">
"Think of registries as an app store for MCPs"
</div>

</div>
<div>
<img src="/static/github-registry.png" class="h-70 rounded shadow object-contain mx-auto" />
</div>
</div>

---
layout: center
---

# So how do you actually use these?

---

# MCP Clients

MCP clients are instantiated by host applications to communicate with particular MCP servers.

<div class="grid grid-cols-4 gap-4 mt-8 items-center justify-items-center">
  <img src="/static/claude-code-logo.png" class="h-20 object-contain" />
  <img src="/static/cursor-client.png" class="h-20 object-contain" />
  <img src="/static/gemini-cli-client.png" class="h-20 object-contain" />
  <img src="/static/zed-client.png" class="h-20 object-contain" />
</div>

---
layout: two-cols
---
# MCP Client Landscape

<div class="flex justify-center">
  <img src="/static/example-mcp-client.png" class="h-80 rounded shadow mx-auto" />
</div>

::right::


<div v-click class="mt-4">
Anthropic even keeps a reference list of <strong class="text-green-500">example MCP clients</strong> on the official MCP documentation.
</div>

<div v-click class="mt-4">
If you pay a closer look, you will notice that most of these are either some <strong>CLIs</strong>, <strong>desktop applications</strong> or <strong>libraries</strong> in specific languages.
</div>

<div v-click class="mt-4">
Only very few of these actually run <strong>remotely</strong> (e.g., ChatGPT or Claude.ai itself).
</div>

---

# What is a Remote MCP Client?

<div class="h-full flex flex-col justify-center">

<div class="grid grid-cols-2 gap-8 items-center">

<div class="flex justify-center">

```mermaid {theme: 'default', scale: 0.8}
graph LR
    U1[User 1] --> RC[Remote MCP Client]
    U2[User 2] --> RC
    U3[User 3] --> RC
    RC --> SA[MCP Server A]
    RC --> SB[MCP Server B]
    RC --> SC[MCP Server C]
    
    style RC fill:lightblue,stroke:blue,color:black
    style U1 fill:lightgreen,stroke:green,color:black
    style U2 fill:lightgreen,stroke:green,color:black
    style U3 fill:lightgreen,stroke:green,color:black
    style SA fill:lightyellow,stroke:orange,color:black
    style SB fill:lightyellow,stroke:orange,color:black
    style SC fill:lightyellow,stroke:orange,color:black
```

</div>

<div>

<div class="text-xl mb-6">
  Like a Remote HTTP server, but for clients:
</div>

<div v-click class="text-lg opacity-80 mb-4">
  &bull; Runs on separate infrastructure
</div>

<div v-click class="text-lg opacity-80 mb-4">
  &bull; Serves multiple users simultaneously
</div>

<div v-click class="text-lg opacity-80">
  &bull; Connects to multiple MCP servers
</div>

</div>

</div>

</div>


---

# Example: Claude.ai

<div class="h-full flex flex-col justify-center">

<div class="text-center mb-6">

<div class="text-xl mb-4">
  Claude.ai is a great example of a remote MCP client
</div>

<div v-click class="text-lg opacity-80 mb-3">
  They call MCP servers <strong>"Connectors"</strong>
</div>

<div v-click class="text-lg opacity-80 mb-3">
  Each connector is essentially a remote MCP client instance
</div>

<div v-click class="text-lg opacity-80">
  You can even bring your own!
</div>

</div>

<div v-click class="grid grid-cols-2 gap-4 px-12">
  <img src="/static/claude-connectors.png" class="rounded shadow h-60 object-contain mx-auto" />
  <img src="/static/1-add-connector.avif" class="rounded shadow h-60 object-contain mx-auto" />
</div>

</div>

---
layout: two-cols
---
# "Build an MCP Client"

<div class="mt-4">
In the official documentation, there is a "Build an MCP Client" page, where they clearly provide you a step-by-step guidance on how to build a client, defaulting to the local one.
</div>

<div v-click class="mt-4">
It looks almost like <span class="text-red-500">Anthropic doesn't want people to build remote MCP clients</span>.
</div>

::right::

<div class="transform scale-80 origin-top-left">

```python
async def connect_to_server(self, server_script_path: str):
    """Connect to an MCP server

    Args:
        server_script_path: 
            Path to the server script (.py or .js)
    """
    is_python = server_script_path.endswith('.py')
    is_js = server_script_path.endswith('.js')
    if not (is_python or is_js):
        raise ValueError(
            "Server script must be a .py or .js file"
        )

    command = "python" if is_python else "node"
    server_params = StdioServerParameters(
        command=command,
        args=[server_script_path],
        env=None
    )

    stdio_transport = (
        await self.exit_stack.enter_async_context(
            stdio_client(server_params)
        )
    )
    self.stdio, self.write = stdio_transport
    self.session = (
        await self.exit_stack.enter_async_context(
            ClientSession(self.stdio, self.write)
        )
    )

    await self.session.initialize()
```

</div>

---
layout: two-cols
---
# The "Hidden" Client

<div class="flex justify-center items-center">
  <img src="/static/example-remote-mcp-client.png" class="h-96 rounded shadow mx-auto" />
</div>

::right::

<div class="p-4">

After some digging, I found a repository in the Model Context Protocol organization:

<div class="my-4">
<code>example-remote-client</code>
</div>

It says it is a <strong class="text-red-500">work in progress</strong> and is not documented anywhere.

</div>

---
layout: default
---

# Local Storage for "Remote" Data
The most interesting file is `example-remote-client/src/mcp/connection.ts`

After digging in a bit more, it became clear that the remote part ended when all the data is being stored and retrieved from the localstorage.

However, we can still learn a lot from this example.

<div class="transform scale-75 origin-top-left">

```typescript {maxHeight:'400px'}
clientInformation(): OAuthClientInformation | undefined {
  const serverKey = this.getServerKey();
  const stored = localStorage.getItem(`mcp_oauth_client_${serverKey}`);
  return stored ? JSON.parse(stored) : undefined;
}

async saveClientInformation(clientInformation: OAuthClientInformation): Promise<void> {
  const serverKey = this.getServerKey();
  localStorage.setItem(`mcp_oauth_client_${serverKey}`, JSON.stringify(clientInformation));
}

tokens(): OAuthTokens | undefined {
  const stored = localStorage.getItem(`mcp_oauth_tokens_${this.connectionId}`);
  return stored ? JSON.parse(stored) : undefined;
}

async saveTokens(tokens: OAuthTokens): Promise<void> {
  localStorage.setItem(`mcp_oauth_tokens_${this.connectionId}`, JSON.stringify(tokens));
}
```

</div>

---
layout: center
---

# What do we need to build one?

---


# Configuration

Most applications supporting MCP servers store the configuration metadata in some form of JSON.

<div class="grid grid-cols-2 gap-4 mt-4">

<div v-click="1">

### Local (stdio)

<div class="transform scale-85 origin-top-left">

```json {4,5}
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "mcp-server"],
      "env": {
        "API_KEY": "value"
      }
    }
  }
}
```

</div>

</div>

<div v-click="1" class="flex flex-col justify-center text-sm">

The client launches the MCP server as a subprocess and communicates with it over <code>stdin</code> and <code>stdout</code>.

</div>

<div v-click="2">

### Remote (HTTP)

<div class="transform scale-85 origin-top-left">

```json {4}
{
  "mcpServers": {
    "remote-server": {
      "url": "https://api.example.com/mcp",
    }
  }
}
```

</div>

</div>

<div v-click="2" class="flex flex-col justify-center text-sm">

The client communicates with an MCP server running on a remote machine via HTTP, optionally using Server-Sent Events (SSE) for streaming.

</div>

</div>

---
layout: center
---

# What tooling do we have?

---


# FastMCP

<div class="h-full flex flex-col justify-center">

<div class="grid grid-cols-[1fr_2fr] gap-4">

<div class="flex flex-col justify-center">
<img src="/static/fastmcp-watercolor-waves.avif" class="h-40 object-contain rounded shadow mx-auto" />
  <div class="mt-4 text-sm opacity-80 text-center">
    Want to build a custom AI-powered workflow? <code>fastmcp</code> is your starting point. It provides a simple, direct way to interact with any MCP server.
  </div>
</div>

<div class="text-xs transform scale-90 origin-top-left">

```python {5-9}
import asyncio
from fastmcp import Client

async def main():
    async with Client("https://gofastmcp.com/mcp") as client:
        result = await client.call_tool(
            name="SearchFastMcp", 
            arguments={"query": "deploy a FastMCP server"}
        )
    print(result)

asyncio.run(main())
```

</div>

</div>

</div>

---

# mcp-use

<div class="h-full flex flex-col justify-center">

<div class="grid grid-cols-[1fr_2fr] gap-4">

<div class="flex flex-col justify-center">
  <img src="/static/mcp-use.svg" class="h-40 object-contain rounded shadow bg-white p-4 mx-auto" />
  <div class="mt-4 text-sm opacity-80 text-center">
    Ready to orchestrate multiple tools? <code>mcp-use</code> lets you manage and interact with a whole suite of MCP servers from a single client.
  </div>
</div>

<div class="transform scale-90 origin-top-left">

```python {4-15,17-18}
import asyncio
from mcp_use import MCPClient

async def main():
    config = {
        "mcpServers": {
            "calculator": {
                "command": "npx",
                "args": ["-y", "@modelcontextprotocol/server-everything"]
            }
        }
    }

    client = MCPClient.from_dict(config)
    await client.create_all_sessions()

    session = client.get_session("calculator")
    result = await session.call_tool(name="add", arguments={"a": 5, "b": 3})

    print(f"Result: {result.content[0].text}")
    await client.close_all_sessions()

asyncio.run(main())
```

</div>

</div>

</div>

---

# PydanticAI

<div class="h-full flex flex-col justify-center">

<div class="grid grid-cols-[1fr_2fr] gap-4">

<div class="flex flex-col justify-center">
  <img src="/static/pydantic-ai-light.svg" class="h-40 object-contain rounded shadow bg-white p-4 mx-auto" />
  <div class="mt-4 text-sm opacity-80 text-center">
    Go beyond simple tool calls and build intelligent agents. <code>PydanticAI</code> leverages MCP servers as a powerful toolset for your agents.
  </div>
</div>

<div class="text-xs">

```python {4,5,8}
from pydantic_ai import Agent
from pydantic_ai.mcp import MCPServerStreamableHTTP

server = MCPServerStreamableHTTP('http://localhost:8000/mcp')  
agent = Agent('gateway/openai:gpt-5', toolsets=[server])  

async def main():
    result = await agent.run('What is 7 plus 5?')
    print(result.output)
    #> The answer is 12.
```

</div>

</div>

</div>

---

# Official Python MCP SDK

<div class="h-full flex flex-col justify-center">

<div class="flex flex-col items-center">

<div class="text-sm opacity-80 mb-2 text-center">
  All previous libraries use the official Python MCP SDK. Use it directly for maximum control.
</div>

<div class="text-xs w-full max-w-3xl">

```python {8-11}
import asyncio

from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client

async def main():
    # Connect to a streamable HTTP server
    async with streamablehttp_client("http://localhost:8000/mcp") as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()
            tools = await session.list_tools()
            print(f"Available tools: {[tool.name for tool in tools.tools]}")

if __name__ == "__main__":
    asyncio.run(main())
```

</div>

</div>

</div>

---

# The Challenge

<div class="h-full flex flex-col justify-center">

<div class="text-center">

<div class="text-2xl mb-8">
  All of these tools work great for <span class="text-green-500">local client development</span>
</div>

<div v-click class="text-2xl mb-8">
  But fall short for <span class="text-red-500">remote client development</span>
</div>

<div v-click class="text-lg opacity-70 mt-8">
  (even the official SDK)
</div>

</div>

</div>

---

# The Main Pain Point

<div class="h-full flex flex-col justify-center">

<div class="text-center">

<div class="text-3xl font-bold mb-8">
  🔐 Authorization
</div>

<div v-click class="text-lg opacity-80">
  Each user needs to be authenticated separately and associated with a dedicated connection
</div>

</div>

</div>


---
layout: center
---

# A quick introdcution to MCP Authorization

---

# MCP Authorization: OAuth 2.1

<div class="h-full flex flex-col justify-center">

<div class="text-center mb-6">
  <div class="text-lg opacity-80 mb-3">
    March 2025: MCP officially adopted <strong>OAuth 2.1</strong> as its standardized authorization framework
  </div>
  <div class="text-lg opacity-80 mb-3">
    ✨ <strong>June 2025 Revision:</strong> Clear separation of MCP Server from Authorization Server
  </div>
  <div class="text-base opacity-70 italic">
    An MCP client acts as an OAuth 2.1 client, making protected resource requests on behalf of a resource owner
  </div>
</div>

<div class="grid grid-cols-2 gap-6 text-sm">
  <div v-click>
    <div class="font-bold mb-2">🔒 PKCE Required</div>
    <div class="opacity-80">Proof Key for Code Exchange prevents token interception and code injection attacks</div>
  </div>
  <div v-click>
    <div class="font-bold mb-2">🔍 Metadata Discovery</div>
    <div class="opacity-80">Protected Resource Metadata and Authorization Server Metadata provide OAuth config (endpoints, scopes) for automatic client setup</div>
  </div>
  <div v-click>
    <div class="font-bold mb-2">⚡ Dynamic Client Registration</div>
    <div class="opacity-80">Clients register on-the-fly without manual setup or hardcoded IDs</div>
  </div>
  <div v-click>
    <div class="font-bold mb-2">🌐 Third-Party Auth</div>
    <div class="opacity-80">Delegate to external IdPs</div>
  </div>
</div>

</div>

---

# Auth Flow: 1. The Initial Request

An unauthenticated request is met with a `401`. The response header points to the server's "Protected Resource Metadata".

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer realm="mcp.example.com",
  resource_metadata_uri="https://mcp.example.com/.well-known/oauth-protected-resource"
```

<div class="text-sm opacity-80 mt-4">
This kicks off the standardized OAuth 2.1 authorization flow.
</div>

---

# Auth Flow: 2. Metadata Discovery

The client performs two metadata discovery steps:

1. **Protected Resource Metadata (PRM)**: Fetches the PRM document to learn about the authorization server(s), supported scopes, and resource information
2. **Authorization Server Metadata**: Discovers the authorization server's endpoints and capabilities

<div class="grid grid-cols-2 gap-4 text-xs">
<div>

**Protected Resource Metadata**
(`/.well-known/oauth-protected-resource`)

```json
{
  "resource": "https://mcp.example.com/mcp",
  "authorization_servers": [
    "https://auth.example.com"
  ],
  "scopes_supported": ["mcp:tools"]
}
```
</div>
<div>

**Authorization Server Metadata**
(`/.well-known/oauth-authorization-server`)

```json
{
  "issuer": "https://auth.example.com",
  "authorization_endpoint": "...",
  "token_endpoint": "...",
  "registration_endpoint": "..."
}
```
</div>
</div>

---

# Auth Flow: 3. Client Registration

The client registers with the authorization server, either by using pre-registered credentials or through **Dynamic Client Registration (DCR)**.

With DCR, the client sends its information to the `registration_endpoint`:
<div class="transform scale-85 origin-top-left">

```json
{
  "client_name": "My MCP Client",
  "redirect_uris": ["http://localhost:3000/callback"],
  "grant_types": ["authorization_code", "refresh_token"],
  "response_types": ["code"]
}
```
</div>

---

# Auth Flow: 4. User Authorization

The client redirects the user to the auth server to log in and consent. PKCE and the `resource` parameter are used for security.

```http
GET /authorize?
  response_type=code&
  client_id=...&
  redirect_uri=...&
  scope=mcp:tools&
  state=...&
  code_challenge=...&
  code_challenge_method=S256&
  resource=https://mcp.example.com/mcp
```

<div class="text-sm opacity-80 mt-4">
The `resource` parameter binds the token to our specific MCP server, preventing misuse.
</div>

---

# Auth Flow: 5. The Token Exchange

The client exchanges the temporary `code` for a real `access_token` by sending the `code_verifier`.

<div class="grid grid-cols-2 gap-4 text-xs">
<div>

**Token Request** (`POST /token`)

```json
{
  "grant_type": "authorization_code",
  "code": "...",
  "redirect_uri": "...",
  "client_id": "...",
  "code_verifier": "..."
}
```
</div>
<div>

**Token Response**

```json
{
  "access_token": "...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "..."
}
```
</div>
</div>

---

# Auth Flow: 6. Authenticated Requests

The client now includes the `access_token` in the `Authorization` header for all subsequent requests to the MCP server.

```http
GET /mcp HTTP/1.1
Host: mcp.example.com
Authorization: Bearer eyJhbGciOiJIUz...
```

<div class="text-sm opacity-80 mt-4">
The MCP server validates this token on every request before processing it.
</div>

---

# FastMCP with OAuth

```python
from fastmcp import Client

# Uses default OAuth settings
async with Client("https://fastmcp.cloud/mcp", auth="oauth") as client:
    await client.ping()
```

<div class="text-sm opacity-80 mt-4">
The fact that it bases on the industry standard protocols, make it possible to write code like this.
</div>

---
layout: center
---

# So, What's the Catch?

---

# mcp-sdk

If we look into what it enables us auth-wise, we would find the following:

```python
class TokenStorage(Protocol):
    ...

@dataclass
class OAuthContext:
    """OAuth flow context."""

    server_url: str
    client_metadata: OAuthClientMetadata
    storage: TokenStorage
    redirect_handler: Callable[[str], Awaitable[None]] | None
    callback_handler: Callable[[], Awaitable[tuple[str, str | None]]] | None
    ...

class OAuthClientProvider(httpx.Auth):
    ...
```

<div class="mt-4">

It expects us to provide `redirect_handler` and `callback_handler`.

Basically performing the authorization URL redirection and callback handling within the same auth flow and the same process, waiting for each stage to be completed.

</div>

---

# The Main Problem

The `mcp-sdk` approach works great for local tools like `fastmcp`.

`fastmcp` simply opens a browser for the authorization URL:

```python
logger.info(f"OAuth authorization URL: {authorization_url}")
webbrowser.open(authorization_url)
```

And spins up a temporary local server to track the callback:

```python
# Create server with result tracking
server: Server = create_oauth_callback_server(
    port=self.redirect_port,
    server_url=self.server_base_url,
    result_container=result,
    result_ready=result_ready,
)
```

<div class="mt-8 text-xl text-red-500 font-bold">
  But this fails to meet the needs of remote clients.
</div>
---

# Remote Client Requirements

For a remote client, the architecture changes significantly:

<v-clicks>

- **Asynchronous Authorization**:
  - Redirection to the authorization URL and callback handling happen asynchronously.
  - They might occur in different services, on different physical machines, or be handled by different processes.

- **Distributed Nature**:
  - The process initiating the auth flow might not be the one receiving the callback.
  - We need a way to coordinate this distributed state.

</v-clicks>

---

# State Persistence

Because of the distributed nature, we need to persist the authentication session state between requests and server restarts.

<v-clicks>

- **Session Data**:
  - **PKCE Code Verifier**: Must be stored to verify the callback.
  - **Session State**: To prevent CSRF attacks and track the user's context.

</v-clicks>

---

# Security & Secrets Management

Building a remote client means implementing a **Private/Confidential OAuth 2.0 Client**.

<v-clicks>

- **Secure Storage**:
  - **Client Metadata**: `client_id` and `client_secret` must be stored securely.
  - **Access Tokens**: User tokens are sensitive data.
  - **Encryption at Rest**: Essential for all sensitive data.

- **Client Authentication**:
  - If the Authorization Server supports it, use `client_secret_post` or `client_secret_basic` to authenticate your client securely.

</v-clicks>

---

# Token Management

Managing the lifecycle of access tokens is critical for a smooth user experience.

<v-clicks>

- **Scope Handling**:
  - Request only the scopes you need.

- **Token Refreshing**:
  - Access tokens are short-lived.
  - Implement token refreshing logic using refresh tokens to keep the connection active without user intervention.

</v-clicks>

---

# Summary

<div class="h-full flex flex-col justify-center">

<div class="text-center">

<div class="text-2xl mb-12">
  Building a remote MCP client = <span class="text-red-400">OAuth 2.1</span>
</div>

<div v-click class="text-xl opacity-80 mb-4">
  You'll need:
</div>

<div v-click class="text-lg opacity-70 mb-2">
  ✓ Async auth flows
</div>

<div v-click class="text-lg opacity-70 mb-2">
  ✓ State persistence
</div>

<div v-click class="text-lg opacity-70 mb-12">
  ✓ Token lifecycle management
</div>

</div>

</div>

---
layout: center
---

### I hope that was helpful!

<div class="mt-12 text-4xl font-bold">
  Thank You!
</div>