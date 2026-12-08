# 로그 활용: 평가·피드백·분석: 조사 기록

종류별 건수: 논문 6건, 글 15건, 코드 저장소 5건 (합계 26건)

## [P042] Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences

- 출처: Shreya Shankar 외 (UC Berkeley), UIST 2024, 2024, https://arxiv.org/abs/2404.12272
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - EvalGen 은 LLM 출력에 후보 assertion(파이썬 함수나 LLM 채점 프롬프트)을 모두 실행하고, 사용자가 일부 출력에 매긴 등급과 비교해 assertion 별 정렬도를 매 등급마다 다시 계산한다. 정렬도는 coverage 와 (1 - FFR) 의 조화평균이다(F1 과 유사).
  - criteria drift: 등급을 매기려면 기준이 필요하지만 등급을 매기는 과정이 기준을 바꾼다. 사용자 9명(현업 실무자) 연구에서 먼저 등급을 매긴 참가자도 이후 기준을 고치고 이전 등급까지 바꿨다. 기준은 출력을 보기 전에 완전히 정할 수 없다.
  - 알고리즘 실험(Table 1): 사람이 기준 선택에 참여한 EvalGen 은 완전 자동 SPADE 와 같거나 높은 정렬도를 더 적은 assertion 으로 냈다. 제품 파이프라인은 assertion 4개 대 9개, coverage 0.73 대 0.49, 정렬도 66.46% 대 54.35%. 의료 파이프라인은 3개 대 5개, 둘 다 48.29%.
  - 등급 표본 추출 정책 실험(16개 등급, 정책당 10회 시행): 무작위 추출은 정렬도 분산이 크고, assertion 통과율(selectivity)로 가중한 alternating 정책이 더 안정적이었다. 한계로 이진 판정만 다루며, 단어 수처럼 분포로 보는 세밀한 값, 다단계 체인과 RAG 의 종단 정렬, 프롬프트나 모델이 바뀔 때 재채점 필요성을 든다.
- 설계에 주는 것:
  - 평가 결과 테이블(eval_result)을 출력(대상 LLM 호출 id)과 분리하고, 한 출력에 여러 채점 행이 붙게 한다. 컬럼 예: output_id, criterion_id, criterion_version, grader_type(human, code, llm), grader_ref(함수 해시나 채점 프롬프트 버전), passed(boolean), score(numeric, 선택), graded_at. 논문은 사람 등급과 assertion 결과를 같은 출력에 나란히 비교하므로 이 구조가 필요하다.
  - 기준 정의 테이블(eval_criterion)에 버전을 두고 append-only 로 쓴다(criterion_id, version, text, created_at, supersedes). criteria drift 때문에 기준은 반드시 바뀌고, 바뀐 뒤 이전 등급의 해석이 달라지므로 덮어쓰기를 금지하고 채점 행이 기준 버전을 참조하게 한다.
  - 사람 등급은 수정 가능성을 전제로 이력을 남긴다. 참가자가 이전 등급을 바꿨으므로 grade 테이블은 행 갱신 대신 새 행(revision 번호나 superseded_by)을 쌓고, 현재값은 뷰나 부분 인덱스(where is_current)로 읽는다. 채점자 id 도 저장해 평가자 간 불일치를 볼 수 있게 한다.
  - 정렬도(coverage, FFR)는 저장값이 아니라 집계로 계산한다. 사람 등급 행과 자동 채점 행을 (output_id, criterion_id) 로 조인하는 인덱스를 둔다. 기준 버전이나 모델·프롬프트 버전이 바뀌면 재채점 행을 새 버전으로 쌓아 이전 정렬도와 비교할 수 있게 한다.
  - 등급을 요청할 표본을 고른 방식(sampling_policy, 선택 시점의 신뢰 점수)을 기록해 편향을 추적한다. 다단계 체인(검색, 페르소나 토론 3라운드)은 한 번의 최종 응답만이 아니라 단계별 출력 id 에 채점을 붙일 수 있게 output 테이블에 parent_id 와 step 컬럼을 둔다. 이 마지막 항목은 논문의 향후 과제 언급을 우리 구조에 옮긴 추정이다.
- 스키마 요소: Selectivity, Confidence Scores, Assertion Alignment, Coverage, FFR (false failure rate), Alignment(F), criteria drift, σ (output poor-quality confidence score)
- 주의점: 논문은 DB 테이블 스키마를 제시하지 않고 평가 도구의 개념(기준, assertion, 등급, 정렬도)만 다루므로, 테이블과 컬럼 설계는 개념에서 추론한 것이다. 실험도 데이터 84건과 100건, 사용자 9명으로 작아서 수치를 우리 운영 규모에 일반화하기 어렵다.

## [P043] SPADE: Synthesizing Data Quality Assertions for Large Language Model Pipelines

- 출처: Shreya Shankar, Haotian Li, Parth Asawa 외 (UC Berkeley, HKUST, LangChain, Columbia), 2024, https://arxiv.org/abs/2401.03038
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 프롬프트 버전 이력(P0..Pi)의 인접 버전 diff(prompt delta)를 분석해 출력 검사 함수(assertion)를 자동 생성하고, 라벨된 예시(입력·출력·좋음/나쁨, 파이프라인당 약 75건, 나쁜 예시 평균 34건)로 중복·부정확한 검사를 걸러낸다.
  - 9개 파이프라인 평가에서 spade_sub는 baseline보다 검사 수 약 14% 적게 고르고 false failure rate(FFR)를 약 21% 낮췄다. 설정은 coverage α=0.6, FFR τ=0.25. baseline은 9개 중 4개에서 FFR 제약을 어겼다. 후보 전부를 쓰면 FFR 100%.
  - 검사 간 포함 관계 판정(GPT-4)의 정밀도는 평균 0.82(0.68~0.90). ILP 풀이는 파이프라인당 1.2초 이하(fashion spade_sub 1.197초). 프로덕션 파이프라인 1개는 하루 수만 건 실행에 검사를 적용 중이고, LangSmith로 2000개 넘는 파이프라인에 쓰였다.
  - 한계로 라벨 데이터 확보가 어렵고 프롬프트 버전이 실제로는 수십~수백 번 바뀔 수 있다고 밝힌다. 해법으로 LLM API 래퍼로 예시를 수동 수집하는 방안을 든다. 단일 프롬프트만 다뤘고, RAG는 검색 컨텍스트에 검사를 거는 것을 향후 과제로 언급한다.
- 설계에 주는 것:
  - 프롬프트 버전 테이블을 따로 둔다. 컬럼은 prompt_id, version, template_text, created_at, parent_version 정도다. SPADE의 입력이 인접 버전 간 diff이므로 버전 간 비교가 가능해야 한다. 논문은 저장 스키마를 정의하지 않아 컬럼은 우리 추정이다.
  - LLM 호출 로그 행마다 prompt_version을 외래키로 남긴다. 그래야 같은 입력·출력 쌍을 어느 프롬프트 버전이 만들었는지 추적하고 검사 통과율을 버전별로 집계할 수 있다. 인덱스는 (prompt_version, created_at)이 맞다.
  - 검사 결과는 호출 로그와 분리한 자식 테이블 assertion_result로 둔다. 컬럼은 call_id, assertion_id, passed boolean, error boolean 정도다. 논문은 검사 함수가 런타임 에러를 내면 실패(0)로 센다. 에러와 실패를 구분하려면 컬럼을 분리해야 한다. FFR 계산을 위해 (assertion_id, passed) 집계가 가능해야 한다.
  - 사람 라벨(좋음/나쁨)을 호출 로그에 붙일 수 있는 label 테이블이나 컬럼을 둔다. 논문의 coverage와 FFR은 라벨 데이터가 있어야 계산되고, 저자들도 라벨 확보가 가장 어렵다고 한다. 3라운드 토론의 페르소나 출력별로도 라벨을 달 수 있게 round, persona 키를 호출 로그에 둔다.
  - RAG 검색 결과(검색된 컨텍스트)를 호출 로그와 같은 키로 남긴다. 논문이 RAG에서는 LLM 응답 전에 검색 컨텍스트에 검사를 걸 수 있다고 제안한다. 입력, 컨텍스트, 출력을 같은 call_id로 묶어야 사후 검사가 가능하다.
- 스키마 요소: prompt template 버전 이력 P_0..P_i, E' (예시 입력·출력 + good(1)/bad(0) 라벨), assertion 함수 시그니처 f(example: dict, prompt: str, response: str), assert_contains_brief_answers_v1 같은 assertion 함수명, FFR (False Failure Rate), coverage threshold α=0.6, FFR threshold τ=0.25, taxonomy of prompt deltas
- 주의점: 논문은 DB 스키마나 로그 테이블을 정의하지 않고 알고리즘(ILP 기반 검사 선별)만 다루므로, 위 설계 제안은 논문 요구 입력에서 추론한 것이다. 단일 프롬프트 파이프라인 9개, 라벨 약 75건 규모라 다중 페르소나·SSE·대량 로그의 보존·파티션 근거는 없다.

## [P044] Towards Observability for Production Machine Learning Pipelines

- 출처: Shreya Shankar, Aditya G. Parameswaran (UC Berkeley), 2022, https://arxiv.org/abs/2108.13557
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - 비전 논문이다. 실험 수치는 없고 연구 과제와 mltrace 프로토타입 구조를 제안한다. 주장은 로깅 파이프라인의 단계별 구성요소 단위 기록과 사후 질의이다.
  - 구성요소 단위로 입력·출력·메타데이터를 자동 기록하고, 추적이 필요할 때 로그를 깊이 우선 탐색해 출처(provenance)를 그때그때 만든다. 의존 관계는 선언하지 않고 입력값 일치로 런타임에 정한다.
  - 입출력 원본을 전부 기록하면 비용이 빠르게 커진다. 저자가 일했던 스타트업에서는 MLflow 로그를 몇 달마다 purge 해야 했다는 일화가 있다(수치 없음). 대안으로 예측 튜플은 reservoir sample, 학습 튜플은 uniform sample, 원본 대신 히스토그램을 기록하자고 제안한다.
  - 사용자는 일부 중간 산출물만 골라 조회하므로, 질의 패턴을 학습해 무엇을 기록할지 정하면 지연과 저장량을 줄일 수 있다고 본다. 데이터 검증 제약의 점검 결과도 로그로 남겨 문제 시 역추적하자고 한다.
- 설계에 주는 것:
  - 실행 단위 테이블을 둔다. 구성요소 정의(이름 PK, 설명, 소유자, 태그)와 실행 기록(구성요소 FK, started_at, ended_at, 코드 버전 또는 git hash, 메모, stale 여부)을 분리한다. 우리 쪽은 에이전트의 RAG 검색, 적재, 토론 라운드, LLM 호출 단계를 구성요소로 보고 실행 기록 행을 남긴다.
  - 입출력은 별도 테이블로 뺀다. 식별자 문자열과 원본 페이로드를 분리하고, 원본은 크기가 크므로 본 행에 넣지 않고 별도 테이블이나 JSONB로 둔다. 보존 기간을 짧게 두거나 샘플링해 저장한다.
  - 의존 관계는 실행 행끼리 연결한다. 부모 실행 id 컬럼(또는 입출력 식별자 일치)으로 두고, 추적은 재귀 CTE로 질의 시점에 만든다. 토론 3라운드와 페르소나 호출의 상하 관계를 이 방식으로 표현할 수 있다.
  - 로그 용량 대책을 처음부터 넣는다. 시간 기준 파티션과 보존 주기로 오래된 원본을 지우고, 요약 지표(히스토그램, 집계)는 오래 남긴다. 고빈도 경로는 샘플링 비율을 설정으로 둔다.
  - 검증 점검 결과와 지표(토큰 수, 지연, 검색 점수 등)를 실행 행에 딸린 별도 지표 테이블로 두면 이상 징후를 SQL 로 질의할 수 있다. 이 항목은 논문의 제안을 우리 쪽에 옮긴 추정이다.
- 스키마 요소: Component, ComponentRun, IOPointer, name (primary key), description, owner, tags, beforeRun, afterRun, start timestamp, end timestamp, inputs, outputs, source code snapshot or git hash, extra notes, staleness indicator, dependent CRs
- 주의점: ML 모델 예측 파이프라인(분포 변화, 라벨 지연)을 다루는 비전 논문이라 LLM 호출·SSE 스트리밍·토큰 비용 같은 요소는 없고, 컬럼 타입·인덱스·파티션 같은 구체 DDL 도 제시하지 않는다. 논문의 실제 프로토타입은 IOPointer 에 문자열 식별자와 원본만 담는 수준이라, 설계 시사점은 개념 수준 참고로 봐야 한다.

## [P045] (Why) Is My Prompt Getting Worse? Rethinking Regression Testing for Evolving LLM APIs

- 출처: Wanqin Ma, Chenyang Yang, Christian Kästner (HKUST, Carnegie Mellon University), 2024, https://arxiv.org/abs/2311.11123
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 제공자가 모델을 조용히 바꾸면 성능이 떨어진다. GPT-3.5 계열 5개 모델, 10개 업데이트 쌍에서 프롬프트+모델 조합의 58.8%가 정확도가 떨어졌고, 그중 70.2%는 5%p 넘게 떨어졌다. 같은 별칭(gpt-3.5-turbo)이 스냅샷(0301, 0613)을 가리키며 바뀐다.
  - 같은 모델 업데이트가 프롬프트마다 다르게 작용한다. 업데이트의 55%는 프롬프트에 따라 오르기도 내리기도 했고, 최적 프롬프트가 P3에서 P4로 바뀌어 8.7%p 차이가 났다. 모델 버전과 프롬프트 버전을 함께 추적해야 한다는 주장이다.
  - 전체 정확도가 올라도 개별 예측의 10.9%는 맞음에서 틀림으로 뒤집혔다. 정확도가 오른 업데이트의 87.9%에서 이전에 맞던 예측이 하나 이상 틀려졌고, 회귀의 90%는 독성 문서에서, 63.8%는 모델이 확신하던(엔트로피 0) 입력에서 났다. 그래서 회귀 테스트는 개별 건이나 전체 평균이 아니라 슬라이스 단위로 봐야 한다.
  - temperature 0.7로 같은 입력을 20번 돌려 확률을 근사했고, 비결정성 때문에 회귀 테스트가 불안정(flaky)해진다. 논문은 통계 검정과 테스트 최소화를 앞으로 과제로 제시하며, 로그 스키마를 직접 제시하지는 않는다.
- 설계에 주는 것:
  - LLM 호출 로그 테이블(예: llm_call_log)에 모델 식별자를 두 칸으로 나눠 둔다. 요청한 별칭(model_requested, 예: gpt-3.5-turbo)과 응답이 알려 준 실제 스냅샷(model_resolved, 예: gpt-3.5-turbo-0613)을 text로 저장한다. 별칭만 남기면 조용한 업데이트 시점을 찾을 수 없다.
  - 프롬프트 버전을 별도 테이블(prompt_version: id, name, template_hash, body, created_at)로 관리하고, 호출 로그에 prompt_version_id(FK)와 템플릿 해시를 남긴다. 모델 버전과 프롬프트 버전의 조합별로 지표를 비교할 수 있어야 한다.
  - temperature, top_p, seed 같은 샘플링 파라미터를 컬럼 또는 params jsonb로 남긴다. temperature 0에서도 출력이 달라질 수 있으므로, 같은 입력의 재호출을 묶을 request_hash(입력 해시)와 반복 번호도 두면 비결정성 분석에 쓴다.
  - 슬라이스 분석용 태그 컬럼을 둔다. 예를 들어 task_type(RAG 검색, 문서 적재, 페르소나 토론), persona, round 번호, 문서 유형을 별도 컬럼으로 빼서 (model_resolved, prompt_version_id, task_type, created_at) 복합 인덱스를 걸면 슬라이스별 회귀 집계가 빨라진다.
  - 출력 원문과 품질 지표(정답 여부, 결론 일치 여부, 형식 위반 등 평가 결과)는 호출 로그와 분리된 평가 테이블(eval_result)에 호출 id로 연결해 저장한다. 모델 변경 전후 같은 입력의 출력을 비교하려면 입력과 출력 원문을 보존 기간 안에서 유지해야 한다.
- 스키마 요소: (없음)
- 주의점: 이 논문은 로그 스키마를 제시하지 않고, 독성 분류(Civil Comments, GitHub Discussion)에서 GPT-3.5 계열만 실험한 탐색적 사례 연구이다. 따라서 위 컬럼 제안은 논문의 결론(모델 버전과 프롬프트 버전 추적, 슬라이스 단위 비교, 비결정성 고려)에서 추론한 것이고, 생성형 작업이나 다중 페르소나 토론에는 검증되지 않았다.

## [P046] Prompting in the Wild: An Empirical Study of Prompt Evolution in Software Repositories

- 출처: Mahan Tafreshipour, Aaron Imani, Eric Huang, Eduardo Almeida, Thomas Zimmermann, Iftekhar Ahmed (UC Irvine, UFBA), 2025, https://arxiv.org/abs/2412.17298
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - PromptSet(프롬프트 61,448개, 저장소 20,598개)에서 정제·필터(스타+50, 기여자 10명 이상, 6개월 이상 활동)를 거쳐 243개 저장소의 프롬프트 변경 1,262건을 git 이력의 이전·이후 버전 쌍과 ROUGE-L 유사도로 추출해 분석했다.
  - 프롬프트 변경을 커밋 메시지에 언급한 비율은 931건 중 204건(21.9%)뿐이다. 그중 69.6%(142건)는 'Update prompts' 같은 일반 문구이고 구체적 사유가 있는 것은 30.4%(62건)다.
  - 사유가 적힌 62건의 분류는 작업별 변경 40, 오타·문법 7, 출력 수정 5, 템플릿 갱신 3, 기술(모델) 변경 대응 3, 재배치 2, 환각 대응 2이다.
  - 변경이 내부 모순을 만든 경우가 후보 205건 중 15건 확인됐다(상충 8, 구조 충돌 4, 형식 불일치 3). 변경 의도와 LLM 응답이 맞는지 볼 수 있던 프로젝트는 7개뿐이었고 4건 반영, 2건 무변화, 1건 의도와 다른 변화였다.
- 설계에 주는 것:
  - 프롬프트 본문을 불변 버전 행으로 저장하는 prompt_version 테이블을 둔다. 컬럼 예: prompt_id, version, body(text), parent_version, content_hash, created_at, created_by. 변경은 update 하지 않고 새 행을 추가한다.
  - 변경 사유를 커밋 메시지에 맡기면 21.9%만 남으므로, change_reason(text, NOT NULL)과 change_category(enum: task_specific, typo, output_format, template, model_adaptation, reformat, hallucination)를 prompt_version 컬럼으로 강제한다.
  - 이전·이후 쌍과 유사도(ROUGE-L)를 변경 분석에 썼으므로, parent_version 참조와 similarity(real) 컬럼을 저장해 두면 큰 변경을 쿼리로 골라낼 수 있다. 계산은 쓰기 시점 또는 배치로 한다.
  - 페르소나별 프롬프트가 여럿이므로 각 LLM 호출 로그 행에 prompt_version_id(FK)와 model 이름을 함께 기록하고 (prompt_version_id, created_at) 인덱스를 둔다. 프롬프트 변경 전후 응답 비교와, 모델 교체 대응 변경(technology adaptation) 추적이 가능해진다.
  - 프롬프트는 런타임에 변수가 채워진 조합이므로 템플릿(prompt_version)과 렌더링된 최종 입력(호출 로그의 별도 text/jsonb 컬럼)을 분리해 저장한다. 구성 요소(directive, examples, output format, style, role, additional info)별 jsonb 필드도 선택 사항으로 고려한다.
- 스키마 요소: PromptSet 필드(저장소 이름, 저장소 내 파일 경로, 원문 프롬프트 텍스트 배열), 변경 기록(이전 버전, 새 버전, 유사도 점수(ROUGE-L)), 프롬프트 구성요소(Directive, Examples, Output Formatting, Style Specifications, Role, Additional Information)
- 주의점: GitHub 오픈소스 Python 저장소의 git 커밋 이력을 분석한 연구라 DB 로그 스키마나 운영 로그 설계를 직접 다루지 않는다. 위 컬럼 제안은 논문 결과에서 추론한 것이며, 테이블·필드 이름 중 논문에 나온 것은 PromptSet 필드와 구성요소 분류뿐이다.

## [P047] WildFeedback: Aligning LLMs With In-situ User Interactions And Feedback

- 출처: Taiwei Shi, Zhuoer Wang, Longqi Yang 외 (Microsoft, USC, UCSD, Purdue, Texas A&M), 2024 (arXiv v4, 2026-04), https://arxiv.org/abs/2408.15549
- 열람 수준: partial
- 근거 수준: measured
- 핵심 내용:
  - WildChat 148,715개 다턴 대화(발화 628,467개)에서 GPT-4o 로 발화 단위 SAT/DSAT 분류를 해 약 12.8%의 대화에서 피드백 신호를 찾았다. SAT 대화 5,447개(발화 8,186개), DSAT 대화 13,582개(발화 27,711개). SAT 기준 9개, DSAT 기준 9개.
  - 선호쌍 한 건은 prompt, user preferences, preferred response, dispreferred response 4요소이다. prompt 는 DSAT 를 유발한 응답 직전까지의 대화 전체이고, 그 응답이 dispreferred 가 되며, 사용자 피드백을 요약한 선호 문장을 system prompt 로 넣어 preferred 를 생성한다. 최종 20,281건.
  - GPT-4 분류기와 사람 주석자의 일치도는 Cohen's kappa SAT 0.69, DSAT 0.50. 체크리스트 평가에서 GPT-4와 사람 일치 57.14%, 사람끼리 63.27%. on-policy 쌍은 체크리스트로 정렬 여부를 걸러 폐기하고, 정렬된 선호 응답 비율은 GPT-4 70% 초과, 소형 모델 약 50%.
  - 평가 셋은 학습에 쓰지 않은 대화와 사용자에서만 뽑고, 추출한 선호 요약을 인스턴스별 체크리스트로 삼아 GPT-4 쌍비교(win/tie/lose)를 한다. 학습은 SFT 1 epoch 후 DPO 1 epoch.
- 설계에 주는 것:
  - 피드백 신호는 대화 로그와 분리된 별도 테이블로 두고 (conversation_id, turn_id) 로 어느 응답 턴에 대한 반응인지 연결해 저장한다. 논문은 반응을 한 발화 단위로 분류하고 그 직전 응답을 dispreferred 로 지목한다.
  - 턴 테이블은 prompt 를 재구성할 수 있게 conversation_id, turn_index, role, content 를 순서대로 보존해야 한다. 선호쌍의 prompt 는 해당 응답 직전까지의 전체 이력이기 때문이다. 턴 단위 UNIQUE(conversation_id, turn_index) 와 conversation_id 인덱스가 필요하다.
  - 피드백 라벨 컬럼은 signal_type(SAT/DSAT), category(논문 기준 gratitude, revision, factual error, style 등 18개 enum 또는 text), labeler(모델명 또는 human), model_version 을 둔다. 분류기 정확도가 kappa 0.5~0.69 라 라벨이 틀릴 수 있으므로 라벨러와 버전을 남겨 재분류할 수 있게 한다.
  - 요약된 사용자 선호 문장(user_preferences text)과 생성된 preferred 응답은 원본 로그 테이블에 섞지 않고 파생 데이터셋 테이블로 분리한다. 원본 응답은 불변으로 두고 파생 테이블이 원본 턴 id 를 참조하게 한다.
  - 평가용 홀드아웃은 대화 또는 사용자 단위로 나눌 수 있어야 하므로 user_id(익명 키)와 conversation_id 를 모든 턴 행에 비정규화해 두거나 조인 가능하게 한다. 논문은 학습에 쓰지 않은 대화와 사용자만 테스트에 쓴다.
- 스키마 요소: SAT, DSAT, prompt, user preferences, preferred response, dispreferred response, checklist, Win/Tie/Lose
- 주의점: 논문은 DB 스키마를 제시하지 않고 공개 데이터셋 구축 방법론만 다루므로, 테이블 설계는 이 방법에서 필요한 데이터 단위를 거꾸로 추정한 것이다. 대상이 ChatGPT 사용자 대화이고 우리는 에이전트 파이프라인(RAG, 다중 페르소나 토론, SSE)이라, 사용자 반응이 자연어 발화로만 오지 않는 점은 그대로 옮기기 어렵다. 5절 결과와 부록은 읽지 못했다.

## [A121] Your AI Product Needs Evals

- 출처: Hamel Husain, 2024, https://hamel.dev/blog/posts/evals/
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 트레이스(대화 한 건 = 사용자 메시지, AI 응답의 연쇄)를 남기는 것이 사람 평가와 모델 평가의 전제 조건이다. 트레이스는 로그의 논리적 묶음이다.
  - 트레이스를 보는 마찰을 모두 없애야 한다. 리뷰 화면에는 평가 중인 tool(기능)과 scenario, 합성 입력인지 실사용자 입력인지, 기능·시나리오 조합 필터, CRM과 트레이스 로깅 시스템 링크를 한 화면에 모았다. 검색·필터·열람이 필수 기능이다.
  - 라벨은 good/bad 이진이 점수나 세밀한 등급보다 관리하기 쉽다. 모델 평가 정렬용 표는 model response, model critique, model outcome(이진)과 사람 쪽 critique, outcome, desired response 열로 구성했고 한 번에 25~50건을 채점했다. 모델과 사람의 일치도를 추적하며, 클래스 불균형이면 agreement 대신 precision과 recall을 따로 잰다.
  - 테스트·평가 결과는 프롬프트·테스트 버전과 함께 CI 밖(Metabase 등 기존 분석 시스템)에 모아 시간순으로 추적한다. 디버깅에도 같은 인프라(검색·필터 가능한 트레이스 DB, 플래그 규칙)가 재사용된다. 최종 출력을 사람이 편집해 파인튜닝 데이터로 큐레이션했다.
- 설계에 주는 것:
  - 트레이스 단위 테이블(대화 또는 요청 1건)과 그 아래 이벤트·스팬 테이블을 나눈다. SSE 요청 한 건, 토론 3라운드, 페르소나 호출이 trace_id 하나로 묶이게 한다. 자료는 구조를 명시하지 않아 이 분할은 우리 추정이다.
  - 리뷰 화면 필터용 열을 일반 컬럼으로 둔다. 기능(feature/tool), 시나리오, 입력 출처(synthetic/real) 같은 값은 JSONB에 묻지 말고 타입 있는 컬럼과 복합 인덱스로 둔다. 자료의 필터 요구에서 나온 설계다.
  - 라벨 테이블을 트레이스 로그와 분리한다. trace_id, 라벨러, outcome(boolean 또는 good/bad), critique(text), desired_response(text), 라벨 종류(human/model), 생성 시각을 둔다. 사람과 모델 판정을 같은 trace에 여러 건 붙여 일치도, precision, recall을 SQL로 낼 수 있게 한다.
  - 시간순 추적을 위해 트레이스에 prompt/test 버전 열(prompt_version 등)과 생성 시각을 넣고 시간 기준 인덱스나 파티션을 건다. 시간대별 오류율 같은 집계를 바로 낼 수 있어야 한다. 자료는 Metabase로 PostgreSQL 같은 기존 분석 DB를 보는 방식을 권한다.
  - 최종 응답과 사람이 고친 응답을 별도 열에 둔다(원본 보존, 편집본 분리). 파인튜닝·디버깅 재사용을 위해 입력, 출력, 중간 도구 호출 결과를 검색 가능하게 저장하고, 보존 기간은 평가 데이터 용도를 고려해 정한다.
- 스키마 요소: trace, model response, model critique, model outcome, phillip_critique, phillip_outcome, phillip_desired response, listing_array
- 주의점: DB 스키마를 직접 제시하는 글이 아니고 열 이름은 스프레드시트 예시에서 나온 것이라, 테이블 구조는 글의 요구를 읽고 추정한 것이다. 단일 앱(Rechat)의 사례이며 파티션, 보존, 쓰기 방식, 비용 같은 수치는 없다.

## [A122] Q: Why is "error analysis" so important in AI evals, and how is it performed?

- 출처: Hamel Husain, Shreya Shankar, 2025, https://hamel.dev/blog/posts/evals-faq/why-is-error-analysis-so-important-in-llm-evals-and-how-is-it-performed.html
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - 오류 분석은 평가에서 가장 중요한 활동이다. 대표 트레이스를 모으고, 자유 메모(open coding)를 달고, 메모를 실패 분류(axial coding)로 묶은 뒤 범주별 실패 수를 센다.
  - 처음에는 트레이스 하나에서 처음 발견한 실패만 적는다. 상류 오류가 하류 문제를 만들기 때문이다. 독립된 실패가 여럿이면 모두 태깅해도 된다.
  - 처음 30개 트레이스는 사람이 직접 주석한다. 이후 에이전트(LLM)가 나머지에서 비슷한 실패를 제안하고 사람이 수락·거절하며 반복한다. 새 검토가 새 실패 유형을 더 내지 않을 때(theoretical saturation)까지 한다.
  - 작업 풀은 다양한 트레이스 약 100개가 지침이다. 사용자 피드백순, 클러스터링, 고확률 실패 패턴순 정렬로 표본을 고를 수 있다. 글은 주장과 절차 중심이며 실측 수치나 스키마는 없다.
- 설계에 주는 것:
  - 트레이스(요청 단위)와 분리된 주석 테이블을 둔다. 컬럼은 trace_id(FK), annotator, note(text, 자유 메모), created_at 정도다. 한 트레이스에 메모가 여러 개일 수 있으니 1:N으로 한다. 컬럼 이름은 글에 없고 우리가 정한 것이다.
  - 실패 분류용 테이블을 따로 둔다. failure_category(id, name, description)와 메모-범주 연결(annotation_id, category_id)이다. 범주는 나중에 합치고 쪼개므로 메모에 문자열로 박지 않고 FK로 참조한다.
  - 범주별 실패 개수를 세는 쿼리가 핵심이므로 category_id와 trace_id에 인덱스를 둔다. 첫 실패인지 여부를 구분하려면 annotation에 is_first_failure(boolean)를 둔다. 토론 3라운드처럼 단계가 있는 로그는 어느 단계(span)에서 처음 실패했는지 span_id나 step 참조를 함께 저장한다.
  - 에이전트가 제안한 라벨과 사람이 확정한 라벨을 구분한다. source(human/agent)와 status(suggested/accepted/rejected) 컬럼을 둔다. 수락·거절 이력이 반복 정제의 근거가 된다.
  - 트레이스 선택 정렬(사용자 피드백, 클러스터, 실패 패턴)을 지원하도록 트레이스 쪽에 feedback 값과 임베딩 또는 클러스터 id를 둘 수 있게 한다. 주석 테이블은 작은 규모(수십~100건 단위)라 파티션은 불필요하고 트레이스 본문 보존과 분리해 길게 보존한다.
- 스키마 요소: (없음)
- 주의점: 절차 설명 글이라 테이블·필드 이름이나 수치 실측이 없고, 위 컬럼 제안은 이 글의 절차에서 우리가 유추한 것이다. 소규모 수작업 주석(약 100건) 전제라 대량 자동 로깅의 쓰기·보존 설계 근거로는 쓸 수 없다.

## [A123] Using LLM-as-a-Judge For Evaluation: A Complete Guide

- 출처: Hamel Husain, 2024, https://hamel.dev/blog/posts/llm-judge/
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 30개 이상 회사의 평가 체계 구축 경험에서 나온 'Critique Shadowing' 절차다. 도메인 전문가 1명이 trace마다 이진 Pass/Fail 판정과 상세 critique(서술형 사유)를 남기고, 이를 LLM judge의 few-shot 예시로 쓴다.
  - 1~5점 척도 지표 여러 개는 행동으로 이어지지 않고, 전문가 판정과 상관이 없는 경우가 많다고 지적한다. 시작은 이진 판정으로 한다.
  - judge 검증은 사람 라벨을 train 10~20%, dev 40~45%, test 40~45%로 나눠 한다. dev와 test는 각 라벨당 30~50건을 권한다. 지표는 일치율이 아니라 TPR과 TNR이다. 실패율이 5%이면 항상 Pass라고 답하는 judge도 일치율 95%가 나오기 때문이다.
  - 모델을 바꾸면 절차를 다시 돌려 재측정해야 한다. 전문가가 전수 채점할 필요는 없고 대표 표본이면 된다. 데이터 구성 축은 feature, scenario, persona다.
- 설계에 주는 것:
  - 사람 라벨 테이블을 trace/run 테이블과 분리해 둔다. 컬럼 예시는 trace_id(FK), labeler_id, verdict(boolean 또는 pass/fail enum), critique(text), labeled_at이다. 1~5점 척도 컬럼은 두지 않는다.
  - 자동 judge 결과는 별도 eval_result 테이블에 둔다. judge_model, judge_prompt_version, verdict, critique, 실행 시각을 저장한다. 같은 trace_id로 사람 라벨과 조인해 TPR/TNR을 SQL로 계산할 수 있다. 모델이나 프롬프트를 바꾸면 재측정이 필요하므로 버전 컬럼은 필수다.
  - 라벨 행에 split(train/dev/test)을 컬럼으로 저장해 dev/test가 프롬프트에 섞이지 않도록 고정한다. test는 한 번만 쓰기 때문에 split 변경 이력도 추적할 수 있어야 한다.
  - trace에 feature, scenario, persona 같은 분류 차원을 태그 컬럼으로 두면 슬라이스별 실패율을 집계할 수 있다. 우리 시스템에서는 RAG 검색, 문서 적재, 토론 라운드, 페르소나 단계가 이에 해당한다. 이는 저자 분류를 우리 구조에 옮긴 해석이다. 오류 유형 분류를 trace에 붙이는 Step 6의 error analysis와도 맞닿는다.
  - 라벨이 적은 데이터(30~50건 단위)라 파티션이나 쓰기 최적화는 필요 없다. 대신 critique가 길고 few-shot으로 재사용되므로 text 컬럼에 길이 제한을 두지 않는다. 판정 근거로 쓰려면 사람이 trace 전체 맥락(입력, 검색 결과, 도구 호출)을 한 화면에서 볼 수 있게 저장해야 한다.
- 스키마 요소: Pass/Fail, critique, train set, dev set, test set, true positive rate, true negative rate, Features, Scenarios, Personas
- 주의점: 테이블 DDL이나 필드 이름이 글에 정의돼 있지 않아, 위 컬럼 구조는 글의 절차에서 추론한 것이다. 글의 중심은 평가 방법론이고 로그 인프라(파티션, 보존, 쓰기 방식)는 다루지 않으며, 수치도 라벨 분할 비율과 샘플 수 권고로 실측 벤치마크는 아니다.

## [A124] A pragmatic guide to LLM evals for devs

- 출처: Gergely Orosz, Hamel Husain (The Pragmatic Engineer), 2025, https://newsletter.pragmaticengineer.com/p/evals
- 열람 수준: partial
- 근거 수준: production_case
- 핵심 내용:
  - trace는 사용자 질의, 중간 LLM 추론 단계, 도구 호출, 최종 응답을 모두 담은 상호작용 전체 기록이다. 이것이 있어야 무슨 일이 있었는지 복원된다.
  - 오류 분석 순서는 데이터 뷰어 제작, open coding(서술형 메모), axial coding(5~10개 주제로 묶기), 빈도 집계(피벗 표)다. 트레이스는 다양하게 최소 100건 검토하고, 가장 앞 단계의 첫 실패 하나만 주석한다. 하단 연쇄 증상은 따로 적지 않는다.
  - NurtureBoss 사례에서 피벗 표로 세어 보니 날짜 처리, 핸드오프 실패, 대화 흐름 문제 3가지가 대부분이었다. 범용 지표(helpfulness, factuality 1~5점)는 점수의 의미를 알 수 없어 쓸모없다고 한다.
  - 결정적 실패는 코드 평가(golden dataset, 입력과 기대 출력 대조)로, 주관적 실패는 LLM 심사로 처리한다. 전문가 라벨은 PASS/FAIL 이진값과 상세 critique(근거 서술)로 남기며 1~5점 척도는 피한다. 본문 뒤쪽(심사 정렬, TPR/TNR, CI/CD, 운영 모니터링)은 유료라 읽지 못했다.
- 설계에 주는 것:
  - trace 단위 부모 테이블(trace_id 기준)과 span/step 자식 테이블을 나눈다. 자식에는 LLM 호출, 도구 호출, RAG 검색, 토론 라운드와 페르소나 단계를 순서(seq)와 함께 저장한다. 이래야 한 건의 응답 전체를 재구성할 수 있다.
  - 검토 메모 전용 테이블(예: trace_review)을 둔다. 열 후보는 trace_id, 선택적 span_id, reviewer, open_note(text), first_failure_step(첫 실패 지점), axial_category, created_at이다. 첫 실패 단계 열이 있으면 연쇄 오류를 한 건으로 센다.
  - axial_category는 별도 taxonomy 테이블(5~10개 주제)을 참조하는 FK로 두고, 카테고리별 건수를 GROUP BY 로 집계한다. 자료의 피벗 표가 곧 이 쿼리다. open note 는 미리 정한 체크리스트 없이 자유 텍스트로 받는다.
  - 판정 열은 pass/fail 이진 boolean 과 critique text 로 설계하고 1~5점 정수 열은 만들지 않는다. golden dataset 용으로 검토를 통과한 trace 를 표시하는 플래그(또는 별도 테이블)를 두고 입력, 기대 출력, 사람 판정을 보관한다.
  - 100건 이상 다양하게 뽑는 검토 표본을 위해 trace 테이블에 시작 시각, 페르소나·검토 절차 종류, 실패 여부 같은 필터용 열과 인덱스를 둔다. 검토 화면에서 한 trace 의 도구 호출 접기·펼치기가 되도록 span 은 trace_id 로 한 번에 조회되어야 한다.
- 스키마 요소: trace, User Query, Expected Output, open coding, axial coding, critique, PASS/FAIL, golden dataset
- 주의점: 유료 글이라 앞부분 3개 섹션 중간까지만 읽었고, 자료는 테이블 정의나 컬럼 이름을 제시하지 않아 위 설계는 워크플로에서 추론한 것이다. NurtureBoss 는 단일 에이전트 대화이고, 우리는 다중 페르소나 토론과 RAG 가 있어 span 구조를 따로 정해야 한다.

## [A125] Patterns for Building LLM-based Systems & Products

- 출처: Eugene Yan, 2023, https://eugeneyan.com/writing/llm-patterns/
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - 피드백은 명시적(요청에 대한 응답)과 암묵적(상호작용에서 얻음)으로 나뉜다. 명시적 예는 thumbs up/down과 regenerate이고, 암묵적 예는 수락·수정·무시와 사용 패턴이다.
  - Copilot류의 암묵적 신호는 전체 수락이 강한 긍정, 수정 후 수락이 긍정, 무시가 중립 또는 부정이다. 제안을 만든 주석을 고치면 첫 생성이 부족했다는 뜻이다.
  - Midjourney는 재생성을 부정, 변형 요청을 긍정, 업스케일과 다운로드를 강한 긍정으로 쓴다. 대화 길이와 일일 사용량도 신호지만 긴 대화가 좋은지 나쁜지는 해석이 모호하다.
  - 피드백은 evals, fine-tuning, guardrails 구축에 쓰이고, 데이터가 LLM 제품의 몇 안 되는 해자라고 본다. 모니터링 일화로 LLM이 고객지원을 대체하자 손실이 12배였다는 A/B 테스트가 나온다.
- 설계에 주는 것:
  - 피드백 테이블에 종류 구분 열(kind: explicit/implicit)과 신호 열(signal: thumbs_up, thumbs_down, regenerate, accept, accept_edited, ignore, edit_prompt 등)을 따로 둔다. 강도는 신호 이름에서 파생하고, 점수가 필요하면 별도 열로 둔다.
  - 피드백 행은 대상 응답의 ID(message_id, 토론이면 라운드·페르소나 ID)와 요청 trace_id를 외래키로 가진다. 자료에는 스키마가 없으므로 이 연결은 우리 설계 판단이다. 이렇게 해야 피드백을 evals와 파인튜닝 데이터로 되돌려 쓸 수 있다.
  - 암묵적 신호는 UI 이벤트가 많이 쌓이므로 append-only 이벤트 테이블로 두고, 쓰기는 비동기 배치로 처리한다. 월별 파티션과 created_at 인덱스를 둔다. 명시적 피드백은 양이 적으니 별도 테이블로 분리해도 된다.
  - 수정 후 수락은 원문과 수정본을 비교해야 하므로 수정 전후 텍스트나 diff를 JSONB 또는 TEXT 열로 보관한다. 자료는 이 열을 명시하지 않으니 우리 추정이다.
  - 대화 길이와 일일 사용량 같은 집계 지표는 원본 이벤트에서 뷰나 롤업으로 계산한다. 의미가 모호한 지표라 원본 이벤트를 지우지 않고 보존 기간을 길게 잡는다.
- 스키마 요소: (없음)
- 주의점: 테이블, 필드, 스키마 예시, 수치 실측이 없는 개념 글이라 컬럼 수준 설계는 우리 추정이다. 피드백 대상이 사용자 UI 중심이어서, 서버 간 호출 로그나 SSE 스트림, 다중 페르소나 토론 로그에는 직접 대응하지 않는다.

## [A126] What We've Learned From A Year of Building with LLMs

- 출처: Eugene Yan, Bryan Bischof, Charles Frye, Hamel Husain, Jason Liu, Shreya Shankar (저자 명단은 원문 본문에서 직접 확인하지 못했고 기억에 따른 추정이다), 2024, https://applied-llms.org/
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - LLM 입출력을 로그로 남기고 매일 표본을 살펴본다. 새 실패 유형을 발견하면 바로 assertion 이나 eval 로 만든다. 리뷰·주석 작업은 on-call 업무에 넣으라고 권한다 (2.1.2).
  - 출력이 없었던 경우도 기록해야 한다. 제공자 지연이나 콘텐츠 필터 차단으로 출력이 나오지 않을 수 있어서, 입력과 (없을 수 있는) 출력을 일관되게 로그로 남기라고 한다.
  - 모델 버전을 고정(pin)한다. 예: gpt-4-turbo-1106. Voiceflow 는 gpt-3.5-turbo-0301 에서 1106 으로 옮기자 의도 분류 성능이 10% 떨어졌다. 최신 모델을 쓰는 shadow pipeline 을 두라는 권고도 있다 (2.2.3).
  - LLM-as-Judge 반복 개선 사례에서 LLM 응답, 판정자의 critique(CoT), 최종 결과를 함께 로그로 남겨 이해관계자와 검토했다. 세 번 반복에서 사람과의 일치율이 68%에서 94%로 올랐다. 사실 불일치의 기준 발생률은 5~10%이고 2% 아래로 내리기는 어렵다고 한다.
- 설계에 주는 것:
  - 입출력 원문 로그 테이블을 둔다. 요청 본문과 응답 본문은 jsonb 또는 text 로 저장하고, 출력이 없거나 차단된 호출도 행을 남긴다. status, error, finish_reason 같은 컬럼이 필요하고 output 은 NULL 을 허용한다.
  - 모델 버전 컬럼을 둔다. model 에는 별칭이 아니라 고정된 전체 식별자(예: gpt-4-turbo-1106 형태)를 저장하고, 프롬프트 버전도 함께 기록한다. 버전 이동 전후의 품질 차이를 비교하려면 이 값으로 묶어야 한다.
  - 일일 표본 검토를 위해 created_at 시간 인덱스를 두고, 무작위 표본과 실패 건을 쉽게 뽑을 수 있게 한다. 검토 결과를 남길 라벨·주석 컬럼 또는 별도 annotation 테이블이 필요하다(자료는 테이블 구조를 제시하지 않으므로 이 부분은 우리 추론이다).
  - judge 실행 기록은 응답, critique(CoT), 최종 판정을 한 묶음으로 저장한다. 토론 절차의 페르소나 발언과 라운드별 결론에도 같은 방식을 쓸 수 있다.
  - shadow pipeline 을 쓸 경우 같은 입력에 대해 운영 모델과 신규 모델의 출력을 나란히 비교할 수 있어야 한다. 같은 요청 id 아래 모델 버전만 다른 행을 두는 구조를 고려한다. 이것도 자료의 직접 설계가 아니라 우리 추론이다.
- 스키마 요소: (없음)
- 주의점: 테이블·컬럼·인덱스·파티션·보존 기간 같은 구체적 스키마는 이 글에 없고, 로그 대상과 이유만 말하는 원칙 수준의 글이다. SSE 스트리밍, RAG 검색 로그, 다중 페르소나 토론, 개인정보와 보존 정책은 다루지 않아 우리 설계 판단으로 채워야 한다.

## [A127] Data Flywheels for LLM Applications

- 출처: Shreya Shankar, 2024, https://www.sh-reya.com/blog/ai-engineering-flywheel/
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - 운영 트레이스, 메트릭 점수, 사람이 고친 출력을 DB에 쌓고, 실행 시점에 가장 비슷한 고친 트레이스를 few-shot 예시로 꺼내 프롬프트에 넣는 순환을 제안한다. 글쓴이는 few-shot 예시가 프롬프트 개선에 가장 효과적이라는 경험적 근거를 든다.
  - 메트릭별로 운영 응답을 주기적으로 표본 추출해 사람이 라벨을 붙이고, 타임스탬프와 함께 DB에 저장한다. 임베딩 인덱스를 따로 두는 사례가 있고, 라벨 최신성으로 검색 점수에 가중을 주는 아이디어도 나온다(글쓴이도 실제 적용 사례는 모른다고 밝힌다).
  - LLM 호출이 여러 단계로 이어진 그래프는 노드 유형(분류기, 작성자, 코드 생성)마다 검증을 달리 건다. 단계별 검증 결과에 라벨을 붙여 단계별 정확도를 구하면 오류가 어느 단계에서 불어나는지 추적할 수 있다. 다단계 파이프라인 검증은 미해결 연구 문제로 남겨 둔다.
  - 품질을 한 덩어리 점수로 매기지 않고 메트릭별 이진(True/False) 라벨로 나눈다. 라벨 일관성과 LLM 판정기 정렬이 쉬워지고, 어느 메트릭이 실패하는지 드러난다. 입력 검증(언어, 민감정보, 이상 입력)도 로그 대상으로 다룬다.
- 설계에 주는 것:
  - 로그 본체와 평가 라벨을 다른 테이블로 나눈다. 예를 들어 trace(호출 단위 입출력)와 trace_label(trace_id, metric, 이진 값, 라벨러가 사람인지 LLM인지, labeled_at)을 두고, 메트릭마다 한 행씩 쌓는다. 메트릭을 컬럼으로 고정하지 않아야 메트릭 추가와 폐기가 쉽다.
  - 사람이 고친 출력은 원본을 덮어쓰지 않고 별도 컬럼이나 테이블(fixed_output, fix_reason, fixed_at)에 둔다. 원본과 수정본을 같이 남겨야 LLM 판정과 사람 판단이 어긋난 사례를 골라 낼 수 있다.
  - 라벨과 수정본에 timestamptz 를 넣고 (metric, labeled_at desc) 인덱스를 둔다. 최근 라벨 우선 조회와 주기적 표본 추출에 쓴다. 유사 트레이스 검색이 필요하면 입력 임베딩 컬럼을 pgvector 로 두는 방안이 있는데, 글에는 임베딩 인덱스를 따로 둔다는 언급만 있고 PostgreSQL 구현은 없다.
  - 토론 3라운드 같은 다단계 흐름은 단계(노드) 단위 행으로 기록하고 부모 호출 id, 노드 유형(분류, 작성, 검색 등), 단계별 검증 결과를 남긴다. 그래야 단계별 정확도를 집계해 오류가 어디서 커지는지 볼 수 있다. 구체적인 스키마는 글에 없고 개념 제안이다.
  - 입력 검증 결과(언어, 민감정보 탐지, 이상 입력 여부)도 요청 로그에 플래그 컬럼으로 남긴다. 메트릭은 매번 계산하지 않고 뷰나 머티리얼라이즈드 뷰로 두는 선택지를 글이 질문으로 던진다. 어느 쪽이 나은지는 글에 답이 없다.
- 스키마 요소: (없음)
- 주의점: 구체적인 테이블, 컬럼, 인덱스 이름이나 수치는 없고 개념 수준의 프레임워크와 연구 질문뿐이다. 모델 호출 로그의 필드 설계 근거로는 약하고, 로그에서 평가 데이터로 넘기는 연결 구조의 방향 근거로만 쓸 수 있다.

## [A128] Demystifying evals for AI agents

- 출처: Anthropic Engineering (Mikaela Grace, Jeremy Hadfield, Rodrigo Olivares, Jiri De Jonghe), 2026, https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - transcript(trace, trajectory)는 한 시도(trial)의 전체 기록이다. 출력, 도구 호출, 추론, 중간 결과를 모두 포함한다. 최종 환경 상태(outcome)와 transcript를 구분한다. 예를 들어 '예약했다'는 말과 DB에 예약 행이 있는지는 별개다.
  - 평가 용어는 task(입력과 성공 기준), trial(시도), grader(채점), outcome, suite로 나뉜다. 같은 task를 여러 trial로 돌려 pass@k와 pass^k를 낸다. 예: 시도당 성공률 75%, 3회 모두 성공할 확률은 약 42%.
  - 처음에는 실제 실패에서 뽑은 20~50개 과제면 충분하다. 버그 트래커와 지원 큐의 사용자 보고 실패를 테스트 케이스로 바꾸라고 권한다. 실패 원인을 가리려면 transcript를 직접 읽어야 하며, 점수만으로는 채점 버그와 에이전트 실수를 구분하지 못한다.
  - 추적 지표는 n_turns, n_toolcalls, n_total_tokens, time_to_first_token, output_tokens_per_sec, time_to_last_token이다. 사례: CORE-Bench에서 채점 버그를 고치자 점수가 42%에서 95%로 올랐다. trial은 깨끗한 환경에서 격리해야 하고, 공유 상태는 상관된 실패를 만든다.
- 설계에 주는 것:
  - trial 단위 테이블(예: 토론 1회 실행)과 그 아래 step/event 테이블을 분리한다. 토론 1회마다 run_id를 두고, 라운드, 페르소나, LLM 호출, 도구·RAG 호출을 transcript 한 줄로 재구성할 수 있게 run_id+seq 순서 컬럼과 (run_id, seq) 인덱스를 둔다. 이 구조는 글이 말한 transcript 정의에서 옮긴 것이고, 테이블 형태는 글에 없다.
  - transcript(과정)와 outcome(최종 결론, 결과 상태)을 별도 컬럼 또는 테이블로 나눈다. 최종 결론 행과 SSE로 보낸 말이 다를 수 있으므로 저장된 결과를 기준으로 삼을 수 있어야 한다.
  - step 행에 토큰 수(입력/출력 합계), 도구 호출 횟수, turn 수, TTFT, 초당 출력 토큰, 마지막 토큰까지 시간을 숫자 컬럼으로 둔다. SSE 스트리밍이므로 첫 토큰 시각과 마지막 토큰 시각을 타임스탬프로 남긴다. 글이 추적 지표로 든 항목이다.
  - 같은 입력의 반복 실행을 묶을 task_id(또는 case_id)와 trial 번호 컬럼을 둔다. 실패 run을 평가 과제로 승격하는 플래그나 별도 테이블(참조 run_id, 기대 결과)을 두면 pass^k 같은 반복 지표를 SQL로 집계할 수 있다. 승격 테이블 형태는 글에 없고 내가 낸 제안이다.
  - 채점 결과는 grader별 행(grader 종류 code/model/human, 점수, 통과 여부, 부분 점수)으로 별도 테이블에 둔다. LLM 판정에는 'Unknown' 값을 허용한다. 글의 권고(grader 3종, partial credit, 차원별 독립 judge)를 옮긴 것이다. 평가 실행 로그와 운영 로그는 사실상 분리하고, 운영 run은 격리된 평가 환경을 쓰지 않는다는 점을 표시하는 컬럼이 필요하다.
- 스키마 요소: task(id, desc, graders, tracked_metrics), graders(type: deterministic_tests, llm_rubric, static_analysis, state_check, tool_calls, transcript), llm_rubric(rubric, assertions), state_check(expect), tool_calls(required, tool, params), transcript(max_turns), tracked_metrics(n_turns, n_toolcalls, n_total_tokens), latency(time_to_first_token, output_tokens_per_sec, time_to_last_token), transcript / trace / trajectory, trial, outcome, pass@k, pass^k
- 주의점: 이 글은 에이전트 평가 방법론이며 로그 DB 스키마를 직접 제시하지 않는다. 나온 필드는 평가 과제 정의용 YAML 예시뿐이라 테이블 설계는 추론이다. 인덱스, 파티션, 보존 기간, 쓰기 방식에 대한 내용은 없다.

## [A129] Langfuse Scores Data Model

- 출처: Langfuse (ClickHouse, Inc.), 2026, https://langfuse.com/docs/evaluation/evaluation-methods/data-model
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - Score 한 건은 Trace, Observation, Session, DatasetRun 중 정확히 하나만 참조한다. 필드는 id, name, value(number), stringValue, dataType, source, comment, traceId, observationId, sessionId, datasetRunId, configId 이다.
  - dataType 은 NUMERIC, CATEGORICAL, BOOLEAN, TEXT 네 가지다. value 는 numeric·boolean 에서 항상 값이 있고 categorical 은 선택이며 text 는 쓰지 않는다. stringValue 는 categorical·boolean·text 에 쓴다.
  - source 는 API, EVAL, ANNOTATION 세 값이며 필수다. id 는 SDK 가 자동 생성하고 멱등 키로 써서 점수를 갱신할 수도 있다.
  - ScoreConfig 는 name, dataType, isArchived, minValue, maxValue, categories(label-value 목록), description 으로 점수 스키마를 고정한다. 설정은 불변이며 보관(archive)만 되고, text 는 1~500자로 제한된다.
- 설계에 주는 것:
  - 점수 테이블을 trace 와 분리해 만든다. 열은 id, name, value(double precision 또는 numeric), string_value(text), data_type, source, comment, config_id 로 두고, 대상 열은 trace_id, observation_id, session_id, dataset_run_id 를 nullable 로 둔다.
  - 대상이 정확히 하나라는 규칙은 CHECK 제약으로 옮긴다. 예시는 num_nonnulls(trace_id, observation_id, session_id, dataset_run_id) = 1 이다. 우리 시스템에서는 토론 라운드나 페르소나 단위 점수를 위해 대상 열을 round_id, persona_run_id 등으로 바꿀 수 있다.
  - data_type 과 source 는 text + CHECK 또는 enum 으로 고정한다. value 와 string_value 를 나눠 두면 숫자 집계(AVG 등)와 범주 필터를 따로 인덱싱할 수 있다.
  - 점수 id 를 클라이언트가 만들어 INSERT ... ON CONFLICT (id) DO UPDATE 로 멱등 쓰기와 수정을 지원한다. 인덱스는 (name, created_at), (trace_id), (observation_id) 정도를 후보로 둔다. 이 인덱스는 자료에 없는 내 추정이다.
  - score_configs 를 별도 테이블로 두고 name, data_type, min_value, max_value, categories(jsonb), is_archived, description 을 둔다. 삭제 대신 보관 플래그를 써서 과거 점수가 가리키는 설정이 남게 한다.
- 스키마 요소: Score, ScoreConfig, id, name, value, stringValue, dataType, source, comment, traceId, observationId, sessionId, datasetRunId, configId, NUMERIC, CATEGORICAL, BOOLEAN, TEXT, API, EVAL, ANNOTATION, isArchived, minValue, maxValue, categories, description
- 주의점: 이 글은 필드 정의만 있고 저장 엔진, 인덱스, 파티션, 보존, 쓰기 성능 수치는 없다. Langfuse 는 ClickHouse 기반이라 PostgreSQL 에 그대로 옮기려면 타입과 인덱스를 따로 정해야 한다.

## [A130] Langfuse Datasets

- 출처: Langfuse (ClickHouse, Inc.), 2026, https://langfuse.com/docs/evaluation/experiments/datasets
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 데이터셋 항목은 source_trace_id 와 선택적 source_observation_id 로 운영 trace 또는 특정 observation 을 가리킨다. 항목 자체는 input, expected_output, metadata 를 따로 복사해 가진다.
  - 항목을 추가, 수정, 삭제, 보관(ARCHIVED)할 때마다 새 데이터셋 버전이 생긴다. 버전은 별도 번호가 아니라 타임스탬프이고, GET 은 기본으로 최신을 돌려주며 version 타임스탬프를 주면 그 시점의 항목만 돌려준다. 버전은 항목에만 적용되고 스키마 변경은 버전을 만들지 않는다.
  - id 를 주고 다시 쓰면 upsert 로 수정된다. 삭제와 보관은 이후 실험 실행에서 항목을 뺀다. 과거 버전으로 실험을 재현할 수 있다.
  - 데이터셋 이름은 프로젝트 안에서 유일하다. 이름에 슬래시를 넣으면 가상 폴더가 된다. input 과 expected_output 에 JSON Schema 를 걸어 검증할 수 있고, 일괄 추가는 일부 실패를 허용하며 오류를 기록한다.
- 설계에 주는 것:
  - 운영 로그 테이블(trace, observation 에 해당)과 평가 데이터셋 테이블(dataset, dataset_item)을 분리한다. dataset_item 에 source_trace_id, source_observation_id 를 nullable 컬럼으로 두고, input, expected_output, metadata 는 jsonb 로 복사 저장한다. 로그가 보존 기간 뒤 삭제돼도 항목이 깨지지 않으려면 FK 제약은 걸지 않는 편이 낫다고 본다(자료에 FK 언급은 없고 내 추정이다).
  - 항목 변경 이력은 dataset_item 에 valid_from, valid_to(또는 created_at 과 status) 를 두는 append-only 방식으로 둘 수 있다. 같은 item id 로 행을 추가하고 최신 행을 조회하는 식이며, '시점 T 의 데이터셋'은 created_at <= T 중 항목별 최신 행으로 구한다. (item_id, created_at DESC) 복합 인덱스가 필요하다.
  - 삭제와 보관은 물리 삭제 대신 status(ACTIVE, ARCHIVED) 로 표시한다. 버전 재현을 위해 삭제도 이력 행으로 남기는 방식이 자료의 동작과 맞는다.
  - SSE 응답과 3라운드 토론의 검토 결과를 평가 항목으로 넘길 때 단위를 정해야 한다. 요청 전체는 trace, 라운드나 페르소나 호출 하나는 observation 으로 두면 source_observation_id 로 특정 호출을 가리킬 수 있다.
  - dataset 은 name 유일 제약(프로젝트 단위), input_schema, expected_output_schema 를 jsonb 로 가진다. 스키마 변경은 항목 버전과 분리한다. 일괄 적재는 행 단위 성공과 실패를 기록하는 작업 테이블을 둔다.
- 스키마 요소: source_trace_id, source_observation_id, input, expected_output, metadata, id, status, ARCHIVED, name, description, input_schema, expected_output_schema, version
- 주의점: 공식 사용법 문서라 SDK 인자와 동작만 있고 내부 DB 테이블, 컬럼 타입, 인덱스는 나오지 않는다. 버전 저장 방식(행 이력인지 타임스탬프 필터인지)도 명시되지 않아 위 테이블 설계는 동작에서 추정한 것이다. 페이지는 WebFetch 없이 curl 로 받아 본문 텍스트로 읽었다.

## [A131] Link Prompts to Traces (Langfuse Prompt Management)

- 출처: Langfuse, 2026, https://langfuse.com/docs/prompt-management/features/link-to-traces
- 열람 수준: partial
- 근거 수준: spec
- 핵심 내용:
  - 프롬프트를 trace 전체가 아니라 개별 generation 관찰에 연결하는 방식을 권장한다. Python SDK는 generation 생성 시 prompt 인자로 프롬프트 객체(이름과 버전)를 넘긴다.
  - 연결하면 프롬프트 화면에서 Linked Generations 탭과 Metrics 탭으로 버전별 지연, 비용, 점수를 비교한다. 예시는 movie-critic v3이다.
  - 같은 컨텍스트의 여러 generation이 같은 프롬프트 버전을 쓰면 propagate_attributes(prompt=prompt)로 한 번에 전파한다(Python SDK 4.14.0 이상).
  - SDK 변형은 Python, JS/TS, OpenAI SDK, Langchain, Vercel AI SDK 등이다. 내부 테이블이나 DDL은 이 페이지에 없다.
- 설계에 주는 것:
  - LLM 호출 로그 테이블(generation 단위 한 행)에 prompt_name text, prompt_version int 컬럼을 둔다. trace 단위가 아니라 호출 단위에 붙여야 한 trace 안에서 프롬프트가 다른 호출도 구분된다.
  - 페르소나 3라운드 토론처럼 호출마다 프롬프트가 다르므로 persona·round와 prompt_name·prompt_version을 함께 기록해 페르소나별·버전별 집계가 가능하게 한다.
  - 버전별 지연·토큰·비용·점수 비교는 (prompt_name, prompt_version, created_at) 복합 인덱스와 GROUP BY 질의로 처리한다. 점수는 별도 scores 테이블에 generation id로 연결하는 구조를 검토한다.
  - 같은 요청 안에서 같은 프롬프트 버전을 여러 호출이 쓰면 요청 컨텍스트(contextvar)에서 한 번 설정해 전파하는 방식으로 로깅 코드 중복과 누락을 줄인다.
  - 프롬프트 본문은 로그 행에 복사하지 말고 prompts 테이블(name, version, body)을 참조하는 외래키 또는 이름·버전 쌍만 둔다.
- 스키마 요소: prompt, movie-critic, model, name, as_type=generation, propagate_attributes, Linked Generations, Metrics
- 주의점: 페이지는 SDK 사용법과 UI 설명이 중심이라 Langfuse 내부 DB 스키마는 나오지 않으며, 컬럼 설계는 위 개념에서 추론한 것이다. 일부 SDK 탭(JS, Langchain 등)은 끝까지 읽지 못했다.

## [A132] Langfuse Metrics API (v2)

- 출처: Langfuse, 2025, https://langfuse.com/docs/metrics/features/metrics-api
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - v2 는 traces 뷰를 없애고, 트레이스 수준 집계를 넣을 수 있는 넓은 observations 테이블(wide observations table) 하나로 질의한다. 질의당 DB 작업이 줄어 v1 보다 빠르다고 설명한다.
  - 질의 모델은 view(observations, scores-numeric, scores-categorical, scores-boolean, billable-units), dimensions, metrics(measure+aggregation), filters, fromTimestamp/toTimestamp, orderBy, config.row_limit 의 조합이다.
  - 기본 row_limit 은 100행, 최대 1,000행이다. id, traceId, userId, sessionId 는 고카디널리티라 top-N 질의(row_limit 명시, metric 내림차순 orderBy, timeDimension 없음)에서만 그룹화할 수 있고, 필터로는 항상 쓸 수 있다.
  - isRootObservation 불리언 차원으로 애플리케이션 진입점(부모가 없는 루트와, 계측 단계에서 부모가 제외된 논리적 루트)을 구분한다. 구 SDK 데이터는 최대 15분 늦게 보일 수 있다.
- 설계에 주는 것:
  - 호출 단위(LLM 호출, RAG 검색, 적재 단계, 페르소나 발언)를 한 종류의 넓은 observations 형 테이블에 한 행씩 넣고, trace_id·parent_id·type 으로 계층을 표현한다. 트레이스 전용 테이블은 두지 않고 trace_id·user_id·session_id 를 각 행에 복제해 조인 없이 집계한다.
  - 집계에 쓸 측정값을 컬럼으로 둔다. 예: total_cost numeric, 토큰 수 정수, latency 정수(ms). 차원은 provided_model_name, environment, 단계 이름 같은 낮은 카디널리티 컬럼으로 둔다. 질의가 '차원별 measure 의 aggregation' 형태라 이 구분이 곧 컬럼 설계가 된다.
  - 점수·평가는 observations 와 분리한다. 숫자(value), 범주(string_value), 불리언(boolean_value)을 별도 테이블 또는 타입 컬럼으로 나누면 평균·비율 집계가 단순해진다. 토론 3라운드의 판정과 점수가 여기에 해당한다.
  - 인덱스는 시간 범위 필터가 기본이므로 start_time 중심으로 잡고, 고카디널리티 user_id·session_id·trace_id 는 그룹화용이 아니라 필터용으로만 (예: btree 또는 (user_id, start_time)) 둔다. 시간 파티션을 얹으면 fromTimestamp/toTimestamp 질의와 보존 삭제에 맞는다. 이는 자료의 직접 서술이 아니라 질의 모델에서 이끈 추정이다.
  - is_root 불리언 컬럼(진입점 표시)을 두어 요청 수·진입점별 집계에서 부모 없는 행 판별을 피한다. 자주 쓰는 일별 집계는 머티리얼라이즈드 뷰로 만들고, 대시보드 질의는 행 수 상한을 두는 편이 안전하다. 두 항목도 추정이다.
- 스키마 요소: observations, scores-numeric, scores-categorical, scores-boolean, billable-units, providedModelName, totalCost, userId, traceId, sessionId, id, environment, isRootObservation, booleanValue, value, timeDimension, time_dimension, sum_totalCost, config.row_limit, orderBy, fromTimestamp, toTimestamp
- 주의점: 이 글은 Langfuse 의 조회 API 규격이라 저장 스키마, 인덱스, 파티션은 직접 나오지 않는다. 저장소가 ClickHouse 계열로 추정되며(근거 약함, 글에는 명시 없음) PostgreSQL 에 그대로 옮길 수 있는지는 확인하지 못했다.

## [A133] LangSmith: Feedback data format

- 출처: LangChain (LangSmith 공식 문서), 2026, https://docs.langchain.com/langsmith/feedback-data-format
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 피드백은 trace 또는 중간 run(span)에 붙는 평가 기준과 점수를 저장하는 단일 레코드 형식이다.
  - 생산 경로가 4가지다: 앱이 trace 와 함께 전송, 사용자의 화면 내 주석·annotation queue, 오프라인 평가의 자동 평가자, 온라인 평가자(LLM-as-judge). 모두 같은 형식에 담긴다.
  - 필드는 id, created_at, modified_at, session_id, run_id, start_time, key, score(number), value(string), comment, correction(object), feedback_source(type, metadata, user_id)다.
  - feedback_source.type 예시는 'api', 'app', 'evaluator'다. start_time 은 선택이지만 주면 LangSmith 가 피드백을 더 빨리 처리한다.
- 설계에 주는 것:
  - 사람 피드백과 자동 평가를 한 feedback 테이블에 넣고 source_type(api/app/evaluator) 컬럼으로 구분한다. 평가 방식별로 테이블을 나누지 않는다.
  - key(text, 평가 기준 이름), score(double precision 또는 numeric), value(text, 범주형 값)를 분리한다. 숫자 점수와 범주 값을 한 컬럼에 섞지 않는다.
  - comment(text, 점수 근거)와 correction(jsonb, 정정 내용)은 널 허용으로 둔다. source_metadata 는 jsonb 로 둔다.
  - run_id(대상 span)와 session_id(대화·실험)를 모두 가진 FK 성격 컬럼으로 두면 span 단위와 trace 단위 피드백을 같은 테이블에서 표현한다. 인덱스는 (run_id, key)와 (session_id) 쪽이 후보다.
  - 대상 run 의 start_time 을 피드백 행에 같이 저장하면 시간 파티션된 run 테이블과 조인할 때 파티션 가지치기에 쓸 수 있다. 자료는 start_time 이 처리 속도를 높인다는 점만 말하며, 파티션 용도는 우리의 추정이다.
- 스키마 요소: id, created_at, modified_at, session_id, run_id, start_time, key, score, value, comment, correction, feedback_source, feedback_source.type, feedback_source.metadata, feedback_source.user_id, tracer_session_id
- 주의점: 필드 정의와 JSON 예시만 있고 저장소 구현, 인덱스, 보존, 쓰기 방식은 나오지 않으며 수치도 없다. 한 run 에 같은 key 피드백이 여러 건 가능한지, 수정 이력이 어떻게 남는지도 설명하지 않는다.

## [A134] LangSmith: Create and manage datasets in the UI

- 출처: LangChain (LangSmith 공식 문서), 2026, https://docs.langchain.com/langsmith/manage-datasets-in-application
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 실행(run)과 스레드(thread)를 데이터셋 example 로 넣는 경로가 셋이다. 수동(Runs 표나 Threads 표에서 다중 선택 후 Add to Dataset), 자동 규칙(automation rules), 주석 대기열(annotation queue)이다. 스레드는 한 번에 최대 100개까지 추가한다.
  - 단위가 다르다. 실행을 추가하면 실행 하나가 example 하나가 되고, 스레드를 추가하면 대화 전체가 example 하나가 되며 참조 출력(reference output)은 없다. 스레드 규칙은 대화가 idle 상태가 되기를 기다린 뒤 추가한다.
  - 자동 규칙의 조건은 태그와 낮은 피드백 점수 같은 것이다. 나쁜 사용자 피드백이 붙은 trace 를 걸러 데이터셋에 넣는 방식을 팁으로 권한다. 규칙의 item type(Runs 또는 Threads)이 추가 단위를 정한다.
  - 데이터셋은 임의 JSON 객체를 저장하고 JSON schema 검증은 권장 사항이다. 추가 시점에 변환(예 convert to OpenAI messages)을 적용하고, example 에는 split(분할)과 metadata 가 붙으며 split, metadata 키값, 전문 검색으로 필터링한다. 주석 대기열에서 고친 run 의 metadata 는 데이터셋으로 복사되고, 합성 example 은 source metadata 에 synthetic 으로 표시된다.
- 설계에 주는 것:
  - 로그를 학습·평가용 데이터셋으로 넘길 때 단위를 둘로 나눌 수 있게 한다. 호출 단위(LLM 호출, RAG 검색)와 대화 단위(스레드 또는 토론 세션) 행을 모두 만들고, 호출 행에 thread_id(세션 id) 컬럼과 인덱스를 둔다. 스레드 단위 example 은 입력만 있고 참조 출력이 없다는 점을 따라, 데이터셋 테이블의 reference_output 은 NULL 허용으로 둔다.
  - 자동 선별의 조건이 되는 컬럼을 로그에 미리 둔다. tags(text[] 또는 jsonb)와 feedback score(숫자)를 호출 행 또는 별도 feedback 테이블에 저장하고, 태그에는 GIN, 점수에는 부분 인덱스를 건다. 이 자료는 태그와 낮은 피드백 점수를 규칙 조건으로 예시한다.
  - 대화가 끝난 시점을 판정하는 상태를 둔다. 스레드 규칙이 idle 을 기다리는 것처럼, 세션 테이블에 last_event_at 과 status 를 두고 일정 시간 무활동이면 닫힘으로 바꾼 뒤 데이터셋 후보로 올린다. idle 시간은 자료에 수치가 없어 우리가 정해야 한다.
  - 데이터셋 쪽은 로그와 분리한 테이블로 둔다. dataset, example(inputs jsonb, outputs jsonb, reference_outputs jsonb NULL, metadata jsonb, split, source_run_id 또는 source_thread_id)로 나누고, 원본 로그 행은 보존 기간에 따라 지워져도 example 은 복사본을 갖게 한다. 자료는 example 에 split 과 metadata 를 두고 split 과 metadata 로 필터링한다고만 말하므로, 원본 참조 방식은 우리 설계다.
  - 사람 검토 경로를 위해 큐 테이블을 둔다. annotation_queue_item(item_type run 또는 thread, item_id, status, reviewer, edited_payload jsonb)을 만들고, 검토자가 고친 값과 metadata 를 example 로 복사한다. 토론 3라운드 결과는 스레드 단위 item 으로 올릴 수 있다.
- 스키마 요소: Datasets, examples, inputs, outputs, reference outputs, Runs, Threads, split, metadata, automation rules, item type (Runs, Threads), annotation queue, default dataset, dataset schema (JSON schema), Transformations (convert to OpenAI messages), tags, feedback, source metadata (synthetic)
- 주의점: UI 사용 안내서라서 저장 테이블 정의, 컬럼 타입, 인덱스, 보존 기간 같은 내부 스키마는 나오지 않는다. 위 설계 시사점 중 컬럼명과 인덱스는 자료에 없는 우리 쪽 추론이다. LangSmith 의 trace 와 run 계층은 이 페이지 밖의 개념이라 이 자료로 확인하지 못했다.

## [A135] Braintrust: Capture user feedback

- 출처: Braintrust 공식 문서, 2026, https://docs.braintrust.dev/instrument/user-feedback
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 피드백은 네 종류다. scores(숫자, 좋아요 1/0 또는 0~1 관련도), expected(교정된 정답), comment(자유 텍스트), metadata(user_id 등 구조화 정보).
  - 응답을 만든 span 의 id 를 클라이언트에 돌려주고(requestId: span.id), 별도 피드백 엔드포인트가 그 id 로 logFeedback({id, scores, comment, metadata}) 를 호출해 붙인다.
  - 같은 span 에 여러 사용자가 피드백하면 덮어쓰지 않고 name 이 user_feedback 인 자식 span 을 만들어 각각 저장한다. 부모 span 의 점수는 자식 점수의 평균으로 자동 집계된다.
  - 자식 span 연결에는 span.inject() 가 만든 traceContext 를 클라이언트가 되돌려 보내고 서버는 parent 로 복원한다. 피드백은 대시보드에 실시간 반영되고 평가 데이터셋으로 만들 수 있다.
- 설계에 주는 것:
  - 피드백은 로그 본 테이블을 UPDATE 하지 말고 별도 feedback 테이블에 행으로 쌓는다. 컬럼은 id, log_id(FK), scores jsonb 또는 (name, value) 행, comment text, expected jsonb, metadata jsonb, user_id, created_at 정도다. 다중 피드백이 덮어써지지 않고 추가 전용이라 쓰기 경합도 줄어든다.
  - SSE 첫 이벤트나 마지막 done 이벤트에 로그 ID(request_id 또는 root span id)를 실어 클라이언트에 준다. 이 ID 는 요청 시작 시점에 서버가 생성(uuid 또는 uuidv7)해 로그 행의 PK 로 쓰면 스트림이 중간에 끊겨도 피드백을 붙일 수 있다.
  - 토론 3라운드·페르소나·LLM 호출·RAG 검색은 span 형태(id, parent_id, root_id, name)로 한 테이블에 두고, 피드백도 name 이 user_feedback 인 자식 행으로 넣을 수 있다. 부모 점수는 평균을 뷰나 집계 쿼리로 계산하면 된다. 이 방식은 문서 모델이고, 별도 feedback 테이블과 둘 중 하나를 고르면 된다.
  - (log_id) 인덱스와 (log_id, created_at) 를 둔다. 피드백 점수 이름(correctness 등)은 컬럼 고정보다 이름-값 구조로 두면 점수 종류를 추가할 때 마이그레이션이 필요 없다.
  - expected(교정값)를 따로 보관하면 피드백이 붙은 로그만 골라 평가 데이터셋으로 내보내는 쿼리가 쉬워진다. 개인정보 보존 기간은 본 로그와 다르게 잡을 수 있도록 테이블을 분리해 둔다.
- 스키마 요소: logFeedback, log_feedback, id, scores, comment, metadata, expected, requestId, request_id, span.id, span.inject(), traceContext, extractTraceContextFromHeaders, parent, user_feedback, user_id, timestamp, input, output
- 주의점: 공식 사용 문서라 SDK 호출 예시만 있고 저장소 스키마, 인덱스, 보존, 쓰기 성능 수치는 없다. Braintrust 는 자체 저장소를 쓰므로 PostgreSQL 테이블 구조는 위 내용을 바탕으로 우리가 추정해 정해야 한다.

## [C042] METR/hawk core/db/models.py (Inspect 평가 로그 PostgreSQL 창고 스키마)

- 출처: METR, 2026, https://github.com/METR/hawk
- 열람 수준: partial
- 근거 수준: production_case
- 핵심 내용:
  - 파일 형식 평가 로그를 eval, sample, score, message, event, scanner_result, sample_tag 테이블로 펼쳤다. 모든 FK 는 sample.pk 또는 eval.pk 로 ON DELETE CASCADE 이다.
  - event 는 이벤트 종류별 테이블을 나누지 않고 한 테이블에 event_type 판별 컬럼과 종류별 nullable 컬럼을 둔다. 코드 주석에 event 가 약 1억 6300만 행이라고 적혀 있다.
  - event 인덱스는 (sample_pk, created_at DESC, pk DESC) 부분 인덱스, (sample_pk, event_order) 유니크 부분 인덱스, search_tsv GIN 등이다. 주석은 sample_pk 를 앞에 둔 이유가 선택도가 아니라 삽입 지역성이라고 설명한다.
  - sample_tag 는 수정 대신 버전 행 추가 방식이다. (sample_pk, tag, version) 유니크, 현재 버전만 대상으로 하는 부분 유니크와 GIN(jsonb_path_ops) 인덱스, superseded_at, removed, author 컬럼을 둔다.
- 설계에 주는 것:
  - 로그 행의 부모(요청 또는 토론 세션 id)를 FK 로 두고 순서 컬럼 event_order 를 정수로 둔다. (부모 id, event_order) 유니크로 재적재 시 중복을 막는다.
  - 이벤트 종류가 많으면 테이블을 쪼개지 않고 event_type 한 테이블에 공통 컬럼(timestamp, span_id, completed, working_time)과 종류별 nullable 컬럼, 나머지는 JSONB 로 둔다. 빈 메타는 NOT NULL DEFAULT '{}' 대신 nullable 로 둬 기본값을 1억 행에 채우지 않는다.
  - 최신순 조회용으로 (created_at DESC, pk DESC) 키셋 페이지네이션 인덱스를 만든다. 부분 인덱스(WHERE 부모 IS NOT NULL, WHERE is_provisional)로 인덱스 크기를 줄인다.
  - 스트리밍 중 임시 행은 is_provisional 플래그로 두고, 같은 event_uuid 의 개정본은 부분 유니크 인덱스를 ON CONFLICT 기준으로 삼아 갱신한다. SSE 응답 중간 기록에 쓸 수 있다.
  - 긴 문자열(100자 초과)은 별도 attachment 테이블에 한 번만 저장하고 본문에는 참조를 둔다. 메시지·이벤트가 같은 프롬프트를 반복 저장하는 것을 막는다. 검색은 tsvector 컬럼 + GIN, 부분 문자열은 pg_trgm 을 쓴다.
- 스키마 요소:
  - hawk/hawk/core/db/models.py: class Event __tablename__='event' (sample_pk UUID FK sample.pk ON DELETE CASCADE nullable, scanner_result_pk UUID FK scanner_result.pk CASCADE nullable, event_order Integer NOT NULL, event_type Text NOT NULL, event_uuid Text, span_id Text, timestamp Timestamptz, working_start Float, pending Boolean, meta JSONB nullable, completed Timestamptz, working_time Float, span_event_id/span_parent_id/span_type/span_name Text, search_tsv TSVECTOR)
  - event 제약: CheckConstraint event__exactly_one_parent_ck (sample_pk 와 scanner_result_pk 중 정확히 하나), event_event_order_nonnegative (event_order >= 0)
  - event 인덱스: event__created_at_pk_idx (created_at DESC, pk DESC), event__sample_pk_created_at_pk_idx, event__sample_pk_event_order_uniq (unique, WHERE sample_pk IS NOT NULL), event__sample_pk_event_uuid_idx, event__sample_pk_event_uuid_provisional_uniq (unique, WHERE is_provisional), event__search_tsv_gin_idx (gin), event__event_type_idx, event__timestamp_idx
  - message (sample_pk FK CASCADE, message_order Integer, data JSONB NOT NULL, search_tsv TSVECTOR; UniqueConstraint message__sample_order_uniq (sample_pk, message_order); message__sample_pk_created_at_pk_idx)
  - message_pool, model_call_pool (sample_pk, scanner_result_pk, data JSONB NOT NULL; 부분 인덱스), sample_attachment (sample_pk, attachment_key; 100자 초과 문자열을 attachment:// 참조로 저장)
  - sample_tag (sample_pk, tag, version, attrs JSONB, body JSONB, removed Boolean, author Text, superseded_at Timestamptz; sample_tag__sample_tag_version_uniq, sample_tag__sample_tag_current_uniq, sample_tag__attrs_gin_idx jsonb_path_ops)
  - score (sample_pk FK, sample_uuid, value JSONB NOT NULL, model_usage JSONB, history JSONB, is_intermediate; score__created_at_pk_idx; 부분 인덱스 WHERE is_intermediate = false INCLUDE value_float)
  - sample (eval_pk FK CASCADE, uuid, input JSONB NOT NULL, output JSONB, model_usage JSONB, live_usage JSONB, buf_cursor JSONB; sample__eval_pk_completed_at_idx, trigram GIN 인덱스), eval (eval_set_id, task_name, model, status, started_at; eval__status_started_at_idx), ImportTimestampMixin, scanner_result, scan, scan_source_eval, sample_model, model_role
  - 파티션 선언은 읽은 범위에서 찾지 못함
- 주의점: models.py 3508줄 중 일부만 읽었고 alembic versions 디렉터리는 열지 않았다. 파티셔닝, 보존 정책, 쓰기 처리량 수치는 확인하지 못했다. 평가 실행을 사후에 일괄 적재하는 읽기 중심 창고라서, 우리처럼 요청마다 실시간으로 쓰는 운영 로그에는 인덱스 수를 그대로 옮기면 쓰기 비용이 크다.

## [C043] UKGovernmentBEIS/inspect_ai (log/_log.py, event/_base.py, _model.py, _score.py, _score_edit.py, scorer/_metric.py)

- 출처: UK AI Security Institute (BEIS) inspect_ai, 2026, https://github.com/UKGovernmentBEIS/inspect_ai
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - EvalLog 최상위 필드 순서가 파일 형식이며 version: int = 2 로 형식 버전을 둔다. 필드 순서를 바꾸면 version 을 올리고 읽기/쓰기 코드와 테스트를 고치라고 주석에 적혀 있다.
  - 모든 이벤트가 BaseEvent(uuid, span_id, timestamp, working_start, metadata, pending)를 공통으로 갖고, event 리터럴(model, score, score_edit)로 종류를 구분한다. working_start 는 샘플 내 작업 시간(대기 제외)이다.
  - 점수 정정은 덮어쓰지 않는다. ScoreEditEvent(score_name, edit)와 Score.history: list[ScoreEdit] 로 이전 상태를 남기고, ScoreEdit 의 각 필드는 'UNCHANGED' 센티널로 바꾸지 않음을 표시한다. metadata 는 병합이 아니라 교체다.
  - ModelEvent 는 model, role, origin, input, tools, tool_choice, config, output 을 담고 취소 원인을 error 문자열 센티널(Cancelled by operator/limit/system)로 기록한다. 스트리밍 진행(ModelEventProgress)은 PrivateAttr 로 로그에 저장하지 않는다. 구버전 로그의 null 점수는 읽을 때 NaN 으로 변환한다.
- 설계에 주는 것:
  - 스키마 버전 컬럼을 둔다. 실행 단위 행(runs)에 schema_version int 를 넣고, 고정 컬럼 밖 가변 내용은 jsonb payload 에 둬서 필드 추가는 버전 없이, 의미 변경만 버전을 올린다.
  - 이벤트 테이블 공통 컬럼을 BaseEvent 에서 따온다. event_id(uuid), span_id, parent 실행 id, ts timestamptz, working_ms(대기 제외 경과), event_type text, pending bool, metadata jsonb. 인덱스는 (run_id, ts)와 span_id 로 둔다.
  - 점수·판정 정정은 UPDATE 하지 않고 score_edits(score_id, edited_at, editor, 변경 필드별 nullable 컬럼 또는 jsonb)를 append-only 로 쌓는다. 'UNCHANGED' 센티널은 SQL 에서 NULL 과 '비어 있게 바꿈'을 구분하기 위한 장치로 옮긴다(예: 변경 필드 목록 text[]).
  - LLM 호출 행에 model, role, origin(agent/tool/scorer 등 호출 목적), error 를 분리 컬럼으로 두고, 취소는 상태 코드(operator/limit/system)로 정규화한다. 입력 메시지와 도구 목록 같은 큰 본문은 jsonb 또는 별도 테이블로 분리한다.
  - 스트리밍 중간 진행(청크 단위 토큰 수)은 DB 에 쓰지 않고 완료 시점 한 행만 쓴다. 진행 중 행이 필요하면 pending 플래그로 표시하고 완료 때 갱신한다.
- 스키마 요소:
  - src/inspect_ai/log/_log.py: EvalLog.version: int = Field(default=2)
  - EvalLog: status, eval(EvalSpec), plan, results, stats, error, invalidated, log_updates, config_updates, total_samples, tags, metadata, samples, reductions
  - EvalSpec.task_version: int | str; EvalSpec.revision: EvalRevision | None; EvalRevision(type 'git')
  - src/inspect_ai/event/_base.py BaseEvent: uuid, span_id, timestamp, working_start, metadata, pending
  - src/inspect_ai/event/_model.py ModelEvent: event='model', model, role, requested_model, origin, input, input_refs, tools, tool_choice, config, output, error
  - CANCEL_ERRORS: 'Cancelled by operator' / 'Cancelled by limit' / 'Cancelled by system'
  - src/inspect_ai/event/_score.py ScoreEvent: event='score', score, target, intermediate, scorer, scorer_args, model_usage, role_usage
  - src/inspect_ai/event/_score_edit.py ScoreEditEvent: event='score_edit', score_name, edit
  - src/inspect_ai/scorer/_metric.py ScoreEdit: value, answer, explanation, reason, metadata (기본값 'UNCHANGED'); Score.history: list[ScoreEdit]
  - log/_log.py 클래스: EvalSample, EvalSampleSummary, EvalSampleScore, EvalSampleReductions, EvalResults, EvalScore, EvalStats, EvalShards
- 주의점: 파일(JSON/.eval 압축) 기반 로그 형식이라 SQL 테이블·인덱스·파티션 정의는 없고, 컬럼 수준 설계는 필드 이름에서 유추한 것이다. 평가 실행 1회 단위 모델이라 요청 단위로 계속 쌓이는 서버 로그와 쓰기 패턴이 다르다.

## [C044] METR/vivaria server/src/migrations/schema.sql (에이전트 실행 기록 PostgreSQL 스키마)

- 출처: METR, 2025, https://github.com/METR/vivaria
- 열람 수준: partial
- 근거 수준: production_case
- 핵심 내용:
  - 실행 한 건은 runs_t 한 행이고, 그 안의 이벤트는 trace_entries_t 에 쌓인다. 주석은 '에이전트가 pyhooks 로 남긴 로그, 생성 요청과 응답, 답안 제출 등'이라고 적고 있다. 기본키는 (runId, index)이고 index 는 무작위 ID 이다.
  - 이벤트 본문은 content jsonb NOT NULL 한 칸에 두고, 자주 쓰는 값만 GENERATED ALWAYS ... STORED 컬럼으로 뽑는다. type, generationModel, ratingModel, n_prompt_tokens_spent, n_completion_tokens_spent, generation_time, generation_cost 가 그렇다.
  - 큰 상태 스냅샷은 agent_state_t 로 분리했다. 주석 이유는 '내용이 크고 자주 조회하지 않아서'이다. 사람이 붙인 메모(entry_comments_t, entry_tags_t, rating_labels_t)와 점수(manual_scores_t, intermediate_scores_t)도 별도 테이블이며, 모두 (runId, index) 외래 키로 이벤트에 붙는다.
  - 인덱스는 (runId, agentBranchNumber), (runId, calledAt), type 의 btree, content 의 GIN(jsonb_path_ops)이다. 집계는 runs_v 뷰와 runs_mv 구체화 뷰(run_id 유니크, started_at, (task_id, started_at) 인덱스)가 맡는다. 파티션은 없다. 시각은 bigint 밀리초 에포크이다.
- 설계에 주는 것:
  - 이벤트 테이블은 하나로 두고 content jsonb 에 종류별 본문을 넣되, type 과 모델명, 토큰 수, 소요 시간, 비용은 STORED 생성 컬럼으로 뽑아 인덱스를 건다. 우리 쪽은 llm_call, rag_search, debate_round 같은 type 값을 쓰면 된다.
  - 실행 단위(runs_t)와 이벤트(trace_entries_t)를 나눈다. 우리는 요청 하나를 run 으로 보고, 토론 3라운드의 페르소나 발언을 한 run 아래 이벤트로 쌓는 식이다. 페르소나나 라운드는 vivaria 의 agentBranchNumber 와 비슷한 컬럼으로 구분할 수 있다.
  - SSE 로 흘린 토큰 조각은 행으로 쌓지 말고 완료 시점의 finalResult 한 건만 저장하는 쪽이 vivaria 방식과 맞다. 이것은 자료에서 조각 저장 사례를 보지 못해 내가 내린 추정이다.
  - 프롬프트 전문이나 상태 스냅샷처럼 큰 jsonb 는 agent_state_t 처럼 별도 테이블에 (runId, index) 외래 키로 둔다. 목록 조회가 큰 값을 끌고 오지 않게 하려는 목적이다.
  - 사람이 붙이는 평가와 메모는 이벤트 행을 고치지 않고 별도 테이블에 추가만 한다. rating_labels_t 는 다시 평가하면 새 행을 넣고 최신 행만 읽으며, entry_tags_t 와 manual_scores_t 는 deletedAt 으로 논리 삭제한다. 통계 화면은 구체화 뷰로 만들고 REFRESH 로 갱신한다.
- 스키마 요소:
  - server/src/migrations/schema.sql: runs_t (id integer PK identity, taskId text NOT NULL, createdAt bigint 기본값 EXTRACT(EPOCH FROM CURRENT_TIMESTAMP)*1000, metadata jsonb, userId text, batchName FK run_batches_t(name), taskEnvironmentId FK task_environments_t(id))
  - trace_entries_t (runId bigint NOT NULL FK runs_t(id), index bigint NOT NULL '무작위 ID', calledAt bigint NOT NULL '에이전트 시계', content jsonb NOT NULL, modifiedAt bigint '서버 시계', agentBranchNumber integer DEFAULT 0, usageTokens bigint, usageActions bigint, usageTotalSeconds bigint, usageCost numeric, PRIMARY KEY (runId, index))
  - trace_entries_t 생성 컬럼: type text GENERATED ALWAYS AS (content ->> 'type') STORED, ratingModel, generationModel, n_prompt_tokens_spent integer, n_completion_tokens_spent integer, n_cache_read_prompt_tokens_spent integer, generation_time numeric (finalResult.duration_ms), generation_cost numeric (finalResult.cost)
  - agent_state_t (id SERIAL PK, runId bigint, index bigint, state jsonb NOT NULL, FK (runId,index) -> trace_entries_t)
  - entry_comments_t (id, runId, index, content text, optionIndex bigint, createdAt, modifiedAt, userId text NOT NULL)
  - entry_tags_t (id, runId, index, body text, createdAt, userId, optionIndex bigint nullable, deletedAt bigint)
  - rating_labels_t (id, runId, index, provenance text NOT NULL, label integer, optionIndex integer, userId, createdAt)
  - manual_scores_t (runId, agentBranchNumber, createdAt, score double precision, secondsToScore, notes, userId FK users_t, deletedAt)
  - intermediate_scores_t (runId, agentBranchNumber, scoredAt bigint, createdAt, score double precision, message jsonb, details jsonb, FK agent_branches_t)
  - trace_entry_summaries_t (runId, index, summary text, PK (runId,index)), 그 밖에 agent_branches_t, run_pauses_t, report_runs_t
  - 인덱스: idx_trace_entries_t_runid_branchnumber (runId, agentBranchNumber), idx_trace_entries_t_runid_calledat (runId, calledAt), trace_entries_t_content_idx GIN (content jsonb_path_ops), trace_entries_t_type_idx btree (type), agent_state_t_runid_index (runId, index), idx_manual_scores_t_runid_branchnumber, idx_intermediate_scores_t_runid_branchnumber, unq_sample_run_uuid UNIQUE ON runs_t ((metadata->>'sampleRunUuid'))
  - 뷰: score_log_v, runs_v, options_v (trace_entries_t 에서 jsonb_array_elements ... WITH ORDINALITY 로 options 를 행으로 펼침), rated_options_v (options_v JOIN rating_labels_t), 구체화 뷰 runs_mv (idx_runs_mv_run_id UNIQUE, idx_runs_mv_started_at, idx_runs_mv_taskid_startedat)
- 주의점: 이 스키마는 연구용 에이전트 평가 도구라 쓰기가 많은 서비스 운영 로그의 보존·파티션·대용량 부하를 다루지 않는다. 파티션과 보존 정책은 없고, 시각이 bigint 밀리초라서 timestamptz 를 쓰는 우리에게 그대로 맞지 않는다. 마이그레이션 100개와 뷰 본문(runs_v, score_log_v)은 읽지 않았고, 저장소는 보관 상태이다.

## [C045] TransluceAI/docent (docent_core/docent/db/schemas/tables.py, rubric.py)

- 출처: Transluce AI, 2025, https://github.com/TransluceAI/docent
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 실행 기록은 agent_runs(1건 = 1회 실행) 아래에 transcripts(메시지 전체를 LargeBinary 로 저장)와 transcript_groups(parent_transcript_group_id 자기참조 트리)를 두는 3단 구조다. 두 하위 테이블 모두 agent_run_id FK 에 ondelete=CASCADE 가 있다.
  - 가변 메타데이터는 JSONB 로 두고 agent_runs.metadata_json 에만 GIN 인덱스(idx_agent_runs_metadata_json_gin)를 건다. 소스 주석은 'A scan is fine for ~1e4 transcripts; if larger we might want to index'라고 적어, 약 1만 건까지는 스캔으로 충분하다고 본다.
  - 평가 기준은 rubrics 에 (id, version) 복합 PK 로 버전을 쌓고, 판정 결과(judge_results)가 (rubric_id, rubric_version) 복합 FK 로 그 버전을 가리킨다. 사람 정답 라벨은 judge_run_labels 에 따로 두어 agent_run_id 에 붙는다. 평가 기준이 바뀌어도 과거 판정이 어느 기준으로 나왔는지 남는다.
  - 외부에서 들어오는 텔레메트리는 telemetry_logs(type, version, json_data JSONB 원본 보관), telemetry_accumulation(key, data_type, data JSONB 임시 누적), telemetry_agent_run_status(status, current_version, processed_version 으로 dirty-bit 스케줄러)로 나눠 비동기 처리한다. 파티션과 보존기간 정책은 이 두 파일에서 찾지 못했다.
- 설계에 주는 것:
  - 토론 1회를 agent_runs 같은 최상위 행으로 두고, 라운드와 페르소나는 transcript_groups 식의 자기참조 트리(parent_id)로 표현한다. 발언 목록은 transcripts 처럼 한 행에 묶어 저장하면 조회가 단순하다. 다만 이 방식은 발언 단위 검색이 어렵다.
  - 평가 기준(판정 프롬프트, 모델)은 별도 테이블에 (id, version) 복합 PK 로 버전을 쌓고, 판정 결과는 (rubric_id, rubric_version) 복합 FK 로 연결한다. 프롬프트나 페르소나 정의를 바꿔도 과거 결과를 재현할 수 있다.
  - 사람이 매긴 정답은 자동 판정 결과와 분리해 judge_run_labels 같은 별도 테이블에 둔다. 자동 판정과 사람 판정을 같은 agent_run_id 로 비교할 수 있다.
  - 가변 필드는 JSONB 로 받고 검색에 쓰는 컬럼 하나에만 GIN 인덱스를 건다. 규모가 작을 때는 모든 키에 인덱스를 걸지 않는 편이 쓰기 비용 면에서 낫다.
  - 수집 원본(telemetry_logs 식 type + version + json_data)과 가공 상태(status + current_version/processed_version)를 분리하면 SSE 응답 경로에서는 insert 만 하고, 후처리는 워커가 맡을 수 있다. 가공 상태 테이블의 agent_run_id 는 적재 중인 실행을 추적하려고 일부러 FK 를 걸지 않았다.
- 스키마 요소:
  - docent_core/docent/db/schemas/tables.py: agent_runs(id String(36) PK, collection_id FK collections.id index, name Text, description Text, metadata_json JSONB NOT NULL, created_at DateTime, text_for_search Text NOT NULL; Index idx_agent_runs_metadata_json_gin USING gin(metadata_json))
  - tables.py: transcripts(id PK, collection_id FK index, agent_run_id FK agent_runs.id ondelete=CASCADE index, dict_key Text, transcript_group_id FK transcript_groups.id index, messages LargeBinary NOT NULL, metadata_json LargeBinary NOT NULL, created_at DateTime)
  - tables.py: transcript_groups(id PK, collection_id, agent_run_id FK CASCADE, parent_transcript_group_id FK transcript_groups.id index, metadata_json JSONB NOT NULL, created_at)
  - tables.py: telemetry_logs(id PK, user_id FK, collection_id FK, type Text, version Text, json_data JSONB NOT NULL, created_at DateTime)
  - tables.py: telemetry_accumulation(id PK, key String(255) index, data_type Text index, data JSONB NOT NULL, created_at index, user_id FK; Index idx_telemetry_accumulation_key_type on (key, data_type))
  - tables.py: telemetry_agent_run_status(id PK, collection_id FK, agent_run_id String(36) index 일부러 FK 없음, status String(20) default needs_processing, current_version Integer, processed_version Integer, metadata_json JSONB, created_at, updated_at; UniqueConstraint uq_telemetry_agent_run_status_agent_run_id)
  - tables.py: analytics_events(id PK, collection_id FK nullable, user_id FK nullable, endpoint Enum(EndpointType) index, called_at DateTime index)
  - tables.py: transcript_embeddings(id, collection_id, agent_run_id FK), jobs(id, type Text, created_at, job_json JSONB, status JobStatus)
  - docent_core/docent/db/schemas/rubric.py: rubrics(id String(36), version Integer default 1, PrimaryKeyConstraint(id, version), collection_id FK, rubric_text Text, judge_model JSONB, output_schema JSONB, high_level_description Text, inclusion_rules JSONB, exclusion_rules JSONB, created_at)
  - rubric.py: judge_results(id PK, agent_run_id FK agent_runs.id index, rubric_id index, rubric_version Integer index, value Text deprecated, output JSONB NOT NULL, result_type Enum(ResultType); ForeignKeyConstraint([rubric_id, rubric_version] -> rubrics.id, rubrics.version))
  - rubric.py: judge_run_labels(id PK, agent_run_id FK agent_runs.id ondelete=CASCADE, rubric_id String(36) index, label JSONB NOT NULL)
  - rubric.py: rubric_centroids(id, collection_id, rubric_id, rubric_version, centroid Text, result_type), judge_result_centroids(id, judge_result_id FK judge_results.id CASCADE, centroid_id FK, decision Boolean, reason Text, result_type; UniqueConstraint uq_judge_result_centroid(judge_result_id, centroid_id))
- 주의점: Docent 는 에이전트 실행 기록을 사후 분석하는 도구라 쓰기 부하가 낮은 편이다. 소스 주석의 1만 건 규모 가정이 우리 시스템에는 맞지 않을 수 있다. 파티셔닝, 보존기간, 쓰기 처리량은 이 두 파일에 없다. alembic/versions/ 는 읽지 않았다. 타임스탬프가 timezone 없는 DateTime(UTC 를 naive 로 저장)이라 그대로 따라 하지 않는 편이 낫다. 메시지를 LargeBinary 한 덩어리로 저장해 발언 단위 SQL 조회는 어렵다.

## [C046] argilla-io/argilla (argilla-server 데이터베이스 모델과 alembic 마이그레이션)

- 출처: Argilla (argilla-io), 2023-2024 (develop 브랜치 기준), https://github.com/argilla-io/argilla
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - models/database.py(632줄)를 전부 읽었고 alembic/versions 파일 24개 목록을 확인했다. 마이그레이션은 score 컬럼 변경, last_activity_at 추가 두 건을 열어 봤다. 나머지 22개 본문은 읽지 않았다.
  - 피드백은 records 1행에 responses(사람 응답)와 suggestions(모델 제안)를 별도 테이블로 붙인다. 둘 다 record_id 외래 키를 갖고 ondelete CASCADE 이다.
  - suggestions 는 value(JSON), score(JSON, float 또는 float 배열), agent(문자열), type(enum), question_id(FK)를 갖는다. (record_id, question_id) 유니크라 질문당 제안은 1건이고 upsert 로 덮어쓴다. 이력은 남지 않는다.
  - responses 는 values(JSON), status(enum), user_id 를 갖고 (record_id, user_id) 유니크라 사람당 응답 1건이다. 파티션, 보존 기간, append-only 이벤트 테이블은 없다. 감사 로그가 아니라 현재 상태 저장소다.
- 설계에 주는 것:
  - 토론 라운드처럼 같은 대상에 대한 판단은 부모 행(예: 검토 실행) 1개에 자식 테이블(페르소나별 의견)을 record_id/run_id FK 와 ON DELETE CASCADE 로 붙이는 구조를 쓴다. 단, Argilla 의 (record_id, question_id) 유니크는 덮어쓰기 구조다. 우리는 라운드별 이력이 필요하므로 round 컬럼을 유니크 키에 넣거나 유니크를 두지 않고 append-only 로 한다.
  - 모델 출력에 점수를 붙일 때 score 를 JSON 으로 둔다. 스칼라와 배열이 모두 들어간다. 다만 Argilla 는 처음 float 로 만들었다가 2024-04 마이그레이션(ca7293c38970)에서 JSON 으로 바꿨다. 처음부터 JSONB 로 두거나 float 컬럼과 분리하는 편이 낫다.
  - 누가 만들었는지는 agent(문자열)와 type(enum) 컬럼으로 구분한다. 우리는 페르소나 이름, 모델명, 단계(RAG 검색, 적재, 토론)를 이런 식의 작은 컬럼으로 두면 인덱스를 걸어 필터하기 쉽다. status 와 type 에는 index=True 를 건다.
  - 가변 내용(fields, metadata, values, settings)은 JSON 컬럼에 넣고 자주 거르는 값(status, external_id, dataset_id, record_id)은 별도 컬럼에 인덱스를 건다. PostgreSQL 에서는 JSON 대신 JSONB 를 쓴다. Argilla 는 SQLite 호환 때문에 JSON 이라 GIN 인덱스를 쓰지 않는다.
  - 모든 테이블에 id(UUID, 기본 uuid4), inserted_at, updated_at 공통 컬럼을 둔다. 로그는 updated_at 이 필요 없으므로 append-only 테이블은 inserted_at(timestamptz) 만 두고 시간 기준 파티션과 보존 삭제는 별도로 설계한다. Argilla 는 이 부분을 제공하지 않는다.
- 스키마 요소:
  - argilla-server/src/argilla_server/models/database.py: responses(values JSON, status response_status_enum index, record_id FK records.id CASCADE index, user_id FK users.id CASCADE index, UNIQUE response_record_id_user_id_uq(record_id,user_id))
  - database.py: suggestions(value JSON, score JSON nullable, agent str nullable, type suggestion_type_enum nullable index, record_id FK records.id CASCADE index, question_id FK questions.id CASCADE index, UNIQUE suggestion_record_id_question_id_uq(record_id,question_id))
  - database.py: records(fields JSON, metadata JSON nullable, status record_status_enum default pending index, external_id str index, dataset_id FK datasets.id CASCADE index, UNIQUE record_external_id_dataset_id_uq(external_id,dataset_id))
  - database.py: questions(name index, title Text, description Text nullable, required bool, settings JSON, dataset_id FK CASCADE index, UNIQUE question_name_dataset_id_uq(name,dataset_id))
  - database.py: vectors(value JSON, record_id FK, vector_settings_id FK, UNIQUE(record_id,vector_settings_id)), vectors_settings(name, title, dimensions int, dataset_id FK), fields, metadata_properties, datasets, datasets_users, workspaces, workspaces_users, users
  - database.py: webhooks(url Text, secret Text, events JSON, enabled bool server_default true, description Text nullable)
  - models/base.py DatabaseModel: id UUID primary_key default uuid4; models/mixins.py TimestampMixin: inserted_at default utcnow, updated_at onupdate utcnow
  - alembic/versions/ca7293c38970_change_suggestions_score_column_to_json.py (2024-04-08, alter score to JSON using to_json(score))
  - alembic/versions/84f6b9ff6076_add_last_activity_at_to_datasets_table.py (2023-10-19, add nullable column, backfill from updated_at, then set NOT NULL)
  - alembic/versions 파일명 24개: create_responses_table, create_suggestions_table, update_responses_user_id_foreign_key, add_status_column_to_records_table, update_enum_columns, fix_suggestions_type_enum_values 등
- 주의점: Argilla 는 사람 라벨링 도구의 현재 상태 저장소라서 append-only 로그, 파티션, 보존 정책, 트레이스 구조는 없다. 사람 응답과 모델 제안을 분리하는 모양과 마이그레이션 사례만 참고할 수 있다. JSON 컬럼은 SQLite 호환 때문이며 우리는 JSONB 를 쓸 수 있다.
