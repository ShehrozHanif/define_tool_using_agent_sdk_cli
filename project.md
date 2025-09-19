# Inside The Project

This repo teaches you how to turn ordinary Python functions into **MCP tools** using the FastMCP SDK, how clients discover those tools (`tools/list`), how clients invoke them (`tools/call`), and how to test everything with the MCP Inspector or Postman. Two example tools are included: `read_doc_contents` and `edit_document` (working on an in-memory `docs` dictionary).

# Storyteller walkthrough (restaurant remix)

Imagine a cozy kitchen where customers ask the waiter for a dish:

* The **customer** (your user) asks: “What can I order?”
* The **waiter** (your server code) checks the **menu** (the MCP tools list).
* The **menu** is generated from normal Python functions that the chef registered with a special sticker `@mcp.tool`.
* When the chef (LLM or orchestrator) wants an ingredient, it points to the menu entry (ToolUse).
* The manager (MCP server) tells the waiter’s pad (MCP client) to fetch the ingredient from the pantry (external API or internal function) — that’s `tools/call`.
* The pantry returns the ingredient (tool result) and the chef finishes the dish; the waiter serves the customer.
  If anything goes wrong (wrong ID, missing doc), the kitchen raises a clear error and the waiter reports it back.

# Key concepts (short & sharp)

* **@mcp.tool decorator**: turns a Python function into a discoverable, callable MCP tool using Python type hints & Pydantic Fields (auto-generates input schema).
* **tools/list**: RPC method clients call to discover what tools are available (supports pagination via `cursor`).
* **tools/call**: RPC method to execute a tool by name with `arguments`. Returns structured content and `isError` boolean.
* **Errors**: Python exceptions raised inside your tool become MCP error responses (friendly, debuggable).
* **Inspector & Postman**: Two ways to test tools interactively.

# What the README’s example tools do (very concrete)

1. **read\_doc\_contents** (`read_document` function)

   * Input: `doc_id: str`
   * Behavior: looks up ID in an in-memory dict `docs`. If not found → raises `ValueError("Doc with id X not found")`. Otherwise returns the document text.
   * Use-case: simple document fetcher.

2. **edit\_document** (`edit_document` function)

   * Inputs: `doc_id: str`, `old_str: str`, `new_str: str`
   * Behavior: looks up `doc_id`, does `docs[doc_id] = docs[doc_id].replace(old_str, new_str)`, returns success message. If `doc_id` missing → raises `ValueError`.
   * Use-case: simple find-and-replace editor.

# Example RPC flows (what you actually send/receive)

* **List tools request**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": { "cursor": "optional-cursor-value" }
}
```

* **tools/list response**: contains `tools` array with `name`, `title`, `description`, and `inputSchema` (auto-generated from function signature).
* **Call tool request**

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "get_weather",
    "arguments": { "location": "New York" }
  }
}
```

* **Call tool response**

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": [ { "type": "text", "text": "Current weather ..." } ],
    "isError": false
  }
}
```

# Hands-on (commands you’ll run)

* Start the MCP server (local dev):

```bash
uv run uvicorn mcp_server:mcp_app --reload
```

* (Inspector) Launch the browser inspector:

```bash
npx @modelcontextprotocol/inspector
# then open the URL it prints (e.g. http://127.0.0.1:6274) and click Connect
```

* (Postman) Import `MCP_Defining_Tools.postman_collection.json`, edit request body for the tool you want, and send.

# Why the decorator approach is neat

* You write normal Python functions; the SDK turns signatures into JSON input schemas automatically — **no manual JSON Schema** writing.
* Pydantic Field descriptions make the inspector UI friendly (help text for inputs).
* Errors are natural Python exceptions, converted into structured MCP error responses.

# Common pitfalls & how to fix them

* **`docs` dictionary empty / missing entries** → `ValueError` is returned. Fix: populate `docs` with example data (e.g., in `mcp_server.py` add sample docs at startup).
* **Not running the server or wrong URL in Inspector** → inspector won’t connect. Ensure both server and inspector are running on local machine and use the correct host/port printed by the inspector.
* **Missing Python dependencies** → install FastMCP SDK and uvicorn. Typical install steps:

  ```bash
  python -m venv venv
  source venv/bin/activate   # or venv\Scripts\activate on Windows
  pip install -r requirements.txt   # or pip install fastmcp uvicorn pydantic
  ```
* **Port conflict** when starting uvicorn → change port with `--port 8001` or kill the other process.
* **Tool input mismatch** → if you pass wrong field names or types in `tools/call` you’ll get validation errors. Use the `tools/list` output or the Inspector UI to see the exact input schema.
* **Not reading error messages** → the server returns structured `isError: true` responses — read them to debug.

# Quick troubleshooting checklist

* Server running? `ps`/task manager or curl the RPC endpoint.
* Inspector connected? Open the printed inspector URL and press Connect.
* Tool appears in `tools/list`? If not, check that functions are decorated and server registers them at startup.
* Did you populate `docs`? If not, add sample docs to avoid not-found errors.

# 10-second recall (memorize this)

1. Decorate function with `@mcp.tool`.
2. Client calls `tools/list` → gets menu (schemas).
3. Client sends `tools/call(name, args)` to execute.
4. Server runs function, returns `{ content, isError }`.
5. Test via Inspector or Postman.


