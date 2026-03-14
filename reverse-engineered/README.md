# Reverse-Engineered Documentation

This folder contains comprehensive reverse-engineered documentation of the GitHub Copilot Chat extension's agent orchestration system.

## Purpose

This documentation provides a complete understanding of how the VS Code Copilot Chat extension's agent system works, including:

- **Agent orchestration** and request flow
- **Intent detection** and routing
- **Tool calling** mechanisms
- **Prompt construction** and management
- **Service architecture** and dependencies

## Documentation Files

### [ARCHITECTURE.md](./ARCHITECTURE.md)

**Comprehensive system architecture documentation**

This is the main documentation file that covers:

- ✅ Complete architecture overview
- ✅ Agent orchestration details
- ✅ Intent system explanation
- ✅ Tool calling loop mechanics
- ✅ Prompts system architecture
- ✅ Tools system overview
- ✅ Extension activation flow
- ✅ Conversation data model
- ✅ Complete request flow diagrams
- ✅ Key files reference

**Best for**: Understanding the complete system from scratch

**Length**: ~2000 lines

---

### [FLOW_DIAGRAMS.md](./FLOW_DIAGRAMS.md)

**Visual diagrams showing system flows**

This file contains Mermaid diagrams for:

- ✅ System architecture overview
- ✅ Request processing flow
- ✅ Tool calling loop details
- ✅ Prompt construction flow
- ✅ Tool registration and invocation
- ✅ Conversation data flow
- ✅ Service dependency graph
- ✅ Intent detection and routing
- ✅ Component interaction map
- ✅ State machines
- ✅ Extension activation sequence

**Best for**: Visual learners and understanding flow relationships

**Length**: ~300 lines with 12+ diagrams

---

### [TOOLS_REFERENCE.md](./TOOLS_REFERENCE.md)

**Complete reference of all available tools**

This file documents all 30+ tools organized by category:

- ✅ **File Operations** (6 tools): readFile, createFile, deleteFile, etc.
- ✅ **Edit Operations** (4 tools): editFile, replaceString, applyPatch, etc.
- ✅ **Search Tools** (5 tools): codebase, findTextInFiles, grepSearch, etc.
- ✅ **VS Code Integration** (4 tools): vscodeAPI, vscodeCmd, getErrors, etc.
- ✅ **Testing Tools** (2 tools): runTest, testFailure
- ✅ **Task Execution** (1 tool): runTask
- ✅ **Notebook Tools** (3 tools): editNotebook, newNotebook, runNotebookCell
- ✅ **GitHub Integration** (2 tools): githubRepo, scmChanges
- ✅ **Specialized Tools** (3 tools): searchSubagent, memory, manageTodoList

Each tool includes:
- Purpose and description
- Parameters and schema
- Implementation location
- Use cases
- Example usage

**Best for**: Understanding available tools and their usage

**Length**: ~800 lines

---

### [PROMPTS_SYSTEM.md](./PROMPTS_SYSTEM.md)

**Detailed prompts system documentation**

This file covers:

- ✅ Prompt architecture and components
- ✅ Prompt registry and registration
- ✅ Prompt template structure
- ✅ All prompt components (System, History, Context, Tools, Query)
- ✅ Prompt building flow (5 steps)
- ✅ Model-specific prompts (OpenAI, Anthropic, Gemini)
- ✅ Prompt customizations (user and workspace)
- ✅ Prompt optimization techniques
- ✅ Prompt testing strategies
- ✅ Best practices

**Best for**: Understanding how prompts are constructed and managed

**Length**: ~700 lines

---

### [QUICK_REFERENCE.md](./QUICK_REFERENCE.md)

**Quick reference guide for common tasks**

This file provides:

- ✅ System overview at a glance
- ✅ Key components summary tables
- ✅ File location quick reference
- ✅ Simplified request flow
- ✅ Simplified tool calling loop
- ✅ Simplified prompt structure
- ✅ Common code patterns
- ✅ Service dependencies
- ✅ Configuration options
- ✅ Debugging tips
- ✅ Performance tips
- ✅ Extension points
- ✅ Testing commands
- ✅ Common issues and solutions

**Best for**: Quick lookups and common patterns

**Length**: ~350 lines

---

## How to Use This Documentation

### For Understanding the System

1. **Start with**: [ARCHITECTURE.md](./ARCHITECTURE.md) - Read the overview and architecture sections
2. **Then view**: [FLOW_DIAGRAMS.md](./FLOW_DIAGRAMS.md) - Look at the visual diagrams
3. **Reference**: [QUICK_REFERENCE.md](./QUICK_REFERENCE.md) - For quick lookups

### For Working with Tools

1. **Browse**: [TOOLS_REFERENCE.md](./TOOLS_REFERENCE.md) - Find tools by category
2. **Check**: [QUICK_REFERENCE.md](./QUICK_REFERENCE.md) - For common patterns
3. **Understand**: [ARCHITECTURE.md](./ARCHITECTURE.md) - Tool calling loop section

### For Working with Prompts

1. **Read**: [PROMPTS_SYSTEM.md](./PROMPTS_SYSTEM.md) - Complete prompts documentation
2. **Reference**: [ARCHITECTURE.md](./ARCHITECTURE.md) - Prompts system section
3. **Check**: [QUICK_REFERENCE.md](./QUICK_REFERENCE.md) - Prompt structure summary

### For Quick Answers

1. **Use**: [QUICK_REFERENCE.md](./QUICK_REFERENCE.md) - Most common questions
2. **Then**: Specific documentation file for details

## Documentation Structure

```
reverse-engineered/
├── README.md                    # This file
├── ARCHITECTURE.md              # Complete architecture (main doc)
├── FLOW_DIAGRAMS.md             # Visual diagrams
├── TOOLS_REFERENCE.md           # All tools documentation
├── PROMPTS_SYSTEM.md            # Prompts system details
└── QUICK_REFERENCE.md           # Quick reference guide
```

## Key Concepts

### Agent Orchestration

The system uses **chat participants** as entry points, which route requests through an **intent detection** system to appropriate handlers. The **tool calling loop** manages iterative interactions with the language model and tools.

### Intent System

User queries are classified into **intents** (explain, fix, test, edit, agent, etc.) which determine how the request is handled and what tools are available.

### Tool Calling Loop

A loop that:
1. Builds a prompt with current context
2. Sends to language model
3. Extracts tool calls from response
4. Executes tools
5. Adds results to conversation
6. Repeats until completion

### Prompts System

Uses `@vscode/prompt-tsx` library to build structured prompts with:
- System instructions
- Conversation history
- Context (files, code, workspace)
- Tool descriptions
- User query

### Tools System

30+ tools organized into categories:
- File operations
- Edit operations
- Search
- VS Code integration
- Testing
- Notebooks
- GitHub
- Specialized

## Source Code References

All documentation references the actual source code files. Key locations:

```
src/extension/
├── conversation/           # Chat participants
├── prompt/                 # Request handlers
├── intents/                # Intent system
├── tools/                  # Tools system
├── prompts/                # Prompt templates
└── extension/              # Extension activation
```

## Updates and Maintenance

This documentation was generated by analyzing the source code and should be updated when:

- New chat participants are added
- New intents are implemented
- New tools are registered
- Prompt system changes
- Architecture modifications

## Related Documentation

- [CONTRIBUTING.md](../CONTRIBUTING.md) - Development guide
- [README.md](../README.md) - Project overview
- [docs/prompts.md](../docs/prompts.md) - Original prompts docs
- [docs/tools.md](../docs/tools.md) - Original tools docs

## Summary

This reverse-engineered documentation provides a complete understanding of the VS Code Copilot Chat extension's agent system. Use the files according to your needs:

- **Full understanding**: Start with ARCHITECTURE.md
- **Visual learning**: Use FLOW_DIAGRAMS.md
- **Tool reference**: Use TOOLS_REFERENCE.md
- **Prompts details**: Use PROMPTS_SYSTEM.md
- **Quick lookup**: Use QUICK_REFERENCE.md

All documentation is interconnected and references the actual source code for easy navigation.
