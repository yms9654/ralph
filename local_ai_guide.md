# Local Autonomous Development Guide: Ralph + OpenCode + Ollama (RTX 4090 Optimized)

이 문서는 **Ralph** (자율 루프), **OpenCode** (AI 코딩 에이전트), 그리고 **Ollama** (로컬 LLM)를 조합하여 강력한 로컬 자율 코딩 환경을 구축하는 가이드를 제공합니다. 특히 **NVIDIA RTX 4090 (24GB VRAM)** 환경에 최적화된 설정을 제안합니다.

---

## 1. 개요 및 장점

이 조합은 "내 컴퓨터에서 스스로 코딩하고 테스트하며 버그를 수정하는" 완전 로컬 AI 에이전트 환경을 제공합니다.

*   **보안과 프라이버시**: 코드가 외부 서버(OpenAI, Anthropic 등)로 전송되지 않습니다.
*   **비용 효율성**: API 비용 없이 무한한 반복(Iteration)이 가능합니다.
*   **자율성 (Ralph Loop)**: 단순히 코드를 생성하는 것을 넘어, 에러가 발생하면 스스로 코드를 수정하고 단위 테스트를 통과할 때까지 루프를 돕니다.

## 2. 하드웨어 최적화 (RTX 4090)

RTX 4090은 **24GB의 VRAM**을 보유하고 있어, 로컬 코딩 모델을 돌리기에 최상의 환경입니다.

| 추천 모델 | 파라미터 수 | 특징 |
| :--- | :--- | :--- |
| **Qwen2.5-Coder-32B-Instruct** | 32B | 현재 로컬 코딩 모델 중 가장 강력함 (4bit 양자화 시 20GB 내외 사용) |
| **DeepSeek-Coder-V2-Lite-Instruct** | 16B | 매우 빠르고 효율적인 코딩 성능 제공 |
| **Llama-3.1-8B-Instruct** | 8B | 가볍고 빠르며 범용적인 지시 이행 능력이 높음 |

> [!TIP]
> **4090 사용자라면 Qwen2.5-Coder-32B를 강력 추천합니다.** 24GB VRAM 안에서 충분한 컨텍스트(Context)를 유지하며 구동 가능합니다.

---

## 3. 구성 요소별 설정 가이드

### A. Ollama (Model Server)
Ollama를 통해 모델을 서빙하고, 충분한 컨텍스트 윈도우를 확보해야 합니다.

1.  **모델 설치**:
    ```bash
    ollama run qwen2.5-coder:32b
    ```
2.  **컨텍스트 최적화**: 에이전트가 전체 파일 구조를 이해할 수 있도록 `num_ctx`를 늘려줍니다. (Ollama 설정 파일에서 조정 가능)

### B. OpenCode (Agent SDK)
OpenCode는 실제 파일 I/O와 도구 실행을 담당하는 에이전트입니다.

*   **설치**: `npm install -g opencode` (혹은 관련 SDK 설치)
*   **연결**: Ollama의 API 엔드포인트(`http://localhost:11434/v1`)를 OpenAI 호환 API로 연동합니다.

### C. Ralph (Autonomous Loop)
Ralph는 "Ralph Wiggum" 컨셉의 자율 주행 루프를 구현합니다.

*   **작동 방식**: `todo.md` 등에 해야 할 일을 적어두면, 에이전트가 이 파일을 읽고 작업을 시작합니다.
*   **피드백 루프**: 작업 후 `npm test`나 `python pytest` 등을 실행하고, 실패하면 그 에러 메시지를 다시 모델에게 전달하여 수정하게 합니다.

### D. oh-my-opencode (Enhanced Plugin)
에이전트 다중 모델 오케스트레이션과 강화된 백그라운드 작업 관리를 위해 `oh-my-opencode` 플러그인을 권장합니다.
*   **설치**: `npm install -g oh-my-opencode` 후 `oh-my-opencode install`
*   **특징**: 멀티 에이전트, 백그라운드 작업, LSP/AST 도구 지원

### E. GitHub Issues 연동 (ralph-github-create-issues)
기획 문서(PRD)나 작업 목록을 바탕으로 GitHub Issue를 자동으로 생성하고 관리하기 위한 스킬/확장을 추가할 수 있습니다. 이를 통해 이슈의 계층 구조를 정의하고 에픽/서브 이슈를 자동 생성할 수 있습니다.
*   **활용 방안**: Ralph 자율 주행 과정에서 기획서를 분석하여 하위 이슈들로 분할 및 진행 상황 추적에 활용.

---

## 4. 권장 워크플로우

1.  **계획 단계**: `plan.md`에 구현하고자 하는 기능을 설명합니다.
2.  **자율 실행**: Ralph/OpenCode를 실행하여 로컬 모델이 코드를 작성하도록 합니다.
3.  **검증 단계**: 모델이 스스로 테스트를 돌리고, 성공 시 `git commit`까지 수행하도록 설정할 수 있습니다.
4.  **모니터링**: RTX 4090의 VRAM 사용량을 확인하며 컨텍스트 크기를 조절합니다.

---

## 5. 결론 및 향후 전망

RTX 4090은 현재 개인이 구축할 수 있는 가장 강력한 로컬 AI 개발 시스템의 핵심입니다. **Qwen2.5-Coder-32B**와 **Ralph**의 자율 루프 조합은 단순한 코딩 보조를 넘어, 실질적인 주니어 개발자 한 명분의 몫을 충분히 해낼 수 있는 잠재력을 가지고 있습니다.
