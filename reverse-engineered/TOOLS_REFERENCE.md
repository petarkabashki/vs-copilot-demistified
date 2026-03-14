# Tools Reference

Complete reference of all tools available to the Copilot Chat agent, organized by category.

## Overview

The Copilot Chat extension provides a comprehensive set of tools that enable the agent to interact with files, search the workspace, execute commands, and integrate with VS Code features.

**Location**: [`src/extension/tools/node/allTools.ts`](../src/extension/tools/node/allTools.ts)

## Tool Categories

1. [File Operations](#file-operations)
2. [Edit Operations](#edit-operations)
3. [Search Tools](#search-tools)
4. [VS Code Integration](#vs-code-integration)
5. [Testing Tools](#testing-tools)
6. [Task Execution](#task-execution)
7. [Notebook Tools](#notebook-tools)
8. [GitHub Integration](#github-integration)
9. [Specialized Tools](#specialized-tools)

---

## File Operations

Tools for reading, creating, modifying, and managing files and directories.

### `readFile`

**Purpose**: Read the contents of a file

**Parameters**:
```typescript
{
  uri: string;        // File URI to read
  range?: {          // Optional line range
    start: number;
    end: number;
  };
}
```

**Implementation**: [`src/extension/tools/node/readFile.ts`](../src/extension/tools/node/readFile.ts)

**Use Cases**:
- Reading source code files for analysis
- Viewing configuration files
- Examining test files
- Reading documentation

---

### `createFile`

**Purpose**: Create a new file with specified content

**Parameters**:
```typescript
{
  uri: string;       // File URI to create
  content: string;   // File content
  overwrite?: boolean; // Overwrite if exists
}
```

**Implementation**: [`src/extension/tools/node/createFile.ts`](../src/extension/tools/node/createFile.ts)

**Use Cases**:
- Creating new source files
- Generating configuration files
- Creating test files
- Writing documentation

---

### `createDirectory`

**Purpose**: Create a new directory (and parent directories if needed)

**Parameters**:
```typescript
{
  uri: string;       // Directory URI to create
}
```

**Implementation**: Uses `IFileSystemService.createDirectory`

**Use Cases**:
- Creating project structure
- Setting up folder hierarchy
- Preparing directories for file creation

---

### `listDir`

**Purpose**: List contents of a directory

**Parameters**:
```typescript
{
  uri: string;       // Directory URI to list
}
```

**Implementation**: Uses `IFileSystemService.readDirectory`

**Use Cases**:
- Exploring project structure
- Finding files in a directory
- Checking directory contents

---

### `deleteFile`

**Purpose**: Delete a file or empty directory

**Parameters**:
```typescript
{
  uri: string;       // File/directory URI to delete
  recursive?: boolean; // Delete directory recursively
}
```

**Implementation**: Uses `IFileSystemService.delete`

**Use Cases**:
- Removing obsolete files
- Cleaning up generated files
- Deleting test files

---

### `moveFile`

**Purpose**: Move or rename a file

**Parameters**:
```typescript
{
  source: string;    // Source file URI
  target: string;    // Target file URI
  overwrite?: boolean; // Overwrite if exists
}
```

**Implementation**: Uses `IFileSystemService.rename`

**Use Cases**:
- Renaming files
- Moving files between directories
- Organizing project structure

---

## Edit Operations

Tools for modifying file contents with various editing strategies.

### `editFile`

**Purpose**: Edit file contents using various strategies (replace, insert, delete, apply patch)

**Parameters**:
```typescript
{
  uri: string;                    // File URI to edit
  edits: FileEdit[];              // Array of edits to apply
  strategy?: EditStrategy;        // Editing strategy
}

type FileEdit =
  | ReplaceEdit    // Replace text
  | InsertEdit     // Insert text at position
  | DeleteEdit     // Delete text range
  | PatchEdit;     // Apply unified diff
```

**Implementation**: [`src/extension/tools/node/editFile.ts`](../src/extension/tools/node/editFile.ts)

**Edit Strategies**:
- **Replace**: Direct text replacement
- **Insert**: Insert at specific position
- **Delete**: Remove text range
- **Patch**: Apply unified diff/patch

**Use Cases**:
- Refactoring code
- Adding new functionality
- Fixing bugs
- Applying code suggestions

---

### `replaceString`

**Purpose**: Replace all occurrences of a string in a file

**Parameters**:
```typescript
{
  uri: string;           // File URI
  find: string;          // String to find
  replace: string;       // Replacement string
  caseSensitive?: boolean;
}
```

**Implementation**: [`src/extension/tools/node/replaceString.ts`](../src/extension/tools/node/replaceString.ts)

**Use Cases**:
- Renaming variables/functions
- Updating API endpoints
- Changing configuration values
- Bulk text replacements

---

### `multiReplaceString`

**Purpose**: Perform multiple string replacements in a single file

**Parameters**:
```typescript
{
  uri: string;                    // File URI
  replacements: Replacement[];    // Array of replacements
}

type Replacement = {
  find: string;
  replace: string;
  caseSensitive?: boolean;
}
```

**Implementation**: [`src/extension/tools/node/multiReplaceString.ts`](../src/extension/tools/node/multiReplaceString.ts)

**Use Cases**:
- Multiple refactoring operations
- Batch updates
- Migration tasks

---

### `applyPatch`

**Purpose**: Apply a unified diff/patch to a file

**Parameters**:
```typescript
{
  uri: string;           // File URI
  patch: string;         // Unified diff content
}
```

**Implementation**: Uses patch parsing and application logic

**Use Cases**:
- Applying git-style patches
- Code review changes
- Version control operations

---

## Search Tools

Tools for searching through codebase, files, and content.

### `codebase`

**Purpose**: Semantic search across the codebase for relevant code snippets

**Parameters**:
```typescript
{
  query: string;         // Search query
  numResults?: number;   // Number of results (default: 5)
  scope?: SearchScope;   // Search scope/filter
}
```

**Implementation**: [`src/extension/workspaceSemanticSearch/`](../src/extension/workspaceSemanticSearch/)

**Features**:
- Vector-based semantic search
- Code chunking and indexing
- Relevance scoring
- Context-aware results

**Use Cases**:
- Finding code by functionality
- Locating implementation details
- Discovering related code
- Understanding codebase structure

---

### `findTextInFiles`

**Purpose**: Text/regex search across files in the workspace

**Parameters**:
```typescript
{
  query: string;         // Search pattern
  include?: string;      // File pattern filter (e.g., "*.ts")
  exclude?: string;      // Exclude pattern
  regex?: boolean;       // Use regex matching
  caseSensitive?: boolean;
}
```

**Implementation**: [`src/extension/tools/node/findTextInFiles.ts`](../src/extension/tools/node/findTextInFiles.ts)

**Use Cases**:
- Finding function definitions
- Searching for specific patterns
- Locating TODO comments
- Finding API usage

---

### `searchWorkspaceSymbols`

**Purpose**: Search for symbols (classes, functions, variables) in the workspace

**Parameters**:
```typescript
{
  query: string;         // Symbol name
  kind?: SymbolKind;     // Filter by symbol kind
  limit?: number;        // Max results
}
```

**Implementation**: Uses VS Code workspace symbol API

**Use Cases**:
- Finding class definitions
- Locating function implementations
- Discovering exported symbols
- Navigation assistance

---

### `findFiles`

**Purpose**: Find files matching a glob pattern

**Parameters**:
```typescript
{
  pattern: string;       // Glob pattern (e.g., "**/*.test.ts")
  exclude?: string;      // Exclude pattern
  limit?: number;        // Max results
}
```

**Implementation**: Uses VS Code findFiles API

**Use Cases**:
- Finding all test files
- Locating configuration files
- Finding specific file types
- Project structure exploration

---

### `grepSearch`

**Purpose**: Advanced regex search with context

**Parameters**:
```typescript
{
  pattern: string;       // Regex pattern
  include?: string;      // File pattern
  context?: number;      // Lines of context
  caseSensitive?: boolean;
}
```

**Implementation**: [`src/extension/tools/node/grepSearch.ts`](../src/extension/tools/node/grepSearch.ts)

**Use Cases**:
- Complex pattern matching
- Finding code patterns
- Searching with context
- Advanced code analysis

---

## VS Code Integration

Tools for interacting with VS Code features and APIs.

### `vscodeAPI`

**Purpose**: Call VS Code APIs directly

**Parameters**:
```typescript
{
  api: string;           // VS Code API method
  args: any[];           // API arguments
}
```

**Implementation**: Wraps VS Code API calls with safety checks

**Use Cases**:
- Accessing VS Code features
- Manipulating editor state
- Working with VS Code services
- Extending editor functionality

---

### `vscodeCmd`

**Purpose**: Execute VS Code commands

**Parameters**:
```typescript
{
  command: string;       // Command ID (e.g., "workbench.action.files.save")
  args: any[];           // Command arguments
}
```

**Implementation**: Uses `vscode.commands.executeCommand`

**Use Cases**:
- Running built-in commands
- Triggering VS Code actions
- Automating editor tasks
- Navigation commands

---

### `getErrors`

**Purpose**: Get diagnostics and errors in files

**Parameters**:
```typescript
{
  uri?: string;          // Specific file (optional)
  severity?: number;     // Filter by severity
}
```

**Implementation**: Uses VS Code diagnostics API

**Returns**:
```typescript
{
  errors: Diagnostic[];
  warnings: Diagnostic[];
  info: Diagnostic[];
}
```

**Use Cases**:
- Checking for compilation errors
- Finding linting issues
- Validating code changes
- Debugging build problems

---

### `scmChanges`

**Purpose**: Get source control changes (git diff)

**Parameters**:
```typescript
{
  repository?: string;   // Repository URI
  status?: string;       // Filter by status (modified, added, etc.)
}
```

**Implementation**: Uses VS Code SCM API

**Returns**: Changed files with diff information

**Use Cases**:
- Reviewing pending changes
- Understanding git status
- Preparing commits
- Code review preparation

---

## Testing Tools

Tools for running and analyzing tests.

### `runTest`

**Purpose**: Run tests in the workspace

**Parameters**:
```typescript
{
  testId?: string;       // Specific test to run
  all?: boolean;         // Run all tests
  config?: string;       // Test configuration
}
```

**Implementation**: [`src/extension/tools/node/runTest.ts`](../src/extension/tools/node/runTest.ts)

**Returns**: Test results with pass/fail status and output

**Use Cases**:
- Running test suites
- Verifying code changes
- Debugging test failures
- Test-driven development

---

### `testFailure`

**Purpose**: Get detailed information about test failures

**Parameters**:
```typescript
{
  testId?: string;       // Failed test ID
}
```

**Implementation**: Analyzes test output and errors

**Returns**: Failure details, stack traces, error messages

**Use Cases**:
- Debugging failing tests
- Understanding test errors
- Fixing test issues
- Analyzing test output

---

## Task Execution

Tools for running build and run tasks.

### `runTask`

**Purpose**: Execute configured build/run tasks

**Parameters**:
```typescript
{
  taskLabel: string;     // Task label from tasks.json
  args?: string[];       // Task arguments
}
```

**Implementation**: Uses VS Code task API

**Returns**: Task output and exit code

**Use Cases**:
- Running build commands
- Executing scripts
- Running linters
- Starting development servers

---

## Notebook Tools

Tools for working with Jupyter notebooks.

### `editNotebook`

**Purpose**: Edit notebook cells (add, modify, delete)

**Parameters**:
```typescript
{
  uri: string;                    // Notebook URI
  cellEdits: NotebookCellEdit[];  // Cell edits to apply
}

type NotebookCellEdit =
  | InsertCellEdit
  | DeleteCellEdit
  | ModifyCellEdit;
```

**Implementation**: [`src/extension/tools/node/editNotebook.ts`](../src/extension/tools/node/editNotebook.ts)

**Use Cases**:
- Creating notebook cells
- Modifying cell content
- Reorganizing notebooks
- Adding documentation

---

### `newNotebook`

**Purpose**: Create a new Jupyter notebook

**Parameters**:
```typescript
{
  uri: string;           // Notebook file URI
  cells?: Cell[];        // Initial cells
  language?: string;     // Default cell language
}
```

**Implementation**: Creates .ipynb file with proper structure

**Use Cases**:
- Creating analysis notebooks
- Generating documentation
- Building tutorials
- Data exploration

---

### `runNotebookCell`

**Purpose**: Execute a specific notebook cell

**Parameters**:
```typescript
{
  uri: string;           // Notebook URI
  cellId: string;        // Cell ID to run
}
```

**Implementation**: Uses notebook kernel API

**Returns**: Cell execution output

**Use Cases**:
- Running code cells
- Testing notebook code
- Executing data analysis
- Verifying notebook output

---

## GitHub Integration

Tools for working with GitHub repositories.

### `githubRepo`

**Purpose**: Get information about GitHub repository

**Parameters**:
```typescript
{
  repo?: string;         // Repository path (owner/repo)
  action: string;        // Action to perform
  params?: object;       // Action parameters
}
```

**Implementation**: Uses GitHub API integration

**Use Cases**:
- Repository information
- Issue tracking
- Pull request operations
- Repository management

---

### `scmChanges` (GitHub)

**Purpose**: Get Git changes and commit information

**Parameters**:
```typescript
{
  repository?: string;
  includeDiff?: boolean;
}
```

**Implementation**: Git integration

**Use Cases**:
- Reviewing changes
- Preparing commits
- Understanding modifications
- Git workflow support

---

## Specialized Tools

Advanced and specialized tools for specific scenarios.

### `searchSubagent`

**Purpose**: Delegate complex search tasks to a subagent

**Parameters**:
```typescript
{
  query: string;         // Search query
  scope?: string;        // Search scope
  maxDepth?: number;     // Maximum search depth
}
```

**Implementation**: Creates and manages subagent instances

**Use Cases**:
- Complex multi-step searches
- Deep codebase exploration
- Cross-file analysis
- Advanced investigations

---

### `memory`

**Purpose**: Access persistent memory across sessions

**Parameters**:
```typescript
{
  action: 'get' | 'set' | 'delete' | 'list';
  key?: string;
  value?: string;
}
```

**Implementation**: [`src/extension/tools/node/memory.ts`](../src/extension/tools/node/memory.ts)

**Memory Scopes**:
- User memory (`/memories/`)
- Session memory (`/memories/session/`)
- Repository memory (`/memories/repo/`)

**Use Cases**:
- Storing preferences
- Remembering context
- Tracking state
- Cross-session persistence

---

### `manageTodoList`

**Purpose**: Create and manage task/todo lists

**Parameters**:
```typescript
{
  action: 'create' | 'update' | 'complete' | 'list';
  todo?: TodoItem;
}

interface TodoItem {
  id: number;
  title: string;
  status: 'not-started' | 'in-progress' | 'completed';
}
```

**Implementation**: [`src/extension/tools/node/manageTodoList.ts`](../src/extension/tools/node/manageTodoList.ts)

**Use Cases**:
- Task tracking
- Progress management
- Multi-step workflows
- Project planning

---

## Tool Registration

### How Tools Are Registered

Tools are registered using a decorator pattern and centralized registry:

```typescript
// 1. Define tool class with decorator
@CopilotTool({
  name: 'readFile',
  description: 'Read file contents',
  parametersSchema: {
    type: 'object',
    properties: {
      uri: { type: 'string' }
    }
  }
})
class ReadFileTool implements ICopilotTool {
  async invoke(options: any, token: CancellationToken) {
    // Tool implementation
  }
}

// 2. Register in allTools.ts
ToolRegistry.registerTool(ReadFileTool);

// 3. Register with VS Code
vscode.lm.registerTool('readFile', readFileToolProvider);
```

### Tool Registry

**Location**: [`src/extension/tools/common/toolsRegistry.ts`](../src/extension/tools/common/toolsRegistry.ts)

```typescript
export class ToolRegistry {
  static registerTool<T>(toolCtor: ICopilotToolCtor<T>): void;
  static registerModelSpecificTool<T>(toolCtor: ICopilotModelSpecificToolCtor<T>): void;

  static getTool(name: string): ICopilotTool | undefined;
  static getAllTools(): ICopilotTool[];
}
```

### Tool Service

**Location**: [`src/extension/tools/common/toolsService.ts`](../src/extension/tools/common/toolsService.ts)

```typescript
export interface IToolsService {
  readonly tools: ReadonlyArray<vscode.LanguageModelToolInformation>;
  readonly copilotTools: ReadonlyMap<ToolName, ICopilotTool<unknown>>;

  invokeTool(
    name: string,
    options: any,
    token: CancellationToken
  ): Thenable<vscode.LanguageModelToolResult2>;

  getEnabledTools(
    request: IChatRequest,
    endpoint: IChatEndpoint,
    filter?: ToolFilter
  ): vscode.LanguageModelToolInformation[];
}
```

## Tool Execution Flow

```
1. Model Response Contains Tool Call
   ↓
2. Extract Tool Name and Parameters
   ↓
3. Lookup Tool in Registry
   ↓
4. Validate Parameters Against Schema
   ↓
5. Execute Tool.invoke()
   ↓
6. Collect Tool Result
   ↓
7. Format Result for Model
   ↓
8. Add to Conversation History
```

## Tool Security and Safety

### Safety Measures

1. **Parameter Validation**: All tool parameters are validated against JSON schemas
2. **Path Validation**: File operations validate and sanitize file paths
3. **Permission Checks**: Tools respect user permissions and workspace restrictions
4. **Error Handling**: Comprehensive error handling and user-friendly error messages
5. **Cancellation Support**: All tools support CancellationToken for user cancellation

### Sandboxing

- Tools run in extension host process
- File system access is scoped to workspace
- Network requests are monitored
- Resource usage is tracked

## Tool Categories by Model

### General Tools
Available to all models:
- File reading/writing
- Basic search
- Simple edits

### Advanced Tools
Require specific model capabilities:
- Semantic search
- Subagent delegation
- Complex tool combinations

### Platform-Specific Tools
- **Node.js**: Full file system access, process execution
- **Web**: Limited to browser sandbox, VS Code web APIs

## Best Practices for Tool Usage

1. **Read Before Write**: Always read file contents before modifying
2. **Error Handling**: Check for errors after each tool call
3. **Incremental Changes**: Make small, testable changes
4. **Context Awareness**: Use working set to focus on relevant files
5. **Tool Selection**: Choose the most appropriate tool for the task
6. **Parallel Execution**: Use parallel tool calls when independent
7. **Progress Tracking**: Use todo list for multi-step tasks

## Tool Performance Considerations

- **File Reading**: Use range parameters to read only needed portions
- **Search**: Use appropriate filters to limit result sets
- **Edits**: Batch related edits when possible
- **Large Files**: Be cautious with very large files
- **Concurrent Calls**: Limit parallel tool calls to avoid overload

## Extending the Tool System

To add a new tool:

1. Create tool class in `src/extension/tools/node/` or appropriate platform folder
2. Add `@CopilotTool` decorator with metadata
3. Implement `invoke()` method
4. Register with `ToolRegistry.registerTool()`
5. Add to `allTools.ts` registration list
6. Update this documentation

See [`src/extension/tools/node/readFile.ts`](../src/extension/tools/node/readFile.ts) for a simple tool example.
