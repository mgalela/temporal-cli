# Dokumentasi Teknis: Cara Kerja Code Temporal CLI

## Daftar Isi

1. [Pengenalan](#pengenalan)
2. [Alur Eksekusi Aplikasi](#alur-eksekusi-aplikasi)
3. [Sistem Command Processing](#sistem-command-processing)
4. [Manajemen Koneksi Client](#manajemen-koneksi-client)
5. [Sistem Payload Handling](#sistem-payload-handling)
6. [Output Formatting System](#output-formatting-system)
7. [Configuration Management](#configuration-management)
8. [Development Server](#development-server)
9. [Workflow Tracing](#workflow-tracing)

---

## Pengenalan

Temporal CLI adalah command-line interface tool untuk berinteraksi dengan Temporal server. Aplikasi ini ditulis dalam Go dan menggunakan arsitektur yang modular dengan code generation untuk mengurangi boilerplate.

**Statistik Codebase:**
- Total kode CLI non-generated: ~9,315 baris Go
- File command: 48 file (excluding tests dan generated code)
- File terbesar: `commands.workflow_exec.go` (892 baris)

**Lokasi Kode Penting:**
- Entry point: `cmd/temporal/main.go`
- Core CLI logic: `internal/temporalcli/`
- Code generation: `internal/commandsgen/`
- Output formatting: `internal/printer/`
- Workflow tracing: `internal/tracer/`

---

## Alur Eksekusi Aplikasi

### 1. Entry Point dan Bootstrap

**File:** `cmd/temporal/main.go`

```go
func main() {
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()
    temporalcli.Execute(ctx, temporalcli.CommandOptions{})
}
```

**Langkah-langkah:**

1. **Context Creation**: Membuat `context.Context` dengan cancellation support
2. **Execute Call**: Memanggil `temporalcli.Execute()` dengan options kosong (akan menggunakan default values)

### 2. Command Context Initialization

**File:** `internal/temporalcli/commands.go:100-200`

**Fungsi:** `NewCommandContext()`

```go
func NewCommandContext(ctx context.Context, options CommandOptions) (*CommandContext, context.CancelFunc, error)
```

**Proses:**

1. **Default Values Setup**:
   ```go
   if options.Stdin == nil {
       options.Stdin = os.Stdin
   }
   if options.Stdout == nil {
       options.Stdout = os.Stdout
   }
   if options.Stderr == nil {
       options.Stderr = os.Stderr
   }
   ```

2. **Fail Handler**:
   - Jika tidak diset, default ke `os.Exit(1)` setelah log error
   - Memungkinkan custom error handling untuk testing

3. **EnvLookup Setup**:
   - Default ke `envconfig.EnvLookupOS` (baca dari environment variables)
   - Bisa di-override untuk testing

4. **Signal Handling**:
   ```go
   ctx, cancel = signal.NotifyContext(ctx, os.Interrupt, syscall.SIGTERM)
   ```
   - Menangkap SIGINT (Ctrl+C) dan SIGTERM
   - Membatalkan context secara otomatis

5. **Command Context Creation**:
   ```go
   cctx := &CommandContext{
       Context: ctx,
       Options: options,
       DeprecatedEnvConfigValues: make(map[string]map[string]string),
   }
   ```

### 3. Command Execution Flow

**File:** `internal/temporalcli/commands.go` (fungsi `Execute()`)

```go
func Execute(ctx context.Context, options CommandOptions) {
    cctx, cancel, err := NewCommandContext(ctx, options)
    defer cancel()

    if err != nil {
        cctx.Options.Fail(err)
        return
    }

    cmd := NewTemporalCommand(cctx)
    cctx.RootCommand = cmd

    if err := cmd.Command.ExecuteContext(cctx); err != nil {
        cctx.Options.Fail(err)
    }
}
```

**Alur:**

1. Buat CommandContext
2. Buat root command (`TemporalCommand`)
3. Execute command menggunakan Cobra framework
4. Handle error jika ada

### 4. Command Hierarchy Construction

**File:** `internal/temporalcli/commands.gen.go` (auto-generated)

**Root Command:**
```go
type TemporalCommand struct {
    Command cobra.Command

    // Global flags
    Address            string
    Namespace          string
    ApiKey             string
    ConfigFile         string
    Profile            string
    // ... many more

    // Subcommands
    Activity           *TemporalActivityCommand
    Batch              *TemporalBatchCommand
    Config             *TemporalConfigCommand
    Env                *TemporalEnvCommand
    Operator           *TemporalOperatorCommand
    Schedule           *TemporalScheduleCommand
    Server             *TemporalServerCommand
    TaskQueue          *TemporalTaskQueueCommand
    Worker             *TemporalWorkerCommand
    Workflow           *TemporalWorkflowCommand
}
```

**Hierarki Command:**
```
temporal
├── activity (complete, fail, pause, etc.)
├── batch (describe, list, terminate)
├── config (get, set, delete, list)
├── env (get, set, list, delete)
├── operator
│   ├── cluster
│   ├── namespace
│   ├── nexus
│   └── search-attribute
├── schedule (create, describe, list, etc.)
├── server (start-dev)
├── taskqueue (describe, get-build-id, etc.)
├── worker
│   └── deployment
└── workflow (start, execute, cancel, etc.)
```

---

## Sistem Command Processing

### 1. YAML-Based Command Definition

**File:** `internal/commandsgen/commands.yml` (168KB)

**Struktur YAML:**

```yaml
commands:
  - name: temporal workflow execute
    summary: Execute a Workflow and wait for completion
    description: |
      Execute a Workflow and wait for it to complete.

      Example:

      ```
      temporal workflow execute \
          --workflow-id YourWorkflowId \
          --type YourWorkflowType \
          --task-queue YourTaskQueue
      ```
    options:
      - name: workflow-id
        type: string
        description: Workflow ID
        required: true
        short: w
      - name: type
        type: string
        description: Workflow Type name
        required: true
        short: t
```

**Keuntungan Pendekatan Ini:**
- Single source of truth untuk command definitions
- Konsistensi help text
- Mudah menambah command baru
- Mengurangi duplikasi kode

### 2. Code Generation Process

**File:** `internal/commandsgen/parse.go`, `code.go`

**Workflow:**

```
commands.yml → ParseCommands() → Command structs → GenerateCommandsCode() → commands.gen.go
```

**Parsing (parse.go:50-200):**

```go
type Commands struct {
    OptionSets []OptionSet `yaml:"option-sets"`
    Commands   []Command   `yaml:"commands"`
}

type Command struct {
    Name                 string    `yaml:"name"`
    Summary              string    `yaml:"summary"`
    Description          string    `yaml:"description,omitempty"`
    HasInit              bool      `yaml:"has-init,omitempty"`
    ExactArgs            int       `yaml:"exact-args,omitempty"`
    Options              []Option  `yaml:"options,omitempty"`
    SubcommandsOptional  bool      `yaml:"subcommands-optional,omitempty"`
}

type Option struct {
    Name        string   `yaml:"name"`
    Type        string   `yaml:"type"`
    Description string   `yaml:"description"`
    Required    bool     `yaml:"required,omitempty"`
    Short       string   `yaml:"short,omitempty"`
    Default     string   `yaml:"default,omitempty"`
}
```

**Code Generation (code.go:100-500):**

Generated struct untuk setiap command:

```go
type TemporalWorkflowExecuteCommand struct {
    Parent  *TemporalWorkflowCommand
    Command cobra.Command

    // Fields from options
    WorkflowId          string
    Type                string
    TaskQueue           string
    Input               []string
    // ... many more
}
```

Generated constructor:

```go
func NewTemporalWorkflowExecuteCommand(
    cctx *CommandContext,
    parent *TemporalWorkflowCommand,
) *TemporalWorkflowExecuteCommand {
    var s TemporalWorkflowExecuteCommand
    s.Parent = parent

    // Setup Cobra command
    s.Command.Use = "execute [flags]"
    s.Command.Short = "Execute a Workflow and wait for completion"
    s.Command.Long = "..."

    // Build flags
    s.buildFlags(cctx, &s.Command.Flags())

    // Set run function
    s.Command.Run = func(c *cobra.Command, args []string) {
        if err := s.run(cctx, args); err != nil {
            cctx.Options.Fail(err)
        }
    }

    return &s
}
```

Generated flag builder:

```go
func (c *TemporalWorkflowExecuteCommand) buildFlags(
    cctx *CommandContext,
    f *pflag.FlagSet,
) {
    f.StringVarP(&c.WorkflowId, "workflow-id", "w", "", "Workflow ID")
    f.StringVarP(&c.Type, "type", "t", "", "Workflow Type name")
    f.StringVar(&c.TaskQueue, "task-queue", "", "Task Queue")
    // ... mark required flags
    c.Command.MarkFlagRequired("workflow-id")
    c.Command.MarkFlagRequired("type")
}
```

### 3. Command Implementation

**File:** `internal/temporalcli/commands.workflow_exec.go`

Setiap command memiliki method `run()` yang di-implement secara manual:

```go
func (c *TemporalWorkflowExecuteCommand) run(
    cctx *CommandContext,
    args []string,
) error {
    // 1. Dial client connection
    cl, err := c.Parent.ClientOptions.dialClient(cctx)
    if err != nil {
        return err
    }
    defer cl.Close()

    // 2. Prepare workflow options
    options := client.StartWorkflowOptions{
        ID:        c.WorkflowId,
        TaskQueue: c.TaskQueue,
    }

    // 3. Parse input payloads
    input, err := c.Parent.buildWorkflowInputs(cctx)
    if err != nil {
        return err
    }

    // 4. Start workflow
    run, err := cl.ExecuteWorkflow(cctx, options, c.Type, input...)
    if err != nil {
        return err
    }

    // 5. Wait for result
    var result interface{}
    err = run.Get(cctx, &result)

    // 6. Print output
    cctx.Printer.PrintStructured(result, printer.StructuredOptions{
        Table: &printer.TableOptions{},
    })

    return err
}
```

**Pattern yang Digunakan:**
1. **Dial Client**: Koneksi ke Temporal server
2. **Build Request**: Prepare parameter dari CLI flags
3. **Execute Operation**: Panggil SDK client method
4. **Handle Response**: Process dan format output
5. **Error Handling**: Return error untuk di-handle oleh framework

---

## Manajemen Koneksi Client

### 1. Client Options Structure

**File:** `internal/temporalcli/client.go:1-50`

```go
type ClientOptions struct {
    Address             string
    Namespace           string
    ApiKey              string

    // TLS Configuration
    Tls                 bool
    TlsCertPath         string
    TlsKeyPath          string
    TlsCaPath           string
    TlsCertData         string
    TlsKeyData          string
    TlsCaData           string
    TlsServerName       string
    TlsDisableHostVerify bool

    // Codec Configuration
    CodecEndpoint       string
    CodecAuth           string

    // gRPC Metadata
    GrpcMeta            []string

    // Identity
    Identity            string
}
```

### 2. Client Dial Process

**File:** `internal/temporalcli/client.go:25-300`

**Fungsi:** `ClientOptions.dialClient()`

**Alur Detail:**

#### Step 1: Identity Generation

```go
if c.Identity == "" {
    hostname, err := os.Hostname()
    if err != nil {
        hostname = "unknown-host"
    }
    username := "unknown-user"
    if u, err := user.Current(); err == nil {
        username = u.Username
    }
    c.Identity = "temporal-cli:" + username + "@" + hostname
}
```

**Format:** `temporal-cli:user@hostname`

#### Step 2: Load Config Profile

```go
clientProfile, err := envconfig.LoadClientConfigProfile(
    envconfig.LoadClientConfigProfileOptions{
        ConfigFilePath:    cctx.RootCommand.ConfigFile,
        ConfigFileProfile: cctx.RootCommand.Profile,
        DisableFile:       cctx.RootCommand.DisableConfigFile,
        DisableEnv:        cctx.RootCommand.DisableConfigEnv,
        EnvLookup:         cctx.Options.EnvLookup,
    },
)
```

**Config Sources (by priority):**
1. CLI flags (highest)
2. Config file profile
3. Environment variables
4. Defaults (lowest)

**Config File Location:**
- Default: `~/.config/temporalio/temporal.yaml`
- Override via: `--config-file`

#### Step 3: Legacy TLS Environment Variables

```go
oldEnvTLSCert, _ := cctx.Options.EnvLookup.LookupEnv("TEMPORAL_TLS_CERT")
oldEnvTLSCertData, _ := cctx.Options.EnvLookup.LookupEnv("TEMPORAL_TLS_CERT_DATA")
// ... more legacy vars

if oldEnvTLSCert != "" || oldEnvTLSCertData != "" || ... {
    if clientProfile.TLS == nil {
        clientProfile.TLS = &envconfig.ClientConfigTLS{}
    }
    // Override profile with legacy env vars
    clientProfile.TLS.ClientCertPath = oldEnvTLSCert
    // ...
}
```

**Legacy Environment Variables:**
- `TEMPORAL_TLS_CERT` → Client cert path
- `TEMPORAL_TLS_CERT_DATA` → Client cert data
- `TEMPORAL_TLS_KEY` → Client key path
- `TEMPORAL_TLS_KEY_DATA` → Client key data
- `TEMPORAL_TLS_CA` → CA cert path
- `TEMPORAL_TLS_CA_DATA` → CA cert data

#### Step 4: CLI Flag Override

```go
var addressExplicitlySet, namespaceExplicitlySet bool
if cctx.CurrentCommand != nil {
    addressExplicitlySet = cctx.CurrentCommand.Flags().Changed("address")
    namespaceExplicitlySet = cctx.CurrentCommand.Flags().Changed("namespace")
}

if addressExplicitlySet {
    clientProfile.Address = c.Address
}
if namespaceExplicitlySet {
    clientProfile.Namespace = c.Namespace
} else if clientProfile.Namespace != "" {
    // Mutate ClientOptions.Namespace untuk digunakan commands
    c.Namespace = clientProfile.Namespace
}
```

**Penting:**
- Hanya override jika flag **explicitly set** oleh user
- `Flags().Changed()` membedakan antara default value vs user-provided value
- Namespace dari profile di-mutate ke `ClientOptions` untuk digunakan commands

#### Step 5: Codec Configuration

```go
var codecOptions envconfig.ClientConfigDataConverterCodec
if c.CodecEndpoint != "" {
    codecOptions.Endpoint = c.CodecEndpoint
    if c.CodecAuth != "" {
        codecOptions.Auth = strings.TrimPrefix(c.CodecAuth, "Bearer ")
    }
}
```

**Codec Support:**
- Remote HTTP endpoint untuk encode/decode payloads
- Authorization header support
- Digunakan untuk custom data encryption

#### Step 6: Create SDK Client Options

```go
sdkOptions := envconfig.CreateClientOptions(
    envconfig.CreateClientOptionsInput{
        Profile:                 clientProfile,
        AdditionalGRPCDialOpts:  cctx.Options.AdditionalClientGRPCDialOptions,
        Logger:                  cctx.Logger,
        CodecOptions:            codecOptions,
        Timeout:                 cctx.Options.ClientConnectTimeout,
    },
)
```

#### Step 7: Add Custom Interceptors

```go
sdkOptions.Interceptors = append(
    sdkOptions.Interceptors,
    NewHeadersProviderInterceptor(cctx),
)
```

**HeadersProviderInterceptor** menambahkan metadata:
- `client-name: temporal-cli`
- `client-version: <version>`
- `caller-type: operator`

#### Step 8: Dial Client

```go
cl, err := client.DialContext(cctx, sdkOptions)
if err != nil {
    return nil, fmt.Errorf("failed to dial client: %w", err)
}
return cl, nil
```

### 3. gRPC Interceptor System

**File:** `internal/temporalcli/client.go:250-350`

#### Headers Provider Interceptor

```go
func NewHeadersProviderInterceptor(cctx *CommandContext) interceptor.Interceptor {
    return interceptor.NewHeadersProviderInterceptor(
        func(ctx context.Context, h *interceptor.Header) error {
            h.Set(headers.ClientNameHeaderName, "temporal-cli")
            h.Set(headers.ClientVersionHeaderName, Version)
            h.Set(headers.CallerTypeHeaderName, "operator")
            return nil
        },
    )
}
```

**Purpose:**
- Identifikasi client type untuk server-side metrics
- Version tracking
- Caller type classification (operator vs worker vs application)

---

## Sistem Payload Handling

### 1. Data Converter Chain

**File:** `internal/temporalcli/payload.go:1-100`

```go
var DataConverterWithRawValue = converter.NewCompositeDataConverter(
    rawValuePayloadConverter{},           // Handle raw JSON payloads
    converter.NewNilPayloadConverter(),   // Handle null
    converter.NewByteSlicePayloadConverter(), // Handle binary
    converter.NewProtoJSONPayloadConverter(), // Handle protobuf as JSON
    converter.NewProtoPayloadConverter(),     // Handle protobuf binary
    converter.NewJSONPayloadConverter(),      // Handle JSON
)
```

**Conversion Flow:**
```
Input → rawValuePayloadConverter (try)
      → NilPayloadConverter (try)
      → ByteSlicePayloadConverter (try)
      → ProtoJSONPayloadConverter (try)
      → ProtoPayloadConverter (try)
      → JSONPayloadConverter (fallback)
```

### 2. Raw Value Payload Converter

**Purpose:** Handle input dalam format `{"__temporal_type": "json/plain", "data": ...}`

```go
type rawValuePayloadConverter struct{}

func (rawValuePayloadConverter) ToPayload(v any) (*common.Payload, error) {
    // Check if v is map with __temporal_type
    m, ok := v.(map[string]any)
    if !ok {
        return nil, nil  // Not handled, try next converter
    }

    typeVal, hasType := m["__temporal_type"]
    data, hasData := m["data"]
    if !hasType || !hasData {
        return nil, nil
    }

    // Handle based on type
    switch typeVal {
    case "json/plain":
        // Return as-is without JSON encoding
        return &common.Payload{
            Metadata: map[string][]byte{
                "encoding": []byte("json/plain"),
            },
            Data: []byte(fmt.Sprint(data)),
        }, nil
    default:
        return nil, fmt.Errorf("unknown __temporal_type: %s", typeVal)
    }
}
```

**Use Case:**
- Pass pre-encoded payloads
- Bypass automatic JSON encoding
- Send raw binary data

### 3. Payload Codec System

**File:** `internal/temporalcli/client.go:200-250`

#### Remote Codec

**Configuration:**
```go
type ClientConfigDataConverterCodec struct {
    Endpoint string  // HTTP endpoint
    Auth     string  // Bearer token
}
```

**Request Flow:**
```
Payloads → HTTP POST to Endpoint
        → Headers: Authorization: Bearer <token>
        → Body: {"payloads": [...]}
        → Response: {"payloads": [<encoded>...]}
```

#### Composite Codec

Menggunakan multiple codecs secara berurutan:

```go
type CompositeCodec struct {
    Codecs []PayloadCodec
}

func (c CompositeCodec) Encode(payloads []*Payload) ([]*Payload, error) {
    result := payloads
    for _, codec := range c.Codecs {
        result, err = codec.Encode(result)
        if err != nil {
            return nil, err
        }
    }
    return result, nil
}
```

**Use Case:**
- Chain multiple transformations
- Encryption → Compression
- Custom encodings

---

## Output Formatting System

### 1. Printer Architecture

**File:** `internal/printer/printer.go:1-50`

```go
type Printer struct {
    Output               io.Writer
    JSON                 bool
    JSONL                bool  // JSON Lines (one object per line)
    JSONIndent           string
    JSONPayloadShorthand bool
    FormatTime           func(time.Time) string
    FieldWidths          map[string]int
}
```

**Output Modes:**
- **Text**: Human-readable tables or cards
- **JSON**: Single JSON object with indentation
- **JSONL**: Streaming JSON (one object per line)

### 2. Structured Output Printing

**Fungsi:** `Printer.PrintStructured()`

```go
func (p *Printer) PrintStructured(
    v any,
    opts StructuredOptions,
) error {
    if p.JSON || p.JSONL {
        return p.printJSON(v)
    }

    // Text mode
    if opts.Table != nil {
        return p.printTable(v, opts.Table)
    }
    return p.printCard(v, opts.Card)
}
```

#### JSON Mode

```go
func (p *Printer) printJSON(v any) error {
    // Convert proto messages
    if protoMsg, ok := v.(proto.Message); ok {
        v = protojson.Marshal(protoMsg)
    }

    encoder := json.NewEncoder(p.Output)
    encoder.SetIndent("", p.JSONIndent)

    if p.JSONPayloadShorthand {
        v = convertPayloadsToShorthand(v)
    }

    return encoder.Encode(v)
}
```

**Payload Shorthand:**
```json
// Normal:
{
  "input": {
    "payloads": [
      {
        "metadata": {"encoding": "json/plain"},
        "data": "eyJmb28iOiJiYXIifQ=="
      }
    ]
  }
}

// Shorthand:
{
  "input": {"foo": "bar"}
}
```

#### Table Mode

```go
func (p *Printer) printTable(items any, opts *TableOptions) error {
    table := tablewriter.NewWriter(p.Output)

    // Configure table
    table.SetAutoWrapText(false)
    table.SetAlignment(tablewriter.ALIGN_LEFT)
    table.SetBorder(false)
    table.SetHeaderLine(false)

    // Set column widths
    widths := p.calculateColumnWidths(items, opts.Columns)
    table.SetColWidth(widths)

    // Add headers with color
    headers := make([]string, len(opts.Columns))
    for i, col := range opts.Columns {
        headers[i] = color.New(color.Bold).Sprint(col.Header)
    }
    table.SetHeader(headers)

    // Add rows
    for _, item := range items {
        row := make([]string, len(opts.Columns))
        for i, col := range opts.Columns {
            value := col.ValueGetter(item)
            row[i] = formatValue(value, widths[i])
        }
        table.Append(row)
    }

    table.Render()
    return nil
}
```

#### Card Mode

```go
func (p *Printer) printCard(v any, opts *CardOptions) error {
    // Print field-value pairs vertically
    for _, field := range opts.Fields {
        name := color.New(color.Bold).Sprint(field.Name + ":")
        value := field.ValueGetter(v)

        fmt.Fprintf(p.Output, "%-20s %s\n", name, formatValue(value))
    }
    return nil
}
```

**Example Output:**
```
Workflow ID:         my-workflow-123
Run ID:              abc-def-ghi
Status:              Running
Start Time:          2 hours ago
```

### 3. Time Formatting

**File:** `internal/temporalcli/timestamp.go`

```go
type timeFormat string

const (
    timeFormatRelative timeFormat = "relative"  // "2 hours ago"
    timeFormatISO      timeFormat = "iso"       // "2024-01-15T10:30:00Z"
    timeFormatRaw      timeFormat = "raw"       // Unix timestamp
)

func formatTime(t time.Time, format timeFormat) string {
    switch format {
    case timeFormatRelative:
        return humanize.Time(t)  // "2 hours ago"
    case timeFormatISO:
        return t.Format(time.RFC3339)
    case timeFormatRaw:
        return fmt.Sprint(t.Unix())
    default:
        return t.String()
    }
}
```

### 4. List Mode (Streaming)

**File:** `internal/printer/printer.go:200-250`

```go
func (p *Printer) StartList() {
    if p.JSON {
        fmt.Fprint(p.Output, "[")
        p.inList = true
        p.listItemCount = 0
    }
}

func (p *Printer) PrintStructured(v any, opts StructuredOptions) error {
    if p.inList && p.JSON {
        if p.listItemCount > 0 {
            fmt.Fprint(p.Output, ",\n")
        }
        p.listItemCount++
    }

    // Print item...
}

func (p *Printer) EndList() {
    if p.JSON && p.inList {
        fmt.Fprint(p.Output, "]\n")
        p.inList = false
    }
}
```

**Use Case:**
```go
printer.StartList()
for item := range items {
    printer.PrintStructured(item, opts)
}
printer.EndList()
```

**JSON Output:**
```json
[
  {"id": 1, "name": "foo"},
  {"id": 2, "name": "bar"},
  {"id": 3, "name": "baz"}
]
```

**JSONL Output:**
```json
{"id": 1, "name": "foo"}
{"id": 2, "name": "bar"}
{"id": 3, "name": "baz"}
```

---

## Configuration Management

### 1. Configuration Layers

**Priority Order (highest to lowest):**
1. CLI flags (e.g., `--address localhost:7233`)
2. Environment variables (e.g., `TEMPORAL_ADDRESS=localhost:7233`)
3. Profile-specific config file
4. Default config file
5. Built-in defaults

### 2. Config File Format

**File:** `~/.config/temporalio/temporal.yaml`

```yaml
# Default profile
address: localhost:7233
namespace: default

# Named profiles
profiles:
  prod:
    address: prod.temporal.io:7233
    namespace: production
    tls:
      client_cert_path: /path/to/cert.pem
      client_key_path: /path/to/key.pem
      server_ca_cert_path: /path/to/ca.pem
    api_key: your-api-key

  dev:
    address: localhost:7233
    namespace: dev
```

### 3. Environment Variable Mapping

**File:** `internal/temporalcli/client.go:44-56`

**Prefix:** `TEMPORAL_`

**Examples:**
- `TEMPORAL_ADDRESS` → `address`
- `TEMPORAL_NAMESPACE` → `namespace`
- `TEMPORAL_API_KEY` → `api_key`
- `TEMPORAL_TLS_CERT` → `tls.client_cert_path`
- `TEMPORAL_PROFILE` → Select profile

### 4. Config Commands

**File:** `internal/temporalcli/commands.config.go`

#### Set Configuration

```go
func (c *TemporalConfigSetCommand) run(
    cctx *CommandContext,
    args []string,
) error {
    // Load existing config
    cfg, err := loadConfig(cctx)
    if err != nil {
        return err
    }

    // Set value in config
    if err := cfg.Set(c.Key, c.Value); err != nil {
        return err
    }

    // Save config
    return saveConfig(cctx, cfg)
}
```

**Usage:**
```bash
temporal config set \
    --key tls-cert-path \
    --value /path/to/cert.pem

temporal config set \
    --profile prod \
    --key address \
    --value prod.temporal.io:7233
```

#### Get Configuration

```go
func (c *TemporalConfigGetCommand) run(
    cctx *CommandContext,
    args []string,
) error {
    cfg, err := loadConfig(cctx)
    if err != nil {
        return err
    }

    value, err := cfg.Get(c.Key)
    if err != nil {
        return err
    }

    fmt.Fprintln(cctx.Options.Stdout, value)
    return nil
}
```

---

## Development Server

### 1. Embedded Temporal Server

**File:** `internal/devserver/server.go:1-100`

```go
type Server struct {
    config    *config.Config
    server    *temporal.Server
    uiServer  *ui.Server

    // Ports
    frontendPort      int
    uiPort            int
    metricsPort       int

    // Persistence
    sqliteFile        string
    sqlitePragmas     map[string]string
}
```

### 2. Server Startup Process

**File:** `internal/temporalcli/commands.server.go:50-200`

```go
func (c *TemporalServerStartDevCommand) run(
    cctx *CommandContext,
    args []string,
) error {
    // 1. Determine ports
    frontendPort := c.Port
    if frontendPort == 0 {
        frontendPort = 7233  // Default
    }

    uiPort := c.UiPort
    if uiPort == 0 {
        uiPort = 8233  // Default
    }

    // 2. Setup SQLite database
    dbFile := c.DbFilename
    if dbFile == "" {
        dbFile = "temporal.db"  // Default
    }

    // 3. Create server config
    cfg := &config.Config{
        Global: config.Global{
            Membership: config.Membership{
                MaxJoinDuration:  30 * time.Second,
                BroadcastAddress: c.Ip,
            },
        },
        Persistence: config.Persistence{
            DefaultStore:    "sqlite-default",
            VisibilityStore: "sqlite-visibility",
            DataStores: map[string]config.DataStore{
                "sqlite-default": {
                    SQL: &config.SQL{
                        PluginName:        "sqlite",
                        DatabaseName:      dbFile,
                        ConnectAttributes: c.SqlitePragma,
                    },
                },
                "sqlite-visibility": {
                    SQL: &config.SQL{
                        PluginName:        "sqlite",
                        DatabaseName:      dbFile,
                        ConnectAttributes: c.SqlitePragma,
                    },
                },
            },
        },
        Services: config.Services{
            Frontend: config.Service{
                RPC: config.RPC{
                    GRPCPort: frontendPort,
                },
            },
        },
    }

    // 4. Create Temporal server
    srv, err := temporal.NewServer(
        temporal.WithConfig(cfg),
        temporal.ForDevelopment(),
    )
    if err != nil {
        return err
    }

    // 5. Start Temporal server
    if err := srv.Start(); err != nil {
        return err
    }

    // 6. Create default namespace
    if err := createNamespace(srv.FrontendClient(), c.Namespace); err != nil {
        return err
    }

    // 7. Start UI server
    uiServer := ui.NewServer(ui.ServerOptions{
        Host:                fmt.Sprintf("%s:%d", c.Ip, uiPort),
        TemporalGRPCAddress: fmt.Sprintf("%s:%d", c.Ip, frontendPort),
        EnableUI:            true,
    })

    go uiServer.Start()

    // 8. Print startup info
    fmt.Fprintf(cctx.Options.Stdout,
        "Temporal server started on %s:%d\n", c.Ip, frontendPort)
    fmt.Fprintf(cctx.Options.Stdout,
        "Web UI available at http://%s:%d\n", c.Ip, uiPort)

    // 9. Wait for shutdown signal
    <-cctx.Done()

    // 10. Graceful shutdown
    srv.Stop()

    return nil
}
```

### 3. SQLite Configuration

**Pragmas (performance tuning):**

```go
defaultSQLitePragmas := map[string]string{
    "journal_mode": "WAL",           // Write-Ahead Logging
    "synchronous":  "NORMAL",        // Balance durability vs speed
    "cache_size":   "-64000",        // 64MB cache
    "temp_store":   "MEMORY",        // Temp tables in memory
}
```

**Override via flag:**
```bash
temporal server start-dev \
    --sqlite-pragma journal_mode=DELETE \
    --sqlite-pragma cache_size=-128000
```

### 4. Namespace Creation

**File:** `internal/devserver/server.go:200-250`

```go
func createNamespace(
    client workflowservice.WorkflowServiceClient,
    name string,
) error {
    _, err := client.RegisterNamespace(context.Background(),
        &workflowservice.RegisterNamespaceRequest{
            Namespace:                        name,
            WorkflowExecutionRetentionPeriod: durationpb.New(7 * 24 * time.Hour),
        },
    )

    if err != nil && !isAlreadyExistsError(err) {
        return err
    }

    return nil
}
```

**Default Namespace:** `default`
**Retention Period:** 7 days

---

## Workflow Tracing

### 1. Tracer Architecture

**File:** `internal/tracer/workflow_tracer.go:1-100`

```go
type WorkflowTracer struct {
    client            client.Client
    workflowID        string
    runID             string

    // UI components
    termWriter        *TermWriter
    updateChan        chan WorkflowExecutionUpdate

    // State
    currentState      *ExecutionState
    historyEvents     []*historypb.HistoryEvent

    // Options
    fold              int  // Collapse depth
    concurrency       int  // Parallel activity limit
}
```

### 2. Execution State Tracking

**File:** `internal/tracer/execution_state.go:1-150`

```go
type ExecutionState struct {
    WorkflowExecution *commonpb.WorkflowExecution
    Status            enumspb.WorkflowExecutionStatus

    // Timing
    StartTime         time.Time
    CloseTime         time.Time

    // Tree structure
    Root              *ExecutionNode
}

type ExecutionNode struct {
    Type              ExecutionNodeType  // Workflow, Activity, Timer, etc.
    Name              string
    Status            ExecutionNodeStatus

    // Timing
    StartTime         time.Time
    EndTime           time.Time
    Duration          time.Duration

    // Tree
    Parent            *ExecutionNode
    Children          []*ExecutionNode

    // Event IDs
    InitiatedEventID  int64
    StartedEventID    int64
    CompletedEventID  int64
}
```

### 3. History Event Processing

**File:** `internal/tracer/workflow_tracer.go:200-500`

```go
func (t *WorkflowTracer) processHistoryEvents(
    events []*historypb.HistoryEvent,
) {
    for _, event := range events {
        switch event.EventType {
        case enumspb.EVENT_TYPE_WORKFLOW_EXECUTION_STARTED:
            t.handleWorkflowStarted(event)

        case enumspb.EVENT_TYPE_ACTIVITY_TASK_SCHEDULED:
            t.handleActivityScheduled(event)

        case enumspb.EVENT_TYPE_ACTIVITY_TASK_STARTED:
            t.handleActivityStarted(event)

        case enumspb.EVENT_TYPE_ACTIVITY_TASK_COMPLETED:
            t.handleActivityCompleted(event)

        case enumspb.EVENT_TYPE_ACTIVITY_TASK_FAILED:
            t.handleActivityFailed(event)

        case enumspb.EVENT_TYPE_TIMER_STARTED:
            t.handleTimerStarted(event)

        case enumspb.EVENT_TYPE_TIMER_FIRED:
            t.handleTimerFired(event)

        // ... many more event types
        }
    }
}
```

### 4. Terminal UI Rendering

**File:** `internal/tracer/term_writer.go:1-200`

```go
type TermWriter struct {
    output       io.Writer
    template     *template.Template

    // Terminal state
    lastLineCount int

    // Rendering options
    colors       bool
    compact      bool
}

func (w *TermWriter) Render(state *ExecutionState) error {
    // Clear previous output
    w.clearLines(w.lastLineCount)

    // Render execution tree
    var buf bytes.Buffer
    err := w.template.Execute(&buf, state)
    if err != nil {
        return err
    }

    // Write to output
    output := buf.String()
    w.lastLineCount = strings.Count(output, "\n")

    _, err = io.WriteString(w.output, output)
    return err
}

func (w *TermWriter) clearLines(count int) {
    for i := 0; i < count; i++ {
        // ANSI escape: move up one line and clear it
        fmt.Fprint(w.output, "\033[1A\033[2K")
    }
}
```

### 5. Trace Command Implementation

**File:** `internal/temporalcli/commands.workflow_trace.go:50-200`

```go
func (c *TemporalWorkflowTraceCommand) run(
    cctx *CommandContext,
    args []string,
) error {
    cl, err := c.Parent.ClientOptions.dialClient(cctx)
    if err != nil {
        return err
    }
    defer cl.Close()

    // Create tracer
    tracer := tracer.NewWorkflowTracer(
        cl,
        tracer.WithWorkflowID(c.WorkflowId),
        tracer.WithRunID(c.RunId),
        tracer.WithFold(c.Fold),
        tracer.WithConcurrency(c.Concurrency),
        tracer.WithInterrupts(os.Interrupt),
    )

    // Start tracing
    if err := tracer.Start(cctx); err != nil {
        return err
    }

    // Wait for completion or interrupt
    <-tracer.Done()

    return tracer.Error()
}
```

**Example Output:**
```
Workflow: my-workflow (Running)
├─ Activity: process-data (Completed) [2.3s]
├─ Timer: wait-5s (Fired) [5.0s]
├─ Activity: send-email (Running) [0.5s]
└─ Child Workflow: sub-workflow (Scheduled)
   ├─ Activity: fetch-data (Completed) [1.2s]
   └─ Activity: transform-data (Running) [0.8s]
```

---

## Kesimpulan

Temporal CLI menggunakan arsitektur yang modular dan well-structured dengan beberapa komponen kunci:

1. **Code Generation**: YAML-driven command definitions untuk mengurangi boilerplate
2. **Layered Configuration**: Multiple sources dengan clear priority
3. **Flexible Output**: Multiple format (text, JSON, JSONL) dengan formatting options
4. **Robust Client Management**: TLS support, codec integration, interceptors
5. **Development Tools**: Embedded server dan workflow tracing untuk debugging

**Key Design Decisions:**
- Cobra framework untuk CLI structure
- Context-based cancellation untuk graceful shutdown
- Composite pattern untuk data converters dan codecs
- Template-based rendering untuk terminal UI
- gRPC interceptors untuk cross-cutting concerns

**Critical Code Paths:**
- `client.go:25-300` - Client connection management
- `commands.go:100-200` - Command context initialization
- `printer.go:1-250` - Output formatting
- `workflow_tracer.go:1-500` - Real-time workflow visualization
