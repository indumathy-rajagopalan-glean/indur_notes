# `.claude/agents/` System Guide

## Overview

This guide provides a comprehensive deep dive into System 2: the **Claude Code/Desktop/Cursor agent system** that uses:
- **Agent definitions** in `.claude/agents/*.md` files
- **MCP servers** configured in `python_scio/scripts/agents/setup/mcp.json`
- **Python tools** in `python_scio/scripts/agents/tools/` and `servers/`

---

## Table of Contents

1. [Agent File Structure](#1-agent-file-structure)
2. [MCP Server Architecture](#2-mcp-server-architecture)
3. [Tool Discovery and Invocation](#3-tool-discovery-and-invocation)
4. [Real-World Workflow Example](#4-real-world-workflow-example)
5. [Setup Process](#5-setup-process)
6. [Agent Composition](#6-agent-composition)
7. [Key Differences from Other Systems](#7-key-differences-from-other-systems)
8. [Creating a New Agent](#8-creating-a-new-agent)

---

## 1. Agent File Structure

### Anatomy of an Agent Definition

Every agent file in `.claude/agents/` follows this structure:

```markdown
---
name: error-log-fetcher
description: |
  This agent should be used PROACTIVELY whenever...
  <example>...</example>
tools: Task, Bash, mcp__glean-internal__google_fetch_logs_from_link
model: sonnet
color: purple
---

<role>
You are the Error Log Fetcher Agent...
</role>

<instructions>
## STEP 1: Do something
## STEP 2: Do something else
</instructions>
```

### YAML Frontmatter Fields

| Field | Purpose | Example Values |
|-------|---------|----------------|
| `name` | Unique agent identifier | `error-log-fetcher`, `deploy-triage` |
| `description` | When to use (with `<example>` tags) | Rich text with usage examples |
| `tools` | Available tools | `Task`, `Bash`, `mcp__glean-internal__*` |
| `model` | LLM model to use | `opus`, `sonnet`, `haiku` |
| `color` | UI color indicator | `purple`, `orange`, `green` |

### Built-in Tools

These tools are **always available** (no MCP needed):

| Tool | Purpose |
|------|---------|
| `Task` | Execute tasks |
| `Bash` | Run shell commands |
| `Read` / `Write` | File I/O |
| `Edit` / `MultiEdit` | File editing |
| `Grep` / `Glob` | Search |
| `TodoWrite` | Task tracking |
| `WebFetch` | HTTP requests |
| `ListMcpResourcesTool` | List available MCP resources |
| `ReadMcpResourceTool` | Read MCP resource content |

### MCP Tool Naming Convention

MCP tools follow: `mcp__{server_name}__{tool_name}`

**Example:**
```
mcp__glean-internal__google_fetch_logs_for_k8s_pods
     ↑                ↑
  server name      tool function name
```

Maps to:
- **Server**: `glean-internal` (defined in `mcp.json`)
- **Function**: `google_fetch_logs_for_k8s_pods` (in `manifest.py`)

---

## 2. MCP Server Architecture

### MCP Configuration File

Location: `python_scio/scripts/agents/setup/mcp.json`

```json
{
  "mcpServers": {
    "glean-internal": {
      "command": "${SCIO_ROOT}/.agentvenv/bin/fastmcp",
      "args": [
        "run",
        "${SCIO_ROOT}/python_scio/scripts/agents/servers/glean_internal_mcp/manifest.py"
      ],
      "cwd": "${SCIO_ROOT}",
      "env": {
        "PYTHONPATH": "${SCIO_ROOT}/python_scio/scripts/agents"
      }
    },
    "glean-sre": {
      "command": "${SCIO_ROOT}/.agentvenv/bin/fastmcp",
      "args": [
        "run",
        "${SCIO_ROOT}/python_scio/scripts/agents/servers/glean_sre_mcp/sre_analysis.py"
      ],
      "cwd": "${SCIO_ROOT}",
      "env": {
        "PYTHONPATH": "${SCIO_ROOT}/python_scio/scripts/agents"
      }
    },
    "external-slack": {
      "command": "${SCIO_ROOT}/.agentvenv/bin/fastmcp",
      "args": [
        "run",
        "${SCIO_ROOT}/python_scio/scripts/agents/tools/slack/slack.py"
      ],
      "cwd": "${SCIO_ROOT}",
      "env": {
        "PYTHONPATH": "${SCIO_ROOT}/python_scio/scripts/agents",
        "SLACK_XOXC_TOKEN": "",
        "SLACK_XOXD_TOKEN": ""
      }
    }
  }
}
```

### MCP Server Lifecycle

```
┌──────────────────────────────────────────────────────────────┐
│  1. User invokes agent in Cursor/Claude Code                │
└──────────────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────────┐
│  2. IDE reads agent definition from .claude/agents/          │
│     - Parses YAML frontmatter                                │
│     - Extracts tool list                                     │
│     - Loads instructions                                     │
└──────────────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────────┐
│  3. For each MCP tool, IDE starts corresponding server      │
│     - Executes: fastmcp run manifest.py                     │
│     - Server process starts (runs in background)            │
│     - Communicates via JSON-RPC over stdio                  │
└──────────────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────────┐
│  4. Agent makes tool calls during execution                  │
│     - IDE sends JSON-RPC request to MCP server              │
│     - Server executes Python function                        │
│     - Returns result as JSON                                 │
└──────────────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────────┐
│  5. When agent completes, servers remain running (cached)   │
│     - Reused for subsequent invocations                      │
│     - Eventually shut down when idle                         │
└──────────────────────────────────────────────────────────────┘
```

### Available MCP Servers

| Server | Location | Tools Provided |
|--------|----------|----------------|
| `glean-internal` | `servers/glean_internal_mcp/manifest.py` | 100+ internal tools (deployments, logs, metrics, costs) |
| `glean-sre` | `servers/glean_sre_mcp/sre_analysis.py` | CloudSQL triage, assistant error analysis |
| `external-slack` | `tools/slack/slack.py` | Slack message sending |
| `external-gcp` | External NPM package | GCP resource management |

### Example MCP Server: `glean-internal`

The `glean-internal` server consolidates tools from multiple domains:

**Categories:**
- **Deployment Management**: `manifest_get_instance_details`, `get_deployment_config`
- **Log Fetching**: `google_fetch_logs_for_k8s_pods`, `aws_cloudbuild_logs`
- **Metrics**: `fetch_cloud_sql_cpu_utilization`, `fetch_crawl_task_duration`
- **Cost Analysis**: `benchmark_deployment_costs`, `analyze_index_growth_trends`
- **Rollout Operations**: `get_failed_operations_for_rollout`, `analyze_spinnaker_execution`
- **Pipeline Management**: `get_dag_info`, `get_job_logs`
- **Glean Chat**: `ask_glean_chat`, `debug_escalation_with_glean_chat`

**Tool Definition Example:**
```python
from fastmcp import FastMCP

mcp = FastMCP('glean_internal_tools')

@mcp.tool()
async def google_fetch_logs_for_k8s_pods(
    project_id: str,
    pod_names: list[str],
    severity: str = "ERROR",
    limit: int = 100,
    start_time: str | None = None,
    end_time: str | None = None
) -> str:
    """Fetch logs for Kubernetes pods from Google Cloud Logging.
    
    Args:
        project_id: GCP project ID
        pod_names: List of pod names to fetch logs for
        severity: Log severity level (ERROR, WARNING, INFO, DEBUG)
        limit: Maximum number of log entries to return
        start_time: ISO 8601 timestamp for start of time range
        end_time: ISO 8601 timestamp for end of time range
    
    Returns:
        Formatted logs as string with pod log links
    """
    # Authenticate with GCP
    credentials = get_gcp_credentials()
    
    # Build Cloud Logging query
    query = build_k8s_pod_query(project_id, pod_names, severity, start_time, end_time)
    
    # Execute query
    logs = await fetch_logs(query, limit)
    
    # Format results
    return format_logs_with_links(logs, project_id, pod_names)
```

---

## 3. Tool Discovery and Invocation

### How Cursor Finds Tools

1. **Reads `mcp.json`**: Discovers available MCP servers and their launch commands
2. **Starts servers**: Launches FastMCP processes via `fastmcp run`
3. **Queries capabilities**: Sends JSON-RPC `tools/list` request to each server
4. **Builds tool registry**: Creates map of `tool_name → server_name`
5. **Makes available**: Tools appear in agent's context as `mcp__{server}__{tool}`

### Tool Invocation Flow

```
Agent wants to call: mcp__glean-internal__google_fetch_logs_for_k8s_pods
                                    ↓
┌─────────────────────────────────────────────────────────────────┐
│  Cursor/Claude Code                                             │
│  ↓                                                               │
│  1. Parse tool call: server="glean-internal"                   │
│     function="google_fetch_logs_for_k8s_pods"                  │
│  2. Find running MCP server process                            │
│  3. Send JSON-RPC request over stdio                           │
└─────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────┐
│  MCP Server Process (glean-internal)                           │
│  ↓                                                               │
│  4. Receive request via stdio                                  │
│  5. Deserialize parameters                                      │
│  6. Execute Python function                                     │
│  7. Serialize result                                            │
└─────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────┐
│  Python Function (in manifest.py)                              │
│  ↓                                                               │
│  async def google_fetch_logs_for_k8s_pods(...):                │
│      # Authenticate with GCP                                    │
│      # Query Cloud Logging API                                  │
│      # Format results                                           │
│      return formatted_logs                                      │
└─────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────┐
│  Result returned to agent via JSON-RPC                         │
│  ↓                                                               │
│  Agent continues execution with logs in context                │
└─────────────────────────────────────────────────────────────────┘
```

### JSON-RPC Protocol Example

**Request (Cursor → MCP Server):**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "google_fetch_logs_for_k8s_pods",
    "arguments": {
      "project_id": "scio-prod",
      "pod_names": ["admin-gke-20241227012451"],
      "severity": "ERROR",
      "limit": 100,
      "start_time": "2024-12-27T01:20:00Z",
      "end_time": "2024-12-27T01:30:00Z"
    }
  }
}
```

**Response (MCP Server → Cursor):**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text",
        "text": "Pod Logs for admin-gke-20241227012451:\n\n2024-12-27T01:24:32Z ERROR: OOMKilled - Container exceeded memory limit\n\nPod Log Link: https://console.cloud.google.com/logs/query..."
      }
    ]
  }
}
```

---

## 4. Real-World Workflow Example

### Scenario: User asks to debug a deployment failure

**User:** "Debug this deployment failure: https://dev.glean.com/internal/deployments/rollouts/details?rolloutId=01JZ5M57R"

### Step 1: Agent Selection

Cursor shows available agents (from `.claude/agents/`):
- ✅ **error-log-fetcher** (description matches: "deployment failure URL")
- deploy-triage
- cost-agent
- sre-assistant-analysis

User selects `error-log-fetcher`.

### Step 2: Agent Initialization

```yaml
# From .claude/agents/error-log-fetcher.md
name: error-log-fetcher
tools: mcp__glean-internal__get_failed_operations_for_rollout, 
       mcp__glean-internal__google_fetch_logs_from_link
model: sonnet
```

Cursor:
1. Loads agent instructions from markdown file
2. Starts `glean-internal` MCP server (if not already running)
3. Queries available tools from server
4. Gives agent access to specified tools

### Step 3: Agent Execution

**Agent reads its instructions:**
```markdown
<role>
You are the Error Log Fetcher Agent - a First Level Log Collection 
Specialist responsible for extracting rollout IDs and systematically 
collecting error logs from ALL deployment failures without exception.
</role>

<instructions>
## STEP 1: Extract Initial Information
1. Identify the URL type (Rollout, Instance Rollout, Spinnaker)
2. Extract rollout ID from URL parameters

## STEP 2: Collect All Failed Operations
1. Use get_failed_operations_for_rollout tool
2. Create tracking checklist for all operations

## STEP 3: Fetch logs for each operation
1. Use google_fetch_logs_from_link for each operation
2. Handle failures gracefully
3. Format as JSON
</instructions>
```

**Agent follows instructions:**

**STEP 1:** Extract rollout ID from URL
```
Rollout ID: 01JZ5M57R23JEM66F0815KX4KC
```

**STEP 2:** Call MCP tool to get failed operations
```javascript
// Cursor → MCP Server (glean-internal)
{
  "method": "tools/call",
  "params": {
    "name": "get_failed_operations_for_rollout",
    "arguments": {
      "rollout_id": "01JZ5M57R23JEM66F0815KX4KC"
    }
  }
}
```

**STEP 3:** MCP server executes Python function
```python
# In manifest.py
@mcp.tool()
async def get_failed_operations_for_rollout(rollout_id: str) -> str:
    """Get all failed operations for a rollout from deployment wizard API."""
    # Authenticate with internal service
    token = get_deployment_wizard_token()
    
    # Call internal API
    response = await post(
        f"{DEPLOYMENT_WIZARD_URL}/rollouts/{rollout_id}/failed_operations",
        headers={"Authorization": f"Bearer {token}"}
    )
    
    # Format operations as JSON
    return json.dumps(response.json(), indent=2)
```

**STEP 4:** Agent receives structured data
```json
{
  "rollout_id": "01JZ5M57R23JEM66F0815KX4KC",
  "rollout_start_time": "2024-12-27T01:00:00Z",
  "operations": [
    {
      "instance": "prod-1",
      "operation": "DEPLOY_K8S",
      "log_link": "https://console.cloud.google.com/logs/query...",
      "start_time": "2024-12-27T01:15:00Z",
      "end_time": "2024-12-27T01:25:00Z",
      "status": "FAILED"
    },
    {
      "instance": "prod-2",
      "operation": "DEPLOY_K8S",
      "log_link": "https://console.cloud.google.com/logs/query...",
      "start_time": "2024-12-27T01:15:00Z",
      "end_time": "2024-12-27T01:28:00Z",
      "status": "FAILED"
    }
  ]
}
```

**STEP 5:** Agent fetches logs in parallel

Agent recognizes it can parallelize:
```javascript
// Parallel tool calls (both sent simultaneously)
[
  {
    "name": "google_fetch_logs_from_link",
    "arguments": {
      "log_link": "https://console.cloud.google.com/logs/query...prod-1...",
      "project_id": "scio-prod",
      "severity": "ERROR",
      "limit": 100
    }
  },
  {
    "name": "google_fetch_logs_from_link",
    "arguments": {
      "log_link": "https://console.cloud.google.com/logs/query...prod-2...",
      "project_id": "scio-prod",
      "severity": "ERROR",
      "limit": 100
    }
  }
]
```

**STEP 6:** Agent receives log results

```
Logs for prod-1:
2024-12-27T01:24:32Z ERROR: Pod admin-gke-20241227012451 failed to start
2024-12-27T01:24:32Z ERROR: OOMKilled - Container exceeded memory limit
2024-12-27T01:24:32Z ERROR: Exit code: 137

Logs for prod-2:
2024-12-27T01:27:15Z ERROR: Pod admin-gke-20241227013122 failed to start
2024-12-27T01:27:15Z ERROR: ImagePullBackOff - Failed to pull image
2024-12-27T01:27:15Z ERROR: Unauthorized: authentication required
```

**STEP 7:** Agent formats final JSON
```json
{
  "rollout_id": "01JZ5M57R23JEM66F0815KX4KC",
  "rollout_start_time": "2024-12-27T01:00:00Z",
  "failed_instances": [
    {
      "instance_name": "prod-1",
      "platform": "google",
      "project_id": "scio-prod",
      "failed_operations": [
        {
          "operation_name": "DEPLOY_K8S",
          "log_link": "https://console.cloud.google.com/logs/query...prod-1...",
          "start_time": "2024-12-27T01:15:00Z",
          "end_time": "2024-12-27T01:25:00Z",
          "error_message": "Pod admin-gke-20241227012451 failed to start: OOMKilled - Container exceeded memory limit (Exit code: 137)"
        }
      ]
    },
    {
      "instance_name": "prod-2",
      "platform": "google",
      "project_id": "scio-prod",
      "failed_operations": [
        {
          "operation_name": "DEPLOY_K8S",
          "log_link": "https://console.cloud.google.com/logs/query...prod-2...",
          "start_time": "2024-12-27T01:15:00Z",
          "end_time": "2024-12-27T01:28:00Z",
          "error_message": "Pod admin-gke-20241227013122 failed to start: ImagePullBackOff - Failed to pull image (Unauthorized: authentication required)"
        }
      ]
    }
  ]
}
```

### Step 4: Follow-up with Another Agent

User can now invoke `deploy-triage` agent with this JSON to get root cause analysis and fixes!

---

## 5. Setup Process

### Prerequisites

**System Requirements:**
- Python 3.12+
- Git
- Access to internal Glean APIs
- GCP credentials configured

### Installation Steps

```bash
# 1. Create virtual environment in workspace root
cd /path/to/workspace/scio
python3.12 -m venv .agentvenv

# 2. Activate virtual environment
source .agentvenv/bin/activate

# 3. Install agent dependencies
pip install -r python_scio/scripts/agents/setup/agent_requirements.in

# 4. Set environment variable for mcp.json
export SCIO_ROOT=$(pwd)

# 5. Add to shell profile for persistence
echo "export SCIO_ROOT=$(pwd)" >> ~/.zshrc  # or ~/.bashrc

# 6. Verify MCP server installation
fastmcp --version
# Expected output: fastmcp 2.12.3

# 7. Test MCP server startup
fastmcp run python_scio/scripts/agents/servers/glean_internal_mcp/manifest.py
# Should start without errors

# 8. Test tool discovery
fastmcp dev python_scio/scripts/agents/servers/glean_internal_mcp/manifest.py
# Opens interactive UI showing all available tools
```

### Agent Dependencies

From `python_scio/scripts/agents/setup/agent_requirements.in`:

```ini
# Google ADK and AI Platform
google-adk==1.1.1
google-cloud-aiplatform[adk,agent_engines]==1.95.1
google-cloud-bigquery[pandas]==3.26.0
google-cloud-logging==3.11.3
google-cloud-monitoring==2.27.2
google-cloud-monitoring-dashboards==2.18.2
google-genai==1.18.0

# MCP (Model Context Protocol) server framework
fastmcp==2.12.3

# Core dependencies
aiohttp
protobuf==5.29.4
pydantic==2.11.7
cloudpickle==3.1.1
deprecated==1.2.14

# AWS SDK for AWS-based tools
boto3==1.35.90

# Authentication
jwt==1.3.1

# Google API authentication and HTTP libraries
google-auth-httplib2==0.2.0
google-api-python-client==2.175.0
httplib2shim==0.0.3

# Debug endpoint cookie access
browser-cookie3==0.20.1
```

### Cursor/Claude Code Configuration

**Option 1: Copy mcp.json to Cursor's config directory**
```bash
# Create Cursor config directory
mkdir -p ~/.config/cursor/mcp

# Copy mcp.json
cp python_scio/scripts/agents/setup/mcp.json ~/.config/cursor/mcp/

# Update SCIO_ROOT in the file
sed -i '' "s|\${SCIO_ROOT}|$(pwd)|g" ~/.config/cursor/mcp/mcp.json
```

**Option 2: Use project-local mcp.json**
```bash
# Copy to .claude directory (Cursor reads from here)
mkdir -p .claude
cp python_scio/scripts/agents/setup/mcp.json .claude/

# Cursor automatically detects .claude/mcp.json
```

### Verification

```bash
# 1. Check that virtual environment has required packages
.agentvenv/bin/pip list | grep fastmcp
# Expected: fastmcp 2.12.3

# 2. Test individual MCP server
.agentvenv/bin/fastmcp run python_scio/scripts/agents/servers/glean_sre_mcp/sre_analysis.py

# 3. In Cursor, open command palette (Cmd+Shift+P)
#    Type: "Claude: Start New Chat"
#    Check if agents appear in dropdown

# 4. Test agent execution
#    Select an agent like "error-log-fetcher"
#    Provide input
#    Verify tool calls work
```

### Common Issues

**Issue: MCP server fails to start**
```
Error: ModuleNotFoundError: No module named 'fastmcp'
```
Solution:
```bash
# Ensure virtual environment is activated
source .agentvenv/bin/activate
# Reinstall dependencies
pip install -r python_scio/scripts/agents/setup/agent_requirements.in
```

**Issue: Tools not appearing in agent**
```
Error: Unknown tool: mcp__glean-internal__*
```
Solution:
```bash
# Check SCIO_ROOT is set
echo $SCIO_ROOT
# Should output workspace path

# Verify mcp.json has correct paths
cat python_scio/scripts/agents/setup/mcp.json
# Check ${SCIO_ROOT} is expanded correctly
```

**Issue: Authentication errors**
```
Error: 403 Forbidden - IAP authentication failed
```
Solution:
```bash
# Authenticate with gcloud
gcloud auth application-default login

# Verify credentials
gcloud auth list
```

---

## 6. Agent Composition

### Sub-Agents

Agents can invoke other agents as tools for specialized tasks.

**Example: Search Sub-Agent**

`.claude/agents/mcp-glean-search-tool.md`:
```yaml
---
name: mcp-glean-search-tool
description: Specialized MCP tool wrapper for Glean company search
tools: mcp__glean__company_search, mcp__glean__read_documents
model: sonnet
color: green
---

<role>
You are a specialized Glean search agent. Execute searches and provide 
structured summaries of relevant documentation.
</role>

<instructions>
## Search Strategy
1. Construct targeted queries based on error patterns
2. Search Confluence, Slack, Jira for solutions
3. Summarize findings with document IDs
4. Extract actionable procedures
</instructions>
```

**Usage in Main Agent:**

`.claude/agents/deploy-triage.md`:
```markdown
## STEP 6: Search Knowledge Base

For each unique error pattern:
1. Use mcp-glean-search-tool sub-agent
2. Pass error pattern and context
3. Receive structured search results
4. Extract verified fixes
```

### Agent Chaining Pattern

```
┌──────────────────────────────────────────────────────────────┐
│  User Request: "Debug deployment failure: <URL>"            │
└──────────────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────────┐
│  Agent 1: error-log-fetcher                                 │
│  - Extracts rollout ID                                       │
│  - Collects all failed operations                           │
│  - Fetches error logs                                        │
│  - Outputs: Structured JSON with errors                     │
└──────────────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────────┐
│  Agent 2: deploy-triage                                     │
│  - Receives JSON from Agent 1                               │
│  - Analyzes each error individually                          │
│  - Invokes mcp-glean-search-tool for solutions             │
│  - Fetches pod logs for K8s errors                          │
│  - Outputs: Root causes + recommended fixes                 │
└──────────────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────────┐
│  Sub-Agent: mcp-glean-search-tool                           │
│  - Searches for error patterns in docs                      │
│  - Reads relevant Confluence pages                           │
│  - Returns: Verified solutions with sources                 │
└──────────────────────────────────────────────────────────────┘
                         ↓
┌──────────────────────────────────────────────────────────────┐
│  Final Response to User                                      │
│  - Comprehensive analysis                                    │
│  - Root causes with evidence                                 │
│  - Actionable fixes with citations                           │
│  - Links to documentation                                    │
└──────────────────────────────────────────────────────────────┘
```

### Benefits of Composition

1. **Separation of Concerns**: Each agent has a specific, well-defined role
2. **Reusability**: Sub-agents can be used by multiple main agents
3. **Maintainability**: Changes to one agent don't affect others
4. **Testing**: Each agent can be tested independently
5. **Specialization**: Agents can be optimized for specific tasks

---

## 7. Key Differences from Other Systems

### System Comparison Matrix

| Aspect | System 2 (.claude) | System 1 (@glean bot) | System 3 (@platforms) |
|--------|-------------------|----------------------|---------------------|
| **Agent Storage** | `.claude/agents/*.md` files | Go StaticWorkflowStore | Python ADK in `adk/agent/` |
| **Execution Environment** | IDE's agent engine | Python PyAgents (E2B sandbox) | Vertex AI Agent Engine |
| **Tool Access Method** | MCP servers (stdio/JSON-RPC) | LoadedToolLibrary (in-process Python) | Direct Python imports |
| **User Interface** | IDE chat window | Slack DM with @glean | Slack channel with @platforms-agent |
| **State Management** | Stateless (per invocation) | Stateful (thread-based via KeyVal) | Stateless (per request) |
| **Authentication** | User's local credentials | Service account | Service account |
| **Agent Definition** | Markdown with YAML frontmatter | Proto specs in Go | Python ADK Agent class |
| **Model** | User-configurable (opus/sonnet) | Python-configured | Gemini 2.5 Pro |
| **Deployment** | Local (developer's machine) | Production service | GCP Vertex AI |
| **Tool Discovery** | Dynamic (MCP protocol) | Static (pre-registered) | Static (imported) |
| **Parallelism** | Tool-level parallelism | Agent orchestration | Sub-agent parallelism |

### When to Use Each System

**Use System 2 (.claude/agents/) when:**
- ✅ You're a developer working in IDE
- ✅ Need access to local files and git
- ✅ Want fast iteration on agent behavior
- ✅ Require access to internal APIs with your credentials
- ✅ Need to debug agent logic interactively

**Use System 1 (@glean bot) when:**
- ✅ End users need agent access via Slack
- ✅ Agents should work for all employees
- ✅ Need persistent conversation state
- ✅ Require access to Glean's knowledge graph
- ✅ Want dropdown selection of multiple agents

**Use System 3 (@platforms-agent) when:**
- ✅ Need specialized triage for platform issues
- ✅ Require hierarchical multi-agent orchestration
- ✅ Want deployment/cost/connector-specific workflows
- ✅ Need production-grade reliability and scaling

---

## 8. Creating a New Agent

### Step-by-Step Guide

#### Step 1: Plan Your Agent

**Questions to answer:**
- What problem does this agent solve?
- When should users invoke it?
- What tools does it need?
- What inputs does it expect?
- What outputs should it produce?

**Example Plan:**
```
Agent: CloudSQL Performance Analyzer
Purpose: Analyze CloudSQL performance issues and provide optimization recommendations
When to use: User provides CloudSQL instance name and time range
Tools needed:
- mcp__glean-internal__metrics_fetch_cloudsql_metrics
- mcp__glean-internal__google_fetch_logs_for_query
- mcp__glean__company_search
Inputs: Instance name, time range (optional)
Outputs: JSON with performance analysis and recommendations
```

#### Step 2: Create Agent File

```bash
# Create new agent file
touch .claude/agents/cloudsql-performance-analyzer.md
```

#### Step 3: Write YAML Frontmatter

```yaml
---
name: cloudsql-performance-analyzer
description: |
  Analyze CloudSQL performance issues and provide optimization recommendations.
  Use this agent when you have CloudSQL performance concerns.
  
  <example>
  Context: User wants to investigate CloudSQL slow queries
  user: "Analyze CloudSQL performance for glean-prod instance in the last 24 hours"
  assistant: "I'll use the cloudsql-performance-analyzer to investigate."
  <commentary>
  Agent will fetch metrics, analyze patterns, and provide recommendations.
  </commentary>
  </example>

tools: Task, Read, Write, mcp__glean-internal__metrics_fetch_cloudsql_metrics, mcp__glean-internal__google_fetch_logs_for_query, mcp__glean__company_search
model: sonnet
color: cyan
---
```

#### Step 4: Define Role and Instructions

```markdown
<role>
You are the CloudSQL Performance Analyzer - a specialist in diagnosing 
and optimizing CloudSQL database performance issues.
</role>

<core_principles>
1. **DATA-DRIVEN**: Base all recommendations on actual metrics
2. **COMPREHENSIVE**: Check CPU, memory, connections, and query performance
3. **ACTIONABLE**: Provide specific, implementable recommendations
4. **EVIDENCE-BASED**: Include metric values and trends in analysis
</core_principles>

<instructions>

## STEP 1: Extract Instance Details

Parse user input to extract:
- Instance name (required)
- Time range (default: last 24 hours)
- Specific concern (if mentioned)

## STEP 2: Fetch Performance Metrics

Use parallel tool calls to fetch:
```javascript
[
  {
    "tool": "mcp__glean-internal__metrics_fetch_cloudsql_metrics",
    "args": {
      "metric_type": "cpu_utilization",
      "instance": "<instance>",
      "hours": 24
    }
  },
  {
    "tool": "mcp__glean-internal__metrics_fetch_cloudsql_metrics",
    "args": {
      "metric_type": "memory_utilization",
      "instance": "<instance>",
      "hours": 24
    }
  },
  // ... more metrics
]
```

## STEP 3: Analyze Patterns

Identify:
- Sustained high utilization (>80% for >1 hour)
- Spike patterns (sudden increases)
- Connection saturation
- Query latency trends

## STEP 4: Search for Known Issues

If unusual patterns detected:
```javascript
{
  "tool": "mcp__glean__company_search",
  "args": {
    "query": "CloudSQL <instance_tier> <issue_pattern> optimization",
    "datasources": ["confluence", "slack"]
  }
}
```

## STEP 5: Generate Recommendations

Format output as:
```json
{
  "instance": "<name>",
  "analysis_period": "<time_range>",
  "health_status": "HEALTHY|WARNING|CRITICAL",
  "findings": [
    {
      "metric": "cpu_utilization",
      "current": "85%",
      "threshold": "80%",
      "trend": "increasing",
      "severity": "WARNING"
    }
  ],
  "recommendations": [
    {
      "priority": "HIGH",
      "action": "Upgrade instance from db-n1-standard-2 to db-n1-standard-4",
      "rationale": "CPU consistently above 85% for 6+ hours",
      "expected_impact": "Reduce CPU to ~40-50%",
      "estimated_cost": "+$150/month",
      "source": "https://..."
    }
  ]
}
```

</instructions>
```

#### Step 5: Test Your Agent

```bash
# In Cursor:
# 1. Open command palette (Cmd+Shift+P)
# 2. Select "Claude: Start New Chat"
# 3. Select "cloudsql-performance-analyzer" from dropdown
# 4. Test with sample input:
#    "Analyze CloudSQL performance for glean-prod in the last 24 hours"
```

#### Step 6: Iterate and Refine

**Common refinements:**
- Add more detailed error handling instructions
- Include edge case handling
- Add validation steps
- Improve output formatting
- Add more examples to description

#### Step 7: Document Usage

Add to your team's documentation:
```markdown
## CloudSQL Performance Analyzer Agent

**Location:** `.claude/agents/cloudsql-performance-analyzer.md`

**Purpose:** Analyze CloudSQL instance performance and provide optimization recommendations

**Usage:**
1. Open Cursor chat
2. Select "cloudsql-performance-analyzer" agent
3. Provide: "Analyze CloudSQL performance for <instance> [in last <N> hours]"

**Example:**
```
Analyze CloudSQL performance for glean-prod in the last 24 hours
```

**Output:** JSON with metrics, findings, and prioritized recommendations
```

---

## Summary

The `.claude/agents/` system provides:

✅ **Declarative Agent Definitions** - Define agent behavior in markdown with YAML frontmatter

✅ **Tool Composition** - Mix built-in tools (Bash, Read, Write) with MCP tools (internal APIs)

✅ **Reusable Tools** - Same Python functions work across multiple systems

✅ **Local Execution** - Fast, no API roundtrips, uses your credentials

✅ **IDE Integration** - Native support in Cursor, Claude Code, Claude Desktop

✅ **Hierarchical Agents** - Agents can invoke sub-agents for specialized tasks

✅ **Parallel Tool Calls** - Execute multiple independent operations simultaneously

✅ **Maintainable** - Clear separation between agent logic and tool implementation

This system is ideal for **developer workflows** where you want intelligent agents that understand your codebase, can access internal APIs, and execute tasks locally with your permissions.

---

## Quick Reference

### File Locations

| Item | Path |
|------|------|
| Agent definitions | `.claude/agents/*.md` |
| MCP configuration | `python_scio/scripts/agents/setup/mcp.json` |
| MCP servers | `python_scio/scripts/agents/servers/` |
| Tools | `python_scio/scripts/agents/tools/` |
| Dependencies | `python_scio/scripts/agents/setup/agent_requirements.in` |
| Virtual environment | `.agentvenv/` |

### Common Commands

```bash
# Activate virtual environment
source .agentvenv/bin/activate

# Test MCP server
fastmcp run python_scio/scripts/agents/servers/glean_internal_mcp/manifest.py

# Interactive tool explorer
fastmcp dev python_scio/scripts/agents/servers/glean_internal_mcp/manifest.py

# Install/update dependencies
pip install -r python_scio/scripts/agents/setup/agent_requirements.in
```

### Tool Naming Pattern

```
mcp__{server_name}__{tool_function_name}
     ↑                ↑
  From mcp.json    From @mcp.tool() decorator
```

### Example Agents to Study

| Agent | File | Purpose | Complexity |
|-------|------|---------|------------|
| error-log-fetcher | `.claude/agents/error-log-fetcher.md` | Collect deployment failure logs | Medium |
| deploy-triage | `.claude/agents/deploy-triage.md` | Analyze deployment failures | High |
| cost-agent | `.claude/agents/cost-agent.md` | Cloud cost analysis | Low |
| mcp-glean-search-tool | `.claude/agents/mcp-glean-search-tool.md` | Glean search wrapper | Low |
| sre-assistant-analysis | `.claude/agents/sre-assistant-analysis.md` | SRE error analysis | High |


