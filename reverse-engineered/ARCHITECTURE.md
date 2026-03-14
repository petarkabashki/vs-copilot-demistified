# VS Code Copilot Chat Agent Architecture

## Overview

This document provides a comprehensive reverse-engineered understanding of the GitHub Copilot Chat extension's agent orchestration system, including how prompts, tools, and conversation flow work together.

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Agent Orchestration](#agent-orchestration)
3. [Intent System](#intent-system)
4. [Tool Calling Loop](#tool-calling-loop)
5. [Prompts System](#prompts-system)
6. [Tools System](#tools-system)
7. [Extension Activation](#extension-activation)
8. [Conversation Data Model](#conversation-data-model)
9. [Request Flow](#request-flow)
10. [Key Files Reference](#key-files-reference)

---

## Architecture Overview

The VS Code Copilot Chat extension is built on a **modular, service-oriented architecture** that separates concerns into distinct layers:

### Core Layers

1. **Presentation Layer**: Chat participants, inline chat, UI components
2. **Orchestration Layer**: Intent detection, request handling, tool calling
3. **Service Layer**: Dependency-injected services for tools, prompts, configuration
4. **Platform Layer**: VS Code API abstractions, cross-platform services

### Design Principles

- **Service-Oriented**: Heavy use of dependency injection via `IInstantiationService`
- **Contribution-Based**: Modular system where features register themselves
- **Event-Driven**: Extensive use of VS Code's event system and disposables
- **Layered Architecture**: Clear separation between platform services and extension features

---

## Agent Orchestration

### Chat Participants

Chat participants are the entry points for different agent modes. They are registered in:

**Main File**: [`src/extension/conversation/vscode-node/chatParticipants.ts`](../src/extension/conversation/vscode-node/chatParticipants.ts)

```typescript
class ChatAgents {
  register(): void {
    this.registerDefaultAgent();        // Main conversational AI (github.copilot.chat)
    this.registerEditingAgent();        // Edit-focused conversations
    this.registerEditsAgent();          // Agent mode with full tool access
    this.registerVSCodeAgent();         // VS Code-specific operations
    this.registerTerminalAgent();       // Terminal operations
    this.registerNotebookEditorDefaultAgent(); // Jupyter notebooks
  }
}
```

### Available Chat Participants

| Participant ID | Purpose | Tools Access |
|---------------|---------|--------------|
| `github.copilot.chat` | Default conversational assistant | Limited |
| `github.copilot.editingSession` | Edit-focused conversations | File editing |
| `github.copilot.edits` | Full agent mode | All tools |
| `github.copilot.vscode` | VS Code API operations | VS Code commands |
| `github.copilot.terminal` | Terminal operations | Terminal commands |

### Request Processing Flow

1. **User Input**: User submits chat request via chat panel or inline chat
2. **VS Code Handler**: VS Code invokes the appropriate `getChatParticipantHandler`
3. **Request Handler**: `ChatParticipantRequestHandler` processes the request
4. **Intent Detection**: `IntentDetector` classifies the user's intent
5. **Intent Invocation**: Selected intent is invoked with context
6. **Tool Loop**: `ToolCallingLoop` executes iterative tool calls if needed
7. **Response Streaming**: AI response is streamed back to the user

---

## Intent System

### What is an Intent?

An intent represents a specific type of user request that requires different handling, context, and tools. The intent system classifies user queries and routes them to appropriate handlers.

### Intent Definition

**Location**: [`src/extension/common/constants.ts`](../src/extension/common/constants.ts)

```typescript
export const enum Intent {
  Explain = 'explain',           // Explain code
  Review = 'review',             // Code review
  Tests = 'tests',               // Generate tests
  Fix = 'fix',                   // Fix issues
  New = 'new',                   // Create new code
  InlineChat = 'inlineChat',     // Inline editing
  Search = 'search',             // Workspace search
  Terminal = 'terminal',         // Terminal operations
  VSCode = 'vscode',             // VS Code API
  Edit = 'edit',                 // Code editing
  Agent = 'editAgent',           // Full agent mode
  AskAgent = 'askAgent',         // Agent Q&A
}
```

### Intent Service

**Location**: [`src/extension/intents/node/intentService.ts`](../src/extension/intents/node/intentService.ts)

```typescript
export class IntentService implements IIntentService {
  // Get all available intents for a location
  getIntents(location: ChatLocation): IIntent[];

  // Get specific intent by ID
  getIntent(id: string, location: ChatLocation): IIntent | undefined;
}
```

### Key Intent Implementations

Located in [`src/extension/intents/node/`](../src/extension/intents/node/):

- **[`agentIntent.ts`](../src/extension/intents/node/agentIntent.ts)**: Full agent mode with complete tool access
- **[`editCodeIntent.ts`](../src/extension/intents/node/editCodeIntent.ts)**: Code editing operations
- **[`vscodeIntent.ts`](../src/extension/intents/node/vscodeIntent.ts)**: VS Code API operations
- **[`terminalIntent.ts`](../src/extension/intents/node/terminalIntent.ts)**: Terminal operations
- **[`searchIntent.ts`](../src/extension/intents/node/searchIntent.ts)**: Workspace search

### Intent Invocation

Each intent implements the `IIntentInvocation` interface:

```typescript
interface IIntentInvocation {
  intent: Intent;
  location: ChatLocation;
  request: IChatRequest;

  // Build the prompt context for this intent
  buildPromptContext(): Promise<IBuildPromptContext>;

  // Get the prompt template for this intent
  getPrompt(): IPromptTemplate;

  // Get tools available for this intent
  getTools(): vscode.LanguageModelToolInformation[];
}
```

---

## Tool Calling Loop

### Overview

The tool calling loop is the core orchestration mechanism that enables agents to iteratively use tools to accomplish tasks. It manages the back-and-forth between the AI model and tool execution.

**Location**: [`src/extension/intents/node/toolCallingLoop.ts`](../src/extension/intents/node/toolCallingLoop.ts)

### How It Works

```typescript
export class ToolCallingLoop {
  async run(stream: ChatResponseStream, token: CancellationToken): Promise<IToolCallLoopResult> {
    let iterationCount = 0;

    do {
      // 1. Build prompt with current context
      const promptContext = await this.buildPromptContext();

      // 2. Send to language model
      const modelResponse = await this.sendToModel(promptContext);

      // 3. Process tool calls from response
      const toolCalls = this.extractToolCalls(modelResponse);

      if (toolCalls.length === 0) {
        // No more tool calls - completion
        break;
      }

      // 4. Execute tools and collect results
      const toolResults = await this.executeTools(toolCalls);

      // 5. Add results to conversation history
      this.addToolResultsToHistory(toolCalls, toolResults);

      iterationCount++;
    } while (iterationCount < this.maxIterations);

    return { completed, toolCallRounds };
  }
}
```

### Key Features

- **Iteration Limits**: Default 15 iterations to prevent infinite loops
- **Hook System**: Hooks for session start/stop and subagent start/stop
- **Background Summarization**: Summarizes long conversations to save tokens
- **Tool Call Tracking**: Each round tracked with metadata
- **Parallel Tool Calls**: Support for executing multiple tools in parallel

### Tool Call Round Structure

```typescript
interface IToolCallRound {
  id: string;
  summary?: string;              // AI-generated summary of this round
  response: string;              // Model response text
  toolCalls: IToolCall[];        // Tools called in this round
  thinking?: ThinkingData;       // Model's thinking process
  hookContext?: string;          // Hook execution context
  phase?: string;                // Phase of execution
}
```

---

## Prompts System

### Prompt Architecture

The prompts system uses the `@vscode/prompt-tsx` library to construct structured prompts with JSX-like syntax.

**Main Locations**:
- [`src/extension/prompts/`](../src/extension/prompts/) - Model-specific prompts
- [`src/extension/prompt/`](../src/extension/prompt/) - Common prompt utilities

### Prompt Registry

**Location**: [`src/extension/prompts/node/agent/promptRegistry.ts`](../src/extension/prompts/node/agent/promptRegistry.ts)

```typescript
export const PromptRegistry = new class {
  // Register a prompt template
  registerPrompt(prompt: IAgentPromptCtor): void;

  // Resolve all customizations for an endpoint
  async resolveAllCustomizations(
    instantiationService: IInstantiationService,
    endpoint: IChatEndpoint
  ): Promise<AgentPromptCustomizations>;
};
```

### Prompt Components

A complete prompt consists of several components:

1. **System Prompt**: Model-specific instructions and behavior guidelines
2. **Reminder Instructions**: Copilot identity and capabilities
3. **Tool References Hint**: Description of available tools
4. **Copilot Identity Rules**: Behavioral guidelines
5. **Safety Rules**: Content filtering and safety guidelines
6. **Conversation History**: Previous turns in the conversation
7. **Context**: File contents, code snippets, workspace information
8. **User Query**: Current user request

### Prompt Building Flow

```typescript
// 1. Intent creates prompt context
const promptContext: IBuildPromptContext = {
  query: userQuery,
  history: conversationHistory,
  chatVariables: variables,        // File references, selections, etc.
  workingSet: files,               // Files to focus on
  toolReferences: tools,           // Available tools
};

// 2. Prompt is rendered using @vscode/prompt-tsx
const renderedPrompt = await promptTemplate.render(promptContext);

// 3. Context is added via prompt elements
// - File contents are read and inserted
// - Code snippets are extracted
// - Workspace information is gathered

// 4. Final prompt is sent to language model
const response = await languageModel.sendRequest(renderedPrompt);
```

### Model-Specific Prompts

Different AI models may require different prompt structures:

- **OpenAI Prompts**: [`src/extension/prompts/node/agent/openai/`](../src/extension/prompts/node/agent/openai/)
- **Anthropic Prompts**: [`src/extension/prompts/node/agent/anthropicPrompts/`](../src/extension/prompts/node/agent/anthropicPrompts/)
- **Other Models**: Custom prompt templates for each provider

---

## Tools System

### Tool Registry

**Location**: [`src/extension/tools/common/toolsRegistry.ts`](../src/extension/tools/common/toolsRegistry.ts)

```typescript
export class ToolRegistry {
  // Register a general tool
  static registerTool<T>(toolCtor: ICopilotToolCtor<T>): void;

  // Register a model-specific tool
  static registerModelSpecificTool<T>(toolCtor: ICopilotModelSpecificToolCtor<T>): void;
}
```

### Tools Service

**Location**: [`src/extension/tools/common/toolsService.ts`](../src/extension/tools/common/toolsService.ts)

```typescript
export interface IToolsService {
  // Get all registered tools
  readonly tools: ReadonlyArray<vscode.LanguageModelToolInformation>;

  // Get Copilot-specific tools
  readonly copilotTools: ReadonlyMap<ToolName, ICopilotTool<unknown>>;

  // Invoke a specific tool
  invokeTool(
    name: string,
    options: any,
    token: CancellationToken
  ): Thenable<vscode.LanguageModelToolResult2>;

  // Get tools enabled for current context
  getEnabledTools(
    request: IChatRequest,
    endpoint: IChatEndpoint,
    filter?: ToolFilter
  ): vscode.LanguageModelToolInformation[];
}
```

### Available Tools

Tools are organized by category in [`src/extension/tools/node/allTools.ts`](../src/extension/tools/node/allTools.ts):

#### File Operations
- `readFile` - Read file contents
- `createFile` - Create new files
- `createDirectory` - Create directories
- `listDir` - List directory contents
- `deleteFile` - Delete files
- `moveFile` - Move/rename files

#### Edit Operations
- `editFile` - Edit file contents
- `replaceString` - Replace strings in files
- `multiReplaceString` - Multiple string replacements
- `applyPatch` - Apply patch/diff to files

#### Search
- `codebase` - Semantic codebase search
- `findTextInFiles` - Text search across files
- `searchWorkspaceSymbols` - Symbol search
- `findFiles` - File pattern search
- `grepSearch` - Regex search

#### VS Code Integration
- `vscodeAPI` - VS Code API calls
- `vscodeCmd` - Execute VS Code commands
- `getErrors` - Get diagnostics/errors
- `scmChanges` - Get SCM changes

#### Testing
- `runTest` - Run tests
- `testFailure` - Get test failure info

#### Tasks
- `runTask` - Run build/run tasks

#### Notebook
- `editNotebook` - Edit notebook cells
- `newNotebook` - Create new notebook
- `runNotebookCell` - Execute notebook cells

#### GitHub
- `githubRepo` - GitHub repository info
- `scmChanges` - Git changes

#### Specialized
- `searchSubagent` - Delegate to subagent
- `memory` - Persistent memory access
- `manageTodoList` - Task management

### Tool Registration Flow

```typescript
// 1. Tool class is defined with metadata
@CopilotTool({
  name: 'readFile',
  description: 'Read file contents',
  parametersSchema: { ... }
})
class ReadFileTool implements ICopilotTool {
  async invoke(options: any, token: CancellationToken) {
    // Tool implementation
  }
}

// 2. Tool is registered in allTools.ts
ToolRegistry.registerTool(ReadFileTool);

// 3. ToolsContribution registers with VS Code
export class ToolsContribution {
  constructor() {
    vscode.lm.registerTool('readFile', readFileToolProvider);
  }
}

// 4. Tools are enabled/disabled based on:
//    - Model capabilities
//    - User configuration
//    - Context (web vs. Node.js)
```

---

## Extension Activation

### Main Entry Point

**Location**: [`src/extension/extension/vscode/extension.ts`](../src/extension/extension/vscode/extension.ts)

```typescript
export async function baseActivate(configuration: IExtensionActivationConfiguration) {
  // 1. Create instantiation service (dependency injection container)
  const instantiationService = createInstantiationService(configuration);

  // 2. Wait for activation blockers to resolve
  await instantiationService.invokeFunction(async accessor => {
    const contributions = instantiationService.createInstance(ContributionCollection);
    await contributions.waitForActivationBlockers();
  });

  // 3. Register chat participants
  const chatAgents = instantiationService.createInstance(ChatAgents);
  chatAgents.register();

  // 4. Register tools
  const toolsContribution = instantiationService.createInstance(ToolsContribution);

  // 5. Register other contributions
  //    - Authentication
  //    - Configuration
  //    - Commands
  //    - Views
}
```

### Service Registration

**Location**: [`src/extension/extension/vscode/services.ts`](../src/extension/extension/vscode/services.ts)

Key services registered during activation:

| Service | Purpose |
|---------|---------|
| `IInteractionService` | Chat interaction management |
| `IChatQuotaService` | Quota and usage tracking |
| `IConfigurationService` | Settings management |
| `ILogService` | Logging infrastructure |
| `IToolsService` | Tool management |
| `IIntentService` | Intent detection and routing |
| `IEndpointProvider` | AI endpoint selection |
| `IConversationStore` | Conversation persistence |
| `IFileSystemService` | File system abstraction |
| `ISearchService` | Workspace search |

### Contribution System

**Location**: [`src/extension/extension/vscode-node/contributions.ts`](../src/extension/extension/vscode-node/contributions.ts)

Contributions are modular features that register themselves:

```typescript
class ContributionCollection {
  // Chat participants
  readonly conversationFeature = this.add(new ConversationFeature());

  // Tools registration
  readonly toolsContribution = this.add(new ToolsContribution());

  // Authentication handling
  readonly authenticationContrib = this.add(new AuthenticationContrib());

  // Session management
  readonly chatSessionsContrib = this.add(new ChatSessionsContrib());

  // Commands, views, menus, etc.
}
```

---

## Conversation Data Model

### Core Classes

**Location**: [`src/extension/prompt/common/conversation.ts`](../src/extension/prompt/common/conversation.ts)

#### Conversation

```typescript
export class Conversation {
  readonly sessionId: string;
  private _turns: Turn[] = [];

  // Get all turns in the conversation
  get turns(): readonly Turn[];

  // Get the most recent turn
  getLatestTurn(): Turn;

  // Add a new turn to the conversation
  addTurn(turn: Turn): void;

  // Serialize conversation for storage
  toJSON(): ConversationJSON;
}
```

#### Turn

```typescript
export class Turn {
  readonly id: string;
  readonly request: TurnMessage;           // User message
  readonly promptVariables: ChatVariablesCollection;
  readonly toolReferences: readonly InternalToolReference[];

  // Get response message (if any)
  get responseMessage(): TurnMessage | undefined;

  // Get turn status
  get responseStatus(): TurnStatus;

  // Get all tool call rounds
  get rounds(): readonly IToolCallRound[];

  // Add response to this turn
  addResponse(message: TurnMessage): void;

  // Add tool call round
  addRound(round: IToolCallRound): void;
}
```

#### Turn Message Types

```typescript
type TurnMessage =
  | UserTurnMessage      // User request
  | AssistantTurnMessage // AI response
  | SystemTurnMessage;   // System messages
```

#### Tool Call Round

```typescript
export interface IToolCallRound {
  id: string;
  summary?: string;              // AI-generated summary
  response: string;              // Model response text
  toolCalls: IToolCall[];        // Tools called
  thinking?: ThinkingData;       // Model thinking
  hookContext?: string;          // Hook context
  phase?: string;                // Execution phase
}
```

### Conversation Storage

Conversations are persisted via `IConversationStore`:

```typescript
export interface IConversationStore {
  // Get conversation by ID
  getConversation(sessionId: string): Promise<Conversation | undefined>;

  // Save conversation
  saveConversation(conversation: Conversation): Promise<void>;

  // Delete conversation
  deleteConversation(sessionId: string): Promise<void>;

  // List all conversations
  getAllConversations(): Promise<Conversation[]>;
}
```

---

## Request Flow

### Complete Request Flow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                     User Input                               │
│         (Chat Panel / Inline Chat / Command)                 │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│              VS Code Chat Handler                            │
│         (getChatParticipantHandler)                          │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│           ChatParticipantRequestHandler                      │
│         (src/extension/prompt/node/)                         │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│              IntentDetector                                  │
│         (Classify user request)                              │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│              IntentService                                   │
│         (Get intent by ID)                                   │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│              Intent.invoke()                                 │
│         (Create IIntentInvocation)                           │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│        DefaultIntentRequestHandler.getResult()               │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│           ┌─────────────────────────────────────┐            │
│           │   ToolCallingLoop.run()             │            │
│           │                                     │            │
│           │  ┌──────────────────────────────┐   │            │
│           │  │ 1. BuildPromptContext        │   │            │
│           │  │    - Query + History         │   │            │
│           │  │    - Chat Variables          │   │            │
│           │  │    - Working Set             │   │            │
│           │  │    - Tool References         │   │            │
│           │  └──────────────────────────────┘   │            │
│           │              ↓                      │            │
│           │  ┌──────────────────────────────┐   │            │
│           │  │ 2. Render Prompt             │   │            │
│           │  │    - System Prompt           │   │            │
│           │  │    - Conversation History    │   │            │
│           │  │    - Context (files, code)   │   │            │
│           │  │    - Tool Descriptions       │   │            │
│           │  └──────────────────────────────┘   │            │
│           │              ↓                      │            │
│           │  ┌──────────────────────────────┐   │            │
│           │  │ 3. Send to Language Model    │   │            │
│           │  │    - Endpoint selection      │   │            │
│           │  │    - Stream response         │   │            │
│           │  └──────────────────────────────┘   │            │
│           │              ↓                      │            │
│           │  ┌──────────────────────────────┐   │            │
│           │  │ 4. Process Response          │   │            │
│           │  │    - Extract tool calls      │   │            │
│           │  │    - Stream text parts       │   │            │
│           │  └──────────────────────────────┘   │            │
│           │              ↓                      │            │
│           │  ┌──────────────────────────────┐   │            │
│           │  │ 5. Execute Tools             │   │            │
│           │  │    - ToolsService.invokeTool()│  │            │
│           │  │    - Collect results         │   │            │
│           │  └──────────────────────────────┘   │            │
│           │              ↓                      │            │
│           │  ┌──────────────────────────────┐   │            │
│           │  │ 6. Check Completion          │   │            │
│           │  │    - No more tool calls?     │   │            │
│           │  │    - Limit reached?          │   │            │
│           │  │    - User cancelled?         │   │            │
│           │  └──────────────────────────────┘   │            │
│           │              ↓                      │            │
│           │         (loop if needed)            │            │
│           └─────────────────────────────────────┘            │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│           Conversation Store                                 │
│         (Persist state)                                      │
└────────────────────┬────────────────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────────────────┐
│           ChatResult returned to VS Code                     │
│         (Displayed to user)                                  │
└─────────────────────────────────────────────────────────────┘
```

### Step-by-Step Flow

1. **User Input**: User types a request in chat panel or inline chat
2. **VS Code Routing**: VS Code routes to appropriate chat participant handler
3. **Request Handling**: `ChatParticipantRequestHandler` receives the request
4. **Intent Detection**: `IntentDetector` analyzes query to determine intent
5. **Intent Resolution**: `IntentService` returns the appropriate intent handler
6. **Intent Invocation**: Intent's `invoke()` method creates invocation object
7. **Prompt Building**:
   - Collect query, history, variables, working set
   - Resolve tool references
   - Build prompt context
8. **Prompt Rendering**:
   - Load model-specific prompt template
   - Add system instructions
   - Add conversation history
   - Add context (files, code, workspace info)
   - Add tool descriptions
9. **Model Request**:
   - Select appropriate endpoint (model provider)
   - Send prompt to language model
   - Stream response back
10. **Response Processing**:
    - Parse response for tool calls
    - Stream text parts to UI
    - Extract tool call parameters
11. **Tool Execution**:
    - For each tool call, invoke `ToolsService.invokeTool()`
    - Collect tool results
    - Add results to conversation history
12. **Loop or Complete**:
    - If more tool calls needed, repeat from step 7
    - If complete, finalize response
13. **Persistence**: Save conversation to store
14. **Display**: Show final result to user

---

## Key Files Reference

### Orchestration
- [`src/extension/conversation/vscode-node/chatParticipants.ts`](../src/extension/conversation/vscode-node/chatParticipants.ts) - Chat participant registration
- [`src/extension/prompt/node/chatParticipantRequestHandler.ts`](../src/extension/prompt/node/chatParticipantRequestHandler.ts) - Main request handler
- [`src/extension/intents/node/toolCallingLoop.ts`](../src/extension/intents/node/toolCallingLoop.ts) - Tool calling orchestration

### Intents
- [`src/extension/common/constants.ts`](../src/extension/common/constants.ts) - Intent enum definition
- [`src/extension/intents/node/intentService.ts`](../src/extension/intents/node/intentService.ts) - Intent service
- [`src/extension/intents/node/agentIntent.ts`](../src/extension/intents/node/agentIntent.ts) - Full agent mode
- [`src/extension/intents/node/editCodeIntent.ts`](../src/extension/intents/node/editCodeIntent.ts) - Code editing

### Prompts
- [`src/extension/prompts/node/agent/promptRegistry.ts`](../src/extension/prompts/node/agent/promptRegistry.ts) - Prompt registry
- [`src/extension/prompts/node/agent/allAgentPrompts.ts`](../src/extension/prompts/node/agent/allAgentPrompts.ts) - All prompt registrations
- [`src/extension/prompt/common/intents.ts`](../src/extension/prompt/common/intents.ts) - Prompt interfaces

### Tools
- [`src/extension/tools/common/toolsRegistry.ts`](../src/extension/tools/common/toolsRegistry.ts) - Tool registry
- [`src/extension/tools/common/toolsService.ts`](../src/extension/tools/common/toolsService.ts) - Tools service
- [`src/extension/tools/node/allTools.ts`](../src/extension/tools/node/allTools.ts) - All tool registrations
- [`src/extension/tools/vscode-node/tools.ts`](../src/extension/tools/vscode-node/tools.ts) - VS Code tool contribution

### Extension
- [`src/extension/extension/vscode/extension.ts`](../src/extension/extension/vscode/extension.ts) - Main entry point
- [`src/extension/extension/vscode/services.ts`](../src/extension/extension/vscode/services.ts) - Service registration
- [`src/extension/extension/vscode-node/contributions.ts`](../src/extension/extension/vscode-node/contributions.ts) - Contributions

### Data Model
- [`src/extension/prompt/common/conversation.ts`](../src/extension/prompt/common/conversation.ts) - Conversation data model
- [`src/extension/prompt/common/intents.ts`](../src/extension/prompt/common/intents.ts) - Intent interfaces

---

## Summary

The VS Code Copilot Chat extension implements a sophisticated agent orchestration system with:

1. **Multiple Chat Participants** for different use cases
2. **Intent-based routing** to classify and handle different request types
3. **Iterative tool calling** for complex multi-step tasks
4. **Structured prompt construction** with model-specific templates
5. **Comprehensive tool registry** with 30+ tools for file, search, and VS Code operations
6. **Service-oriented architecture** with dependency injection
7. **Conversation persistence** for session management
8. **Event-driven design** for responsive UI updates

This architecture enables the extension to handle everything from simple code explanations to complex multi-step development tasks with full autonomy.
