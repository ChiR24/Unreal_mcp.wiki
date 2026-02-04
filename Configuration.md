# Configuration Guide

Complete reference for environment variables, settings, and customization options.

---

## 🔧 Environment Variables

### Required

| Variable | Description | Example |
|----------|-------------|---------|
| `UE_PROJECT_PATH` | Path to your Unreal project | `C:/Projects/MyGame` |

---

### Automation Bridge

| Variable | Default | Description |
|----------|---------|-------------|
| `MCP_AUTOMATION_HOST` | `127.0.0.1` | WebSocket host binding |
| `MCP_AUTOMATION_PORT` | `8091` | Primary WebSocket port |
| `MCP_AUTOMATION_WS_PORTS` | `8090,8091` | Fallback port list |
| `MCP_AUTOMATION_REQUEST_TIMEOUT_MS` | `120000` | Request timeout (ms) |

---

### Logging

| Variable | Default | Options | Description |
|----------|---------|---------|-------------|
| `LOG_LEVEL` | `info` | `debug` `info` `warn` `error` | Console log level |
| `LOG_FILE` | — | Path | Optional log file output |

---

### Performance

| Variable | Default | Description |
|----------|---------|-------------|
| `WASM_ENABLED` | `true` | Enable Rust/WASM acceleration |
| `ASSET_LIST_TTL_MS` | `10000` | Asset cache TTL (10s) |
| `MOCK_UNREAL_CONNECTION` | `false` | Offline/test mode |

---

### GraphQL API (Optional)

| Variable | Default | Description |
|----------|---------|-------------|
| `GRAPHQL_ENABLED` | `false` | Enable GraphQL endpoint |
| `GRAPHQL_PORT` | `4000` | GraphQL server port |
| `GRAPHQL_RATE_LIMIT` | `60` | Requests per minute per IP |

---

## 📝 Configuration Examples

### Basic Setup

```bash
# Windows
set UE_PROJECT_PATH=C:\Projects\MyGame
set LOG_LEVEL=debug

# Linux/Mac
export UE_PROJECT_PATH=/home/user/projects/MyGame
export LOG_LEVEL=debug
```

---

### Development Mode

```bash
# Debug logging + no caching
set LOG_LEVEL=debug
set ASSET_LIST_TTL_MS=1000
set WASM_ENABLED=false
```

---

### CI/Testing Mode

```bash
# Mock mode for automated testing
set MOCK_UNREAL_CONNECTION=true
set LOG_LEVEL=error
```

---

### Remote Server

```bash
# Connect to remote Unreal instance
set MCP_AUTOMATION_HOST=192.168.1.100
set MCP_AUTOMATION_PORT=8091
```

---

## 🎯 MCP Client Configurations

### Claude Desktop

**File:** `%APPDATA%/Claude/claude_desktop_config.json`

```json
{
  "mcpServers": {
    "unreal-engine": {
      "command": "npx",
      "args": ["unreal-engine-mcp-server"],
      "env": {
        "UE_PROJECT_PATH": "C:/Projects/MyGame",
        "LOG_LEVEL": "info"
      }
    }
  }
}
```

---

### Cursor

**File:** `~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "unreal-engine": {
      "command": "npx",
      "args": ["unreal-engine-mcp-server"],
      "env": {
        "UE_PROJECT_PATH": "/Users/me/projects/MyGame",
        "LOG_LEVEL": "info"
      }
    }
  }
}
```

---

### Local Development Build

```json
{
  "mcpServers": {
    "unreal-engine": {
      "command": "node",
      "args": ["C:/dev/Unreal_mcp/dist/cli.js"],
      "env": {
        "UE_PROJECT_PATH": "C:/Projects/MyGame",
        "MCP_AUTOMATION_PORT": "8091",
        "LOG_LEVEL": "debug"
      }
    }
  }
}
```

---

## 🔐 Security Settings

### WebSocket Binding

By default, the server binds to `127.0.0.1` (localhost only) for security.

**⚠️ Warning:** Only change to `0.0.0.0` if you understand the security implications.

```bash
# Localhost only (secure)
set MCP_AUTOMATION_HOST=127.0.0.1

# All interfaces (use with caution)
set MCP_AUTOMATION_HOST=0.0.0.0
```

---

### Command Validation

Dangerous console commands are automatically blocked. See `src/utils/command-validator.ts` for the blocklist.

---

### Path Sanitization

All paths are automatically sanitized to prevent directory traversal attacks. Paths are normalized to use `/Game/` prefix.

---

## 🚀 Performance Tuning

### WASM Acceleration

Enabled by default. Provides 5-10x speedup for:
- JSON parsing
- Transform calculations
- Vector/matrix math

```bash
# Enable (default)
set WASM_ENABLED=true

# Disable (fallback to TypeScript)
set WASM_ENABLED=false
```

---

### Asset Caching

Asset lists are cached for 10 seconds by default.

```bash
# Fast refresh (development)
set ASSET_LIST_TTL_MS=1000

# Longer cache (production)
set ASSET_LIST_TTL_MS=60000
```

---

### Connection Timeouts

Increase for large operations:

```bash
# 5 minutes for complex bakes
set MCP_AUTOMATION_REQUEST_TIMEOUT_MS=300000
```

---

## 🐳 Docker Configuration

```dockerfile
FROM node:18-alpine

ENV UE_PROJECT_PATH=/project
ENV LOG_LEVEL=info
ENV WASM_ENABLED=true

COPY . /app
WORKDIR /app
RUN npm install && npm run build

EXPOSE 8091
CMD ["node", "dist/cli.js"]
```

Run:
```bash
docker build -t unreal-mcp .
docker run -e UE_PROJECT_PATH=/project unreal-mcp
```

---

## 📊 Monitoring

### Health Check

```bash
curl http://localhost:8091/health
```

Returns:
```json
{
  "status": "healthy",
  "connected": true,
  "version": "0.5.13"
}
```

---

### Metrics Endpoint

When metrics are enabled:
```bash
curl http://localhost:9090/metrics
```

---

## 🔧 Troubleshooting Config

| Issue | Solution |
|-------|----------|
| Connection refused | Check `MCP_AUTOMATION_HOST` and `MCP_AUTOMATION_PORT` |
| Port in use | Change `MCP_AUTOMATION_PORT` |
| Slow asset listing | Reduce `ASSET_LIST_TTL_MS` |
| WASM errors | Set `WASM_ENABLED=false` |
| Too much logging | Set `LOG_LEVEL=warn` |

---

## 📚 Related Pages

- [[Installation]] — Setup guide
- [[Architecture]] — How configuration works
- [[FAQ]] — Common configuration questions
