# 🚀 auto-docs v1.0.0-21-gb6553fd (main) User Guide & Technical Specification

> **[Executive Summary]**: auto-docs is an enterprise-grade AI technical documentation engine that leverages Google Gemini/Gemma 4 and the Model Context Protocol (MCP) to automatically analyze source code and Git diffs, generating and deploying comprehensive technical manuals to GitHub/GitLab Wikis or repository documentation folders.
> 
> * **Project Version**: `v1.0.0-21-gb6553fd`
> * **Target Branch**: `main`
> * **Last Updated**: 2026-10-31 09:18:56 UTC / 2026-10-31 18:18:56 KST

## 📖 1. Overview & Key Features
- **Project Overview**: The system automates the tedious process of keeping technical documentation in sync with code changes. By integrating with CI/CD pipelines, it inspects every commit, enriches the context via live web search (DuckDuckGo), and produces high-quality Markdown documentation that respects existing content through incremental reconciliation.
- **Key Features**:
  - **Dual Deployment Modes**: 
    - **Mode A (Wiki-only)**: Targets the dedicated Git repository of a GitHub/GitLab Wiki.
    - **Mode B (Repo-docs)**: Automatically commits and pushes documentation to the `docs/Home.md` path within the source repository, providing a reliable fallback if Wikis are uninitialized.
  - **MCP (Model Context Protocol) Integration**: Operates as a standard JSON-RPC 2.0 Stdio server, allowing AI agents (like Claude Desktop or IDE-based agents) to use `auto-docs` as a tool for code analysis, file reading, and web searching.
  - **Incremental Context Reconciliation**: Unlike standard generators that overwrite files, this system fetches the existing `Home.md` from the Wiki first, ensuring that previous documentation context is maintained and updated rather than replaced.
  - **Live Web Enrichment**: Uses DuckDuckGo search to pull the latest technical context regarding frameworks and libraries used in the diff, ensuring documentation is contextually accurate.

## 🏗️ 2. System Architecture & Workflow

### 2.1. Architecture Diagram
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

### 2.2. Core Components
- **Agent (`pkg/agent`)**: The orchestrator of the AI lifecycle. It handles prompt construction, manages the Gemini API interaction, and implements the `cleanReportOutput` logic to ensure pure Markdown is returned.
- **Analyzer (`pkg/analyzer`)**: Responsible for deep code inspection. It extracts Git diffs, reads source file contents, and summarizes project metadata.
- **MCP Orchestrator & Server (`pkg/mcp`, `pkg/mcpserver`)**: Implements the Model Context Protocol. It exposes the system's capabilities (search, read, diff) as standardized tools for LLM consumers.
- **Wiki Deployer (`pkg/wiki`)**: Manages the complexities of Git transport. It handles authentication token injection (e.g., converting `gitlab-ci-token` to `oauth2` with a PAT) and decides whether to push to a remote Wiki or the local repository.
- **Searcher (`pkg/searcher`)**: A specialized module for real-time web querying via DuckDuckGo to supplement the LLM's internal knowledge.

## ⚡ 3. Quick Start Guide

### 3.1. Prerequisites
- **Runtime**: Go 1.26+
- **Containerization**: Docker 24.0+ (for CI/CD and isolated execution)
- **CLI Tools**: `git`, `gh` (GitHub CLI), or `glab` (GitLab CLI)
- **API Access**: A valid Google AI Studio / Gemini API Key.

### 3.2. Environment Variables & Configurations
| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `GEMINI_API_KEY` | **Yes** | *None* | API key for Google AI Studio / Gemini models. |
| `WIKI_TYPE` | No | `github` | Target platform: `github` or `gitlab`. |
| `WIKI_REPO_URL` | No | *Auto-detected* | The Git URL of the Wiki repository. |
| `DEPLOY_MODE` | No | `A` | `A` for Wiki-only, `B` or `repo-docs` for source repo `docs/`. |
| `DOCS_LANGUAGE` | No | `en` | Output language (`en`, `ko`, `ja`, `zh`, etc.). |
| `GEMINI_MODEL` | No | `gemma-4-26b-a4b-it` | The specific Gemini/Gemma model to invoke. |
| `GITHUB_TOKEN` | No | `${{ github.token }}` | Token for GitHub Wiki deployment. |
| `GITLAB_TOKEN` | No | *None* | Token for GitLab Wiki/Project deployment. |

### 3.3. Usage Commands

#### CLI Execution (Local/Development)
```bash
# 1. Set your API Key
export GEMINI_API_KEY="your_api_key_here"

# 2. Generate default documentation (English, Mode A)
go run main.go

# 3. Generate documentation in Korean and use Repo-Docs mode
go run main.go -lang ko -mode B
```

#### Docker Execution
```bash
docker run --rm \
  -e GEMINI_API_KEY="your_api_key_here" \
  -e DEPLOY_MODE="B" \
  -v $(pwd):/app/repo \
  -e REPO_PATH="/app/repo" \
  registry.gitlab.com/mireu-workflow/auto-docs:latest
```

#### MCP Server Mode
To use `auto-docs` as a tool within Claude Desktop or other MCP-compatible clients:
```bash
# Add this to your mcp_config.json
{
  "mcpServers": {
    "auto-docs": {
      "command": "/path/to/auto-docs-binary",
      "args": ["--mcp-server"],
      "env": {
        "REPO_PATH": "/your/project/path",
        "GEMINI_API_KEY": "your_key"
      }
    }
  }
}
```

## 🔍 4. Module & API/MCP Specification

### 4.1. MCP Tool Definitions
When running in `--mcp-server` mode, the following tools are exposed via JSON-RPC 2.0:

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| `git_diff_analyzer` | None | Returns a summary of changes and the list of files modified in the recent commit. |
| `filesystem_reader` | `path` (string) | Reads the content of a specific file within the repository. |
| `read_file` | `path`, `start_line`, `end_line` | Reads a specific range of lines from a file. |
| `code_search` | `query` (string) | Executes a regex/symbol search across the codebase using `git grep`. |
| `duckduckgo_search`| `query` (string) | Performs a live web search to fetch technical documentation context. |

### 4.2. CLI Flags
| Flag | Alias | Description |
| :--- | :--- | :--- |
| `--mcp-server` | - | Switches execution to Stdio MCP Server mode. |
| `--lang` | `--language` | Specifies the target language for the generated report. |
| `--mode` | `--deploy-mode`| Sets deployment strategy: `A` (Wiki) or `B` (Repo `docs/`). |

## 🔄 5. CI/CD & Automation Pipelines

### 5.1. GitHub Actions (`.github/workflows/auto-docs.yml`)
- **Trigger**: `push` events on `main` or `master` branches.
- **Permissions**: Requires `contents: write` to allow the `GITHUB_TOKEN` to push to the Wiki repository.
- **Workflow**:
  1. Checkouts full history (`fetch-depth: 0`) to enable diff analysis.
  2. Uses the `Mireu-Lab/auto-docs@v1` composite action.
  3. Automatically passes secrets (`GEMINI_API_KEY`, `GITHUB_TOKEN`) to the runner.

### 5.2. GitLab CI (`.gitlab-ci.yml`)
- **Stages**: `test` $\rightarrow$ `build-container` $\rightarrow$ `generate-docs`.
- **Workflow**:
  1. **Test**: Runs Go unit tests in a `golang:1.26-alpine` environment.
  2. **Build**: Builds a Docker image and pushes it to the GitLab Container Registry.
  3. **Generate**: Pulls the latest image and runs it via `docker run`, passing environment variables such as `CI_JOB_TOKEN` and `WIKI_REPO_URL`.

## 🛠️ 6. Troubleshooting & FAQ

> [!WARNING]
> **Git Push Permission Denied (Mode B)**
> When using `DEPLOY_MODE=B`, the CI runner must have write permissions to the source repository. In GitHub Actions, ensure the `GITHUB_TOKEN` has `contents: write` permissions. In GitLab, ensure the `PROJECT_ACCESS_TOKEN` or `GITLAB_TOKEN` has sufficient scopes.

> [!TIP]
> **Automated Token Resolution**
> The `pkg/config` module includes `ResolveWikiRepoURL`. If you provide a standard URL, the system will automatically attempt to inject your `GITHUB_TOKEN` or `GITLAB_TOKEN` into the URL to ensure authenticated Git operations succeed without manual URL construction.

**Q: Why is my documentation appearing in `./wiki_output/` instead of the Wiki?**
A: This occurs if the `WIKI_REPO_URL` is unreachable or if the deployment fails (e.g., a 404 error). Check your `WIKI_TYPE` and ensure the Wiki Git repository is actually initialized in your project settings.

**Q: Can I use a custom prompt for the AI?**
A: Yes. You can override the default persona and goal by setting the `GOAL_PROMPT` or `CUSTOM_GOAL_PROMPT` environment variable. This allows you to tailor the documentation style (e.g., "Write as a senior architect" vs "Write as a user manual").