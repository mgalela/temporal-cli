# Panduan Pengguna Temporal CLI

## Daftar Isi

1. [Pengenalan](#pengenalan)
2. [Instalasi](#instalasi)
3. [Konfigurasi](#konfigurasi)
4. [Command Dasar](#command-dasar)
5. [Workflow Management](#workflow-management)
6. [Activity Management](#activity-management)
7. [Schedule Management](#schedule-management)
8. [Operator Commands](#operator-commands)
9. [Development Server](#development-server)
10. [Tips dan Best Practices](#tips-dan-best-practices)

---

## Pengenalan

Temporal CLI adalah command-line interface tool untuk mengelola dan berinteraksi dengan Temporal workflows, activities, schedules, dan cluster operations.

**Fitur Utama:**
- ✅ Workflow execution dan monitoring
- ✅ Activity management
- ✅ Schedule creation dan management
- ✅ Namespace dan cluster operations
- ✅ Local development server dengan UI
- ✅ Real-time workflow tracing
- ✅ Batch operations
- ✅ Multiple output formats (text, JSON, JSONL)

**Prasyarat:**
- Temporal server (dapat menggunakan `temporal server start-dev` untuk development)
- (Opsional) Temporal Cloud account untuk production

---

## Instalasi

### Via Homebrew (macOS/Linux)

```bash
brew install temporal
```

### Via Download Manual

#### Linux (amd64)
```bash
curl -L https://temporal.download/cli/archive/latest?platform=linux&arch=amd64 -o temporal.tar.gz
tar -xzf temporal.tar.gz
sudo mv temporal /usr/local/bin/
```

#### Linux (arm64)
```bash
curl -L https://temporal.download/cli/archive/latest?platform=linux&arch=arm64 -o temporal.tar.gz
tar -xzf temporal.tar.gz
sudo mv temporal /usr/local/bin/
```

#### macOS (Apple Silicon)
```bash
curl -L https://temporal.download/cli/archive/latest?platform=darwin&arch=arm64 -o temporal.tar.gz
tar -xzf temporal.tar.gz
sudo mv temporal /usr/local/bin/
```

#### macOS (Intel)
```bash
curl -L https://temporal.download/cli/archive/latest?platform=darwin&arch=amd64 -o temporal.tar.gz
tar -xzf temporal.tar.gz
sudo mv temporal /usr/local/bin/
```

#### Windows (amd64)
```powershell
# Download dari browser atau gunakan curl
curl -L https://temporal.download/cli/archive/latest?platform=windows&arch=amd64 -o temporal.zip
# Extract dan tambahkan ke PATH
```

### Via Docker

```bash
# Pull image
docker pull temporalio/temporal:latest

# Verify installation
docker run --rm temporalio/temporal --version

# Run dengan port forwarding
docker run --rm -p 7233:7233 -p 8233:8233 \
    temporalio/temporal server start-dev --ip 0.0.0.0
```

### Build dari Source

```bash
# Install Go 1.21+
# Clone repository
git clone https://github.com/temporalio/cli.git
cd cli

# Build
go build ./cmd/temporal

# Verify
./temporal --version
```

### Verifikasi Instalasi

```bash
temporal --version
# Output: temporal version 0.13.0 (atau versi terbaru)

temporal --help
# Output: Daftar command yang tersedia
```

---

## Konfigurasi

### 1. Environment Variables

Temporal CLI mendukung konfigurasi via environment variables dengan prefix `TEMPORAL_`:

```bash
# Basic connection
export TEMPORAL_ADDRESS=localhost:7233
export TEMPORAL_NAMESPACE=default

# TLS Configuration
export TEMPORAL_TLS_CERT=/path/to/client-cert.pem
export TEMPORAL_TLS_KEY=/path/to/client-key.pem
export TEMPORAL_TLS_CA=/path/to/ca-cert.pem

# API Key (untuk Temporal Cloud)
export TEMPORAL_API_KEY=your-api-key-here

# Profile selection
export TEMPORAL_PROFILE=production
```

### 2. Config File

**Lokasi Default:** `~/.config/temporalio/temporal.yaml`

**Format YAML:**

```yaml
# Default configuration
address: localhost:7233
namespace: default

# Named profiles
profiles:
  # Production environment
  production:
    address: prod.temporal.io:7233
    namespace: production
    api_key: ${TEMPORAL_PROD_API_KEY}
    tls:
      client_cert_path: /etc/temporal/certs/prod-cert.pem
      client_key_path: /etc/temporal/certs/prod-key.pem
      server_ca_cert_path: /etc/temporal/certs/ca.pem
      server_name: prod.temporal.io

  # Staging environment
  staging:
    address: staging.temporal.io:7233
    namespace: staging
    tls:
      client_cert_path: /etc/temporal/certs/staging-cert.pem
      client_key_path: /etc/temporal/certs/staging-key.pem

  # Local development
  local:
    address: localhost:7233
    namespace: default

  # Temporal Cloud
  cloud:
    address: your-namespace.tmprl.cloud:7233
    namespace: your-namespace.account-id
    api_key: ${TEMPORAL_CLOUD_API_KEY}
    tls:
      server_ca_cert_path: /path/to/temporal-cloud-ca.pem
```

### 3. Config Commands

#### Set Configuration

```bash
# Set default address
temporal config set \
    --key address \
    --value localhost:7233

# Set configuration untuk profile tertentu
temporal config set \
    --profile production \
    --key address \
    --value prod.temporal.io:7233

# Set TLS certificate path
temporal config set \
    --profile production \
    --key tls-cert-path \
    --value /path/to/cert.pem
```

#### Get Configuration

```bash
# Get default address
temporal config get --key address

# Get dari profile tertentu
temporal config get \
    --profile production \
    --key address
```

#### List All Configuration

```bash
# List semua config
temporal config list

# List config untuk profile tertentu
temporal config list --profile production
```

#### Delete Configuration

```bash
# Delete specific key
temporal config delete --key address

# Delete entire profile
temporal config delete-profile --profile staging
```

### 4. Priority Order

Konfigurasi di-apply dengan priority order berikut (highest to lowest):

1. **CLI flags** (e.g., `--address localhost:7233`)
2. **Environment variables** (e.g., `TEMPORAL_ADDRESS=localhost:7233`)
3. **Profile config** (via `--profile` flag)
4. **Default config** (dari config file)
5. **Built-in defaults**

**Contoh:**

```bash
# Config file: address = prod.temporal.io:7233
# Environment: TEMPORAL_ADDRESS=staging.temporal.io:7233
# Flag: --address localhost:7233

temporal workflow list --address localhost:7233
# Akan connect ke localhost:7233 (CLI flag wins)

temporal workflow list
# Akan connect ke staging.temporal.io:7233 (env var wins)
```

### 5. Multiple Profile Usage

```bash
# Use production profile
temporal workflow list --profile production

# Use staging profile
temporal workflow list --profile staging

# Switch profile via env var
export TEMPORAL_PROFILE=production
temporal workflow list  # Uses production profile
```

---

## Command Dasar

### 1. Global Flags

Setiap command mendukung global flags berikut:

```bash
--address string          # Server address (default "localhost:7233")
--namespace string        # Namespace (default "default")
--api-key string          # API key untuk authentication
--tls                     # Enable TLS
--tls-cert-path string    # Client certificate path
--tls-key-path string     # Client key path
--tls-ca-path string      # CA certificate path
--tls-server-name string  # Server name untuk TLS verification
--profile string          # Config profile name
--output string           # Output format: text, json, jsonl
--time-format string      # Time format: relative, iso, raw
--color string            # Color output: auto, always, never
```

### 2. Help System

```bash
# Global help
temporal --help

# Command help
temporal workflow --help

# Subcommand help
temporal workflow execute --help
```

### 3. Output Formats

#### Text Format (Default)

```bash
temporal workflow list --namespace default

# Output (table):
WORKFLOW ID          TYPE                STATUS    START TIME
my-workflow-1        MyWorkflowType      Running   2 hours ago
my-workflow-2        MyWorkflowType      Completed 1 day ago
```

#### JSON Format

```bash
temporal workflow list --namespace default --output json

# Output (pretty JSON):
{
  "executions": [
    {
      "execution": {
        "workflowId": "my-workflow-1",
        "runId": "abc-123"
      },
      "type": {
        "name": "MyWorkflowType"
      },
      "status": "WORKFLOW_EXECUTION_STATUS_RUNNING",
      "startTime": "2024-01-15T10:30:00Z"
    }
  ]
}
```

#### JSONL Format (JSON Lines)

```bash
temporal workflow list --namespace default --output jsonl

# Output (one JSON object per line):
{"workflowId":"my-workflow-1","type":"MyWorkflowType","status":"Running"}
{"workflowId":"my-workflow-2","type":"MyWorkflowType","status":"Completed"}
```

### 4. Time Formats

```bash
# Relative time (default): "2 hours ago", "5 minutes ago"
temporal workflow list --time-format relative

# ISO 8601: "2024-01-15T10:30:00Z"
temporal workflow list --time-format iso

# Unix timestamp: "1705318200"
temporal workflow list --time-format raw
```

---

## Workflow Management

### 1. Start Workflow

```bash
# Basic start
temporal workflow start \
    --workflow-id my-workflow-123 \
    --type MyWorkflowType \
    --task-queue my-task-queue

# With input
temporal workflow start \
    --workflow-id my-workflow-123 \
    --type MyWorkflowType \
    --task-queue my-task-queue \
    --input '{"name": "John", "age": 30}'

# With multiple inputs
temporal workflow start \
    --workflow-id order-processing-456 \
    --type ProcessOrderWorkflow \
    --task-queue orders \
    --input '{"orderId": "456"}' \
    --input '{"priority": "high"}'

# With workflow execution timeout
temporal workflow start \
    --workflow-id my-workflow-123 \
    --type MyWorkflowType \
    --task-queue my-task-queue \
    --execution-timeout 3600s

# With workflow run timeout
temporal workflow start \
    --workflow-id my-workflow-123 \
    --type MyWorkflowType \
    --task-queue my-task-queue \
    --run-timeout 1800s

# With cron schedule
temporal workflow start \
    --workflow-id daily-report \
    --type DailyReportWorkflow \
    --task-queue reports \
    --cron "0 9 * * *"

# With search attributes
temporal workflow start \
    --workflow-id my-workflow-123 \
    --type MyWorkflowType \
    --task-queue my-task-queue \
    --search-attribute CustomerId=456 \
    --search-attribute Environment=production
```

### 2. Execute Workflow (Start and Wait)

```bash
# Execute dan tunggu hasil
temporal workflow execute \
    --workflow-id my-workflow-123 \
    --type MyWorkflowType \
    --task-queue my-task-queue \
    --input '{"data": "value"}'

# Output:
# Workflow completed
# Result: {"status": "success", "message": "Processing complete"}

# Execute dengan timeout
temporal workflow execute \
    --workflow-id my-workflow-123 \
    --type MyWorkflowType \
    --task-queue my-task-queue \
    --execution-timeout 300s
```

### 3. List Workflows

```bash
# List semua workflows
temporal workflow list

# Filter by status
temporal workflow list \
    --query 'ExecutionStatus = "Running"'

# Filter by workflow type
temporal workflow list \
    --query 'WorkflowType = "MyWorkflowType"'

# Complex query
temporal workflow list \
    --query 'WorkflowType = "MyWorkflowType" AND ExecutionStatus = "Running"'

# Filter by custom search attribute
temporal workflow list \
    --query 'CustomerId = 456'

# List dengan pagination
temporal workflow list --limit 50

# List dengan time range
temporal workflow list \
    --query 'StartTime > "2024-01-01T00:00:00Z"'
```

### 4. Describe Workflow

```bash
# Get workflow details
temporal workflow describe \
    --workflow-id my-workflow-123

# Get specific run
temporal workflow describe \
    --workflow-id my-workflow-123 \
    --run-id abc-def-123

# Output format JSON
temporal workflow describe \
    --workflow-id my-workflow-123 \
    --output json
```

### 5. Cancel Workflow

```bash
# Cancel workflow
temporal workflow cancel \
    --workflow-id my-workflow-123

# Cancel dengan reason
temporal workflow cancel \
    --workflow-id my-workflow-123 \
    --reason "User requested cancellation"

# Cancel specific run
temporal workflow cancel \
    --workflow-id my-workflow-123 \
    --run-id abc-def-123
```

### 6. Terminate Workflow

```bash
# Terminate (force stop)
temporal workflow terminate \
    --workflow-id my-workflow-123

# Terminate dengan reason
temporal workflow terminate \
    --workflow-id my-workflow-123 \
    --reason "Emergency shutdown"

# Terminate specific run
temporal workflow terminate \
    --workflow-id my-workflow-123 \
    --run-id abc-def-123
```

### 7. Delete Workflow

```bash
# Delete workflow (removes history)
temporal workflow delete \
    --workflow-id my-workflow-123

# Delete specific run
temporal workflow delete \
    --workflow-id my-workflow-123 \
    --run-id abc-def-123
```

### 8. Query Workflow

```bash
# Query workflow state
temporal workflow query \
    --workflow-id my-workflow-123 \
    --type get-status

# Query dengan arguments
temporal workflow query \
    --workflow-id my-workflow-123 \
    --type get-item \
    --input '{"itemId": "456"}'
```

### 9. Signal Workflow

```bash
# Send signal
temporal workflow signal \
    --workflow-id my-workflow-123 \
    --name process-order

# Signal dengan data
temporal workflow signal \
    --workflow-id my-workflow-123 \
    --name update-status \
    --input '{"status": "processing", "updatedBy": "admin"}'
```

### 10. Update Workflow

```bash
# Send update (with response)
temporal workflow update \
    --workflow-id my-workflow-123 \
    --name set-config \
    --input '{"maxRetries": 5}'

# Update dengan wait policy
temporal workflow update \
    --workflow-id my-workflow-123 \
    --name set-priority \
    --input '{"priority": "high"}' \
    --wait-policy Completed
```

### 11. Reset Workflow

```bash
# Reset ke specific event
temporal workflow reset \
    --workflow-id my-workflow-123 \
    --event-id 10

# Reset dengan reason
temporal workflow reset \
    --workflow-id my-workflow-123 \
    --event-id 10 \
    --reason "Reprocess due to data correction"

# Reset to last workflow task
temporal workflow reset \
    --workflow-id my-workflow-123 \
    --reapply-type LastWorkflowTask
```

### 12. Workflow Trace (Real-time Visualization)

```bash
# Trace workflow execution
temporal workflow trace \
    --workflow-id my-workflow-123

# Output (real-time updates):
# Workflow: my-workflow-123 (Running)
# ├─ Activity: fetch-data (Completed) [2.3s]
# ├─ Timer: wait-5s (Fired) [5.0s]
# ├─ Activity: process-data (Running) [1.2s]
# └─ Child Workflow: sub-workflow (Running)
#    ├─ Activity: validate (Completed) [0.8s]
#    └─ Activity: save (Running) [0.3s]

# Trace dengan fold depth
temporal workflow trace \
    --workflow-id my-workflow-123 \
    --fold 2

# Trace dengan concurrency limit
temporal workflow trace \
    --workflow-id my-workflow-123 \
    --concurrency 10
```

### 13. View Workflow History

```bash
# View event history
temporal workflow view \
    --workflow-id my-workflow-123

# View dengan follow mode (real-time)
temporal workflow view \
    --workflow-id my-workflow-123 \
    --follow

# View specific event types
temporal workflow view \
    --workflow-id my-workflow-123 \
    --event-type ActivityTaskScheduled,ActivityTaskCompleted

# View dengan output JSON
temporal workflow view \
    --workflow-id my-workflow-123 \
    --output json
```

---

## Activity Management

### 1. Complete Activity

```bash
# Complete activity by task token
temporal activity complete \
    --task-token <base64-token> \
    --result '{"status": "success"}'

# Complete via workflow and activity ID
temporal activity complete \
    --workflow-id my-workflow-123 \
    --activity-id my-activity-1 \
    --result '{"count": 42}'
```

### 2. Fail Activity

```bash
# Fail activity
temporal activity fail \
    --task-token <base64-token> \
    --reason "Connection timeout" \
    --detail '{"error": "ERR_TIMEOUT", "host": "db.example.com"}'

# Fail via workflow and activity ID
temporal activity fail \
    --workflow-id my-workflow-123 \
    --activity-id my-activity-1 \
    --reason "Validation failed"
```

### 3. Pause/Resume Activity

```bash
# Pause activities untuk workflow
temporal activity pause \
    --workflow-id my-workflow-123

# Resume activities
temporal activity unpause \
    --workflow-id my-workflow-123
```

---

## Schedule Management

### 1. Create Schedule

```bash
# Create basic schedule
temporal schedule create \
    --schedule-id daily-cleanup \
    --interval 24h \
    --workflow-id cleanup-workflow \
    --type CleanupWorkflow \
    --task-queue maintenance

# Create dengan cron expression
temporal schedule create \
    --schedule-id business-hours-report \
    --cron "0 9 * * 1-5" \
    --workflow-id report-workflow \
    --type BusinessHoursReport \
    --task-queue reports

# Create dengan time range
temporal schedule create \
    --schedule-id limited-schedule \
    --interval 1h \
    --start-time "2024-06-01T00:00:00Z" \
    --end-time "2024-12-31T23:59:59Z" \
    --workflow-id scheduled-task \
    --type ScheduledTask \
    --task-queue tasks

# Create dengan overlap policy
temporal schedule create \
    --schedule-id no-overlap-schedule \
    --interval 30m \
    --overlap-policy Skip \
    --workflow-id data-sync \
    --type DataSyncWorkflow \
    --task-queue sync

# Create dengan calendar spec
temporal schedule create \
    --schedule-id month-end-report \
    --calendar '{"dayOfMonth": [28,29,30,31]}' \
    --workflow-id month-end-report \
    --type MonthEndReport \
    --task-queue reports
```

### 2. List Schedules

```bash
# List all schedules
temporal schedule list

# List dengan long format
temporal schedule list --output json
```

### 3. Describe Schedule

```bash
# Get schedule details
temporal schedule describe \
    --schedule-id daily-cleanup

# Output includes:
# - Schedule spec (cron/interval)
# - Workflow settings
# - Recent actions
# - Next execution time
```

### 4. Update Schedule

```bash
# Update schedule spec
temporal schedule update \
    --schedule-id daily-cleanup \
    --interval 12h

# Update workflow type
temporal schedule update \
    --schedule-id daily-cleanup \
    --type NewCleanupWorkflow

# Update cron expression
temporal schedule update \
    --schedule-id business-report \
    --cron "0 10 * * 1-5"
```

### 5. Pause/Resume Schedule

```bash
# Pause schedule
temporal schedule pause \
    --schedule-id daily-cleanup \
    --reason "Maintenance window"

# Resume schedule
temporal schedule resume \
    --schedule-id daily-cleanup \
    --reason "Maintenance complete"

# Toggle pause state
temporal schedule toggle \
    --schedule-id daily-cleanup
```

### 6. Delete Schedule

```bash
# Delete schedule
temporal schedule delete \
    --schedule-id daily-cleanup
```

### 7. Backfill Schedule

```bash
# Run schedule for past time range
temporal schedule backfill \
    --schedule-id daily-cleanup \
    --start-time "2024-01-01T00:00:00Z" \
    --end-time "2024-01-31T23:59:59Z"

# Backfill dengan overlap policy
temporal schedule backfill \
    --schedule-id data-import \
    --start-time "2024-01-01T00:00:00Z" \
    --end-time "2024-01-07T23:59:59Z" \
    --overlap-policy AllowAll
```

---

## Operator Commands

### 1. Namespace Operations

#### Create Namespace

```bash
# Create namespace
temporal operator namespace create \
    --namespace production \
    --retention 30d \
    --description "Production environment"

# Create dengan search attributes
temporal operator namespace create \
    --namespace staging \
    --retention 7d \
    --search-attribute CustomerId=Int \
    --search-attribute Environment=Keyword
```

#### Update Namespace

```bash
# Update retention
temporal operator namespace update \
    --namespace production \
    --retention 90d

# Update description
temporal operator namespace update \
    --namespace production \
    --description "Production environment - updated"
```

#### Describe Namespace

```bash
# Get namespace details
temporal operator namespace describe \
    --namespace production

# Output includes:
# - Namespace info
# - Retention period
# - Search attributes
# - Cluster replication config
```

#### List Namespaces

```bash
# List all namespaces
temporal operator namespace list

# Output (table):
# NAME          STATUS    RETENTION
# default       Active    7 days
# production    Active    30 days
# staging       Active    7 days
```

#### Delete Namespace

```bash
# Delete namespace
temporal operator namespace delete \
    --namespace old-namespace

# ⚠️ Warning: Ini akan menghapus semua workflows di namespace!
```

### 2. Cluster Operations

#### Describe Cluster

```bash
# Get cluster info
temporal operator cluster describe

# Get detailed cluster info
temporal operator cluster describe --detail

# Output includes:
# - Cluster name
# - History shard count
# - Server version
# - Persistence info
```

#### Health Check

```bash
# Check cluster health
temporal operator cluster health

# Output:
# Cluster is healthy
# - Frontend: healthy
# - History: healthy
# - Matching: healthy
# - Worker: healthy
```

### 3. Search Attribute Operations

#### List Search Attributes

```bash
# List all search attributes
temporal operator search-attribute list

# Output:
# NAME                TYPE        NAMESPACE
# WorkflowId          Keyword     default
# WorkflowType        Keyword     default
# CustomerId          Int         default
# OrderAmount         Double      default
# Environment         Keyword     default
```

#### Create Search Attribute

```bash
# Create custom search attribute
temporal operator search-attribute create \
    --namespace production \
    --name CustomerId \
    --type Int

# Create multiple
temporal operator search-attribute create \
    --namespace production \
    --name Environment \
    --type Keyword

# Available types:
# - Text (full-text search)
# - Keyword (exact match)
# - Int
# - Double
# - Bool
# - Datetime
# - KeywordList
```

#### Remove Search Attribute

```bash
# Remove search attribute
temporal operator search-attribute remove \
    --namespace production \
    --name OldAttribute
```

### 4. Task Queue Operations

#### Describe Task Queue

```bash
# Get task queue info
temporal taskqueue describe \
    --task-queue my-task-queue

# Output includes:
# - Pollers count
# - Task queue type
# - Backlog size
# - Tasks per second
```

#### Get Build ID

```bash
# Get build ID for task queue
temporal taskqueue get-build-id \
    --task-queue my-task-queue

# Output:
# Build ID: v1.2.3
```

#### Update Build IDs

```bash
# Add build ID
temporal taskqueue update-build-ids add \
    --task-queue my-task-queue \
    --build-id v1.2.4

# Make build ID default
temporal taskqueue update-build-ids add \
    --task-queue my-task-queue \
    --build-id v1.2.4 \
    --set-default

# Promote build ID
temporal taskqueue update-build-ids promote \
    --task-queue my-task-queue \
    --build-id v1.2.4
```

---

## Development Server

### 1. Start Development Server

```bash
# Start dengan default settings
temporal server start-dev

# Output:
# Temporal server started on localhost:7233
# Web UI available at http://localhost:8233

# Start dengan custom ports
temporal server start-dev \
    --port 7234 \
    --ui-port 8234

# Start dengan custom database
temporal server start-dev \
    --db-filename /path/to/temporal.db

# Start dengan custom namespace
temporal server start-dev \
    --namespace myapp

# Start dengan multiple namespaces
temporal server start-dev \
    --namespace dev \
    --namespace test \
    --namespace staging

# Start dengan custom IP (untuk Docker)
temporal server start-dev \
    --ip 0.0.0.0 \
    --port 7233 \
    --ui-port 8233

# Start dengan SQLite pragmas
temporal server start-dev \
    --sqlite-pragma journal_mode=WAL \
    --sqlite-pragma synchronous=NORMAL

# Disable UI
temporal server start-dev --headless
```

### 2. Server Features

**Default Configuration:**
- **Server Port:** 7233
- **UI Port:** 8233
- **Database:** SQLite (in-memory atau file-based)
- **Default Namespace:** `default`
- **Retention:** 7 days

**Included Services:**
- ✅ Frontend service
- ✅ History service
- ✅ Matching service
- ✅ Worker service
- ✅ Temporal Web UI
- ✅ Metrics endpoint

### 3. Accessing Web UI

```bash
# Start server
temporal server start-dev

# Open browser ke:
# http://localhost:8233

# UI Features:
# - Workflow list dan search
# - Workflow execution details
# - Event history viewer
# - Query/Signal workflow
# - Namespace management
# - Task queue monitoring
```

### 4. Development Workflow

```bash
# Terminal 1: Start server
temporal server start-dev

# Terminal 2: Run worker
go run ./worker

# Terminal 3: Execute workflow
temporal workflow execute \
    --workflow-id test-123 \
    --type MyWorkflow \
    --task-queue my-tasks \
    --input '{"test": true}'

# Terminal 4: Monitor
temporal workflow trace --workflow-id test-123
```

---

## Tips dan Best Practices

### 1. Workflow ID Management

```bash
# Gunakan descriptive IDs
temporal workflow start \
    --workflow-id "order-${ORDER_ID}-${TIMESTAMP}" \
    --type ProcessOrder \
    --task-queue orders

# Gunakan UUID untuk uniqueness
WORKFLOW_ID="workflow-$(uuidgen)"
temporal workflow start \
    --workflow-id "${WORKFLOW_ID}" \
    --type MyWorkflow \
    --task-queue tasks
```

### 2. Search Attributes Best Practices

```bash
# Index critical business fields
temporal operator search-attribute create \
    --namespace production \
    --name CustomerId \
    --type Int

temporal operator search-attribute create \
    --namespace production \
    --name OrderStatus \
    --type Keyword

# Use dalam workflow start
temporal workflow start \
    --workflow-id order-123 \
    --type ProcessOrder \
    --task-queue orders \
    --search-attribute CustomerId=456 \
    --search-attribute OrderStatus=pending

# Query menggunakan search attributes
temporal workflow list \
    --query 'CustomerId = 456 AND OrderStatus = "pending"'
```

### 3. Error Handling

```bash
# Gunakan workflow trace untuk debugging
temporal workflow trace --workflow-id problematic-workflow

# View detailed history
temporal workflow view \
    --workflow-id problematic-workflow \
    --output json | jq .

# Query workflow state
temporal workflow query \
    --workflow-id problematic-workflow \
    --type __stack_trace
```

### 4. Batch Operations

```bash
# Terminate multiple workflows
temporal batch terminate \
    --query 'WorkflowType = "OldWorkflow"' \
    --reason "Migrating to new version"

# Cancel workflows in batch
temporal batch cancel \
    --query 'ExecutionStatus = "Running" AND WorkflowType = "DataSync"' \
    --reason "Data sync paused"
```

### 5. Monitoring dan Observability

```bash
# List running workflows
temporal workflow list \
    --query 'ExecutionStatus = "Running"' \
    --output jsonl | wc -l

# Get workflow counts by type
temporal workflow list --output json | \
    jq -r '.executions[].type.name' | \
    sort | uniq -c

# Monitor task queue health
temporal taskqueue describe \
    --task-queue critical-tasks \
    --output json | \
    jq '{pollers: .pollers, backlog: .taskQueueStatus.backlogCountHint}'
```

### 6. Configuration Management

```bash
# Development
export TEMPORAL_PROFILE=local
temporal workflow list

# Staging
export TEMPORAL_PROFILE=staging
temporal workflow list

# Production (dengan extra verification)
export TEMPORAL_PROFILE=production
temporal workflow list --query 'ExecutionStatus = "Running"'

# Atau gunakan flag
temporal workflow list --profile production
```

### 7. Scripting dan Automation

```bash
#!/bin/bash
# deploy-workflow.sh

WORKFLOW_ID="deploy-${VERSION}-$(date +%s)"

# Start workflow
temporal workflow execute \
    --workflow-id "${WORKFLOW_ID}" \
    --type DeploymentWorkflow \
    --task-queue deployments \
    --input "{\"version\": \"${VERSION}\", \"environment\": \"${ENV}\"}" \
    --output json > /tmp/result.json

# Check result
if jq -e '.status == "success"' /tmp/result.json > /dev/null; then
    echo "✅ Deployment successful"
    exit 0
else
    echo "❌ Deployment failed"
    cat /tmp/result.json
    exit 1
fi
```

### 8. Performance Tuning

```bash
# Use JSONL untuk large result sets
temporal workflow list \
    --query 'StartTime > "2024-01-01T00:00:00Z"' \
    --output jsonl > workflows.jsonl

# Process streaming
cat workflows.jsonl | while read line; do
    echo "$line" | jq '.execution.workflowId'
done

# Limit results untuk pagination
temporal workflow list --limit 100
```

### 9. Security Best Practices

```bash
# Use TLS untuk production
temporal workflow list \
    --address prod.temporal.io:7233 \
    --tls \
    --tls-cert-path /etc/certs/client.pem \
    --tls-key-path /etc/certs/client-key.pem \
    --tls-ca-path /etc/certs/ca.pem

# Use API keys untuk Temporal Cloud
temporal workflow list \
    --address namespace.tmprl.cloud:7233 \
    --namespace namespace.account-id \
    --api-key "${TEMPORAL_API_KEY}"

# Jangan hardcode credentials
# ❌ BAD:
temporal workflow start --api-key abc123...

# ✅ GOOD:
export TEMPORAL_API_KEY=$(cat /secure/location/api-key)
temporal workflow start
```

### 10. Debugging Workflows

```bash
# Real-time tracing
temporal workflow trace \
    --workflow-id debug-workflow-123 \
    --fold 0

# View event history dengan filtering
temporal workflow view \
    --workflow-id debug-workflow-123 \
    --event-type ActivityTaskFailed,WorkflowTaskFailed

# Query untuk custom state
temporal workflow query \
    --workflow-id debug-workflow-123 \
    --type get-debug-info \
    --output json | jq .

# Check workflow stack trace
temporal workflow query \
    --workflow-id debug-workflow-123 \
    --type __stack_trace
```

---

## Kesimpulan

Temporal CLI menyediakan command-line interface yang powerful untuk mengelola Temporal workflows dan operations. Dengan memahami command-command dasar dan best practices, Anda dapat:

✅ Menjalankan dan memonitor workflows secara efisien
✅ Mengelola schedules untuk recurring tasks
✅ Melakukan batch operations pada workflows
✅ Mengoperasikan cluster dan namespace
✅ Debug workflows dengan real-time tracing
✅ Mengautomasi deployment dan operations

**Resources Tambahan:**
- Documentation: https://docs.temporal.io/cli
- GitHub: https://github.com/temporalio/cli
- Community: https://community.temporal.io
