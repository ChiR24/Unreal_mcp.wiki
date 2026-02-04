# Contributing Guide

Thank you for your interest in contributing to Unreal MCP! 🎉

---

## 🚀 Quick Start for Contributors

```bash
# 1. Fork and clone
git clone https://github.com/YOUR_USERNAME/Unreal_mcp.git
cd Unreal_mcp

# 2. Install dependencies
npm install

# 3. Build the project
npm run build

# 4. Run tests
npm run test:unit

# 5. Create a branch
git checkout -b feature/my-feature
```

---

## 📋 Development Setup

### Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| Node.js | 18+ | TypeScript server |
| Unreal Engine | 5.7 | Testing plugin |
| Git | Any | Version control |
| Rust (optional) | Latest | WASM builds |

---

### Repository Structure

```
Unreal_mcp/
├── src/                    # TypeScript MCP Server
│   ├── automation/         # WebSocket bridge client
│   ├── tools/              # Tool definitions & handlers
│   │   ├── consolidated-tool-definitions.ts
│   │   ├── consolidated-tool-handlers.ts
│   │   └── handlers/       # Domain-specific handlers
│   ├── utils/              # Utilities & validation
│   └── graphql/            # Optional GraphQL API
│
├── plugins/                # UE Plugin (C++)
│   └── McpAutomationBridge/
│       └── Source/
│           ├── Private/    # Handler implementations
│           └── Public/     # Headers
│
├── wasm/                   # Rust WebAssembly source
├── tests/                  # Test suites
└── docs/                   # Documentation
```

---

## 🛠️ Common Development Tasks

### Adding a New Tool Action

#### 1. TypeScript: Add Schema

```typescript
// src/tools/consolidated-tool-definitions.ts
export const manage_asset = {
  actions: {
    // ... existing actions
    my_new_action: {
      description: 'Description of what this does',
      input: {
        type: 'object',
        properties: {
          path: { type: 'string' },
          option: { type: 'boolean' }
        },
        required: ['path']
      },
      output: {
        type: 'object',
        properties: {
          success: { type: 'boolean' },
          data: { type: 'object' }
        }
      }
    }
  }
};
```

#### 2. TypeScript: Add Handler

```typescript
// src/tools/handlers/asset-handlers.ts
export async function handleMyNewAction(
  args: { path: string; option?: boolean }
): Promise<ToolResponse> {
  // Validate
  validateAssetPath(args.path);
  
  // Execute
  const result = await executeAutomationRequest({
    tool: 'manage_asset',
    action: 'my_new_action',
    path: sanitizePath(args.path),
    option: args.option ?? false
  });
  
  return {
    success: result.success,
    data: result.data
  };
}
```

#### 3. TypeScript: Register Handler

```typescript
// src/tools/consolidated-tool-handlers.ts
import { handleMyNewAction } from './handlers/asset-handlers.js';

toolRegistry.register('manage_asset', 'my_new_action', handleMyNewAction);
```

#### 4. C++: Implement Handler

```cpp
// plugins/.../Private/McpAutomationBridge_AssetHandlers.cpp

FJsonObject HandleMyNewAction(const TSharedPtr<FJsonObject>& Request) {
    FString Path = Request->GetStringField("path");
    bool bOption = Request->GetBoolField("option");
    
    // Your implementation here
    UObject* Asset = LoadObject<UObject>(nullptr, *Path);
    
    FJsonObject Response;
    Response.SetBoolField("success", Asset != nullptr);
    Response.SetStringField("path", Path);
    
    return Response;
}
```

#### 5. C++: Register Handler

```cpp
// In UMcpAutomationBridgeSubsystem::InitializeHandlers()

HandlerRegistry.Add("manage_asset", "my_new_action", 
    &HandleMyNewAction);
```

#### 6. Add Tests

```javascript
// tests/integration.mjs
{
  scenario: 'Test my new action',
  toolName: 'manage_asset',
  arguments: {
    action: 'my_new_action',
    path: '/Game/TestAsset'
  },
  expected: 'success'
}
```

---

## 📝 Coding Standards

### TypeScript

- **Zero-Any Policy**: No `as any` in runtime code
- **ESM Only**: Use `.js` extensions in imports
- **Strict Mode**: All strict TypeScript flags enabled
- **Colocated Tests**: Unit tests as `*.test.ts` next to source

```typescript
// ✅ Good
import { helper } from './utils/helper.js';

export async function handleAction(
  args: unknown
): Promise<Result> {
  const validated = validateArgs(args);
  return await process(validated);
}

// ❌ Bad
import { helper } from './utils/helper';  // Missing .js
const result = args as any;                // No any!
```

---

### C++

- **UE 5.7 Safety**: Use `McpSafeAssetSave`, not `UPackage::SavePackage()`
- **No ANY_PACKAGE**: Use `nullptr` for path lookups
- **No TObjectIterator**: Use `GetDerivedClasses()` helper
- **Game Thread Safety**: Route API calls through Game Thread

```cpp
// ✅ Good
McpSafeAssetSave(Package);
UObject* Obj = LoadObject<UObject>(nullptr, *Path);

// ❌ Bad
UPackage::SavePackage(...);  // Crashes in UE 5.7!
UObject* Obj = LoadObject<UObject>(ANY_PACKAGE, *Path);
```

---

### Naming Conventions

| Component | Convention | Example |
|-----------|------------|---------|
| Tools | snake_case | `manage_asset` |
| Actions | snake_case | `list_assets` |
| Handlers | PascalCase | `HandleAssetList` |
| Files | PascalCase | `AssetHandlers.cpp` |
| Functions | camelCase | `executeRequest` |

---

## 🧪 Testing

### Run Tests

```bash
# Unit tests (Vitest, no UE required)
npm run test:unit

# Integration tests (requires UE + plugin)
npm test

# Advanced integration tests
npm run test:advanced

# All tests
npm run test:all

# Smoke test (mock mode)
npm run test:smoke
```

---

### Writing Tests

#### Unit Tests

```typescript
// src/tools/handlers/asset-handlers.test.ts
import { test, expect } from 'vitest';
import { handleAssetList } from './asset-handlers.js';

test('handleAssetList validates path', async () => {
  await expect(handleAssetList({ path: '../invalid' }))
    .rejects.toThrow('Invalid path');
});
```

#### Integration Tests

```javascript
// tests/integration.mjs
{
  scenario: 'List assets returns array',
  toolName: 'manage_asset',
  arguments: {
    action: 'list',
    path: '/Game'
  },
  validate: (response) => {
    return Array.isArray(response.assets);
  }
}
```

---

## 🔍 Code Review Checklist

Before submitting a PR:

- [ ] Code follows style guidelines
- [ ] TypeScript compiles without errors (`npm run type-check`)
- [ ] ESLint passes (`npm run lint`)
- [ ] Unit tests pass (`npm run test:unit`)
- [ ] New features have tests
- [ ] Documentation updated
- [ ] No `console.log` in runtime code
- [ ] No `as any` type assertions
- [ ] C++ uses `McpSafeAssetSave`

---

## 🐛 Reporting Bugs

### Bug Report Template

```markdown
**Description**
Clear description of the bug.

**Steps to Reproduce**
1. Step one
2. Step two
3. Step three

**Expected Behavior**
What should happen.

**Actual Behavior**
What actually happens.

**Environment**
- UE Version: [e.g., 5.7.0]
- MCP Version: [e.g., 0.5.13]
- OS: [e.g., Windows 11]

**Logs**
```
Paste relevant log output here
```
```

---

## 💡 Feature Requests

### Feature Request Template

```markdown
**Feature Description**
Clear description of the proposed feature.

**Use Case**
Why is this feature needed? What problem does it solve?

**Proposed Solution**
How should this feature work?

**Alternatives**
What alternatives have you considered?

**Additional Context**
Any other context or screenshots.
```

---

## 🎯 Pull Request Guidelines

### PR Checklist

- [ ] PR title describes the change
- [ ] Description explains what and why
- [ ] Linked to relevant issue(s)
- [ ] Tests included
- [ ] Documentation updated
- [ ] Breaking changes documented

### PR Title Format

```
type(scope): description

Examples:
feat(manage_asset): add bulk import action
fix(actor): resolve transform precision issue
docs(wiki): update installation guide
test(integration): add sequencer tests
```

---

## 🏗️ Architecture Decisions

When making significant architectural changes:

1. Open a discussion first
2. Document the decision in `docs/adr/`
3. Get approval from maintainers
4. Implement with tests

---

## 📞 Getting Help

- 💬 [GitHub Discussions](https://github.com/ChiR24/Unreal_mcp/discussions) — Questions & ideas
- 🐛 [GitHub Issues](https://github.com/ChiR24/Unreal_mcp/issues) — Bugs & features
- 📧 Maintainer: @ChiR24

---

## 🙏 Recognition

Contributors will be:
- Listed in CONTRIBUTORS.md
- Mentioned in release notes
- Added to the project's Hall of Fame

---

## 📄 License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for making Unreal MCP better! 🚀
