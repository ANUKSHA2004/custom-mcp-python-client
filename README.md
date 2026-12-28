<div align="center">

# Custom MCP Client with Python

### Asynchronous Client for Model Context Protocol Integration

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MCP](https://img.shields.io/badge/Model_Context_Protocol-121212?style=for-the-badge)
![AsyncIO](https://img.shields.io/badge/AsyncIO-2563EB?style=for-the-badge)
![STDIO](https://img.shields.io/badge/STDIO-059669?style=for-the-badge)
![CLI](https://img.shields.io/badge/CLI-7C3AED?style=for-the-badge&logo=gnubash&logoColor=white)

A lightweight Python-based MCP client enabling structured communication with MCP servers through tools, resources and reusable prompt templates.

[Overview](#overview) • [Architecture](#system-architecture) • [Installation](#installation) • [Usage](#usage) • [Output](#sample-output)

</div>

---

## Overview

The Custom MCP Client is a Python application designed to demonstrate the implementation of the Model Context Protocol (MCP) through an interactive command-line interface.

The application establishes communication with a local MCP server using STDIO transport, enabling users to discover available capabilities, invoke tools, retrieve resources through URIs and generate structured prompts.

The project provides a foundation for developing AI-powered applications, intelligent assistants and agent-based systems that interact with external services.

## Key Features

| Feature | Description |
|---------|-------------|
| STDIO Communication | Establishes communication with a local MCP server |
| Asynchronous Execution | Uses Python asynchronous programming |
| Tool Discovery | Retrieves available server tools |
| Tool Invocation | Executes tools using structured arguments |
| Resource Management | Accesses server resources through URIs |
| Prompt Templates | Retrieves reusable parameterized prompts |
| Interactive CLI | Provides terminal-based user interaction |
| Session Management | Handles MCP session initialization and cleanup |

---

## System Architecture

```mermaid
flowchart TB
    U["User"] <--> CLI["Command Line Interface"]

    subgraph CLIENT["MCP Client Layer"]
        CLI <--> MC["Python MCP Client"]
        MC <--> SM["Session Manager"]
        SM <--> AH["Async Request Handler"]
    end

    subgraph TRANSPORT["Communication Layer"]
        ST["STDIO Transport"]
        JR["JSON-RPC Messages"]
        ST <--> JR
    end

    subgraph SERVER["MCP Server Layer"]
        MS["MCP Server"]
        MS <--> T["Tools"]
        MS <--> R["Resources"]
        MS <--> P["Prompts"]
    end

    subgraph DATA["Data Layer"]
        FS[("Local File System")]
        PT["Prompt Templates"]
    end

    AH <--> ST
    JR <--> MS
    T <--> FS
    R <--> FS
    P <--> PT

    style U fill:#0f172a,color:#fff
    style CLI fill:#334155,color:#fff
    style MC fill:#2563eb,color:#fff
    style SM fill:#2563eb,color:#fff
    style AH fill:#2563eb,color:#fff
    style ST fill:#7c3aed,color:#fff
    style JR fill:#7c3aed,color:#fff
    style MS fill:#059669,color:#fff
    style T fill:#0891b2,color:#fff
    style R fill:#0891b2,color:#fff
    style P fill:#0891b2,color:#fff
    style FS fill:#ea580c,color:#fff
    style PT fill:#ea580c,color:#fff
```

### Architecture Components

| Layer | Responsibility |
|-------|---------------|
| Presentation Layer | Accepts user commands and displays responses |
| Client Layer | Manages MCP sessions and asynchronous requests |
| Transport Layer | Exchanges protocol messages through STDIO |
| Server Layer | Processes requests and exposes capabilities |
| Data Layer | Provides access to files and templates |

---

## Technology Stack

| Technology | Purpose |
|------------|---------|
| Python | Core application development |
| MCP Python SDK | Protocol implementation |
| AsyncIO | Asynchronous request processing |
| AsyncExitStack | Resource lifecycle management |
| STDIO | Client-server communication |
| JSON-RPC | Structured message exchange |
| JSON | Input argument serialization |
| CLI | User interaction |

---

## Core MCP Capabilities

### 1. Tools

Tools enable the client to execute operations provided by the MCP server.

- Discover available tools
- Inspect tool descriptions
- Provide structured input arguments
- Execute server-side functions
- Retrieve execution results

### 2. Resources

Resources provide access to contextual information maintained by the server.

- Discover available resources
- Access content using resource URIs
- Retrieve text-based documents
- Explore project information

### 3. Prompts

Prompts provide reusable instructions that can be populated with dynamic arguments.

- Discover available prompt templates
- Supply JSON-based arguments
- Generate structured instructions
- Retrieve formatted prompt messages

---

## Application Workflow

```mermaid
flowchart TD
    A([Start Application]) --> B[Initialize MCP Client]
    B --> C[Establish STDIO Connection]
    C --> D[Initialize MCP Session]
    D --> E[Discover Server Capabilities]
    E --> F[Display Interactive CLI]

    F --> G{Select Operation}

    G -->|Tools| H[Invoke Tool]
    G -->|Resources| I[Read Resource]
    G -->|Prompts| J[Retrieve Prompt]
    G -->|Exit| K[Close Session]

    H --> L[Process Response]
    I --> L
    J --> L

    L --> M[Display Results]
    M --> F

    K --> N([End Application])

    style A fill:#059669,color:#fff
    style D fill:#2563eb,color:#fff
    style G fill:#7c3aed,color:#fff
    style H fill:#0891b2,color:#fff
    style I fill:#0891b2,color:#fff
    style J fill:#0891b2,color:#fff
    style M fill:#059669,color:#fff
    style N fill:#dc2626,color:#fff
```

---

## Sequence Diagram

```mermaid
sequenceDiagram
    autonumber

    participant U as User
    participant C as MCP Client
    participant S as MCP Server

    U->>C: Start application
    C->>S: Establish STDIO connection
    C->>S: Initialize session
    S-->>C: Protocol version and capabilities
    C->>S: Initialization complete

    C->>S: Request available capabilities
    S-->>C: Tools, resources and prompts

    U->>C: Select operation

    alt Tool Invocation
        C->>S: Call tool with arguments
        S-->>C: Execution result
    else Resource Access
        C->>S: Read resource URI
        S-->>C: Resource content
    else Prompt Retrieval
        C->>S: Get prompt with arguments
        S-->>C: Formatted prompt
    end

    C-->>U: Display response
    U->>C: Exit application
    C->>S: Close connection
```

---

## Project Structure

```text
custom-mcp-python-client/
│
├── mcp_client.py
├── mcp_server.py
│
├── resources/
│   ├── notes.txt
│   ├── project_info.txt
│   └── README.md
│
├── requirements.txt
├── .gitignore
└── README.md
```

| File | Description |
|------|-------------|
| `mcp_client.py` | MCP client and command-line interface |
| `mcp_server.py` | MCP server implementation |
| `notes.txt` | Sample text resource |
| `project_info.txt` | Project information resource |
| `resources/README.md` | Sample Markdown resource |
| `requirements.txt` | Python dependencies |
| `.gitignore` | Version control exclusions |

---

## Installation

### Prerequisites

- Python 3.10 or above
- pip
- Git
- Python virtual environment

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/custom-mcp-python-client.git
cd custom-mcp-python-client
```

### 2. Create a Virtual Environment

```bash
python -m venv mcp_client_env
```

### 3. Activate the Virtual Environment

**Windows**

```bash
mcp_client_env\Scripts\activate
```

**macOS / Linux**

```bash
source mcp_client_env/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Usage

Launch the MCP client with the local server script.

```bash
python mcp_client.py mcp_server.py
```

The exact startup arguments depend on the client implementation.

Once connected, use the interactive command-line interface to explore available tools, resources and prompts.

### Example Operations

| Operation | Purpose |
|-----------|---------|
| List Tools | Discover executable server functions |
| Call Tool | Execute a selected function |
| List Resources | Discover available resources |
| Read Resource | Retrieve resource content |
| List Prompts | Explore prompt templates |
| Get Prompt | Generate a parameterized prompt |
| Exit | Close the connection |

---

## Sample Output

### Prompt Retrieval

**Prompt Name**

```text
review_file
```

**Input Arguments**

```json
{
    "filename": "test.txt"
}
```

**Terminal Output**

```text
Prompt name: review_file
Arguments (as JSON):
{"filename": "test.txt"}

--- Prompt: Generate a prompt to review a file's contents. ---

user: Please review the file 'test.txt' and provide:

1. A summary of its contents
2. Key points or sections
3. Any suggestions for improvement
4. Overall quality assessment

Use the appropriate tools to read the file if needed.
```

The server returns a structured review prompt populated with the supplied filename. Performing the actual review requires a separate file-reading and processing step.

---

## Asynchronous Session Management

The application follows asynchronous programming patterns to manage MCP communication.

### Resource Cleanup

```python
from contextlib import AsyncExitStack

self.exit_stack = AsyncExitStack()
```

### Session Initialization

```python
await session.initialize()
```

### Connection Cleanup

```python
await self.exit_stack.aclose()
```

These patterns support predictable resource management throughout the client lifecycle.

---

## Engineering Best Practices

- Initialize MCP sessions before executing operations.
- Manage asynchronous resources using context managers.
- Validate JSON input arguments.
- Inspect tool schemas before invocation.
- Handle connection and execution failures.
- Close active sessions during application shutdown.
- Keep sensitive credentials outside source control.

---

## Potential Applications

- AI-powered development assistants
- Intelligent document processing
- Automated file management
- LLM tool integration
- Agentic AI applications
- Context-aware chatbots
- Developer productivity tools
- External knowledge retrieval systems

---

## Future Enhancements

- [ ] Streamable HTTP transport integration
- [ ] Multiple MCP server connections
- [ ] LLM-powered automatic tool selection
- [ ] Interactive Streamlit dashboard
- [ ] Authentication and authorization
- [ ] Structured logging
- [ ] Request timeout and retry mechanisms
- [ ] Unit and integration testing
- [ ] Docker containerization
- [ ] LangChain and LangGraph integration

---

## Learning Outcomes

- Model Context Protocol fundamentals
- Asynchronous Python programming
- Client-server architecture
- STDIO transport implementation
- Dynamic tool discovery and execution
- URI-based resource retrieval
- Parameterized prompt generation
- Session lifecycle management

---

## References

- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Official MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [Python AsyncIO](https://docs.python.org/3/library/asyncio.html)
- [Python Context Managers](https://docs.python.org/3/library/contextlib.html)

## Acknowledgements

Developed as part of the **Build a Custom MCP Client with Python** learning lab provided through Skills Network and Coursera.

---

## Author

**Anuksha K**

M.Tech – Data Science

---

<div align="center">

**Python • Model Context Protocol • Asynchronous Programming**

</div>
