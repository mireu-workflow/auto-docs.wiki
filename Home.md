# 🚀 auto-docs v1.0.0-19-g26c4fce (main) 사용설명서 & 시스템 명세서

> **[개요 요약]**: 이 프로젝트는 AI 에이전트와 Model Context Protocol(MCP)을 활용하여 소스코드 및 Git Diff를 자동으로 분석하고, 기술 문서를 생성하여 GitHub 또는 GitLab Wiki에 자동으로 배포하는 자동화 시스템입니다.
> 
> * **프로젝트 버전 (Version)**: `v1.0.0-19-g26c4fce`
> * **대상 브랜치 (Git Branch)**: `main`
> * **최종 업데이트 일시 (Last Updated)**: 2026-10-31 17:37:37 KST

## 📖 1. 개요 및 주요 기능 (Overview & Key Features)
- **프로젝트 개요**: 개발자가 코드를 수정하거나 새로운 기능을 추가할 때, AI가 변경 사항을 심층 분석하여 기술 명세서(Wiki)를 최신 상태로 유지하도록 돕는 자동화 도구입니다. MCP 표준을 준수하여 다양한 AI 모델 및 도구와 유연하게 연동됩니다.
- **주요 기능 (Key Features)**:
  - **AI 기반 코드 분석**: `pkg/analyzer`를 통해 소스코드의 구조와 변경된 Diff를 정밀하게 분석합니다.
  - **MCP(Model Context Protocol) 통합**: MCP Client/Server/Orchestrator 구조를 통해 외부 도구 및 LLM 서비스와 표준화된 방식으로 통신합니다.
  - **멀티 플랫폼 Wiki 배포**: GitHub Wiki(`gh` CLI 사용) 및 GitLab Wiki(`glab` CLI 사용)로의 자동 배포를 지원하며, 네트워크 문제 시 로컬 파일로 안전하게 저장(Fallback)합니다.
  - **CI/CD 자동화**: GitHub Actions 및 GitLab CI를 통해 코드 push 시 문서 생성 및 배포 파이프라인이 자동으로 실행됩니다.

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
    G --> H{Wiki Type}
    H -- GitHub --> I[GitHub Wiki via gh CLI]
    H -- GitLab --> J[GitLab Wiki via glab CLI]
    H -- Error/Not Found --> K[Local Fallback: ./wiki_output/]
    I --> L[Final Documentation]
    J --> L
    K --> L
```

### 2.2. 핵심 컴포넌트
- **Agent (`pkg/agent`)**: 전체 워크플로우를 제어하며, 분석과 배포 프로세스를 관리하는 지능형 중개자 역할을 합니다.
- **Analyzer (`pkg/analyzer`)**: 입력된 소스코드와 Diff를 해석하여 기술적 핵심 사항을 추출합니다.
- **MCP Orchestrator (`pkg/mcp`)**: MCP 프로토콜을 기반으로 클라이언트와 서버 간의 통신을 조율합니다.
- **Wiki Deployer (`pkg/wiki`)**: 생성된 마크다운 보고서를 대상 저장소(GitHub/GitLab)의 Wiki에 푸시합니다. 최근 업데이트를 통해 원격 저장소 부재 시 로컬 저장 기능을 강화했습니다.

## ⚡ 3. 빠른 시작 가이드 (Quick Start Guide)

### 3.1. 사전 요구사항 (Prerequisites)
- **Runtime**: Go 1.26 이상
- **Container**: Docker 24+
- **CLI Tools**: 
  - GitHub 사용 시: `gh` CLI (GitHub CLI)
  - GitLab 사용 시: `glab` CLI (GitLab CLI)
  - 공통: `git`

### 3.2. 환경 변수 및 설정 (Environment Variables)
| 환경 변수명 | 필수 여부 | 기본값 | 설명 |
| :--- | :---: | :--- | :--- |
| `WIKI_TYPE` | 필수 | - | `github` 또는 `gitlab` 지정 |
| `WIKI_REPO_URL` | 필수 | - | 배포 대상 Wiki의 Git 클론 URL |
| `GEMINI_API_KEY` | 필수 | - | AI 분석을 위한 LLM API 키 |
| `GIT_USERNAME` | 선택 | - | Git 커밋에 사용할 사용자 이름 |
| `GIT_EMAIL` | 선택 | - | Git 커밋에 사용할 이메일 주소 |

### 3.3. 실행 방법 (Usage Commands)

- **CLI 실행 (로컬 개발용)**:
  ```bash
  go run main.go
  ```

- **Docker 실행 (컨테이너 환경)**:
  ```bash
  docker build -t auto-docs .
  docker run -e WIKI_TYPE=github -e WIKI_REPO_URL=https://github.com/user/repo.wiki.git -e GEMINI_API_KEY=your_key auto-docs
  ```

- **MCP Server 실행 (표준 입출력 방식)**:
  ```bash
  go run main.go --mode server
  ```

## 🔍 4. 상세 모듈 및 API/MCP 명세 (Module & API Specification)

### 4.1. 주요 패키지 명세
#### `pkg/mcp` (Orchestrator)
- **역할**: MCP 클라이언트와 서버 간의 메시지 교환 및 도구 실행 관리.
- **핵심 구조체**: `Orchestrator` - 여러 MCP 세션을 관리하고 도구 호출을 중개합니다.

#### `pkg/wiki` (Deployer)
- **`FetchExistingWikiContent() (string, error)`**: 기존 Wiki의 `Home.md` 내용을 가져와 업데이트 시 참조합니다.
- **`Deploy(reportContent string) error`**: 생성된 내용을 바탕으로 실제 배포를 수행합니다.
  - **Fallback 로직**: `git clone` 실패 시(예: Repository not found), 에러를 내뿜는 대신 `./wiki_output/Home.md`에 파일을 저장하여 파이프라인 중단을 방지합니다.

### 4.2. MCP 도구 (Tools) Interface
시스템은 MCP 표준에 따라 다음과 같은 기능적 도구를 노출할 수 있습니다:
- `analyze_code`: 코드 베이스 분석 요청.
- `search_web`: `pkg/searcher`를 통한 실시간 웹 정보 검색.
- `generate_docs`: 분석 결과를 바탕으로 마크다운 생성.

## 🔄 5. CI/CD & 자동화 파이프라인 (CI/CD Pipeline)

### 5.1. GitHub Actions (`.github/workflows/auto-docs.yml`)
- **트리거**: `push` 이벤트 (특히 `main` 브랜치).
- **단계**:
  1. **Checkout**: 소스코드 및 설정 파일 체크아웃.
  2. **Setup Go**: Go 환경 구축.
  3. **Run Auto-Docs**: `auto-docs` 실행 (Secret `GEMINI_API_KEY`, `WIKI_REPO_URL` 활용).
  4. **Wiki Deployment**: 생성된 문서가 Wiki 저장소로 자동 Push.

### 5.2. GitLab CI (`.gitlab-ci.yml`)
- **Stages**: `test` $\rightarrow$ `build-container` $\rightarrow$ `generate-docs` $\rightarrow$ `deploy`.
- **특징**: GitLab Runner를 통해 Docker 컨테이너 환경에서 독립적인 문서 생성 프로세스를 수행합니다.

## 🛠️ 6. 문제 해결 및 FAQ (Troubleshooting & FAQ)

> [!WARNING]
> **Wiki Push 권한 오류 (HTTP 403)**
> GitHub/GitLab의 Personal Access Token(PAT) 권한이 `repo` 또는 `write_repository` 권한을 포함하고 있는지 확인하십시오. `gh` 또는 `glab` CLI가 적절히 인증되었는지 확인이 필요합니다.

> [!TIP]
> **Wiki 저장소가 생성되지 않았을 때**
> GitHub Wiki의 경우, 웹 UI에서 최소 한 번은 페이지를 생성해야 Git 클론이 가능한 원격 저장소가 활성화됩니다. 만약 저장소가 없다면 시스템은 자동으로 `./wiki_output/Home.md`에 결과물을 저장합니다.

**Q: 문서가 Wiki에 반영되지 않고 로컬에만 저장됩니다. 왜 그런가요?**
A: `git clone` 과정에서 "Repository not found" 또는 "fatal: repository" 오류가 발생했기 때문입니다. `WIKI_REPO_URL`이 정확한지, 혹은 Wiki 기능이 활성화되어 있는지 확인하십시오.

**Q: MCP 서버 연동 시 통신이 안 됩니다.**
A: MCP Client와 Server 간의 `Transport` 설정(stdio 또는 HTTP)이 일치하는지 확인하십시오. `pkg/mcpclient`와 `pkg/mcpserver`의 설정을 점검하십시오.