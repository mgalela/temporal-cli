# Dokumentasi Arsitektur: Temporal CLI

## Daftar Isi

1. [Pengenalan](#pengenalan)
2. [C4 Model - Context Level](#c4-model---context-level)
3. [C4 Model - Container Level](#c4-model---container-level)
4. [C4 Model - Component Level](#c4-model---component-level)
5. [C4 Model - Code Level](#c4-model---code-level)
6. [Design Patterns](#design-patterns)
7. [Interface Design](#interface-design)
8. [Critical Parts](#critical-parts)
9. [Data Flow](#data-flow)
10. [Dependency Graph](#dependency-graph)

---

## Pengenalan

Temporal CLI adalah aplikasi command-line interface yang dibangun dengan Go untuk berinteraksi dengan Temporal server. Arsitektur aplikasi dirancang dengan prinsip modularitas, extensibility, dan maintainability.

**Karakteristik Arsitektur:**
- **Language:** Go 1.21+
- **Framework:** Cobra (CLI framework)
- **Architecture Pattern:** Command Pattern dengan Code Generation
- **Communication:** gRPC (Temporal SDK)
- **Configuration:** Multi-layer (files, env vars, flags)
- **Output:** Pluggable formatters (text, JSON, JSONL)

---

## C4 Model - Context Level

### System Context Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                     System Context                              │
│                                                                 │
│  ┌──────────┐                                   ┌─────────────┐│
│  │   User   │                                   │   Temporal  ││
│  │ (Operator│───────── uses ─────────┐          │   Server    ││
│  │ DevOps)  │                        │          │  (External) ││
│  └──────────┘                        ▼          └──────┬──────┘│
│                              ┌────────────────┐        │       │
│                              │  Temporal CLI  │────────┘       │
│                              │   Application  │   gRPC         │
│                              └────────┬───────┘                │
│                                       │                        │
│                                       │ reads/writes           │
│  ┌──────────┐                        │                        │
│  │  Config  │◄───────────────────────┘                        │
│  │  Files   │ (YAML, TOML)                                    │
│  │ (Local)  │                                                 │
│  └──────────┘                                                 │
│                                                                │
│  ┌──────────┐                                                 │
│  │ Temporal │                 embedded in                     │
│  │    UI    │◄─────── dev mode only ──────────┐               │
│  │ (Web UI) │                                  │               │
│  └──────────┘                        ┌─────────┴───────┐      │
│                                      │   Dev Server    │      │
│                                      │   (SQLite)      │      │
│                                      └─────────────────┘      │
└─────────────────────────────────────────────────────────────────┘
```

### Context Description

**Actors:**
1. **User (Operator/DevOps)**
   - Operations engineer managing workflows
   - Developer debugging workflows locally
   - DevOps engineer automating deployments

**External Systems:**
1. **Temporal Server**
   - Production Temporal cluster
   - gRPC API endpoint (port 7233)
   - Handles workflow execution, persistence, timers
   - Provides WorkflowService gRPC interface

2. **Config Files**
   - `~/.config/temporalio/temporal.yaml`
   - Environment-specific configurations
   - TLS certificates and keys
   - Profile-based settings

3. **Temporal UI (Dev Mode)**
   - Embedded web interface
   - Served on port 8233
   - Only available with `server start-dev`

**Main System:**
- **Temporal CLI Application**
  - Command-line interface
  - Workflow management
  - Operator commands
  - Development server

**Interactions:**
- User executes CLI commands
- CLI connects to Temporal server via gRPC
- CLI reads/writes config files
- Dev server embeds UI and SQLite storage

---

## C4 Model - Container Level

### Container Diagram

```
┌──────────────────────────────────────────────────────────────────────────┐
│                          Temporal CLI                                    │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  CLI Application (Go Binary)                                    │   │
│  │                                                                  │   │
│  │  ┌──────────────────┐  ┌────────────────┐  ┌────────────────┐  │   │
│  │  │  Command Parser  │  │  Config Loader │  │ Client Manager │  │   │
│  │  │    (Cobra)       │  │  (envconfig)   │  │  (gRPC Client) │  │   │
│  │  └────────┬─────────┘  └───────┬────────┘  └───────┬────────┘  │   │
│  │           │                     │                    │           │   │
│  │           ▼                     ▼                    ▼           │   │
│  │  ┌───────────────────────────────────────────────────────────┐  │   │
│  │  │          Command Execution Engine                         │  │   │
│  │  │  ┌──────────┐ ┌─────────┐ ┌─────────┐ ┌──────────────┐  │  │   │
│  │  │  │ Workflow │ │Activity │ │Schedule │ │  Operator    │  │  │   │
│  │  │  │ Commands │ │Commands │ │Commands │ │  Commands    │  │  │   │
│  │  │  └──────────┘ └─────────┘ └─────────┘ └──────────────┘  │  │   │
│  │  └───────────────────────────────────────────────────────────┘  │   │
│  │           │                                                      │   │
│  │           ▼                                                      │   │
│  │  ┌──────────────────┐  ┌────────────────┐  ┌────────────────┐  │   │
│  │  │  Output Printer  │  │  Data Converter│  │  Error Handler │  │   │
│  │  │ (text/JSON/JSONL)│  │  (Payload Codec)│  │                │  │   │
│  │  └──────────────────┘  └────────────────┘  └────────────────┘  │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  Development Server (Optional - dev mode only)                  │   │
│  │                                                                  │   │
│  │  ┌──────────────────┐  ┌────────────────┐  ┌────────────────┐  │   │
│  │  │ Temporal Server  │  │  SQLite Store  │  │   UI Server    │  │   │
│  │  │   (Embedded)     │  │  (Persistence) │  │   (HTTP)       │  │   │
│  │  └──────────────────┘  └────────────────┘  └────────────────┘  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
           │                           │                        │
           │ gRPC                      │ Read/Write            │ HTTP
           ▼                           ▼                        ▼
   ┌───────────────┐          ┌────────────────┐      ┌──────────────┐
   │Temporal Server│          │  Config Files  │      │   Browser    │
   │  (External)   │          │  (YAML/TOML)   │      │  (Dev UI)    │
   └───────────────┘          └────────────────┘      └──────────────┘
```

### Container Responsibilities

#### 1. CLI Application Container

**Technology:** Go binary, Cobra framework

**Components:**
- **Command Parser (Cobra)**
  - Parses command-line arguments
  - Validates required flags
  - Manages command hierarchy
  - Generates help text

- **Config Loader (envconfig)**
  - Loads YAML/TOML config files
  - Merges environment variables
  - Manages profiles
  - Priority resolution

- **Client Manager (gRPC)**
  - Creates Temporal client connections
  - Manages TLS configuration
  - Handles authentication (API keys)
  - Adds interceptors

- **Command Execution Engine**
  - Executes workflow commands
  - Executes activity commands
  - Executes schedule commands
  - Executes operator commands

- **Output Printer**
  - Formats output as text tables
  - Formats output as JSON
  - Formats output as JSONL
  - Handles color/no-color

- **Data Converter**
  - Encodes/decodes payloads
  - Supports multiple formats
  - Remote codec integration
  - Custom serialization

#### 2. Development Server Container

**Technology:** Embedded Temporal server, SQLite, UI server

**Components:**
- **Temporal Server (Embedded)**
  - Full Temporal server implementation
  - In-process execution
  - Development mode optimizations
  - Namespace management

- **SQLite Store**
  - Workflow execution persistence
  - Visibility data storage
  - Event history storage
  - WAL journaling mode

- **UI Server**
  - HTTP server on port 8233
  - Static file serving
  - Proxy to Temporal gRPC
  - WebSocket for real-time updates

---

## C4 Model - Component Level

### Component Diagram: CLI Application

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                       CLI Application Components                             │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │  internal/temporalcli                                                  │ │
│  │                                                                         │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐ │ │
│  │  │  commands.go - Command Execution Framework                       │ │ │
│  │  │                                                                   │ │ │
│  │  │  ┌─────────────────┐        ┌──────────────────┐               │ │ │
│  │  │  │ CommandContext  │───────▶│ TemporalCommand  │               │ │ │
│  │  │  │                 │        │  (Root Command)  │               │ │ │
│  │  │  │ - Context       │        └────────┬─────────┘               │ │ │
│  │  │  │ - Options       │                 │                         │ │ │
│  │  │  │ - Printer       │                 │ has subcommands         │ │ │
│  │  │  │ - Logger        │                 ▼                         │ │ │
│  │  │  └─────────────────┘        ┌──────────────────┐               │ │ │
│  │  │                              │  Subcommands:    │               │ │ │
│  │  │                              │  - Workflow      │               │ │ │
│  │  │                              │  - Activity      │               │ │ │
│  │  │                              │  - Schedule      │               │ │ │
│  │  │                              │  - Operator      │               │ │ │
│  │  │                              │  - Server        │               │ │ │
│  │  │                              └──────────────────┘               │ │ │
│  │  └──────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                         │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐ │ │
│  │  │  commands.gen.go - Generated Command Structures                  │ │ │
│  │  │  (Auto-generated from commands.yml)                              │ │ │
│  │  │                                                                   │ │ │
│  │  │  type TemporalWorkflowExecuteCommand struct {                    │ │ │
│  │  │      Parent  *TemporalWorkflowCommand                            │ │ │
│  │  │      Command cobra.Command                                       │ │ │
│  │  │      // Generated fields from YAML options                       │ │ │
│  │  │      WorkflowId string                                           │ │ │
│  │  │      Type       string                                           │ │ │
│  │  │      ...                                                          │ │ │
│  │  │  }                                                                │ │ │
│  │  └──────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                         │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐ │ │
│  │  │  commands.workflow_exec.go - Command Implementation              │ │ │
│  │  │                                                                   │ │ │
│  │  │  func (c *TemporalWorkflowExecuteCommand) run(                   │ │ │
│  │  │      cctx *CommandContext, args []string) error {                │ │ │
│  │  │      // 1. Dial client                                           │ │ │
│  │  │      // 2. Build request                                         │ │ │
│  │  │      // 3. Execute operation                                     │ │ │
│  │  │      // 4. Format output                                         │ │ │
│  │  │  }                                                                │ │ │
│  │  └──────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                         │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐ │ │
│  │  │  client.go - Client Connection Management                        │ │ │
│  │  │                                                                   │ │ │
│  │  │  ┌───────────────┐                                               │ │ │
│  │  │  │ClientOptions  │                                               │ │ │
│  │  │  │               │                                               │ │ │
│  │  │  │ - Address     │      dialClient()                             │ │ │
│  │  │  │ - Namespace   │ ────────────────────────┐                     │ │ │
│  │  │  │ - TLS Config  │                         │                     │ │ │
│  │  │  │ - API Key     │                         ▼                     │ │ │
│  │  │  │ - Codec       │              ┌────────────────────┐           │ │ │
│  │  │  └───────────────┘              │  client.Client     │           │ │ │
│  │  │                                 │  (Temporal SDK)    │           │ │ │
│  │  │                                 └────────────────────┘           │ │ │
│  │  └──────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                         │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐ │ │
│  │  │  payload.go - Data Conversion                                    │ │ │
│  │  │                                                                   │ │ │
│  │  │  DataConverterWithRawValue                                       │ │ │
│  │  │    = CompositeDataConverter(                                     │ │ │
│  │  │        rawValuePayloadConverter,                                 │ │ │
│  │  │        NilPayloadConverter,                                      │ │ │
│  │  │        ByteSlicePayloadConverter,                                │ │ │
│  │  │        ProtoJSONPayloadConverter,                                │ │ │
│  │  │        ProtoPayloadConverter,                                    │ │ │
│  │  │        JSONPayloadConverter                                      │ │ │
│  │  │      )                                                            │ │ │
│  │  └──────────────────────────────────────────────────────────────────┘ │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │  internal/printer                                                      │ │
│  │                                                                         │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐ │ │
│  │  │  printer.go - Output Formatting                                  │ │ │
│  │  │                                                                   │ │ │
│  │  │  type Printer struct {                                           │ │ │
│  │  │      Output       io.Writer                                      │ │ │
│  │  │      JSON         bool                                           │ │ │
│  │  │      JSONL        bool                                           │ │ │
│  │  │      FormatTime   func(time.Time) string                         │ │ │
│  │  │  }                                                                │ │ │
│  │  │                                                                   │ │ │
│  │  │  func (p *Printer) PrintStructured(...)                          │ │ │
│  │  │  func (p *Printer) printTable(...)                               │ │ │
│  │  │  func (p *Printer) printJSON(...)                                │ │ │
│  │  └──────────────────────────────────────────────────────────────────┘ │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │  internal/tracer                                                       │ │
│  │                                                                         │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐ │ │
│  │  │  workflow_tracer.go - Real-time Tracing                          │ │ │
│  │  │                                                                   │ │ │
│  │  │  type WorkflowTracer struct {                                    │ │ │
│  │  │      client       client.Client                                  │ │ │
│  │  │      termWriter   *TermWriter                                    │ │ │
│  │  │      updateChan   chan WorkflowExecutionUpdate                   │ │ │
│  │  │  }                                                                │ │ │
│  │  │                                                                   │ │ │
│  │  │  func (t *WorkflowTracer) Start()                                │ │ │
│  │  │  func (t *WorkflowTracer) processHistoryEvents(...)              │ │ │
│  │  └──────────────────────────────────────────────────────────────────┘ │ │
│  │                                                                         │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐ │ │
│  │  │  execution_state.go - State Tracking                             │ │ │
│  │  │                                                                   │ │ │
│  │  │  type ExecutionState struct {                                    │ │ │
│  │  │      Root     *ExecutionNode                                     │ │ │
│  │  │      Status   enumspb.WorkflowExecutionStatus                    │ │ │
│  │  │  }                                                                │ │ │
│  │  │                                                                   │ │ │
│  │  │  type ExecutionNode struct {                                     │ │ │
│  │  │      Type      ExecutionNodeType                                 │ │ │
│  │  │      Children  []*ExecutionNode                                  │ │ │
│  │  │      Parent    *ExecutionNode                                    │ │ │
│  │  │  }                                                                │ │ │
│  │  └──────────────────────────────────────────────────────────────────┘ │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │  internal/devserver                                                    │ │
│  │                                                                         │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐ │ │
│  │  │  server.go - Development Server                                  │ │ │
│  │  │                                                                   │ │ │
│  │  │  type Server struct {                                            │ │ │
│  │  │      config      *config.Config                                  │ │ │
│  │  │      server      *temporal.Server                                │ │ │
│  │  │      uiServer    *ui.Server                                      │ │ │
│  │  │  }                                                                │ │ │
│  │  │                                                                   │ │ │
│  │  │  func (s *Server) Start() error                                  │ │ │
│  │  │  func (s *Server) Stop() error                                   │ │ │
│  │  └──────────────────────────────────────────────────────────────────┘ │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │  internal/commandsgen                                                  │ │
│  │                                                                         │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐ │ │
│  │  │  commands.yml (168KB) - Command Definitions                      │ │ │
│  │  └──────────────────────────────────────────────────────────────────┘ │ │
│  │           │                                                             │ │
│  │           │ parsed by                                                   │ │
│  │           ▼                                                             │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐ │ │
│  │  │  parse.go - YAML Parser                                          │ │ │
│  │  │                                                                   │ │ │
│  │  │  func ParseCommands(data []byte) (*Commands, error)              │ │ │
│  │  └──────────────────────────────────────────────────────────────────┘ │ │
│  │           │                                                             │ │
│  │           │ generates                                                   │ │
│  │           ▼                                                             │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐ │ │
│  │  │  code.go - Code Generator                                        │ │ │
│  │  │                                                                   │ │ │
│  │  │  func GenerateCommandsCode(commands *Commands) (string, error)   │ │ │
│  │  └──────────────────────────────────────────────────────────────────┘ │ │
│  │           │                                                             │ │
│  │           │ outputs                                                     │ │
│  │           ▼                                                             │ │
│  │  ┌──────────────────────────────────────────────────────────────────┐ │ │
│  │  │  commands.gen.go - Generated Code                                │ │ │
│  │  └──────────────────────────────────────────────────────────────────┘ │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Component Interaction Flow

```
User Command Input
        │
        ▼
┌───────────────────┐
│  Cobra Parser     │  Parse arguments and flags
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ CommandContext    │  Load config, setup logger
│  Initialization   │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ Client Manager    │  Dial Temporal server
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ Command Execute   │  Run command logic
│   run() method    │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ Data Converter    │  Encode/decode payloads
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ gRPC Call to      │  Invoke Temporal API
│ Temporal Server   │
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ Response Handler  │  Process response
└────────┬──────────┘
         │
         ▼
┌───────────────────┐
│ Output Printer    │  Format and display
└───────────────────┘
```

---

## C4 Model - Code Level

### Critical Code Structures

#### 1. Command Context Structure

**File:** `internal/temporalcli/commands.go:42-62`

```go
type CommandContext struct {
    // Base context dengan cancellation support
    context.Context

    // Configuration
    Options                   CommandOptions
    DeprecatedEnvConfigValues map[string]map[string]string
    FlagsWithEnvVars          []*pflag.Flag

    // Runtime state (available after pre-run)
    Printer               *printer.Printer
    Logger                *slog.Logger
    JSONOutput            bool
    JSONShorthandPayloads bool

    // Command tracking
    ActuallyRanCommand bool
    RootCommand        *TemporalCommand
    CurrentCommand     *cobra.Command
}
```

**Lifecycle:**
1. Created in `NewCommandContext()`
2. Passed to all command `run()` methods
3. Provides access to:
   - Cancellation context
   - Configuration settings
   - Printer for output
   - Logger for diagnostics
   - Current command reference

#### 2. Client Options Structure

**File:** `internal/temporalcli/client.go`

```go
type ClientOptions struct {
    // Connection
    Address   string
    Namespace string
    ApiKey    string

    // TLS
    Tls                  bool
    TlsCertPath          string
    TlsKeyPath           string
    TlsCaPath            string
    TlsCertData          string
    TlsKeyData           string
    TlsCaData            string
    TlsServerName        string
    TlsDisableHostVerify bool

    // Codec
    CodecEndpoint string
    CodecAuth     string

    // Metadata
    GrpcMeta []string

    // Identity
    Identity string
}

func (c *ClientOptions) dialClient(cctx *CommandContext) (client.Client, error)
```

**Configuration Priority:**
1. CLI flags (--address, --namespace, etc.)
2. Environment variables (TEMPORAL_ADDRESS, etc.)
3. Config file profile
4. Default values

#### 3. Command Pattern Implementation

**Generated Command Structure:**

```go
// Generated by code generator
type TemporalWorkflowExecuteCommand struct {
    Parent  *TemporalWorkflowCommand
    Command cobra.Command

    // Generated fields from YAML
    WorkflowId          string
    Type                string
    TaskQueue           string
    Input               []string
    ExecutionTimeout    time.Duration
    RunTimeout          time.Duration
    // ... more fields
}

// Generated constructor
func NewTemporalWorkflowExecuteCommand(
    cctx *CommandContext,
    parent *TemporalWorkflowCommand,
) *TemporalWorkflowExecuteCommand {
    var s TemporalWorkflowExecuteCommand
    s.Parent = parent
    s.Command.Use = "execute [flags]"
    s.buildFlags(cctx, &s.Command.Flags())
    s.Command.Run = func(c *cobra.Command, args []string) {
        if err := s.run(cctx, args); err != nil {
            cctx.Options.Fail(err)
        }
    }
    return &s
}

// Generated flag builder
func (c *TemporalWorkflowExecuteCommand) buildFlags(
    cctx *CommandContext,
    f *pflag.FlagSet,
) {
    f.StringVarP(&c.WorkflowId, "workflow-id", "w", "", "Workflow ID")
    f.StringVarP(&c.Type, "type", "t", "", "Workflow Type name")
    // ... more flags
    c.Command.MarkFlagRequired("workflow-id")
    c.Command.MarkFlagRequired("type")
}
```

**Manual Implementation:**

```go
// Manually implemented in commands.workflow_exec.go
func (c *TemporalWorkflowExecuteCommand) run(
    cctx *CommandContext,
    args []string,
) error {
    // 1. Get client
    cl, err := c.Parent.ClientOptions.dialClient(cctx)
    if err != nil {
        return err
    }
    defer cl.Close()

    // 2. Build request
    options := client.StartWorkflowOptions{
        ID:        c.WorkflowId,
        TaskQueue: c.TaskQueue,
    }

    // 3. Parse inputs
    input, err := c.Parent.buildWorkflowInputs(cctx)
    if err != nil {
        return err
    }

    // 4. Execute
    run, err := cl.ExecuteWorkflow(cctx, options, c.Type, input...)
    if err != nil {
        return err
    }

    // 5. Wait for result
    var result interface{}
    err = run.Get(cctx, &result)

    // 6. Print output
    if err == nil {
        cctx.Printer.PrintStructured(result, printer.StructuredOptions{})
    }

    return err
}
```

#### 4. Data Converter Chain

**File:** `internal/temporalcli/payload.go`

```go
var DataConverterWithRawValue = converter.NewCompositeDataConverter(
    rawValuePayloadConverter{},           // Priority 1
    converter.NewNilPayloadConverter(),   // Priority 2
    converter.NewByteSlicePayloadConverter(), // Priority 3
    converter.NewProtoJSONPayloadConverter(), // Priority 4
    converter.NewProtoPayloadConverter(),     // Priority 5
    converter.NewJSONPayloadConverter(),      // Priority 6 (fallback)
)

type rawValuePayloadConverter struct{}

func (rawValuePayloadConverter) ToPayload(v any) (*common.Payload, error) {
    // Handle special format: {"__temporal_type": "json/plain", "data": ...}
    m, ok := v.(map[string]any)
    if !ok {
        return nil, nil  // Not handled, try next converter
    }

    typeVal, hasType := m["__temporal_type"]
    data, hasData := m["data"]
    if !hasType || !hasData {
        return nil, nil
    }

    switch typeVal {
    case "json/plain":
        return &common.Payload{
            Metadata: map[string][]byte{"encoding": []byte("json/plain")},
            Data:     []byte(fmt.Sprint(data)),
        }, nil
    default:
        return nil, fmt.Errorf("unknown __temporal_type: %s", typeVal)
    }
}

func (rawValuePayloadConverter) FromPayload(payload *common.Payload, valuePtr any) error {
    // Decode logic
    return nil  // Not handled, try next converter
}
```

#### 5. Printer Implementation

**File:** `internal/printer/printer.go`

```go
type Printer struct {
    Output               io.Writer
    JSON                 bool
    JSONL                bool
    JSONIndent           string
    JSONPayloadShorthand bool
    FormatTime           func(time.Time) string
    FieldWidths          map[string]int
}

func (p *Printer) PrintStructured(v any, opts StructuredOptions) error {
    if p.JSON || p.JSONL {
        return p.printJSON(v)
    }

    if opts.Table != nil {
        return p.printTable(v, opts.Table)
    }

    return p.printCard(v, opts.Card)
}

func (p *Printer) printJSON(v any) error {
    // Convert proto messages
    if msg, ok := v.(proto.Message); ok {
        jsonData, err := protojson.Marshal(msg)
        if err != nil {
            return err
        }
        var intermediate interface{}
        json.Unmarshal(jsonData, &intermediate)
        v = intermediate
    }

    // Apply payload shorthand
    if p.JSONPayloadShorthand {
        v = convertPayloadsToShorthand(v)
    }

    // Encode and write
    encoder := json.NewEncoder(p.Output)
    encoder.SetIndent("", p.JSONIndent)
    return encoder.Encode(v)
}

func (p *Printer) printTable(items any, opts *TableOptions) error {
    table := tablewriter.NewWriter(p.Output)
    table.SetAutoWrapText(false)
    table.SetAlignment(tablewriter.ALIGN_LEFT)

    // Set headers
    headers := make([]string, len(opts.Columns))
    for i, col := range opts.Columns {
        headers[i] = color.New(color.Bold).Sprint(col.Header)
    }
    table.SetHeader(headers)

    // Add rows
    itemsVal := reflect.ValueOf(items)
    for i := 0; i < itemsVal.Len(); i++ {
        item := itemsVal.Index(i).Interface()
        row := make([]string, len(opts.Columns))
        for j, col := range opts.Columns {
            value := col.ValueGetter(item)
            row[j] = formatValue(value)
        }
        table.Append(row)
    }

    table.Render()
    return nil
}
```

---

## Design Patterns

### 1. Command Pattern

**Implementasi:** Setiap CLI command adalah object terpisah dengan method `run()`

**Struktur:**
```
Command Interface/Pattern:
- struct: TemporalWorkflowExecuteCommand
- method: run(cctx *CommandContext, args []string) error
- fields: Parent, Command, WorkflowId, Type, etc.
```

**Keuntungan:**
- Setiap command self-contained
- Easy to test independently
- Clear separation of concerns
- Extensible via inheritance (Parent pointer)

### 2. Builder/Options Pattern

**Implementasi:** `ClientOptions` dengan method `dialClient()`

```go
type ClientOptions struct {
    Address   string
    Namespace string
    // ... many options
}

func (c *ClientOptions) dialClient(cctx *CommandContext) (client.Client, error) {
    // Build client from options
}
```

**Keuntungan:**
- Flexible configuration
- Optional parameters
- Validation in one place
- Immutable after creation

### 3. Factory Pattern

**Implementasi:** Constructor functions untuk semua commands

```go
func NewTemporalCommand(cctx *CommandContext) *TemporalCommand {
    var s TemporalCommand
    // ... setup
    s.Workflow = NewTemporalWorkflowCommand(cctx, &s)
    s.Activity = NewTemporalActivityCommand(cctx, &s)
    // ... more
    return &s
}
```

**Keuntungan:**
- Centralized object creation
- Proper initialization
- Parent-child relationships
- Dependency injection

### 4. Strategy Pattern

**Implementasi:** Output formatters (text, JSON, JSONL)

```go
type Printer struct {
    JSON  bool
    JSONL bool
}

func (p *Printer) PrintStructured(v any, opts StructuredOptions) error {
    if p.JSON || p.JSONL {
        return p.printJSON(v)  // Strategy 1
    }
    if opts.Table != nil {
        return p.printTable(v, opts.Table)  // Strategy 2
    }
    return p.printCard(v, opts.Card)  // Strategy 3
}
```

**Keuntungan:**
- Runtime algorithm selection
- Easy to add new formats
- Single interface
- Testable strategies

### 5. Composite Pattern

**Implementasi:** Data converter chain

```go
CompositeDataConverter(
    rawValuePayloadConverter,
    NilPayloadConverter,
    ByteSlicePayloadConverter,
    ProtoJSONPayloadConverter,
    ProtoPayloadConverter,
    JSONPayloadConverter
)
```

**Cara Kerja:**
```
Input → Converter1.ToPayload()
     → if handled: return
     → if not: Converter2.ToPayload()
     → if handled: return
     → if not: Converter3.ToPayload()
     → ... until handled or error
```

**Keuntungan:**
- Flexible conversion pipeline
- Easy to add converters
- Priority-based handling
- Graceful fallback

### 6. Adapter Pattern

**Implementasi:** `rawValuePayloadConverter` adapts special format to Temporal payloads

```go
type rawValuePayloadConverter struct{}

func (rawValuePayloadConverter) ToPayload(v any) (*common.Payload, error) {
    // Adapt map[string]any to *common.Payload
}
```

**Keuntungan:**
- Interface compatibility
- Reusable adapters
- Clean abstraction

### 7. Template Method Pattern

**Implementasi:** Command execution flow

```go
// Template defined in generated code:
s.Command.Run = func(c *cobra.Command, args []string) {
    if err := s.run(cctx, args); err != nil {  // Calls subclass method
        cctx.Options.Fail(err)
    }
}

// Specific implementation in manual code:
func (c *TemporalWorkflowExecuteCommand) run(...) error {
    // Command-specific logic
}
```

**Keuntungan:**
- Consistent flow across commands
- Reusable template
- Custom behavior in subclass

### 8. Interceptor/Middleware Pattern

**Implementasi:** gRPC interceptors

```go
func NewHeadersProviderInterceptor(cctx *CommandContext) interceptor.Interceptor {
    return interceptor.NewHeadersProviderInterceptor(
        func(ctx context.Context, h *interceptor.Header) error {
            h.Set("client-name", "temporal-cli")
            h.Set("client-version", Version)
            h.Set("caller-type", "operator")
            return nil
        },
    )
}

// Added to client:
sdkOptions.Interceptors = append(
    sdkOptions.Interceptors,
    NewHeadersProviderInterceptor(cctx),
)
```

**Keuntungan:**
- Cross-cutting concerns (headers, logging, metrics)
- Reusable across requests
- No code duplication

### 9. Observer Pattern

**Implementasi:** Workflow tracer dengan update channels

```go
type WorkflowTracer struct {
    updateChan chan WorkflowExecutionUpdate
}

// Producer (history watcher):
go func() {
    for event := range historyEvents {
        update := processEvent(event)
        t.updateChan <- update  // Notify observers
    }
}()

// Consumer (UI renderer):
go func() {
    for update := range t.updateChan {
        t.termWriter.Render(update)  // React to updates
    }
}()
```

**Keuntungan:**
- Loose coupling
- Real-time updates
- Multiple observers possible

### 10. Dependency Injection (via Closures)

**Implementasi:** WorkflowTracer options

```go
func NewWorkflowTracer(
    client client.Client,
    options ...func(*WorkflowTracer),
) *WorkflowTracer {
    tracer := &WorkflowTracer{client: client}
    for _, opt := range options {
        opt(tracer)  // Inject dependencies
    }
    return tracer
}

// Usage:
tracer := NewWorkflowTracer(
    client,
    WithFold(2),
    WithConcurrency(10),
    WithInterrupts(os.Interrupt),
)

// Option functions:
func WithFold(depth int) func(*WorkflowTracer) {
    return func(t *WorkflowTracer) {
        t.fold = depth
    }
}
```

**Keuntungan:**
- Flexible configuration
- Optional dependencies
- Type-safe
- Testable

---

## Interface Design

### 1. Temporal SDK Client Interface

**Package:** `go.temporal.io/sdk/client`

```go
type Client interface {
    // Workflow operations
    ExecuteWorkflow(ctx context.Context, options StartWorkflowOptions, workflow any, args ...any) (WorkflowRun, error)
    GetWorkflow(ctx context.Context, workflowID string, runID string) WorkflowRun
    SignalWorkflow(ctx context.Context, workflowID string, runID string, signalName string, arg any) error
    QueryWorkflow(ctx context.Context, workflowID string, runID string, queryType string, args ...any) (converter.EncodedValue, error)
    CancelWorkflow(ctx context.Context, workflowID string, runID string) error
    TerminateWorkflow(ctx context.Context, workflowID string, runID string, reason string, details ...any) error

    // Activity operations
    GetWorkflowHistory(ctx context.Context, workflowID string, runID string, isLongPoll bool, filterType enumspb.HistoryEventFilterType) HistoryEventIterator

    // Schedule operations
    ScheduleClient() ScheduleClient

    // Namespace operations
    OperatorService() operatorservice.OperatorServiceClient

    // Close
    Close()
}
```

**Penggunaan dalam CLI:**
```go
cl, err := c.Parent.ClientOptions.dialClient(cctx)
defer cl.Close()

run, err := cl.ExecuteWorkflow(cctx, options, c.Type, input...)
```

### 2. Printer Interface (Implicit)

**File:** `internal/printer/printer.go`

```go
// Not formally defined as interface, but follows this contract:
type PrinterLike interface {
    PrintStructured(v any, opts StructuredOptions) error
    StartList()
    EndList()
}

// Actual implementation:
type Printer struct {
    Output io.Writer
    JSON   bool
    JSONL  bool
    // ...
}
```

**Penggunaan:**
```go
cctx.Printer.PrintStructured(result, printer.StructuredOptions{
    Table: &printer.TableOptions{
        Columns: []printer.Column{
            {Header: "Workflow ID", ValueGetter: func(v any) any { return v.WorkflowId }},
            {Header: "Status", ValueGetter: func(v any) any { return v.Status }},
        },
    },
})
```

### 3. Data Converter Interface

**Package:** `go.temporal.io/sdk/converter`

```go
type DataConverter interface {
    ToPayloads(value ...any) (*commonpb.Payloads, error)
    FromPayloads(payloads *commonpb.Payloads, valuePtrs ...any) error
    ToPayload(value any) (*commonpb.Payload, error)
    FromPayload(payload *commonpb.Payload, valuePtr any) error
    ToString(payload *commonpb.Payload) string
    ToStrings(payloads *commonpb.Payloads) []string
}

type PayloadConverter interface {
    ToPayload(value any) (*commonpb.Payload, error)
    FromPayload(payload *commonpb.Payload, valuePtr any) error
    Encoding() string
}
```

**Implementasi Custom:**
```go
type rawValuePayloadConverter struct{}

func (rawValuePayloadConverter) ToPayload(v any) (*common.Payload, error) {
    // Custom implementation
}

func (rawValuePayloadConverter) FromPayload(payload *common.Payload, valuePtr any) error {
    // Custom implementation
}

func (rawValuePayloadConverter) Encoding() string {
    return "json/plain"
}
```

### 4. Payload Codec Interface

**Package:** `go.temporal.io/sdk/converter`

```go
type PayloadCodec interface {
    Encode(payloads []*commonpb.Payload) ([]*commonpb.Payload, error)
    Decode(payloads []*commonpb.Payload) ([]*commonpb.Payload, error)
}

// Composite codec:
type CompositeCodec struct {
    Codecs []PayloadCodec
}

func (c *CompositeCodec) Encode(payloads []*commonpb.Payload) ([]*commonpb.Payload, error) {
    result := payloads
    for _, codec := range c.Codecs {
        var err error
        result, err = codec.Encode(result)
        if err != nil {
            return nil, err
        }
    }
    return result, nil
}
```

### 5. Context Interface

**Package:** `context`

```go
type Context interface {
    Deadline() (deadline time.Time, ok bool)
    Done() <-chan struct{}
    Err() error
    Value(key any) any
}
```

**Embedding dalam CommandContext:**
```go
type CommandContext struct {
    context.Context  // Embedded, inherits all methods
    // ... additional fields
}
```

**Penggunaan:**
```go
// Can use as regular context:
err := cl.ExecuteWorkflow(cctx, options, workflow, args...)

// Or access Done() for cancellation:
select {
case <-cctx.Done():
    return cctx.Err()
case result := <-resultChan:
    return result
}
```

---

## Critical Parts

### 1. Client Connection Management

**File:** `internal/temporalcli/client.go:25-300`

**Why Critical:**
- Single point of failure untuk semua operations
- Handles TLS, authentication, dan networking
- Configuration priority resolution complex
- Mutations (Namespace) dapat cause subtle bugs

**Key Challenges:**
1. **Config Priority Resolution**
   ```go
   // Must respect priority: CLI flag > Env var > Profile > Default
   if cctx.CurrentCommand.Flags().Changed("address") {
       clientProfile.Address = c.Address  // CLI flag wins
   }
   ```

2. **Namespace Mutation**
   ```go
   // This mutation is necessary but can be confusing
   if !namespaceExplicitlySet && clientProfile.Namespace != "" {
       c.Namespace = clientProfile.Namespace  // Mutate!
   }
   ```

3. **Legacy Environment Variables**
   ```go
   // Must support old env vars for backward compatibility
   oldEnvTLSCert, _ := cctx.Options.EnvLookup.LookupEnv("TEMPORAL_TLS_CERT")
   if oldEnvTLSCert != "" {
       clientProfile.TLS.ClientCertPath = oldEnvTLSCert
   }
   ```

**Best Practices:**
- Always check `Flags().Changed()` sebelum override
- Document mutations clearly
- Test all priority combinations
- Handle errors gracefully

### 2. Code Generation System

**Files:**
- `internal/commandsgen/commands.yml` (168KB source)
- `internal/commandsgen/parse.go` (parsing)
- `internal/commandsgen/code.go` (generation)
- `internal/temporalcli/commands.gen.go` (output)

**Why Critical:**
- Single source of truth untuk 48+ commands
- Perubahan di YAML affects banyak code
- Generation errors can break entire CLI
- Must stay in sync dengan manual implementations

**Key Challenges:**
1. **YAML Validation**
   ```go
   func validateCommand(cmd *Command) error {
       if cmd.Name == "" {
           return errors.New("command name required")
       }
       // ... many validations
   }
   ```

2. **Type Mapping**
   ```yaml
   # YAML:
   - name: workflow-id
     type: string

   # Generated Go:
   WorkflowId string
   ```

3. **Flag Registration**
   ```go
   // Must handle all flag types correctly
   switch opt.Type {
   case "string":
       f.StringVar(&c.FieldName, opt.Name, opt.Default, opt.Description)
   case "bool":
       f.BoolVar(&c.FieldName, opt.Name, defaultBool, opt.Description)
   // ... more types
   }
   ```

**Best Practices:**
- Run `make gen` sebelum compile
- Version control generated code untuk diffs
- Add tests untuk parser dan generator
- Document YAML format clearly

### 3. Payload Encoding/Decoding

**File:** `internal/temporalcli/payload.go`

**Why Critical:**
- User data integrity depends on correct encoding
- Decoding errors can hide workflow failures
- Complex chain of converters
- Performance impact untuk large payloads

**Key Challenges:**
1. **Converter Priority**
   ```go
   // Order matters! Raw value must be first
   CompositeDataConverter(
       rawValuePayloadConverter,  // Try this first
       NilPayloadConverter,       // Then this
       // ... more converters
   )
   ```

2. **Error Handling**
   ```go
   // Returning nil means "not handled, try next"
   func (c MyConverter) ToPayload(v any) (*Payload, error) {
       if !canHandle(v) {
           return nil, nil  // Try next converter
       }
       return encode(v)  // Or return error if failed
   }
   ```

3. **Remote Codec Communication**
   ```go
   // HTTP call dapat fail
   resp, err := http.Post(codecEndpoint, "application/json", body)
   if err != nil {
       // How to handle? Retry? Fallback?
   }
   ```

**Best Practices:**
- Test semua converter types
- Handle nil values explicitly
- Add timeout untuk remote codecs
- Log encoding errors untuk debugging

### 4. Output Formatting

**File:** `internal/printer/printer.go`

**Why Critical:**
- User-facing output quality
- JSON output used by automation scripts
- Performance untuk large result sets
- Must handle proto messages correctly

**Key Challenges:**
1. **Proto Message Handling**
   ```go
   // Proto messages need special serialization
   if msg, ok := v.(proto.Message); ok {
       jsonBytes, err := protojson.Marshal(msg)
       // ... convert to map for output
   }
   ```

2. **Table Width Calculation**
   ```go
   // Must fit terminal width
   termWidth := getTerminalWidth()
   columnWidths := distributeWidth(termWidth, numColumns)
   ```

3. **Streaming JSON Arrays**
   ```go
   // Must maintain valid JSON syntax
   StartList()  // prints "["
   for item := range items {
       if notFirst {
           fmt.Print(",\n")  // Add comma separator
       }
       PrintStructured(item)
   }
   EndList()  // prints "]"
   ```

**Best Practices:**
- Test output dengan various terminal widths
- Validate JSON output dengan parser
- Handle empty results gracefully
- Add color only when terminal supports it

### 5. Signal Handling dan Context Cancellation

**File:** `internal/temporalcli/commands.go:100-150`

**Why Critical:**
- User expects Ctrl+C to work immediately
- Must cleanup resources (close connections, files)
- Context cancellation must propagate to all operations
- Graceful shutdown prevents data corruption

**Key Implementation:**
```go
// Setup signal handling
ctx, cancel = signal.NotifyContext(ctx, os.Interrupt, syscall.SIGTERM)
defer cancel()

// All operations must respect context
err := cl.ExecuteWorkflow(cctx, options, workflow, args...)

// Check for cancellation
select {
case <-cctx.Done():
    return cctx.Err()  // context canceled
case result := <-resultChan:
    return result
}
```

**Best Practices:**
- Always pass context to long-running operations
- Check `ctx.Done()` in loops
- Defer cleanup operations
- Test cancellation behavior

### 6. Development Server Lifecycle

**Files:**
- `internal/temporalcli/commands.server.go`
- `internal/devserver/server.go`

**Why Critical:**
- Embedded server process management
- SQLite database corruption risks
- Port conflicts
- Resource cleanup on shutdown

**Key Challenges:**
1. **Port Allocation**
   ```go
   // Check port availability
   if isPortInUse(frontendPort) {
       return fmt.Errorf("port %d already in use", frontendPort)
   }
   ```

2. **Database Management**
   ```go
   // SQLite file must be closed properly
   defer db.Close()

   // WAL mode for better concurrency
   db.Exec("PRAGMA journal_mode=WAL")
   ```

3. **Graceful Shutdown**
   ```go
   // Wait for signal
   <-cctx.Done()

   // Stop services in order
   uiServer.Stop()
   temporalServer.Stop()
   db.Close()
   ```

**Best Practices:**
- Check port availability sebelum start
- Use WAL mode untuk SQLite
- Implement graceful shutdown
- Clean up temp files on exit

---

## Data Flow

### 1. Workflow Execute Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                  Workflow Execute Data Flow                     │
└─────────────────────────────────────────────────────────────────┘

User Input: temporal workflow execute --workflow-id foo --type Bar --input '{"x":1}'
     │
     ▼
┌──────────────────────┐
│  Cobra Flag Parsing  │  Extract: workflow-id=foo, type=Bar, input='{"x":1}'
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  CommandContext      │  Load config, create logger, create printer
│   Initialization     │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  ClientOptions       │  Address: localhost:7233
│   Config Loading     │  Namespace: default
│                      │  TLS: none
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  client.DialContext  │  Create gRPC connection
│                      │  Add interceptors (headers, codec)
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Parse Input JSON    │  '{"x":1}' → map[string]any{"x": 1}
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Data Converter      │  map → *commonpb.Payload
│   ToPayload()        │  {metadata: {encoding: json/plain}, data: "{\"x\":1}"}
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  client.Execute      │  gRPC call: WorkflowService.StartWorkflowExecution
│   Workflow()         │  Request: {WorkflowId: foo, WorkflowType: Bar, Input: payload}
└──────────┬───────────┘
           │
           │ Network (gRPC)
           ▼
┌──────────────────────┐
│  Temporal Server     │  Start workflow execution
│                      │  Return: WorkflowRun{WorkflowId: foo, RunId: abc-123}
└──────────┬───────────┘
           │
           │ gRPC response
           ▼
┌──────────────────────┐
│  WorkflowRun.Get()   │  Wait for workflow completion
│                      │  Poll for result via GetWorkflowExecutionHistory
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Data Converter      │  *commonpb.Payload → map[string]any
│   FromPayload()      │  {data: "{\"result\":42}"} → map{"result": 42}
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Printer             │  Format output based on --output flag
│   PrintStructured()  │  text: "Result: {result: 42}"
│                      │  json: '{"result":42}'
└──────────┬───────────┘
           │
           ▼
      Output to stdout
```

### 2. Configuration Loading Flow

```
┌─────────────────────────────────────────────────────────────────┐
│              Configuration Loading Data Flow                    │
└─────────────────────────────────────────────────────────────────┘

temporal workflow list --profile production --namespace prod-ns
     │
     ▼
┌──────────────────────┐
│  Parse CLI Args      │  Extract: --profile=production, --namespace=prod-ns
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Load Config File    │  Read: ~/.config/temporalio/temporal.yaml
│                      │  Parse YAML
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Extract Profile     │  profiles:
│   "production"       │    production:
│                      │      address: prod.temporal.io:7233
│                      │      namespace: production
│                      │      tls:
│                      │        cert_path: /certs/prod.pem
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Load Env Vars       │  TEMPORAL_ADDRESS=override.temporal.io:7233
│                      │  TEMPORAL_API_KEY=secret-key
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Merge Layers        │  Priority: CLI > Env > Profile > Default
│  (Priority Order)    │
│                      │  Result:
│                      │    address: prod.temporal.io:7233 (from profile)
│                      │    namespace: prod-ns (from CLI flag - highest priority)
│                      │    api_key: secret-key (from env)
│                      │    tls.cert_path: /certs/prod.pem (from profile)
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Create Client       │  Use merged configuration
│   Connection         │
└──────────────────────┘
```

### 3. Workflow Trace Flow

```
┌─────────────────────────────────────────────────────────────────┐
│              Workflow Trace Data Flow                           │
└─────────────────────────────────────────────────────────────────┘

temporal workflow trace --workflow-id my-workflow
     │
     ▼
┌──────────────────────┐
│  Create Tracer       │  WorkflowTracer{workflowId: my-workflow}
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Start History       │  GetWorkflowHistory(workflowId, runId)
│   Polling            │  Long poll: wait for new events
└──────────┬───────────┘
           │
           │ (goroutine 1: history watcher)
           ▼
┌──────────────────────┐
│  Receive Events      │  [WorkflowExecutionStarted, ActivityTaskScheduled, ...]
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Process Events      │  Build execution tree:
│   Build Tree         │  Root: Workflow
│                      │    ├─ Activity: fetch-data (Completed)
│                      │    ├─ Timer: wait-5s (Fired)
│                      │    └─ Activity: process (Running)
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Send Update         │  updateChan <- ExecutionUpdate{tree, status}
└──────────┬───────────┘
           │
           │ (goroutine 2: UI renderer)
           ▼
┌──────────────────────┐
│  Receive Update      │  update := <-updateChan
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│  Render Tree         │  Clear terminal
│   to Terminal        │  Render execution tree with colors:
│                      │
│                      │  Workflow: my-workflow (Running)
│                      │  ├─ Activity: fetch-data (Completed) [2.3s]
│                      │  ├─ Timer: wait-5s (Fired) [5.0s]
│                      │  └─ Activity: process (Running) [0.5s]
└──────────┬───────────┘
           │
           │ (loop back to polling)
           ▼
     Continue until workflow completes or user interrupts
```

---

## Dependency Graph

### External Dependencies (go.mod)

```
┌──────────────────────────────────────────────────────────────┐
│                  Dependency Graph                            │
└──────────────────────────────────────────────────────────────┘

temporal-cli
    │
    ├─▶ go.temporal.io/sdk (v1.37.0)
    │       │
    │       ├─▶ go.temporal.io/api (v1.53.0)
    │       │       └─▶ google.golang.org/protobuf
    │       │
    │       └─▶ google.golang.org/grpc (v1.72.2)
    │
    ├─▶ go.temporal.io/server (v1.29.1)
    │       │
    │       ├─▶ modernc.org/sqlite (v1.34.1)
    │       │
    │       └─▶ go.uber.org/fx (dependency injection)
    │
    ├─▶ github.com/temporalio/ui-server (v2.42.1)
    │       └─▶ net/http (standard library)
    │
    ├─▶ github.com/spf13/cobra (v1.9.1)
    │       └─▶ github.com/spf13/pflag (v1.0.6)
    │
    ├─▶ github.com/fatih/color (v1.18.0)
    │
    ├─▶ github.com/olekukonko/tablewriter (v0.0.5)
    │
    ├─▶ github.com/dustin/go-humanize (v1.0.1)
    │
    └─▶ go.temporal.io/sdk/contrib/envconfig (v0.1.0)
```

### Internal Package Dependencies

```
┌──────────────────────────────────────────────────────────────┐
│            Internal Package Dependency Graph                 │
└──────────────────────────────────────────────────────────────┘

cmd/temporal
    │
    └─▶ internal/temporalcli
            │
            ├─▶ internal/printer
            │       └─▶ github.com/olekukonko/tablewriter
            │       └─▶ github.com/fatih/color
            │
            ├─▶ internal/tracer
            │       └─▶ go.temporal.io/sdk/client
            │       └─▶ internal/printer
            │
            ├─▶ internal/devserver
            │       └─▶ go.temporal.io/server
            │       └─▶ github.com/temporalio/ui-server
            │       └─▶ modernc.org/sqlite
            │
            └─▶ internal/commandsgen (build-time only)
                    └─▶ gopkg.in/yaml.v3
```

### Build-Time Dependencies

```
Code Generation Pipeline:

internal/commandsgen/commands.yml
    │
    │ (parsed by)
    ▼
internal/commandsgen/parse.go
    │
    │ (generates)
    ▼
internal/temporalcli/commands.gen.go
    │
    │ (compiled with)
    ▼
internal/temporalcli/*.go
    │
    │ (linked to)
    ▼
cmd/temporal/main.go
    │
    │ (produces)
    ▼
temporal (binary)
```

---

## Kesimpulan

Temporal CLI menggunakan arsitektur yang well-designed dengan beberapa karakteristik utama:

### Strengths

✅ **Modular Architecture**
- Clear separation of concerns
- Reusable components
- Easy to extend dengan new commands

✅ **Code Generation**
- YAML-driven command definitions
- Reduced boilerplate
- Consistent command structure

✅ **Flexible Configuration**
- Multiple configuration sources
- Clear priority order
- Profile-based environments

✅ **Design Patterns**
- Command pattern untuk extensibility
- Strategy pattern untuk output formatting
- Composite pattern untuk data conversion
- Factory pattern untuk object creation

✅ **Interface Design**
- Clean abstractions
- Testable components
- Loose coupling

### Critical Areas Requiring Attention

⚠️ **Client Connection Management**
- Complex priority resolution
- Namespace mutation
- Legacy compatibility

⚠️ **Code Generation**
- YAML/Go synchronization
- Breaking changes impact

⚠️ **Payload Handling**
- Converter chain ordering
- Remote codec reliability
- Performance untuk large payloads

⚠️ **Output Formatting**
- Proto message serialization
- Terminal width handling
- JSON validity

⚠️ **Signal Handling**
- Context cancellation propagation
- Resource cleanup
- Graceful shutdown

### Architecture Principles

1. **Single Responsibility**: Setiap package memiliki tanggung jawab yang jelas
2. **Open/Closed**: Extensible via new commands, closed untuk modifications
3. **Dependency Inversion**: Depend on interfaces, not implementations
4. **Separation of Concerns**: UI, business logic, data access terpisah
5. **DRY (Don't Repeat Yourself)**: Code generation mengurangi duplikasi

### Future Considerations

- **Performance**: Optimize untuk large result sets
- **Testing**: Increase test coverage, especially integration tests
- **Observability**: Add metrics dan detailed logging
- **Error Handling**: Improve error messages untuk better UX
- **Documentation**: Keep architecture docs up-to-date with code changes
