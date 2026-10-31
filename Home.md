# 🚀 auto-docs v1.0.0-22-g8b40a12 (main) User Guide & Technical Specification

> **[Executive Summary]**: auto-docs is an enterprise-grade AI technical documentation engine that leverages Google Gemini/Gemma 4 and the Model Context Protocol (MCP) to automatically analyze source code and Git diffs, generating and deploying comprehensive technical manuals to GitHub/GitLab Wikis or repository documentation folders.
> 
> * **Project Version**: `v1.0.0-22-g8b40a12`
> * **Target Branch**: `main`
> * **Last Updated**: 2026-10-31 09:23:30 UTC / 2026-10-31 18:23:30 KST

## 🎯 1. Program Intent & Implementation Purpose (프로그램 의도 및 구현 목적)
- **Design Intent & Background Motivation (프로그램의 의도)**:
  - **Problem Statement**: Traditional documentation often suffers from "documentation drift," where the codebase evolves rapidly while manuals remain static, leading to technical debt and developer confusion.
  - **Motivation**: To bridge the gap between code changes and documentation by introducing an AI-driven, automated pipeline. By utilizing the Model Context Protocol (MCP), the system not only generates documentation but also provides an intelligent interface for AI agents to "understand" the codebase through standardized tools.
- **Implementation Objectives & Goals (구현 목적)**:
  - **Zero-Touch Documentation**: Achieve a seamless CI/CD integration where every significant commit triggers an updated, high-quality technical manual.
  - **Contextual Intelligence**: Utilize live web search (DuckDuckGo) and existing Wiki context to ensure documentation is not just a summary of diffs, but a contextually enriched guide.
  - **Standardized Tooling**: Implement the Model Context Protocol (MCP) to allow LLMs (like Claude or Gemini) to interact with the repository as a structured toolset.
  - **Target Audience**: DevOps engineers, software architects, and open-source maintainers seeking automated maintenance of project knowledge bases.

## 🚀 2. Implemented Features & Core Capabilities (구현 기능 명세)
- **Core Implemented Features (주요 구현 기능)**:
  - **AI-Driven Synthesis**: Uses advanced LLMs (Gemini/Gemma 4) to interpret Git diffs, source code snippets, and web search results into structured Markdown.
  - **Dual-Mode Deployment**:
    - **Mode A (Wiki-only)**: Direct Git transport to GitHub/GitLab Wiki repositories.
    - **Mode B (Repo-docs)**: Automatic commits to the `docs/Home.md` path within the primary source repository.
  - **Incremental Reconciliation**: Intelligent fetching of existing Wiki content to ensure that new documentation supplements rather than overwrites historical context.
  - **MCP Toolset**: Provides a JSON-RPC 2.0 Stdio server that exposes repository intelligence (diffs, file reading, searching) to AI agents.
- **Feature Matrix & Supported Platforms**:

| Feature | GitHub | GitLab | Local CLI | MCP Server |
| :--- | :---: | :---: | :---: | :---: |
| **Wiki Deployment** | ✅ | ✅ | ❌ | ❌ |
| **Repo-Docs (Mode B)** | ✅ | ✅ | ✅ | ❌ |
| **Incremental Update** | ✅ | ✅ | ✅ | ❌ |
| **AI Agent Tooling** | ❌ | ❌ | ❌ | ✅ |
| **Web Search Enrichment**| ✅ | ✅ | ✅ | ✅ |

## 🏗️ 3. System Architecture & Workflow (시스템 아키텍처 및 워크플로우)
- **Architecture Diagram**:
```mermaid
flowchart TD
    subgraph Trigger_Layer [Trigger & Interface]
        A[Git Push / CI Event] -->|Default| C[Generator Engine]
        A -->|--mcp-server| B[Stdio MCP Server]
        Local[Local CLI] --> C
    end

    subgraph Analysis_Layer [Analysis & Enrichment]
        C --> D[CodeAnalyzer: Git Diff & AST]
        C --> E[DuckDuckGoSearcher: Live Web Context]
        C --> F[WikiDeployer: Fetch Existing Docs]
    end

    subgraph AI_Synthesis_Layer [AI Synthesis]
        D & E & F --> G[Gemini / Gemma 4 Client]
        G -->|Prompt Engineering| H[Markdown Report Generation]
    end

    subgraph Deployment_Layer [Publishing & Deployment]
        H --> I{Deploy Mode?}
        I -->|Option A: Wiki-Only| J[gh/glab CLI / Git Push to *.wiki.git]
        I -->|Option B: Repo-Docs| K[Auto-Commit to docs/Home.md]
        I -->|Fallback| L[Local ./wiki_output/Home.md]
    end
```

- **Core Components**:
  - **Agent (`pkg/agent`)**: Manages the AI lifecycle, prompt construction (including the complex "Goal & Persona" instructions), and ensures the output is cleaned of non-Markdown chatter.
  - **Analyzer (`pkg/analyzer`)**: Extracts the delta between Git commits, reads relevant source file contents, and gathers project metadata.
  - **MCP Orchestrator (`pkg/mcp`)**: Bridges the system capabilities with the Model Context Protocol, allowing remote agents to call local repository functions.
  - **Wiki Deployer (`pkg/wiki`)**: Handles the complexities of Git-over-HTTPS, including token injection and authentication management for both GitHub and GitLab.
  - **Searcher (`pkg/searcher`)**: A live enrichment module that queries DuckDuckGo to pull real-time technical context related to the code being analyzed.

## ⚡ 4. Practical Usage & Scenarios (활용 및 사용 방법)
### 4.1. Prerequisites & Environment Setup
- **Runtime**: Go 1.26+
- **Containerization**: Docker 24.0+ (recommended for CI/CD isolation)
- **CLI Tools**: `git`, `gh` (GitHub CLI), or `glab` (GitLab CLI)
- **API Access**: A Google AI Studio / Gemini API Key.

### 4.2. Environment Variables & Configurations
| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `GEMINI_API_KEY` | **Yes** | *None* | API key for Google AI Studio / Gemini models. |
| `WIKI_TYPE` | No | `github` | Target platform: `github` or `gitlab`. |
| `DEPLOY_MODE` | No | `A` | `A` (Wiki-only) or `B`/`repo-docs` (Source repo `docs/`). |
| `DOCS_LANGUAGE` | No | `en` | Target language for output (e.g., `en`, `ko`, `ja`). |
| `GEMINI_MODEL` | No | `gemma-4-26b-a4b-it` | The specific model identifier to invoke. |
| `GITHUB_TOKEN` | No | `${{ github.token }}` | Token for GitHub Wiki/Repo write access. |
| `GITLAB_TOKEN` | No | *None* | Token for GitLab Wiki/Project write access. |
| `REPO_PATH` | No | `.` | The root directory of the repository to analyze. |

### 4.3. Step-by-Step Usage Scenarios (활용 방법 시나리오)
- **Scenario A: Local CLI Execution**:
  Manually generate documentation for the current state of the repo.
  ```bash
  export GEMINI_API_KEY="your_key"
  # Generate English docs and push to Wiki (Mode A)
  go run main.go -lang en -mode A
  
  # Generate Korean docs and commit to the local docs/ folder (Mode B)
  go run main.go -lang ko -mode B
  ```

- **Scenario B: Container & Docker Execution**:
  Run in an isolated environment within a CI pipeline.
  ```bash
  docker run --rm \
    -e GEMINI_API_KEY="your_key" \
    -e DEPLOY_MODE="B" \
    -v $(pwd):/app/repo \
    -e REPO_PATH="/app/repo" \
    registry.gitlab.com/mireu-workflow/auto-docs:latest
  ```

- **Scenario C: Stdio MCP Server Integration**:
  Connect `auto-docs` to an AI client like Claude Desktop.
  ```json
  // mcp_config.json
  {
    "mcpServers": {
      "auto-docs": {
        "command": "/usr/local/bin/auto-docs",
        "args": ["--mcp-server"],
        "env": {
          "REPO_PATH": "/path/to/your/project",
          "GEMINI_API_KEY": "your_key"
        }
      }
    }
  }
  ```

- **Scenario D: Automated CI/CD Ops Pipeline**:
  - **GitHub**: Use `.github/workflows/auto-docs.yml` to trigger on `push` to `main`. The workflow uses `contents: write` permissions to push to the Wiki.
  - **GitLab**: Use `.gitlab-ci.yml` to build the Docker image and run the `generate-docs` stage using the `CI_JOB_TOKEN`.

## 🔍 5. Module & API/MCP Specification (상세 모듈 및 명세)
### 5.1. MCP Tool Definitions
When running in `--mcp-server` mode, the following JSON-RPC tools are available:

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| `git_diff_analyzer` | None | Returns a high-level summary of the most recent Git changes. |
| `filesystem_reader` | `path` (string) | Reads the full content of a specific file in the repo. |
| `read_file` | `path`, `start_line`, `end_line` | Performs partial file reading for efficient context window usage. |
| `code_search` | `query` (string) | Executes a `git grep` across the codebase for symbol/regex search. |
| `duckduckgo_search`| `query` (string) | Fetches live technical documentation from the web. |

### 5.2. CLI Flags Reference
| Flag | Alias | Description |
| :--- | :--- | :--- |
| `--mcp-server` | - | Switches execution mode to MCP Stdio Server. |
| `--lang` | `--language` | Specifies output language (e.g., `en`, `ko`). |
| `--mode` | `--deploy-mode`| Deployment strategy: `A` (Wiki) or `B` (Repo `docs/`). |

## 🔄 6. CI/CD & Automation Pipelines (CI/CD 파이프라인)
- **GitHub Actions (`.github/workflows/auto-docs.yml`)**:
  - **Trigger**: `push` events on `main` or `master`.
  - **Security**: Uses `GITHUB_TOKEN` for automated authentication. Requires `contents: write` permission for the Wiki repository.
  - **Process**: Checkouts full history $\rightarrow$ Analyzes Diffs $\rightarrow$ Invokes AI $\rightarrow$ Pushes to Wiki.

- **GitLab CI (`.gitlab-ci.yml`)**:
  - **Stages**: `test` $\rightarrow$ `build-container` $\rightarrow$ `generate-docs`.
  - **Runner**: Optimized for Docker-in-Docker or environments with Docker access.
  - **Process**: Validates code with Go tests $\rightarrow$ Builds image $\rightarrow$ Executes containerized documentation generation.

## 🛠️ 7. Troubleshooting & FAQ (문제 해결 및 FAQ)

> [!TIP]
> If you are running locally and seeing no changes in the Wiki, ensure your `WIKI_REPO_URL` is correctly pointing to the `.wiki.git` endpoint of your repository.

> [!WARNING]
> **HTTP 403 Forbidden**: This usually indicates that the `GITHUB_TOKEN` or `GITLAB_TOKEN` lacks "Write" permissions for the Wiki repository. For GitHub, ensure the Workflow permissions are set to "Read and Write" in Repository Settings.

- **Q: Why is the AI output sometimes generic?**
  - **A**: Ensure your `GEMINI_API_KEY` is valid and that the `REPO_PATH` contains a valid `.git` directory. The quality of the report depends heavily on the richness of the `git diff` provided.
- **Q: How can I change the AI's persona?**
  - **A**: Use the `CUSTOM_GOAL_PROMPT` environment variable to provide a new system instruction to the agent.
- **Q: Can I support languages other than English?**
  - **A**: Yes, use the `-lang <iso_code>` flag. The system supports any language the underlying LLM is capable of generating.