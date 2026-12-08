# LLM·에이전트 관측 데이터 모델: 조사 기록

논문 6건 · 글 17건 · 코드 저장소 6건 (합계 29건)

## [P001] AgentOps: Enabling Observability of LLM Agents

- 출처: Liu, Lu, Zhu, Xu, Whittle 등 (CSIRO Data61 계열 저자로 추정, 본문 저자란은 확인하지 못했다), 2024, https://arxiv.org/abs/2411.05285
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - GitHub 검색 760여 건과 Google 검색에서 17개 관측 도구(Langfuse, LangSmith, Arize, Datadog, Helicone 등)를 골라 매핑 연구를 했다. 17개 전부 tracing 을 지원하고 모니터링도 전부 지원한다.
  - trace 는 span 의 트리다. 루트 span 하나가 요청 하나에 해당한다. span 공통 메타는 Name, Start Timestamp, Duration, Attributes(입출력, 에러 type/message/traceback, metrics), Events, Parent ID, Links 이다.
  - span 종류를 Agent, Reasoning, Planning, Workflow, Task, Tool, Evaluation, Guardrail, LLM 9가지로 나눈다. 각 종류마다 고유 메타가 따로 있다. LLM span 은 LLM Name, LLM Version, LLM Parameters(temperature, max_tokens)를 가진다.
  - 엔티티 관계 모델: goal 하나에 지식베이스 0개 이상, reasoning 이 plan 을 만들고, plan 은 workflow 하나로 실현되며, workflow 는 task 여러 개와 task 별 tool 로 이뤄진다. guardrail 은 모든 span 을 감시한다. 실측 수치나 실험은 없고 도구 문서를 분류한 분류표다.
- 설계에 주는 것:
  - 공통 span 컬럼을 한 테이블에 둔다: trace_id, span_id, parent_id(자기참조), name, kind, started_at(timestamptz), duration_ms, status, error_type, error_message, traceback, input/output(jsonb), metrics(jsonb), links(jsonb). 루트 span 이 요청 하나이므로 trace_id 로 조회하는 인덱스가 기본이다.
  - span kind 는 우리 시스템에 맞춰 줄여 쓴다. 토론 3라운드는 agent(페르소나)와 task(라운드) span, RAG 검색은 retrieval(논문의 knowledge/tool), 모델 호출은 llm, 안전 검사는 guardrail 로 매핑할 수 있다. kind 별 고유 메타는 jsonb 한 컬럼에 둔다. kind 마다 테이블을 나누면 트리 조회가 어려워진다.
  - llm span 에는 model_name, model_version, params(temperature, max_tokens 등 jsonb), input_tokens, output_tokens 를 별도 컬럼으로 뽑는다. 비용 집계는 이 컬럼을 합산하는 쿼리이기 때문이다. 논문은 metrics 에 input_tokens/output_tokens 를 넣는 수준이다.
  - agent span 에는 role 과 persona, task span 에는 status(pending/in progress/completed)와 task 간 dependencies, guardrail span 에는 action(block/validation/filter)과 target 을 컬럼이나 jsonb 키로 둔다. 페르소나별 토론 추적과 감사에 쓸 수 있다.
  - feedback 과 evaluation 은 span 에 붙는 별도 테이블(span_id FK, score, 명시/암시 구분)로 분리하는 것이 논문 3.2.4 의 구분과 맞다. 단, 파티션, 보존 기간, 쓰기 방식, SSE 스트리밍 처리는 이 논문에 없어서 다른 자료가 필요하다.
- 스키마 요소: Name, Start Timestamp, Duration, Attributes, Inputs and Outputs, Error Type/Message/Traceback, Metrics, input_tokens, output_tokens, Events, Parent ID, Links, Agent Role, Agent Persona, Context, Retrieved Knowledge, Inference Rules and Boundary, Outcome, Goal, Constraints, Historical Plans, Tasks, Task Dependencies, Operational Context, Past Execution History, Task Description, Task Status, Tool Name, Tool Version, Configuration Settings, Test Cases, Testing Metrics, Testing Results, Guardrail Actions, Guardrail Targets, LLM Name, LLM Version, LLM Parameters, temperature, max_tokens
- 주의점: 실험이나 운영 수치가 없는 분류 논문이고, 저장 방식(DB 스키마, 인덱스, 파티션, 보존)은 다루지 않아 span 종류와 필드 목록의 체크리스트로만 쓸 수 있다. 논문이 직접 한계로 밝히듯 실제 사례 검증이 아직 없고, 9가지 span 을 모두 쓰면 우리 규모에는 과하다.

## [P002] AgentTrace: A Structured Logging Framework for Agent System Observability

- 출처: Adam AlSayyad, Kelvin Yuxiang Huang, Richik Pal (UC Berkeley), 2026, https://arxiv.org/abs/2602.10133
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - 모든 로그 이벤트는 공통 봉투를 가진다: UUID, surface 종류(cognitive/operational/contextual), trace_id, span_id, UTC 타임스탬프, 표면별 구조의 event body. 구현 절에서는 agent name, level 도 봉투에 들어간다.
  - 세 표면의 본문: Operational 은 method, status(start/complete/error), duration, result summary, 선택적으로 token·latency. Cognitive 는 thought, plan, reflection 발췌와 model, token counts. Contextual 은 operation type, source, query/response summary, provenance.
  - 호출 하나당 start 와 complete(또는 error) 두 이벤트를 남기고, 각 이벤트는 공유 trace_id 아래 새 span_id 를 받는다. 인지 스팬은 운영 스팬 안에 중첩된다. 로그는 append-only 이고 기록 시점에 스키마를 검증한다.
  - 저장은 이중 경로다. JSONL(오프라인 점검·재생)과 OpenTelemetry 스팬(Jaeger/Tempo). 내보내기는 배치 비동기이고 실패해도 실행을 막지 않으며 로컬 JSONL 로 폴백한다. 실측 수치와 실험은 없다.
- 설계에 주는 것:
  - 공통 컬럼과 종류별 JSONB 본문을 나눈다. 공통: event_id uuid PK, surface(text 또는 enum), trace_id, span_id, parent_span_id(논문엔 없고 중첩 표현에 필요해 추가), ts timestamptz(UTC), agent_name, level. 본문은 body jsonb 한 칸.
  - 표는 단일 events 테이블(surface 구분)로 시작하되 파티션 키는 ts 로 둔다. 논문은 저장소 사양을 정하지 않았으므로 파티션 단위와 보존 기간은 우리가 정해야 한다.
  - 인덱스는 (trace_id, ts)와 (span_id)를 기본으로 둔다. 한 요청의 start/complete/error 와 중첩 인지 스팬을 trace 단위로 묶어 읽는 접근이 논문의 핵심 질의다. surface 별 body 키 검색이 잦으면 GIN 을 나중에 추가한다.
  - 호출 하나를 start 와 complete 두 행으로 남기는 방식은 행이 2배가 된다. 우리는 완료 시 한 행(duration, status 포함)을 쓰고 실패만 error 로 남기는 쪽을 검토할 수 있다. 토론 3라운드의 페르소나 호출은 인지 스팬이 운영 스팬 아래 중첩되는 구조로 대응된다.
  - 쓰기는 append-only 에 배치 비동기로 하고, 쓰기 실패가 요청 처리를 막지 않게 한다(논문의 graceful degradation). 기록 시점에 Pydantic 등으로 스키마를 검증해 body 형태를 고정한다.
- 스키마 요소: UUID identifier, surface (operational | cognitive | contextual), trace_id, span_id, UTC timestamp, event body, agent name, level, status (start | complete | error), dur, args summary, result summary, err, thought, plan, reflection, model, token counts, operation type, source, query/response summary, provenance, init(...), instrument_agent(obj, name, methods=None), ALogger
- 주의점: 짧은 시스템 설계 논문이라 실험과 성능 수치가 없고, 저장 형식은 JSONL 과 OTel 스팬이어서 PostgreSQL 컬럼 타입·인덱스·파티션·보존은 다루지 않는다. 필드 이름도 산문 설명이 대부분이고 정식 스키마 정의는 없다. 컨텍스트 이벤트는 OTel 에만 저장하고 파일에는 선택적으로만 남기므로 우리처럼 DB 에 전부 남기는 설계와 다르다.

## [P003] AgentDebugX: An Open-Source Toolkit for Failure Observability, Attribution, and Recovery in LLM Agents

- 출처: Kunlun Zhu, Xuyan Ye 외 (UIUC, Stanford, Toronto, Google), Heng Ji, 2026, https://arxiv.org/abs/2607.18754
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 에이전트 실행을 AgentTrajectory(AgentEvent 의 순서열)로 저장한다. 이벤트 하나는 type, agent, module, step index, parent, timestamp, inputs/outputs, error, duration, metadata, artifacts 를 가진다.
  - 같은 이벤트가 OpenTelemetry GenAI 스팬(invoke_agent, chat, execute_tool, handoff)으로 옮겨진다. 다만 논문은 이 형식을 벤더 스팬 형식이 아닌 이식 가능한 자체 형식이라고 밝힌다.
  - 진단 결과는 원본 기록에 덮어쓰지 않고 별도 층으로 얹는다. 같은 실행을 여러 방법으로 다시 분석하고 버전 간 비교할 수 있다. 저장은 append-only JSONL 또는 SQLite 이다.
  - 실측은 로그 설계가 아니라 진단 성능이다. Who&When(n=184)에서 엄격한 agent+step 정확도 28.8%(단일 패스 최고 21.7%), GAIA 실패 73건 중 13건 복구(기존 방식 4~6건)이다.
- 설계에 주는 것:
  - 이벤트 테이블 하나에 agent_name, module, step_index, parent_event_id, event_type, started_at, duration_ms, error 컬럼을 두고, 입출력은 inputs/outputs jsonb, 나머지는 metadata jsonb 로 둔다. 게이트웨이와 에이전트 서버가 같은 구조를 쓴다.
  - event_type 을 LLM 호출, 도구 호출, 메모리/RAG 연산, handoff(페르소나 간 전달)로 구분하고, OTel GenAI 대응(invoke_agent, chat, execute_tool, handoff)이 가능하도록 type 값을 맞춰 둔다. 3라운드 토론은 trace_id 아래 round 정보를 metadata 나 별도 컬럼에 담고 parent_event_id 로 엮는다.
  - 진단·평가 결과는 이벤트 테이블과 분리한 별도 테이블(findings: trace_id, step_index, failure_mode, evidence, confidence, suggestion)로 두고 원본 이벤트는 수정하지 않는다. 이벤트는 append-only 로 쓴다.
  - 이미지·파일 같은 큰 산출물은 artifacts 로 분리해 이벤트에는 참조만 두는 구조를 참고한다. 외부 공유용 내보내기에서는 inputs(프롬프트, 도구 인자)를 통째로 제거하고 나머지 문자열에 PII·키 패턴을 가린다. 이 기능은 보존 정책 설계에 참고가 된다.
  - 트레이스 하나를 trace_id 로 묶고 step_index 로 순서를 보장하면 실패 지점에서 다시 실행하는 재현이 가능하다. 원본과 재실행 분기를 모두 남기려면 trace 에 parent_trace_id 같은 분기 관계가 필요하다. 이 컬럼은 논문에 없고 조사자의 추정이다.
- 스키마 요소: AgentTrajectory, AgentEvent, type, agent, module, step index, parent, timestamp, inputs/outputs, error, duration, metadata, artifacts, agent_name, step_index, trace_id, span_id, FailureFinding, DiagnosticReport, failure_mode, root_cause_agent, root_cause_step_index, findings, evidence, confidence, suggestion, summary, invoke_agent, chat, execute_tool, handoff, EventType.PLAN, EventType.TOOL_RESULT
- 주의점: 논문은 DDL, 인덱스, 파티션, 보존 기간, 쓰기 처리량을 다루지 않고 필드 목록과 JSONL/SQLite 저장만 언급한다. 디버깅용 로컬 도구라 PostgreSQL 운영 규모나 SSE 스트리밍 청크 로그는 직접 근거가 없다. 필드 대응도 이름 나열 수준이어서 OTel 속성 단위의 세부 대응표는 얻지 못했다.

## [P004] Tracing the Messy Middle: A Runtime Transaction Schema for AI Coding Agents

- 출처: Yuelin Hou, Haorui Li, Lu Chen, Zhen Chen (QingCheng.AI), 2026, https://arxiv.org/abs/2611.23234
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - OTel GenAI 스팬과 Langfuse 트레이스에는 도구 간 session_id, task_id, task_type, stage, 결과 연결(outcome)이 기본으로 없다. 저자들은 요청 단위가 아니라 task 단위 기록이 필요하다고 주장한다.
  - 스키마는 5층이다. Identity&Session, Task Context, Routing, Execution, Outcome Link. 게이트웨이 로그는 라우팅 사실(policy, resolved_model, fallback_chain, cost)을, 트랜스크립트는 세션 맥락을 준다. 둘을 합쳐야 분석이 된다.
  - 93일 배포 실측: 세션 51개, 요청 6,775건, 비용 $552. 게이트웨이에는 91건만 잡혀 98.7%가 보이지 않았다. 60건 통제 추적에서 게이트웨이는 MiniMax-M2.7, 트랜스크립트는 claude-sonnet-4-6 으로 서로 달랐다. 세션 턴 수는 1~526(평균 107, 71%가 15턴 초과).
  - 토큰 수만으로는 성공한 리팩터링, 재시도 루프, 정책 차단을 구분하지 못한다. 요청당 단가가 60% 내려도 재시도 때문에 총비용이 오를 수 있고, 이를 보려면 outcome_link 가 있어야 task 당 비용을 계산할 수 있다.
- 설계에 주는 것:
  - 작업 단위 테이블을 따로 둔다. task(task_id, task_type, project, outcome_type, outcome_link)를 두고 요청 로그가 FK 로 참조한다. 우리 시스템에서는 '한 번의 검토 절차(3라운드 토론)'나 '문서 적재 1건'이 task 에 해당한다. 이것이 없으면 task 당 비용과 완료율을 못 구한다.
  - 요청 로그에 session_id(text), task_id, request_ts(timestamptz), in/out_tokens(int), status(enum), retry_index(int), stage/action_type(enum, 예: 라운드 번호, 페르소나, retrieve/generate), cost_usd(numeric) 컬럼을 둔다. 인덱스는 (task_id), (session_id, request_ts)와 시계열 파티션 키 request_ts 를 기본으로 잡는다.
  - 라우팅 컬럼은 requested_model 과 resolved_model 을 둘 다 저장하고, fallback_chain 은 text[] 또는 jsonb 로, policy_id 는 text 로 둔다. 요청한 모델과 실제 응답 모델이 달라질 수 있다는 것이 실측으로 확인됐다. 게이트웨이와 에이전트 서버가 각자 기록한다면 두 값을 나란히 보존해야 한다.
  - 게이트웨이와 에이전트 두 서버의 기록을 잇는 공통 요청 ID(예: request_id, trace 계열 ID)를 처음부터 전파한다. 논문은 공통 ID 가 없어 타임스탬프, 모델, 토큰 수로 확률적으로 맞췄고 오매칭률을 재지 못했다. 우리는 SSE 응답 헤더나 내부 호출 헤더로 ID 를 넘기면 이 문제를 피한다.
  - outcome_type 을 enum 컬럼으로 두고 task 종료 시 채운다(논문 값: merged_pr, committed_patch, passing_unreviewed, partial_artifact, multi_session, abandoned). abandoned 는 런타임에 판별이 안 되므로 타임아웃 후 배치로 기록한다. 프롬프트 원문은 별도 테이블로 분리해 짧은 보존 기간을 두고, 분석용 메타 테이블은 길게 보존한다. 개인 단위 지표는 집계만 쓰는 정책을 같이 둔다.
- 스키마 요소: session_id, developer_id, agent_tool, task_id, task_type, project, auth_mode, policy_id, requested_model, resolved_model, fallback_chain, request_ts, in/out_tokens, status, retry_index, stage / action_type, cost_usd, outcome_link, outcome_type, merged_pr, committed_patch, passing_unreviewed, partial_artifact, multi_session, abandoned
- 주의점: 논문은 코딩 에이전트의 로컬 트랜스크립트와 게이트웨이를 합치는 입장문 성격이고, 실측은 단일 소규모 배포(세션 51개)의 존재 증거일 뿐 모집단 추정이 아니다. 서버 두 대와 PostgreSQL 을 쓰는 우리 구조에서는 테이블 DDL, 인덱스, 파티션, 쓰기 방식에 대한 내용이 없고 논리 스키마 수준이라 물리 설계는 따로 정해야 한다.

## [P005] AI Observability for Developer Productivity Tools: Bridging Cost Awareness and Code Quality

- 출처: Happy Bhati (Northeastern University), Twinkll Sisodia (Boston University), 2026, https://arxiv.org/abs/2604.17092
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 텔레메트리를 둘로 나눠 두 SQLite DB 에 저장하던 구조를 ai_telemetry 한 테이블로 합쳤다. 컬럼은 에이전트 이름, operation, provider, model, 토큰(입력·출력·합계), 비용 USD, 지연 ms, feature 태그, status, error, JSON metadata 다. 합친 뒤 'PR 스프린트별 AI 비용' 같은 교차 질의가 가능해졌다.
  - 토큰은 char_count//4 와 출력 500 고정 추정을 버리고 제공자 응답의 usage 필드(Anthropic usage.input_tokens/output_tokens 등)를 쓴다. usage 가 없으면 추정값으로 대체하고 metadata 에 estimated 로 표시한다. 47건 비교에서 Claude·Gemini 는 청구서와 0% 차이였다.
  - 모델 단가는 24개 모델 JSON 등록부와 model_pricing 테이블(사용자 덮어쓰기)을 TTL 캐시로 병합한다. 미등록 모델의 기본 단가가 $0 이면 비용이 누락되므로 문제였고, 부분 문자열 매칭으로 모델 별칭을 100% 해석했다.
  - 수집 경로가 API 호출, CLI 로그 가져오기(375건 26.7M 토큰), 수동 입력 셋이고 모두 같은 표에 쓴다. 응답 검증기는 100건 중 29건에 정리가 필요했고 2건은 파싱에 실패했다. 집계 API 는 376행에서 12ms 였다.
- 설계에 주는 것:
  - LLM 호출 로그는 한 테이블(예: llm_call)에 agent, operation, provider, model, input_tokens, output_tokens, total_tokens, cost_usd, latency_ms, feature, status, error, metadata(JSONB)를 둔다. 게이트웨이와 에이전트 서버가 같은 표에 쓰면 교차 조인이 쉬워진다.
  - 토큰 수가 제공자 응답에서 온 값인지 추정인지 구분하는 불리언 컬럼(token_estimated)을 따로 둔다. 논문은 metadata 안에 넣었지만 집계 필터에 쓰려면 컬럼이 낫다고 판단한다. SSE 중간에 끊긴 호출이 추정 대상이 된다.
  - 단가는 model_pricing 테이블(provider, model, input_per_million, output_per_million, 적용 시작일)로 분리하고, 로그에는 호출 시점의 cost_usd 를 확정 저장한다. 나중에 단가가 바뀌어도 과거 비용이 흔들리지 않는다. 논문은 시점별 이력을 다루지 않으므로 적용일 컬럼은 우리 보강이다.
  - 미등록 모델은 비용 0 으로 저장하지 말고 null 과 status 로 구분해 누락을 드러낸다. 모델 문자열은 날짜 접미사가 붙으므로 정규화 컬럼 또는 부분 일치 규칙이 필요하다.
  - 집계 질의는 기간·모델·feature 별 GROUP BY 가 주이므로 (created_at), (model, created_at), (feature, created_at) 인덱스를 검토한다. 논문 규모는 376행이라 파티션·보존·쓰기 방식은 다루지 않았고 우리가 따로 정해야 한다.
- 스키마 요소: ai_telemetry, model_pricing, model-config.json, record_event, agent_status_history.sqlite, data.db, usage.input_tokens, usage.output_tokens, usageMetadata.promptTokenCount, candidatesTokenCount, prompt_eval_count, eval_count, GET/POST/DELETE /api/ai/models, POST /api/ai/costs/manual, /api/ai/costs, (result_dict, token_usage_dict)
- 주의점: 저장소가 SQLite 이고 개인용 대시보드 규모(376행)라 PostgreSQL 운영 환경의 파티션, 보존, 대량 쓰기, 인덱스 근거는 없다. 컬럼 타입과 DDL 은 본문에 없고, 다단계 호출(RAG, 3라운드 토론)을 묶는 trace/span 구조와 캐시 토큰 컬럼도 표에는 나오지 않는다.

## [P006] Log Analysis for LLM-Based Agents: A Lifecycle-Oriented Survey

- 출처: arXiv 2611.23281 (저자명은 확인하지 못했다), 2026, https://arxiv.org/abs/2611.23281
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - 2024년부터 2026년 8월까지 핵심 연구 90편을 로깅, 구조화, 마이닝 3단계로 비교한 서베이다. 자체 실험 수치는 없다.
  - 로깅 접근을 Where-to-log(EX 실행 / IV 호출 / CM 에이전트 간 통신), What-to-log(EC 실행 맥락 / IOR 입력과 결과 / RM 런타임 메타데이터 / RS 추론 / PI 권한), How-to-log(II 프레임워크 내장 / BI 경계 가로채기) 10개 지표로 분류한다.
  - RM(런타임 메타데이터)은 타임스탬프, 지연, 토큰, 자원 소모, 비용을 가리킨다. 실행(run) 단위 식별자와 trace/span 부모-자식 관계로 호출을 한 실행에 묶는 방식이 반복해서 나온다.
  - 핵심 결론: 로그가 상세하다고 증거가 충분한 것은 아니고, 실행 중 빠진 증거는 나중에 구조화나 분석으로 복원할 수 없다. 필드 수가 아니라 분석 목적에 맞는 최소 충분 증거를 정해야 한다.
- 설계에 주는 것:
  - 실행(run) 테이블과 호출/이벤트 테이블을 나눈다. 한 요청과 한 번의 3라운드 토론마다 run_id 를 만들고, LLM 호출, 검색, 적재, 페르소나 발언 이벤트가 run_id, parent_id(span 식)로 묶이게 한다. 서버 두 개를 넘나드는 호출은 같은 trace_id 를 전달한다.
  - 이벤트 컬럼을 논문의 5분류에 맞춘다. 맥락(run_id, agent_id/persona, round, parent_id), 입력과 결과(prompt/response 는 JSONB 또는 별도 본문 테이블), 런타임 메타데이터(started_at, duration_ms, prompt_tokens, completion_tokens, cost 를 숫자 컬럼으로), 추론 요약, 권한 정보. 숫자 컬럼은 집계와 인덱스에 쓰고 본문은 분리해 두 성격을 섞지 않는다.
  - 페르소나 간 통신(CM)은 발신 에이전트와 수신 에이전트를 컬럼으로 둔다(논문이 source/receiving agent, lineage 를 요구). 3라운드 토론을 사후에 재구성하려면 누가 누구 발언을 입력으로 받았는지 남겨야 한다.
  - 나중에 복원할 수 없으므로 쓰는 시점에 필요한 증거를 먼저 정한다. 실패 진단용, 비용 집계용, 감사용으로 분석 목적을 먼저 나열하고 각각에 필요한 필드만 필수로 한다. 원본 이벤트는 불변 append-only 로 남기고 요약이나 파생 구조는 별도 테이블에 둔다(구조화 결과는 추론이 섞일 수 있어 원본과 구분해야 한다).
  - OpenTelemetry/OpenInference 식 trace, span 모델과 호환되게 필드 이름을 잡으면 Langfuse, Phoenix, MLflow 같은 도구로 나중에 내보내기 쉽다. 이 논문은 스키마 정의가 아니라 도구 분류만 하므로 구체 컬럼 확정은 도구 문서에서 확인해야 한다.
- 스키마 요소: EX (Execution), IV (Invocation), CM (Communication), EC (Execution Context), IOR (Input and Result), RM (Runtime Metadata), RS (Reasoning), PI (Permission information), II (Integrated Instrumentation), BI (Boundary Interception), trace/span parent–child relations, Agent Execution Record, token usage, latency, cost
- 주의점: 서베이라서 테이블 DDL, 인덱스, 파티션, 보존 기간, 쓰기 성능 같은 저장소 수준 내용은 없고 분류 체계와 개념 수준까지만 있다. 또 연구 대상이 로그를 분석하는 쪽(이상 탐지, 실패 진단)이라 PostgreSQL 운영 설계에는 컬럼 후보를 고르는 근거로만 쓸 수 있다. 6.1절 도구 표의 필드 상세는 읽지 않았다.

## [A001] Semantic conventions for generative AI client inference (OpenTelemetry GenAI semconv)

- 출처: OpenTelemetry (semantic-conventions-genai 저장소), 2026, https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-spans/
- 열람 수준: partial
- 근거 수준: spec
- 핵심 내용:
  - 요청한 주소는 'Moved' 안내만 남은 빈 페이지다. 내용은 open-telemetry/semantic-conventions-genai 저장소로 옮겨졌고, 그곳의 docs/gen-ai/client-inference.md(약 142KB)와 gen-ai-spans.md(약 50KB)를 받았다. 속성 표와 주석은 읽었고, 메트릭·이벤트·프로바이더별 절은 훑지 않았다.
  - LLM 호출 한 건은 span gen_ai.client.inference 하나다. Required 는 gen_ai.operation.name 과 gen_ai.provider.name 둘뿐이고, error.type 은 오류일 때만 필수다. 나머지는 Conditionally Required, Recommended, Opt-In 3단계다. 상태는 모두 Development 로 아직 안정판이 아니다.
  - 토큰 필드는 gen_ai.usage.input_tokens(int)가 캐시 토큰과 모든 모달리티를 포함하고, output_tokens(int)는 추론 토큰을 포함하도록 SHOULD 로 정해져 있다. cache_read.input_tokens, cache_write.input_tokens, reasoning.output_tokens 는 그 안의 부분집합이며 '값이 있고 0이 아닐 때만' 기록한다.
  - 프롬프트·응답 본문은 기본 기록 대상이 아니다. gen_ai.input.messages, gen_ai.output.messages, gen_ai.system_instructions, gen_ai.tool.definitions 는 Opt-In(JSON, any 타입)이고, 큰 본문은 *_ref 속성(외부 저장소 절대 URI, 예 s3://...)으로 대신 가리키게 했다.
- 설계에 주는 것:
  - llm_call 테이블 한 행이 호출 한 건이다. 핵심 컬럼은 operation_name(text), provider_name(text), request_model(text), response_model(text), response_id(text), error_type(text, null 허용)로 두면 spec 과 이름이 1:1로 대응한다.
  - 요청 파라미터는 숫자 컬럼으로 분리한다. temperature, top_p, frequency_penalty, presence_penalty 는 double, max_tokens, top_k, seed 는 int, stop_sequences 는 text[], stream 은 boolean, reasoning_level 과 service_tier 는 text 이다. 자주 거르는 값만 컬럼으로 두고 나머지 드문 값은 jsonb 한 칸에 모으는 절충도 가능하다.
  - 토큰은 input_tokens, output_tokens 를 int 컬럼으로 두고 cache_read_input_tokens, cache_write_input_tokens, reasoning_output_tokens 를 nullable int 로 둔다. input 이 캐시를 포함하고 output 이 추론을 포함하므로 합계 계산 때 이중 합산하지 않도록 컬럼 주석에 의미를 적어야 한다.
  - finish_reasons 는 text[](선택지가 여러 개일 때 생성 순서와 대응)로 두고, 스트리밍 호출이므로 time_to_first_chunk(double 초, 또는 ms int)와 전체 소요 시간을 따로 저장한다.
  - 본문은 별도 테이블 llm_call_payload(call_id FK, input_messages jsonb, output_messages jsonb, system_instructions jsonb, tool_definitions jsonb)로 분리한다. spec 이 Opt-In 과 _ref 를 둔 취지에 맞춰, 메타 테이블은 가볍게 두고 본문 테이블만 짧은 보존 기간과 개별 파티션을 적용하면 된다. conversation_id(text)는 메타 쪽에 인덱스를 둔다.
- 스키마 요소: gen_ai.client.inference, gen_ai.operation.name, gen_ai.provider.name, error.type, gen_ai.conversation.id, gen_ai.request.model, gen_ai.request.temperature, gen_ai.request.top_p, gen_ai.request.top_k, gen_ai.request.max_tokens, gen_ai.request.seed, gen_ai.request.stop_sequences, gen_ai.request.stream, gen_ai.request.reasoning.level, gen_ai.request.service_tier, gen_ai.response.id, gen_ai.response.model, gen_ai.response.finish_reasons, gen_ai.response.time_to_first_chunk, gen_ai.usage.input_tokens, gen_ai.usage.output_tokens, gen_ai.usage.cache_read.input_tokens, gen_ai.usage.cache_write.input_tokens, gen_ai.usage.reasoning.output_tokens, gen_ai.input.messages, gen_ai.input.messages_ref, gen_ai.output.messages, gen_ai.output.messages_ref, gen_ai.system_instructions, gen_ai.tool.definitions, gen_ai.prompt.name, gen_ai.prompt.version, server.address, server.port, invoke_agent, execute_tool, retrieval, embeddings, chat
- 주의점: 이 규격은 분산 추적(span)용 속성 이름 표준이라 테이블 구조, 인덱스, 파티션, 보존 기간, 쓰기 방식에 대한 지침은 없고, 상태도 전부 Development 라 이름이 바뀔 수 있다. 원 주소는 이전 안내 페이지라 새 저장소 판(버전 1.45.0 표기)을 읽었다.

## [A002] Semantic Conventions for GenAI agent and framework spans

- 출처: OpenTelemetry (semantic-conventions-genai 저장소), 2026, https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 단계 종류는 gen_ai.operation.name 한 필드로 구분한다. 값은 create_agent, invoke_agent, invoke_workflow, invoke_{framework_entrypoint}, plan 이고, 도구 실행(execute_tool)은 별도 문서(execute-tool.md)로 분리돼 있어 이 페이지에는 본문이 없다.
  - invoke_agent 는 LLM 이 도구 호출로 흐름을 정하는 경우, invoke_workflow 는 애플리케이션이 흐름을 정하는 경우에 쓴다. plan 스팬은 계획 단계이며 계획을 만드는 LLM 호출은 plan 의 자식, 계획에서 나온 도구·작업 스팬은 같은 invoke_agent 아래 형제로 둔다.
  - invoke_agent 스팬 속성은 gen_ai.agent.name(낮은 카디널리티 필수), gen_ai.agent.description, gen_ai.agent.invocation.root(중첩이 아닐 때만 true, false 는 쓰지 않고 비움), gen_ai.conversation.id, gen_ai.usage.input_tokens/output_tokens(캐시 토큰 포함 합계), gen_ai.response.finish_reasons, error.type 이다.
  - 프롬프트·응답 본문은 gen_ai.input.messages, gen_ai.output.messages, gen_ai.system_instructions, gen_ai.tool.definitions 로 Opt-In 이고, 각각 *_ref(외부 저장소 URI) 짝이 있다. conversation.id 는 실제 식별자가 있을 때만 채우고 UUID·trace id·해시로 대체하지 않는다. 문서 상태는 Development(불안정)이며 GenAI 규약은 별도 저장소로 이전됐다.
- 설계에 주는 것:
  - 단계 종류 컬럼은 gen_ai.operation.name 방식으로 짧은 text(또는 enum)로 둔다. 후보 값은 invoke_workflow(3라운드 토론 전체), invoke_agent(페르소나 1회 발언), plan, chat(LLM 호출), execute_tool(RAG 검색·적재), 그리고 필요하면 자체 값을 추가한다. 값 집합은 CHECK 보다 참조 테이블이나 text 로 열어 둔다.
  - 스팬형 테이블 하나에 id, parent_span_id, trace_id, operation_name, agent_name, started_at, ended_at, status, error_type 를 둔다. 토론은 invoke_workflow 아래 invoke_agent 가 라운드별로 달리는 부모-자식 트리로 표현하고, parent_span_id 와 trace_id 에 인덱스를 건다. 계획 LLM 호출은 plan 의 자식, 도구 호출은 invoke_agent 의 형제로 둔다는 규칙을 그대로 따른다.
  - agent_name 은 페르소나 이름처럼 값 종류가 적은 것만 넣고, 요청마다 달라지는 값(문서 id, 사용자 id)은 넣지 않는다. 그런 값은 별도 컬럼이나 jsonb 로 분리하고 agent_name 에는 인덱스를 걸어도 카디널리티가 낮게 유지되게 한다. 세션 묶음은 conversation_id 컬럼에 실제 대화 id 만 넣고 없으면 NULL 로 둔다.
  - 토큰은 input_tokens, output_tokens 정수 컬럼으로 두고 캐시 토큰을 입력에 포함한 합계로 정의한다. finish_reasons 는 text[] 로 두고 스트림이 중간에 끊기면 interrupted, 비정상 종료면 error 를 쓰는 규칙을 SSE 중단 처리에 적용한다. error_type 은 낮은 카디널리티 text, 스택트레이스는 별도 칸이나 테이블로 분리한다.
  - 프롬프트·응답·시스템 지시·도구 정의 같은 큰 본문은 스팬 테이블에 넣지 않고 별도 payload 테이블(jsonb 또는 text)이나 외부 저장소를 가리키는 *_ref 컬럼으로 둔다. 본문 기록은 기본 꺼짐(Opt-In)으로 설계해 보존 기간과 파티션 삭제 주기를 스팬 메타와 따로 가져갈 수 있게 한다.
- 스키마 요소: gen_ai.operation.name, gen_ai.provider.name, gen_ai.agent.name, gen_ai.agent.id, gen_ai.agent.description, gen_ai.agent.version, gen_ai.agent.invocation.root, gen_ai.conversation.id, gen_ai.data_source.id, gen_ai.request.model, gen_ai.request.max_tokens, gen_ai.request.temperature, gen_ai.request.top_p, gen_ai.request.seed, gen_ai.response.finish_reasons, gen_ai.usage.input_tokens, gen_ai.usage.output_tokens, gen_ai.input.messages, gen_ai.input.messages_ref, gen_ai.output.messages, gen_ai.output.messages_ref, gen_ai.system_instructions, gen_ai.system_instructions_ref, gen_ai.tool.definitions, gen_ai.tool.definitions_ref, error.type, server.address, server.port, gen_ai.invoke_agent.exception, exception.type, exception.message, exception.stacktrace
- 주의점: OpenTelemetry 스팬과 속성 규약이라 PostgreSQL 테이블 스키마, 인덱스, 파티션, 보존 수치는 없고 컬럼 매핑은 조사자가 해석한 것이다. execute_tool 상세는 이 페이지에 없고 별도 execute-tool.md 로 옮겨져 열어 보지 못했으며, 문서 상태가 Development 라 속성 이름이 바뀔 수 있다.

## [A003] Semantic conventions for Generative AI events (OpenTelemetry)

- 출처: OpenTelemetry (semantic-conventions), 2025, https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-events/
- 열람 수준: partial
- 근거 수준: spec
- 핵심 내용:
  - 요청한 주소는 'Moved' 안내만 있고, GenAI 규약은 별도 저장소로 옮겨졌다. 실제 본문은 GitHub v1.37.0 판(약 19KB)에서 읽었다. 상태는 Development(실험)이다.
  - 이벤트 하나 gen_ai.client.inference.operation.details 가 LLM 호출 1회의 요청 파라미터, 토큰 수, 입력·출력 본문을 모두 담는다. 이 이벤트는 opt-in 이고 '트레이스와 독립적으로 입력·출력 상세를 저장'하는 용도라고 명시한다.
  - 본문은 gen_ai.input.messages, gen_ai.output.messages, gen_ai.system_instructions 세 속성으로 분리된다. 구조는 role + parts[{type, content}] 의 JSON 스키마를 따르고, 메시지는 보낸 순서대로 기록한다(MUST). 출력은 선택지(choice) 1개당 메시지 1개다. 민감정보·PII 경고가 붙고, 필터나 잘라내기 수단을 둘 수 있다(MAY).
  - 메타데이터는 필수·조건부 필수·권장 단계로 나뉜다. gen_ai.operation.name 만 Required 이고, 모델·대화 id·에러 종류·시드는 조건부 필수다. 토큰 수·finish_reasons·response.id 는 Recommended 다. 요청 파라미터(temperature, top_p, max_tokens 등)도 Recommended 다.
- 설계에 주는 것:
  - 단계(호출) 행과 본문을 분리한다. 호출 행에는 operation, 모델, 토큰, finish_reason, 에러, 지연을 일반 컬럼으로 두고, input/output/system 본문은 JSONB 컬럼이나 별도 본문 테이블(call_id 로 1:1 연결)에 둔다. OTel 도 본문을 opt-in 으로 두고 메타와 분리한다.
  - 메타 컬럼 후보는 operation_name(text), request_model, response_model, response_id, conversation_id, input_tokens(int), output_tokens(int), finish_reasons(text[]), error_type(저카디널리티 text), temperature·top_p·max_tokens·seed 다. 대화·토론 묶음은 conversation_id 에 해당하는 컬럼으로 인덱스한다.
  - 본문 JSONB 는 role + parts[{type, content}] 형태로 순서를 보존해 저장한다. 출력은 선택지당 한 원소로 둔다. 시스템 프롬프트는 별도 필드(system_instructions)로 분리하면, 중복 문자열을 해시로 참조하는 방식도 가능하다(이 부분은 우리 추론이며 자료에 없다).
  - 본문에 PII 가 들어간다는 경고가 있으므로 본문 테이블은 메타 테이블과 보존 기간·권한을 다르게 둔다. 본문 저장 여부를 설정 스위치(opt-in)로 두고, 잘라내기 길이 상한을 둔다. 본문 테이블만 짧게 파티션해 만료시키는 구성이 맞다(추론).
  - operation 값 어휘(chat, embeddings, execute_tool, invoke_agent, create_agent 등)를 단계 종류 컬럼의 기준으로 쓸 수 있다. RAG 검색과 문서 적재는 execute_tool·embeddings 로 매핑하고, 토론 라운드·페르소나는 규약에 없으므로 자체 컬럼으로 추가한다.
- 스키마 요소: gen_ai.client.inference.operation.details, gen_ai.operation.name, gen_ai.conversation.id, gen_ai.request.model, gen_ai.response.model, gen_ai.response.id, gen_ai.response.finish_reasons, gen_ai.usage.input_tokens, gen_ai.usage.output_tokens, gen_ai.request.temperature, gen_ai.request.top_p, gen_ai.request.max_tokens, gen_ai.request.seed, gen_ai.request.choice.count, gen_ai.output.type, error.type, server.address, server.port, gen_ai.input.messages, gen_ai.output.messages, gen_ai.system_instructions
- 주의점: 이 규약은 OTel 로그·트레이스 전송용 속성 이름이고 테이블 DDL, 인덱스, 파티션, 보존 수치는 없다. 상태가 Development 라 이름이 바뀔 수 있고, 토론 라운드·SSE 청크·RAG 단계는 다루지 않는다. 스트리밍 응답을 어떻게 합쳐 기록하는지는 읽은 판에 없었고, 다른 문서(gen-ai-spans.md 등)와 새 저장소 판은 열지 못했다.

## [A004] Semantic conventions for generative AI metrics (OpenTelemetry)

- 출처: OpenTelemetry Authors (semantic-conventions), 2026, https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-metrics/
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 요청된 주소는 'Moved' 안내만 보여 준다. 본문은 저장소의 docs/gen-ai/gen-ai-metrics.md (v1.40.0, 상태 Development)에서 읽었다.
  - 클라이언트 지표는 둘이다. gen_ai.client.token.usage (Histogram, 단위 {token}, gen_ai.token.type = input|output 으로 구분)와 gen_ai.client.operation.duration (Histogram, 단위 s, 필수 지표). 청구 토큰과 사용 토큰이 다르면 청구 토큰을 기록하라고 한다.
  - 서버 지표는 gen_ai.server.request.duration (마지막 바이트/토큰까지), gen_ai.server.time_per_output_token (첫 토큰 이후 토큰당 시간), gen_ai.server.time_to_first_token (대기열+prefill 시간, 스트리밍에서 중요)이다. 모두 단위 s, 요청 단위로 기록한다.
  - 권장 버킷 경계: 토큰 [1,4,16,...,67108864] (4배씩), 클라이언트 duration [0.01 ~ 81.92] (2배씩 14개), TTFT [0.001, 0.005, 0.01, ... 5.0, 7.5, 10.0]. 공통 속성은 gen_ai.operation.name(chat, embeddings, retrieval, execute_tool, invoke_agent 등), gen_ai.provider.name, gen_ai.request.model, gen_ai.response.model, error.type(저카디널리티), server.address, server.port 이다.
- 설계에 주는 것:
  - 호출 1건당 행 하나를 두는 llm_call 테이블에 duration_s, ttft_s, time_per_output_token_s 를 별도 컬럼으로 둔다. 단위는 초 하나로 통일하고 double precision 이나 numeric 으로 저장한다. SSE 는 첫 청크 도착 시각과 마지막 청크 시각을 재면 세 값이 모두 나온다.
  - 토큰은 input_tokens, output_tokens 두 정수 컬럼으로 두거나 token_type 을 둔 긴 형태로 둔다. 스트리밍은 마지막 usage 청크가 없으면 비워 두고(null), 청구 기준 토큰이 사용 토큰과 다르면 청구 기준을 저장한다고 컬럼 주석에 명시한다.
  - 구분 컬럼으로 operation_name(chat, embeddings, retrieval, execute_tool, invoke_agent 중 하나, text/enum), provider_name, request_model, response_model 을 둔다. RAG 검색, 문서 적재, 도구 호출, 페르소나 호출을 같은 틀의 operation_name 값으로 나눌 수 있다. 값 목록이 작으니 인덱스는 (operation_name, created_at) 정도가 후보다.
  - 실패는 error_type 한 컬럼에 저카디널리티 코드(timeout, 제공자 에러 코드 등)만 넣고 긴 메시지는 별도 컬럼이나 테이블로 뺀다. 성공 호출에만 ttft 와 time_per_output_token 을 기록하므로 이 두 컬럼은 nullable 이다.
  - 이 규격은 집계 지표(히스토그램)용이라 행 단위 저장 구조는 주지 않는다. 행 단위로 저장하면 percentile_cont 로 p50/p95 를 직접 계산할 수 있고, 버킷 경계(예: TTFT 0.001~10초)는 대시보드 히스토그램을 만들 때 참고값으로 쓰면 된다.
- 스키마 요소: gen_ai.client.token.usage, gen_ai.client.operation.duration, gen_ai.server.request.duration, gen_ai.server.time_per_output_token, gen_ai.server.time_to_first_token, gen_ai.operation.name, gen_ai.provider.name, gen_ai.token.type, gen_ai.request.model, gen_ai.response.model, error.type, server.address, server.port
- 주의점: 모든 지표가 Development 상태라 이름이 바뀔 수 있고, 규격은 OTel 히스토그램 지표용이라 행 단위 로그 테이블 스키마는 직접 정해야 한다. 원 주소는 이동 안내 페이지였으며, 본문은 v1.40.0 저장소 파일로 읽었고 최신판과 다를 수 있다.

## [A005] OpenInference Semantic Conventions (spec/attributes/semantic-conventions.md)

- 출처: Arize AI (OpenInference 프로젝트), 2026, https://github.com/Arize-ai/openinference/blob/main/spec/attributes/semantic-conventions.md
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 모든 span 에 openinference.span.kind 가 필수이고 값은 LLM, CHAIN, TOOL, RETRIEVER, RERANKER, EMBEDDING, AGENT, GUARDRAIL, EVALUATOR, PROMPT, DECISION, UNKNOWN 12종이다. 단계 종류를 한 컬럼으로 구분하는 방식이다.
  - LLM 호출 속성은 모델(llm.model_name, llm.request.model_name, llm.response.model_name), 호출 파라미터(llm.invocation_parameters JSON), llm.finish_reason, 토큰(llm.token_count.prompt/completion/total 과 reasoning, cache_read, cache_write, audio 세부), 비용(llm.cost.prompt/completion/total USD Float 과 같은 세부 분해)으로 나뉜다.
  - RAG 단계는 retrieval.documents 목록(document.id, document.content, document.score, document.metadata)과 reranker.query, reranker.top_k, reranker.model_name, reranker.input_documents, reranker.output_documents 로 기록한다. 임베딩은 embedding.model_name, embedding.text, embedding.vector, embedding.invocation_parameters 이다.
  - 맥락 속성은 session.id(다중 턴 대화 묶음), user.id, metadata(JSON 문자열), tag.tags(문자열 목록)이다. 에이전트는 agent.name, 그래프는 graph.node.id, graph.node.name, graph.node.parent_id 로 부모 관계를 표현하고, 평가는 annotation.name, label, score, explanation, annotator_kind(HUMAN, LLM, CODE)와 span, trace, session 범위로 나눈다.
- 설계에 주는 것:
  - 단계 로그를 한 테이블(예: pipeline_steps)에 두고 step_kind 컬럼(LLM, RETRIEVER, RERANKER, EMBEDDING, TOOL, AGENT, CHAIN, GUARDRAIL)으로 구분하는 안이 가능하다. 공통 컬럼은 id, parent_id, trace_id, session_id, user_id, started_at, ended_at, status 로 두고, 단계별 값은 JSONB 로 둔다.
  - LLM 호출은 자주 집계하는 값을 정형 컬럼으로 뺀다. model_requested, model_responded, finish_reason, tokens_prompt, tokens_completion, tokens_reasoning, tokens_cache_read, cost_usd 이다. 요청 모델과 응답 모델이 다를 수 있어 둘을 따로 둔다. 호출 파라미터는 JSONB 이다.
  - RAG 검색 결과는 retrieval 단계 행 하나에 문서 배열을 JSONB 로 넣기보다, retrieval_hits(step_id, rank, document_id, score, content_ref) 자식 테이블로 분리하는 편이 문서별 점수 분석과 인덱스에 유리하다. 재순위는 입력 순위와 출력 순위를 모두 남겨 비교하게 한다. 이 분리는 스펙이 아니라 조사자의 판단이다.
  - 토론 3라운드는 graph.node.id, graph.node.parent_id 와 agent.name 패턴을 따라 persona 와 round 를 컬럼(agent_name, round_no)으로 두고 parent_id 로 트리를 만든다. session.id 는 SSE 대화 한 건을 묶는 키로 인덱스를 둔다.
  - 평가나 검토 결과는 본 로그와 분리해 annotations(target_kind, target_id, name, label, score, explanation, annotator_kind) 테이블로 둔다. 나중에 붙이는 피드백을 원본 행 수정 없이 추가하려는 구조다. 예외는 exception.type, message, stacktrace 를 error 컬럼 묶음으로 둔다.
- 스키마 요소: openinference.span.kind, openinference.project.name, session.id, user.id, metadata, tag.tags, input.value, input.mime_type, output.value, output.mime_type, llm.model_name, llm.request.model_name, llm.response.model_name, llm.provider, llm.system, llm.invocation_parameters, llm.finish_reason, llm.input_messages, llm.output_messages, llm.tools, llm.prompt_template.template, llm.prompt_template.variables, llm.prompt_template.version, llm.token_count.prompt, llm.token_count.completion, llm.token_count.total, llm.token_count.completion_details.reasoning, llm.token_count.prompt_details.cache_read, llm.token_count.prompt_details.cache_write, llm.cost.prompt, llm.cost.completion, llm.cost.total, message.role, message.content, message.tool_calls, message.tool_call_id, tool.name, tool.description, tool.parameters, tool.json_schema, tool_call.id, tool_call.function.name, tool_call.function.arguments, document.id, document.content, document.score, document.metadata, retrieval.documents, reranker.query, reranker.top_k, reranker.model_name, reranker.input_documents, reranker.output_documents, embedding.model_name, embedding.text, embedding.vector, embedding.invocation_parameters, agent.name, graph.node.id, graph.node.name, graph.node.parent_id, annotation.name, annotation.label, annotation.score, annotation.explanation, annotation.annotator_kind, annotation.identifier, trace.annotations, session.annotations, exception.type, exception.message, exception.stacktrace, exception.escaped
- 주의점: OpenTelemetry span 속성(점으로 이어진 키, 중첩 목록)을 위한 규격이라 PostgreSQL 테이블 구조, 인덱스, 파티션, 보존, 쓰기 방식에 대한 내용은 없다. 모든 속성이 Development 단계라 이름이 바뀔 수 있고, trace_id 와 span_id 같은 OTel 기본 필드는 이 문서에 없다. 읽은 범위는 전체 목차와 속성표였고, 링크된 span-kinds 문서는 열어 보지 않았다.

## [A006] OpenInference Span Kinds (Phoenix docs)

- 출처: Arize AI (Phoenix / OpenInference), 2026, https://www.arize.com/docs/phoenix/tracing/concepts-tracing/otel-openinference/span-kinds.md
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 단계 종류는 12개다. LLM, CHAIN, AGENT, TOOL, RETRIEVER, EMBEDDING, RERANKER, GUARDRAIL, EVALUATOR, DECISION, PROMPT, UNKNOWN. 값은 전부 대문자이고, 속성 이름은 openinference.span.kind 다. 종류를 안 정하면 UNKNOWN 이 기본값이다.
  - 모든 종류가 공통 속성을 가진다. input.value, input.mime_type, output.value, output.mime_type, metadata, session.id, user.id, tag.tags 다. 트레이스 목록의 입출력은 루트 span 의 input.value / output.value 에서 읽는다.
  - 종류별 전용 속성이 따로 있다. LLM 은 llm.model_name, llm.provider, llm.token_count.total/prompt/completion, llm.cost.*, llm.finish_reason 을 쓴다. TOOL 은 tool.id, tool.name, tool.parameters, tool.json_schema 를, AGENT 는 agent.name 과 graph.node.* 를 쓴다. CHAIN 은 공통 속성만 쓴다.
  - DECISION 은 llm.* 와 분리해 decision.* 이름공간을 쓴다. 토큰 집계가 섞이지 않게 하려는 설계다. 같은 이유로 요청 모델(decision.request.model_name)과 실제 응답 모델(decision.response.model_name)을 따로 둔다. 도구 실행은 프레임워크가 못 보므로 직접 TOOL span 으로 감싸야 한다고 명시한다.
- 설계에 주는 것:
  - 단계 종류 열거형은 이 목록에서 필요한 것만 고른다. 후보는 LLM, TOOL, AGENT, CHAIN, RETRIEVER, EMBEDDING, RERANKER, GUARDRAIL, EVALUATOR, UNKNOWN 이다. 토론의 페르소나·라운드는 AGENT 아래 CHAIN 으로 두면 된다. PostgreSQL 에서는 enum 보다 text + CHECK 가 값 추가에 편하다. 기본값은 UNKNOWN 으로 둔다.
  - 모든 단계 행에 공통 컬럼을 둔다. kind, input(jsonb 또는 text), output, input_mime_type, output_mime_type, metadata jsonb, session_id, user_id, tags text[] 다. session_id 와 user_id 는 인덱스를 건다. tags 는 GIN 인덱스 후보다.
  - 종류별 전용 필드는 컬럼으로 펴지 않고 attributes jsonb 하나에 넣는다. 자주 거르는 값만 승격한다. 대상은 model_name, provider, token 3종(total/prompt/completion), cost, finish_reason 이다. 토큰과 비용은 숫자 컬럼으로 두어 집계(SUM)가 되게 한다.
  - LLM 호출과 비LLM 호출(예: 결정·분류 모델)은 토큰·비용 컬럼을 섞지 않는다. 종류별로 NULL 규칙을 정하거나 이름을 구분한다. 요청 모델명과 실제 응답 모델명도 별도 컬럼으로 둔다. 별칭(alias)을 쓰면 둘이 달라진다.
  - 목록 화면을 빨리 띄우려면 트레이스 루트 행에 입력·출력 요약을 둔다. 자식 단계를 조인하지 않아도 되게 하려는 것이다. RAG 검색·임베딩·리랭크는 RETRIEVER, EMBEDDING, RERANKER 로 나눠 기록한다. 도구 실행은 LLM 요청과 별개 행으로 남긴다. tool_call_id 로 LLM 행과 연결한다.
- 스키마 요소: openinference.span.kind, input.value, input.mime_type, output.value, output.mime_type, metadata, session.id, user.id, tag.tags, llm.model_name, llm.provider, llm.system, llm.input_messages, llm.output_messages, llm.invocation_parameters, llm.tools, llm.prompt_template.template, llm.prompt_template.variables, llm.prompt_template.version, llm.token_count.total, llm.token_count.prompt, llm.token_count.completion, llm.token_count.prompt_details.*, llm.token_count.completion_details.*, llm.cost.total, llm.cost.prompt, llm.cost.completion, llm.finish_reason, tool.id, tool.name, tool.description, tool.parameters, tool.json_schema, agent.name, graph.node.id, graph.node.name, graph.node.parent_id, decision.system, decision.provider, decision.model_name, decision.request.model_name, decision.response.model_name, decision.token_count.input, decision.token_count.output, message_content.type, message_content.text
- 주의점: OpenTelemetry span 속성(점으로 구분된 키-값) 규약이라 관계형 테이블 스키마가 아니고, 보존·파티션·인덱스·쓰기 방식은 다루지 않는다. 설계 시사점은 속성 목록에서 우리가 추론한 것이다. RETRIEVER, EMBEDDING, RERANKER, GUARDRAIL, EVALUATOR, PROMPT 의 속성은 이 글에 없고 별도 저장소 소스를 봐야 한다.

## [A007] Phoenix PostgreSQL schema DDL (postgresql_schema.sql)

- 출처: Arize AI (Phoenix 오픈소스), 2026, https://github.com/Arize-ai/phoenix/blob/main/src/phoenix/db/ddl/postgresql_schema.sql
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 추적은 3단 구조다. project_sessions(세션) 1 : N traces(요청 단위) 1 : N spans(단계 단위). 파일 1849줄 중 해당 테이블 정의와 인덱스를 전부 읽었다.
  - spans 는 공통 컬럼(trace_rowid, span_id, parent_id, name, span_kind, start_time, end_time, status_code, status_message)을 컬럼으로 두고, 나머지 가변 내용은 attributes JSONB NOT NULL 과 events JSONB NOT NULL 에 넣는다. 토큰 수 4개(llm_token_count_prompt/completion, cumulative_*)와 cumulative_error_count 는 자주 집계하므로 별도 INTEGER 컬럼이다. status_code 는 CHECK 로 OK/ERROR/UNSET 만 허용한다.
  - 비용은 span_costs(span 당 1행, prompt/completion/total 의 cost·tokens)와 span_cost_details(토큰 종류별 행, UNIQUE(span_cost_id, token_type, is_prompt))로 정규화한다. 단가는 token_prices(model_id, token_type, is_prompt, base_rate)에 둔다. span_costs 에 span_start_time 을 중복 저장해 시간 범위 조회 때 spans 조인을 피한다.
  - 인덱스는 조회 경로에 맞춘 것만 둔다. traces(project_rowid, start_time DESC), spans(start_time), spans(parent_id), attributes 안의 session.id 와 user.id 에 대한 부분 표현식 btree(WHERE ... IS NOT NULL), experiment_logs 의 level='ERROR' 부분 인덱스(experiment_id, occurred_at DESC). 모든 자식 FK 는 ON DELETE CASCADE 다. 파티션 정의는 이 파일에 없다.
- 설계에 주는 것:
  - 요청 단위 테이블(traces 에 해당)과 단계 단위 테이블(spans 에 해당)을 나눈다. 에이전트 서버의 한 요청, 토론 3라운드의 각 페르소나 호출, LLM 호출, RAG 검색을 span 한 행씩으로 두고 parent_id 로 트리를 만들면 같은 구조로 담긴다.
  - 공통 필드는 컬럼, 가변 필드는 JSONB 한 컬럼으로 나눈다. 시간·상태·종류·토큰 수는 컬럼으로 빼고, 프롬프트·검색 결과·모델 파라미터처럼 모양이 다른 것은 attributes JSONB 에 넣는다. 상태값은 CHECK 제약으로 막는다.
  - 토큰 수와 비용은 별도 테이블로 분리한다. span 당 1행(span_costs)과 토큰 종류별 상세(span_cost_details), 모델 단가 테이블(token_prices)을 두면 단가가 바뀌어도 과거 비용이 보존된다. 시간 범위 집계용으로 span_start_time 을 비정규화해 두는 점도 참고할 만하다.
  - JSONB 안의 자주 찾는 키(user.id, session.id 류)는 부분 표현식 인덱스로 처리한다. 컬럼을 늘리지 않고도 WHERE ... IS NOT NULL 로 인덱스 크기를 줄인다. 오류 조회가 잦으면 level='ERROR' 부분 인덱스(experiment_logs 방식)가 유효하다.
  - 세션 테이블(project_sessions)에 start_time, end_time 만 두고 (project_id, 시간 DESC) 인덱스를 건다. 토론 한 건이나 대화 한 건을 세션으로 묶고, 보존은 FK ON DELETE CASCADE 와 project_trace_retention_policies 같은 별도 정책 테이블로 삭제하는 방식을 참고할 수 있다.
- 스키마 요소: traces, spans, span_costs, span_cost_details, token_prices, project_sessions, project_trace_retention_policies, experiment_logs, trace_id, span_id, parent_id, span_kind, attributes JSONB, events JSONB, status_code, status_message, cumulative_error_count, cumulative_llm_token_count_prompt, cumulative_llm_token_count_completion, llm_token_count_prompt, llm_token_count_completion, span_start_time, token_type, is_prompt, base_rate, cost_per_token, project_session_rowid, ix_traces_project_rowid_start_time, ix_spans_start_time, ix_spans_session_id, ix_spans_user_id, ix_experiment_logs_experiment_id_occurred_at_errors
- 주의점: DDL 만 있고 쓰기 방식, 데이터 양, 성능 수치, 파티션 사용 여부는 이 파일에서 확인하지 못했다. 기본 키가 serial/bigserial 이고 trace_id/span_id 가 VARCHAR UNIQUE 라, 대량 적재나 파티션 테이블에서는 그대로 옮기기 어렵다(파티션 키가 유니크 제약에 포함돼야 함).

## [A008] Langfuse Tracing Data Model (Core Concepts)

- 출처: Langfuse, 2026, https://langfuse.com/docs/observability/data-model
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 데이터는 session(선택) 1:n trace, trace 1:n observation 의 3단계다. trace 는 요청 하나(챗봇 질문 하나에서 최종 응답까지), session 은 멀티턴 대화 묶음이다.
  - observation 은 단계 하나이고 중첩(트리)된다. 유형은 event, span, generation, agent, tool, chain, retriever, evaluator, embedding, guardrail 10가지다. generation 에는 프롬프트, 토큰 사용량, 비용이 붙는다.
  - 저장은 observations 테이블 하나다. trace 수준 속성(user_id, session_id, tags, metadata)을 모든 observation 행에 복사해 두어 조인 없이 조회와 집계를 빠르게 한다.
  - 쓰기는 동기 전송이 아니라 SDK 가 메모리에 쌓았다가 백그라운드로 일괄 전송한다. 짧게 사는 프로세스는 종료 전 flush() 를 해야 유실을 피한다. 환경(environment), tags, release/version 속성으로 구분한다.
- 설계에 주는 것:
  - 대화 묶음 session_id, 요청 trace_id, 단계 observation_id 3단 키를 둔다. 검토 절차의 3라운드와 페르소나 발언은 parent_observation_id 로 중첩해 표현한다.
  - 단계 테이블은 하나로 두고 type 컬럼(generation, retriever, tool, embedding, span, event, guardrail, agent)으로 구분한다. 유형별 전용 값(토큰, 비용, model)은 nullable 컬럼이나 JSONB 로 둔다. RAG 검색은 retriever, 문서 적재 임베딩은 embedding, 페르소나 호출은 generation 이다.
  - trace 수준 속성(user_id, session_id, environment, release, tags)을 단계 행마다 비정규화해 복사하면 조인 없이 필터할 수 있다. 대신 행당 용량이 늘고 값이 바뀌면 정합성 비용이 든다.
  - 쓰기는 요청 경로에서 동기 INSERT 하지 말고 asyncio 큐에 모아 배치 INSERT 하는 방식으로 한다. SSE 스트리밍 지연을 막기 위함이다. 종료 시 flush 를 둔다.
  - 자유 형식 정보는 metadata JSONB 와 tags 배열 컬럼으로 둔다. environment 컬럼으로 production, staging 을 구분한다.
- 스키마 요소: trace_id, user_id, session_id, tags, metadata, environment, release, version, observations, as_type, event, span, generation, agent, tool, chain, retriever, evaluator, embedding, guardrail, flush()
- 주의점: 이 페이지는 개념 문서라 컬럼 타입, 인덱스, 파티션, 보존 기간, 수치는 없다. 저장소는 Langfuse 자체 백엔드이고 PostgreSQL DDL 이 아니다. 또한 열린 본문에 점수(score) 설명은 없었고, 요청한 페이지의 현재 판(v4 observations 중심)은 예전의 trace 와 observation 두 테이블 구조와 다를 수 있다.

## [A009] Langfuse Token & Cost Tracking

- 출처: Langfuse, 2026, https://langfuse.com/docs/observability/features/token-and-cost-tracking
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - LLM 호출 한 건마다 usage_details(유형별 사용 단위 수)와 cost_details(유형별 USD 비용)를 따로 기록한다. 유형 키는 input, output, cached_tokens, audio_tokens, cache_read_input_tokens 처럼 공급자마다 달라지고, total 을 안 넣으면 유형 합으로 계산한다.
  - 비용은 직접 받은 값(ingested)과 계산한 값(inferred) 두 가지다. 둘 다 있으면 받은 값이 우선한다. 계산은 모델 정의의 유형별 단가에 사용량을 곱하며, 적재 시점에 한 번 한다. 가격이 나중에 바뀌어도 이미 저장된 행의 비용은 그대로다.
  - 모델 정의는 match pattern(Postgres 정규식)으로 generation 의 model 문자열과 맞춘다. 범위가 PROJECT, ORGANIZATION, LANGFUSE 세 단계이고 하위 범위가 이긴다. 같은 범위에서는 start date 가 늦은 것, 그다음 최근 수정이 이긴다. 이긴 정의에 없는 유형은 다른 정의로 대체하지 않고 미계산으로 남긴다.
  - 가격 구간(pricing tier)은 이름, priority(0 은 기본 구간 전용), 조건, 유형별 단가로 이뤄진다. 조건은 usage details 합(gt, gte, lt, lte, eq, neq), model parameters 의 최상위 키(service_tier 등), metadata 의 최상위 키 세 종류이고, 조건이 여럿이면 전부 맞아야 한다. 예로 Claude Sonnet 4.5 는 input 이 200000 을 넘으면 대형 컨텍스트 구간이 적용된다. 토큰 수 추정은 사고 모델과 캐시 단가 때문에 틀려서 폐기했고, 사용량이 없으면 비용도 계산하지 않는다.
- 설계에 주는 것:
  - LLM 호출 로그 테이블에 사용량과 비용을 유형별로 담는 jsonb 컬럼 둘을 둔다(usage_details, cost_details). 공급자마다 키가 달라지므로 고정 컬럼(input_tokens 등)은 핵심 몇 개만 두고 나머지는 jsonb 에 둔다. 집계가 잦은 total_tokens 와 total_cost 는 별도 컬럼으로 빼는 쪽을 검토한다. 이 둘은 Langfuse 가 하는 방식이 아니라 우리 판단이다.
  - 비용은 적재(INSERT) 시점에 계산해 행에 확정 저장한다. 가격이 바뀌어도 과거 행을 다시 계산하지 않는다. 계산에 쓴 단가 출처를 알 수 있게 model_price_id 같은 참조 컬럼이나 cost_source(ingested/inferred) 컬럼을 두는 것을 검토한다.
  - 가격표는 별도 테이블로 분리한다. model(매칭 패턴, 범위, start_date)과 pricing_tier(priority, 조건 jsonb)와 tier 별 유형별 단가(usage_type, price) 구조가 근거다. 우리는 프로젝트 범위가 없으므로 정규식 매칭 대신 model 이름 정확 일치와 유효 시작일(effective_from) 컬럼으로 단순화할 수 있다.
  - 컨텍스트 길이나 service_tier 에 따라 단가가 달라지는 모델이 있으므로, 단가 선택 입력(usage 합, 요청 파라미터)을 호출 로그에 남겨야 한다. 요청 파라미터 jsonb 컬럼에 service_tier 를 보존하는 것이 그 예다.
  - SSE 스트리밍 중간에 끊기거나 공급자가 usage 를 안 주는 경우를 대비해 비용 미계산(null)과 0 을 구분한다. Langfuse 는 사용량이 없으면 추정하지 않고 비용을 비워 둔다. 모델 매칭 실패도 같은 방식으로 비우되, 비어 있는 행을 나중에 찾을 수 있도록 부분 인덱스(cost is null)를 두는 것을 검토한다.
- 스키마 요소: usage_details, cost_details, model, type (generation, embedding), total, input, output, cached_tokens, audio_tokens, cache_read_input_tokens, match pattern, scope (PROJECT, ORGANIZATION, LANGFUSE), pricing tiers: Name, Priority, Conditions, Prices, service_tier, start date, /api/public/models
- 주의점: 공식 문서라 SQL 테이블 정의나 인덱스, 파티션, 보존 정보는 없고 개념과 API 수준만 나온다. Langfuse 는 ClickHouse 와 다중 프로젝트 구조를 전제하므로 모델 정의 3단계 범위와 정규식 매칭은 단일 조직인 우리에게 과하다.

## [A010] Simplifying Langfuse for Scale

- 출처: Langfuse (ClickHouse 계열), 2026, https://langfuse.com/blog/2026-03-10-simplify-langfuse-for-scale
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 추적(trace)과 관측(observation)을 두 테이블로 나눈 모델은 대규모에서 비쌌다. 갱신은 ReplacingMergeTree 의 읽기 시점 중복 제거(FINAL, LIMIT BY)로, 조인은 수십억 행 조인으로 비용이 났다. 데이터가 연중 19배 늘 때 노드 크기는 15배 커졌고 긴 기간 쿼리는 메모리 부족으로 종료됐다.
  - 관측 단위의 넓은 불변 테이블 하나로 합쳤다. trace_id 는 독립 엔티티가 아니라 session_id, user_id 와 같은 상관 식별자가 됐다. 표 로딩은 수 초에서 수십 ms 로, 큰 프로젝트의 대시보드는 긴 기간에서 10배 이상 빨라졌다.
  - OpenTelemetry span 은 불변이라 배치를 객체 하나로 쓰고 한 번에 읽을 수 있었다. 이것만으로 S3 비용이 일부 자체 호스팅에서 약 85% 줄었고, Cloud 관측의 약 60% 가 OTel 경로로 들어온다. 갱신은 북마크처럼 양이 적은 경우에만 남겼다.
  - 새 모델도 처음엔 2~3배만 빨랐다. 파티션당 파트가 약 1,000개(적정 150~200), 행이 수 MB 라 병합이 약 100GiB 에서 멈춤, 인덱스 granule 최대 크기 10MiB 를 64MiB 로 키워 해결했다. 큰 필드를 자른 파생 테이블을 두고 목록과 대시보드는 그쪽, 단건 조회만 원본 테이블에서 읽었다.
- 설계에 주는 것:
  - 추적 전용 테이블을 두지 말고 span/이벤트 단위의 넓은 테이블 하나에 trace_id, session_id, user_id 를 컬럼으로 반복 저장한다. 기록 시점에 호출부가 컨텍스트로 모두 채우면 조인 없이 GROUP BY 로 비용과 횟수를 집계할 수 있다.
  - 행은 INSERT 만 하고 UPDATE 하지 않는다. 호출 시작과 종료를 두 번 갱신하지 말고 종료 시점에 한 행으로 쓴다. 단 SSE 중간 상태가 필요하면 별도 이벤트 행으로 추가한다. 갱신이 꼭 필요한 북마크 같은 값은 별도 작은 테이블에 둔다.
  - 시간 컬럼을 기본 정렬 키 앞쪽에 두고 PostgreSQL 에서는 시간 기준 범위 파티션과 시간 컬럼 인덱스를 둔다. 조회 API 는 시간 필터를 필수로 요구해 전체 스캔을 막는다. 보존은 파티션 단위 DROP 으로 한다.
  - 입력과 출력 본문처럼 큰 필드는 목록용 얇은 테이블과 분리한다. 크기가 큰 컬럼은 TOAST 로 따로 저장하거나 별도 테이블에 두고, 대시보드와 목록은 얇은 쪽만 읽고 단건 조회에서만 본문을 읽는다.
  - 에이전트 토론처럼 한 요청에 span 이 많은 흐름은 trace 목록이 아니라 관측 행 필터(이름, 종류, 모델, 비용, 지연, 오류)로 탐색하게 설계한다. 필터할 컬럼을 일급 컬럼으로 두고 metadata 는 JSONB 로 둔다.
- 스키마 요소: traces, observations, events, trace_id, user_id, session_id, tags, project_id, timestamp, ReplacingMergeTree, AggregatingMergeTree, CoalescingMergeTree, traces_amt_3d, traces_amt_7d, parallel_view_processing, GET /api/public/traces
- 주의점: ClickHouse 컬럼형 저장소 기준 이야기이고 PostgreSQL 행 저장소에서는 조인 비용과 분할 방식이 다르다. 수십억 행과 페타바이트 규모의 문제라 우리 규모에서는 trace 테이블 분리가 큰 문제가 아닐 수 있다. 글에는 구체적인 컬럼 목록과 DDL 이 거의 없다.

## [A011] Langfuse Prisma schema (PostgreSQL 쪽 테이블 정의)

- 출처: Langfuse, 2026, https://github.com/langfuse/langfuse/blob/main/packages/shared/prisma/schema.prisma
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - PostgreSQL 에는 메타데이터와 설정만 둔다. 트레이스·관측 본체는 이 스키마에 없고 model 목록은 trace_sessions, prompts, models, prices, pricing_tiers, score_configs, datasets, audit_logs, job_executions 등이다.
  - prompts 는 (projectId, name, version) 유니크이고 prompt Json, type 기본 text, config Json, tags String[] (GIN 인덱스), labels String[], commitMessage 를 가진다. 버전은 행을 추가해 쌓고 라벨로 production 을 가리킨다.
  - models 는 modelName, matchPattern(정규식 매칭), startDate, unit(TOKENS 등), scope(LANGFUSE/ORGANIZATION/PROJECT)를 둔다. 가격은 별도 prices(modelId, usageType, pricingTierId, price Decimal)와 pricing_tiers(name, isDefault, priority, conditions JSONB)로 분리했다.
  - trace_sessions 는 복합 PK (id, projectId), bookmarked, public, environment 만 갖고 인덱스는 (projectId, createdAt desc)이다. 세션은 가벼운 묶음 키 역할이다.
- 설계에 주는 것:
  - 프롬프트 버전 테이블 prompt_versions 를 두고 (name, version) 유니크, 본문 JSONB, config JSONB, labels text[], commit_message 를 둔다. 호출 로그에는 prompt name 과 version 을 FK 나 값으로 남긴다.
  - 모델 단가는 llm_models(model_name, match_pattern, start_date, unit)와 llm_prices(model_id, usage_type, price numeric)로 분리한다. usage_type 행 방식이라 캐시 토큰 같은 항목을 컬럼 변경 없이 늘린다.
  - 비용을 호출 시점 단가로 확정하려면 start_date 로 단가 이력을 유지하고, 호출 로그에 계산된 비용을 함께 저장한다. 이 판단은 스키마에서 직접 확인한 것이 아니라 추정이다.
  - 세션 테이블은 id, created_at, environment 정도의 가벼운 키 테이블로 두고 토론 3라운드는 session_id 로 묶는다. 인덱스는 (project_id, created_at desc) 패턴을 따른다.
  - tags 같은 배열 컬럼에는 GIN 인덱스, 가변 설정에는 JSONB 를 쓴다. 대량 이벤트 로그는 이 설계 범위 밖이므로 별도 파티션 테이블로 설계해야 한다.
- 스키마 요소: TraceSession, trace_sessions, Prompt, prompts, PromptDependency, Model, models, Price, prices, PricingTier, pricing_tiers, matchPattern, usageType, pricingTierId, conditions, isDefault, priority, startDate, unit, scope, labels, tags, commitMessage, environment, bookmarked, AuditLog, JobExecution, ScoreConfig, Dataset
- 주의점: 이 파일은 Postgres 의 메타 테이블만 담고 트레이스와 관측 이벤트 본체(ClickHouse 쪽)는 없어서 대량 로그의 파티션과 보존 설계에는 근거가 되지 않는다. 또 멀티 테넌트(Organization/Project) 구조가 전제다.

## [A012] How Langfuse is scaling LLM observability for the agentic era with ClickHouse Cloud

- 출처: ClickHouse (Langfuse CTO Max Deichmann 발표 정리), 2026, https://clickhouse.com/blog/langfuse-llm-analytics
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - Langfuse 는 Postgres 단일 노드에서 시작했고 2024년 6월 무렵 수집량과 IOPS 비용이 급증했다. 최대 인스턴스로도 부족해 분석 쿼리가 타임아웃되고 수집 API 가 느려져 SDK 전송이 불안정해졌다. ClickHouse 로 읽기를 전환하자 분 단위 지연이 즉시 줄었다.
  - 스팬 하나에 이벤트를 여러 번 보내는 구조(입력 먼저, 출력과 비용은 나중)가 가변 테이블과 잦은 중복 제거를 낳았다. ReplacingMergeTree 는 정확한 값을 얻으려면 읽을 때마다 중복 제거가 필요했고, 큰 trace 와 span 테이블 사이의 조인이 쿼리 복잡도와 지연을 키웠다.
  - 해법은 trace 와 span 을 합친 넓은 불변 observations 테이블(Events)이다. user 와 session ID 같은 메타데이터를 행에 직접 넣어 조인을 없앴다. 운영 데이터 실험에서 메모리 사용 약 3배 감소, 쿼리 최대 20배 빨라졌다.
  - 모든 쿼리에 기본키, 특히 타임스탬프를 전달해 선택도를 높이는 것이 중요하다. 구 SDK 데이터는 백그라운드 작업으로 새 스키마에 채운다.
- 설계에 주는 것:
  - 스팬 단위 로그는 INSERT 만 하는 추가 전용 테이블 하나로 둔다. 시작 행과 종료 행을 UPDATE 로 합치지 말고, 완료 후 한 번 쓰거나 시작과 종료를 별도 행으로 쓴다. 갱신이 없으면 PostgreSQL 에서도 dead tuple 과 autovacuum 부담이 줄어든다.
  - trace, span, LLM 호출을 조인해야 하는 정규화 대신, 행마다 session_id, user_id, trace_id, 페르소나, 라운드 번호 같은 조회 키를 복사해 넣은 넓은 테이블을 쓴다. 토론 3라운드의 페르소나별 호출을 조인 없이 집계할 수 있다.
  - 모든 조회가 시간 범위를 가지도록 created_at 을 필수 컬럼으로 두고 이를 기준으로 월 또는 일 단위 파티션을 나눈다. (created_at, session_id) 복합 인덱스를 둔다. 화면과 API 는 항상 시간 조건을 함께 넘긴다.
  - SSE 스트리밍 중에는 DB 에 쓰지 않고 완료 시점에 합쳐 한 번 쓴다. 필요하면 큐 또는 배치로 비동기 적재해 요청 경로와 분석 쿼리 부하를 분리한다.
  - 분석 쿼리가 운영 DB 를 압박하면 로그를 별도 DB 나 읽기 전용 복제본으로 분리한다. 로그 규모가 커질 때를 대비해 처음부터 로그 테이블을 운영 테이블과 분리하고 파티션 단위 보존(오래된 파티션 DROP)을 둔다.
- 스키마 요소: Events table (wide immutable observations table), trace, span, observations, user ID, session ID, ReplacingMergeTree
- 주의점: 컬럼 이름과 DDL 은 나오지 않고, 대상이 ClickHouse 라 ReplacingMergeTree 나 컬럼형 저장 이야기는 PostgreSQL 에 그대로 옮기기 어렵다. 3배와 20배 수치는 Langfuse 규모(월 수십억 건)의 ClickHouse 실험값이라 우리 규모에서는 확인하지 못했다.

## [A013] MLflow Span Concepts

- 출처: MLflow (Databricks / Linux Foundation project), 2026, https://mlflow.org/docs/latest/genai/concepts/span/
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - Span 은 trace 안의 단계 한 건이다. 트리 구조(parent_id)로 실행 흐름을 나타내며 OpenTelemetry Span 규격과 호환된다. 내보낼 때는 OTLP 형식으로 직렬화된다.
  - Span 필드는 12개다. span_id, trace_id, parent_id(루트는 None), name, start_time_ns, end_time_ns(정수 나노초), status(OK/UNSET/ERROR + 선택적 설명), inputs, outputs, attributes(키-값 dict), events(예외·스택트레이스), links(부모-자식 외 인과 관계).
  - Span 종류는 14개가 미리 정의돼 있다. CHAT_MODEL, CHAIN, AGENT, TOOL, EMBEDDING, RETRIEVER, PARSER, RERANKER, MEMORY, WORKFLOW, TASK, GUARDRAIL, EVALUATOR, UNKNOWN. 사용자 정의 문자열(예 ROUTER)도 허용하며 종류는 대형 trace 에서 검색·필터용이다.
  - RETRIEVER 종류는 출력 형식이 고정이다. 문서 리스트이며 각 항목은 page_content(str)와 metadata(dict)를 갖고, UI·평가가 doc_uri, chunk_id, id 를 찾는다. 바이너리 입출력은 Attachment 로 빼서 참조 URI 로 대체한다.
- 설계에 주는 것:
  - 단계 테이블(spans)은 컬럼을 span_id, trace_id, parent_id(NULL 허용, 루트), name, kind, start_time, end_time, status, status_message 로 둔다. 시각은 나노초 정수 대신 timestamptz 로 두고 duration 은 계산하거나 생성 컬럼으로 만든다. 이 타입 선택은 자료에 없는 우리 판단이다.
  - inputs, outputs, attributes, events 는 jsonb 로 둔다. 종류마다 모양이 달라 고정 컬럼으로 못 만든다. 자주 거르는 값(모델명, 토큰 수, 토론 라운드, 페르소나)만 attributes 에서 꺼내 일반 컬럼이나 GIN 인덱스로 둔다.
  - kind 는 text 컬럼에 CHECK 나 lookup 테이블로 둔다. 14종 중 우리에게 필요한 값은 CHAT_MODEL, EMBEDDING, RETRIEVER, RERANKER, TOOL, AGENT, WORKFLOW, GUARDRAIL 등이다. 토론 3라운드는 WORKFLOW 아래 AGENT 를 자식으로 두고 round 를 attribute 로 둔다. 자료에서 가져온 것은 종류 목록이고 토론 매핑은 우리 설계다.
  - RETRIEVER 의 outputs 는 [{page_content, metadata{doc_uri, chunk_id}}] 형식을 고정한다. 문서 적재의 chunk_id 와 맞춰 두면 검색 근거를 청크 테이블과 조인할 수 있다. 큰 본문은 별도 저장소나 참조로 빼고 jsonb 에는 참조만 둔다는 Attachment 방식도 따를 만하다.
  - 인덱스는 (trace_id, start_time), (parent_id), (kind, start_time), status 부분 인덱스(ERROR 만)를 후보로 둔다. 자료는 종류별 검색·필터가 핵심 사용처라고만 말하고 인덱스는 다루지 않으므로 이 인덱스 후보는 우리 추정이다. 부모-자식 경계를 넘는 인과 관계는 links 처럼 별도 연결 테이블이나 jsonb 로 둔다.
- 스키마 요소: span_id, trace_id, parent_id, name, start_time_ns, end_time_ns, status, inputs, outputs, attributes, events, links, SpanType, CHAT_MODEL, CHAIN, AGENT, TOOL, EMBEDDING, RETRIEVER, PARSER, RERANKER, MEMORY, WORKFLOW, TASK, GUARDRAIL, EVALUATOR, UNKNOWN, page_content, metadata, doc_uri, chunk_id, id, Attachment, SpanEvent, Link
- 주의점: 공식 개념 문서라 데이터 모델 설명만 있고 저장 방식, 인덱스, 파티션, 보존, 수치 같은 운영 내용은 없다. 또 MLflow 는 자체 백엔드와 OTLP 를 전제로 하므로 PostgreSQL 컬럼 타입은 우리가 정해야 한다. SSE 스트리밍 청크와 토론 라운드 구조도 다루지 않는다. 페이지 끝부분(Span Links 이후)은 읽었는지 확실하지 않아 앞 9천 자 위주로 읽었다.

## [A014] MLflow Trace Concepts

- 출처: MLflow Project (LF Projects), 2025, https://mlflow.org/docs/latest/genai/concepts/trace/
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 추적(Trace)은 두 객체로 나뉜다. TraceInfo 는 가벼운 메타데이터(출처, 상태, 총 소요시간, 태그)이고, TraceData 는 단계별 실행을 담은 Span 묶음이다.
  - TraceInfo 는 trace_info 테이블에 trace 하나당 한 행으로 저장되며 인덱스로 효율적으로 조회된다. PostgreSQL 같은 SQL 서버를 쓸 수 있고, UI 목록과 검색에 쓰인다.
  - Span 은 LLM 입력 메시지 전체 이력 등이 들어가 TraceInfo 보다 크다. spans 테이블에 span 하나당 한 행으로 두고 전체 내용을 JSON 으로 직렬화해 저장한다.
  - 이미지·오디오·PDF 같은 바이너리는 DB 밖 아티팩트 저장소의 attachments/ 경로에 파일로 두고, span 에는 mlflow-attachment:// 참조 URI 만 둔다. 3.3.0 이전에는 span 도 아티팩트 저장소(S3 등)에 있었으나, 3.3.0 부터 질의 성능과 트랜잭션 일관성 때문에 DB 로 옮겼다.
- 설계에 주는 것:
  - 요약 테이블과 단계 테이블을 분리한다. 요청 1건당 1행인 요약 테이블(trace_info 유사)과 단계 1건당 1행인 span 테이블로 나눈다. 목록 조회는 요약 테이블만 읽는다.
  - 요약 테이블에는 trace_id, request_time(밀리초), state(OK/ERROR/IN_PROGRESS), execution_duration, request_preview, response_preview(잘라낸 JSON 문자열), client_request_id 를 둔다. 상태·시간 컬럼에 인덱스를 건다.
  - tags(변경 가능)와 trace_metadata(불변)를 구분해 key-value 로 둔다. PostgreSQL 에서는 JSONB 컬럼이나 별도 키-값 테이블로 옮길 수 있고, 검색·필터용 키만 인덱스를 건다. 이 매핑은 자료에 없고 조사자의 추정이다.
  - 단계 테이블은 parent 관계로 트리를 이루고(agent 루트 아래 LLM 호출 2개와 도구 1개 같은 구조), 입출력 본문은 JSON(PostgreSQL 이면 JSONB 추정)에 둔다. 페르소나 3라운드 토론은 라운드와 페르소나를 span 계층으로 표현할 수 있다.
  - 큰 바이너리나 매우 큰 본문은 DB 밖 파일 저장소에 두고 참조 URI 만 행에 둔다. 문서 적재 원본이나 이미지가 해당한다.
- 스키마 요소: TraceInfo, TraceData, trace_info, spans, trace_id, trace_location, request_time, state, TraceState, execution_duration, request_preview, response_preview, client_request_id, trace_metadata, tags, mlflow-attachment://, attachments/
- 주의점: 공식 개념 문서라 인덱스 종류, 파티션, 보존 기간, 쓰기량 같은 실측 수치가 없다. MLflow 는 실험(Experiment) 단위 저장 전제이고, SSE 스트리밍 중 부분 기록이나 보존 정책은 다루지 않는다. 컬럼 타입도 Python dataclass 수준이라 실제 DDL 은 아니다.

## [A015] MLflow tracking store DB models (trace_info, spans, trace_metrics 테이블)

- 출처: MLflow 프로젝트 (Databricks 주도 오픈소스), 2026, https://github.com/mlflow/mlflow/blob/master/mlflow/store/tracking/dbmodels/models.py
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 추적을 3층으로 나눈다. 요청 단위 trace_info, 단계 단위 spans(PK trace_id+span_id, parent_span_id 로 트리), 확장 속성용 key-value 표(trace_tags, trace_request_metadata, trace_metrics, span_metrics, PK 는 id+key).
  - spans 는 전체 내용을 content(Text, JSON)에 통째로 넣고, 자주 걸러내는 값(status, type, start_time_unix_nano, duration_ns, model_name, model_provider, input/output/total_cost)만 별도 컬럼으로 뺀다. duration_ns 는 end-start 의 persisted 생성 컬럼이다.
  - trace_info 에 session_id, trace_name, input/output/total_tokens, cache_read_input_tokens, cache_creation_input_tokens, input/output/total_cost 를 비정규화로 넣어 집계 쿼리를 빠르게 한다. request_preview, response_preview 는 String(1000) 요약만 둔다.
  - 인덱스는 실제 질의 패턴에서 나온다. (experiment_id, timestamp_ms), (timestamp_ms, request_id), (experiment_id, session_id), spans 의 (experiment_id, status, type)와 (experiment_id, type, status) 두 벌, (experiment_id, duration_ns), 그리고 비용이 있는 행만 담는 PostgreSQL 부분 커버링 인덱스 idx_spans_cost_trace_time_cover. 별도로 일 단위 집계 표(sql_trace_metric_daily_rollups, sql_span_cost_daily_rollups)와 재집계 큐(sql_trace_rollup_rebuild_queue)가 있다.
- 설계에 주는 것:
  - 요청 단위 표(예: request_log: id, session_id, started_at, duration_ms, status, request_preview, response_preview, 토큰·비용 합계)와 단계 단위 표(span_log: trace_id, span_id, parent_span_id, type, status, start/end, duration, content jsonb)를 나눈다. LLM 호출, RAG 검색, 문서 적재, 토론 라운드를 모두 span type 으로 표현하면 3라운드 토론의 페르소나 발언도 parent_span_id 트리로 담을 수 있다.
  - span 본문은 JSON 한 칸(PostgreSQL 이면 jsonb)에 통째로 두고, 필터·집계에 쓰는 값만 컬럼으로 승격한다. 후보는 status, type, model_name, model_provider, 토큰·비용, duration. duration 은 PostgreSQL 의 GENERATED ALWAYS AS (end - start) STORED 로 만든다.
  - 서버(게이트웨이, 에이전트)와 사용자 요청 같은 변하는 속성은 (id, key) 복합 PK 의 tags/metadata 표로 빼 스키마 변경 없이 늘린다. 다만 MLflow 는 자주 쓰는 값(session_id, 토큰, 비용)을 trace_info 컬럼으로 다시 승격했으므로, 처음부터 자주 거르는 값은 컬럼으로 둔다.
  - 인덱스는 최근순 조회 (그룹키, 시각)를 기본으로 하고, 상태·타입 필터는 순서를 바꾼 복합 인덱스 두 벌이나 부분 인덱스(비용이 있는 행만)로 만든다. 집계는 일 단위 rollup 표로 분리해 원본 스캔을 피한다.
  - 자료에 파티션과 보존 정책은 없다. 부모 삭제 시 ON DELETE CASCADE 로 spans 와 tags 가 같이 지워지는 구조만 확인된다. 보존과 파티션은 다른 자료로 보완해야 한다. SSE 청크 단위 기록 구조도 자료에 없다.
- 스키마 요소: trace_info, trace_tags, trace_request_metadata, trace_metrics, span_metrics, spans, sql_trace_metric_daily_rollups, sql_span_cost_daily_rollups, sql_assessment_daily_rollups, sql_trace_rollup_rebuild_queue, assessments, request_id, experiment_id, timestamp_ms, execution_time_ms, status, client_request_id, request_preview, response_preview, db_payload_generation, trace_name, session_id, input_tokens, output_tokens, total_tokens, cache_read_input_tokens, cache_creation_input_tokens, input_cost, output_cost, total_cost, trace_id, span_id, parent_span_id, name, type, start_time_unix_nano, end_time_unix_nano, duration_ns, content, model_name, model_provider, key, value, index_trace_info_experiment_id_timestamp_ms, idx_spans_cost_trace_time_cover
- 주의점: MLflow 는 MySQL, MSSQL, SQLite 호환이 목표라 String 길이 제한과 Float 사용 같은 타협이 섞여 있어 PostgreSQL 전용 설계(jsonb, timestamptz, numeric, 파티션)에 그대로 옮기면 안 된다. 실측 수치나 운영 경험은 없고 스키마 정의만 있으며, 파티션·보존·쓰기 방식(배치, 비동기)은 이 파일에서 확인하지 못했다.

## [A016] LangSmith Run (span) data format

- 출처: LangChain (LangSmith 공식 문서), 2026, https://docs.langchain.com/langsmith/run-data-format
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 단계(run) 한 건을 한 행으로 저장한다. 필드는 약 40개이고 식별(id, trace_id, parent_run_id, session_id), 시간(start_time, end_time, first_token_time), 내용(inputs, outputs, extra, events, tags, error, status), 집계(total/prompt/completion_tokens, total/prompt/completion_cost, price_model_id, feedback_stats)로 나뉜다.
  - run_type 은 chain, llm, embedding, prompt, tool, retriever, parser 7종이다. 이 값으로 화면 표시와 유형별 기능을 고른다.
  - dotted_order 는 '<시작시각>Z<run_uuid>' 를 점으로 이어 붙인 정렬용 문자열 한 컬럼이다(예: 20240919T171648521691Z<root>.20240919T171648523407Z<child>). 시각이 앞에 있어 문자열 정렬만으로 트리 순서가 나온다.
  - 불변식 3개가 있다. id 는 dotted_order 마지막 36자와 같고, trace_id 는 첫 UUID 와 같고, parent_run_id 는 뒤에서 두 번째 UUID 와 같다. 즉 부모·루트 컬럼은 dotted_order 에서 파생되는 중복 정보다.
- 설계에 주는 것:
  - 단계 로그를 한 테이블(예: run)에 두고 run_type 컬럼(llm, tool, retriever, embedding, chain 등)으로 구분한다. 토론 라운드, RAG 검색, 문서 적재, LLM 호출을 모두 같은 구조의 행으로 넣고 트리로 묶을 수 있다.
  - 트리는 trace_id(uuid, 요청 1건 단위) + parent_run_id + dotted_order(text)로 표현한다. dotted_order 에 btree 인덱스(또는 trace_id, dotted_order 복합)를 두면 재귀 쿼리 없이 trace_id 로 모아 정렬만 해서 3라운드 토론 트리를 순서대로 읽는다. 다만 이 자료는 인덱스를 명시하지 않았으므로 인덱스는 우리 판단이다.
  - LLM 호출 행에는 prompt_tokens, completion_tokens, total_tokens(integer), prompt_cost, completion_cost, total_cost(numeric), price_model_id 를 컬럼으로 둔다. 비용 집계(기간별, 페르소나별 합계)를 JSON 을 열지 않고 SQL 로 바로 하려면 JSON 안에 넣지 않고 정식 컬럼으로 빼는 편이 맞다.
  - SSE 스트리밍 지연은 start_time, end_time 과 함께 first_token_time(timestamptz, 스트리밍 llm 행에서만 값이 있고 나머지는 null) 한 컬럼으로 잰다. 첫 토큰까지 시간은 first_token_time - start_time 으로 구한다. 스트림 중간 이벤트는 events 배열로 따로 둔다.
  - 본문은 inputs, outputs, extra, events 를 jsonb 로 두고, 크면 inputs_s3_urls, outputs_s3_urls 처럼 외부 저장소 참조로 빼는 구조를 쓴다. 우리는 프롬프트·응답 본문 테이블(또는 컬럼)을 단계 행과 분리하고, 크기가 크면 보존 기간을 따로 두는 쪽을 검토한다. 파티션과 보존 주기는 이 자료에 없다.
- 스키마 요소: id, name, inputs, run_type, start_time, end_time, extra, error, outputs, events, tags, trace_id, dotted_order, status, child_run_ids, direct_child_run_ids, parent_run_ids, feedback_stats, reference_example_id, total_tokens, prompt_tokens, completion_tokens, total_cost, prompt_cost, completion_cost, first_token_time, session_id, in_dataset, parent_run_id, execution_order, serialized, manifest_id, manifest_s3_id, inputs_s3_urls, outputs_s3_urls, price_model_id, app_path, last_queued_at, share_token
- 주의점: 필드 목록과 dotted_order 형식만 다루는 공식 레퍼런스이고 인덱스, 파티션, 보존, 쓰기 방식, 용량 수치는 없다. LangSmith 는 ClickHouse 와 S3 기반 SaaS 라 PostgreSQL 에서는 child_run_ids 같은 배열 컬럼과 S3 참조를 그대로 옮기지 말고 trace_id 조회와 dotted_order 정렬로 대체하는 편이 현실적이다.

## [A017] Helicone's migration from Postgres to ClickHouse for advanced LLM monitoring (SF Meetup Report)

- 출처: Elissa Weve (ClickHouse 블로그), 발표자 Justin Torre (Helicone CEO), 2023, https://clickhouse.com/blog/helicones-migration-from-postgres-to-clickhouse-for-advanced-llm-monitoring
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - Helicone 은 LLM 요청 로그를 처음에 Postgres 에 담았고, 대시보드용 집계 쿼리가 30초 넘게 걸리거나 타임아웃 났다.
  - ClickHouse 로 옮긴 뒤 대시보드 쿼리가 100초 이상에서 0.5초로 줄었다. 발표자는 인덱스를 여러 가지로 시험했는데도 Postgres 에서는 해결하지 못했다고 말했다.
  - 이관 중 Postgres 뷰와 ClickHouse 테이블을 맞추는 일이 가장 어려웠다. Postgres 와 ClickHouse 양쪽에 동시에 쓰는 이중 쓰기로 풀었고, 새 테이블과 뷰에는 자체 오픈소스 도구 pgv2cht 를 썼다.
  - 현재 하루 300만 요청을 처리하고, 오류 수와 활성 사용자 수 같은 지표를 실시간으로 대시보드에 보여 준다. 사용자가 데이터를 동적으로 필터링하고 쪼개 보는 수요가 있다.
- 설계에 주는 것:
  - 요청 원장 테이블(건별 로그)과 대시보드용 집계 테이블을 분리한다. 원본 테이블에 실시간 GROUP BY 를 걸면 데이터가 늘수록 수십 초대로 느려질 수 있다. 집계는 시간 단위(분·시간·일) 롤업 테이블이나 머티리얼라이즈드 뷰로 미리 계산한다.
  - 처음부터 집계 쿼리를 상정해 컬럼을 잡는다. 시각, 사용자 ID, 모델, 상태 코드, 오류 여부 같은 필터·그룹 축은 별도 컬럼으로 두고, JSON 안에 묻지 않는다.
  - 시간 기준 파티셔닝과 시간 범위 인덱스(BRIN 또는 created_at 인덱스)를 처음부터 둔다. 자료는 인덱스를 여러 가지로 시험해도 한계가 있었다고 하므로, 인덱스에만 기대지 말고 롤업으로 푼다.
  - 하루 300만 건 규모가 PostgreSQL 단일 구성의 한계 사례다. 우리는 이보다 훨씬 작을 가능성이 높으므로 PostgreSQL 로 시작하되, 로그 쓰기 지점을 한 곳(로그 기록 함수)으로 모아 두면 나중에 분석 DB 로 이중 쓰기를 붙이기 쉽다.
  - 나중에 저장소를 옮길 가능성을 열어 둔다. 이중 쓰기로 이관한 사례이므로 로그 스키마를 한 모듈에서 정의하고, 뷰·집계 정의를 코드로 관리해 다른 저장소로 재생성할 수 있게 한다.
- 스키마 요소: pgv2cht (Postgres 뷰를 ClickHouse 테이블로 옮기는 오픈소스 도구 이름)
- 주의점: 밋업 발표 요약 글이라 테이블 정의, 컬럼 목록, 인덱스 종류, 데이터량 같은 구체적 스키마는 없고, 수치(30초 초과, 100초에서 0.5초)도 발표자의 구두 진술이라 측정 조건을 알 수 없다. 자료는 ClickHouse 사가 쓴 글이어서 Postgres 에 불리하게 쓰였을 수 있고, 우리 규모에서는 ClickHouse 이관 자체가 필요하지 않을 수 있다.

## [C001] langfuse/langfuse 스키마와 ClickHouse 마이그레이션 (traces, observations, events_full)

- 출처: Langfuse, 2026, https://github.com/langfuse/langfuse
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 초기 설계는 traces(요청 단위)와 observations(그 안의 단계)를 두 테이블로 나눴다. 둘 다 ReplacingMergeTree(event_ts, is_deleted)에 toYYYYMM 월 파티션이고, 같은 id 를 다시 쓰면 event_ts 가 큰 행이 이긴다(upsert 방식).
  - 0039 의 events_full 은 trace 와 observation 을 span 하나로 합친 넓은 단일 테이블이다. trace_name, user_id, session_id, tags, release 를 모든 span 행에 복제해 조인을 없앴다. 컬럼은 약 90개이고 실험·도구호출·계측원(service_name, scope_name) 컬럼까지 같은 행에 있다.
  - PostgreSQL 쪽 schema.prisma 에는 trace/observation/score 테이블이 없다. 그 데이터는 ClickHouse 로 갔고, PostgreSQL 은 설정·계정·에이전트 대화(in_app_agent_*)·감사 로그만 맡는다. 감사 로그는 audit_log_staging 아웃박스(UUIDv7 id, 전달 확인 후 행 삭제, failed_at 과 last_error 로 재시도)를 거쳐 ClickHouse audit_logs 로 간다.
  - in_app_agent_events 는 (project_id, conversation_id, sequence_number)를 기본키로 하고 event JSONB 에 이벤트 본문을 넣는다. in_app_agent_runs 는 status, claimed_at, heartbeat_at, cancel_requested_at, error_code 를 갖고, 대화당 미종료 실행을 하나로 제한하는 부분 유니크 인덱스(WHERE finished_at IS NULL)를 마이그레이션에서 만든다.
- 설계에 주는 것:
  - 우리 규모(서버 2개)에서는 Langfuse 식 trace/observation 분리보다 span 한 테이블이 맞다. 컬럼은 trace_id, span_id, parent_span_id, type, name, start_time, end_time, level, status_message 를 두고, type 으로 LLM 호출·검색·적재·페르소나 발언·토론 라운드를 구분한다.
  - 토론은 trace_id 를 검토 한 건으로 잡고, 라운드와 페르소나는 parent_span_id 계층이나 metadata 로 표현한다. 조회 때 조인하지 않도록 session_id, user_id, trace_name 은 모든 행에 복제하고 인덱스를 건다(Langfuse 는 bloom_filter).
  - LLM 호출 컬럼은 model, model_parameters, usage_details(JSONB, 키는 input/output/total), cost_details(JSONB 또는 numeric(18,12)), completion_start_time(첫 토큰 시각, SSE 지연 측정용), prompt_name, prompt_version 을 따른다. 큰 input/output 은 본문 테이블과 분리하거나 길이 컬럼(input_length, output_length)을 별도로 둔다.
  - PostgreSQL 에서는 start_time 기준 월 단위 RANGE 파티션과 project_id(또는 서비스)+시각 복합 인덱스를 쓴다. 불변 이벤트는 INSERT 만 하고 상태 변경(진행중에서 완료)은 대화 이벤트 테이블에서처럼 run 행 갱신으로 처리한다. ReplacingMergeTree 식 덮어쓰기는 PostgreSQL 에 없으므로 INSERT ... ON CONFLICT DO UPDATE 로 대신한다.
  - 로그 쓰기 실패가 업무를 막지 않게 아웃박스(staging 테이블, 전달 후 삭제, failed_at 과 last_error 로 재시도)를 쓸 수 있다. 에이전트 이벤트 로그는 (conversation_id, sequence_number) 복합 기본키와 JSONB 본문으로 SSE 재생과 순서 보장을 겸할 수 있다.
- 스키마 요소:
  - clickhouse/migrations/canonical/0001_traces.up.sql: traces(id String, timestamp DateTime64(3), name, user_id Nullable(String), metadata Map(LowCardinality(String), String), release, version, project_id, public Bool, bookmarked Bool, tags Array(String), input/output Nullable(String) CODEC(ZSTD(3)), session_id, created_at, updated_at, event_ts DateTime64(3), is_deleted UInt8); INDEX idx_id bloom_filter(0.001), idx_res_metadata_key mapKeys(metadata) bloom_filter(0.01), idx_res_metadata_value; ReplacingMergeTree(event_ts, is_deleted) PARTITION BY toYYYYMM(timestamp) PRIMARY KEY (project_id, toDate(timestamp)) ORDER BY (project_id, toDate(timestamp), id)
  - 0002_observations.up.sql: observations(id, trace_id, project_id, type LowCardinality(String), parent_observation_id Nullable(String), start_time DateTime64(3), end_time, name, metadata Map, level LowCardinality(String), status_message, version, input, output, provided_model_name, internal_model_id, model_parameters, provided_usage_details Map(LowCardinality(String), UInt64), usage_details, provided_cost_details Map(..., Decimal64(12)), cost_details, total_cost Nullable(Decimal64(12)), completion_start_time, prompt_id, prompt_name, prompt_version Nullable(UInt16), created_at, updated_at, event_ts, is_deleted); INDEX idx_id, idx_trace_id, idx_project_id bloom_filter(); ReplacingMergeTree(event_ts, is_deleted) PARTITION BY toYYYYMM(start_time) PRIMARY KEY (project_id, type, toDate(start_time)) ORDER BY (project_id, type, toDate(start_time), id)
  - 0039_create_events_full.up.sql: events_full(project_id, trace_id, span_id, parent_span_id, start_time DateTime64(6), end_time, name, type LowCardinality, environment LowCardinality DEFAULT 'default', version, release, trace_name, user_id, session_id, tags Array(String), level, status_message, completion_start_time, is_app_root Bool, bookmarked, public, prompt_id/name/version, model_id, provided_model_name, model_parameters, provided_usage_details, usage_details, provided_cost_details, cost_details Map(LowCardinality(String), Decimal(18,12)), calculated_input_cost/calculated_output_cost/calculated_total_cost MATERIALIZED, total_cost ALIAS cost_details['total'], tool_definitions Map(String,String), tool_calls Array(String), tool_call_names, input/output String CODEC(ZSTD(3)), input_length/output_length UInt64 MATERIALIZED lengthUTF8, metadata_names Array(String), metadata_values Array(String), experiment_* 계열, source, service_name, service_version, scope_name, scope_version, telemetry_sdk_language/name/version, blob_storage_file_path, event_bytes UInt64, created_at, updated_at, event_ts DateTime64(6), is_deleted UInt8)
  - events_full 인덱스: idx_span_id/idx_trace_id/idx_user_id/idx_session_id bloom_filter(0.01), idx_created_at/idx_updated_at minmax, idx_fts_input_low lower(input) TYPE text(tokenizer = splitByNonAlpha), idx_fts_output_low, idx_fts_metadata_values, idx_fts_metadata_names
  - events_full 엔진: ReplacingMergeTree(event_ts, is_deleted) PARTITION BY toYYYYMM(start_time) PRIMARY KEY (project_id, toStartOfMinute(start_time), xxHash32(trace_id)) ORDER BY (project_id, toStartOfMinute(start_time), xxHash32(trace_id), span_id, start_time) SAMPLE BY xxHash32(trace_id) SETTINGS index_granularity_bytes='64Mi', merge_max_block_size_bytes='64Mi'
  - packages/shared/prisma/schema.prisma: audit_logs(id cuid, created_at, updated_at, type AuditLogRecordType, api_key_id, user_id, org_id, user_org_role, project_id, user_project_role, resource_type, resource_id, action, before String, after String) 인덱스 project_id, api_key_id, user_id, org_id, created_at, updated_at
  - schema.prisma: audit_log_staging(id Uuid UUIDv7, created_at, payload Json, failed_at, last_error), ClickHouse 전달 후 행 삭제하는 아웃박스
  - schema.prisma: in_app_agent_conversations(@@id([id, projectId]), title, visibility_scope, provider_session_id, deleted_at, always_allowed_tools String[]; index (project_id, created_by_user_id, deleted_at, updated_at, id))
  - schema.prisma: in_app_agent_events(project_id, conversation_id, run_id, sequence_number Int, type String, event JsonB, created_at; @@id([projectId, conversationId, sequenceNumber]); index (project_id, run_id); 외래 키 (conversation_id, project_id)와 (run_id, project_id) onDelete Cascade)
  - schema.prisma: in_app_agent_runs(id, project_id, conversation_id, triggered_by_user_id, model, mcp_api_key_id, error_code, error_message, status, request Json, claimed_at, heartbeat_at, cancel_requested_at, finished_at, created_at, updated_at; index (project_id, conversation_id, created_at); 부분 유니크 in_app_agent_runs_active_conversation_key WHERE finished_at IS NULL)
- 주의점: Langfuse 의 trace/observation/score 본 테이블은 PostgreSQL 이 아니라 ClickHouse(컬럼 저장, ReplacingMergeTree, bloom_filter 등)에 있어 파티션과 인덱스 문법을 PostgreSQL 로 그대로 옮길 수 없다. 이번에 읽은 것은 main 브랜치 파일이며 0001 에서 0039 사이 중간 마이그레이션과 score 테이블은 읽지 못했고, 합친 이유에 대한 설명 문서(RFC)와 성능 수치도 확인하지 못했다.

## [C002] Arize-ai/phoenix src/phoenix/db/models.py

- 출처: Arize AI, 2026, https://github.com/Arize-ai/phoenix
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - traces, spans 는 정규화한 계층 구조다. projects, project_sessions, traces, spans 순으로 외래 키가 걸리고 모두 ON DELETE CASCADE 다. spans 는 trace_rowid(내부 정수 FK)와 span_id, parent_id(문자열)를 함께 가진다.
  - spans 는 핵심 필드만 컬럼으로 두고 나머지는 attributes(JSON)와 events(JSON)에 넣는다. 컬럼은 name, span_kind, start_time, end_time, status_code, status_message, llm_token_count_prompt, llm_token_count_completion 이다. status_code 에는 CHECK('OK','ERROR','UNSET')가 있다. input/output/model 이름은 컬럼이 아니라 attributes 에서 꺼낸다.
  - 자주 쓰는 JSON 키는 부분 표현식 인덱스로 올렸다. ix_spans_session_id 는 attributes['session']['id'], ix_spans_user_id 는 attributes['user']['id'] 이고 둘 다 IS NOT NULL 조건이 붙는다. 부모 합계는 컬럼으로 미리 저장한다(cumulative_error_count, cumulative_llm_token_count_prompt, cumulative_llm_token_count_completion).
  - 비용은 별도 테이블이다. span_costs(span 당 1행, 합계)와 span_cost_details(token_type, is_prompt 별 행, UNIQUE(span_cost_id, token_type, is_prompt))로 나눴다. 로그 테이블 experiment_logs 는 occurred_at, category, level, message, detail(JSON)을 가지고, level='ERROR' 만 담는 부분 인덱스를 둔다. TASK, EVAL 하위 테이블은 복합 FK(category, id)로 묶는다. 보존은 project_trace_retention_policies(cron_expression, rule)로 프로젝트마다 지정한다.
- 설계에 주는 것:
  - 요청 단위(trace), 단계 단위(span), 토론 세션 단위를 3계층으로 나눈다. 이 모델을 따르면 SSE 한 번이 trace 1행, LLM 호출·RAG 검색·페르소나 발언·라운드가 span 행이 된다. 토론 전체는 project_sessions 와 같은 session 테이블로 묶는다. 이 매핑은 자료에 없고 조사자가 옮긴 제안이다.
  - 자주 거르고 집계하는 값만 컬럼으로 뽑는다(start_time, end_time, status, span_kind, 토큰 수 2개). 나머지는 JSONB attributes 에 두고, 세션 ID·사용자 ID 처럼 자주 찾는 키만 부분 표현식 인덱스로 올린다. 컬럼을 늘리는 마이그레이션 없이 새 필드를 받을 수 있다.
  - 시간 인덱스는 (project_rowid, start_time DESC) 같은 복합 인덱스다. 최신순 조회를 위해 DESC 로 만든다. 우리는 service/agent 구분 컬럼 + start_time DESC 로 옮길 수 있다.
  - 오류 조회용으로 level='ERROR' 만 걸리는 부분 인덱스를 둔다. 한 번 놓친 FK 인덱스도 주의점이다. 이 코드 주석은 CASCADE 삭제 때 FK 컬럼에 인덱스가 없으면 행마다 전체 스캔이 난다고 명시한다. 그래서 CASCADE 걸린 FK 컬럼에는 모두 인덱스를 둔다.
  - 토큰·비용은 span 행에서 분리해 span_costs(합계)와 span_cost_details(종류별) 2단으로 둔다. 요금표 변경에도 과거 비용이 고정된다. 보존은 파티션 없이 정책 테이블(cron + rule)이 주기적으로 지우는 방식이다. 우리는 시간 파티션을 쓰면 DROP PARTITION 으로 더 싸게 지울 수 있다는 점이 다르다.
- 스키마 요소:
  - src/phoenix/db/models.py:732 project_trace_retention_policies(id, name, cron_expression, rule)
  - src/phoenix/db/models.py:744 projects(id, name UNIQUE, description, created_at, updated_at, trace_retention_policy_id FK ON DELETE SET NULL, index)
  - src/phoenix/db/models.py:784 project_sessions(id, session_id String UNIQUE, project_id FK CASCADE, start_time, end_time); Index ix_project_sessions_project_id_start_time (project_id, start_time DESC); Index ix_project_sessions_project_id_end_time (project_id, end_time DESC)
  - src/phoenix/db/models.py:814 traces(id, project_rowid FK projects.id CASCADE, trace_id UNIQUE, project_session_rowid FK CASCADE index, start_time, end_time); Index ix_traces_project_rowid_start_time (project_rowid, start_time DESC)
  - src/phoenix/db/models.py:874 spans(id, trace_rowid FK traces.id CASCADE index, span_id UNIQUE, parent_id index, name, span_kind, start_time index, end_time, attributes JSON, events JSON, status_code CHECK IN ('OK','ERROR','UNSET'), status_message, cumulative_error_count, cumulative_llm_token_count_prompt, cumulative_llm_token_count_completion, llm_token_count_prompt, llm_token_count_completion)
  - src/phoenix/db/models.py spans 인덱스 ix_spans_session_id: attributes['session']['id'] 부분 표현식 인덱스 WHERE IS NOT NULL; ix_spans_user_id: attributes['user']['id'] 동일 형태
  - src/phoenix/db/models.py:2950 span_costs(span_rowid FK CASCADE index, trace_rowid FK CASCADE index, span_start_time index, model_id FK RESTRICT, total_cost, total_tokens, prompt_cost, prompt_tokens, completion_cost, completion_tokens); Index ix_span_costs_model_id_span_start_time (model_id, span_start_time)
  - src/phoenix/db/models.py:3066 span_cost_details(span_cost_id FK CASCADE, token_type index, is_prompt, cost, tokens, cost_per_token); UNIQUE(span_cost_id, token_type, is_prompt)
  - src/phoenix/db/models.py:2099 experiment_logs(experiment_id FK experiment_jobs.id CASCADE index, occurred_at server_default now, category CHECK IN ('TASK','EVAL','EXPERIMENT'), level CHECK IN ('ERROR','WARN','INFO'), message, detail JSON); UNIQUE(category, id); Index ix_experiment_logs_experiment_id_occurred_at_errors (experiment_id, occurred_at DESC) WHERE level='ERROR'
  - src/phoenix/db/models.py:2146 experiment_task_logs(id, category='TASK', dataset_example_id FK CASCADE index, repetition_number); 복합 FK (category,id) -> experiment_logs
  - src/phoenix/db/models.py:2176 experiment_eval_logs(id, category='EVAL', experiment_run_id FK CASCADE index, dataset_evaluator_id FK CASCADE index)
  - src/phoenix/db/models.py:2817 prompt_versions(prompt_id FK CASCADE index, description, user_id FK SET NULL, custom_provider_id, template_type CHECK ('CHAT','STR'), template_format CHECK, template, invocation_parameters ...)
  - src/phoenix/db/models.py:3494 agent_sessions(project_name, user_id, title, model_provider, model_name, created_at, updated_at, is_ephemeral, heartbeat_at); 3554 agent_session_messages(agent_session_id, message, message_id, is_compaction_message, created_at, updated_at)
- 주의점: Phoenix 는 SQLite 와 PostgreSQL 겸용이라 파티션, JSONB 전용 기능, 타임스탬프 정밀도를 쓰지 않고, 보존도 파티션 DROP 이 아니라 정책 기반 삭제다. cf03bd6bae1d_init.py 마이그레이션은 열어 보지 않았고 models.py 의 모델 정의만 읽었다. 인덱스와 컬럼 목록은 main 브랜치 현재 상태 기준이며, 질문에 있던 줄 번호(815, 874)와 거의 맞지만 정확히 같지는 않다.

## [C003] mlflow/mlflow 추적(trace) 관계형 스키마

- 출처: MLflow 프로젝트(Databricks 주도 오픈소스), 2026, https://github.com/mlflow/mlflow
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 추적 요약(trace_info)과 단계 상세(spans)를 분리한다. trace_info 는 request_id(String 50) PK, timestamp_ms·execution_time_ms(BigInteger), status(String 50, DB 제약 없음)를 갖는다. 태그와 메타데이터는 별도 key/value 표(trace_tags, trace_request_metadata, PK request_id+key, value String 8000)다.
  - spans 는 PK (trace_id, span_id)에 상세 전체를 content(Text, MySQL 은 LONGTEXT) 한 컬럼에 JSON 으로 넣는다. 필터에 쓰는 name, type, status, start_time_unix_nano, end_time_unix_nano, parent_span_id 만 컬럼으로 뺀다. duration_ns 는 end-start 로 계산해 저장하는 generated column 이다.
  - 스키마는 점진적으로 커졌다. 최초 trace_info 는 5개 컬럼뿐이었고, 이후 request_preview·response_preview(String 1000), session_id, input/output/total_tokens, input/output/total_cost 같은 분석용 반정규화 컬럼이 추가됐다. spans 에도 input_cost, output_cost, total_cost, model_name, model_provider 가 추가됐다.
  - 수치는 trace_metrics(request_id,key,value Float)와 span_metrics(trace_id,span_id,key,value)의 key/value 표로 두고, 평가는 assessments(assessment_id PK, trace_id FK, name, assessment_type, value Text, source_type, rationale, valid 등)로 분리한다. 집계용 일별 rollup 표(sql_trace_metric_daily_rollups 등)와 rollup 재계산 큐 표(sql_trace_rollup_rebuild_queue)도 별도로 둔다.
- 설계에 주는 것:
  - 요청 한 건 단위 요약 표(예: llm_request_log)와 단계 단위 상세 표(spans)를 나누고 FK 는 ON DELETE CASCADE 로 건다. 에이전트 서버의 토론 3라운드·페르소나 호출·RAG 검색은 span 한 행씩, 트레이스 ID 로 묶으면 된다.
  - 상세 payload 는 content 컬럼 하나에 넣는다. PostgreSQL 이면 JSONB 로 두고, 자주 거르는 값(type, status, start_time, duration, model_name, provider)만 컬럼으로 뺀다. duration 은 GENERATED ALWAYS AS (end - start) STORED 로 둔다.
  - 인덱스는 mlflow 를 따라 (experiment_id, timestamp), (experiment_id, status, type), (experiment_id, type, status), (experiment_id, duration)처럼 가장 앞 컬럼(우리 경우 서비스 또는 세션)을 고정한 복합 인덱스로 둔다. 비용 컬럼은 PostgreSQL 의 부분 인덱스(WHERE cost IS NOT NULL)와 INCLUDE 커버링 인덱스로 처리한다.
  - 토큰, 비용, session_id, 모델명처럼 목록 화면과 집계에 쓰는 값은 요약 표에 반정규화 컬럼으로 둔다. 처음에는 최소 컬럼으로 시작하고 필요할 때 마이그레이션으로 추가해도 된다. mlflow 가 실제로 그렇게 진화했다.
  - 태그·메타데이터는 (request_id, key) PK 의 key/value 표로 두면 컬럼 추가 없이 확장된다. 단 값 검색이 잦은 항목은 컬럼으로 승격한다. 일별 rollup 표와 재계산 큐를 따로 두면 대시보드 집계가 원본 span 스캔을 피한다. LLM 판정이나 토론 결과 평가는 assessments 처럼 별도 표로 분리한다.
- 스키마 요소:
  - mlflow/store/tracking/dbmodels/models.py: trace_info(request_id String(50) PK trace_info_pk, experiment_id Integer FK experiments.experiment_id ON DELETE CASCADE, timestamp_ms BigInteger, execution_time_ms BigInteger, status String(50), client_request_id String(50), request_preview String(1000), response_preview String(1000), trace_name, session_id, input_tokens, output_tokens, total_tokens, cache_read_input_tokens, cache_creation_input_tokens, input_cost/output_cost/total_cost Float(53))
  - trace_info 인덱스: index_trace_info_experiment_id_timestamp_ms(experiment_id, timestamp_ms), index_trace_info_timestamp_ms_request_id, index_trace_info_experiment_id_session_id
  - trace_tags(request_id FK trace_info CASCADE, key String(250), value String(8000), PK trace_tag_pk(request_id,key), Index request_id)
  - trace_request_metadata(request_id FK CASCADE, key String(250), value String(8000), PK trace_request_metadata_pk(request_id,key))
  - trace_metrics(request_id FK, key String(250), value Float(53), PK trace_metrics_pk)
  - spans(trace_id, experiment_id, span_id, parent_span_id, name Text, type String(500), status String(50), start_time_unix_nano BigInteger, end_time_unix_nano BigInteger, duration_ns Computed persisted, content Text/LONGTEXT, input_cost, output_cost, total_cost, model_name String(500), model_provider String(500); PK spans_pk(trace_id,span_id); FK fk_spans_trace_id CASCADE)
  - spans 인덱스: index_spans_experiment_id_start_time, index_spans_experiment_id_status_type, index_spans_experiment_id_type_status, index_spans_experiment_id_duration, idx_spans_cost_trace_time_cover 와 idx_spans_cost_exp_time_cover (postgresql_include 비용·모델 컬럼, postgresql_where 비용 NOT NULL)
  - span_metrics(trace_id, span_id, key, value Float(53); PK span_metrics_pk(trace_id,span_id,key); 복합 FK fk_span_metrics_span -> spans CASCADE; index_span_metrics_trace_id_span_id)
  - assessments(assessment_id String(50) PK assessments_pkey, trace_id FK trace_info, name, assessment_type, value Text, error, created_timestamp, last_updated_timestamp, experiment_id, trace_timestamp_ms, aggregate_value, is_numeric_value, source_type, source_id, run_id, span_id, rationale, overrides, valid, assessment_metadata; 인덱스 trace_id+created_timestamp, experiment_id+name+valid 등)
  - sql_trace_metric_daily_rollups, sql_span_cost_daily_rollups, sql_assessment_daily_rollups, sql_trace_rollup_rebuild_queue
  - 마이그레이션 867495a8f9d4_add_trace_tables.py: 최초 trace_info 는 request_id, experiment_id, timestamp_ms, execution_time_ms, status 5개 컬럼, trace_tags 와 trace_request_metadata 생성. a1b2c3d4e5f6_add_spans_table.py: spans 생성(초기 인덱스 experiment_id, experiment_id+status+type, experiment_id+type+status, experiment_id+duration_ns)
- 주의점: mlflow 는 SQLite, MySQL, MSSQL, PostgreSQL 을 모두 지원해야 해서 Text, String(500), LONGTEXT 같은 호환 타협이 많다. PostgreSQL 전용인 우리는 JSONB, timestamptz, 파티션을 쓸 수 있는데 mlflow 모델에는 파티션과 보존 정책 컬럼이 없고, 실험 중심(experiment_id) 구조라 서비스·세션 단위로 바꿔야 한다. 성능 수치는 이 자료에 없다.

## [C004] BerriAI/litellm litellm/proxy/schema.prisma (SpendLogs, ErrorLogs, DailyUserSpend)

- 출처: BerriAI (LiteLLM), 2026, https://github.com/BerriAI/litellm
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - LiteLLM_SpendLogs 는 LLM 호출 1건당 1행이다. 기본키는 request_id 이고, 토큰 3종(prompt_tokens, completion_tokens, total_tokens), spend(Float), 시각 3종(startTime, endTime, completionStartTime), request_duration_ms 를 가진다.
  - SpendLogs 에는 호출 식별 컬럼(model, model_id, model_group, custom_llm_provider, api_base)과 귀속 컬럼(api_key 해시, user, team_id, organization_id, end_user, session_id)이 분리돼 있고, 가변 정보는 metadata, request_tags, messages, response, proxy_server_request 의 Json 컬럼에 둔다.
  - 오류는 LiteLLM_ErrorLogs 별도 테이블에 둔다. exception_type, exception_string, status_code 와 request_kwargs(Json)가 있고 인덱스는 없다. SpendLogs 의 status 컬럼은 문자열이다.
  - LiteLLM_DailyUserSpend 는 (user_id, date, api_key, model, custom_llm_provider, mcp_namespaced_tool_name, endpoint) 단위 unique 일별 집계다. api_requests, successful_requests, failed_requests, total_response_time_ms, timed_requests 를 BigInt 카운터로 누적하고, date 는 String 이다. 키를 뺀 LiteLLM_DailyGlobalSpend 롤업도 있다.
- 설계에 주는 것:
  - 호출 로그는 원본 한 행(llm_call)과 일별 집계 테이블을 나눈다. 집계는 (일자, 호출자, 모델, 엔드포인트) unique 키로 upsert 하며 요청수, 성공수, 실패수, 응답시간 합계를 BigInt 로 누적한다.
  - 호출 행에 prompt/completion/total 토큰, 비용, startTime, endTime, completionStartTime(첫 토큰 시각)을 둔다. 우리는 SSE 이므로 첫 토큰까지 지연(TTFT)을 이 컬럼으로 잰다. 비용은 Float 보다 numeric 을 권한다.
  - session_id, 호출 id(litellm_call_id), 요청 id 를 각각 인덱스한다. 3라운드 토론과 RAG 호출을 session_id(또는 run_id)로 묶어 한 검토 절차를 재구성한다. 시간 조회용 (startTime)과 (api_key, startTime) 복합 인덱스를 둔다.
  - 오류는 별도 테이블로 분리하되 모델과 api_base, 예외 유형, 상태 코드를 컬럼으로 두고 요청 본문은 Json 으로 둔다. LiteLLM 의 ErrorLogs 는 인덱스가 없으므로 우리는 시각과 예외 유형에 인덱스를 추가한다.
  - 자주 필터하는 값(모델, 제공자, 세션, 사용자)은 정규 컬럼으로, 가변 정보와 본문(messages, response)은 jsonb 로 둔다. 본문은 크므로 별도 테이블이나 보존 기간 분리를 검토한다. LiteLLM 은 파티션을 쓰지 않으므로 우리는 startTime 기준 월 파티션을 추가한다.
- 스키마 요소:
  - litellm/proxy/schema.prisma:956 model LiteLLM_SpendLogs { request_id String @id; call_type; api_key; spend Float; total_tokens/prompt_tokens/completion_tokens Int; startTime/endTime DateTime; request_duration_ms Int?; completionStartTime DateTime?; model; model_id; model_group; custom_llm_provider; api_base; user; metadata Json; cache_hit; cache_key; request_tags Json; team_id; organization_id; end_user; requester_ip_address; messages Json; response Json; session_id; status; mcp_namespaced_tool_name; agent_id; proxy_server_request Json; litellm_call_id; created_at; updated_at }
  - SpendLogs 인덱스: @@index([startTime]), @@index([startTime, request_id]), @@index([end_user]), @@index([session_id]), @@index([litellm_call_id]), @@index([api_key, startTime])
  - litellm/proxy/schema.prisma:1015 model LiteLLM_ErrorLogs { request_id String @id @default(uuid()); startTime; endTime; api_base; model_group; litellm_model_name; model_id; request_kwargs Json; exception_type; exception_string; status_code }
  - litellm/proxy/schema.prisma LiteLLM_AuditLog { id; updated_at; changed_by; changed_by_api_key; action; table_name; object_id; before_value Json?; updated_values Json? }
  - litellm/proxy/schema.prisma:1103 model LiteLLM_DailyUserSpend { id; user_id; date String; api_key; model; model_group; custom_llm_provider; mcp_namespaced_tool_name; endpoint; prompt_tokens/completion_tokens/cache_read_input_tokens/cache_creation_input_tokens BigInt; spend Float; api_requests/successful_requests/failed_requests/total_response_time_ms/timed_requests BigInt }
  - DailyUserSpend 제약: @@unique([user_id, date, api_key, model, custom_llm_provider, mcp_namespaced_tool_name, endpoint]); 인덱스 date, (user_id,date), api_key, (api_key,date), model, mcp_namespaced_tool_name, endpoint
  - LiteLLM_DailyGlobalSpend (키 없는 일별 롤업), LiteLLM_BudgetWindowSpend (@@id entity_type, entity_id, window_duration)
- 주의점: Prisma 스키마라 파티션이나 보존 정책, 쓰기 배치 방식은 이 파일에서 확인되지 않았고, 외래 키도 SpendLogs 와 ErrorLogs 에는 없다. 게이트웨이 프록시 구조라 우리의 RAG 와 다중 페르소나 토론 같은 상위 단계 이벤트는 다루지 않는다.

## [C005] Helicone clickhouse/migrations: request_response_rmt 테이블 스키마와 열 추가 이력

- 출처: Helicone, 2024, https://github.com/Helicone/helicone
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - schema_41 은 요청·응답·토큰·지연·모델·프로바이더·사용자·조직을 한 행에 담는 request_response_rmt 를 ReplacingMergeTree(updated_at)로 만든다. 같은 키로 다시 쓰면 updated_at 이 큰 행이 남는다.
  - 파티션은 toYYYYMM(request_created_at)(월 단위)이고, 정렬키 겸 기본키는 (organization_id, provider, model, user_id, request_created_at, request_id)이다.
  - request_body 와 response_body 열에만 TTL 이 걸려 있다(request_created_at + 3개월). 본문은 3개월 뒤 비워지고 토큰·지연·비용 같은 메타 열은 남는다.
  - schema_52 는 cost UInt64 DEFAULT 0 을, schema_59 는 prompt_id, prompt_version(String DEFAULT '')을 ALTER TABLE ADD COLUMN 으로 덧붙였다. 호출 로그는 비용·프롬프트 버전 열이 나중에 늘어난다.
- 설계에 주는 것:
  - 호출 로그 한 행에 request_id(UUID), 시각, 모델, 프로바이더, 상태, prompt_tokens, completion_tokens, latency, time_to_first_token 을 두는 구성이 검증된 형태다. SSE 응답이므로 time_to_first_token 열을 처음부터 넣는다.
  - 본문(request_body, response_body)은 메타 열과 분리해 보존 기간을 짧게 가져간다. PostgreSQL 에서는 본문을 별도 테이블이나 TOAST 열로 두고 월 파티션 단위로 DROP 하거나 NULL 로 갱신하는 방식으로 옮긴다.
  - 나중에 늘어날 열(cost, prompt_id, prompt_version)은 DEFAULT 가 있는 ADD COLUMN 으로 처리됐다. PostgreSQL 에서도 NOT NULL DEFAULT 로 추가하면 되고, 가변 속성은 properties 같은 Map 열을 jsonb 로 두어 열 추가 횟수를 줄인다.
  - 월 단위 RANGE 파티션(request_created_at)을 쓰고, 조직(테넌트) id 를 인덱스 맨 앞에 둔다. 이 저장소의 정렬키 순서는 organization_id, provider, model, user_id, 시각, request_id 이다.
  - ReplacingMergeTree(updated_at)는 스트리밍 중 먼저 쓰고 나중에 갱신하는 흐름에 맞는다. PostgreSQL 에서는 request_id 를 기본키로 두고 INSERT 후 응답 완료 시 UPDATE 하거나 ON CONFLICT DO UPDATE 로 옮긴다.
- 스키마 요소:
  - clickhouse/migrations/schema_41_request_response_replacing_merge_tree.sql: 테이블 default.request_response_rmt
  - 열: response_id Nullable(UUID), response_created_at Nullable(DateTime64(3)), latency Nullable(Int64), status Int64, completion_tokens Nullable(Int64), prompt_tokens Nullable(Int64)
  - 열: model LowCardinality(String) CODEC(ZSTD(1)), request_id UUID, request_created_at DateTime64(3), user_id LowCardinality(String), organization_id UUID, proxy_key_id Nullable(UUID), threat Nullable(Bool)
  - 열: time_to_first_token Nullable(Int64), provider LowCardinality(String), target_url Nullable(String), country_code Nullable(String)
  - 열: properties Map(LowCardinality(String), String), scores Map(LowCardinality(String), Int64), assets Array(String), updated_at DateTime64(3, 'UTC') DEFAULT now()
  - 열: request_body String DEFAULT '' TTL toDateTime(request_created_at) + toIntervalMonth(3), response_body String DEFAULT '' (같은 TTL)
  - INDEX: idx_properties_key/idx_properties_value (mapKeys/mapValues(properties) bloom_filter(0.01) GRANULARITY 1), idx_scores_key/idx_scores_value (같은 방식), idx_request_body_bloom/idx_response_body_bloom (ngrambf_v1(4, 1024, 1, 0) GRANULARITY 1)
  - ENGINE = ReplacingMergeTree(updated_at); PARTITION BY toYYYYMM(request_created_at); PRIMARY KEY 와 ORDER BY (organization_id, provider, model, user_id, request_created_at, request_id)
  - clickhouse/migrations/schema_52_add_cost_to_request_response_rmt.sql: ALTER TABLE request_response_rmt ADD COLUMN cost UInt64 DEFAULT 0 AFTER response_body
  - clickhouse/migrations/schema_59_prompt_column.sql: ADD COLUMN prompt_id String DEFAULT '' AFTER cost, ADD COLUMN prompt_version String DEFAULT '' AFTER prompt_id
- 주의점: ClickHouse(열 지향, MergeTree) 전용 문법이라 PostgreSQL 에 그대로 옮길 수 없다. LowCardinality, TTL 열 단위 삭제, bloom 인덱스는 대응 기능이 없어 파티션 DROP, jsonb, GIN 등으로 바꿔야 한다. 비용 단위와 세션 열은 이 세 파일에 없어 확인하지 못했다.

## [C006] comet-ml/opik analytics 마이그레이션 (traces/spans 스키마 진화)

- 출처: Comet (comet-ml/opik), 2024-2025, https://github.com/comet-ml/opik
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - LLM 추적을 traces(최상위 요청)와 spans(내부 단계, parent_span_id 로 트리) 두 테이블로 나누고, spans.type 을 Enum8(unknown, general, tool, llm)로 둔다. 1번 스크립트에 처음부터 있었다.
  - 초기 스키마는 input/output/metadata 를 String(JSON 문자열), usage 를 Map(String, Int32), tags 를 Array(String)로 둔다. 모델·오류·스레드 같은 필드는 나중에 전용 컬럼으로 추가했다.
  - 컬럼 추가 순서: 000001 created_by/last_updated_by, 000007 spans 에 model/provider/total_estimated_cost(Decimal64(8))/total_estimated_cost_version, 000008 spans·traces 에 error_info String, 000014 traces 에 thread_id String.
  - ReplacingMergeTree(last_updated_at)로 같은 id 를 다시 쓰면 최신 행만 남기는 upsert 방식이다. ORDER BY 는 (workspace_id, project_id, trace_id, parent_span_id, id) 등 테넌트와 프로젝트가 앞에 온다.
- 설계에 주는 것:
  - traces(요청 1건)와 spans(LLM 호출, 도구 호출, RAG 검색, 토론 라운드별 페르소나 발언)를 나누고 span 에 parent_span_id 와 type enum 을 둔다. PostgreSQL 에서는 enum 대신 text + CHECK 를 권한다.
  - model, provider, 비용, 비용 계산 버전(total_estimated_cost_version)은 처음부터 전용 컬럼으로 둔다. opik 은 나중에 ALTER 로 추가해야 했다. 토큰 수는 usage 를 JSONB 로 두거나 prompt/completion 컬럼으로 분리한다.
  - error_info 는 traces 와 spans 양쪽에 둔다. 성공과 실패를 같은 테이블에서 보려면 오류 컬럼이 비어 있는 행이 정상이어야 한다. PostgreSQL 에서는 JSONB 가 적합하다.
  - thread_id 는 대화 단위 묶음이다. 우리는 토론 세션 id 또는 대화 id 컬럼을 traces 에 처음부터 넣고 인덱스를 건다.
  - workspace_id 와 project_id 를 정렬 키 앞에 두는 방식은 멀티테넌트 조회가 전제다. 우리는 서비스(게이트웨이, 에이전트)와 시작 시각 순으로 (service, started_at) 인덱스를 잡고, 쓰기는 비동기 INSERT, 수정은 last_updated_at 기준 upsert 로 한다.
- 스키마 요소:
  - spans (000001_init_script.sql): id FixedString(36), workspace_id String, project_id FixedString(36), trace_id FixedString(36), parent_span_id String DEFAULT '', name String, type Enum8('unknown'=0,'general'=1,'tool'=2,'llm'=3), start_time DateTime64(9,'UTC'), end_time Nullable(DateTime64(9,'UTC')), input String, output String, metadata String, tags Array(String), usage Map(String, Int32), created_at, last_updated_at; ENGINE ReplacingMergeTree(last_updated_at) ORDER BY (workspace_id, project_id, trace_id, parent_span_id, id)
  - traces (000001): id, workspace_id, project_id, name, start_time, end_time, input, output, metadata, tags, created_at, last_updated_at; ReplacingMergeTree(last_updated_at) ORDER BY (workspace_id, project_id, id)
  - feedback_scores (000001): entity_id, entity_type Enum('unknown','span','trace'), project_id, workspace_id, name, category_name, value Decimal32(4), reason, source Enum8('sdk','ui'); ORDER BY (workspace_id, project_id, entity_type, entity_id, name)
  - dataset_items, experiments, experiment_items (000001): 평가용 테이블, experiment_items 는 trace_id 와 dataset_item_id 로 traces 를 참조
  - 000001: created_by String DEFAULT '', last_updated_by String DEFAULT '' 를 spans, traces 등에 ALTER 로 추가
  - 000007_add_model_to_spans.sql: spans.model String DEFAULT '', provider String DEFAULT '', total_estimated_cost Decimal64(8), total_estimated_cost_version String DEFAULT ''
  - 000008_add_error_info_to_spans_and_traces.sql: spans.error_info String DEFAULT '', traces.error_info String DEFAULT ''
  - 000014_add_thread_id_to_traces.sql: traces.thread_id String
- 주의점: 저장소가 ClickHouse(ReplacingMergeTree, FixedString, Enum8)용이라 PostgreSQL 에는 타입과 upsert 방식을 바꿔 옮겨야 한다. 마이그레이션 4개만 읽었고 각 컬럼을 추가한 이유는 파일에 적혀 있지 않아 컬럼 순서에서 추정한 것이다.
