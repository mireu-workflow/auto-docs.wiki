# 🚀 auto-docs v1.0.0-20-g4b4fc02 (main) 사용설명서 & 시스템 명세서

> **[개요 요약]**: 이 프로젝트는 AI 에이전트와 Model Context Protocol(MCP)을 활용하여 소스코드 및 Git Diff를 자동으로 분석하고, 기술 문서를 생성하여 GitHub/GitLab Wiki 또는 소스 저장소 내 `docs/` 디렉토리에 자동으로 배포하는 자동화 시스템입니다.
> 
> * **프로젝트 버전 (Version)**: `v1.0.0-20-g4b4fc02`
> * **대상 브랜치 (Git Branch)**: `main`
> * **최종 업데이트 일시 (Last Updated)**: 2026-10-31 17:39:53 KST

## 📖 1. 개요 및 주요 기능 (Overview & Key Features)
- **프로젝트 개요**: 개발자의 코드 변경 사항을 AI가 실시간으로 분석하여 기술 문서를 최신화합니다. 특히 Wiki 저장소가 활성화되지 않은 환경에서도 문서를 안전하게 배포할 수 있도록 **유연한 배포 모드(Deploy Mode)** 기능을 강화하였습니다.
- **주요 기능 (Key Features)**:
  - **AI 기반 심층 분석**: `pkg/analyzer`를 통해 변경된 코드의 맥락과 프로젝트 구조를 파악합니다.
  - **MCP 표준 통합**: MCP Client/Server/Orchestrator를 통해 외부 도구 및 LLM(Gemini/Gemma)과 표준화된 방식으로 연동됩니다.
  - **지능형 배포 전략 (Dual Deployment Modes)**:
    - **Mode A (Wiki-only)**: 기본 모드로, 대상 Wiki 저장소 접근 실패 시 로컬(`./wiki_output/`)에 저장합니다.
    - **Mode B (Repo-docs push)**: Wiki 접근 실패 시, 현재 저장소의 `docs/Home.md` 경로로 문서를 직접 커밋 및 푸시하여 코드와 문서를 동기화합니다.
  - **실시간 컨텍스트 보완**: DuckDuckGo 검색을 통해 최신 기술 트렌드 및 외부 라이브러리 정보를 문서에 반영합니다.

## 🏗️ 2. 시스템 아키텍처 & 워크플로우 (Architecture & Workflow)

### 2.1. 아키텍처 구조도
```mermaid
graph TD
    A[Git Push / CI Trigger] --> B[Agent & Analyzer]
    B --> C{MCP Orchestrator}
    C --> D[MCP Client]
    C --> E[MCP Server]
    D --> F[Searcher / External Tools]
    B --> G[Wiki Deployer]
    G --> H{Wiki Repo Found?}
    H -- Yes --> I[Deploy to Wiki via gh/glab CLI]
    H -- No --> J{Deploy Mode?}
    J -- Mode A: Wiki-only --> K[Fallback: Save to ./wiki_output/Home.md]
    J -- Mode B: Repo-docs --> L[Auto-commit & Push to docs/Home.md]
    I --> M[Final Documentation]
    K --> M
    L --> M
```

### 2.2. 핵심 컴포넌트
- **Agent (`pkg/agent`)**: 분석부터 배포까지의 전체 생명주기를 관리합니다.
- **Analyzer (`pkg/analyzer`)**: Git Diff 및 소스 코드를 읽어 기술적 핵심을 추출합니다.
- **MCP Orchestrator (`pkg/mcp`)**: MCP 프로토콜을 사용하여 AI 모델과 도구 간의 메시지 교환을 중개합니다.
- **Wiki Deployer (`pkg/wiki`)**: 배포 대상(Wiki 또는 Repo Docs)을 결정하고 실제 Git 작업을 수행합니다.

## ⚡ 3. 빠른 시작 가이드 (Quick Start Guide)

### 3.1. 사전 요구사항 (Prerequisites)
- **Runtime**: Go 1.26 이상
- **Container**: Docker 24+
- **CLI Tools**: `git`, `gh` (GitHub용), `glab` (GitLab용)
- **API Key**: Gemini API Key (또는 Google AI Studio Key)

### 3.2. 환경 변수 및 설정 (Environment Variables)
| 환경 변수명 | 필수 여부 | 기본값 | 설명 |
| :--- | :---: | :--- | :--- |
| `WIKI_TYPE` | 필수 | `github` | `github` 또는 `gitlab` 지정 |
| `WIKI_REPO_URL` | 필수 | - | 배포 대상 Wiki의 Git 클론 URL |
| `GEMINI_API_KEY` | 필수 | - | AI 분석을 위한 API 키 |
| `DEPLOY_MODE` | 선택 | `A` | `A` (Wiki-only) 또는 `B` (Repo-docs push) |
| `DEPLOY_FALLBACK_MODE` | 선택 | `A` | `DEPLOY_MODE`가 없을 때 참조할 대체 변수 |
| `DOCS_LANGUAGE` | 선택 | `ko` | 문서 작성 언어 (`ko`, `en` 등) |

### 3.3. 실행 방법 (Usage Commands)

- **CLI 실행 (로컬 개발용)**:
  ```bash
  # 기본 모드 (Mode A) 실행
  go run main.go

  # 배포 모드를 Mode B (Repo-docs push)로 지정하여 실행
  go run main.go -mode B
  # 또는 별칭 사용
  go run main.go -deploy-mode repo-docs
  ```

- **Docker 실행**:
  ```bash
  docker run -e WIKI_TYPE=github \
             -e WIKI_REPO_URL=https://github.com/user/repo.wiki.git \
             -e DEPLOY_MODE=B \
             -e GEMINI_API_KEY=your_key \
             auto-docs
  ```

- **MCP Server 실행**:
  ```bash
  go run main.go --mcp-server
  ```

## 🔍 4. 상세 모듈 및 API/MCP 명세 (Module & API Specification)

### 4.1. 주요 패키지 및 구조체
#### `pkg/config`
- **`Config` 구조체**: 시스템의 모든 설정을 담고 있습니다.
  - `DeployMode (string)`: `"A"` (Wiki 전용) 또는 `"B"` (저장소 내 `docs/` 디렉토리 활용)를 가집니다.

#### `pkg/wiki`
- **`Deploy(reportContent string) error`**: 
  - Wiki 저장소 클론 실패 시, 설정된 `DeployMode`에 따라 분기 처리합니다.
- **`deployToSourceRepoDocs(reportContent string) error`**: (Mode B 전용)
  - 현재 프로젝트 내 `docs/` 디렉토리를 생성합니다.
  - `docs/Home.md` 파일을 생성하고 내용을 작성합니다.
  - `git add`, `git commit`, `git push origin HEAD`를 순차적으로 실행하여 문서를 자동 반영합니다.

### 4.2. CLI 플래그 (Flags)
| 플래그 | 별칭 | 설명 |
| :--- | :--- | :--- |
| `-mcp-server` | - | MCP Server 모드로 실행 (Stdio 기반) |
| `-lang` | `-language` | 문서 출력 언어 설정 (예: `ko`, `en`) |
| `-mode` | `-deploy-mode` | 배포 모드 설정 (`A` 또는 `B`/`repo-docs`) |

## 🔄 5. CI/CD & 자동화 파이프라인 (CI/CD Pipeline)

### 5.1. GitHub Actions (`.github/workflows/auto-docs.yml`)
- **트리거**: `push` 이벤트.
- **주요 단계**:
  1. 소스 및 환경 설정.
  2. `auto-docs` 실행 (Secret `GEMINI_API_KEY`, `WIKI_REPO_URL` 연동).
  3. `DEPLOY_MODE` 환경 변수를 통해 배포 전략 결정.

### 5.2. GitLab CI (`.gitlab-ci.yml`)
- **스테이지**: `test` $\rightarrow$ `build-container` $\rightarrow$ `generate-docs` $\rightarrow$ `deploy`.
- **특징**: Runner 환경에서 Docker를 사용하여 격리된 문서 생성 및 배포 수행.

## 🛠️ 6. 문제 해결 및 FAQ (Troubleshooting & FAQ)

> [!WARNING]
> **Mode B 실행 시 Git 권한 문제**
> Mode B(`repo-docs`)를 사용하여 소스 저장소에 직접 커밋하려면, CI 환경(GitHub Actions/GitLab CI)에서 사용하는 계정이 해당 저장소에 **Write 권한**을 가지고 있어야 합니다. 권한이 없을 경우 `git push` 단계에서 오류가 발생합니다.

> [!TIP]
> **Wiki 저장소가 없는 경우의 대응**
> 만약 GitHub Wiki 페이지를 한 번도 생성하지 않았다면 `WIKI_REPO_URL` 접근 시 `Repository not found` 오류가 발생합니다. 이때 `DEPLOY_MODE=B`를 설정하면 문서를 코드 저장소의 `docs/` 폴더에 안전하게 보관할 수 있습니다.

**Q: 문서가 Wiki가 아닌 로컬 폴더(`./wiki_output/`)에만 저장됩니다. 왜 그런가요?**
A: `WIKI_REPO_URL`이 유효하지 않거나, Wiki 기능이 비활성화되어 있어 `git clone`이 실패했기 때문입니다. 현재 `DEPLOY_MODE`가 `A`라면 로컬 저장이 기본 동작입니다.

**Q: `DEPLOY_MODE=B`를 사용했는데도 커밋이 안 됩니다.**
A: `git config`에 사용자 이름(`GIT_USERNAME`)과 이메일(`GIT_EMAIL`)이 설정되어 있는지 확인하십시오. CI 환경에서는 `GITHUB_ACTOR`나 `GITLAB_USER_LOGIN` 등을 통해 자동 설정되지만, 로컬에서는 직접 환경 변수를 제공해야 할 수 있습니다.