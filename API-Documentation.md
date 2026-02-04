# API Documentation

Technical reference for the MCP API.

---

## Overview

The Unreal MCP server exposes a JSON-RPC API over stdio for MCP clients.

---

## Request Format

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "manage_asset",
    "arguments": {
      "action": "list",
      "path": "/Game"
    }
  }
}
```

---

## Response Format

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Assets found: [...]"
      }
    ]
  }
}
```

---

## Error Format

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32600,
    "message": "Invalid request"
  }
}
```

---

## WebSocket Protocol

### Connection
- **Host:** 127.0.0.1 (default)
- **Port:** 8091 (default)
- **Protocol:** WebSocket

### Message Types

**Request:**
```json
{
  "type": "automation_request",
  "requestId": "uuid",
  "payload": {...}
}
```

**Response:**
```json
{
  "type": "automation_response",
  "requestId": "uuid",
  "payload": {...}
}
```

---

## Tools Discovery

Use `configure_tools` to filter available tools by category.

---

## See Also

- [[Tools Reference]] - Tool descriptions
- [[Configuration]] - Environment variables
- [[Architecture]] - System design
