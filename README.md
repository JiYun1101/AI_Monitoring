# 🚀 AI Agent 관제 대시보드

> **여러 AI Agent와 LLM 모델의 정보 수집, 답변 생성·검증·수정 과정을 실시간으로 시각화하고 관리하는 Multi-Agent 실행 관제 대시보드입니다.**

<img width="734" height="399" alt="520025088245406094 (4) png" src="https://github.com/user-attachments/assets/e33b9bed-a847-4ec1-9c7c-0d9ad0c16f9e" />
<img width="736" height="552" alt="520025088245406094 (3) png" src="https://github.com/user-attachments/assets/b9f25626-cddb-4888-a84a-a460652221c9" />
<img width="736" height="414" alt="520025088245406094" src="https://github.com/user-attachments/assets/0cc38b7f-184c-4712-82fa-1bf98efac567" />



현재 LLM 서비스는 단일 챗봇을 넘어 Multi-Agent 구조로 빠르게 확장되고 있습니다. 본 프로젝트는 운영자 관점에서 복잡한 Agent의 실행 흐름을 한눈에 추적하고, 비용과 지연시간을 최적화하며, 실패한 단계를 디버깅 및 재실행할 수 있는 강력한 모니터링 환경을 제공합니다.

---

## 📌 Key Features (주요 기능)

### 1. 실시간 Multi-Agent 워크플로우 시각화 (Read)
* **Agent Flow Tracking:** 각 Agent가 어떤 작업을 수행하고 있는지, 정보 수집부터 답변 생성·검증·수정까지의 전 과정을 파악할 수 있는 파이프라인 뷰를 제공합니다.
* **실시간 상태 관제:** WebSocket 또는 Server-Sent Events(SSE)를 활용하여 각 Agent의 실행 상태(대기/진행/완료/실패)를 실시간으로 업데이트합니다.

### 2. 에이전트 및 모델 성능 비교 분석 (Read)
* **메트릭 대시보드:** 프롬프트별, 모델별 답변 차이를 수치화하여 시각적인 차트와 테이블로 제공합니다.
* **비용 & 지연시간(Latency) 추적:** 어떤 에이전트와 LLM 모델이 가장 많은 비용과 지연시간을 발생시켰는지 병목 구간을 찾아냅니다.

### 3. 장애 디버깅 및 워크플로우 제어 (Update / Delete)
* **오류 지점 추적:** 에이전트 실행 중 어느 단계에서 실패했는지 즉각적으로 파악할 수 있는 트레이싱(Tracing) 로그를 제공합니다.
* **재실행 & 제어:** 실패한 특정 단계부터 컨텍스트를 유지한 채 **재실행(Retry)**하거나, 진행 중인 에이전트 태스크를 중지할 수 있습니다.

### 4. 프롬프트 및 에이전트 구성 관리 (Create / Update / Delete)
* **시나리오 생성 (Create):** 특정 목표를 달성하기 위한 AI-Agent 조합 및 프롬프트 템플릿을 설정하고 대시보드에 등록합니다.
* **설정 수정 및 최적화 (Update):** 성능 지표를 기반으로 Agent의 역할, 연결 구조, 프롬프트를 대시보드 내에서 즉시 수정합니다.

---

## 🛠 Tech Stack (기술 스택)

### Frontend
* **Framework:** React.js / Next.js (TypeScript)
* **State Management:** Zustand / TanStack Query (React Query)
* **Visualization:** React Flow (워크플로우 시각화), Recharts / Chart.js (성능 메트릭)
* **Styling:** Tailwind CSS / Shadcn UI

### Backend & Infrastructure (예시 - 프로젝트 환경에 맞게 수정 가능)
* **Framework:** FastAPI / Node.js
* **Database:** PostgreSQL (메타데이터 및 로그), Redis (실시간 큐 및 캐싱)
* **Communication:** WebSockets / gRPC

---

## 🎯 Target Audience (타깃 고객)

* **목표 지향적 에이전트 사용자:** 단순 대화를 넘어, 명확한 비즈니스 목표를 가지고 AI-Agent를 조합 및 제어하고자 하는 분
* **LLM 분석가 및 운영자:** 프롬프트 및 모델별(OpenAI, Anthropic, 오픈소스 LLM 등) 답변 품질과 효율성을 계량화하고 비교하고 싶은 분
* **AI 엔지니어:** Multi-Agent 시스템의 병목 구간(Latency, Cost)을 진단하고, 실패 시나리오를 디버깅하여 프로덕션 레벨의 안정성을 확보하고 싶은 분

---

## 📐 Architecture & Flow (시스템 구조)
