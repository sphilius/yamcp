# CLAUDE.md - AI Assistant Development Guide

**Project:** YAMCP (Yet Another MCP)
**Version:** 0.2.2
**Last Updated:** 2025-11-17

This document provides comprehensive guidance for AI assistants (like Claude) working on the YAMCP codebase. It covers architecture, conventions, workflows, and best practices.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Key Concepts](#key-concepts)
4. [Architecture Deep Dive](#architecture-deep-dive)
5. [Development Workflows](#development-workflows)
6. [Coding Conventions](#coding-conventions)
7. [Testing Guidelines](#testing-guidelines)
8. [Common Tasks](#common-tasks)
9. [Troubleshooting](#troubleshooting)
10. [Important Files Reference](#important-files-reference)

## Project Overview

### What is YAMCP?

YAMCP is a CLI tool that acts as a workspace manager and gateway for Model Context Protocol (MCP) servers. It allows users to:

- Organize multiple MCP servers into workspaces
- Connect AI applications to multiple MCP servers simultaneously
- Centralize logging and monitoring
- Support both local (stdio) and remote (SSE) MCP servers

### Tech Stack

- **Language:** TypeScript 5
- **Runtime:** Node.js
- **CLI Framework:** Commander.js 13
- **MCP SDK:** @modelcontextprotocol/sdk 1.9.0
- **Validation:** Zod 3.24
- **Logging:** Winston 3.17
- **Testing:** Vitest 1.0 (configured, no tests yet)
- **Package Manager:** pnpm

### Key Dependencies

```json
{
  "@modelcontextprotocol/sdk": "^1.9.0",  // MCP protocol implementation
  "commander": "^13.1.0",                  // CLI framework
  "zod": "^3.24.2",                        // Schema validation
  "winston": "^3.17.0",                    // Logging
  "prompts": "^2.4.2",                     // Interactive CLI prompts
  "chalk": "^5.4.1",                       // Terminal colors
  "boxen": "^8.0.1",                       // Terminal boxes
  "ora": "^8.2.0"                          // Spinners
}
```

## Codebase Structure

### Directory Layout

```
yamcp/
├── src/
│   ├── index.ts              # CLI entry point
│   ├── gateway.ts            # Main gateway orchestrator
│   ├── gatewayServer.ts      # MCP server (stdio transport)
│   ├── gatewayRouter.ts      # Request routing & provider mgmt
│   ├── providerClient.ts     # MCP client connections
│   ├── providerScanner.ts    # Server capability scanning
│   ├── config.ts             # Global configuration
│   │
│   ├── cli/                  # CLI command layer
│   │   ├── server/          # Server management commands
│   │   ├── workspace/       # Workspace management commands
│   │   ├── run/             # Gateway execution
│   │   ├── log/             # Logging commands
│   │   ├── common/          # Shared CLI utilities
│   │   └── types.ts         # CLI types
│   │
│   ├── store/               # Data persistence layer
│   │   ├── schema.ts        # Zod schemas
│   │   ├── loader.ts        # File I/O
│   │   ├── provider.ts      # Provider CRUD
│   │   └── workspace.ts     # Workspace CRUD
│   │
│   ├── utility/             # Shared utilities
│   │   ├── logger.ts        # Logging utilities
│   │   ├── namespace.ts     # Namespacing logic
│   │   └── file.ts          # File operations
│   │
│   ├── hooks/               # Hook types
│   │   └── type.ts
│   │
│   └── example-servers.json # Example configurations
│
├── dist/                     # Build output (gitignored)
├── package.json
├── tsconfig.json
├── tsconfig.base.json
├── vitest.config.ts
├── README.md
├── UPDATES.md               # Project status report
├── CLAUDE.md                # This file
└── LICENSE
```

### Layer Responsibilities

1. **CLI Layer** (`src/cli/`)
   - User interaction
   - Command parsing
   - Input validation
   - Output formatting
   - Calls store and gateway layers

2. **Gateway Layer** (`src/gateway*.ts`)
   - MCP protocol implementation
   - Request routing
   - Provider connection management
   - Tool/prompt/resource handling

3. **Store Layer** (`src/store/`)
   - Configuration persistence
   - Data validation
   - CRUD operations
   - File system interaction

4. **Utility Layer** (`src/utility/`)
   - Shared helpers
   - Logging
   - Namespacing
   - File operations

## Key Concepts

### 1. MCP Servers (Providers)

An MCP server provides tools, prompts, and resources through the Model Context Protocol. In YAMCP, they're called "providers" internally.

**Schema:** `src/store/schema.ts:27-31`

```typescript
{
  namespace: string,      // Unique identifier (1-15 chars)
  type: "stdio" | "sse",  // Connection type
  providerParameters: {
    // For stdio:
    command: string,
    args?: string[],
    env?: Record<string, string>,
    cwd?: string,

    // For SSE:
    url: string
  }
}
```

### 2. Workspaces (YAMs)

A workspace is a named collection of MCP servers. When you run a workspace, YAMCP starts a gateway that connects to all servers in that workspace.

**Schema:** `src/store/schema.ts:36`

```typescript
{
  [workspaceName: string]: string[]  // Array of provider namespaces
}
```

### 3. Gateway

The gateway is the core runtime component:

- **GatewayServer** - MCP server that AI apps connect to (stdio)
- **GatewayRouter** - Routes requests to appropriate providers
- **McpGateway** - Orchestrates server and router

### 4. Namespacing

To prevent naming conflicts between servers, all tools/prompts are namespaced:

- Format: `{namespace}_{original_name}`
- Example: `filesystem_read_file`, `memory_create`
- Automatically added/removed during routing

**Implementation:** `src/utility/namespace.ts`

### 5. Configuration Storage

Configurations are stored as JSON files in platform-specific locations:

- **Linux:** `~/.local/share/yamcp/`
- **macOS:** `~/Library/Application Support/yamcp/`
- **Windows:** `%LOCALAPPDATA%\yamcp\`

Files:
- `providers.json` - MCP server configurations
- `workspaces.json` - Workspace definitions

Logs:
- **Linux:** `~/.local/state/yamcp/log/`
- **macOS:** `~/Library/Logs/yamcp/`
- **Windows:** `%LOCALAPPDATA%\yamcp\Log\`

## Architecture Deep Dive

### Request Flow

```
AI App (Claude Desktop, Cursor, etc.)
  ↓ stdio
GatewayServer (receives MCP request)
  ↓
McpGateway (coordinates)
  ↓
GatewayRouter (routes by namespace)
  ↓
McpClient (provider connection)
  ↓ stdio/SSE
External MCP Server
```

### Component Interaction

#### 1. CLI Command Execution

```
User runs: yamcp server add
  ↓
index.ts → serverCommands()
  ↓
cli/server/server.ts → addProviderAction()
  ↓
Prompts user for input
  ↓
store/provider.ts → addMcpProviders()
  ↓
store/loader.ts → saveProviders()
  ↓
Writes to providers.json
```

#### 2. Gateway Startup

```
User runs: yamcp run my-workspace
  ↓
cli/run/actions/runGateway.ts
  ↓
Loads providers and workspaces from store
  ↓
Creates GatewayServer, GatewayRouter, Logger
  ↓
Creates McpGateway instance
  ↓
gateway.start(providers)
  ├─→ Sets request handlers
  ├─→ router.connect(providers)  // Connect to all MCP servers
  └─→ server.start()             // Start stdio server
  ↓
Listens for requests from AI app
```

#### 3. Tool Request Handling

```
AI App calls tool: filesystem_read_file
  ↓
GatewayServer receives request
  ↓
McpGateway.toolRequestHandler
  ↓
GatewayRouter.routeToolRequest()
  ├─→ Parse namespace: "filesystem"
  ├─→ Get provider client for "filesystem"
  ├─→ Strip namespace: "read_file"
  └─→ Forward request to provider
  ↓
Provider returns result
  ↓
Response sent back to AI app
```

### Key Classes

#### McpGateway (`src/gateway.ts`)

Main orchestrator that coordinates the gateway server and router.

**Responsibilities:**
- Register request handlers
- Start/stop server and router
- Coordinate tool/prompt/resource requests

**Methods:**
- `start(providers)` - Initialize and start gateway
- `stop()` - Gracefully shut down
- `setToolRequestHandler()` - Register tool handlers
- `setPromptRequestHandler()` - Register prompt handlers

#### GatewayServer (`src/gatewayServer.ts`)

MCP server implementation using stdio transport.

**Responsibilities:**
- Provide MCP server to AI apps
- Handle stdio communication
- Expose server capabilities

**Methods:**
- `start()` - Connect transport
- `stop()` - Close server

#### GatewayRouter (`src/gatewayRouter.ts`)

Routes requests to appropriate providers based on namespaces.

**Responsibilities:**
- Connect to all provider clients
- Route tool/prompt requests
- Manage provider connections
- Namespace handling

**Methods:**
- `connect(providers)` - Connect to all MCP servers
- `listTools()` - Aggregate tools from all providers
- `listPrompts()` - Aggregate prompts from all providers
- `routeToolRequest(request)` - Route tool call to provider
- `routePromptRequest(request)` - Route prompt to provider
- `start(providers)` - Initialize router
- `stop()` - Disconnect all providers

#### Logger (`src/utility/logger.ts`)

Winston-based logging system with unique namespaces.

**Features:**
- Separate error.log and combined.log
- JSON formatted logs
- Unique namespace per run (prevents collisions)
- Graceful shutdown with log flushing

**Methods:**
- `info(message, metadata)` - Log info
- `error(error, metadata)` - Log error
- `logMessage(logMsg)` - Log MCP message
- `flushLogs()` - Flush logs
- `flushLogsAndExit(code)` - Flush and exit

## Development Workflows

### Setting Up Development Environment

```bash
# Clone repository
git clone https://github.com/hamidra/yamcp.git
cd yamcp

# Install dependencies
pnpm install

# Build the project
pnpm run build

# Run in development mode
pnpm run dev -- <command>

# Example: Run dev version with arguments
pnpm run dev -- server list
```

### Building

```bash
# Clean build
pnpm run clean

# Build TypeScript
pnpm run build

# The build:
# 1. Cleans dist/ directory
# 2. Compiles TypeScript to JavaScript
# 3. Copies example-servers.json to dist/
# 4. Makes dist/index.js executable
```

### Running Tests

```bash
# Run tests once
pnpm test

# Watch mode
pnpm run test:watch

# Currently: No tests exist (needs implementation)
```

### Linting

```bash
pnpm run lint
```

### Publishing

```bash
# Bump version in package.json
# Then publish (build runs automatically)
pnpm publish
```

## Coding Conventions

### TypeScript Guidelines

1. **Use Explicit Types**
   ```typescript
   // Good
   function addProvider(provider: McpProvider): void {
     // ...
   }

   // Avoid
   function addProvider(provider: any) {
     // ...
   }
   ```

2. **Prefer Interfaces for Objects**
   ```typescript
   // For data structures
   interface ServerConfig {
     name: string;
     type: "stdio" | "sse";
   }
   ```

3. **Use Type for Unions/Aliases**
   ```typescript
   type Namespace = string;
   type NamespacedName = `${Namespace}_${string}`;
   ```

4. **Use Zod for Runtime Validation**
   ```typescript
   import { z } from "zod";

   const MySchema = z.object({
     name: z.string().min(1),
     type: z.enum(["stdio", "sse"])
   });

   type MyType = z.infer<typeof MySchema>;
   ```

### File Naming

- **Source files:** camelCase (e.g., `gatewayRouter.ts`)
- **Test files:** `*.test.ts` or `*.spec.ts` (when created)
- **Type files:** `types.ts` or `schema.ts`
- **Config files:** lowercase with dots (e.g., `tsconfig.json`)

### Code Organization

1. **Imports Order**
   ```typescript
   // 1. Node built-ins
   import path from "path";
   import fs from "fs";

   // 2. External packages
   import { Command } from "commander";
   import chalk from "chalk";

   // 3. Internal modules (absolute paths)
   import { McpGateway } from "./gateway";
   import { Logger } from "./utility/logger";

   // 4. Types
   import type { McpProvider } from "./store/schema";
   ```

2. **Function Organization**
   ```typescript
   // 1. Type definitions
   type MyType = {...};

   // 2. Constants
   const CONSTANT = "value";

   // 3. Helper functions
   function helper() {...}

   // 4. Main exported functions/classes
   export class MyClass {...}
   export function myFunction() {...}
   ```

3. **Class Organization**
   ```typescript
   class MyClass {
     // 1. Private properties
     private _prop: string;

     // 2. Public properties
     public config: Config;

     // 3. Constructor
     constructor() {...}

     // 4. Private methods
     private _helper() {...}

     // 5. Public methods
     public start() {...}
     public stop() {...}
   }
   ```

### Error Handling

1. **Throw Errors for Invalid State**
   ```typescript
   if (!this.providers) {
     throw new Error("Providers not connected");
   }
   ```

2. **Use McpError for MCP Protocol Errors**
   ```typescript
   import { McpError, ErrorCode } from "@modelcontextprotocol/sdk/types.js";

   if (!isValidName(name)) {
     throw new McpError(
       ErrorCode.InvalidParams,
       "Invalid tool name. Missing namespace."
     );
   }
   ```

3. **Log Errors Before Throwing**
   ```typescript
   try {
     await riskyOperation();
   } catch (error) {
     logger?.error("Operation failed", { error });
     throw error;
   }
   ```

### Async/Await Patterns

1. **Always Use async/await**
   ```typescript
   // Good
   async function loadConfig() {
     const data = await fs.promises.readFile(path);
     return JSON.parse(data);
   }

   // Avoid
   function loadConfig() {
     return fs.promises.readFile(path)
       .then(data => JSON.parse(data));
   }
   ```

2. **Parallel Operations**
   ```typescript
   // Use Promise.all for parallel operations
   const providers = await Promise.all(
     providerPromises.map(p => connectProviderClient(p))
   );
   ```

### CLI Conventions

1. **Use Prompts for Interactive Input**
   ```typescript
   import prompts from "prompts";

   const response = await prompts({
     type: "text",
     name: "value",
     message: "Enter name:",
     validate: value => value.length > 0 || "Required"
   });
   ```

2. **Use Chalk for Colors**
   ```typescript
   import chalk from "chalk";

   console.log(chalk.green("✓ Success"));
   console.log(chalk.red("✗ Error"));
   console.log(chalk.yellow("⚠ Warning"));
   ```

3. **Use Boxen for Important Messages**
   ```typescript
   import boxen from "boxen";

   console.log(boxen("Important message", {
     padding: 1,
     borderColor: "cyan",
     borderStyle: "round"
   }));
   ```

4. **Use Ora for Long Operations**
   ```typescript
   import ora from "ora";

   const spinner = ora("Loading...").start();
   await longOperation();
   spinner.succeed("Done!");
   ```

## Testing Guidelines

### Test Structure (To Be Implemented)

When adding tests, follow this structure:

```
src/
├── gateway.ts
├── gateway.test.ts         # Unit tests for gateway
├── gatewayRouter.ts
├── gatewayRouter.test.ts   # Unit tests for router
└── cli/
    └── server/
        └── actions/
            ├── add.ts
            └── add.test.ts # Unit tests for add command
```

### Test Patterns

1. **Unit Tests**
   ```typescript
   import { describe, it, expect, beforeEach } from "vitest";
   import { parseNamespace } from "./namespace";

   describe("namespace", () => {
     describe("parseNamespace", () => {
       it("should parse namespaced name correctly", () => {
         const result = parseNamespace("filesystem_read_file");
         expect(result).toEqual({
           namespace: "filesystem",
           name: "read_file"
         });
       });

       it("should handle names with multiple underscores", () => {
         const result = parseNamespace("server_memory_create_key");
         expect(result).toEqual({
           namespace: "server",
           name: "memory_create_key"
         });
       });
     });
   });
   ```

2. **Integration Tests**
   ```typescript
   describe("Gateway Integration", () => {
     it("should route tool request to correct provider", async () => {
       const gateway = new McpGateway(router, server, logger);
       await gateway.start(mockProviders);

       const result = await gateway.routeToolRequest({
         method: "tools/call",
         params: { name: "filesystem_read" }
       });

       expect(result).toBeDefined();
     });
   });
   ```

3. **Mock MCP Servers**
   ```typescript
   // Create mock provider for testing
   const mockProvider: McpProvider = {
     namespace: "test",
     type: "stdio",
     providerParameters: {
       command: "node",
       args: ["./test/mock-server.js"]
     }
   };
   ```

## Common Tasks

### Adding a New CLI Command

1. **Create command file**
   ```typescript
   // src/cli/mycommand/mycommand.ts
   import { Command } from "commander";
   import { myAction } from "./actions/myAction";

   export function myCommands(program: Command) {
     const cmd = program.command("mycommand");

     cmd
       .command("subcommand")
       .description("Does something")
       .argument("<arg>", "Description")
       .option("-f, --flag", "Optional flag")
       .action((arg, options) => {
         myAction(arg, options);
       });
   }
   ```

2. **Create action file**
   ```typescript
   // src/cli/mycommand/actions/myAction.ts
   import chalk from "chalk";
   import { loadProvidersMap } from "../../../store/loader";

   export async function myAction(arg: string, options: any) {
     try {
       // Your logic here
       console.log(chalk.green("Success!"));
     } catch (error) {
       console.error(chalk.red("Error:"), error);
       process.exit(1);
     }
   }
   ```

3. **Register in index.ts**
   ```typescript
   // src/index.ts
   import { myCommands } from "./cli/mycommand/mycommand";

   // Add to program
   myCommands(program);
   ```

### Adding a New Store Function

1. **Define schema in `src/store/schema.ts`**
   ```typescript
   const MySchema = z.object({
     name: z.string(),
     value: z.number()
   });

   type MyType = z.infer<typeof MySchema>;
   export { MySchema };
   export type { MyType };
   ```

2. **Add loader functions in `src/store/loader.ts`**
   ```typescript
   export function loadMyData(): MyType[] {
     const data = readJsonFile(MY_DATA_PATH);
     return MySchema.array().parse(data);
   }

   export function saveMyData(data: MyType[]): void {
     writeJsonFile(MY_DATA_PATH, data);
   }
   ```

3. **Add CRUD functions in dedicated file**
   ```typescript
   // src/store/mydata.ts
   import { loadMyData, saveMyData } from "./loader";
   import type { MyType } from "./schema";

   export function addMyData(item: MyType) {
     const data = loadMyData();
     data.push(item);
     saveMyData(data);
   }

   export function removeMyData(name: string) {
     let data = loadMyData();
     data = data.filter(item => item.name !== name);
     saveMyData(data);
   }
   ```

### Adding Gateway Functionality

To add resource support (current TODO):

1. **Add handler in `src/gateway.ts`**
   ```typescript
   private setResourceRequestHandler() {
     const mcpServer = this.server.mcpServer;

     if (this._resourceHandlersInitialized) {
       return;
     }

     mcpServer.registerCapabilities({
       resources: { listChanged: true }
     });

     mcpServer.setRequestHandler(
       ListResourcesRequestSchema,
       async (request) => {
         this._logger?.logMessage({ level: "info", data: request });
         return { resources: await this.router.listResources() };
       }
     );

     mcpServer.setRequestHandler(
       ReadResourceRequestSchema,
       async (request) => {
         this._logger?.logMessage({ level: "info", data: request });
         return await this.router.routeResourceRequest(request);
       }
     );
   }
   ```

2. **Add router methods in `src/gatewayRouter.ts`**
   ```typescript
   async listResources() {
     if (!this.providers) {
       throw new Error("Providers not connected");
     }

     const resourceList = [];
     for (const [namespace, provider] of this.providers.entries()) {
       const capabilities = await provider.getServerCapabilities();
       if (capabilities?.resources) {
         const { resources } = await provider.listResources();
         const namespaceResources = resources.map(resource => ({
           ...resource,
           uri: addNamespace(namespace, resource.uri)
         }));
         resourceList.push(...namespaceResources);
       }
     }
     return resourceList;
   }

   async routeResourceRequest(request: ReadResourceRequest) {
     const { uri } = request.params;
     if (!isNamespacedName(uri)) {
       throw new McpError(
         ErrorCode.InvalidParams,
         "Invalid resource URI. Missing namespace."
       );
     }

     const { namespace, name: resourceUri } = parseNamespace(uri);
     const provider = this.providers?.get(namespace);

     if (!provider) {
       throw new McpError(
         ErrorCode.InvalidParams,
         `Provider ${namespace} not found`
       );
     }

     request.params.uri = resourceUri;
     return await provider.request(request, ReadResourceResultSchema);
   }
   ```

3. **Call handler in `start()`**
   ```typescript
   async start(providersConfig: McpProvider[]) {
     this.setToolRequestHandler();
     this.setPromptRequestHandler();
     this.setResourceRequestHandler(); // Add this
     // ...rest of start logic
   }
   ```

### Debugging

1. **Enable verbose logging**
   ```typescript
   // In utility/logger.ts, change level
   level: "debug",  // instead of "info"
   ```

2. **Check logs location**
   ```bash
   yamcp log
   ```

3. **Inspect configurations**
   ```bash
   # On Linux/macOS
   cat ~/.local/share/yamcp/providers.json
   cat ~/.local/share/yamcp/workspaces.json

   # Or use jq for pretty print
   cat ~/.local/share/yamcp/providers.json | jq
   ```

4. **Use MCP Inspector**
   ```bash
   pnpm run inspect
   ```

5. **Run with tsx directly**
   ```bash
   npx tsx src/index.ts server list
   ```

## Troubleshooting

### Common Issues

#### 1. Build Fails

**Symptom:** TypeScript compilation errors

**Solutions:**
- Check `tsconfig.json` is correct
- Ensure all dependencies installed: `pnpm install`
- Clear and rebuild: `pnpm run clean && pnpm run build`

#### 2. CLI Command Not Found

**Symptom:** `yamcp: command not found`

**Solutions:**
- If installed globally: `npm install -g yamcp`
- If running locally: Use `npx yamcp` or `pnpm run dev`
- Check PATH includes global npm bin

#### 3. Provider Connection Fails

**Symptom:** "Failed to connect to provider"

**Solutions:**
- Verify provider command is correct
- Check provider is installed (e.g., `npx @modelcontextprotocol/server-filesystem`)
- Use `yamcp server scan` to test connection
- Check logs: `yamcp log`

#### 4. Workspace Not Found

**Symptom:** "Workspace X not found"

**Solutions:**
- List workspaces: `yamcp yam list`
- Check workspace exists in `workspaces.json`
- Recreate workspace: `yamcp yam create`

#### 5. Tool/Prompt Not Available

**Symptom:** Tool from provider not showing in AI app

**Solutions:**
- Verify server is in workspace
- Check server connection: `yamcp yam scan <workspace>`
- Restart AI app to refresh tools
- Check namespace format: `{namespace}_{toolname}`

## Important Files Reference

### Configuration Files

| File | Purpose | Location |
|------|---------|----------|
| `tsconfig.json` | TypeScript compiler config | Root |
| `tsconfig.base.json` | Base TS config | Root |
| `package.json` | npm package definition | Root |
| `vitest.config.ts` | Test configuration | Root |
| `providers.json` | MCP server configs | Platform data dir |
| `workspaces.json` | Workspace definitions | Platform data dir |

### Source Files

| File | Key Exports | Purpose |
|------|-------------|---------|
| `src/index.ts` | CLI program | Entry point |
| `src/gateway.ts` | `McpGateway` | Main orchestrator |
| `src/gatewayServer.ts` | `GatewayServer` | MCP server |
| `src/gatewayRouter.ts` | `GatewayRouter` | Request router |
| `src/providerClient.ts` | Connection helpers | Provider clients |
| `src/config.ts` | Constants | Global config |
| `src/store/schema.ts` | Zod schemas | Type definitions |
| `src/store/loader.ts` | I/O functions | File operations |
| `src/utility/logger.ts` | `Logger` | Logging |
| `src/utility/namespace.ts` | Namespace helpers | Namespacing |

### Important Line References

| Description | File:Line |
|-------------|-----------|
| Resources TODO | `src/gateway.ts:132-136` |
| Tool request handler | `src/gateway.ts:55-79` |
| Prompt request handler | `src/gateway.ts:106-129` |
| Namespace parsing | `src/utility/namespace.ts:10-12` |
| Provider schema | `src/store/schema.ts:27-31` |
| Workspace schema | `src/store/schema.ts:36` |
| Logger creation | `src/utility/logger.ts:24-48` |
| Gateway startup | `src/cli/run/actions/runGateway.ts:8-62` |

## Best Practices Summary

### DO

✅ Use Zod schemas for all data validation
✅ Use async/await for asynchronous operations
✅ Log errors before throwing
✅ Use TypeScript strict types
✅ Use prompts for CLI input
✅ Use chalk/boxen/ora for CLI output
✅ Handle SIGINT gracefully
✅ Flush logs before exit
✅ Validate user input
✅ Use namespacing for tools/prompts
✅ Write tests for new features (when test infrastructure exists)
✅ Update documentation when adding features

### DON'T

❌ Use `any` type without good reason
❌ Hardcode file paths
❌ Ignore errors silently
❌ Mix promises and callbacks
❌ Use console.log in production code (use Logger)
❌ Mutate configuration objects directly
❌ Skip input validation
❌ Forget to close connections on shutdown
❌ Leave TODOs without GitHub issues
❌ Break backward compatibility without major version bump

## Contributing

When contributing to YAMCP:

1. **Before Starting**
   - Check existing issues
   - Discuss major changes first
   - Read UPDATES.md for current status

2. **Development**
   - Create feature branch
   - Follow coding conventions
   - Write tests (when infrastructure exists)
   - Update documentation

3. **Testing**
   - Test CLI commands manually
   - Test with real MCP servers
   - Test error cases
   - Check logs for issues

4. **Committing**
   - Use conventional commits
   - Write descriptive messages
   - Reference issues

5. **Pull Requests**
   - Describe changes clearly
   - Include examples
   - Update UPDATES.md if needed
   - Ensure build passes

## Resources

### Documentation

- [MCP Documentation](https://modelcontextprotocol.io/)
- [MCP SDK GitHub](https://github.com/modelcontextprotocol/typescript-sdk)
- [Commander.js Docs](https://github.com/tj/commander.js)
- [Zod Documentation](https://zod.dev/)
- [Winston Documentation](https://github.com/winstonjs/winston)
- [Vitest Documentation](https://vitest.dev/)

### Related Tools

- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) - Debug MCP servers
- [MCP Servers](https://github.com/modelcontextprotocol/servers) - Official MCP servers

### Project Links

- [GitHub Repository](https://github.com/hamidra/yamcp)
- [npm Package](https://www.npmjs.com/package/yamcp)
- [Security Audit](https://mseep.ai/app/hamidra-yamcp)

---

**Last Updated:** 2025-11-17
**Maintainer:** hamidra
**License:** MIT

For questions or issues, please visit the [GitHub Issues](https://github.com/hamidra/yamcp/issues) page.
