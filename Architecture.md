# Architecture

Deep dive into how Unreal MCP works under the hood.

---

## 🏗️ System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    MCP CLIENT (Claude/Cursor)                │
│                     JSON-RPC over stdio                      │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│              TYPESCRIPT MCP SERVER (Node.js)                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │ Tool Registry│  │   Handlers   │  │ Bridge Client    │   │
│  │  (37 tools)  │  │  (2,578      │  │ (WebSocket)      │   │
│  │              │  │   actions)   │  │                  │   │
│  └──────────────┘  └──────────────┘  └────────┬─────────┘   │
│                                               │              │
│  ┌──────────────┐  ┌──────────────┐          │              │
│  │ JSON Schema  │  │   Validator  │◄─────────┘              │
│  │ Validation   │  │              │  JSON Payload            │
│  └──────────────┘  └──────────────┘                          │
└──────────────────────┬──────────────────────────────────────┘
                       │ WebSocket
                       ▼
┌─────────────────────────────────────────────────────────────┐
│           UNREAL ENGINE PLUGIN (C++)                         │
│  ┌───────────────────────────────────────────────────────┐  │
│  │         MCP AUTOMATION BRIDGE SUBSYSTEM                │  │
│  │  ┌────────────┐  ┌────────────┐  ┌─────────────────┐  │  │
│  │  │ WebSocket  │  │  Handler   │  │   Game Thread   │  │  │
│  │  │  Server    │  │ Dispatcher │  │   Scheduler     │  │  │
│  │  └─────┬──────┘  └─────┬──────┘  └─────────────────┘  │  │
│  │        │               │                               │  │
│  │        ▼               ▼                               │  │
│  │  ┌────────────────────────────────────────────────┐   │  │
│  │  │         HANDLER REGISTRY (83 handlers)          │   │  │
│  │  │  • Asset Handlers    • Actor Handlers          │   │  │
│  │  │  • Blueprint Handlers • Level Handlers         │   │  │
│  │  │  • Animation Handlers • AI Handlers            │   │  │
│  │  │  • And 77 more...                              │   │  │
│  │  └────────────────────────────────────────────────┘   │  │
│  └───────────────────────────────────────────────────────┘  │
│                              │                              │
│                              ▼                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              UNREAL ENGINE API CALLS                   │  │
│  │  • UObject system    • Editor Subsystems              │  │
│  │  • Asset Registry    • Level API                      │  │
│  │  • Sequencer API     • Niagara API                    │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔄 Request Flow

### 1. MCP Tool Call

```
AI Assistant → Tool Call (JSON-RPC)
{
  "tool": "manage_asset",
  "arguments": {
    "action": "list",
    "path": "/Game"
  }
}
```

---

### 2. TypeScript Server Processing

```typescript
// Tool validation
schemaValidator.validate(toolName, arguments);

// Handler dispatch
const handler = toolRegistry.getHandler(toolName);
const result = await handler(arguments);

// Bridge communication
const response = await executeAutomationRequest({
  tool: toolName,
  action: arguments.action,
  ...arguments
});
```

---

### 3. WebSocket Communication

```json
{
  "type": "automation_request",
  "payload": {
    "tool": "manage_asset",
    "action": "list",
    "path": "/Game",
    "requestId": "uuid-v4"
  }
}
```

---

### 4. C++ Handler Execution

```cpp
// In AutomationBridgeSubsystem.cpp
void ProcessAutomationRequest(const FString& JsonRequest) {
    // Parse JSON
    TSharedPtr<FJsonObject> Request = ParseJson(JsonRequest);
    
    // Route to handler
    FName ToolName = FName(*Request->GetStringField("tool"));
    FAutomationHandler* Handler = HandlerRegistry.Find(ToolName);
    
    // Execute on Game Thread
    AsyncTask(ENamedThreads::GameThread, [Handler, Request]() {
        FJsonObject Result = Handler->Execute(Request);
        SendResponse(Result);
    });
}
```

---

### 5. Response Flow

```
UE API Result → C++ Handler → WebSocket → TypeScript → MCP Response
```

---

## 📁 Project Structure

```
Unreal_mcp/
├── src/                          # TypeScript MCP Server
│   ├── automation/               # Bridge Client
│   │   ├── bridge.ts            # WebSocket connection
│   │   └── handshake.ts         # Protocol handshake
│   ├── tools/                    # Tool System
│   │   ├── consolidated-tool-definitions.ts    # 37 tool schemas
│   │   ├── consolidated-tool-handlers.ts       # Handler registry
│   │   └── handlers/            # 89 handler files
│   │       ├── asset-handlers.ts
│   │       ├── actor-handlers.ts
│   │       ├── blueprint-handlers.ts
│   │       └── ...
│   ├── utils/                    # Utilities
│   │   ├── validation.ts        # Path sanitization
│   │   ├── command-validator.ts # Safety checks
│   │   └── logger.ts            # Structured logging
│   ├── graphql/                  # Optional GraphQL API
│   └── index.ts                 # Server entry point
│
├── plugins/                      # Unreal Engine Plugin
│   └── McpAutomationBridge/
│       └── Source/
│           └── McpAutomationBridge/
│               ├── Private/       # 83 C++ handler implementations
│               │   ├── McpAutomationBridgeSubsystem.cpp
│               │   ├── *Handlers.cpp (83 files)
│               │   └── McpAutomationBridgeHelpers.h
│               └── Public/        # Headers
│                   ├── McpAutomationBridgeSubsystem.h
│                   └── ...
│
├── wasm/                         # Rust WebAssembly
│   └── src/                     # Math/parsing operations
│
└── tests/                        # Test Suites
    ├── integration.mjs          # Core integration (44 tests)
    ├── integration-advanced.mjs # Advanced integration (80 tests)
    └── unit/                    # Vitest unit tests
```

---

## 🔌 WebSocket Protocol

### Connection Lifecycle

```
1. TCP Connection
2. WebSocket Handshake
3. Protocol Version Exchange
4. Heartbeat Ping/Pong
5. Request/Response Cycle
6. Graceful Shutdown
```

---

### Message Format

**Request:**
```json
{
  "type": "automation_request",
  "requestId": "550e8400-e29b-41d4-a716-446655440000",
  "payload": {
    "tool": "manage_asset",
    "action": "list",
    "path": "/Game"
  },
  "timestamp": 1704067200000
}
```

**Response:**
```json
{
  "type": "automation_response",
  "requestId": "550e8400-e29b-41d4-a716-446655440000",
  "payload": {
    "success": true,
    "assets": [...]
  },
  "durationMs": 45
}
```

---

## 🧩 Handler System

### TypeScript Handler Pattern

```typescript
// src/tools/handlers/asset-handlers.ts
export async function handleAssetAction(
  args: AssetActionArgs
): Promise<ToolResponse> {
  // Validate arguments
  validateAssetPath(args.path);
  
  // Send to UE
  const result = await executeAutomationRequest({
    tool: 'manage_asset',
    action: args.action,
    path: sanitizePath(args.path)
  });
  
  // Transform response
  return {
    success: result.success,
    data: transformAssetData(result.data)
  };
}
```

---

### C++ Handler Pattern

```cpp
// McpAutomationBridge_AssetHandlers.cpp
FJsonObject HandleAssetList(const TSharedPtr<FJsonObject>& Request) {
    FString Path = Request->GetStringField("path");
    
    // Get Asset Registry
    FAssetRegistryModule& AssetRegistry = 
        FModuleManager::LoadModuleChecked<FAssetRegistryModule>("AssetRegistry");
    
    // Query assets
    TArray<FAssetData> Assets;
    AssetRegistry.Get().GetAssetsByPath(*Path, Assets);
    
    // Build response
    FJsonObject Response;
    Response.SetBoolField("success", true);
    Response.SetArrayField("assets", ConvertToJson(Assets));
    
    return Response;
}
```

---

## 🚀 Performance Optimizations

### WASM Acceleration

Rust-compiled WebAssembly for compute-intensive operations:

| Operation | Speedup |
|-----------|---------|
| JSON Parsing | 5-8x |
| Vector Math | 5x |
| Matrix Operations | 5-10x |

```rust
// wasm/src/lib.rs
#[wasm_bindgen]
pub fn parse_transform(json: &str) -> Transform {
    let data: TransformData = serde_json::from_str(json).unwrap();
    Transform::from_euler(data.rotation)
}
```

---

### Asset Caching

10-second TTL cache for asset listings:

```typescript
class AssetCache {
  private cache = new Map<string, CacheEntry>();
  private readonly TTL_MS = 10000;
  
  get(path: string): Asset[] | null {
    const entry = this.cache.get(path);
    if (entry && Date.now() - entry.timestamp < this.TTL_MS) {
      return entry.data;
    }
    return null;
  }
}
```

---

### Connection Pooling

Maintains persistent WebSocket connection with auto-reconnect:

```typescript
class UnrealBridge {
  private ws: WebSocket | null = null;
  private reconnectAttempts = 0;
  private maxReconnectDelay = 30000;
  
  async connect(): Promise<void> {
    // Exponential backoff reconnect
  }
}
```

---

## 🛡️ Safety & Security

### Path Sanitization

All paths validated before use:

```typescript
function sanitizePathSafe(input: string): string {
  // Block directory traversal
  if (input.includes('..')) {
    throw new SecurityError('Path traversal detected');
  }
  
  // Normalize to /Game/ prefix
  return normalizeToGamePath(input);
}
```

---

### Command Validation

Dangerous console commands blocked:

```typescript
const BLOCKED_PATTERNS = [
  /quit/i,
  /exit/i,
  /crash/i,
  /.*\.exe.*/i,
];

function validateCommand(command: string): boolean {
  return !BLOCKED_PATTERNS.some(p => p.test(command));
}
```

---

### Rate Limiting

Per-IP rate limiting on metrics endpoint:

```typescript
const limiter = rateLimit({
  windowMs: 60 * 1000,  // 1 minute
  max: 60,              // 60 requests
});
```

---

## 📊 Data Flow Diagram

```
┌──────────┐     Tool Call      ┌─────────────┐
│  Claude  │ ─────────────────► │   MCP SDK   │
│  Desktop │                    │  (stdio)    │
└──────────┘                    └──────┬──────┘
                                       │
                                       ▼ JSON-RPC
                              ┌─────────────────┐
                              │  TS MCP Server  │
                              │  (src/index.ts) │
                              └────────┬────────┘
                                       │
                    ┌──────────────────┼──────────────────┐
                    │                  │                  │
                    ▼                  ▼                  ▼
            ┌──────────┐      ┌──────────────┐   ┌─────────────┐
            │  Schema  │      │   Handler    │   │   Bridge    │
            │ Validate │      │   Dispatch   │   │   Client    │
            └──────────┘      └──────────────┘   └──────┬──────┘
                                                        │ WebSocket
                                                        ▼
                                               ┌─────────────────┐
                                               │  UE Plugin C++  │
                                               │  (Subsystem)    │
                                               └────────┬────────┘
                                                        │
                    ┌───────────────────┬───────────────┼───────────────┐
                    │                   │               │               │
                    ▼                   ▼               ▼               ▼
            ┌──────────┐      ┌─────────────┐  ┌────────────┐  ┌──────────┐
            │  Asset   │      │   Level     │  │  Sequencer │  │  Niagara │
            │ Registry │      │    API      │  │    API     │  │   API    │
            └──────────┘      └─────────────┘  └────────────┘  └──────────┘
```

---

## 🔗 Related Pages

- [[Tools Reference]] — Available tools & actions
- [[Configuration]] — Environment variables
- [[Contributing]] — Development guide
- [[Adding New Tools]] — Extend the system
