# Agent Orchestration Flow Diagram

This document provides visual diagrams showing how the agent orchestration system works.

## System Architecture Overview

```mermaid
graph TB
    subgraph "Presentation Layer"
        A[Chat Panel]
        B[Inline Chat]
        C[Commands]
    end

    subgraph "Orchestration Layer"
        D[ChatParticipantRequestHandler]
        E[IntentDetector]
        F[IntentService]
        G[ToolCallingLoop]
    end

    subgraph "Service Layer"
        H[IToolsService]
        I[IIntentService]
        J[IEndpointProvider]
        K[IConversationStore]
        L[IPromptRegistry]
    end

    subgraph "Platform Layer"
        M[VS Code API]
        N[IFileSystemService]
        O[ISearchService]
        P[ILogService]
    end

    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    G --> J
    G --> L
    G --> K
    H --> N
    H --> O
    L --> N
    D --> M
    G --> M
```

## Request Processing Flow

```mermaid
sequenceDiagram
    participant User
    participant VSCode as VS Code Chat
    participant Handler as RequestHandler
    participant Intent as IntentService
    participant ToolLoop as ToolCallingLoop
    participant Prompt as PromptRegistry
    participant Model as LanguageModel
    participant Tools as ToolsService
    participant Store as ConversationStore

    User->>VSCode: Submit chat request
    VSCode->>Handler: Invoke chat participant
    Handler->>Intent: Detect intent
    Intent-->>Handler: Return intent handler

    Note over Handler,ToolLoop: Tool Calling Loop
    ToolLoop->>Prompt: Build prompt context
    Prompt->>Prompt: Collect query, history, variables
    Prompt->>Tools: Get tool references
    Prompt-->>Handler: Rendered prompt

    Handler->>Model: Send prompt
    Model-->>Handler: Stream response

    alt Response contains tool calls
        Handler->>Tools: Execute tools
        Tools-->>Handler: Tool results
        Handler->>Prompt: Add results to context
    else No more tool calls
        Handler->>Store: Save conversation
        Handler-->>VSCode: ChatResult
        VSCode-->>User: Display response
    end

    Note over Handler,ToolLoop: Loop back if tool calls detected
```

## Tool Calling Loop Details

```mermaid
flowchart TD
    Start([Start Tool Loop]) --> CheckLimit{Iteration<br/>Limit?}
    CheckLimit -->|No| BuildPrompt[Build Prompt Context]
    CheckLimit -->|Yes| Complete[Complete Loop]

    BuildPrompt --> RenderPrompt[Render Prompt]
    RenderPrompt --> SendModel[Send to Language Model]
    SendModel --> ProcessResponse[Process Response]

    ProcessResponse --> HasTools{Tool Calls<br/>Detected?}
    HasTools -->|Yes| ExecuteTools[Execute Tools]
    HasTools -->|No| Complete

    ExecuteTools --> CollectResults[Collect Results]
    CollectResults --> AddHistory[Add to History]
    AddHistory --> Increment[Increment Counter]
    Increment --> CheckLimit

    Complete --> End([Return Result])
```

## Prompt Construction Flow

```mermaid
flowchart TD
    Start([Start Prompt Build]) --> LoadTemplate[Load Model-Specific Template]

    LoadTemplate --> AddSystem[Add System Instructions]
    AddSystem --> AddHistory[Add Conversation History]

    AddHistory --> CollectContext[Collect Context]
    CollectContext --> ReadFiles[Read File Contents]
    CollectContext --> GetWorkspace[Get Workspace Info]
    CollectContext --> GetSelections[Get Code Selections]

    ReadFiles --> AddContext[Add Context to Prompt]
    GetWorkspace --> AddContext
    GetSelections --> AddContext

    AddContext --> AddTools[Add Tool Descriptions]
    AddTools --> AddQuery[Add User Query]
    AddQuery --> Render[Render Final Prompt]
    Render --> End([Return Prompt])
```

## Tool Registration and Invocation

```mermaid
flowchart TD
    subgraph "Registration Phase"
        A1[Define Tool Class] --> A2[Add @CopilotTool Decorator]
        A2 --> A3[Register in ToolRegistry]
        A3 --> A4[Register with VS Code lm API]
    end

    subgraph "Invocation Phase"
        B1[Tool Call from Model] --> B2[Lookup Tool in Registry]
        B2 --> B3[Validate Parameters]
        B3 --> B4[Execute Tool Logic]
        B4 --> B5[Return Result]
    end

    A4 -.-> B1
```

## Conversation Data Flow

```mermaid
flowchart TD
    Start([New Conversation]) --> CreateConv[Create Conversation Object]
    CreateConv --> AddTurn[Add User Turn]

    AddTurn --> ProcessTurn[Process Turn]
    ProcessTurn --> AddResponse[Add Assistant Response]
    AddResponse --> AddRounds[Add Tool Call Rounds]

    AddRounds --> SaveConv[Save to Store]
    SaveConv --> End([Conversation Complete])

    SaveConv -.-> LoadConv[Load from Store]
    LoadConv --> DisplayConv[Display to User]
```

## Service Dependency Graph

```mermaid
graph LR
    subgraph "Core Services"
        A[ChatParticipantRequestHandler]
        B[ToolCallingLoop]
        C[IntentService]
    end

    subgraph "Supporting Services"
        D[IToolsService]
        E[IEndpointProvider]
        F[IPromptRegistry]
        G[IConversationStore]
        H[IConfigurationService]
    end

    subgraph "Platform Services"
        I[IFileSystemService]
        J[ISearchService]
        K[ILogService]
        L[ITelemetryService]
    end

    A --> B
    A --> C
    B --> D
    B --> E
    B --> F
    B --> G
    D --> I
    D --> J
    A --> K
    B --> L
```

## Intent Detection and Routing

```mermaid
flowchart TD
    Start([User Query]) --> Analyze[Analyze Query Text]

    Analyze --> CheckKeywords{Check for<br/>Keywords}
    CheckKeywords -->|"/explain"| RouteExplain[Route to Explain Intent]
    CheckKeywords -->|"/fix"| RouteFix[Route to Fix Intent]
    CheckKeywords -->|"/test"| RouteTest[Route to Test Intent]
    CheckKeywords -->|"/edit"| RouteEdit[Route to Edit Intent]
    CheckKeywords -->|Agent Mode| RouteAgent[Route to Agent Intent]

    RouteExplain --> Handler[Create Intent Handler]
    RouteFix --> Handler
    RouteTest --> Handler
    RouteEdit --> Handler
    RouteAgent --> Handler

    Handler --> Execute[Execute Intent]
    Execute --> End([Return Result])
```

## Component Interaction Map

```mermaid
graph TB
    subgraph "Entry Points"
        CP[Chat Participants]
        IC[Inline Chat]
    end

    subgraph "Request Processing"
        RH[Request Handler]
        ID[Intent Detector]
        IS[Intent Service]
    end

    subgraph "Core Orchestration"
        TL[Tool Loop]
        PC[Prompt Context]
        PR[Prompt Registry]
    end

    subgraph "External Services"
        LM[Language Model]
        FS[File System]
        WS[Workspace Search]
        GC[Git/SCM]
    end

    CP --> RH
    IC --> RH
    RH --> ID
    ID --> IS
    IS --> TL
    TL --> PC
    PC --> PR
    TL --> LM
    PC --> FS
    PC --> WS
    TL --> GC
```

## State Machine: Tool Calling Loop

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> BuildingPrompt: Start Loop
    BuildingPrompt --> SendingToModel: Prompt Ready
    SendingToModel --> ProcessingResponse: Model Response
    ProcessingResponse --> ExecutingTools: Tool Calls Found
    ProcessingResponse --> Completing: No Tool Calls
    ExecutingTools --> CollectingResults: Tools Executed
    CollectingResults --> CheckingLimit: Results Collected
    CheckingLimit --> BuildingPrompt: Limit Not Reached
    CheckingLimit --> Completing: Limit Reached or No More Tools
    Completing --> [*]
```

## Data Flow: Conversation Turn

```mermaid
flowchart LR
    subgraph "Input"
        A[User Query]
        B[Chat Variables]
        C[Working Set]
    end

    subgraph "Processing"
        D[Intent Handler]
        E[Prompt Builder]
        F[Model Request]
    end

    subgraph "Output"
        G[Assistant Response]
        H[Tool Call Rounds]
        I[Final Result]
    end

    A --> D
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    F --> H
    G --> I
    H --> I
```

## Extension Activation Sequence

```mermaid
sequenceDiagram
    participant VSCode as VS Code
    participant Ext as Extension
    participant Services as Services
    participant Contributions as Contributions
    participant Agents as ChatAgents
    participant Tools as ToolsContribution

    VSCode->>Ext: activate()
    Ext->>Ext: Create InstantiationService
    Ext->>Services: Register Core Services
    Ext->>Contributions: Initialize Contributions

    loop Register Contributions
        Contributions->>Agents: Register Chat Participants
        Contributions->>Tools: Register Tools
        Contributions->>Contributions: Register Commands
        Contributions->>Contributions: Register Views
    end

    Contributions->>Contributions: Wait for Blockers
    Ext-->>VSCode: Activation Complete
```
