# CLAUDE.md - AI Assistant Guide for MCP SuperAssistant

**Purpose:** This document provides AI assistants (like Claude, ChatGPT, etc.) with comprehensive context about the MCP SuperAssistant codebase to enable effective code contributions, bug fixes, and feature development.

**Last Updated:** 2025-11-17
**Version:** 0.5.1

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Codebase Structure](#2-codebase-structure)
3. [Key Conventions](#3-key-conventions)
4. [Development Workflows](#4-development-workflows)
5. [Architecture Patterns](#5-architecture-patterns)
6. [State Management](#6-state-management)
7. [Plugin System](#7-plugin-system)
8. [Testing Guidelines](#8-testing-guidelines)
9. [Common Tasks](#9-common-tasks)
10. [Debugging & Troubleshooting](#10-debugging--troubleshooting)
11. [Do's and Don'ts](#11-dos-and-donts)
12. [Quick Reference](#12-quick-reference)

---

## 1. Project Overview

### 1.1 What is MCP SuperAssistant?

A browser extension (Chrome/Firefox) that integrates the Model Context Protocol (MCP) with popular AI chat platforms, enabling users to execute MCP tools directly from web-based AI assistants.

### 1.2 Core Technologies

- **Language:** TypeScript 5.8.1-rc (100% TypeScript, no plain JavaScript)
- **Framework:** React 19.1.0 (with React DOM 19.0.0)
- **Build Tool:** Vite 6.1.0
- **Monorepo:** Turborepo 2.4.2 + pnpm 9.15.1
- **State:** Zustand 5.0.5 + Immer 10.1.1
- **Styling:** Tailwind CSS 3.4.17 + shadcn/ui
- **MCP SDK:** @modelcontextprotocol/sdk 1.13.1

### 1.3 Key Facts

- **Node Version:** >=22.12.0 (check `.nvmrc`)
- **Package Manager:** pnpm 9.15.1 (NEVER use npm or yarn)
- **License:** MIT
- **Monorepo Type:** pnpm workspace + Turborepo
- **Extension Manifest:** v3
- **Browsers:** Chrome, Firefox

---

## 2. Codebase Structure

### 2.1 Top-Level Directory Structure

```
MCP-SuperAssistant/
├── chrome-extension/          # Background service worker & MCP client
│   ├── src/
│   │   ├── background/        # Service worker (extension lifecycle)
│   │   ├── mcpclient/         # MCP protocol implementation
│   │   └── shared/            # Shared utilities
│   ├── manifest.ts            # Extension manifest v3 config
│   └── package.json
│
├── pages/content/             # Content script (main UI & integration)
│   ├── src/
│   │   ├── components/        # React components (Sidebar, UI)
│   │   ├── plugins/           # Plugin system & site adapters
│   │   ├── stores/            # Zustand state stores (6 stores)
│   │   ├── hooks/             # Custom React hooks (7 hooks)
│   │   ├── events/            # Event bus system
│   │   ├── core/              # Core initialization logic
│   │   ├── utils/             # Utility functions
│   │   └── types/             # TypeScript type definitions
│   └── package.json
│
├── packages/                  # Shared packages (12 packages)
│   ├── dev-utils/
│   ├── hmr/
│   ├── vite-config/
│   ├── env/
│   ├── ui/
│   ├── i18n/
│   ├── zipper/
│   ├── tsconfig/
│   ├── module-manager/
│   ├── tailwind-config/
│   ├── shared/
│   └── storage/
│
├── bash-scripts/             # Build & utility scripts
├── .github/workflows/        # CI/CD (5 workflows)
├── package.json              # Root package config
├── pnpm-workspace.yaml       # Workspace definition
├── turbo.json                # Turbo task orchestration
└── tsconfig.json             # Root TypeScript config
```

### 2.2 Critical File Locations

**Entry Points:**
- Background: `chrome-extension/src/background/index.ts`
- Content Script: `pages/content/src/index.tsx`
- Manifest: `chrome-extension/manifest.ts`

**Configuration:**
- TypeScript: `tsconfig.json` (root), `*/tsconfig.json` (per package)
- ESLint: `eslint.config.ts`
- Prettier: `.prettierrc`
- Vite: `chrome-extension/vite.config.mts`, `pages/content/vite.config.mts`
- Turbo: `turbo.json`
- Environment: `.env` (gitignored), `.example.env` (template)

**State Management:**
- `pages/content/src/stores/app.store.ts` - Application lifecycle
- `pages/content/src/stores/adapter.store.ts` - Plugin adapters
- `pages/content/src/stores/connection.store.ts` - MCP connections
- `pages/content/src/stores/tool.store.ts` - Tool management
- `pages/content/src/stores/ui.store.ts` - UI state
- `pages/content/src/stores/config.store.ts` - Configuration

**Documentation:**
- Main: `README.md`
- Plugin System: `pages/content/src/plugins/README.md`
- Adapter Guide: `pages/content/src/plugins/adapters/README.md`
- Stores Guide: `pages/content/src/stores/README.md`
- Hooks Guide: `pages/content/src/hooks/README.md`

---

## 3. Key Conventions

### 3.1 Code Style

**TypeScript:**
- Use explicit types, avoid `any` (use `unknown` instead)
- Prefer interfaces for object shapes
- Use type aliases for unions/primitives
- Export types alongside implementations
- Use const assertions for literal types

**React:**
- Functional components only (no class components)
- Use named exports (avoid default exports except for lazy loading)
- Props interfaces named `{ComponentName}Props`
- Custom hooks start with `use` prefix
- Place hooks at top of component body

**Naming Conventions:**
- Files: `kebab-case.ts`, `PascalCase.tsx` (for components)
- Variables/functions: `camelCase`
- Constants: `UPPER_SNAKE_CASE`
- Types/Interfaces: `PascalCase`
- Private methods: prefix with `_` (e.g., `_handlePrivate()`)
- Event handlers: `handle{EventName}` or `on{EventName}`

**File Organization:**
```typescript
// 1. Imports (external, internal, types)
import React from 'react';
import { someUtil } from '@/utils';
import type { SomeType } from '@/types';

// 2. Types/Interfaces
interface MyComponentProps {
  title: string;
}

// 3. Constants
const DEFAULT_TIMEOUT = 5000;

// 4. Component/Class definition
export const MyComponent: React.FC<MyComponentProps> = ({ title }) => {
  // Hooks first
  const [state, setState] = React.useState();

  // Event handlers
  const handleClick = () => {};

  // Render
  return <div>{title}</div>;
};

// 5. Helper functions (if any)
function helperFunction() {}
```

### 3.2 Import Conventions

**Path Aliases:**
- `@extension/*` - chrome-extension packages
- `@/` - relative to content script src
- Absolute imports preferred over relative (when alias available)

**Import Order:**
1. External dependencies (react, zustand, etc.)
2. Internal packages (`@extension/*`)
3. Local imports (components, utils, stores)
4. Type imports (keep separate with `import type`)
5. CSS/styles (last)

**Example:**
```typescript
import React, { useState } from 'react';
import { create } from 'zustand';

import { Logger } from '@extension/shared';

import { Button } from '@/components/ui/button';
import { useAdapter } from '@/hooks/useAdapter';
import type { Tool } from '@/types/mcp';

import './styles.css';
```

### 3.3 Comment Conventions

**Use JSDoc for public APIs:**
```typescript
/**
 * Executes an MCP tool with the provided arguments
 * @param toolName - The name of the tool to execute
 * @param args - Tool arguments as key-value pairs
 * @returns Promise resolving to tool execution result
 * @throws {McpError} If tool execution fails
 */
async function executeTool(toolName: string, args: Record<string, unknown>) {}
```

**Inline comments:**
- Explain "why", not "what" (code should be self-documenting)
- Use `//` for single-line comments
- Use `/* */` for multi-line explanations
- Mark technical debt with `// TODO:`, `// FIXME:`, `// HACK:`

### 3.4 Git Commit Conventions

**Format:** `type(scope): description`

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `refactor:` - Code refactoring
- `chore:` - Maintenance tasks
- `docs:` - Documentation only
- `style:` - Formatting (no code change)
- `test:` - Adding/updating tests
- `perf:` - Performance improvement

**Examples:**
```
feat(adapters): Add Claude.ai site adapter
fix(mcpclient): Resolve WebSocket reconnection issue
refactor(stores): Consolidate tool state management
chore(deps): Update dependencies to latest versions
docs(readme): Add troubleshooting section
```

---

## 4. Development Workflows

### 4.1 Initial Setup

```bash
# 1. Clone repository
git clone https://github.com/srbhptl39/MCP-SuperAssistant.git
cd MCP-SuperAssistant

# 2. Ensure correct Node version
nvm use  # Uses .nvmrc (Node >=22.12.0)

# 3. Install dependencies (ALWAYS use pnpm)
pnpm install --frozen-lockfile

# 4. Copy environment template
cp .example.env .env
# Edit .env with your Firebase config

# 5. Start development server
pnpm dev
```

### 4.2 Development Commands

```bash
# Development (with HMR)
pnpm dev                  # Chrome development build
pnpm dev:firefox          # Firefox development build

# Production builds
pnpm build                # Chrome production build
pnpm build:firefox        # Firefox production build

# Create distribution packages
pnpm zip                  # Chrome zip
pnpm zip:firefox          # Firefox zip

# Quality checks
pnpm type-check           # TypeScript type checking
pnpm lint                 # ESLint (with auto-fix)
pnpm lint:fix             # Force fix linting issues
pnpm prettier             # Format with Prettier

# Testing
pnpm test                 # Run unit tests (when implemented)
pnpm e2e                  # Run E2E tests (when implemented)

# Maintenance
pnpm clean                # Clean all build artifacts
pnpm clean:bundle         # Clean dist directories only
pnpm clean:install        # Clean reinstall dependencies
```

### 4.3 Adding a New Feature

**Workflow:**
1. Create feature branch from latest main
2. Implement feature following conventions
3. Update relevant documentation
4. Add tests (unit + integration)
5. Run `pnpm lint` and `pnpm type-check`
6. Test in both Chrome and Firefox
7. Commit with conventional commit message
8. Create pull request with description

**Example: Adding a new site adapter**
```bash
# 1. Create branch
git checkout -b feat/add-claude-adapter

# 2. Create adapter file
touch pages/content/src/plugins/adapters/claude.adapter.ts

# 3. Implement adapter (see Plugin System section)

# 4. Register in index
# Edit: pages/content/src/plugins/adapters/index.ts

# 5. Update manifest for new domain
# Edit: chrome-extension/manifest.ts

# 6. Test
pnpm dev
# Test in browser

# 7. Document
# Update: pages/content/src/plugins/adapters/README.md

# 8. Commit
git add .
git commit -m "feat(adapters): Add Claude.ai site adapter"

# 9. Push and create PR
git push origin feat/add-claude-adapter
```

### 4.4 Bug Fix Workflow

1. **Reproduce the bug** in development environment
2. **Create issue** on GitHub (if not exists)
3. **Create fix branch:** `fix/issue-{number}-description`
4. **Write failing test** that demonstrates the bug
5. **Fix the bug** with minimal changes
6. **Verify test passes** and bug is resolved
7. **Run full test suite** to prevent regressions
8. **Update CHANGELOG.md** if applicable
9. **Commit and PR** with reference to issue number

---

## 5. Architecture Patterns

### 5.1 Extension Architecture

**Background Service Worker** (`chrome-extension/src/background/`)
- Runs persistently in browser context
- Manages MCP client connections
- Handles cross-origin requests
- Coordinates with content scripts via message passing

**Content Script** (`pages/content/`)
- Injected into AI platform pages
- Renders sidebar UI in Shadow DOM
- Detects tool calls in page content
- Manages platform-specific integrations

**Communication Flow:**
```
AI Platform Page
    ↓ (DOM observation)
Content Script
    ↓ (chrome.runtime.sendMessage)
Background Service Worker
    ↓ (MCP Client)
MCP Proxy Server
    ↓ (SSE/WebSocket/HTTP)
MCP Server
```

### 5.2 MCP Client Architecture

**Location:** `chrome-extension/src/mcpclient/`

**Core Components:**
```typescript
McpClient                    // Main client class
  ├── PluginRegistry        // Transport plugin management
  ├── EventEmitter          // Event-driven communication
  └── Plugins
      ├── SSEPlugin         // Server-Sent Events transport
      ├── WebSocketPlugin   // WebSocket transport
      └── StreamableHttpPlugin // HTTP streaming transport
```

**Client Lifecycle:**
1. Initialize with configuration
2. Register transport plugins
3. Connect to MCP server (auto-select transport)
4. Health check monitoring
5. Cache primitives (tools, resources, prompts)
6. Handle requests with retry logic
7. Auto-reconnect on failures

**Usage Example:**
```typescript
import { McpClient } from '@extension/mcpclient';

const client = new McpClient({
  serverUrl: 'http://localhost:3006/sse',
  timeout: 30000,
  retryAttempts: 3
});

await client.connect();
const tools = await client.listTools();
const result = await client.executeTool('search', { query: 'test' });
```

### 5.3 Plugin System Architecture

**Location:** `pages/content/src/plugins/`

**Registry Pattern:**
```typescript
PluginRegistry
  ├── register(plugin)      // Register new adapter
  ├── unregister(id)        // Remove adapter
  ├── getActive()           // Get current adapter
  └── activate(id)          // Switch adapter
```

**Adapter Pattern:**
```typescript
abstract class BaseAdapterPlugin {
  abstract insertText(text: string): Promise<void>;
  abstract submitForm(): Promise<void>;
  abstract navigateToUrl(url: string): Promise<void>;
}

class ChatGPTAdapter extends BaseAdapterPlugin {
  // Platform-specific implementation
}
```

**Adapter Capabilities:**
- Text insertion (into input fields)
- Form submission (send message)
- URL navigation (handle links)
- DOM manipulation (platform-specific)
- Event tracking (user interactions)

### 5.4 Event System

**Location:** `pages/content/src/events/`

**Type-Safe Event Bus:**
```typescript
// Define event types
type AppEventMap = {
  'tool:detected': { toolName: string; args: unknown };
  'tool:executed': { toolName: string; result: unknown };
  'connection:changed': { connected: boolean };
};

// Emit events
eventBus.emit('tool:detected', { toolName: 'search', args: {} });

// Subscribe to events
eventBus.on('tool:detected', (payload) => {
  console.log(payload.toolName);
});
```

**Event Categories:**
- `tool:*` - Tool lifecycle events
- `connection:*` - MCP connection events
- `adapter:*` - Plugin adapter events
- `ui:*` - User interface events
- `error:*` - Error events

---

## 6. State Management

### 6.1 Zustand Stores

**Store Pattern:**
```typescript
import { create } from 'zustand';
import { immer } from 'zustand/middleware/immer';

interface MyStore {
  // State
  count: number;

  // Actions
  increment: () => void;
  reset: () => void;
}

export const useMyStore = create<MyStore>()(
  immer((set) => ({
    // Initial state
    count: 0,

    // Actions with immer for immutability
    increment: () =>
      set((state) => {
        state.count += 1;
      }),

    reset: () =>
      set((state) => {
        state.count = 0;
      }),
  }))
);
```

### 6.2 Store Inventory

**1. App Store** (`stores/app.store.ts`)
- Application lifecycle state
- Initialization status
- Global error state
- Feature flags

**2. Adapter Store** (`stores/adapter.store.ts`)
- Active adapter
- Registered adapters
- Adapter configuration
- Adapter switching logic

**3. Connection Store** (`stores/connection.store.ts`)
- MCP server connection status
- Server URL
- Connection type (SSE/WebSocket/HTTP)
- Health status
- Retry state

**4. Tool Store** (`stores/tool.store.ts`)
- Available tools list
- Tool execution state
- Execution history
- Tool enablement settings

**5. UI Store** (`stores/ui.store.ts`)
- Sidebar visibility
- Sidebar position and size
- Theme (dark/light)
- Auto-execute mode
- Auto-submit mode
- Render mode

**6. Config Store** (`stores/config.store.ts`)
- User preferences
- Extension settings
- Firebase remote config
- Feature toggles

### 6.3 Using Stores in Components

```typescript
import { useToolStore } from '@/stores/tool.store';

export const ToolList: React.FC = () => {
  // Select specific state (prevents unnecessary re-renders)
  const tools = useToolStore((state) => state.tools);
  const executeTool = useToolStore((state) => state.executeTool);

  // Select multiple values
  const { tools, loading, error } = useToolStore((state) => ({
    tools: state.tools,
    loading: state.loading,
    error: state.error,
  }));

  return (
    <div>
      {tools.map(tool => (
        <button onClick={() => executeTool(tool.name, {})}>
          {tool.name}
        </button>
      ))}
    </div>
  );
};
```

### 6.4 Store Persistence

**Using Chrome Storage API:**
```typescript
import { create } from 'zustand';
import { persist } from 'zustand/middleware';
import { chromeStorage } from '@extension/storage';

export const usePersistedStore = create(
  persist(
    (set) => ({
      setting: 'default',
      setSetting: (value) => set({ setting: value }),
    }),
    {
      name: 'my-store',
      storage: chromeStorage, // Custom storage adapter
    }
  )
);
```

---

## 7. Plugin System

### 7.1 Creating a New Adapter

**Step 1: Create adapter file**
```typescript
// pages/content/src/plugins/adapters/example.adapter.ts
import { BaseAdapterPlugin } from '../core/BaseAdapterPlugin';
import type { AdapterMetadata } from '../types';

export class ExampleAdapter extends BaseAdapterPlugin {
  metadata: AdapterMetadata = {
    id: 'example',
    name: 'Example Platform',
    version: '1.0.0',
    supportedUrls: ['https://example.com/*'],
  };

  async insertText(text: string): Promise<void> {
    const input = document.querySelector('textarea#prompt');
    if (!input) throw new Error('Input not found');

    // Platform-specific insertion logic
    input.value = text;
    input.dispatchEvent(new Event('input', { bubbles: true }));
  }

  async submitForm(): Promise<void> {
    const button = document.querySelector('button[type="submit"]');
    if (!button) throw new Error('Submit button not found');

    button.click();
  }

  async navigateToUrl(url: string): Promise<void> {
    window.location.href = url;
  }

  // Override lifecycle hooks if needed
  async onActivate(): Promise<void> {
    console.log('Example adapter activated');
  }

  async onDeactivate(): Promise<void> {
    console.log('Example adapter deactivated');
  }
}
```

**Step 2: Register adapter**
```typescript
// pages/content/src/plugins/adapters/index.ts
import { ExampleAdapter } from './example.adapter';

export const ADAPTERS = [
  // ... existing adapters
  ExampleAdapter,
];
```

**Step 3: Update manifest**
```typescript
// chrome-extension/manifest.ts
export default {
  // ...
  content_scripts: [
    {
      matches: ['https://example.com/*'],
      js: ['content/index.js'],
    },
  ],
  host_permissions: [
    'https://example.com/*',
  ],
};
```

**Step 4: Document adapter**
Update `pages/content/src/plugins/adapters/README.md` with:
- Platform name and URL
- Supported features
- Known limitations
- Testing notes

### 7.2 Adapter Best Practices

**1. Robust selectors:**
```typescript
// BAD: Fragile selector
const input = document.querySelector('div > textarea');

// GOOD: Multiple fallback strategies
const input =
  document.querySelector('[data-testid="prompt-input"]') ||
  document.querySelector('textarea[name="prompt"]') ||
  document.querySelector('textarea#user-input');
```

**2. Error handling:**
```typescript
async insertText(text: string): Promise<void> {
  try {
    const input = this.findInputElement();
    if (!input) {
      throw new Error('Input element not found');
    }

    this.setInputValue(input, text);
    this.triggerInputEvent(input);
  } catch (error) {
    this.logger.error('Failed to insert text', error);
    throw error;
  }
}
```

**3. Asynchronous operations:**
```typescript
async submitForm(): Promise<void> {
  const button = await this.waitForElement('button[type="submit"]', 5000);
  button.click();

  // Wait for submission to complete
  await this.waitForElementRemoval('.loading-spinner', 10000);
}

private async waitForElement(
  selector: string,
  timeout: number
): Promise<HTMLElement> {
  const startTime = Date.now();

  while (Date.now() - startTime < timeout) {
    const element = document.querySelector(selector);
    if (element) return element as HTMLElement;

    await new Promise(resolve => setTimeout(resolve, 100));
  }

  throw new Error(`Element not found: ${selector}`);
}
```

**4. Platform detection:**
```typescript
isSupported(): boolean {
  const url = window.location.href;
  return this.metadata.supportedUrls.some(pattern =>
    new RegExp(pattern.replace('*', '.*')).test(url)
  );
}
```

---

## 8. Testing Guidelines

### 8.1 Testing Stack (To Be Implemented)

**Unit Testing:**
- **Framework:** Vitest
- **Library:** @testing-library/react
- **Mocking:** vitest mocks

**Integration Testing:**
- **Framework:** Vitest
- **DOM:** jsdom or happy-dom

**E2E Testing:**
- **Framework:** Playwright (recommended) or Cypress
- **Browsers:** Chrome, Firefox

### 8.2 Test File Conventions

**Naming:**
- Unit tests: `{filename}.test.ts` or `{filename}.spec.ts`
- Integration tests: `{feature}.integration.test.ts`
- E2E tests: `{flow}.e2e.test.ts`

**Location:**
- Co-locate with source: `MyComponent.tsx` → `MyComponent.test.tsx`
- OR separate directory: `__tests__/MyComponent.test.tsx`

**Structure:**
```typescript
import { describe, it, expect, beforeEach, afterEach } from 'vitest';
import { render, screen } from '@testing-library/react';
import { MyComponent } from './MyComponent';

describe('MyComponent', () => {
  beforeEach(() => {
    // Setup
  });

  afterEach(() => {
    // Cleanup
  });

  it('should render with default props', () => {
    render(<MyComponent title="Test" />);
    expect(screen.getByText('Test')).toBeInTheDocument();
  });

  it('should handle click events', async () => {
    const handleClick = vi.fn();
    render(<MyComponent onClick={handleClick} />);

    await userEvent.click(screen.getByRole('button'));
    expect(handleClick).toHaveBeenCalledOnce();
  });
});
```

### 8.3 Testing Patterns

**Testing Stores:**
```typescript
import { renderHook, act } from '@testing-library/react';
import { useToolStore } from './tool.store';

describe('useToolStore', () => {
  it('should execute tool', async () => {
    const { result } = renderHook(() => useToolStore());

    await act(async () => {
      await result.current.executeTool('search', { query: 'test' });
    });

    expect(result.current.executionStatus).toBe('success');
  });
});
```

**Testing Adapters:**
```typescript
import { ChatGPTAdapter } from './chatgpt.adapter';

describe('ChatGPTAdapter', () => {
  let adapter: ChatGPTAdapter;

  beforeEach(() => {
    adapter = new ChatGPTAdapter();
    document.body.innerHTML = `
      <textarea id="prompt-textarea"></textarea>
      <button data-testid="send-button">Send</button>
    `;
  });

  it('should insert text', async () => {
    await adapter.insertText('Hello, world!');

    const input = document.querySelector('#prompt-textarea');
    expect(input.value).toBe('Hello, world!');
  });

  it('should submit form', async () => {
    const button = document.querySelector('[data-testid="send-button"]');
    const clickSpy = vi.spyOn(button, 'click');

    await adapter.submitForm();

    expect(clickSpy).toHaveBeenCalled();
  });
});
```

**Testing MCP Client:**
```typescript
import { McpClient } from './McpClient';

describe('McpClient', () => {
  it('should connect to server', async () => {
    const client = new McpClient({
      serverUrl: 'http://localhost:3006/sse',
    });

    await expect(client.connect()).resolves.not.toThrow();
    expect(client.isConnected()).toBe(true);
  });

  it('should execute tool', async () => {
    const client = new McpClient({ serverUrl: '...' });
    await client.connect();

    const result = await client.executeTool('echo', { message: 'test' });
    expect(result.content).toEqual([{ type: 'text', text: 'test' }]);
  });
});
```

### 8.4 Coverage Goals

- **Unit Tests:** 80% code coverage minimum
- **Integration Tests:** All critical user flows
- **E2E Tests:** Happy paths + error scenarios for each platform

---

## 9. Common Tasks

### 9.1 Adding a New Transport Protocol

**Location:** `chrome-extension/src/mcpclient/plugins/`

**Steps:**
1. Create plugin class extending `BaseTransportPlugin`
2. Implement required methods (`connect`, `send`, `receive`, `disconnect`)
3. Register in `PluginRegistry`
4. Add configuration options
5. Write tests
6. Document usage

**Example:**
```typescript
// plugins/grpc/GrpcPlugin.ts
import { BaseTransportPlugin } from '../core/BaseTransportPlugin';

export class GrpcPlugin extends BaseTransportPlugin {
  id = 'grpc';
  supportedProtocols = ['grpc:', 'grpcs:'];

  async connect(url: string): Promise<void> {
    // gRPC connection logic
  }

  async send(request: unknown): Promise<void> {
    // Send gRPC request
  }

  async receive(): Promise<unknown> {
    // Receive gRPC response
  }

  async disconnect(): Promise<void> {
    // Clean up connection
  }
}
```

### 9.2 Adding a New UI Component

**Location:** `pages/content/src/components/`

**Steps:**
1. Create component file with TypeScript + React
2. Define props interface
3. Implement component logic
4. Add styles (Tailwind classes)
5. Export from `index.ts`
6. Add to Storybook (when available)
7. Write tests

**Template:**
```typescript
// components/MyComponent.tsx
import React from 'react';
import { cn } from '@/utils/cn';

export interface MyComponentProps {
  title: string;
  variant?: 'default' | 'primary' | 'secondary';
  onAction?: () => void;
  className?: string;
}

export const MyComponent: React.FC<MyComponentProps> = ({
  title,
  variant = 'default',
  onAction,
  className,
}) => {
  const handleClick = () => {
    onAction?.();
  };

  return (
    <div
      className={cn(
        'rounded-md p-4',
        variant === 'primary' && 'bg-blue-500 text-white',
        variant === 'secondary' && 'bg-gray-200 text-gray-800',
        className
      )}
      onClick={handleClick}
    >
      <h3 className="text-lg font-semibold">{title}</h3>
    </div>
  );
};
```

### 9.3 Adding a New Store

**Steps:**
1. Create store file in `pages/content/src/stores/`
2. Define state interface
3. Implement store with Zustand + Immer
4. Add persistence if needed
5. Export from `stores/index.ts`
6. Document in `stores/README.md`
7. Write tests

**Template:**
```typescript
// stores/feature.store.ts
import { create } from 'zustand';
import { immer } from 'zustand/middleware/immer';

interface FeatureState {
  // State
  items: string[];
  loading: boolean;
  error: string | null;
}

interface FeatureActions {
  // Actions
  addItem: (item: string) => void;
  removeItem: (id: string) => void;
  fetchItems: () => Promise<void>;
  reset: () => void;
}

type FeatureStore = FeatureState & FeatureActions;

export const useFeatureStore = create<FeatureStore>()(
  immer((set, get) => ({
    // Initial state
    items: [],
    loading: false,
    error: null,

    // Actions
    addItem: (item) =>
      set((state) => {
        state.items.push(item);
      }),

    removeItem: (id) =>
      set((state) => {
        state.items = state.items.filter((item) => item !== id);
      }),

    fetchItems: async () => {
      set({ loading: true, error: null });
      try {
        const items = await api.fetchItems();
        set({ items, loading: false });
      } catch (error) {
        set({ error: error.message, loading: false });
      }
    },

    reset: () =>
      set({
        items: [],
        loading: false,
        error: null,
      }),
  }))
);
```

### 9.4 Updating Dependencies

```bash
# Check outdated packages
pnpm outdated

# Update specific package
pnpm update package-name

# Update all packages to latest (caution!)
pnpm update --latest

# Update interactive (recommended)
pnpm update --interactive

# After updating, verify:
pnpm install
pnpm type-check
pnpm lint
pnpm build
```

**Rules:**
- Always test after updating dependencies
- Update one major version at a time for critical packages
- Check CHANGELOG/migration guides for breaking changes
- Update pnpm-lock.yaml in the same commit

### 9.5 Debugging in Browser

**Chrome DevTools:**
1. Open extension page (ChatGPT, etc.)
2. Right-click sidebar → Inspect
3. Console tab shows logs
4. Sources tab for breakpoints
5. Network tab for MCP requests

**Background Service Worker:**
1. Go to `chrome://extensions/`
2. Find "MCP SuperAssistant"
3. Click "Inspect views: service worker"
4. Console tab shows background logs

**Enable Debug Logging:**
```typescript
// Set in localStorage
localStorage.setItem('MCP_DEBUG', 'true');

// Or in .env
CEB_DEBUG=true pnpm dev
```

---

## 10. Debugging & Troubleshooting

### 10.1 Common Issues

**Issue: Extension not loading**
- Check manifest.json syntax
- Verify all required files are built
- Check Chrome DevTools console for errors
- Reload extension from chrome://extensions/

**Issue: Tool calls not detected**
- Verify adapter is registered and activated
- Check selector patterns in adapter
- Enable debug logging
- Inspect page DOM structure

**Issue: MCP connection fails**
- Verify proxy server is running (`npx @srbhptl39/mcp-superassistant-proxy`)
- Check server URL in settings
- Verify CORS headers
- Check network tab for request/response

**Issue: Build fails**
- Clear build cache: `pnpm clean:bundle`
- Delete node_modules: `pnpm clean:install`
- Verify Node version: `node -v` (should be >=22.12.0)
- Check for TypeScript errors: `pnpm type-check`

**Issue: Hot reload not working**
- Restart dev server
- Clear browser cache
- Check HMR WebSocket connection
- Verify file is being watched (check Vite output)

### 10.2 Debugging Techniques

**Console Logging:**
```typescript
import { Logger } from '@extension/shared';

const logger = new Logger('MyComponent');

logger.debug('Debug message', { data });
logger.info('Info message');
logger.warn('Warning message');
logger.error('Error message', error);
```

**React DevTools:**
- Install React DevTools extension
- Inspect component props/state
- Profile component renders
- Identify performance bottlenecks

**Zustand DevTools:**
```typescript
import { devtools } from 'zustand/middleware';

export const useStore = create(
  devtools(
    (set) => ({
      // store implementation
    }),
    { name: 'MyStore' }
  )
);
```

**Network Debugging:**
- Open Network tab in DevTools
- Filter by "Fetch/XHR"
- Look for MCP requests
- Check request/response payloads
- Verify status codes

### 10.3 Performance Profiling

**React Profiler:**
```typescript
import { Profiler } from 'react';

const onRender = (id, phase, actualDuration) => {
  console.log(`${id} (${phase}) took ${actualDuration}ms`);
};

<Profiler id="Sidebar" onRender={onRender}>
  <Sidebar />
</Profiler>
```

**Chrome Performance Tab:**
1. Open DevTools → Performance
2. Click Record
3. Perform actions
4. Stop recording
5. Analyze flame graph

**Bundle Analysis:**
```bash
pnpm build
# Analyze dist/stats.html
```

---

## 11. Do's and Don'ts

### 11.1 Code Quality Do's ✅

- ✅ **Use TypeScript** everywhere (no plain JavaScript)
- ✅ **Write descriptive names** for variables, functions, components
- ✅ **Keep functions small** (< 50 lines ideally)
- ✅ **Use explicit types** instead of `any`
- ✅ **Handle errors properly** with try/catch and logging
- ✅ **Document public APIs** with JSDoc comments
- ✅ **Write tests** for new features
- ✅ **Use existing utilities** before creating new ones
- ✅ **Follow existing patterns** in the codebase
- ✅ **Commit frequently** with meaningful messages

### 11.2 Code Quality Don'ts ❌

- ❌ **Don't use `any` type** (use `unknown` or proper types)
- ❌ **Don't ignore TypeScript errors** (fix them, don't suppress)
- ❌ **Don't skip error handling** (always handle failures)
- ❌ **Don't hardcode values** (use constants or config)
- ❌ **Don't use `var`** (use `const` or `let`)
- ❌ **Don't mutate state directly** (use Immer in stores)
- ❌ **Don't create circular dependencies**
- ❌ **Don't use default exports** (except React lazy loading)
- ❌ **Don't commit commented-out code** (use git history)
- ❌ **Don't commit without testing** locally first

### 11.3 Extension-Specific Do's ✅

- ✅ **Test in both Chrome and Firefox** before committing
- ✅ **Use Shadow DOM** for UI isolation
- ✅ **Minimize content script size** (lazy load when possible)
- ✅ **Handle permission errors** gracefully
- ✅ **Respect user preferences** (theme, position, size)
- ✅ **Log errors to background** for debugging
- ✅ **Use message passing** for cross-context communication
- ✅ **Clean up event listeners** on unmount
- ✅ **Test with ad blockers** enabled
- ✅ **Verify manifest permissions** are minimal

### 11.4 Extension-Specific Don'ts ❌

- ❌ **Don't pollute global scope** (use module pattern)
- ❌ **Don't modify page DOM** unnecessarily (use Shadow DOM)
- ❌ **Don't block page load** (defer non-critical work)
- ❌ **Don't request unnecessary permissions**
- ❌ **Don't assume DOM structure** (use robust selectors)
- ❌ **Don't store sensitive data** in localStorage
- ❌ **Don't use eval()** or inline scripts (CSP violation)
- ❌ **Don't make synchronous XHR** requests
- ❌ **Don't ignore CORS errors** (use proxy if needed)
- ❌ **Don't forget Firefox compatibility** (test both browsers)

---

## 12. Quick Reference

### 12.1 Directory Quick Links

| Component | Path |
|-----------|------|
| Background worker | `chrome-extension/src/background/` |
| MCP client | `chrome-extension/src/mcpclient/` |
| Content script | `pages/content/src/` |
| React components | `pages/content/src/components/` |
| Site adapters | `pages/content/src/plugins/adapters/` |
| Zustand stores | `pages/content/src/stores/` |
| React hooks | `pages/content/src/hooks/` |
| Event system | `pages/content/src/events/` |
| Type definitions | `pages/content/src/types/` |
| Utilities | `pages/content/src/utils/` |
| Shared packages | `packages/` |
| Documentation | `README.md`, `pages/content/src/*/README.md` |

### 12.2 Command Quick Reference

| Task | Command |
|------|---------|
| Start dev server | `pnpm dev` |
| Build for production | `pnpm build` |
| Type check | `pnpm type-check` |
| Lint and fix | `pnpm lint` |
| Format code | `pnpm prettier` |
| Run tests | `pnpm test` |
| Create zip | `pnpm zip` |
| Clean build | `pnpm clean:bundle` |
| Clean install | `pnpm clean:install` |

### 12.3 File Naming Patterns

| Type | Pattern | Example |
|------|---------|---------|
| React component | `PascalCase.tsx` | `Sidebar.tsx` |
| TypeScript file | `kebab-case.ts` | `mcp-client.ts` |
| Store | `noun.store.ts` | `tool.store.ts` |
| Hook | `useNoun.ts` | `useAdapter.ts` |
| Type definitions | `noun.types.ts` | `mcp.types.ts` |
| Utility | `verbNoun.ts` | `formatText.ts` |
| Adapter | `site.adapter.ts` | `chatgpt.adapter.ts` |
| Plugin | `Name Plugin.ts` | `SSEPlugin.ts` |

### 12.4 Import Alias Reference

| Alias | Resolves To | Usage |
|-------|-------------|-------|
| `@extension/*` | chrome-extension packages | `import { Logger } from '@extension/shared'` |
| `@/` | `pages/content/src/` | `import { Button } from '@/components/ui/button'` |
| `@/components` | `pages/content/src/components` | `import { Sidebar } from '@/components/Sidebar'` |
| `@/stores` | `pages/content/src/stores` | `import { useToolStore } from '@/stores/tool.store'` |
| `@/hooks` | `pages/content/src/hooks` | `import { useAdapter } from '@/hooks/useAdapter'` |

### 12.5 Key Files Reference

| File | Purpose |
|------|---------|
| `chrome-extension/manifest.ts` | Extension manifest configuration |
| `chrome-extension/src/background/index.ts` | Background service worker entry |
| `chrome-extension/src/mcpclient/McpClient.ts` | MCP client implementation |
| `pages/content/src/index.tsx` | Content script entry point |
| `pages/content/src/components/Sidebar/index.tsx` | Main sidebar UI |
| `pages/content/src/plugins/PluginRegistry.ts` | Plugin system registry |
| `turbo.json` | Turborepo task configuration |
| `.env` | Environment variables (gitignored) |
| `.example.env` | Environment template |

### 12.6 Useful Resources

**Official Documentation:**
- MCP Spec: https://modelcontextprotocol.io/
- React Docs: https://react.dev/
- Zustand Docs: https://zustand.docs.pmnd.rs/
- Vite Docs: https://vitejs.dev/
- Tailwind CSS: https://tailwindcss.com/

**Extension Development:**
- Chrome Extensions: https://developer.chrome.com/docs/extensions/
- Firefox Add-ons: https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions
- Manifest V3: https://developer.chrome.com/docs/extensions/mv3/

**TypeScript:**
- TypeScript Handbook: https://www.typescriptlang.org/docs/
- Type Challenges: https://github.com/type-challenges/type-challenges

---

## Appendix: Context for AI Assistants

### When to Consult This Document

**Always reference this document when:**
- Adding new features
- Fixing bugs
- Refactoring code
- Creating new components/adapters
- Updating dependencies
- Writing tests
- Improving documentation

### How to Use This Document

1. **Understand the architecture** before making changes
2. **Follow conventions** religiously for consistency
3. **Use existing patterns** instead of inventing new ones
4. **Test thoroughly** in both Chrome and Firefox
5. **Document changes** in code and README files
6. **Update this document** if conventions change

### Communication with Human Developers

When working with this codebase:
- Ask clarifying questions if requirements are ambiguous
- Propose multiple solutions for complex problems
- Explain trade-offs in your implementation choices
- Flag potential issues or technical debt
- Suggest improvements to architecture/conventions
- Document your reasoning in code comments

### Maintaining Code Quality

Your contributions should:
- Match existing code style exactly
- Include proper TypeScript types
- Handle errors gracefully
- Be well-documented
- Be tested (when test infrastructure exists)
- Follow the single responsibility principle
- Be DRY (Don't Repeat Yourself)
- Prioritize readability over cleverness

---

**Document Version:** 1.0.0
**Last Updated:** 2025-11-17
**Maintained By:** MCP SuperAssistant Development Team

For questions or suggestions about this document, please open an issue on GitHub.
