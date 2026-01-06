# ✈️ K-Trip Agent: 외국인 대상 AI 한국 여행 가이드

> **"단순한 챗봇을 넘어, 보고 듣고 검색하는 능동형 여행 에이전트"**
>> Local LLM과 Hybrid RAG, 그리고 Multi-modal 기능을 결합하여 환각(Hallucination)을 줄이고 최신 정보를 제공하는 Full-Stack AI 애플리케이션입니다.


## 📖 프로젝트 개요 (Overview)

**K-Trip Agent**는 한국을 방문하는 외국인을 위해 개인화된 여행 코스를 추천하고, 실시간 질의응답을 제공하는 AI 서비스입니다.

사용자가 선택한 여행 취향(이미지)을 기반으로 맞춤형 가이드를 시작하며, 대화 도중 **이미지 인식**, **실시간 웹 검색**, **벡터 데이터베이스 기반의 정밀 정보 제공**을 통해 풍부한 여행 경험을 선사합니다.


### 🎯 핵심 목표

* **Local LLM 활용**: **Midm 2.0**을 온프레미스(Ollama)로 구동하여 비용 효율성 및 데이터 보안 확보
* **정확도 향상 (Advanced RAG)**: BM25(키워드)와 Vector(의미) 검색을 결합한 Hybrid Search 및 Reranking 적용
* **멀티모달 인터랙션**: 텍스트뿐만 아니라 이미지를 이해하고 장소를 추론하는 Vision 기능 구현
* **에이전트 라우팅 (Routing)**: 사용자의 의도(단순 대화 vs 검색 필요)를 파악하여 최적의 도구를 호출하는 지능형 라우터 구현

---

## 🛠️ 시스템 아키텍처 (System Architecture)

<img width="2351" height="1275" alt="image" src="https://github.com/user-attachments/assets/173c6a9d-e851-4a05-9f5c-77819c76b919" />

### 🔹 데이터 흐름 (Data Flow)

1. **Input**: 사용자가 텍스트 또는 이미지를 업로드합니다.
2. **Routing**: 소형 모델(GPT-4o-mini)이 질문을 분석하여 `Chat`(일반 대화) 또는 `Search`(검색 필요) 모드로 분기합니다.
3. **Retrieval**: 여행 정보가 필요할 경우, Qdrant(Vector)와 BM25(Keyword)에서 문서를 추출하고 `FlagReranker`로 재정렬(Reranking)하여 최적의 답변을 생성합니다.
4. **Generation**: **Midm 2.0**을 모델이 검색된 정보와 대화 문맥(Redis)을 바탕으로 최종 답변을 스트리밍합니다.

---

## 💻 기술 스택 (Tech Stack)

| Category | Technology | Description |
| --- | --- | --- |
| **Language** | Python 3.10+ | 주요 개발 언어 |
| **LLM & AI** | **Midm 2.0** | 메인 추론 엔진 (Local LLM) |
|  | OpenAI (GPT-4o/mini) | 의도 파악(Router) 및 Vision 처리에 활용 |
| **RAG & Search** | **Qdrant** | 고성능 벡터 데이터베이스 |
|  | **Rank-BM25** | 키워드 매칭을 위한 희소(Sparse) 검색 |
|  | **FlagEmbedding (BGE)** | Reranking을 통한 검색 품질 향상 |
|  | **Tavily API** | 최신 여행 정보 실시간 웹 검색 |
| **Backend** | **FastAPI** | 비동기 API 서버 및 스트리밍 응답 처리 |
| **Frontend** | **Streamlit** | 대화형 프로토타입 UI 구현 |
| **Infrastructure** | **Redis** | 대화 세션(Context Window) 및 히스토리 관리 |
|  | Docker | DB(Qdrant, Redis) 컨테이너화 및 배포 환경 구성 |

---

## ✨ 주요 기능 상세 (Key Features)

### 1. Hybrid RAG & Reranking 구현 (`src/tools/rag.py`)

단순 벡터 검색의 한계를 극복하기 위해 **Hybrid Search**를 구현했습니다.

* **Vector Search (Semantic)**: 문맥적 의미가 유사한 문서를 Qdrant에서 검색
* **BM25 (Lexical)**: 고유명사(지명, 상호명) 매칭을 위해 키워드 검색 병행
* **Reranking**: 추출된 후보군을 `BAAI/bge-reranker-large`로 재채점하여 상위 문서의 정확도 대폭 향상

### 2. 지능형 라우팅 에이전트 (`src/agent/chat_agent.py`)

모든 질문을 LLM이 바로 처리하지 않고, **Router**가 개입하여 효율성을 높였습니다.

* `routing_with_gpt`: 질문이 "맛집 찾기"인지 "일상 대화"인지 판단
* **Tool Calling**: 검색이 필요하면 `Tavily API`를 호출하고, 그렇지 않으면 내부 지식을 사용
* **Vision Capability**: 이미지가 업로드되면 GPT Vision 모델을 통해 "경복궁", "남산타워" 등의 장소를 자동으로 식별 후 대화 진행

### 3. 세션 기반 메모리 관리 (`src/memory/RedisMemory.py`)

* **Redis**를 활용하여 사용자 IP별로 대화 맥락을 저장합니다.
* **Window Buffer**: 무한정 길어지는 토큰 비용을 방지하기 위해 최근 N턴의 대화만 유지하며 컨텍스트를 최적화했습니다.

### 🔗 시연 영상

https://www.youtube.com/watch?v=Hl6bes28DYI
