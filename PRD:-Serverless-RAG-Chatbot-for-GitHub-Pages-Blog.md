# Serverless RAG Chatbot for GitHub Pages Blog

당신은 시니어 AI 아키텍트이자 프론트엔드 엔지니어입니다. 아래의 PRD와 IP를 기반으로 GitHub Pages에 호스팅되는 정적 기술 블로그용 '서버리스 RAG 챗봇' 기능을 구현해 주세요. 모든 코드는 프로덕션 수준의 예외 처리와 주석을 포함해야 합니다.

## 1. PRD (Product Requirement Document)

### 목적
독자가 블로그를 이탈하지 않고, 기술 블로그의 전체 포스트(Markdown) 내용을 바탕으로 질문하고 답변을 받을 수 있는 RAG 기반 챗봇 컴포넌트를 구축한다. 백엔드 서버 없이 GitHub Pages의 정적 호스팅 환경에서 100% 동작해야 한다.

### 아키텍처 (Serverless RAG)
1. **Build-time (Data Pipeline)**: 
   - 빌드 스크립트가 `_posts/` 디렉토리의 모든 마크다운 파일을 읽어 청킹(Chunking)한다.
   - `@xenova/transformers`를 사용해 로컬에서 텍스트 임베딩을 생성하고 `public/vector_store.json`으로 저장한다.
2. **Runtime (Client-side)**:
   - 사용자가 질문을 입력하면, 브라우저에서 `@xenova/transformers` WebAssembly를 사용해 질문을 실시간 임베딩한다.
   - 정적 파일인 `vector_store.json`을 fetch하여 코사인 유사도(Cosine Similarity)를 계산하고 상위 3개의 청크를 검색한다.
   - 검색된 문맥(Context)과 사용자의 질문을 조합하여 LLM API (OpenAI 등)를 호출하고 스트리밍으로 답변을 렌더링한다.

### 요구사항
- **UI/UX**: 우측 하단에 플로팅되는 채팅 버튼과 팝업되는 채팅창. TailwindCSS 사용.
- **보안/설정**: 클라이언트에 하드코딩된 API 키가 없어야 함. 챗봇 최초 실행 시 사용자가 자신의 LLM API Key(OpenAI)를 입력할 수 있는 설정(Settings) 뷰 제공. (로컬 스토리지에 저장)
- **성능**: 브라우저 내 임베딩 모델 로딩 중 상태를 명확히 표시(Loading state). `all-MiniLM-L6-v2` 모델 사용 권장.

---

## 2. IP (Implementation Plan)

아래 단계에 따라 코드를 작성하고 파일을 생성해 주세요. 한 단계를 완료하면 다음 단계를 진행할지 저에게 물어봐 주세요.

### Step 1: 의존성 패키지 설치 및 타입 정의
- `package.json`에 필요한 패키지 추가: `@xenova/transformers`, `lucide-react`, `gray-matter`, `marked` (또는 프로젝트에 맞는 마크다운 파서)
- RAG 문서 청크와 벡터를 위한 TypeScript 인터페이스(타입) 정의 파일(`types/rag.ts`) 생성.

### Step 2: 빌드 타임 벡터 인덱스 생성 스크립트
- `scripts/generate-vector-store.js` 작성.
- 프로젝트의 마크다운 파일들을 읽고 frontmatter와 본문을 분리하여 의미 단위로 청킹.
- `@xenova/transformers`의 `pipeline('feature-extraction', 'Xenova/all-MiniLM-L6-v2')`를 로드하여 각 청크의 임베딩 배열을 생성.
- `public/vector_store.json`으로 결과물 출력.
- `package.json`의 `scripts`에 `generate-embeddings` 명령어 추가.

### Step 3: 클라이언트 사이드 RAG 유틸리티 구현
- `utils/ragClient.ts` 작성.
- `vector_store.json`을 `fetch`하는 로직 구현.
- 브라우저용 `@xenova/transformers` 파이프라인 싱글톤 팩토리 패턴 구현 (중복 로드 방지).
- 사용자 쿼리를 임베딩하고 코사인 유사도를 계산하여 Top-K 컨텍스트를 반환하는 함수 구현.

### Step 4: UI 컴포넌트 구현 (Chatbot & Settings)
- `components/RagChatbot.tsx` 작성.
- 상태 관리 (채팅 내역, 로딩 상태, API Key 설정 상태).
- 사용자가 API 키를 입력하고 로컬스토리지에 저장하는 설정 화면.
- 질문 입력 -> [임베딩 및 유사도 검색] -> [OpenAI API Fetch] -> 스트리밍 응답 렌더링을 처리하는 메인 채팅창 UI.
