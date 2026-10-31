# 🚀 auto-docs v1.0.0-23-g4422df7 (main) User Guide & Technical Specification

> **[Executive Summary]**: auto-docs is an enterprise-grade AI technical documentation engine that leverages Google Gemini/Gemma 4 and the Model Context Protocol (MCP) to automatically analyze source code and Git diffs, generating and deploying comprehensive technical manuals. The system now features an intelligent **Failure Notifier** that automatically creates GitHub/GitLab issues when deployment processes encounter errors, ensuring operational resilience.
> 
> * **Project Version**: `v1.0.0-23-g4422df7`
> * **Target Branch**: `main`
> * **Last Updated**: 2026-10-31 09:28:39 UTC / 2026-10-31 18:28:39 KST

## 🎯 1. Program Intent & Implementation Purpose (프로그램 의도 및 구현 목적)
- **Design Intent & Background Motivation (프로그램의 의도)**:
  - **Problem Statement**: Documentation drift occurs when codebases evolve faster than their manuals. Manual documentation is error-prone, time-consuming, and often becomes obsolete immediately after a major merge.
  - **Motivation**: To automate the documentation lifecycle. By integrating LLMs (Gemini/Gemma 4) and MCP, the system turns code changes into structured knowledge. The introduction of the **Automated Notifier** addresses the "silent failure" problem in CI/CD, where documentation fails to update without notifying the maintainers.
- **Implementation Objectives & Goals (구현 목적)**:
  - **Zero-Touch Documentation**: Automated generation and deployment triggered by Git events.
  - **Contextual Intelligence**: Enrichment of documentation using live web search (DuckDuckGo) to provide industry-standard context.
  - **Operational Observability**: Implement automated issue tracking for deployment failures to ensure the documentation pipeline remains healthy.
  - **Standardized Tooling**: Using MCP to expose repository intelligence to AI agents (Claude, Gemini) as a structured toolset.

## 🚀 2. Implemented Features & Core Capabilities (구현 기능 명세)
- **Core Implemented Features (주요 구현 기능)**:
  - **AI-Driven Synthesis**: Interprets Git diffs and source code into high-quality Markdown using advanced LLMs.
  - **Dual-Mode Deployment**: 
    - **Mode A (Wiki-only)**: Direct push to GitHub/GitLab Wiki repositories.
    - **Mode B (Repo-docs)**: Automated commits to the `docs/` directory within the source repository.
  - **Intelligent Incremental Reconciliation**: Fetches existing Wiki content to ensure new documentation builds upon, rather than overwriting, historical context.
  - **Automated Failure Alerting (New)**: Automatically creates a bug issue in the host repository (GitHub/GitLab) using `gh` or `glab` CLI if the deployment process fails, including full error context and metadata.
  - **MCP Toolset**: Provides a JSON-RPC 2.0 Stdio server to allow AI agents to interact with the repository.
- **Feature Matrix & Supported Platforms**:

| Feature | GitHub | GitLab | Local CLI | MCP Server |
| :--- | :---: | :---: | :---: | :---: |
| **Wiki Deployment** | ✅ | ✅ | ❌ | ❌ |
| **Repo-Docs (Mode B)** | ✅ | ✅ | ✅ | ❌ |
| **Incremental Update** | ✅ | ✅ | ✅ | ❌ |
| **AI Agent Tooling** | ❌ | ❌ | ❌ | ✅ |
| **Web Search Enrichment**| ✅ | ✅ | ✅ | ✅ |
| **Automated Issue Alerting** | ✅ | ✅ | ❌ | ❌ |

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
        I -->|Option A: Wiki-Only| J[Deploy to Wiki Repository]
        I -->|Option B: Repo-Docs| K[Auto-Commit to docs/Home.md]
        
        J --> L{Deployment Success?}
        K --> L
        
        L -->|No| M[FailureNotifier: Create Issue via gh/glab]
        L -->|Yes| N[Execution Completed]
    end
```

- **Core Components**:
  - **Agent (`pkg/agent`)**: Orchestrates the AI lifecycle, ensuring prompt compliance and cleaning LLM output.
  - **Analyzer (`pkg/analyzer`)**: Performs Git delta analysis and extracts project-wide metadata.
  - **Notifier (`pkg/notifier`)**: **[Core Update]** Detects deployment failures and utilizes local CLI tools (`gh` or `glab`) to log actionable issues for maintainers.
  - **MCP Orchestrator (`pkg/mcp`)**: Exposes local repository analysis as standard MCP tools.
  - **Wiki Deployer (`pkg/wiki`)**: Manages Git-over-HTTPS operations for Wiki/Repo updates.
  - **Searcher (`pkg/searcher`)**: Queries live web data to enrich documentation with technical best practices.

## ⚡ 4. Practical Usage & Scenarios (활용 및 사용 방법)
### 4.1. Prerequisites & Environment Setup
- **Runtime**: Go 1.26+
- **CLI Tools**: `git`, `gh` (GitHub CLI), or `glab` (GitLab CLI) — *Required for Automated Alerting*.
- **API Access**: Google AI Studio / Gemini API Key.
- **Permissions**: 
  - GitHub: `contents: write` AND `issues: write`.
  - GitLab: `write_repository` scope for tokens.

### 4.2. Environment Variables & Configurations
| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `GEMINI_API_KEY` | **Yes** | *None* | API key for Google AI Studio / Gemini models. |
| `WIKI_TYPE` | No | `github` | Target platform: `github` or `gitlab`. |
| `DEPLOY_MODE` | No | `A` | `A` (Wiki-only) or `B`/`repo-docs` (Source repo `docs/`). |
| `DOCS_LANGUAGE` | No | `en` | Target language for output (e.g., `en`, `ko`, `ja`). |
| `GEMINI_MODEL` | No | `gemma-4-26b-a4b-it` | The specific model identifier to invoke. |
| `GITHUB_TOKEN` | No | `${{ github.token }}` | Token for GitHub Wiki/Repo/Issue write access. |
| `GITLAB_TOKEN` | No | *None* | Token for GitLab Wiki/Project write access. |

### 4.3. Step-by-Step Usage Scenarios (활용 방법 시나리오)
- **Scenario A: Local CLI Execution**:
  ```bash
  export GEMINI_API_KEY="your_key"
  # Generate English docs and push to Wiki (Mode A)
  go run main.go -lang en -mode A
  ```

- **Scenario B: Container & Docker Execution**:
  ```bash
  docker run --rm \
    -e GEMINI_API_KEY="your_key" \
    -e DEPLOY_MODE="B" \
    -v $(pwd):/app/repo \
    -e REPO_PATH="/app/repo" \
    registry.gitlab.com/mireu-workflow/auto-docs:latest
  ```

- **Scenario C: Stdio MCP Server Integration**:
  Connect `auto-docs` to an AI client (e.g., Claude Desktop).
  ```json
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
  - **GitHub**: Uses `.github/workflows/auto-docs.yml`. Ensure the workflow has `issues: write` permissions to allow the `FailureNotifier` to create alerts.

## 🔍 5. Module & API/MCP Specification (상세 모듈 및 명세)
### 5.1. Core Packages
- **`pkg/notifier`**:
  - `NewFailureNotifier(cfg, analyzer)`: Initializes the notifier.
  - `NotifyWikiFailure(ctx, err)`: 
    - **Input**: Context and the deployment error.
    - **Logic**: Determines platform $\to$ Locates `gh` or `glab` $\to$ Constructs a detailed issue body with Git metadata $\to$ Executes CLI command.
    - **Output**: Creates an issue with label `bug` and assigned user `Mireu-Lab`.

- **`pkg/analyzer`**:
  - `GetGitDiff(ctx, revision)`: Returns the delta of code changes.
  - `GetGitMetadata(ctx)`: Returns branch name, commit hash, and version.

### 5.2. MCP Tool Definitions
| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| `git_diff_analyzer` | None | Summarizes recent changes in the repository. |
| `source_reader` | `file_path` | Reads specific file contents for context. |

## 🔄 6. CI/CD & Automation Pipelines (CI/CD 파이프라인)
### 6.1. GitHub Actions
- **File**: `.github/workflows/auto-docs.yml`
- **Triggers**: `push` to `main` or `master` branches, or `workflow_dispatch`.
- **Permissions**:
  - `contents: write`: Required to update the Wiki or `docs/`.
  - `issues: write`: **[Critical Update]** Required for the `FailureNotifier` to create alert issues on failure.
- **Workflow Steps**:
  1. Checkout code (`fetch-depth: 0`).
  2. Setup Go environment.
  3. Build the `auto-docs` binary.
  4. Execute `./auto-docs` with environment variables for Gemini and GitHub.

### 6.2. GitLab CI
- **File**: `.gitlab-ci.yml`
- **Stages**: `build` $\to$ `generate-docs` $\to$ `deploy`.
- **Runner**: Uses Docker-based runners to ensure a consistent Go environment.

## 🛠️ 7. Troubleshooting & FAQ (문제 해결 및 FAQ)

> [!TIP]
> If the documentation is not updating, check the "Issues" tab of your repository. The `auto-docs` engine will have automatically created a bug report there if a failure occurred.

| Error Scenario | Likely Cause | Resolution |
| :--- | :--- | :--- |
| **Wiki Push HTTP 403** | Insufficient permissions. | Ensure `GITHUB_TOKEN` has `contents: write` permission. |
| **Issue Creation Failed** | Missing CLI or permission. | Ensure `gh` or `glab` is installed in the runner and `issues: write` is enabled. |
| **Gemini API Error** | Invalid or expired key. | Verify `GEMINI_API_KEY` in your repository secrets. |
| **Empty Diff Summary** | No changes detected. | Ensure you are running the tool on a branch with actual commit deltas. |

> [!WARNING]
> For GitHub Wiki deployment, ensure the Wiki has been initialized (at least one page exists). An uninitialized Wiki may cause the deployment to fail.