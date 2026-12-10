# RAG 인덱싱·검색 개발 참조

## 목적

RAG가 필요한 AI 서비스의 원본 문서 확보, 인덱서(문서 → 색인), 검색기(질문 → 근거 → 답변) 설계·개발 기준 제공.  
`design` 스킬은 3장 설계 항목을 AI 서비스 설계서 6장에 기록, `develop` 스킬은 4~7장으로 구현.

| 사용처 | 참조 범위 |
|--------|----------|
| `design` — `ai-service-design.md` 2.2.4·6장 | 1장 원본 문서 확보, 2장 적용 단계, 3장 설계 항목 |
| `develop` Phase 0 — `phase0-presetup.md` Step 4-1 | 1장 원본 문서 확보 |
| `develop` Phase 2 — `ai-service-dev.md` 5.2단계 | 2~8장 전체 |

> 라이브러리 API는 작성 시점(2026-12) 기준: chromadb 1.5, bm25s 0.3, kiwipiepy 0.25, PyMuPDF 2.2,  
> langchain-text-splitters, sentence-transformers 6. 구현 전 context7로 최신 API를 다시 확인.

---

## 1. 원본 문서 확보

RAG 품질의 상한은 원본 문서가 결정. 설계 단계에서 확보 방법을 정하고, 개발 시작 전에 문서를 준비.

### 1.1 확보 방법

| 방법 | 적합한 경우 | 확인 사항 | 보관 위치 |
|------|-----------|----------|----------|
| 실제 문서 제공 | 사용자·고객사가 약관·매뉴얼·FAQ·사내 규정을 보유 | 개인정보 포함 여부, 외부 반출 허용 범위, 공개 등급 | `rag-source/` (Git 제외) |
| 공개 문서 수집 | 공공기관·제조사·표준 문서 등 공개본이 존재 | 라이선스(재사용·상업 이용), 출처 URL, 수집일 | `rag-source/` (라이선스 허용 시 커밋) |
| 가상 문서 합성 | 실제 문서가 없거나 반출 불가, 개발·데모·평가용 | "가상" 표기, 실존 기업·인물·상품명 미사용 | `test-data/rag/` (커밋) |
| 기존 시스템 추출 | 공지·게시글·상담 이력 등이 DB·API에 존재 | 추출 권한, 가명처리, 갱신 주기 | 추출 스크립트 + `rag-source/` |

### 1.2 추천 규칙

1. 실제 문서가 있고 반출 가능 → **실제 문서 제공** (가명처리 필수)
2. 실제 문서가 없거나 반출 불가, 같은 성격의 공개본 존재 → **공개 문서 수집**
3. 둘 다 불가, 또는 MVP·데모 단계 → **가상 문서 합성** (실제 문서 확보 후 교체 계획 기록)
4. 원천이 DB 행(정형 데이터)이면 RAG보다 DB 조회·NL2SQL 우선 검토, 서술형 본문만 RAG 대상
5. 방법을 섞어도 됨 (예: 공개 약관 + 합성 상담 로그). 문서마다 확보 방법을 기록

- 가상 문서 합성 기준: 실제 문서의 구조(장·조·항, 표, 머리말·꼬리말, 쪽 번호)를 흉내 내야 인덱서 검증 가능  
  (평문 몇 줄짜리 합성 문서는 정제·청킹·표 처리를 검증하지 못함)
- 수량 기준: 평가 질문 20~25개(8장)의 정답 근거를 모두 담는 양. 문서 유형별 최소 2개

### 1.3 원천 목록 (`rag-source/sources.yaml`)

```yaml
# 문서마다 1개 항목. 인덱서가 처리 정책·문서 프로필로 사용
- file: terms/service-terms-v1.2.pdf
  acquisition: public            # provided | public | synthetic | extracted
  source_url: https://example.org/terms   # 공개 문서만
  license: CC-BY-4.0             # 공개 문서만
  doc_type: regulation           # 처리 정책 선택 키 (청킹 구분자·머리말 규칙)
  access_level: public           # public | internal | restricted
  version: "1.2"
  effective_date: 2026-01-01
```

- 실제 문서(`provided`, `extracted`)가 있으면 `rag-source/`를 `.gitignore`에 추가하고 `sources.yaml`만 커밋
- 원본에 개인정보가 있으면 인덱서 정제 단계(4.3)에서 가명처리. 원본 파일 자체는 저장소·이미지에 넣지 않음

---

## 2. 적용 단계 (기본선 → 확장)

모든 기법을 처음부터 넣지 않음. **기본선**으로 시작하고, 평가셋(8장)에서 **도입 신호**가 보일 때 하나씩 추가.

| 영역 | 기본선 (항상 적용) | 확장 (도입 신호가 보일 때) |
|------|-----------------|--------------------------|
| 원천 확인 | SHA-256 지문으로 바뀐 문서만 재처리 | 처리 정책·문서 프로필 변경 감지 |
| 문서 로드 | PyMuPDF 또는 텍스트 로더 | 표·다단·스캔본 많음 → Docling·OCR |
| 정제·가명처리 | 반복 머리말·꼬리말·쪽 번호 제거, 정규식 가명처리 | 자동 줄바꿈 복원, 테두리 없는 표 재구성 |
| 청킹 | 구분자 우선순위 분할, 512토큰·중첩 128토큰, 메타데이터 | 머리말 삽입, Contextual Retrieval |
| 임베딩 | 설계서 모델 1개, 같은 본문 벡터 재사용 | Late Chunking |
| 벡터DB | Chroma 영구 저장, 코사인 HNSW 기본값 | 10만 청크 이상 → HNSW 튜닝·관리형 DB |
| BM25 | Kiwi 토큰화 + bm25s, 고유명사 사용자 사전 | 별칭 사전 |
| 게시 | 새 세대 폴더에 만들고 검증 후 포인터 교체 | 게시 합격선·승인·보관 정책 |
| 검색 | Vector + BM25 가중 융합, 권한 필터 | 리랭크 |
| 판정·변환 | (없음: 근거 0건이면 「확인 필요」) | 질문유형 판정, 규칙 채점, 질문 변환 |
| 답변 | 근거만으로 답하고 문장마다 청크ID·인용문, 인용 검증 | — |

| 도입 신호 (평가셋 결과) | 추가할 기법 |
|----------------------|-----------|
| 정답 근거가 후보에는 있으나 상위 5개 밖 | 리랭크 |
| 코드·상품명 질문이 자주 빗나감 | 사용자 사전 보강, 별칭 사전 |
| 인사·잡담에도 검색 수행, 복합 질문에서 한쪽만 답함 | 질문유형 판정 (5.3) |
| 근거가 질문과 어긋나는데도 답변 생성 | 규칙 채점 + 질문 변환 (5.5·5.6) |
| 청크만으로는 대상(상품·조항)을 알 수 없음 | 머리말 삽입, Contextual Retrieval (4.4·4.9) |
| 문서 갱신 중 검색 결과가 섞임, 되돌리기 필요 | 게시 정책 (4.8) |

---

## 3. 설계 항목

`ai-service-design.md` 6장에 아래 항목을 결정값과 근거로 기록. develop은 이 값으로 구현.

| 단계 | 설계 항목 | 권장 출발값 |
|------|----------|-----------|
| 원본 문서 | 문서 유형·수량·확보 방법·공개 등급 | 1장 추천 규칙 |
| 문서 로드 | 로더 제품, OCR 여부 | PyMuPDF (라이선스 확인), OCR 없음 |
| 정제·가명처리 | 제거 대상과 찾는 기준, 개인정보 유형별 처리 방법 | 4.3 표 |
| 청킹 | 구분자 우선순위, 크기·중첩(단위), 메타데이터 구조, 머리말 삽입 여부 | 512·128 토큰 |
| 임베딩 | 모델·차원, 임베딩 대상(본문만/문맥 추가) | 설계서 LLM 제공자의 임베딩 모델 |
| 벡터DB | 제품, 컬렉션 구성, 필터용 메타데이터 | Chroma, 컬렉션 1개 |
| BM25 | 형태소 분석기, 사용자 사전·별칭 사전 대상 | Kiwi, 상품·기관 등 고유명사 |
| 게시 | 게시 전 승인 여부, 이전 세대 보관 개수 | 자동 게시, 3세대 보관 |
| 검색 | 검색 방식, 융합 방식·가중치, 후보 수, 리랭크 모델 | hybrid, 가중합 0.6:0.4, Top-K 5 |
| 권한 | 역할별 열람 가능 공개 등급, 소유자 필드 | 5.2 |
| 판정·변환 | 사용 여부, 기준값 출발값, 재검색·재작성 상한 | 5.5 표, 재검색 1회·재작성 2회 |
| 평가 | 평가셋 규모·질문 유형, 합격선 | 20~25문항, 8장 |

---

## 4. 인덱싱 파이프라인

```
원천 확인 → 문서 로드 → 정제·가명처리 → 청킹 → 임베딩 → 벡터DB 적재 → BM25 색인 → 게시
 (지문 비교)                                      (본문 해시로 벡터 재사용)        (같은 청크 집합 검증 후 포인터 교체)
```

- 인덱서는 API 서버와 분리된 배치 명령으로 실행 (`python -m app.rag_index_cli`). 서버 기동 시 색인 금지
- 벡터 색인과 BM25 색인은 **같은 청크 집합**으로 만들고, 둘 다 검증된 뒤 한 번에 게시
- `--dry-run`(변경 판정만), `--full`(전체 재색인) 옵션 제공

### 4.1 원천 확인

| 판정 | 조건 | 처리 |
|------|------|------|
| 동일 | 현재 SHA-256 = 활성 세대 manifest의 지문, 처리 정책 동일, 강제 재색인 아님 | 기존 청크 재사용 (로드~청킹 생략) |
| 변경·신규 | 지문 다름 또는 manifest에 없음 | 로드부터 다시 처리 |
| 삭제 | manifest에는 있으나 파일 없음 | 새 세대에서 제외 |
| 변경 없음 | 모든 파일 동일, 삭제 없음 | 색인 생략(no-op) 후 종료 |

- 처리 정책(문서 유형별 구분자·정제 규칙·청크 크기)이나 임베딩 설정이 바뀌면 해당 문서 전체를 변경으로 처리

### 4.2 문서 로드

| 제품 | 강점 | 주의 |
|------|------|------|
| PyMuPDF | 매우 빠름, 페이지·좌표 추출, `find_tables` | **AGPL**: 서비스에 넣어 배포하면 소스 공개 의무 → 공개 불가 시 상용 라이선스 또는 다른 로더 |
| pdfplumber | 좌표 기반 정밀 추출, MIT | 느림, OCR 없음 |
| Docling | 문단·제목·표(병합 셀) 구조 복원, OCR 내장, MIT | 느림(GPU 유리), HWP 미지원 |

- 페이지 번호를 메타데이터로 유지 (출처 표시용)
- 모든 페이지에서 텍스트가 나오지 않으면 OCR 필요 오류로 중단 (빈 문서를 조용히 색인하지 않음)
- HWP는 PDF·DOCX로 변환 후 투입. 표가 중요한 문서는 표본 PDF로 로더별 결과를 먼저 비교

### 4.3 정제·가명처리

| 대상 | 찾는 기준 | 처리 |
|------|----------|------|
| 머리말·꼬리말 | 여러 페이지의 맨 위·맨 아래 줄에 같은 문구 반복 (쪽 번호 숫자는 무시하고 비교) | 제거 |
| 쪽 번호 | `- 12 -`, `12/30`, `p.12` 같은 패턴만 있는 줄 | 본문에서 제거, 쪽 정보는 메타데이터 유지 |
| 공백·제어문자 | 연속 공백·빈 줄, 제어문자 | 정리 (제목·조항·문단 구분자는 보존) |
| 이름·회원 ID | 필드·정규식 + 문맥 확인 | 관계 유지 필요 시 가명 ID (같은 대상 = 같은 가명) |
| 전화·이메일·카드번호 | 정규식 | 유형 토큰 `[전화번호]` `[이메일]` `[카드번호]` |
| 생년월일·상세주소 | 정규식 + 문맥 | 범위 일반화 (30대, 서울시) |

- 가명 ID는 비밀 키를 섞은 해시(HMAC-SHA256 앞 16자리)로 생성해 역추적 불가. 키는 `.env`의 `RAG_PSEUDONYM_KEY`
- 확장: PDF 자동 줄바꿈 복원(줄이 본문 오른쪽 끝까지 찼는지 → 문서 내 붙여쓰기 빈도 → 형태소 분석 순으로 판정),  
  테두리 없는 표 재구성(같은 높이 글자 조각을 한 행으로, 12pt 이상 간격이면 다른 칸). 좌표가 필요하므로 로드 시점에 처리

### 4.4 청킹

**청크 = 메타데이터 + 본문.** 메타데이터는 출처 표시·검색 필터, 본문은 검색과 답변 근거.

| 설계 항목 | 결정 내용 |
|----------|----------|
| 1순위 구분자(하드 경계) | 섞이면 안 되는 대상 단위 (상품·조항·상담 건). 이 경계를 넘는 청크 금지 |
| 2순위 이하 구분자 | 조각 하나만 읽어도 뜻이 통하는 단위(항·문단·발화) → 문장 → 줄 → 공백 |
| 크기·중첩 | 512토큰·중첩 128토큰에서 시작, 평가셋으로 조정. 임베딩 모델 입력 한도 이내 |
| 메타데이터 | 문서 공통값은 상속(source·doc_type·version·access_level), 청크별 값은 계산(page·page_end·section·chunk_id·text_hash) |
| 표 | 표 행 경계에서 먼저 자르고, 잘린 뒤 청크에 머리글 행 반복 |

- 작은 조각은 크기 안에서 이어 붙이고, 큰 조각은 다음 순위 구분자로 더 자름
- `chunk_id`는 `{문서 키}:{구간 번호}:{본문 해시 앞 8자리}`처럼 재실행해도 같은 값이 나오게 생성
- **머리말 삽입 판단** (확장): 메타데이터 후보마다 ① 본문에 이미 있나(있으면 제외) ② 분할로 잃어버린 상위 정보인가  
  ③ 사용자가 질문에 쓰는 말인가 → 셋 다 통과한 항목만 머리말로 붙이고, 평가셋 A/B 실측으로 채택  
  (개인정보·가명 ID·자유 텍스트 라벨은 항상 제외. 머리말 길이는 청크 크기에서 미리 뺌)

### 4.5 임베딩

| 실행 방식 | 대표 모델 | 비고 |
|----------|----------|------|
| Cloud API | OpenAI text-embedding-3-small/large, Cohere embed | 호출 비용·데이터 전송 정책 확인 |
| Local | BGE-M3, multilingual-e5-large, KURE-v2(한국어) | 모델·실행 환경 직접 관리 |

- 기본은 **본문만** 임베딩. 메타데이터는 벡터DB에 함께 저장해 필터·출처에 사용
- 벡터 재사용: 모델·임베딩 설정이 같고 활성 세대에 같은 `text_hash`가 있으면 그 벡터를 가져와 새 세대에 다시 적재  
  (메타데이터만 바뀐 청크, `chunk_id`만 바뀐 청크도 재사용). 모델·설정 변경 또는 `--full`이면 전부 새로 임베딩
- 배치 단위 호출(예: 64개), 실패 시 재시도 후 중단 (일부만 임베딩된 세대는 게시하지 않음)

### 4.6 벡터DB 적재

- `chromadb.PersistentClient(path=세대 폴더)`의 컬렉션에 `upsert(ids, documents, embeddings, metadatas)`  
  (미리 계산한 벡터를 넣으므로 컬렉션에 임베딩 함수를 두지 않음)
- 컬렉션 설정: `configuration={"hnsw": {"space": "cosine", "ef_construction": 200, "ef_search": 100, "max_neighbors": 16}}`
- 메타데이터 값은 문자열·숫자·불리언만 저장 (None 제외)
- 컬렉션은 하나로 모으고 메타데이터(`doc_type`·`access_level`)로 구분. 임베딩 모델·차원이 다르면 분리
- ANN 튜닝은 1만 청크 이상에서 검토, 10만 이상 필수. 수억 건·메모리 부족이면 IVF 계열 DB 검토

### 4.7 BM25 색인

카드명·금액·코드처럼 글자가 같은 단어로 찾아 벡터 검색을 보완.

| 단계 | 처리 | 예 |
|------|------|-----|
| ① 표기 통일 | 소문자, 숫자 안 쉼표 제거 | `KB-PAY 30,000원` → `kb-pay 30000원` |
| ② 형태소 분석 | Kiwi, 내용어 품사만 남김(명사·동사/형용사 어간·외국어·숫자) | `결제하면` → `결제`·`하` 중 `결제` |
| ③ 원형 추가 | 금액·코드는 통째로도 추가 | `30000원`, `kb-pay` |
| ④ 사용자 사전 | 쪼개지면 안 되는 고유명사를 NNP로 등록 | `한빛 가족돌봄` → 한 토큰 |
| ⑤ 별칭 사전(확장) | 별칭 토큰을 정식명 토큰으로 치환 | `모아생활카드` → `한빛모아생활` |

- 색인과 질문에 **같은 토크나이저·사전**을 사용 (`rag_tokenizer.py` 공유)
- bm25s `method="lucene"`, `k1=1.5`, `b=0.75`. 점수를 색인 시 미리 계산하므로 k1·b 변경 시 재색인
- 별칭 생성: 정식명에서 접두어 떼기·띄어쓰기 없애기·「카드」 붙이기 등 규칙으로 자동 생성 →  
  일반 명사와 겹침·정식명 여러 개를 가리킴·두 글자 이하인 후보는 사람 검수. 약칭은 질문 로그에서 추가

### 4.8 게시

세대 = 같은 시점의 벡터·BM25·청크 본문·사전·manifest를 묶은 폴더. 게시 = 활성 포인터가 가리키는 세대 교체.

```
rag-index/
├── active_generation.json        # {"generation": "g-20261211-0930", ...}  ← 검색기가 읽는 유일한 진입점
└── generations/
    ├── g-20261210-1800/          # 이전 세대 (보관)
    └── g-20261211-0930/          # chroma/, bm25/, chunks.jsonl, manifest.json
```

1. 새 세대 폴더에서 만드는 동안 검색은 이전 세대 사용
2. 검증: 벡터 ID 집합 = BM25 청크 ID 집합 = `chunks.jsonl`, 벡터 차원 일치, 청크 수 > 0
3. 하나라도 실패하면 중단 (포인터는 이전 세대 유지)
4. 통과 시 임시 파일에 포인터를 쓰고 `os.replace`로 교체 (원자적). 이전 세대는 보관 개수만큼 유지
- 검색기는 요청마다 포인터의 세대를 확인하고, 바뀌었으면 새 세대를 다시 엶
- 확장: 게시 합격선(평가셋 점수), 담당자 승인 후 게시, 되돌리기(포인터를 이전 세대로) 절차

### 4.9 문맥 보강 기법 (확장)

| 기법 | 방식 | 효과·비용 |
|------|------|----------|
| Contextual Retrieval | 문서 전체 + 청크를 LLM에 주고 50~100토큰 문맥 설명을 생성해 청크 앞에 붙여 임베딩·BM25 색인 | 벡터·BM25 모두 개선, 청크마다 LLM 호출(프롬프트 캐싱 전제) |
| Late Chunking | 긴 문맥 임베딩 모델에 문서 전체를 통과시킨 뒤 청크 구간별로 토큰 벡터 평균 | LLM 비용 없음, BM25 효과 없음, 토큰 벡터를 주는 모델 필요 |

- 둘 다 평가셋으로 기준선과 비교한 뒤 채택. 질문에는 문맥을 붙이지 않음

---

## 5. 검색 워크플로우

```
질문+역할 → ① 권한 필터 → ② 질문유형 판정 → ③ 검색(Vector+BM25 → 융합 → 리랭크)
          → ④ 검색결과 판정 → ⑤ 답변 생성(인용) → ⑥ 답변 검증 → 답변 또는 「확인 필요」
```

| 단계 | 기본선 | 판단 방식 | 반복 상한 |
|------|-------|----------|----------|
| ① 권한 필터 | 적용 | 코드 규칙 (LLM 판단 금지) | — |
| ② 질문유형 판정 | 확장 | LLM 제안 + 코드 규칙 확정 | — |
| ③ 검색 | 적용 (리랭크는 확장) | 점수 계산 | — |
| ④ 검색결과 판정 | 확장 (기본선은 0건만 확인) | 코드 규칙 (LLM 없음) | 재검색 1회 |
| ⑤ 답변 생성 | 적용 | LLM 구조화 출력 | — |
| ⑥ 답변 검증 | 적용 | 코드 규칙 | 재작성 2회 |

- 분기는 모두 코드가 미리 정한 조건으로 결정(고정 워크플로우). LLM이 흐름을 고르는 Agentic RAG는 5.9 기준에서만 선택
- 끝내 근거가 부족하면 답을 지어내지 않고 「확인 필요」로 종료
- 단계별 판정 근거(점수·신호값·선택 기법)를 로그로 남김

### 5.1 패턴 선택

| 패턴 | 핵심 질문 | 도입 신호 | LLM 호출 |
|------|----------|----------|---------|
| Naive | (판단 없음) | 단순 Q&A, PoC | 1회 |
| Self-RAG | 검색할까? | 인사·잡담에도 검색, 근거 없는 답변 | 1~2회 |
| CRAG | 결과 맞나? | 찾아온 근거가 질문과 어긋남 | 2~3회 |
| Adaptive | 어떤 전략? | 단순·복합 질문이 섞임 | 2~4회 |
| Agentic | 어떻게 행동? | 여러 단계 조사·외부 도구가 필요 | N회 |

- 기본은 Naive로 시작해 신호별로 위 표의 패턴 하나씩 추가. 5장 흐름은 Self-RAG·Adaptive·CRAG 결합 형태

### 5.2 ① 권한 필터

- 볼 수 있는 청크를 **검색 전에** 거름. 권한 규칙은 `is_chunk_allowed` 한 벌만 두고  
  벡터 검색은 같은 규칙을 Chroma `where`로, BM25는 0/1 가중치 마스크로 적용
- 역할·소유자 값은 인증 정보에서 서버가 주입 (질문 문장이나 LLM 출력에서 읽지 않음)
- 회원번호 대신 가명 ID(4.3)로 비교

### 5.3 ② 질문유형 판정 (확장)

| 유형 | 판정 기준 | 다음 단계 |
|------|----------|----------|
| 잡담 | 업무 낱말(대상명·숫자·코드) 없음 | 검색 없이 답변 |
| 단순 | 묻는 대상·내용이 하나 | 원 질문으로 검색 |
| 복합 | 서로 다른 질문 2~3개 | 하위 질문마다 검색, 결과는 RRF로 합침 |

LLM 제안을 코드가 확정하는 규칙:

1. 알 수 없는 유형 → 단순
2. 잡담 판정이어도 업무 낱말이 있으면 → 단순 (업무 질문을 검색 없이 끝내는 쪽이 더 위험)
3. 복합인데 하위 질문이 1개 이하 → 단순
4. 하위 질문은 앞에서부터 최대 3개
5. 하위 질문들이 원 질문의 조건 낱말(대상명·숫자)을 빠뜨리거나 없던 조건을 만들면 → 단순

### 5.4 ③ 검색

| 항목 | 기본값 | 설명 |
|------|-------|------|
| Vector | 질문 임베딩 → Chroma `query(where=권한 필터)` | 점수 = 1 − 코사인 거리 |
| BM25 | 같은 토크나이저 → `get_scores(weight_mask=권한 마스크)` | 0점 제외 |
| 후보 수 | 각 검색 Top-K × 4 | Top-K 5 → 20개 |
| 융합 | 가중합: 검색별 최소-최대 정규화 후 Vector 0.6 + BM25 0.4 | 한쪽에만 나온 청크는 없는 쪽 0점 |
| RRF | Σ 1/(60 + 순위) | 하위 질문(복합) 결과 합칠 때 사용 |
| 리랭크(확장) | 융합 상위 Top-K × 2 → Cross-Encoder → Top-K | `BAAI/bge-reranker-v2-m3`(다국어), API(Cohere·Jina) |

- 리랭크는 **원 질문** 기준으로 채점 (변환 질의로 채점하지 않음)
- 리랭크 실패 시 융합 순위로 계속 진행하고 경고 기록 (검색 실패로 처리하지 않음)
- MMR(다양성)은 같은 내용 청크가 상위를 독점할 때만 검토

### 5.5 ④ 검색결과 판정 (확장)

| 신호 | 기준 | 판정 역할 |
|------|------|----------|
| 결과 건수 | 0건 | 부정확 |
| 주 점수 (리랭크 시 리랭크 점수, 아니면 Vector 점수) 1위 | 하한·상한 | 하한 미만 부정확, 상한 이상이어야 정확 |
| 핵심어 일치 | 질문의 대상명·숫자·코드가 결과에 있음 | 없으면 정확 불가 |
| 대상 일치 | 질문이 가리킨 대상 = 1위 청크의 대상 | 다르면 정확 불가 |
| 점수 격차 | 1위 − 다른 대상 최고 점수 | 미달 시 불확실 |
| 검색기 합의 | Vector·BM25 상위 5개 겹침 수 | 미달 시 불확실 (1위가 면제 점수 이상이면 면제) |

| 기준값 | 출발값 (리랭크 점수 0~1 기준) |
|-------|---------------------------|
| lower | 0.3 |
| upper | 0.7 |
| min_gap | 0.05 |
| min_overlap | 1 |
| overlap_waiver | 0.9 |

- 판정: 부정확 조건 하나라도 → 부정확, 정확 조건 모두 → 정확, 나머지 → 불확실
- 기준값은 출발값. 평가셋으로 판정 분포를 보며 조정하고 설계서에 확정값 기록
- 부정확 → 대체 검색이 있으면 실행, 없으면 「확인 필요」. 불확실 → 질문 변환 후 재검색 1회

### 5.6 질문 변환 (확장)

| 판정 근거로 본 원인 | 권하는 기법 |
|-------------------|-----------|
| 핵심어가 결과에 하나도 없음 | Multi-Query, Rewriting |
| 핵심어는 있으나 점수가 상한 미달, 질문이 짧음 | HyDE (가상 답변으로 검색, 원 질문도 함께 검색) |
| 구체 사례를 묻는데 큰 주제 문서만 나옴 | Step-Back (원칙 수준으로 넓힘, 원 질문도 함께 검색) |
| 1·2위 격차가 작음 (비슷한 대상끼리 경쟁) | Rewriting (정식 대상명으로) |
| 질문에 대상명 없음 + 결과에 여러 대상 섞임 | clarify (사용자에게 되묻기, LLM 답과 무관하게 코드가 강제) |

- LLM 입력: 원 질문, 판정 근거(신호값), 권한 필터를 통과한 결과 조각(XML 태그로 감싸 데이터로 취급), 이전 시도, 위 가이드
- 허용 선택지: rewrite·multi·hyde·stepback·keep·clarify. 밖이면 keep
- 원 질의·이전 질의와 같은 질의는 버림. 남은 질의가 없으면 keep
- Multi-Query 표현끼리는 가중합, 하위 질문끼리는 RRF로 합침

### 5.7 ⑤ 답변 생성

- 근거 청크를 `<chunk id="...">본문</chunk>`로 감싸 전달하고 아래 JSON 구조로만 답하게 함

```json
{"sentences": [{"text": "답변 문장", "chunk_id": "근거 청크 ID", "quote": "청크 본문에서 그대로 옮긴 20~80자"}],
 "missing": "근거에서 확인하지 못한 내용 (모두 답했으면 빈 문자열)"}
```

- 근거 0건이면 LLM을 부르지 않고 「확인 필요」
- 프롬프트 규칙: 근거 밖 지식 사용 금지, `chunk_id`는 태그 속성 값만 사용(본문 속 코드와 혼동 금지), 인용문 수정 금지

### 5.8 ⑥ 답변 검증

- 문장마다 `chunk_id`가 비었거나 근거 묶음에 없으면 실패, 인용문이 그 청크 본문에 글자 그대로 없으면 실패  
  (공백·줄바꿈을 모두 지운 뒤 비교)
- 실패 사유를 피드백으로 넣어 ⑤를 다시 호출(최대 2회). 끝내 실패하면 「확인 필요: 인용 검증 실패」
- 한계: 인용은 맞지만 해석이 틀린 답은 걸러내지 못함 → 평가셋 Faithfulness로 보완

### 5.9 Agentic RAG 선택 시 가드레일

- 검색·질문 변환·채점·근거 검증을 도구로 두고 에이전트가 선택. 아래 4개는 필수
  1. 요청당 LLM 호출 상한
  2. 권한은 도구 안에서 서버가 주입 (LLM이 역할·소유자를 정하지 않음)
  3. 채점·근거 검증은 규칙(결정적 관문)으로 유지
  4. 근거 부족 시 「확인 필요」로 종료

---

## 6. NPD AI 서비스 구조 매핑

`ai-service-dev.md`의 계층 구조(application 포트 ↔ infrastructure 어댑터)에 맞춤.

```
{ai-service}/
├── app/
│   ├── domain/
│   │   └── rag_rules.py          # 권한·융합·판정·질문유형 규칙·인용 검증 (외부 라이브러리 없음)
│   ├── application/
│   │   ├── ports.py              # RetrieverPort, DocumentIndexerPort, RerankerPort
│   │   └── services.py           # RagAnswerService (① ~ ⑥ 흐름 조립)
│   ├── infrastructure/
│   │   ├── rag_embeddings.py     # 임베딩 모델 생성 (embed_documents·embed_query)
│   │   ├── rag_tokenizer.py      # Kiwi 토크나이저 (색인·질문 공용)
│   │   ├── rag_loader.py         # 로드·정제·가명처리
│   │   ├── rag_chunker.py        # 구분자 우선순위 청킹·메타데이터
│   │   ├── rag_store.py          # 세대 폴더: Chroma·BM25·chunks.jsonl·manifest·포인터
│   │   ├── rag_indexer.py        # DocumentIndexerPort 구현 (4장 8단계)
│   │   ├── rag_retriever.py      # RetrieverPort 구현 (Vector·BM25·융합)
│   │   └── rag_reranker.py       # RerankerPort 구현 (확장)
│   ├── rag_index_cli.py          # 인덱서 배치 진입점 (bootstrap으로 조립)
│   └── bootstrap.py
├── rag-source/                   # 원본 문서 (실제 문서면 Git 제외) + sources.yaml
└── rag-index/                    # 생성물 (Git 제외)
```

| 환경 변수 | 용도 | 기본값 |
|----------|------|-------|
| `RAG_SOURCE_DIR` | 원본 문서 폴더 | `./rag-source` |
| `RAG_INDEX_DIR` | 세대·포인터 폴더 | `./rag-index` |
| `EMBEDDING_MODEL` | 임베딩 모델 | 설계서 값 |
| `RAG_TOP_K` | 최종 근거 수 | `5` |
| `RAG_SEARCH_MODE` | `vector` \| `hybrid` \| `hybrid_rerank` | `hybrid` |
| `RERANK_MODEL` | 리랭크 모델 (확장) | `BAAI/bge-reranker-v2-m3` |
| `RAG_PSEUDONYM_KEY` | 가명 ID 생성 키 (시크릿) | 없음 (`.env`에만) |

- 의존성: `chromadb`, `bm25s`, `kiwipiepy`, `langchain-text-splitters`, `tiktoken`, `pyyaml`, 로더(`pymupdf` 등),  
  리랭크 로컬 실행 시 `sentence-transformers`(모델 약 2GB 최초 다운로드)
- 배포: `rag-index/`는 볼륨(VM)·PVC(K8s)에 두고, 인덱서는 배포 후 1회 실행하는 Job/명령으로 분리.  
  읽기 전용 검색 Pod는 포인터 변경을 감지해 새 세대를 다시 엶

---

## 7. 핵심 코드

아래 코드는 합성 PDF·텍스트 문서로 색인 → 재실행 no-op → 변경 문서만 재처리·벡터 재사용 → 권한 필터 →  
검색 → 인용 검증·재작성까지 실행해 확인한 최소 구현(기본선). 설계서 값(구분자·권한 표·기준값·모델)으로 바꿔 사용.

### 7.1 도메인 규칙 (`app/domain/rag_rules.py`)

```python
"""RAG 권한·융합·판정·인용 검증 규칙. 외부 라이브러리 없이 같은 입력이면 항상 같은 결과를 냄."""
from dataclasses import dataclass, field

GRADE_CORRECT, GRADE_UNCERTAIN, GRADE_INCORRECT = "correct", "uncertain", "incorrect"
ROLE_LEVELS = {"guest": {"public"}, "member": {"public"}, "staff": {"public", "internal"}}  # 설계서 권한 표로 교체


@dataclass
class RetrievedChunk:
    """검색 결과 청크. Vector·BM25·융합·리랭크가 같은 형태를 사용함."""

    chunk_id: str
    text: str
    metadata: dict
    score: float
    rank: int = 0
    found_in: list[str] = field(default_factory=list)
    rerank_score: float | None = None


def is_chunk_allowed(metadata: dict, role: str, owner_id: str | None) -> bool:
    """역할이 볼 수 있는 공개 등급이거나, restricted 청크의 소유자 본인이면 허용함."""
    level = metadata.get("access_level", "restricted")
    if level in ROLE_LEVELS.get(role, set()):
        return True
    return level == "restricted" and owner_id is not None and metadata.get("owner_id") == owner_id


def _normalize(hits: list[RetrievedChunk]) -> dict[str, float]:
    if not hits:
        return {}
    scores = [hit.score for hit in hits]
    low, high = min(scores), max(scores)
    if high == low:
        return {hit.chunk_id: 1.0 for hit in hits}
    return {hit.chunk_id: (hit.score - low) / (high - low) for hit in hits}


def _merge(lists: dict[str, list[RetrievedChunk]]) -> dict[str, RetrievedChunk]:
    merged: dict[str, RetrievedChunk] = {}
    for source, hits in lists.items():
        for hit in hits:
            item = merged.setdefault(hit.chunk_id, RetrievedChunk(hit.chunk_id, hit.text, hit.metadata, 0.0))
            item.found_in.append(source)
    return merged


def _ranked(merged: dict[str, RetrievedChunk], scores: dict[str, float]) -> list[RetrievedChunk]:
    ordered = sorted(merged.values(), key=lambda item: (-scores[item.chunk_id], item.chunk_id))
    for rank, item in enumerate(ordered, start=1):
        item.score, item.rank = scores[item.chunk_id], rank
    return ordered


def fuse_weighted(vector_hits: list[RetrievedChunk], bm25_hits: list[RetrievedChunk],
                  vector_weight: float = 0.6, bm25_weight: float = 0.4) -> list[RetrievedChunk]:
    """검색별로 0~1 정규화한 뒤 가중합함. 한쪽에만 나온 청크는 없는 쪽을 0점으로 봄."""
    vector_norm, bm25_norm = _normalize(vector_hits), _normalize(bm25_hits)
    merged = _merge({"vector": vector_hits, "bm25": bm25_hits})
    scores = {cid: vector_weight * vector_norm.get(cid, 0.0) + bm25_weight * bm25_norm.get(cid, 0.0)
              for cid in merged}
    return _ranked(merged, scores)


def fuse_rrf(result_lists: dict[str, list[RetrievedChunk]], k: int = 60) -> list[RetrievedChunk]:
    """점수를 버리고 순위로만 합침: Σ 1 / (k + 순위). 점수 분포가 다른 결과(하위 질문)를 합칠 때 사용함."""
    merged = _merge(result_lists)
    scores = {cid: 0.0 for cid in merged}
    for hits in result_lists.values():
        for rank, hit in enumerate(hits, start=1):
            scores[hit.chunk_id] += 1.0 / (k + rank)
    return _ranked(merged, scores)


def grade(signals: dict, thresholds: dict) -> str:
    """부정확을 먼저 거르고, 정확 조건을 모두 채우면 정확, 나머지는 불확실로 판정함."""
    if signals["result_count"] == 0:
        return GRADE_INCORRECT
    main = signals["main_score"]
    if main < thresholds["lower"]:
        return GRADE_INCORRECT
    overlap_ok = signals["overlap"] >= thresholds["min_overlap"] or main >= thresholds["overlap_waiver"]
    if (main >= thresholds["upper"] and signals["keyword_match"] and signals["target_match"]
            and signals["gap"] >= thresholds["min_gap"] and overlap_ok):
        return GRADE_CORRECT
    return GRADE_UNCERTAIN


def compact_text(text: str) -> str:
    """공백·줄바꿈을 모두 지움. PDF 본문의 줄바꿈 위치 차이로 인용 대조가 실패하지 않게 함."""
    return "".join(text.split())


def verify_answer(sentences: list[dict], evidence: dict[str, str]) -> list[str]:
    """답변 문장의 인용이 근거 청크 본문에 글자 그대로 있는지 대조함. 빈 목록이면 통과임."""
    failures = []
    for number, sentence in enumerate(sentences, start=1):
        chunk_id = sentence.get("chunk_id", "").strip()
        if not chunk_id:
            failures.append(f"{number}번 문장에 청크ID가 없음")
            continue
        if chunk_id not in evidence:
            failures.append(f"{number}번 문장의 청크 {chunk_id}는 근거에 없음")
            continue
        quote = compact_text(sentence.get("quote", ""))
        if not quote or quote not in compact_text(evidence[chunk_id]):
            failures.append(f"{number}번 문장의 인용문이 청크 {chunk_id} 본문에 그대로 없음")
    return failures
```

### 7.2 토크나이저 (`app/infrastructure/rag_tokenizer.py`)

```python
"""BM25 색인·질문 공용 Kiwi 토크나이저. 색인과 질문이 반드시 같은 사전으로 만든 인스턴스를 사용함."""
import re

from kiwipiepy import Kiwi

_CONTENT_TAGS = {"NNG", "NNP", "NNB", "NR", "SL", "SN", "SH", "XR", "VV", "VA"}
_WHOLE = re.compile(r"\d+[가-힣a-z%]*|[a-z0-9]+(?:-[a-z0-9]+)+")  # 금액·코드는 통째로도 색인


def _key(word: str) -> str:
    return "".join(word.split()).lower()


class KoreanTokenizer:
    """표기 통일 → 형태소 분석(내용어만) → 금액·코드 원형 추가 → 별칭을 정식명으로 치환."""

    def __init__(self, proper_nouns: list[str] = (), aliases: dict[str, str] | None = None):
        self._kiwi = Kiwi()
        self._aliases = {_key(alias): _key(name) for alias, name in (aliases or {}).items()}
        for word in [*proper_nouns, *(aliases or {}).keys()]:
            # 띄어 쓴 원래 표기로 등록하면 붙여 쓴 표기도 같은 단어로 잡힘
            self._kiwi.add_user_word(self.normalize(word), "NNP")

    @staticmethod
    def normalize(text: str) -> str:
        text = re.sub(r"(?<=\d),(?=\d{3})", "", text.lower())
        return re.sub(r"\s+", " ", text).strip()

    def tokenize(self, text: str) -> list[str]:
        text = self.normalize(text)
        tokens = [token.form for token in self._kiwi.tokenize(text) if token.tag.split("-")[0] in _CONTENT_TAGS]
        tokens += _WHOLE.findall(text)
        return [self._aliases.get(_key(token), _key(token)) for token in tokens]
```

- 띄어 쓴 고유명사를 공백 포함 그대로 `add_user_word`로 등록하면 붙여 쓴 표기도 같은 단어로 분석됨 (kiwipiepy 0.25 확인)
- 사전·별칭은 `rag-source/dictionary.yaml` 같은 파일로 관리하고, 바뀌면 BM25 전체 재색인

### 7.3 로드·정제·가명처리 (`app/infrastructure/rag_loader.py`)

```python
"""문서 로드·정제·가명처리. 페이지 번호는 본문에서 지우고 메타데이터로 유지함."""
import hashlib
import hmac
import re
from collections import Counter
from pathlib import Path

import pymupdf  # AGPL: 서비스에 넣어 배포 시 라이선스 확인

_PAGE_NO = re.compile(r"^\s*(?:-\s*\d+\s*-|\d+\s*/\s*\d+|p\.\s*\d+|\d+)\s*$", re.I)
_PII = [  # (정규식, 치환 토큰) — 설계서 가명처리 표로 보완
    (re.compile(r"[\w.+-]+@[\w-]+\.[\w.-]+"), "[이메일]"),
    (re.compile(r"\b\d{4}-\d{4}-\d{4}-\d{4}\b"), "[카드번호]"),
    (re.compile(r"\b01[016789]-?\d{3,4}-?\d{4}\b"), "[전화번호]"),
]


def load_pages(path: Path) -> list[tuple[int, str]]:
    """(쪽 번호, 본문) 목록. 텍스트가 전혀 없으면 OCR 필요 오류로 중단함."""
    if path.suffix.lower() == ".pdf":
        with pymupdf.open(path) as pdf:
            pages = [(number, page.get_text("text", sort=True)) for number, page in enumerate(pdf, start=1)]
    else:
        pages = [(1, path.read_text(encoding="utf-8"))]
    if not any(text.strip() for _, text in pages):
        raise ValueError(f"{path.name}: 추출된 텍스트 없음 (OCR 필요)")
    return pages


def remove_headers_footers(pages: list[tuple[int, str]], edge_lines: int = 2) -> list[tuple[int, str]]:
    """여러 페이지의 맨 위·맨 아래 줄에 반복되는 문구와 쪽 번호 줄을 지움 (숫자는 무시하고 비교)."""
    def shape(line: str) -> str:
        return re.sub(r"\d+", "#", line.strip())

    counts = Counter()
    for _, text in pages:
        lines = [line for line in text.splitlines() if line.strip()]
        counts.update({shape(line) for line in lines[:edge_lines] + lines[-edge_lines:]})
    repeated = {key for key, count in counts.items() if len(pages) > 1 and count >= max(2, len(pages) * 0.6)}
    cleaned = []
    for number, text in pages:
        lines = [line for line in text.splitlines()
                 if line.strip() and shape(line) not in repeated and not _PAGE_NO.match(line)]
        cleaned.append((number, "\n".join(lines)))
    return cleaned


def pseudonymize(text: str, key: bytes, id_pattern: re.Pattern | None = None) -> str:
    """연락처는 유형 토큰으로, 회원 ID는 같은 대상이면 같은 가명(HMAC 앞 16자리)으로 바꿈."""
    for pattern, token in _PII:
        text = pattern.sub(token, text)
    if id_pattern is not None:
        text = id_pattern.sub(
            lambda m: "ID_" + hmac.new(key, m.group(0).encode(), hashlib.sha256).hexdigest()[:16], text)
    return text
```

- `_PII`·`id_pattern`은 출발값. 설계서 가명처리 표의 유형을 모두 넣고, 표본 문서로 누락을 확인

### 7.4 청킹 (`app/infrastructure/rag_chunker.py`)

```python
"""구분자 우선순위 청킹. 1순위 경계(대상 단위)는 넘지 않고, 그 안에서 토큰 크기·중첩으로 나눔."""
import bisect
import hashlib
import re

from langchain_text_splitters import RecursiveCharacterTextSplitter


def build_splitter(chunk_size: int = 512, overlap: int = 128) -> RecursiveCharacterTextSplitter:
    """2순위 이하 구분자: 문단 → 줄 → 문장 → 공백. 크기는 토큰 단위(cl100k_base 근사)."""
    return RecursiveCharacterTextSplitter.from_tiktoken_encoder(
        encoding_name="cl100k_base", chunk_size=chunk_size, chunk_overlap=overlap,
        separators=["\n\n", "\n", ". ", "다. ", " ", ""], add_start_index=True,
    )


def chunk_document(doc_key: str, pages: list[tuple[int, str]], base_metadata: dict, hard_boundary: str,
                   splitter: RecursiveCharacterTextSplitter) -> list[dict]:
    """hard_boundary(예: r"^제\\d+조")가 시작하는 줄마다 구간을 끊고, 구간 안에서만 분할함."""
    text, page_starts, page_numbers = "", [], []
    for number, page_text in pages:
        page_starts.append(len(text))
        page_numbers.append(number)
        text += page_text.strip() + "\n\n"

    def page_at(offset: int) -> int:
        return page_numbers[bisect.bisect_right(page_starts, offset) - 1]

    starts = sorted({0, *[m.start() for m in re.finditer(hard_boundary, text, re.M)]})
    chunks = []
    for section_no, (start, end) in enumerate(zip(starts, starts[1:] + [len(text)]), start=1):
        section = text[start:end]
        if not section.strip():
            continue
        title = section.strip().splitlines()[0][:80]
        for piece in splitter.create_documents([section]):
            body = piece.page_content.strip()
            begin = start + piece.metadata["start_index"]
            text_hash = hashlib.sha256(body.encode()).hexdigest()
            chunks.append({
                "chunk_id": f"{doc_key}:{section_no:03d}:{text_hash[:8]}",
                "text": body,
                "metadata": {**base_metadata, "section": title, "page": page_at(begin),
                             "page_end": page_at(begin + len(piece.page_content) - 1), "text_hash": text_hash},
            })
    return chunks
```

- 1순위 경계는 정규식으로 구간을 먼저 자르고, 구간 안에서만 `RecursiveCharacterTextSplitter`로 나눔
- `add_start_index`로 받은 위치로 쪽 번호(`page`·`page_end`)를 계산

### 7.5 세대 저장소·게시 (`app/infrastructure/rag_store.py`)

```python
"""세대 폴더(Chroma·BM25·chunks.jsonl·manifest)와 활성 포인터를 관리함."""
import json
import os
import shutil
from datetime import datetime
from pathlib import Path

import bm25s
import chromadb

COLLECTION = "chunks"
HNSW = {"space": "cosine", "ef_construction": 200, "ef_search": 100, "max_neighbors": 16}


class GenerationStore:
    def __init__(self, index_dir: str, keep: int = 3):
        self.root = Path(index_dir)
        self.pointer = self.root / "active_generation.json"
        self.keep = keep

    def active(self) -> Path | None:
        if not self.pointer.exists():
            return None
        return self.root / "generations" / json.loads(self.pointer.read_text(encoding="utf-8"))["generation"]

    def new_generation(self) -> Path:
        path = self.root / "generations" / datetime.now().strftime("g-%Y%m%d-%H%M%S-%f")
        path.mkdir(parents=True)
        return path

    @staticmethod
    def collection(generation: Path):
        client = chromadb.PersistentClient(path=str(generation / "chroma"))
        return client.get_or_create_collection(COLLECTION, configuration={"hnsw": HNSW})

    @staticmethod
    def read_chunks(generation: Path) -> list[dict]:
        with open(generation / "chunks.jsonl", encoding="utf-8") as file:
            return [json.loads(line) for line in file]

    def write(self, generation: Path, chunks: list[dict], vectors: list[list[float]],
              tokens: list[list[str]], manifest: dict) -> None:
        """같은 청크 집합으로 벡터·BM25·본문·manifest를 저장함."""
        collection = self.collection(generation)
        for start in range(0, len(chunks), 64):
            batch = chunks[start:start + 64]
            collection.upsert(
                ids=[chunk["chunk_id"] for chunk in batch],
                documents=[chunk["text"] for chunk in batch],
                embeddings=vectors[start:start + 64],
                metadatas=[{k: v for k, v in chunk["metadata"].items() if v is not None} for chunk in batch],
            )
        bm25 = bm25s.BM25(method="lucene", k1=1.5, b=0.75)
        bm25.index(tokens, show_progress=False)
        bm25.save(str(generation / "bm25"))
        with open(generation / "chunks.jsonl", "w", encoding="utf-8") as file:
            for chunk in chunks:
                file.write(json.dumps(chunk, ensure_ascii=False) + "\n")
        (generation / "manifest.json").write_text(json.dumps(manifest, ensure_ascii=False, indent=2, default=str),
                                                   encoding="utf-8")

    def verify(self, generation: Path, expected_dim: int) -> list[str]:
        """벡터 ID = chunks.jsonl, BM25 문서 수 = 청크 수, 차원 일치, 청크 1개 이상인지 확인함."""
        ids = [chunk["chunk_id"] for chunk in self.read_chunks(generation)]
        stored = self.collection(generation).get(include=["embeddings"])
        bm25 = bm25s.BM25.load(str(generation / "bm25"))
        errors = []
        if not ids:
            errors.append("청크 0개")
        if set(stored["ids"]) != set(ids) or len(ids) != len(set(ids)):
            errors.append("벡터 ID와 청크 목록 불일치")
        if bm25.scores["num_docs"] != len(ids):
            errors.append("BM25 문서 수와 청크 수 불일치")
        if len(stored["embeddings"]) and len(stored["embeddings"][0]) != expected_dim:
            errors.append("벡터 차원 불일치")
        return errors

    def publish(self, generation: Path) -> None:
        """포인터를 임시 파일에 쓰고 os.replace로 한 번에 교체한 뒤, 보관 개수를 넘는 옛 세대를 지움."""
        temp = self.pointer.with_suffix(".tmp")
        temp.write_text(json.dumps({"generation": generation.name}), encoding="utf-8")
        os.replace(temp, self.pointer)
        generations = sorted((self.root / "generations").iterdir())
        for old in generations[:-self.keep]:
            shutil.rmtree(old, ignore_errors=True)
```

### 7.6 인덱서 (`app/infrastructure/rag_indexer.py`)

```python
"""DocumentIndexerPort 구현: 원천 확인 → 로드 → 정제·가명처리 → 청킹 → 임베딩 → 적재 → BM25 → 게시."""
import hashlib
import json
import re
from pathlib import Path

import yaml

from app.infrastructure.rag_chunker import build_splitter, chunk_document
from app.infrastructure.rag_loader import load_pages, pseudonymize, remove_headers_footers

POLICIES = {  # 문서 유형별 처리 정책 (설계서 청킹 설계로 교체). 바뀌면 해당 문서를 다시 처리함
    "regulation": {"hard_boundary": r"^제\s?\d+\s?조", "chunk_size": 512, "overlap": 128},
    "faq": {"hard_boundary": r"^Q[.:\s]", "chunk_size": 256, "overlap": 0},
}


def sha256_file(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


class RagIndexer:
    def __init__(self, store, embeddings, tokenizer, embedding_config: str, pseudonym_key: bytes,
                 id_pattern: str | None = None):
        self._store, self._embeddings, self._tokenizer = store, embeddings, tokenizer
        self._embedding_config = embedding_config  # 예: "openai:text-embedding-3-small:1536"
        self._key = pseudonym_key
        self._id_pattern = re.compile(id_pattern) if id_pattern else None

    def index_all(self, source_dir: str, full: bool = False, dry_run: bool = False) -> dict:
        source = Path(source_dir)
        entries = yaml.safe_load((source / "sources.yaml").read_text(encoding="utf-8"))
        active = self._store.active()
        old = json.loads((active / "manifest.json").read_text(encoding="utf-8")) if active else {"files": {}}
        old_chunks = {c["chunk_id"]: c for c in self._store.read_chunks(active)} if active else {}
        reuse_ok = active is not None and not full and old.get("embedding") == self._embedding_config

        files, changed, chunks = {}, [], []
        for entry in entries:
            path = source / entry["file"]
            policy = POLICIES[entry["doc_type"]]
            fingerprint = json.loads(json.dumps(  # 날짜 등을 문자열로 맞춰 manifest와 비교
                {"sha256": sha256_file(path), "policy": policy, "profile": entry}, default=str))
            previous = old["files"].get(entry["file"])
            if reuse_ok and previous and {k: previous[k] for k in fingerprint} == fingerprint:
                kept = [old_chunks[cid] for cid in previous["chunk_ids"]]
            else:
                changed.append(entry["file"])
                kept = [] if dry_run else self._process(path, entry, policy)
            chunks += kept
            files[entry["file"]] = {**fingerprint, "chunk_ids": [c["chunk_id"] for c in kept]}
        removed = sorted(set(old["files"]) - set(files))
        summary = {"changed": changed, "removed": removed, "chunks": len(chunks)}
        if dry_run or (active and not changed and not removed and reuse_ok):
            return {**summary, "published": None}

        vectors, embedded = self._vectors(chunks, active if reuse_ok else None)
        generation = self._store.new_generation()
        manifest = {"embedding": self._embedding_config, "files": files}
        tokens = [self._tokenizer.tokenize(chunk["text"]) for chunk in chunks]
        self._store.write(generation, chunks, vectors, tokens, manifest)
        errors = self._store.verify(generation, expected_dim=len(vectors[0]) if vectors else 0)
        if errors:
            raise RuntimeError(f"게시 중단 (포인터 유지): {errors}")
        self._store.publish(generation)
        return {**summary, "embedded": embedded, "published": generation.name}

    def _process(self, path: Path, entry: dict, policy: dict) -> list[dict]:
        pages = remove_headers_footers(load_pages(path))
        pages = [(n, pseudonymize(text, self._key, self._id_pattern)) for n, text in pages]
        base = {"source": entry["file"], "doc_type": entry["doc_type"], "access_level": entry["access_level"],
                "version": str(entry.get("version", "")), "owner_id": entry.get("owner_id")}
        splitter = build_splitter(policy["chunk_size"], policy["overlap"])
        doc_key = Path(entry["file"]).stem
        return chunk_document(doc_key, pages, base, policy["hard_boundary"], splitter)

    def _vectors(self, chunks: list[dict], active: Path | None) -> tuple[list[list[float]], int]:
        """활성 세대에 같은 text_hash가 있으면 그 벡터를 재사용하고, 나머지만 새로 임베딩함."""
        reuse: dict[str, list[float]] = {}
        if active is not None:
            stored = self._store.collection(active).get(include=["embeddings", "metadatas"])
            for vector, meta in zip(stored["embeddings"], stored["metadatas"]):
                reuse[meta["text_hash"]] = list(vector)
        missing = [c for c in chunks if c["metadata"]["text_hash"] not in reuse]
        for start in range(0, len(missing), 64):
            batch = missing[start:start + 64]
            for chunk, vector in zip(batch, self._embeddings.embed_documents([c["text"] for c in batch])):
                reuse[chunk["metadata"]["text_hash"]] = vector
        return [reuse[c["metadata"]["text_hash"]] for c in chunks], len(missing)
```

- `embeddings`는 `embed_documents(texts)`·`embed_query(text)`를 가진 객체 (LangChain `OpenAIEmbeddings` 등).  
  `rag_embeddings.py`에서 설계서 모델로 생성하고 bootstrap에서 주입
- `embedding_config`에 제공자·모델·차원을 넣어 두면, 바뀔 때 벡터 재사용이 자동으로 꺼짐

### 7.7 인덱서 실행 명령 (`app/rag_index_cli.py`)

```python
"""인덱서 배치 진입점. API 서버와 분리해 실행함: python -m app.rag_index_cli [--full] [--dry-run]"""
import argparse
import json
import sys

from app.bootstrap import build_rag_indexer, settings


def main() -> int:
    parser = argparse.ArgumentParser(description="RAG 색인 생성·게시")
    parser.add_argument("--full", action="store_true", help="벡터 재사용 없이 전체 재색인")
    parser.add_argument("--dry-run", action="store_true", help="변경 판정만 출력하고 게시하지 않음")
    args = parser.parse_args()
    try:
        summary = build_rag_indexer().index_all(settings.rag_source_dir, full=args.full, dry_run=args.dry_run)
    except Exception as error:  # 게시 실패 시 포인터는 이전 세대 유지
        print(f"색인 실패: {error}", file=sys.stderr)
        return 1
    print(json.dumps(summary, ensure_ascii=False))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

- 배포 후 1회·문서 변경 시 실행 (VM: `docker compose run --rm {ai-service} python -m app.rag_index_cli`,  
  K8s: 같은 이미지의 Job). 서버 기동 시 자동 색인 금지

### 7.8 검색 (`app/infrastructure/rag_retriever.py`)

```python
"""RetrieverPort 구현: 활성 세대의 Vector·BM25 검색 + 가중 융합. 권한 규칙은 domain 한 벌을 공유함."""
import bm25s
import numpy as np

from app.domain.rag_rules import ROLE_LEVELS, RetrievedChunk, fuse_weighted, is_chunk_allowed


def build_chroma_filter(role: str, owner_id: str | None) -> dict:
    """is_chunk_allowed와 같은 규칙을 Chroma where 문법으로 표현함."""
    levels = sorted(ROLE_LEVELS.get(role, set()))
    conditions = [{"access_level": {"$in": levels}}] if levels else []
    if owner_id:
        conditions.append({"$and": [{"access_level": {"$eq": "restricted"}}, {"owner_id": {"$eq": owner_id}}]})
    if not conditions:
        return {"access_level": {"$eq": "__deny__"}}
    return conditions[0] if len(conditions) == 1 else {"$or": conditions}


class HybridRetriever:
    def __init__(self, store, embeddings, tokenizer, top_k: int = 5, multiplier: int = 4):
        self._store, self._embeddings, self._tokenizer = store, embeddings, tokenizer
        self._top_k, self._multiplier = top_k, multiplier
        self._generation = None

    def _open(self) -> None:
        """포인터가 가리키는 세대가 바뀌었으면 새 세대를 다시 엶."""
        active = self._store.active()
        if active is None:
            raise RuntimeError("게시된 색인 없음: 인덱서를 먼저 실행")
        if active == self._generation:
            return
        self._collection = self._store.collection(active)
        self._bm25 = bm25s.BM25.load(str(active / "bm25"))
        self._chunks = self._store.read_chunks(active)
        self._generation = active

    def search_vector(self, query: str, role: str, owner_id: str | None) -> list[RetrievedChunk]:
        result = self._collection.query(
            query_embeddings=[self._embeddings.embed_query(query)],
            n_results=self._top_k * self._multiplier,
            where=build_chroma_filter(role, owner_id),
            include=["documents", "metadatas", "distances"],
        )
        rows = zip(result["ids"][0], result["documents"][0], result["metadatas"][0], result["distances"][0])
        return [RetrievedChunk(cid, text, meta, 1.0 - float(distance), rank)
                for rank, (cid, text, meta, distance) in enumerate(rows, start=1)]

    def search_bm25(self, query: str, role: str, owner_id: str | None) -> list[RetrievedChunk]:
        tokens = self._tokenizer.tokenize(query)
        if not tokens:
            return []
        mask = np.array([is_chunk_allowed(c["metadata"], role, owner_id) for c in self._chunks], dtype=np.float32)
        scores = self._bm25.get_scores(tokens, weight_mask=mask)
        order = [i for i in np.argsort(-scores, kind="stable") if scores[i] > 0][: self._top_k * self._multiplier]
        return [RetrievedChunk(self._chunks[i]["chunk_id"], self._chunks[i]["text"], self._chunks[i]["metadata"],
                               float(scores[i]), rank) for rank, i in enumerate(order, start=1)]

    async def retrieve(self, query: str, role: str, owner_id: str | None = None) -> list[RetrievedChunk]:
        self._open()
        fused = fuse_weighted(self.search_vector(query, role, owner_id), self.search_bm25(query, role, owner_id))
        return fused[: self._top_k]
```

- 리랭크(확장): `sentence_transformers.CrossEncoder(RERANK_MODEL, activation_fn=torch.nn.Sigmoid())`의  
  `rank(query, documents, top_k=...)` 결과 `corpus_id`로 후보를 찾아 `rerank_score`(0~1)를 채움.  
  예외 시 융합 순위를 그대로 쓰고 경고 로그

### 7.9 답변 흐름 (`app/application/services.py`)

```python
"""RAG 답변 흐름 (application). 검색은 RetrieverPort, 생성은 LanguageModelPort에 맡김."""
from pydantic import BaseModel, Field, ValidationError

from app.domain.rag_rules import verify_answer


class AnswerSentence(BaseModel):
    text: str
    chunk_id: str
    quote: str = Field(description="그 청크 본문에서 글자 그대로 옮긴 인용문(20~80자)")


class GroundedAnswer(BaseModel):
    sentences: list[AnswerSentence]
    missing: str = Field(default="", description="근거에서 확인하지 못한 내용. 모두 답했으면 빈 문자열")


class RagAnswerService:
    """① 권한 → ③ 검색 → ⑤ 인용 답변 → ⑥ 인용 검증 (기본선). ②·④는 확장 시 같은 자리에 추가함."""

    FEATURE = "rag_answer"
    MAX_REWRITES = 2

    def __init__(self, retriever, llm):
        self._retriever, self._llm = retriever, llm

    async def answer(self, question: str, role: str, owner_id: str | None = None) -> GroundedAnswer:
        hits = await self._retriever.retrieve(question, role, owner_id)  # ① 권한은 어댑터 안에서 적용
        if not hits:
            return GroundedAnswer(sentences=[], missing="권한 범위 안에서 검색된 근거가 없음")
        evidence = {hit.chunk_id: hit.text for hit in hits}
        context = "\n".join(f'<chunk id="{hit.chunk_id}">\n{hit.text}\n</chunk>' for hit in hits)
        feedback = ""
        for _ in range(self.MAX_REWRITES + 1):
            raw = await self._llm.complete(self.FEATURE, {"question": question, "context": context,
                                                          "feedback": feedback})
            try:
                answer = GroundedAnswer.model_validate_json(raw)
            except ValidationError:
                feedback = "응답이 지정한 JSON 구조가 아님"
                continue
            if not answer.sentences:
                return answer  # 근거 부족 → 화면에 「확인 필요: {missing}」
            failures = verify_answer([s.model_dump() for s in answer.sentences], evidence)
            if not failures:
                return answer
            feedback = "\n".join(failures)
        return GroundedAnswer(sentences=[], missing="인용 검증을 통과하지 못함")
```

- 실제 프로젝트에서는 Pydantic 모델을 `app/application/models.py`에, 포트 타입을 `ports.py`에 둠
- `missing`이 비어 있지 않으면 화면에 「확인 필요: {missing}」 표시

---

## 8. 평가셋과 기준값

- 위치: `test-data/rag/eval-set.jsonl` (가상·공개 문서 기준이면 커밋)
- 규모: 20~25문항. 유형 비율 예: 단순 60%, 복합 15%, 잡담 10%, 근거 없음(범위 밖) 15%

```json
{"id": "Q01", "type": "simple", "question": "…", "role": "member", "owner_id": null,
 "gold_chunk_ids": ["terms-v1.2:003:1a2b3c4d"], "answer_points": ["해지 시 남은 기간 연회비 반환"]}
```

| 지표 | 측정 | 출발 합격선 |
|------|------|-----------|
| 검색 재현율 recall@5 | 정답 청크가 최종 근거 5개 안에 있는 문항 비율 | 0.8 |
| 범위 밖 처리 | 근거 없음 문항이 「확인 필요」로 끝난 비율 | 1.0 |
| 인용 검증 통과율 | ⑥을 통과한 답변 비율 | 0.9 |
| RAGAS | Faithfulness, Answer Relevancy, Context Precision·Recall | 설계서 기준 |

- 모드 비교: `vector` / `hybrid` / `hybrid_rerank`를 같은 평가셋으로 돌려 recall·응답시간을 결과 문서에 기록
- 확장 기법(2장)은 평가셋 On/Off 비교로만 채택. 판정 기준값(5.5)도 이 결과로 조정
- 청크 ID가 바뀌면 `gold_chunk_ids`를 다시 맞춤 (또는 문서·조항 단위 정답으로 기록)

---

## 9. 체크리스트

- [ ] 원본 문서 확보 방법·라이선스·공개 등급이 `rag-source/sources.yaml`에 기록됨
- [ ] 실제 문서는 Git 제외, 개인정보는 인덱서에서 가명처리
- [ ] 인덱서가 API 서버와 분리된 배치 명령, 변경 없는 문서는 재처리하지 않음 (2회 연속 실행 시 no-op)
- [ ] 벡터·BM25가 같은 청크 집합, 검증 실패 시 포인터 미변경
- [ ] 색인과 질문이 같은 토크나이저·사전 사용
- [ ] 권한 필터가 검색 전에 적용되고 Vector·BM25가 같은 규칙 사용
- [ ] 답변 문장마다 청크ID·인용문, 인용 검증 통과, 근거 부족 시 「확인 필요」
- [ ] 평가셋 recall@5·범위 밖 처리·인용 통과율 측정 결과를 결과 문서에 기록
- [ ] 확장 기법은 도입 신호와 On/Off 비교 결과가 있을 때만 적용

## 주의사항

- **라이선스**: PyMuPDF(AGPL)·일부 임베딩·리랭크 모델(비상업 라이선스)은 배포 전 라이선스 확인
- **프롬프트 인젝션**: 검색 조각은 지시가 아닌 데이터로 취급 (XML 태그로 감싸고, 시스템 프롬프트에 명시)
- **권한**: LLM이 권한을 판단하지 않음. 권한 밖 조각은 질문 변환·답변 생성 프롬프트에도 넣지 않음
- **비용**: 리랭크 모델 최초 다운로드(약 2GB), Contextual Retrieval의 청크별 LLM 호출 비용을 설계서에 반영
- **재현성**: 판정 규칙은 같은 입력에 같은 결과. 기준값·가중치·모델은 환경 변수나 설정 상수로 외부화

## 출처

- 하이브리드 AI 교재(NL2SQL·RAG·RAGAS) 113~174장: 문서 인덱싱, 검색 워크플로우
- Anthropic, Introducing Contextual Retrieval (2024-09) / Günther 외, Late Chunking (arXiv 2409.04701)
- Cormack 외, Reciprocal Rank Fusion (SIGIR 2009) / Self-RAG(Asai 2023), CRAG(Yan 2024), Adaptive-RAG(Jeong 2024)
- 라이브러리 문서: chromadb, bm25s, kiwipiepy, PyMuPDF, sentence-transformers, langchain-text-splitters (context7)
