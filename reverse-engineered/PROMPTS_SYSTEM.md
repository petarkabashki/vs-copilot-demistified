# Prompts System Documentation

Complete documentation of the prompts system used by the Copilot Chat agent.

## Overview

The prompts system is responsible for constructing structured, context-rich prompts that are sent to language models. It uses the `@vscode/prompt-tsx` library to build prompts with a JSX-like syntax, enabling modular and reusable prompt components.

**Main Locations**:
- [`src/extension/prompts/`](../src/extension/prompts/) - Model-specific prompt templates
- [`src/extension/prompt/`](../src/extension/prompt/) - Common prompt utilities and interfaces

## Architecture

### Prompt Components

A complete prompt consists of several layered components:

```
┌─────────────────────────────────────┐
│         User Query                   │
├─────────────────────────────────────┤
│         Context                      │
│   - File Contents                    │
│   - Code Snippets                    │
│   - Workspace Info                   │
├─────────────────────────────────────┤
│         Conversation History         │
│   - Previous Turns                   │
│   - Tool Call Rounds                 │
├─────────────────────────────────────┤
│         Tool Descriptions            │
│   - Available Tools                  │
│   - Tool Parameters                  │
├─────────────────────────────────────┤
│         System Instructions          │
│   - Model-Specific Rules             │
│   - Copilot Identity                 │
│   - Safety Guidelines                │
└─────────────────────────────────────┘
```

### Key Concepts

1. **Prompt Template**: JSX-like component that defines prompt structure
2. **Prompt Context**: Data passed to template (query, history, variables, etc.)
3. **Prompt Customizations**: Model-specific or user-specific modifications
4. **Prompt Elements**: Reusable components (files, code blocks, etc.)

## Prompt Registry

**Location**: [`src/extension/prompts/node/agent/promptRegistry.ts`](../src/extension/prompts/node/agent/promptRegistry.ts)

The `PromptRegistry` is a singleton that manages all registered prompt templates:

```typescript
export const PromptRegistry = new class {
  /**
   * Register a prompt template
   */
  registerPrompt(prompt: IAgentPromptCtor): void;

  /**
   * Register a model-specific prompt template
   */
  registerModelSpecificPrompt(
    modelId: string,
    prompt: IAgentPromptCtor
  ): void;

  /**
   * Resolve all customizations for an endpoint
   */
  async resolveAllCustomizations(
    instantiationService: IInstantiationService,
    endpoint: IChatEndpoint
  ): Promise<AgentPromptCustomizations>;

  /**
   * Get prompt for a specific model
   */
  getPromptForModel(modelId: string): IAgentPromptCtor | undefined;
};
```

### Prompt Registration

Prompts are registered during extension activation:

```typescript
// Location: src/extension/prompts/node/agent/allAgentPrompts.ts
export function registerAllAgentPrompts() {
  // Register default prompt
  PromptRegistry.registerPrompt(DefaultAgentPrompt);

  // Register model-specific prompts
  PromptRegistry.registerModelSpecificPrompt('gpt-4', GPT4Prompt);
  PromptRegistry.registerModelSpecificPrompt('claude-3', Claude3Prompt);
  PromptRegistry.registerModelSpecificPrompt('gemini-pro', GeminiPrompt);
}
```

## Prompt Template Structure

### Basic Template

```tsx
import { Prompt } from '@vscode/prompt-tsx';

class MyPrompt extends Prompt {
  render(props: PromptProps): JSX.Element {
    return (
      <Prompt>
        <SystemPrompt />
        <ConversationHistory turns={props.history} />
        <Context context={props.context} />
        <UserQuery query={props.query} />
      </Prompt>
    );
  }
}
```

### Prompt Props

```typescript
interface PromptProps {
  // User's current query
  query: string;

  // Conversation history
  history: Turn[];

  // Chat variables (files, selections, etc.)
  variables: ChatVariablesCollection;

  // Working set of files
  workingSet: FileReference[];

  // Tool references
  toolReferences: ToolReference[];

  // Model endpoint
  endpoint: IChatEndpoint;
}
```

## Prompt Components

### System Prompt

**Purpose**: Define model behavior, capabilities, and constraints

**Location**: Model-specific prompt files

```tsx
class SystemPrompt extends Component {
  render(): JSX.Element {
    return (
      <SystemMessage>
        <CopilotIdentity />
        <Capabilities />
        <SafetyRules />
        <ToolUsageGuidelines />
      </SystemMessage>
    );
  }
}
```

#### Copilot Identity

Defines the AI assistant's identity and role:

```
You are GitHub Copilot, an AI-powered coding assistant that helps developers
write, understand, and maintain code. You have access to the user's workspace
and can perform file operations, search, and code editing.

Your goals:
- Help users write code efficiently
- Explain code and concepts clearly
- Fix bugs and issues
- Generate tests and documentation
- Follow best practices and coding standards
```

#### Capabilities

Lists available capabilities:

```
You have access to the following capabilities:

1. **File Operations**: Read, create, edit, and delete files
2. **Search**: Search through codebase using semantic and text search
3. **Code Editing**: Apply edits to files with various strategies
4. **Testing**: Run tests and analyze results
5. **VS Code Integration**: Execute commands and access VS Code APIs
6. **Terminal**: Run shell commands and scripts
7. **Notebooks**: Create and execute Jupyter notebooks
```

#### Safety Rules

Defines safety and content guidelines:

```
Safety Guidelines:

1. Do not generate harmful, malicious, or illegal content
2. Respect user privacy and security
3. Avoid generating copyrighted code
4. Be transparent about limitations
5. Do not execute dangerous commands without confirmation
6. Handle sensitive data carefully
```

### Conversation History

**Purpose**: Provide context from previous turns

```tsx
class ConversationHistory extends Component {
  render(): JSX.Element {
    return (
      <History>
        {this.props.turns.map(turn => (
          <Turn key={turn.id}>
            <UserMessage>{turn.request.content}</UserMessage>
            {turn.responseMessage && (
              <AssistantMessage>
                {turn.responseMessage.content}
              </AssistantMessage>
            )}
            {turn.rounds.map(round => (
              <ToolCallRound>
                <ToolCalls>{round.toolCalls}</ToolCalls>
                <ToolResults>{round.results}</ToolResults>
              </ToolCallRound>
            ))}
          </Turn>
        ))}
      </History>
    );
  }
}
```

### Context Components

#### File Context

**Purpose**: Include file contents in the prompt

```tsx
class FileContext extends Component {
  render(): JSX.Element {
    return (
      <ContextSection title="Files">
        {this.props.files.map(file => (
          <FileContent key={file.uri}>
            <FilePath>{file.path}</FilePath>
            <FileLanguage>{file.language}</FileLanguage>
            <FileCode>{file.content}</FileCode>
          </FileContent>
        ))}
      </ContextSection>
    );
  }
}
```

#### Code Selection Context

**Purpose**: Include selected code from editor

```tsx
class CodeSelectionContext extends Component {
  render(): JSX.Element {
    return (
      <ContextSection title="Selected Code">
        <Selection>
          <FilePath>{this.props.file}</FilePath>
          <LineRange>
            Lines {this.props.startLine}-{this.props.endLine}
          </LineRange>
          <Code>{this.props.content}</Code>
        </Selection>
      </ContextSection>
    );
  }
}
```

#### Workspace Context

**Purpose**: Include workspace structure and information

```tsx
class WorkspaceContext extends Component {
  render(): JSX.Element {
    return (
      <ContextSection title="Workspace">
        <ProjectStructure>
          {this.props.files.map(file => (
            <FileEntry>{file.path}</FileEntry>
          ))}
        </ProjectStructure>
        <PackageInfo>
          {this.props.packageJson && (
            <Dependencies>{this.props.packageJson.dependencies}</Dependencies>
          )}
        </PackageInfo>
      </ContextSection>
    );
  }
}
```

### Tool References

**Purpose**: Describe available tools to the model

```tsx
class ToolReferences extends Component {
  render(): JSX.Element {
    return (
      <ToolSection title="Available Tools">
        {this.props.tools.map(tool => (
          <ToolDefinition key={tool.name}>
            <ToolName>{tool.name}</ToolName>
            <ToolDescription>{tool.description}</ToolDescription>
            <ToolParameters>
              {JSON.stringify(tool.inputSchema, null, 2)}
            </ToolParameters>
          </ToolDefinition>
        ))}
      </ToolSection>
    );
  }
}
```

### User Query

**Purpose**: Present the user's current request

```tsx
class UserQuery extends Component {
  render(): JSX.Element {
    return (
      <UserMessage>
        <Query>{this.props.query}</Query>
        {this.props.variables && (
          <Variables>
            {Object.entries(this.props.variables).map(([key, value]) => (
              <Variable key={key}>
                <VariableName>{key}</VariableName>
                <VariableValue>{value}</VariableValue>
              </Variable>
            ))}
          </Variables>
        )}
      </UserMessage>
    );
  }
}
```

## Prompt Building Flow

### Step 1: Intent Creates Prompt Context

```typescript
// Location: src/extension/intents/node/agentIntent.ts
async buildPromptContext(): Promise<IBuildPromptContext> {
  return {
    query: this.request.query,
    history: this.conversation.turns,
    chatVariables: this.request.variables,
    workingSet: this.request.workingSet,
    toolReferences: await this.resolveToolReferences(),
    location: this.location,
  };
}
```

### Step 2: Prompt Registry Resolves Customizations

```typescript
// Location: src/extension/prompts/node/agent/promptRegistry.ts
async resolveAllCustomizations(
  instantiationService: IInstantiationService,
  endpoint: IChatEndpoint
): Promise<AgentPromptCustomizations> {
  const customizations: AgentPromptCustomizations = {
    systemInstructions: await this.getSystemInstructions(endpoint),
    reminderInstructions: this.getReminderInstructions(),
    toolReferencesHint: this.getToolReferencesHint(),
    copilotIdentityRules: this.getCopilotIdentityRules(),
    safetyRules: this.getSafetyRules(),
  };

  return customizations;
}
```

### Step 3: Prompt Template is Rendered

```typescript
// Location: src/extension/prompt/node/promptBuilder.ts
async buildPrompt(
  context: IBuildPromptContext,
  customizations: AgentPromptCustomizations
): Promise<RenderedPrompt> {
  const promptTemplate = this.selectPromptTemplate(context.endpoint);
  const promptInstance = new promptTemplate();

  const rendered = await promptInstance.render({
    query: context.query,
    history: context.history,
    variables: context.chatVariables,
    workingSet: context.workingSet,
    toolReferences: context.toolReferences,
    endpoint: context.endpoint,
    customizations,
  });

  return rendered;
}
```

### Step 4: Context is Added

```typescript
// Location: src/extension/prompt/node/contextResolver.ts
async resolveContext(
  context: IBuildPromptContext
): Promise<ResolvedContext> {
  const resolved: ResolvedContext = {
    files: [],
    selections: [],
    workspaceInfo: null,
  };

  // Resolve file references
  for (const fileRef of context.workingSet) {
    const content = await this.readFileService.readFile(fileRef.uri);
    resolved.files.push({
      uri: fileRef.uri,
      content,
      language: this.detectLanguage(fileRef.uri),
    });
  }

  // Resolve code selections
  for (const selection of context.chatVariables.selections) {
    const content = await this.readSelection(selection);
    resolved.selections.push(content);
  }

  // Get workspace information
  resolved.workspaceInfo = await this.getWorkspaceInfo();

  return resolved;
}
```

### Step 5: Final Prompt is Sent to Model

```typescript
// Location: src/extension/intents/node/toolCallingLoop.ts
async sendToModel(
  prompt: RenderedPrompt,
  endpoint: IChatEndpoint
): Promise<ModelResponse> {
  const languageModel = await endpoint.getModel();

  const response = await languageModel.sendRequest(
    prompt.messages,
    this.options,
    this.token
  );

  return response;
}
```

## Model-Specific Prompts

### OpenAI Prompts

**Location**: [`src/extension/prompts/node/agent/openai/`](../src/extension/prompts/node/agent/openai/)

```tsx
class GPT4Prompt extends Prompt {
  render(props: PromptProps): JSX.Element {
    return (
      <Prompt>
        <SystemMessage>
          <GPT4SystemInstructions />
          <CopilotIdentity />
          <Capabilities />
        </SystemMessage>
        <ConversationHistory turns={props.history} />
        <Context context={this.resolveContext(props)} />
        <ToolReferences tools={props.toolReferences} />
        <UserQuery query={props.query} />
      </Prompt>
    );
  }
}
```

### Anthropic Prompts

**Location**: [`src/extension/prompts/node/agent/anthropicPrompts/`](../src/extension/prompts/node/agent/anthropicPrompts/)

```tsx
class Claude3Prompt extends Prompt {
  render(props: PromptProps): JSX.Element {
    return (
      <Prompt>
        <SystemMessage>
          <ClaudeSystemInstructions />
          <CopilotIdentity />
          <ToolUsageGuidelines />
        </SystemMessage>
        <ConversationHistory turns={props.history} />
        <Context context={this.resolveContext(props)} />
        <UserQuery query={props.query} />
      </Prompt>
    );
  }
}
```

### Gemini Prompts

**Location**: [`src/extension/prompts/node/agent/geminiPrompts/`](../src/extension/prompts/node/agent/geminiPrompts/)

```tsx
class GeminiPrompt extends Prompt {
  render(props: PromptProps): JSX.Element {
    return (
      <Prompt>
        <SystemMessage>
          <GeminiSystemInstructions />
          <CopilotIdentity />
        </SystemMessage>
        <ConversationHistory turns={props.history} />
        <Context context={this.resolveContext(props)} />
        <UserQuery query={props.query} />
      </Prompt>
    );
  }
}
```

## Prompt Customizations

### User Customizations

Users can customize prompts through settings:

```json
{
  "github.copilot.chat.customInstructions": "Always use TypeScript",
  "github.copilot.chat.codePreferences": "Prefer functional programming",
  "github.copilot.chat.frameworkPreferences": "Use React with hooks"
}
```

These are incorporated into the prompt:

```tsx
class UserCustomizations extends Component {
  render(): JSX.Element {
    return (
      <UserPreferences>
        <CustomInstructions>
          {this.props.customInstructions}
        </CustomInstructions>
        <CodePreferences>
          {this.props.codePreferences}
        </CodePreferences>
        <FrameworkPreferences>
          {this.props.frameworkPreferences}
        </FrameworkPreferences>
      </UserPreferences>
    );
  }
}
```

### Workspace Customizations

Workspace-specific configurations:

```tsx
class WorkspaceCustomizations extends Component {
  render(): JSX.Element {
    return (
      <WorkspaceConfig>
        {this.props.packageJson && (
          <PackageJson>{this.props.packageJson}</PackageJson>
        )}
        {this.props.readme && (
          <Readme>{this.props.readme}</Readme>
        )}
        {this.props.configFiles.map(file => (
          <ConfigFile key={file.name}>
            <FileName>{file.name}</FileName>
            <FileContent>{file.content}</FileContent>
          </ConfigFile>
        ))}
      </WorkspaceConfig>
    );
  }
}
```

## Prompt Optimization

### Context Window Management

To manage token limits:

1. **Summarization**: Summarize long conversation history
2. **Selective Context**: Include only relevant files
3. **Code Truncation**: Truncate large files to relevant sections
4. **Compression**: Use efficient formatting

```typescript
// Location: src/extension/prompt/node/contextSummarizer.ts
async summarizeContext(
  context: ResolvedContext,
  maxTokens: number
): Promise<ResolvedContext> {
  // Prioritize files by relevance
  const prioritized = this.prioritizeFiles(context.files);

  // Truncate to fit token limit
  const truncated: FileContent[] = [];
  let tokenCount = 0;

  for (const file of prioritized) {
    const fileTokens = this.estimateTokens(file.content);
    if (tokenCount + fileTokens > maxTokens) {
      // Truncate file content
      const truncatedContent = this.truncateFile(file, maxTokens - tokenCount);
      truncated.push(truncatedContent);
      break;
    }
    truncated.push(file);
    tokenCount += fileTokens;
  }

  return { ...context, files: truncated };
}
```

### Prompt Caching

Cache frequently used prompt components:

```typescript
// Location: src/extension/prompt/node/promptCache.ts
class PromptCache {
  private cache = new Map<string, CachedPrompt>();

  async getOrCache(
    key: string,
    builder: () => Promise<RenderedPrompt>
  ): Promise<RenderedPrompt> {
    const cached = this.cache.get(key);
    if (cached && !this.isExpired(cached)) {
      return cached.prompt;
    }

    const prompt = await builder();
    this.cache.set(key, {
      prompt,
      timestamp: Date.now(),
    });

    return prompt;
  }
}
```

## Prompt Testing

### Unit Tests

```typescript
// Location: test/prompts/promptBuilder.spec.ts
describe('PromptBuilder', () => {
  it('should build prompt with correct structure', async () => {
    const builder = new PromptBuilder();
    const context = createMockContext();
    const customizations = createMockCustomizations();

    const prompt = await builder.buildPrompt(context, customizations);

    expect(prompt.messages).toHaveLength(5);
    expect(prompt.messages[0].role).toBe('system');
    expect(prompt.messages[1].role).toBe('user');
  });
});
```

### Integration Tests

```typescript
// Location: test/prompts/promptIntegration.spec.ts
describe('Prompt Integration', () => {
  it('should send prompt to model and receive response', async () => {
    const endpoint = createMockEndpoint();
    const prompt = await buildPrompt();

    const response = await endpoint.sendRequest(prompt);

    expect(response.content).toBeDefined();
    expect(response.toolCalls).toBeDefined();
  });
});
```

## Best Practices

### Prompt Design

1. **Clear Structure**: Use well-defined sections
2. **Explicit Instructions**: Be specific about expectations
3. **Context Relevance**: Include only necessary context
4. **Tool Clarity**: Clearly describe tool capabilities
5. **Safety First**: Include safety guidelines

### Performance

1. **Minimize Tokens**: Use efficient formatting
2. **Cache Components**: Reuse common prompt parts
3. **Lazy Loading**: Load context on demand
4. **Compression**: Use compact representations

### Maintainability

1. **Modular Components**: Break prompts into reusable parts
2. **Type Safety**: Use TypeScript for prompt structures
3. **Documentation**: Document prompt components
4. **Testing**: Test prompts thoroughly

## Key Files Reference

### Core Prompt Files
- [`src/extension/prompts/node/agent/promptRegistry.ts`](../src/extension/prompts/node/agent/promptRegistry.ts) - Prompt registry
- [`src/extension/prompts/node/agent/allAgentPrompts.ts`](../src/extension/prompts/node/agent/allAgentPrompts.ts) - All prompt registrations
- [`src/extension/prompt/common/intents.ts`](../src/extension/prompt/common/intents.ts) - Prompt interfaces
- [`src/extension/prompt/node/promptBuilder.ts`](../src/extension/prompt/node/promptBuilder.ts) - Prompt builder
- [`src/extension/prompt/node/contextResolver.ts`](../src/extension/prompt/node/contextResolver.ts) - Context resolution

### Model-Specific Prompts
- [`src/extension/prompts/node/agent/openai/`](../src/extension/prompts/node/agent/openai/) - OpenAI prompts
- [`src/extension/prompts/node/agent/anthropicPrompts/`](../src/extension/prompts/node/agent/anthropicPrompts/) - Anthropic prompts
- [`src/extension/prompts/node/agent/geminiPrompts/`](../src/extension/prompts/node/agent/geminiPrompts/) - Gemini prompts

### Utilities
- [`src/extension/prompt/node/contextSummarizer.ts`](../src/extension/prompt/node/contextSummarizer.ts) - Context summarization
- [`src/extension/prompt/node/promptCache.ts`](../src/extension/prompt/node/promptCache.ts) - Prompt caching
- [`src/extension/prompt/common/conversation.ts`](../src/extension/prompt/common/conversation.ts) - Conversation data model

## Summary

The prompts system is a sophisticated, modular framework for constructing context-rich prompts for language models. It uses:

- **JSX-like syntax** for structured prompt building
- **Component-based architecture** for reusability
- **Model-specific templates** for optimal performance
- **Context resolution** for workspace understanding
- **Customization support** for user preferences
- **Optimization techniques** for token management

This system enables the agent to provide intelligent, context-aware responses while maintaining efficiency and flexibility.
