# Quick Reference Guide

Quick reference for the VS Code Copilot Chat agent system.

## System Overview

The GitHub Copilot Chat extension provides AI-powered coding assistance through a sophisticated agent system that combines:

- **Multiple chat participants** for different use cases
- **Intent-based routing** for request classification
- **Tool calling loop** for iterative operations
- **Structured prompts** for context-rich AI interactions
- **Comprehensive tool registry** with 30+ tools

## Architecture at a Glance

```
User Input → Chat Participant → Request Handler → Intent Detection
                                                    ↓
                                              Tool Calling Loop
                                                    ↓
                                            Prompt Construction
                                                    ↓
                                            Language Model API
                                                    ↓
                                            Tool Execution (if needed)
                                                    ↓
                                            Response to User
```

## Key Components

### 1. Chat Participants

| ID | Purpose | Location |
|----|---------|----------|
| `github.copilot.chat` | Default assistant | `chatParticipants.ts` |
| `github.copilot.edits` | Full agent mode | `chatParticipants.ts` |
| `github.copilot.vscode` | VS Code operations | `chatParticipants.ts` |
| `github.copilot.terminal` | Terminal operations | `chatParticipants.ts` |

### 2. Intents

| Intent | Description | Location |
|--------|-------------|----------|
| `explain` | Explain code | `intentService.ts` |
| `fix` | Fix issues | `editCodeIntent.ts` |
| `tests` | Generate tests | `agentIntent.ts` |
| `edit` | Edit code | `editCodeIntent.ts` |
| `agent` | Full agent mode | `agentIntent.ts` |

### 3. Tools (by count)

- **File Operations**: 6 tools
- **Edit Operations**: 4 tools
- **Search**: 5 tools
- **VS Code Integration**: 4 tools
- **Testing**: 2 tools
- **Notebook**: 3 tools
- **Specialized**: 3 tools

**Total**: 30+ tools

### 4. Prompts

- **System Instructions**: Model-specific behavior
- **Conversation History**: Previous turns
- **Context**: Files, code, workspace info
- **Tool Descriptions**: Available tools
- **User Query**: Current request

## File Locations

### Orchestration
```
src/extension/
├── conversation/
│   └── vscode-node/chatParticipants.ts
├── prompt/
│   └── node/chatParticipantRequestHandler.ts
├── intents/
│   └── node/
│       ├── intentService.ts
│       ├── agentIntent.ts
│       └── toolCallingLoop.ts
└── extension/
    └── vscode/
        ├── extension.ts
        └── services.ts
```

### Prompts
```
src/extension/
├── prompts/
│   └── node/agent/
│       ├── promptRegistry.ts
│       ├── allAgentPrompts.ts
│       └── openai/ | anthropicPrompts/ | geminiPrompts/
└── prompt/
    └── common/
        └── intents.ts
```

### Tools
```
src/extension/
├── tools/
│   ├── common/
│   │   ├── toolsRegistry.ts
│   │   └── toolsService.ts
│   ├── node/
│   │   ├── allTools.ts
│   │   ├── readFile.ts
│   │   ├── editFile.ts
│   │   └── ... (30+ tool files)
│   └── vscode-node/
│       └── tools.ts
```

## Request Flow (Simplified)

```typescript
// 1. User submits request
const userQuery = "Explain this code";

// 2. Intent is detected
const intent = intentService.detectIntent(userQuery);

// 3. Intent is invoked
const invocation = await intent.invoke(request);

// 4. Tool calling loop starts
const result = await toolCallingLoop.run(stream, token);

// 5. Prompt is built and sent to model
const prompt = await promptBuilder.build(invocation);
const response = await model.sendRequest(prompt);

// 6. Tools are executed if needed
for (const toolCall of response.toolCalls) {
  const result = await toolsService.invokeTool(toolCall);
  // Add result to conversation
}

// 7. Response is streamed to user
stream.write(response.content);
```

## Tool Calling Loop (Simplified)

```typescript
async run(stream, token) {
  let iteration = 0;

  do {
    // Build prompt with current context
    const prompt = await buildPrompt(context);

    // Send to model
    const response = await model.sendRequest(prompt);

    // Extract tool calls
    const toolCalls = response.toolCalls;

    if (toolCalls.length === 0) {
      // No more tools - done
      break;
    }

    // Execute tools
    for (const call of toolCalls) {
      const result = await invokeTool(call);
      addResultToHistory(call, result);
    }

    iteration++;
  } while (iteration < 15); // Max iterations

  return { completed, rounds };
}
```

## Prompt Structure (Simplified)

```
System Message:
  - Copilot identity
  - Capabilities
  - Safety rules
  - Tool usage guidelines

Conversation History:
  - Previous user messages
  - Previous assistant responses
  - Tool call rounds

Context:
  - File contents
  - Code selections
  - Workspace info

Tool Descriptions:
  - Available tools
  - Tool parameters
  - Tool usage examples

User Query:
  - Current request
  - Variables
  - Working set
```

## Common Patterns

### Reading a File
```typescript
const result = await toolsService.invokeTool('readFile', {
  uri: 'file:///path/to/file.ts'
});
```

### Editing a File
```typescript
const result = await toolsService.invokeTool('editFile', {
  uri: 'file:///path/to/file.ts',
  edits: [{
    type: 'replace',
    range: { start: 10, end: 20 },
    text: 'new code'
  }]
});
```

### Searching Codebase
```typescript
const result = await toolsService.invokeTool('codebase', {
  query: 'authentication logic',
  numResults: 5
});
```

### Running Tests
```typescript
const result = await toolsService.invokeTool('runTest', {
  all: true
});
```

## Service Dependencies

```
ChatParticipantRequestHandler
  ├── IIntentService
  ├── IToolsService
  ├── IEndpointProvider
  ├── IConversationStore
  └── IConfigurationService

ToolCallingLoop
  ├── IToolsService
  ├── IPromptBuilder
  ├── IEndpointProvider
  └── ILogService

IntentService
  ├── IIntentDetector
  └── IConfigurationService
```

## Configuration Options

```json
{
  "github.copilot.chat.intentDetection": {
    "autoDetect": true,
    "preferredIntents": ["agent", "edit"]
  },
  "github.copilot.chat.toolCalling": {
    "maxIterations": 15,
    "parallelToolCalls": true
  },
  "github.copilot.chat.context": {
    "maxFiles": 10,
    "maxTokens": 128000
  }
}
```

## Debugging Tips

### Check Logs
```bash
# View extension logs
tail -f ~/.vscode-insiders/logs/*/exthost.log
```

### Enable Debug Logging
```json
{
  "github.copilot.chat.logLevel": "debug"
}
```

### Inspect Tool Calls
```typescript
// In toolCallingLoop.ts
console.log('Tool call:', toolCall);
```

### View Prompt Content
```typescript
// In promptBuilder.ts
console.log('Prompt:', JSON.stringify(prompt, null, 2));
```

## Performance Tips

### Reduce Token Usage
- Use file ranges when reading files
- Limit search results
- Summarize long conversations
- Use working set effectively

### Speed Up Responses
- Enable parallel tool calls
- Cache prompt components
- Use appropriate model
- Limit context size

### Optimize Tool Usage
- Batch related operations
- Use appropriate tools
- Avoid redundant calls
- Handle errors gracefully

## Extension Points

### Add New Intent
1. Create intent class in `src/extension/intents/node/`
2. Implement `IIntent` interface
3. Register in `intentService.ts`
4. Add to `Intent` enum

### Add New Tool
1. Create tool class in `src/extension/tools/node/`
2. Add `@CopilotTool` decorator
3. Implement `invoke()` method
4. Register in `allTools.ts`

### Add New Prompt
1. Create prompt class in `src/extension/prompts/node/agent/`
2. Extend `Prompt` base class
3. Implement `render()` method
4. Register in `promptRegistry.ts`

## Testing

### Unit Tests
```bash
npm run test:unit
```

### Extension Tests
```bash
npm run test:extension
```

### Simulation Tests
```bash
npm run simulate
```

## Common Issues

### Tool Not Found
- Check tool registration in `allTools.ts`
- Verify tool name matches
- Check model capabilities

### Prompt Too Long
- Reduce context size
- Summarize history
- Use file ranges

### Slow Responses
- Check model endpoint
- Reduce token count
- Enable caching

### Errors in Tools
- Check file permissions
- Validate parameters
- Handle exceptions

## Resources

### Documentation
- [ARCHITECTURE.md](./ARCHITECTURE.md) - Full architecture
- [FLOW_DIAGRAMS.md](./FLOW_DIAGRAMS.md) - Visual diagrams
- [TOOLS_REFERENCE.md](./TOOLS_REFERENCE.md) - Tool details
- [PROMPTS_SYSTEM.md](./PROMPTS_SYSTEM.md) - Prompts details

### Source Code
- [`src/extension/conversation/`](../src/extension/conversation/) - Chat participants
- [`src/extension/intents/`](../src/extension/intents/) - Intent system
- [`src/extension/tools/`](../src/extension/tools/) - Tools system
- [`src/extension/prompts/`](../src/extension/prompts/) - Prompts system

### External
- `@vscode/prompt-tsx` - Prompt building library
- VS Code Extension API
- Language Model API

## Summary

This quick reference provides a condensed overview of the Copilot Chat agent system. For detailed information, refer to the full documentation files:

- **ARCHITECTURE.md**: Complete system architecture
- **FLOW_DIAGRAMS.md**: Visual flow diagrams
- **TOOLS_REFERENCE.md**: All tools documentation
- **PROMPTS_SYSTEM.md**: Prompts system details

Use this guide for quick lookups and common patterns.
