# 로그·추적 일반 원리: 조사 기록

종류별 건수: 논문 6건, 글 16건, 코드 저장소 6건, 합계 28건

## [P025] Dapper, a Large-Scale Distributed Systems Tracing Infrastructure

- 출처: Sigelman 외, Google, 2010, https://research.google/pubs/dapper-a-large-scale-distributed-systems-tracing-infrastructure/
- 종류: 논문
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 데이터 모델은 trace tree, span, annotation 셋이다. 모든 span 이 공통 trace id 를 갖고, span id 와 parent id 로 인과 트리를 복원한다. parent id 가 없는 span 이 root span 이다. id 는 확률적으로 유일한 64비트 정수다. span 은 사람이 읽는 이름, 시작·종료 시각, RPC 타이밍, 0개 이상의 주석(annotation)을 가진다. 주석은 시각이 붙은 텍스트와 key-value 맵 두 종류다.
  - 수집은 3단계로 비동기(out-of-band)다. 로컬 로그 파일에 쓰고, 데몬이 끌어가고, Bigtable 에 적재한다. 한 trace 가 한 row 이고 span 하나가 컬럼 하나다. 수집 지연은 중앙값 15초 미만, 98백분위는 약 75% 시간에 2분 미만이고 나머지 25%는 수 시간까지 늘어난다. 응답 헤더에 실어 보내는 in-band 방식은 응답(10KB 미만)보다 trace 가 커질 수 있고 완전 중첩 호출을 가정해야 해서 피했다.
  - 오버헤드 실측이 있다. root span 생성·소멸 204ns, 비root 176ns, 샘플링되지 않은 주석 9ns, 샘플된 문자열 주석 40ns(2.2GHz 서버). 웹검색 클러스터에서 전수(1/1) 추적은 지연 +16.3%, 처리량 -1.48%였고 1/16 이하는 실험 오차 안이었다. 데몬 CPU 는 코어 1개의 0.3% 이하, span 평균 426바이트, 네트워크 비중 0.01% 미만이다.
  - 샘플링은 두 겹이다. 앱에서 1/1024 균일 확률로 시작해 초당 목표 trace 수로 조절하는 적응형으로 옮기는 중이고, 실제 쓴 샘플링 확률을 trace 와 함께 기록한다. 수집 단계에서는 trace id 를 0~1 스칼라로 해시해 계수보다 작으면 보관하므로 trace 전체가 살거나 버려진다. 하루 1TB 이상 적재, 보존 최소 2주 요구, 인덱스는 service name, host, timestamp 순 복합 하나이며 저장 크기가 본 데이터보다 26% 작을 뿐이라 비쌌다. 주석 70% span, 90% trace 에 하나 이상 있다. payload 는 저장하지 않고 앱이 옵트인한 주석만 남긴다.
- 설계에 주는 것:
  - 키 컬럼: 게이트웨이와 에이전트 서버가 같은 trace_id, span_id, parent_span_id 를 쓰는 span 테이블 하나를 둔다. 게이트웨이가 만든 trace_id 를 HTTP 헤더로 에이전트에 넘긴다. parent_span_id 가 NULL 이면 root 다. Dapper 는 64비트 정수였지만 우리는 uuid 또는 16바이트 hex 를 쓰면 된다. 토론 3라운드·페르소나·LLM 호출·RAG 검색은 각각 자식 span 으로 매핑할 수 있다(매핑은 우리 추정이고 논문에 없다).
  - span 컬럼: name(사람이 읽는 이름), start_time, end_time(timestamptz), 호스트/서비스 이름, 상태를 둔다. 주석은 시각이 붙은 이벤트 행(span_id, ts, message)과 key-value 속성(jsonb) 두 가지를 모두 지원한다. 한 span 의 주석 총량에 상한을 두어 구조 정보를 밀어내지 못하게 한다. SSE 스트리밍은 청크마다 행을 쓰지 말고 span 하나에 시작·종료·토큰 수 같은 요약만 남긴다.
  - 인덱스: trace_id 단건 조회가 기본이므로 trace_id 인덱스를 둔다. 그 외 검색용은 Dapper 처럼 (service, host, start_time) 복합 인덱스 하나로 시작하고, 인덱스가 데이터와 비슷한 크기라는 점을 감안해 늘리지 않는다. 주석 전문 검색은 Dapper 에서도 약점이었으므로 필요하면 jsonb GIN 을 따로 판단한다.
  - 쓰기 방식: 요청 경로에서 DB 에 동기 INSERT 하지 말고 로컬 버퍼나 파일에 쓴 뒤 별도 워커가 배치로 PostgreSQL 에 적재한다(수집 지연 중앙값 15초 미만이 선례). LLM 호출처럼 느린 작업이 많아 span 수가 적으면 전수 기록이 가능하다. 요청이 많아지면 trace_id 해시 기준 샘플링을 쓴다. 이러면 trace 가 통째로 남는다. 샘플링을 했다면 적용 확률 컬럼(sampling_rate)을 같이 기록한다.
  - 파티션과 보존: 시간 기준 범위 파티션(일 또는 주 단위)으로 오래된 파티션을 통째로 DROP 한다. Dapper 의 최소 보존 요구는 2주였다. 프롬프트·응답 본문 같은 payload 는 기본 저장하지 않고, 앱이 명시적으로 넣은 주석만 남기는 옵트인 원칙을 쓴다. 에러 로그에도 trace_id, span_id 를 넣어 trace 와 조인되게 한다.
- 스키마 요소: trace id, span id, parent id, root span, span name, annotations, TRACEPRINTF, key-value annotations, Dapper Depot API (DAPI), Bigtable row = trace / column = span, composite index (service name, host machine, timestamp), sampling probability recorded with trace
- 주의점: Bigtable 의 희소 컬럼 구조와 MapReduce 접근은 PostgreSQL 에 그대로 옮길 수 없고, span 당 한 행 구조로 바꿔야 한다. 2010년 Google 규모(하루 1TB, 1/1024 샘플링) 기준이라 우리처럼 호출 수가 적은 서비스는 샘플링이 필요 없을 수 있다. LLM 토큰, 프롬프트, 토론 라운드 같은 항목은 논문에 없다.

## [P026] X-Trace: A Pervasive Network Tracing Framework

- 출처: Rodrigo Fonseca, George Porter, Randy H. Katz, Scott Shenker (UC Berkeley), USENIX NSDI, 2007, https://www.usenix.org/conference/nsdi-07/x-trace-pervasive-network-tracing-framework
- 종류: 논문
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 모든 작업(task)에 TaskID 하나를 붙이고, 각 연산은 (ParentID, OpID, EdgeType) 3개 값으로 작업 트리의 간선을 기록한다. ParentID 와 OpID 는 각 4바이트이고 TaskID 안에서만 유일하면 된다. unique() 는 난수로 구현했다. TaskID 는 4, 8, 12, 20바이트 중 선택한다.
  - 원칙은 두 가지다. 추적 ID 는 요청과 같은 경로로 실어 보낸다(in-band). 추적 기록(report)은 요청 경로와 분리해 따로 보낸다(out-of-band). 기록을 요청에 얹으면 장애 때 유실되고 지연이 늘기 때문이다.
  - 전파 규칙은 pushNext(같은 계층의 다음 단계)와 pushDown(하위 계층 호출) 두 가지다. 둘 다 next.parentID = current.opID, next.opID = unique() 이고 type 만 NEXT 또는 DOWN 으로 다르다. 트리 복원은 오프라인에서 report 를 간선으로 보고 부모를 찾아 붙이는 단순 절차다.
  - 성능 실측: pushNext() 는 0.71 µs(Pentium 4 3.2GHz). Apache ab 10,000건에서 report 유실 0건이었고, 처리량은 764에서 647 req/s로 15% 감소했으며 평균 지연은 1.309ms에서 1.544ms로 늘었다. report 저장소는 별도 Postgres 였다. 한계로는 트리 구조 강제로 여러 요청이 하나로 합쳐지는 토폴로지를 못 담고, report 유실이 장애로 오판될 수 있다는 점이 있다.
- 설계에 주는 것:
  - 로그 행마다 trace_id(작업 전체 공통 식별자)를 두고, 게이트웨이에서 에이전트로 호출할 때 HTTP 헤더로 그대로 넘긴다. 같은 요청의 RAG 검색, LLM 호출, 3라운드 토론이 모두 한 trace_id 로 묶인다. trace_id 에 인덱스를 둔다.
  - span_id(OpID 에 해당)와 parent_span_id(ParentID 에 해당) 컬럼을 두고 둘 다 해당 trace_id 안에서만 유일하게 한다. 토론의 라운드와 페르소나 호출은 부모-자식으로 기록한다. (trace_id, parent_span_id) 복합 인덱스로 트리를 복원한다. 호출이 대기 중인 하위 단계인지(DOWN) 같은 계층 다음 단계인지(NEXT)를 구분하는 edge_type 은 선택 컬럼으로 둔다.
  - 기록은 요청 처리 경로와 분리해 쓴다. 메모리 큐에 쌓고 별도 워커가 PostgreSQL 에 배치 insert 한다. SSE 스트리밍 중에는 동기 insert 를 피한다. 논문은 이 방식에서 처리량이 15% 줄고 지연이 0.23ms 늘었다고 쟀다. 우리 환경에서는 재측정이 필요하다.
  - 논문은 report 유실 시 트리에 빈 구멍이 생기고 장애로 오판될 수 있다고 한다. 부모 span 이 없는 자식 행(orphan)을 조회로 탐지할 수 있게 하고, 시작 시각과 종료 시각 또는 상태 컬럼을 두어 끝나지 않은 span 을 구분한다.
  - report 는 시각, TaskID, 계층별 자유 본문으로 구성된다. 공통 컬럼(trace_id, span_id, parent_span_id, 시각, 계층 또는 종류)과 계층별 상세를 담는 jsonb 컬럼으로 나눈다. 사실상 이 논문이 Postgres 를 report 저장소로 쓴 최초 사례 중 하나다.
- 스키마 요소: TaskID, TreeInfo, ParentID, OpID, EdgeType, NEXT, DOWN, Flags, Destination, Options, pushNext(), pushDown(), unique()
- 주의점: 2007년 네트워크 계층(IP, TCP, HTTP, DNS) 추적이 대상이라 LLM 호출이나 SSE 와는 맥락이 다르다. 관계형 테이블 스키마 자체는 제시하지 않고 report 는 ASCII 헤더와 자유 본문이며, Postgres 사용은 언급만 있고 컬럼, 인덱스, 파티션 설계는 없다. 이후 OpenTelemetry 의 trace_id, span_id, parent_span_id 로 이어진 원형으로 읽는 것이 맞다.

## [P027] Canopy: An End-to-End Performance Tracing And Analysis System

- 출처: Jonathan Kaldor, Jonathan Mace 외 (Facebook, Brown University), 2017, https://cs.brown.edu/~jcmace/papers/kaldor2017canopy.pdf
- 종류: 논문
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 3단 구조: 계측이 만든 원시 Event(traceID, type, id1, id2, sequenceNumber, timestamp, annotations)를 HBase에 먼저 저장, 이어서 Trace 모델(execution unit, block, point, edge)로 조립, 마지막에 사용자 정의 feature 함수로 데이터셋 행을 뽑는다. 원본 이벤트와 모델 trace가 남아 있어 새 feature를 소급 계산할 수 있다.
  - 데이터셋의 한 행은 trace 안의 한 요소다. 요청당 한 줄인 데이터셋도 있고 (TraceID, PagePieceID) 키의 더 잘게 쪼갠 데이터셋도 있다. 열은 feature이고 숫자·문자열·스택·집합·리스트를 쓴다. 45개 데이터셋 2,852개 열 중 대부분은 쿼리 사용 횟수가 적다.
  - 모든 이벤트가 오지 않을 수 있어(드롭, 느린 클라이언트) 트리거로 첫 이벤트 후 10분 같은 timeout 뒤에 처리한다. 15분 비활동이면 캐시에서 만료하고, 5시간 동안 본 TraceID를 따로 기억한다. 늦게 온 이벤트로 두 번 처리되는 trace는 0.03% 미만이다.
  - 규모와 비용: 하루 13억 건 trace, 이벤트 데이터 약 1.16 GB/s, trace당 이벤트 약 160(백엔드), 4500 초과(브라우저), 7500 초과(모바일). 계측 오버헤드는 웹 중앙값 2.14%, 안드로이드 콜드스타트 10.78%, 백엔드 8.15%에서 1% 미만. 데이터셋은 2015-11 35개에서 2017-04 129개로 늘었다. Scuba는 30일 넘는 데이터를 서브샘플링한다.
- 설계에 주는 것:
  - 테이블을 둘로 나눈다. 원본 이벤트 테이블(trace_id, type, id1, id2, seq, ts, annotations JSONB)은 추가 전용으로 쌓고, 요청당 한 줄 요약 테이블(trace_id 기본키, 지연·토큰·상태 같은 typed 컬럼)은 이벤트에서 가공해 채운다.
  - 이벤트 테이블은 trace_id 와 (ts, seq) 로 조회하고 ts 기준 월 또는 일 단위 파티션을 둔다. annotations 는 JSONB 로 두고 자주 거르는 값만 요약 테이블에 typed 컬럼으로 승격한다. 사용 빈도가 낮은 열이 대부분이라는 결과를 근거로 한다.
  - 요약 행은 요청 종료 즉시가 아니라 종료 이벤트 또는 timeout(예 SSE 끊김 10분 뒤) 트리거로 만들고, 늦게 온 이벤트가 있으면 같은 trace_id 행을 upsert 한다. status 컬럼(partial 또는 complete)을 둔다.
  - 토론 3라운드처럼 하위 단계는 Canopy 의 block/edge 에 대응해 span 테이블(span_id, parent_span_id, trace_id, start_ts, end_ts, kind)로 두고, 병렬 호출이나 큐 같은 비트리 관계는 따로 edge 컬럼으로 둔다. 요약 테이블의 단계별 행 데이터셋은 (trace_id, 단계 id) 복합키가 된다.
  - 원본은 짧게 보존하고 요약은 길게 보존하는 이중 보존을 쓴다. 이벤트는 파티션 DROP 으로 지우고, 요약은 장기 보존한다. 상세 수준(level)을 컬럼으로 두어 샘플링과 상세 로그를 조절한다. 원본이 남아 있는 동안은 새 feature 를 소급 재계산할 수 있다.
- 스키마 요소: Event, traceID, type, id1, id2, sequenceNumber, timestamp, annotations (map<string,string>), execution unit, block, point, edge, TraceID, PagePieceID, (TraceID, PagePieceID) 키, feature, dataset (row per trace element), sampling policy (owner, strategy, restraints), css_bytes, cache_bytes, mem_alloc_bytes, mem_peak_bytes
- 주의점: Facebook 규모(HBase, Scribe, Scuba, Hive)의 분산 파이프라인이라 PostgreSQL 한 대에는 그대로 옮기기 어렵고, 논문이 SQL 테이블 DDL 이나 인덱스·파티션을 직접 제시하지는 않아 위 함의는 구조를 옮겨 본 추정이다. 성능 중심 트레이싱이라 LLM 토큰·프롬프트 같은 항목은 다루지 않는다.

## [P028] Pivot Tracing: Dynamic Causal Monitoring for Distributed Systems

- 출처: Jonathan Mace, Ryan Roelke, Rodrigo Fonseca (Brown University), 2015, https://cs.brown.edu/~jcmace/papers/mace15pivot.pdf
- 종류: 논문
- 열람 수준: partial
- 근거 수준: measured
- 핵심 내용:
  - 논문 PDF 본문은 열지 못했다. 아래는 제3자 블로그 요약과 검색 요약에서 읽은 내용이며 원문과 대조하지 못했다.
  - 미리 정한 로그나 지표는 서비스 한 곳에서만 기록돼, 요청이 어디서 왔는지(상위 호출자 맥락)가 없으면 서비스 간 질문에 답하지 못한다. Pivot Tracing 은 happened-before join(->)으로 서로 다른 서비스의 이벤트를 인과 순서로 묶는다.
  - 맥락은 baggage(요청과 함께 전달되는 메타데이터)로 전파한다. 광고 연산은 Observe, Filter, Pack, Unpack, Emit 다섯 가지이고, 상위 지점에서 Pack 한 값을 하위 지점에서 Unpack 해 조인한 튜플을 Emit 한다.
  - tracepoint 가 기본으로 내보내는 변수는 host, timestamp, process id, process name(procName) 등이다. 예시 쿼리는 GroupBy cl.procName 로 호출 클라이언트별 incr.delta 합계를 낸다.
  - 한계는 질의를 넣은 뒤부터만 관측해 과거 기준선이 없다는 점과, baggage 크기와 비용이 질의에 따라 숨은 채 커질 수 있다는 점이다. 검색 요약은 오버헤드를 다수 질의에서 1% 미만이라 전하지만 원문 대조는 못 했다.
- 설계에 주는 것:
  - 모든 로그 행에 request_id(trace_id)와 상위 호출 식별자(parent_span_id 또는 root_request_id)를 필수 컬럼으로 둔다. 게이트웨이와 에이전트 두 서버가 같은 값을 공유해야 서버 간 조인이 되고, 이는 baggage 로 전파하는 맥락과 같은 역할이다.
  - 호출자 맥락(예: 게이트웨이의 endpoint, client/tenant, 페르소나 토론의 round 번호, 페르소나 이름)을 요청 시작 시점에 baggage 처럼 전달해 하위 로그 행마다 컬럼으로 복사한다. 사후 조인 없이 GROUP BY 가 되게 하려는 것이다. 단 어떤 필드를 실을지는 이 논문의 직접 내용이 아니라 조사자의 추론이다.
  - host, timestamp(timestamptz), process name 에 해당하는 service, host, pid 컬럼을 모든 행에 공통으로 둔다. tracepoint 기본 변수 목록을 참고한 것이다.
  - 고정 필드는 일반 컬럼으로, 이벤트별로 달라지는 값(tracepoint 인자에 해당)은 JSONB 컬럼으로 분리한다. 질의를 미리 모두 정할 수 없다는 논문의 전제에 대응하는 설계다.
  - baggage 는 커질수록 모든 요청의 비용이 되므로, 맥락 필드는 작은 고정 집합(몇 개의 식별자와 라운드 번호)으로 제한하고 나머지는 각 서버가 자기 행에 기록한 뒤 request_id 로 조인한다. 과거 기준선이 없다는 한계 때문에 동적 질의에만 기대지 말고 기본 로그는 항상 보존한다.
- 스키마 요소: procName, host, timestamp, delta, DataNodeMetrics.incrBytesRead, ClientProtocols, baggage, Observe, Filter, Pack, Unpack, Emit
- 주의점: 원문 PDF 텍스트를 읽지 못해 수치와 세부 모델은 확인하지 못했고, 내용은 제3자 요약에 의존한다. 또 HDFS·Hadoop 같은 JVM 시스템의 동적 바이트코드 계측 기반이라 저장 스키마를 직접 제시하지 않으며, PostgreSQL 로그 테이블로의 번역은 조사자의 추론이다.

## [P029] Principled Workflow-Centric Tracing of Distributed Systems

- 출처: Sambasivan, Fonseca, Ganger, Sigelman 외 (CMU, Microsoft, Brown, LightStep), 2016, https://www.pdl.cmu.edu/ftp/CloudComputing/principled_workflow_centric_tracing_of_distributed_systems.pdf
- 종류: 논문
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 추적은 목적마다 설계가 달라서 한 목적에 맞춘 구조를 다른 목적에 쓰면 결과가 나쁘고 오버헤드도 부풀어 오른다. 저자들은 원래 자원 귀속용이던 Stardust 를 진단에 재사용하다 실패했고, 인과를 submitter 기준에서 trigger 기준으로 바꿔 고쳤다.
  - 인과 모델은 경로, 트리, DAG 중에서 고른다. 트리는 여러 선행 이벤트에 의존하는 join 과 요청 간 의존을 표현하지 못한다. 성능 진단은 fork, 동시성, join 구조를 보존해야 해서 DAG 를 권한다.
  - 저장 방식(out-of-band)은 trace-point record 를 디스크에 쌓아 두고 메타데이터의 ID 로 나중에 이어 붙인다. 이 record 는 trace-point 이름, 타임스탬프, 변수값을 담는다. 전체 워크플로가 필요한 이상 탐지와 정상상태 진단은 이 방식을 권하고, 임계 경로만 필요하면 메타데이터로 실어 보내는 in-band 를 권한다.
  - 샘플링은 워크플로 단위로 전부 남기거나 전부 버리는 coherent 방식이어야 한다. 이상 탐지는 head-based 로는 희귀 사례를 놓치므로 tail-based 가 필요하지만, tail-based 는 끝나지 않은 요청의 trace point 를 메모리에 모두 들고 있어야 한다. 본문 수치는 Ursa Minor 에서 큰 워크플로 하나가 trace point 수백 개, 수백 KB 였다는 것, 샘플링 대상이 되는 워크플로 비율은 보통 소수 퍼센트대라는 것이다. 정확한 숫자는 추출이 깨져서 확인하지 못했다.
- 설계에 주는 것:
  - 테이블을 용도별로 둘로 나눈다. 하나는 요청·호출 단위 span 이벤트 테이블이고, 다른 하나는 집계 전용 테이블이다. 논문은 이상 탐지, 정상상태 진단, 자원 귀속이 서로 다른 저장 구조를 요구한다고 하므로, 토론 라운드 비용·토큰 귀속은 별도 테이블로 두는 편이 안전하다.
  - 모든 로그 행에 trace_id, span_id, parent_span_id 를 두고, 부모가 여럿일 수 있는 join(토론 3라운드 후 결론 합의)을 위해 별도 span_link 테이블(span_id, linked_span_id, 관계 종류)을 둔다. parent 컬럼 하나는 트리라서 join 을 표현하지 못한다. 이것은 논문의 DAG 권고에서 도출한 제안이다.
  - trigger 기준 인과(지연의 원인이 되는 작업을 그 요청에 붙임)를 기본으로 하고, 비동기 적재처럼 나중에 실행되는 작업에는 submitter 를 따로 기록하는 submitter_trace_id 컬럼을 둔다. 두 기준을 모두 남기면 질의 비용이 늘어나는 점은 논문이 지적한 오버헤드와 같은 계열이다.
  - trace_id 는 B-tree 인덱스, 시간은 ts 컬럼 기준 일 단위 range 파티션으로 두고, 오래된 파티션을 통째로 지우는 방식으로 보존한다. 논문에 이 항목은 없다. coherent 샘플링 원칙(요청 단위로 전부 남기거나 전부 버림)에 맞춘 우리 쪽 해석이다.
  - 에러·느린 요청(꼬리 지연)은 항상 남기고 정상 요청은 일부만 남긴다. 이는 tail-based 의 취지이며, 구현은 요청이 끝날 때까지 메모리 버퍼에 쌓았다가 끝난 뒤 한 번에 INSERT 하는 방식이다. SSE 스트림이 길면 버퍼가 커지므로 상한이 필요하다. 상한값은 논문에 없다.
- 스키마 요소: trace-point records, trace-point name, metadata, logical clock, interval-tree clock, workflow-sampling percentage, aggregate ID, client ID, request ID
- 주의점: 설계 공간을 정리한 서베이 성격이라 DB 테이블 정의나 컬럼 스키마는 없고, 실측은 Ursa Minor 와 Dapper 인용 일부뿐이다. 연구용 분산 저장 시스템 기준이라 PostgreSQL 단일 DB 와 LLM 스트리밍 환경에 그대로 옮기기는 어렵고, 위 제안 중 파티션·인덱스는 논문 밖의 해석이다.

## [P030] Universal Context Propagation for Distributed System Instrumentation

- 출처: Jonathan Mace, Rodrigo Fonseca (Brown University), 2018, https://jonathanmace.github.io/papers/mace2018universal.pdf
- 종류: 논문
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 추적·테넌트·감사 같은 도구마다 맥락(metadata)은 다르지만 전파 방식은 같다. 이 논문은 전파를 맡는 '시스템 계층'과 맥락 내용을 해석하는 '도구 계층'을 baggage context 라는 불투명한 형식으로 분리한다. 전파 연산은 BRANCH, JOIN, TRIM, SERIALIZE, DESERIALIZE 다섯 개뿐이다.
  - 맥락 정의는 BDL(Baggage Definition Language)로 하며 protobuf 와 비슷하다. 필드는 정수 index 로 식별하고(헤더 대부분 2바이트), 새 필드를 추가해도 구버전과 호환된다. 큰 index 필드가 TRIM 때 먼저 버려지므로 index 순서가 곧 우선순위다.
  - 크기 실측치다. 단일 값 도구는 Retro 9바이트, Pivot Tracing 15바이트로 일정했다. X-Trace 는 보통 29바이트였고 ParentID 11개가 쌓이면 최대 153바이트였다. HDFS 요청 한 건에서 baggage 는 네트워크 3.18MB 중 11kB(0.35%)였다.
  - Spark TPC-DS 쿼리 43(25노드)에서 제한 없이 두면 baggage 가 4kB 까지 커졌고 네트워크 오버헤드가 최대 22%(job 전체 13%)였다. 1kB 로 trim 하면 7.4%(job 전체 5%)로 줄지만 카운터에 43% 오차가 생겼다. 작업·단계 경계에서 compaction 하면 최대 186바이트, 최대 1.4%(job 전체 1.1%)로 정확도를 지켰다.
- 설계에 주는 것:
  - 맥락 값(trace_id, session_id, persona, round)은 요청 시작 시 한 번 정해 모든 로그 행에 같은 이름의 컬럼으로 복사한다. 쓰기 전용 값은 병합해도 안 늘어나므로(idempotent) 서버 간 헤더로 그대로 넘기면 된다. 컬럼 예시는 trace_id uuid, session_id, persona text, round smallint 이다.
  - 맥락 정의와 로그 본문을 분리한다. 공통 맥락은 고정 컬럼으로 두고, 도구·기능별 값은 jsonb 한 컬럼에 둔다. 새 필드는 추가만 하고 기존 의미는 바꾸지 않는 BDL 호환 규칙을 따르면 서버 두 대의 배포 시점이 달라도 안전하다.
  - 3라운드 토론처럼 갈라졌다가 합쳐지는 흐름은 parent_id 를 한 개가 아니라 집합(예: 배열 또는 별도 이벤트 간선 테이블)으로 기록한다. 논문의 X-Trace 는 set<fixed64> ParentIDs 를 쓰며, 합류가 반복되면 11개(153바이트)까지 늘었다. 오래된 parent 는 새 이벤트를 쓸 때 버리는 정책을 둔다.
  - 헤더로 넘기는 맥락에는 크기 상한(논문은 1kB 예시, Payments 호출 60바이트 예시)을 두고, 넘으면 우선순위가 낮은 필드부터 버리며 '잘림' 표시를 남긴다. 로그 쪽에는 truncated boolean 컬럼을 두어 맥락이 잘렸을 가능성을 구분한다.
  - 누적 카운터(토큰 수, 비용)는 전파하면 지표가 커지고 잘리면 틀린다(43% 오차). 서버 간에는 ID 만 넘기고, 토큰·비용은 라운드·페르소나 경계에서 합산해 별도 요약 행으로 적는다.
- 스키마 요소: bag Zipkin { fixed64 traceID = 0; fixed64 spanID = 1; fixed64 parentSpanID = 2 }, bag XTrace { fixed64 TaskID = 0; set<fixed64> ParentIDs = 1 }, bag Retro { int32 TenantID = 0 }, bag PivotTracing { map<string, set<bytes>> tuples = 0 }, bag NetJob, Zipkin Sampled field, trim marker (길이 0 atom), BRANCH / JOIN / TRIM / SERIALIZE / DESERIALIZE, LEXMERGE
- 주의점: 이 논문은 서버 사이로 넘기는 맥락(wire format)의 설계와 크기가 주제이고, 로그를 PostgreSQL 에 어떻게 저장·색인·보존할지는 다루지 않는다. 실험 대상도 Java/Go 의 Hadoop·HDFS·Spark 라서, 의미 있는 시사점은 컬럼 구성과 크기 상한 쪽에 한정된다. 본문 전체를 읽었으나 표와 그림 값은 텍스트 추출본 기준이며, 원문 문구에서 숫자가 깨진 곳(예: Retro/Pivot Tracing 9·15바이트의 대응)은 문맥으로 읽었다.

## [A072] Fast and flexible observability with canonical log lines

- 출처: Brandur Leach, Stripe, 2019, https://stripe.com/blog/canonical-log-lines
- 종류: 글
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 요청마다 흩어진 여러 로그 줄 대신, 요청 끝에 핵심 정보를 모은 긴 한 줄(canonical log line)을 서비스당 한 줄씩 추가로 남긴다. 사용자별 rate limit 같은 교차 질문이 request ID 로 줄을 모으는 느린 조인 없이 한 줄 필터로 풀린다.
  - 한 줄에 담는 항목은 HTTP 메서드·경로·상태, 인증 방식과 사용자·키 ID, rate limit 허용 여부·쿼터·잔량, 총 소요 시간, DB 쿼리 수, 객체 할당 수다. 기존 상세 로그 추적은 그대로 둔다.
  - 미들웨어의 요청 후 단계에서 남기고, Ruby ensure 블록 안에서 예외가 나도 반드시 한 줄을 내보낸다. 로그 생성 코드는 별도 rescue 로 감싸 로깅 실패가 요청을 실패시키지 않게 하고, 실패하면 즉시 알린다.
  - 필드 이름을 안정적으로 유지하다가 protocol buffer 로 계약을 고정했다. 서버가 Kafka 토픽에 비동기로 보내면 소비자가 배치로 S3 에 저장하고, Presto 와 Redshift 에 적재해 SQL(events.canonical_log_lines)로 몇 달치를 분석한다. 같은 데이터가 Developer Dashboard 차트도 구동한다. 수치(건수·용량)는 글에 없다.
- 설계에 주는 것:
  - 요청 단위 와이드 테이블 하나를 둔다(예: request_log). 게이트웨이와 에이전트 서버가 요청당 정확히 한 행을 쓰고, 서비스 구분 컬럼과 공통 request_id 로 두 서버 행을 잇는다. 상세 이벤트(LLM 호출, RAG 검색, 토론 라운드)는 별도 테이블로 나누고 이 표는 요약 한 행으로 유지한다.
  - 컬럼은 자주 걸러내는 값을 일반 컬럼으로 만든다: http_method, http_path, http_status, duration, user_id, auth_type, request_id, 쿼리 수. 우리 쪽 추가분(모델명, 토큰 수, 라운드 수, 스트리밍 여부)은 글에 없는 추정이며 같은 방식으로 컬럼화한다.
  - 한 줄을 요청 끝(SSE 스트림 종료 또는 끊김 시점)에 finally 로 반드시 쓰고, 로그 기록 실패가 요청을 실패시키지 않도록 별도 try/except 로 감싼다. 비동기·배치 INSERT 가 적합하다.
  - 필드 이름은 안정적인 계약으로 고정한다(Stripe 는 protobuf). 우리는 Pydantic 모델이나 DDL 을 단일 정의로 두고 이름 변경을 피한다. 이름을 자주 바꾸면 조회 습관과 대시보드가 깨진다.
  - 자주 조회하는 컬럼(created, user_id, http_path, http_status)에 인덱스를 두고 시간 기준 파티션과 보존 기간을 정한다. 이는 글이 직접 말하지 않은 추정이다. 글이 말하는 것은 로그 원문 장기 보관이 비싸므로 요약 한 줄을 장기 보관 매체로 쓴다는 점이다.
- 스키마 요소: canonical-log-line, alloc_count, auth_type, database_queries, duration, http_method, http_path, http_status, key_id, permissions_used, rate_allowed, rate_quota, rate_remaining, request_id, team, user_id, events.canonical_log_lines, created, language, language_version
- 주의점: Stripe 규모의 Kafka·S3·Redshift 파이프라인을 PostgreSQL 단일 DB 로 옮기기는 어렵고, 글에 실제 DDL, 인덱스, 파티션, 보존 기간, 처리량 수치는 없다. 또 LLM 토론처럼 한 요청 안에 여러 단계가 있는 작업이나 장시간 SSE 에 대한 논의도 없다.

## [A073] Using Canonical Log Lines for Online Visibility

- 출처: Brandur Leach (Stripe 경험 기반), 2016, https://brandur.org/canonical-log-lines
- 종류: 글
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 요청 하나가 끝날 때 그 요청의 핵심 정보를 모두 담은 큰 로그 한 줄(canonical log line, logfmt)을 내보낸다. 메트릭(질문을 미리 정해야 함)과 원시 로그 추적(잡음이 큼) 사이의 중간 계층이다.
  - 저장은 두 갈래다. 실시간 조회용 Splunk(빠르지만 비싸고 보존이 짧음)와 장기 분석용 데이터 웨어하우스 Redshift(저렴하고 큰 테이블도 조회 가능). Stripe 는 canonical line 을 90일 뒤 지운다.
  - Redshift 적재는 노드별 데몬이 Kafka 로 배치 전송, S3 에 묶어 보관, 주기적 COPY 순서다. 일부 유실은 허용한다. 모든 줄에 request ID 를 달아 다른 로그와 연결한다.
  - 용량 수치는 초당 1000건, 줄당 200바이트일 때 하루 15~20GB 추가다. 구현은 최상단 미들웨어가 요청 컨텍스트에 라인 객체를 넣고, 하위 계층이 채우고, 응답이 끝나면 한 번 내보내는 방식이다.
- 설계에 주는 것:
  - 요청 한 건당 한 행인 와이드 테이블(예: request_log)을 둔다. 컬럼은 request_id, service, release, git_head, 메서드, 경로, status, duration_ms, 사용자 ID, 오류 ID/메시지로 잡는다. 자주 거르는 값은 JSONB 가 아닌 전용 컬럼으로 둔다.
  - FastAPI 미들웨어 최상단에서 요청 컨텍스트(request.state)에 빈 로그 객체를 넣는다. 인증, LLM 호출, RAG 검색 같은 하위 단계가 필드(토큰 수, 검색 시간 등)를 채운다. 응답 종료 시점(SSE 는 스트림 종료 후, finally 블록)에 INSERT 를 한 번만 한다.
  - 모든 상세 로그 행에 같은 request_id 를 넣어 canonical 행과 조인한다. 토론 3라운드, LLM 호출, 문서 적재 같은 하위 이벤트는 별도 테이블로 두고 request_id 를 외래 키 성격의 인덱스 컬럼으로 건다. 배경 작업에도 같은 방식으로 작업 종료 시 한 행을 남긴다.
  - created 컬럼(타임스탬프) 기준 파티션과 보존 기간(예: 90일)을 둔다. Stripe 가 90일 뒤 지운다는 점이 참고값이다. 자주 쓰는 인덱스는 created+status, created+user_id 정도로 제한한다.
  - 쓰기는 요청 경로를 막지 않게 비동기 배치(큐 버퍼 후 일괄 INSERT)로 한다. 원문은 일부 유실을 허용한다고 말한다. 용량 추정은 줄당 200바이트 기준 초당 1000건에 하루 15~20GB 이므로, 우리 행 크기와 요청 수로 같은 방식으로 계산해 둔다.
- 스키마 요소: canonical-api-line, canonical_lines.api, user_id, created, tls_version, status, api_method, action_id, error_class, stripe_version, request_id, service, release, git_head, app.canonical_log_line, CanonicalLogLine, CanonicalLogLineEmitter
- 주의점: 원문은 Splunk 와 Redshift 를 쓰는 Stripe 규모 사례이고 PostgreSQL 테이블 DDL 이나 인덱스 수치는 없다. SSE 스트리밍이나 LLM/RAG 같은 장시간 다단계 요청, 토큰 수 같은 필드는 다루지 않아 우리 쪽에서 추가 설계가 필요하다.

## [A074] Logging Sucks - Your Logs Are Lying To You

- 출처: Boris Tane (polylane.com), 2024-2025 (본문 예시 타임스탬프 기준, 정확한 게시일은 확인하지 못했다), https://loggingsucks.com
- 종류: 글
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - 요청 하나에 로그 17줄이 나오고 동시 사용자 10,000명이면 초당 약 130,000줄이다. 줄마다 문맥이 없어 문자열 검색으로는 장애 때 쓸모가 없다고 주장한다.
  - 해법은 wide event(canonical log line)다. 요청 하나·서비스 하나당 이벤트 1건을 만들고, 필드 50개 이상에 디버깅에 필요한 문맥을 전부 담는다. 요청 처리 중 객체에 채우다가 finally 에서 한 번만 내보낸다.
  - 고카디널리티(user_id)와 고차원(필드 50개 이상)이 핵심이다. 구조화 로그(JSON)는 필요조건일 뿐이고, 분석형 질의(프리미엄 사용자, 새 결제 흐름 켠 상태, 에러 코드별 집계)는 컬럼형 DB 가 잘 받는다고 한다.
  - tail sampling 규칙: 5xx·에러 100% 보존, p99 초과(예시 duration_ms > 2000) 보존, VIP·특정 feature flag 보존, 나머지 정상 요청은 1~5%만 남긴다. 완료 후 결과를 보고 결정한다.
- 설계에 주는 것:
  - 행 단위를 요청(서비스 홉)당 1행으로 잡는 안을 검토할 근거다. 게이트웨이와 에이전트에서 각각 1행을 쓰고 request_id·trace_id 로 잇는다. 단 토론 3라운드·페르소나·LLM 호출은 요청 1행에 다 넣기 어려우니 자식 이벤트 테이블(llm_call, retrieval, debate_turn)을 따로 두는 쪽이 낫다고 판단한다. 이 부분은 자료에 없고 조사자의 추정이다.
  - 컬럼 설계: 자주 거르는 필드(timestamp timestamptz, service, version, deployment_id, region, method, path, status_code, duration_ms, outcome, request_id, trace_id, user_id)는 일반 컬럼으로 빼고, 중첩 문맥(user, cart, payment, error, feature_flags 에 해당하는 것)은 JSONB 로 둔다. 에러는 type·code·message·retriable 를 담는다.
  - 인덱스: (timestamp), request_id, trace_id, user_id, (status_code 또는 outcome) 위주로 건다. 자료는 user_id 같은 고카디널리티 검색이 핵심이라고 한다. JSONB 에는 필요한 키만 표현식 인덱스나 GIN 을 거는 것은 자료에 없고 조사자의 제안이다.
  - 쓰기 방식: 요청 중에는 메모리 dict 에 쌓고 finally 에서 INSERT 한 번만 한다. SSE 스트리밍은 연결이 끊겨도 finally 가 돌도록 해야 하고, 요청 경로를 막지 않게 비동기 큐나 배치 INSERT 를 쓰는 편이 안전하다(후자는 조사자의 추정).
  - 보존·파티션: 자료는 tail sampling(에러·느린 요청은 전부, 정상은 1~5%)을 권한다. 우리는 timestamp 기준 월·일 파티션으로 두고, 정상 요청 행은 짧게 보존하거나 샘플링하며 outcome=error 와 느린 행은 길게 보존하는 정책을 검토할 만하다. 자료는 파티션을 말하지 않으므로 파티션 부분은 조사자의 제안이다.
- 스키마 요소: timestamp, request_id, trace_id, service, version, deployment_id, region, method, path, status_code, duration_ms, outcome, user.id, user.subscription, user.account_age_days, user.lifetime_value_cents, cart.id, cart.item_count, cart.total_cents, cart.coupon_applied, payment.method, payment.provider, payment.latency_ms, payment.attempt, error.type, error.code, error.message, error.retriable, error.stripe_decline_code, feature_flags.new_checkout_flow, feature_flags.express_payment
- 주의점: 저자 주장과 예시 코드(TypeScript)뿐이고 실측 벤치마크나 PostgreSQL 스키마·DDL 은 없다. 컬럼형 DB(ClickHouse, BigQuery)를 전제로 하므로 PostgreSQL 의 인덱스·파티션·JSONB 비용은 따로 검증해야 하고, LLM 토큰·RAG·다라운드 토론처럼 요청 하나 안에 여러 단계가 있는 구조에는 1요청 1이벤트가 그대로 맞지 않는다. 말미에 자사 제품(polylane.com) 홍보가 있다.

## [A075] Observability wide events 101

- 출처: Boris Tane, 2024, https://boristane.com/blog/observability-wide-events-101/
- 종류: 글
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - 넓은 이벤트는 요청마다 서비스 홉당 구조화된 이벤트 한 건을 남기는 방식이다. 모든 이벤트는 requestId 로 이어 붙인다. 필드 수에 제한이 없다.
  - 조건은 높은 카디널리티, 높은 차원 수, 풍부한 맥락이다. 필드 몇 개짜리 구조화 로그는 넓은 이벤트가 아니라고 한다.
  - 저장소 조건은 어느 필드로든 질의, 사전 집계 없이 원본 보관, 하위 초 단위 질의, 비용을 줄이는 샘플링이다. 로그와 메트릭만으로는 예상하지 못한 문제(unknown unknowns)를 추적하지 못한다.
  - 홉당 한 건은 원칙일 뿐 규칙이 아니다. 여러 건도 가능하되 필드 중복을 피한다. 제품 분석용이면 연 단위 보존이 필요하다. 스팬은 넓은 이벤트의 정형화된 형태다. 인프라 지표(CPU 등)는 메트릭으로 둔다.
- 설계에 주는 것:
  - 게이트웨이와 에이전트 서버가 요청 하나당 각자 한 행씩 쓰는 요청 단위 테이블을 둔다. 두 행은 같은 request_id 컬럼으로 잇고, 이 컬럼에 인덱스를 건다.
  - 행 하나에 고정 컬럼(service, method, path, status_code, outcome, duration, timestamp, commit_hash)과 가변 맥락용 JSONB 컬럼을 함께 둔다. 자주 거르는 필드는 컬럼이나 표현식 인덱스로 올리고, user_id 같은 높은 카디널리티 값도 컬럼으로 둔다.
  - 응답이 끝나는 시점에 한 번만 INSERT 한다(원문의 finally 에서 flush). SSE 스트리밍은 스트림 종료나 중단 시점에 쓰도록 설계한다.
  - 페르소나 3라운드 토론, RAG 검색, LLM 호출처럼 요청 안의 하위 단계는 부모 행에 중첩 필드로 넣을지 별도 스팬 테이블로 뺄지 정해야 한다. 원문은 여러 건도 허용하되 중복을 피하라고 한다.
  - timestamp 기준으로 파티션하고 사전 집계 없이 원본을 보관한다. 보존 기간은 장애 분석용(짧게)과 제품 분석용(1년 이상)으로 나눈다. 헤더나 파라미터는 마스킹해서 저장한다(원문 예시의 ******).
- 스키마 요소: method, path, service, outcome, status_code, duration, requestId, timestamp, message, commit_hash, user.id, user.subscription.plan, article.published, db.query, db.parameters, cache.operation, headers
- 주의점: 원문은 특정 DB 나 테이블 설계를 다루지 않는 개념 글이고 수치 실측도 없다. PostgreSQL 컬럼 구성, 인덱스, 파티션은 위 개념에서 추론한 것이다. LLM 토큰, 토론 라운드 같은 에이전트 특화 필드와 장시간 SSE 스트림 처리는 다루지 않는다.

## [A076] A Practitioner's Guide to Wide Events

- 출처: Jeremy Morrell, 2024, https://jeremymorrell.dev/blog/a-practitioners-guide-to-wide-events/
- 종류: 글
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 작업 단위(요청, 백그라운드 잡) 하나마다 이벤트 한 줄을 내보내고, 그 줄에 수집 가능한 속성을 전부 담는다. 잘 계측된 코드에서는 속성이 수백 개가 된다. main=true 속성으로 이 넓은 이벤트만 걸러낸다.
  - 컬럼형 저장에서는 반복 값이 거의 비용이 되지 않는다. 가짜 이벤트 100만 건(초당 1000건, 1% 샘플링 기준 약 하루치)이 NDJSON 1607.61MB, CSV 674.72MB, gzip 101.67MB, parquet 88.83MB, duckdb 80.01MB였다. R2 보관비는 한 달 0.0012달러, 60일 0.072달러다.
  - 속성이 커지면 이벤트를 줄이지 말고 샘플링 비율을 올린다. 1/1000 샘플링도 전체 모양을 꽤 보여 준다. 샘플링을 하려면 이벤트마다 sample_rate(N분의 1)를 기록한다.
  - 자식 span을 잔뜩 만들기보다 main span 한 줄에 구간별 시간(auth.duration_ms 등), 외부 호출 횟수와 누적 시간(stats.postgres_query_count 등), 오류 slug를 넣는다. 한 줄이어야 GROUP BY 와 WHERE 로 바로 물을 수 있다.
- 설계에 주는 것:
  - 요청 단위 요약 테이블을 하나 둔다. 게이트웨이 요청, 에이전트 LLM 호출, RAG 검색, 문서 적재 잡, 토론 1회마다 한 행씩 쓴다. 토론 라운드나 페르소나별 상세는 자식 행(span 성격)으로 별도 테이블이나 같은 테이블의 parent 참조로 둔다. 질의가 쉬운 쪽은 요약 행이다. (자료의 main=true 구분에 해당하는 is_main boolean 컬럼 후보)
  - 자주 거르고 묶는 속성은 JSONB가 아니라 실제 컬럼으로 만든다. 후보는 service_name, service_version, git_hash, environment, route, status_code, duration_ms, user_id, user_type, trace_id, request_id, error, exception_type, exception_slug, sample_rate다. 잡다하고 드물게 쓰는 속성은 attributes JSONB 한 컬럼에 둔다. (자료는 컬럼형 DB를 전제하므로 PostgreSQL 컬럼/JSONB 분리는 우리 쪽 해석이다.)
  - 구간 시간과 외부 호출 집계를 요약 행의 숫자 컬럼으로 넣는다. 예: auth_duration_ms, llm_calls_count, llm_calls_duration_ms, postgres_query_count, postgres_query_duration_ms, 그리고 우리 도메인용 rag_search_duration_ms, debate_round 별 시간. SSE 스트리밍 응답은 첫 토큰까지 시간과 전체 시간을 따로 담는 컬럼을 두는 것을 우리 쪽에서 추가해야 한다(자료에는 SSE 얘기가 없다).
  - 오류는 error boolean, exception_type, exception_message, exception_stacktrace 외에 코드 위치마다 고유한 상수 문자열 exception_slug 컬럼을 둔다. 낮은 카디널리티라 GROUP BY 와 인덱스에 맞고, 실패했는데 slug가 NULL인 행으로 처리 안 된 오류 경로를 찾는다. 예상된 오류는 exception_expected 로 걸러낸다.
  - 보존과 용량: 요약 행을 모든 요청에 쓰되 양이 많아지면 sample_rate 컬럼과 샘플링으로 줄이고, 행을 줄이기보다 컬럼을 늘리는 쪽을 택한다. 시간 기반 파티션과 오래된 파티션 삭제/아카이브(parquet 등 컬럼형 파일로 내보내기)는 자료가 직접 말하지 않지만, 컬럼형 압축 수치(원본 대비 약 1/20)를 근거로 삼을 수 있다. 변하지 않는 값(service_version, git_hash, instance_id)은 반복 저장해도 부담이 작다는 점이 근거다.
- 스키마 요소: main, service.name, service.environment, service.version, service.build.git_hash, service.build.deployment.at, service.build.deployment.trigger, service.build.deployment.age_minutes, instance.id, instance.memory_mb, instance.cpu_count, http.route, http.request.method, http.request.id, http.response.status_code, http.request.body_size, http.response.body_size, user_agent.original, user.id, user.type, user.auth_method, user.org.id, ratelimit.limit, ratelimit.remaining, cache.session_info, uptime_sec, uptime_sec_log_10, metrics.memory_mb, metrics.cpu_load, stats.postgres_query_count, stats.postgres_query_duration_ms, stats.http_requests_count, stats.http_requests_duration_ms, sample_rate, duration_ms, auth.duration_ms, payload_parse.duration_ms, error, exception.message, exception.type, exception.stacktrace, exception.expected, exception.slug, feature_flag.auth_v2, trace.trace_id, go.version, process_submission.queue_length
- 주의점: 저자는 Honeycomb, ClickHouse, DuckDB 같은 컬럼형 OLAP 저장소를 전제로 하며, 행 기반 PostgreSQL 에서 수백 컬럼의 폭 넓은 테이블이나 반복 값 비용이 같은지는 글에서 다루지 않는다. 압축 수치는 저자가 만든 가짜 데이터 100만 건 한 번의 실험이고, LLM 호출, 토큰, RAG, SSE, 토론 라운드 같은 우리 도메인 속성도 글에 없다.

## [A077] All you need is Wide Events, not "Metrics, Logs and Traces"

- 출처: Ivan Burmistrov (Substack, A Song Of Bugs And Patches), 2024, https://isburmistrov.substack.com/p/all-you-need-is-wide-events-not-metrics
- 종류: 글
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - Wide Event 는 이름과 값을 가진 필드 묶음(JSON 문서와 비슷)이다. 관련 정보를 전부 한 이벤트에 넣어 두면 나중에 예상 못 한 원인(unknown unknowns)을 슬라이스·그룹바이로 찾을 수 있다.
  - 트레이스·스팬은 SpanId, TraceId, ParentSpanId 필드를 가진 Wide Event 일 뿐이다. TraceId 로 거르고 SpanId→ParentSpanId 로 위상 정렬하면 트레이스 뷰가 된다.
  - 로그는 log_message 필드에 메타데이터를 붙여 Wide Event 로 만들 수 있다. 메시지에서 ID 같은 토큰을 지운 템플릿의 해시를 두면 가장 잦은 에러를 그룹바이로 바로 뽑는다(Meta 사례).
  - Meta 의 Scuba 는 이벤트마다 samplingRate 필드를 쓰게 하고 집계를 SUM(samplingRate) 로 한다. 이벤트 종류별로 샘플링 비율이 달라도 실제 값이 복원된다. 원본 이벤트를 저장하고 선집계하지 않으므로 카디널리티가 문제되지 않는다고 주장한다.
- 설계에 주는 것:
  - 로그와 스팬을 별도 테이블로 쪼개지 않고 한 이벤트 테이블에 둘 수 있다. trace_id, span_id, parent_span_id 컬럼을 두고 로그 행은 span 없이(또는 부모 span 에 붙여) 쓰는 설계를 검토할 근거가 된다. 토론 3라운드·페르소나 호출은 parent_span_id 로 트리를 표현한다.
  - 한 행에 맥락을 넓게 담는다. 자주 거르는 필드(persona, round, model, 서버 이름, 요청 종류)는 정식 컬럼으로 두고, 나머지 속성은 JSONB 한 컬럼에 넣는 구성이 자연스럽다. 이 컬럼 구분은 자료가 직접 말하지 않으므로 우리 추론이다.
  - 로그 메시지는 log_message 컬럼에 두고, ID 같은 가변 토큰을 제거한 템플릿의 해시 컬럼(message_template_hash)을 따로 둔다. 같은 오류를 묶어 빈도순으로 보려는 용도이며 해시 컬럼에 인덱스를 둔다.
  - 샘플링을 쓸 가능성이 있으면 sampling_rate 컬럼을 처음부터 넣고 집계는 SUM(sampling_rate) 로 한다. SSE 토큰 청크처럼 양이 많은 이벤트만 샘플링해도 합계가 맞는다.
  - 메트릭은 별도 시계열 테이블 대신 일정 주기로 상태 스냅샷 이벤트를 같은 테이블에 쓰는 방식이 가능하다. 원본 이벤트를 저장하므로 카디널리티를 걱정하지 않아도 된다는 주장이지만, PostgreSQL 에서는 인덱스·파티션 크기로 비용이 생긴다.
- 스키마 요소: Timestamp, AdId, UserCountry, Placement, CampaingType, UserOS, OSVersion, AppVersion, samplingRate, TraceId, SpanId, ParentSpanId, log_message, IsTest, AdImpressions
- 주의점: 저장소 구조, 인덱스, 파티션, 보존 기간, 쓰기 방식에 대한 구체 수치나 PostgreSQL 사례는 없고 관점 글이다. Scuba 는 자체 컬럼형 저장소를 전제로 하므로 'PostgreSQL 에서도 카디널리티가 문제없다'는 주장은 그대로 옮길 수 없다.

## [A078] Logs vs Structured Events

- 출처: Charity Majors (Honeycomb), 2019, https://charity.wtf/2019/02/05/logs-vs-structured-events/
- 종류: 글
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - 줄 단위 로그와 로그 레벨을 버리고, 요청당 서비스당 임의로 넓은 구조화 이벤트 하나를 내보내라고 주장한다.
  - 요청 시작에 빈 덩어리를 만들고, 처리 중 모든 상세(고유 ID, 고카디널리티 값, 쿼리와 실행 시간, 외부 호출 시간)를 쌓은 뒤 종료 또는 오류 직전에 한 번 쓴다.
  - 쓰기가 요청당 한 번으로 줄어 쓰기 증폭이 작아지고, 상세를 더 담는 한계 비용이 거의 0이다.
  - 사전 집계 없이 원본 이벤트로 퍼센타일, 그룹별 분해 같은 임의 질의를 하고, 컬럼 저장소에 넣어 매일 쓰며, 비용이 필요하면 샘플링한다.
- 설계에 주는 것:
  - 줄 단위 로그 대신 요청(또는 LLM 호출, 토론 라운드 단위 작업)마다 서비스당 한 행을 쓰는 와이드 이벤트 테이블을 둔다. 게이트웨이와 에이전트가 각각 한 행을 내보내고 같은 trace/request id 로 묶는다.
  - 컬럼은 고정 핵심 필드(요청 id, 서비스, 시작·종료 시각, 소요 ms, 상태, 오류)를 일반 컬럼으로 두고, 나머지 넓은 문맥(쿼리·외부 호출 시간, 페르소나, 라운드 등)은 jsonb 한 컬럼에 쌓는다. 자주 거르는 키만 별도 컬럼이나 표현식 인덱스로 올린다.
  - 쓰기는 요청 종료 또는 오류 시점에 한 번 INSERT 하고, SSE 스트리밍 중에는 메모리의 이벤트 덩어리에 쌓기만 한다. 요청 경로에서 동기 쓰기 비용을 줄이려면 비동기 큐나 배치 삽입을 쓴다.
  - 로그 레벨 컬럼 대신 status/오류 여부로 필터한다. 사전 집계 테이블은 두지 않고 원본 행에서 퍼센타일과 group by 를 계산하게 하며, 시간 기준 파티션과 보존 기간으로 비용을 관리한다.
  - 원문은 운영 데이터이므로 풍부하게 쓰고 버려도 되는 것으로 다루라고 한다. 트랜잭션 데이터와 분리된 별도 테이블 또는 스키마에 두고, 부하가 크면 샘플링 컬럼(sample_rate)을 둔다.
- 주의점: 구체적 스키마·수치 없이 원칙만 있는 주장글이며 Honeycomb 같은 컬럼 저장소를 전제로 한다. PostgreSQL 에서는 행 저장 방식이라 jsonb 와 인덱스 설계로 옮겨야 하고, SSE 처럼 길게 이어지는 요청은 종료 시점 한 번 쓰기만으로는 중간 장애 시 이벤트가 유실될 수 있다.

## [A079] Authors' Cut: Structured Events Are the Basis of Observability

- 출처: Liz Fong-Jones, Honeycomb, 2022, https://www.honeycomb.io/blog/structured-events-basis-observability
- 종류: 글
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - 메트릭·로그·트레이스를 따로 두면 같은 데이터를 세 번 다른 형식으로 저장하게 되고, 값이 서로 어긋난다고 주장한다.
  - 요청이 들어올 때 정보를 담을 맵을 만들고, 요청이 끝나거나 실패할 때 요청당 넓은 이벤트 한 건으로 내보낸다. 이벤트 하나는 수십에서 수백 개 차원을 가지며, 성숙한 서비스는 보통 100개 안팎이다.
  - 원본 이벤트를 저장해 두고 필요할 때 사후 집계해 시계열을 만든다. 집계를 미리 만들어 두면 질문을 바꿀 수 없다.
  - 트레이스는 같은 이벤트에 trace, span, parent 식별자를 차원으로 넣어 만든다. 높은 카디널리티 차원으로 쪼갤 수 없으면 포장만 바꾼 메트릭이라고 본다.
- 설계에 주는 것:
  - 요청 하나(또는 LLM 호출 하나, 토론 라운드 하나)당 넓은 이벤트 한 행을 쓰는 단일 이벤트 테이블을 중심에 둔다. 로그 줄 여러 개를 따로 쌓지 않는다.
  - trace_id, span_id, parent_span_id 컬럼을 이벤트 테이블에 넣어 토론 3라운드와 페르소나 호출을 한 트레이스로 묶는다. 이 글은 정확한 필드명을 주지 않으므로 이름은 우리가 정한다.
  - 집계 테이블을 먼저 만들지 말고 원본 이벤트에서 질의한다. 느려질 때만 머티리얼라이즈드 뷰나 일별 롤업을 추가한다. 이 글은 비용·성능 수치를 주지 않으므로 이 판단은 실측으로 확인해야 한다.
  - 고정 컬럼에는 자주 거르는 값(시각, 서비스, 상태, 지연, 토큰 수)을 두고, 나머지 수십~백 개 차원은 JSONB 한 컬럼에 둔다. 자주 쓰는 키는 나중에 컬럼이나 GIN 인덱스로 올린다.
  - SSE 스트리밍 응답은 시작·끝에서 이벤트를 쓰되, 종료 시점에 한 번 확정해 쓰는 방식을 검토한다. 이는 글의 요청 종료 시 발행 방식을 옮긴 추정이다.
- 스키마 요소: trace, span, parent
- 주의점: 판매사의 개념 글이라 스키마 예시, 저장 비용, 보존, 샘플링, 실측 수치가 없고 Honeycomb 전용 컬럼 저장소를 전제한다. PostgreSQL 행 저장소에서는 JSONB 크기와 인덱스 비용 때문에 그대로 옮기기 어렵다.

## [A080] Trace Context (W3C Recommendation)

- 출처: W3C Distributed Tracing Working Group, 2021, https://www.w3.org/TR/trace-context/
- 종류: 글
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - traceparent 는 version-trace_id-parent_id-trace_flags 4필드를 '-' 로 잇는 고정 길이 헤더다. 예: 00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01
  - trace-id 는 16바이트(소문자 hex 32자), parent-id 는 8바이트(hex 16자), trace-flags 는 8비트(hex 2자), version 은 1바이트(hex 2자, 현재 00, ff 는 금지). 둘 다 전부 0 이면 무효이며 그 헤더는 무시해야 한다.
  - trace-flags 는 비트 필드이고 현재 sampled(최하위 비트) 하나만 쓴다. 호출자의 권고일 뿐 강제가 아니며, sampled 는 parent-id 를 새로 만들 때만 바꿀 수 있다.
  - 8장(비규범)은 trace-id 를 전역 고유하고 무작위로 만들라고 권한다. 짧은 내부 ID 는 왼쪽을 0 으로 채워 16바이트로 만들고, 역으로 줄일 때는 오른쪽 부분을 쓴다. tracestate 는 벤더별 key=value 목록이다.
- 설계에 주는 것:
  - 두 서버 로그 테이블에 같은 trace_id 컬럼을 둔다. 타입은 uuid(128비트, 16바이트)나 bytea(16)가 저장 공간상 유리하다. 헤더와 그대로 대조하려면 char(32) 소문자 hex 도 가능하고, 이 선택은 자료가 정하지 않는다.
  - span_id / parent_span_id 컬럼은 8바이트 값이므로 bytea(8) 나 bigint, 또는 char(16) 로 둔다. 요청 하나가 게이트웨이, 에이전트, LLM 호출, RAG 검색, 토론 라운드로 이어지는 호출 관계를 parent_span_id 로 복원할 수 있다.
  - trace_id 에 인덱스를 걸어 한 요청의 두 서버 로그를 한 번에 모아 본다. 로그 테이블이 여러 개여도 같은 trace_id 컬럼이 조인 키가 된다.
  - trace_flags 는 smallint 한 칸(또는 sampled boolean)으로 충분하다. 비트 필드라 마스크로 읽어야 한다. sampled 는 권고라서 서버가 자기 저장 정책을 따로 정해도 된다.
  - 게이트웨이가 traceparent 를 받거나 새로 만들고 에이전트 서버로 그대로 전달한다. 0 으로만 된 ID 는 저장하지 말고 새로 만든다. 같은 ID 는 SSE 응답 헤더나 첫 이벤트로도 돌려주면 사용자 문의와 로그를 잇기 쉽다.
- 스키마 요소: traceparent, tracestate, version, trace-id, parent-id, trace-flags, sampled
- 주의점: 이 표준은 HTTP 헤더 형식만 정할 뿐 저장 컬럼 타입, 인덱스, 보존, 파티션은 다루지 않는다. 위 컬럼 타입은 조사자의 추정이다. 한 요청 안에서 여러 페르소나가 오가는 구조에 쓸 span 단위는 직접 정해야 한다.

## [A081] Logs Data Model

- 출처: OpenTelemetry Authors, 2026 (OTel spec 1.63.0, Stable), https://opentelemetry.io/docs/specs/otel/logs/data-model/
- 종류: 글
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 로그 레코드 필드는 두 종류다. 거의 항상 있는 이름 붙은 최상위 필드와, 드문 값을 담는 Attribute Collection(키-값)이다. 최상위로 올리려면 '모든 레코드에 필수이거나 자주 나타남'과 '모든 형식에서 의미가 같음' 두 조건을 모두 충족해야 한다.
  - 최상위 필드는 11개다. Timestamp, ObservedTimestamp, TraceId, SpanId, TraceFlags, SeverityText, SeverityNumber, Body, Resource, InstrumentationScope, Attributes, EventName 중 대부분이 optional이다. Timestamp는 uint64 나노초, TraceId/SpanId는 바이트열, TraceFlags는 1바이트다.
  - SeverityNumber는 1~24 정수다. TRACE 1-4, DEBUG 5-8, INFO 9-12, WARN 13-16, ERROR 17-20, FATAL 21-24이고, 17 이상이면 오류로 본다. 크기 비교는 SeverityNumber로 하고, SeverityText는 원문 표기 보존용이다.
  - Body는 AnyValue(문자열이나 구조화된 맵/배열)이고, Resource는 같은 출처의 모든 레코드에서 값이 같다. EventName이 비어 있지 않으면 Event이며 body와 attributes 구조를 유일하게 식별해야 한다. 예외 정보는 Attributes에 exception 시맨틱 규칙으로 넣는다.
- 설계에 주는 것:
  - 고정 컬럼과 JSONB를 나누는 기준을 그대로 쓴다. ts, severity_number, trace_id, span_id, event_name, service(resource), body는 컬럼으로, 그 외 가변 값은 attributes JSONB 한 칸에 둔다.
  - severity는 smallint(1~24 또는 간단히 9/13/17 등)로 저장하고 severity_text는 선택 컬럼으로 둔다. 레벨 필터는 'severity_number >= 17' 같은 범위 비교로 하며 인덱스도 이 숫자에 건다.
  - 시간 컬럼을 둘로 나눈다. 발생 시각 ts(timestamptz)와 수집 시각 observed_ts를 따로 두고, 조회 시 ts가 없으면 observed_ts를 쓴다. SSE 스트리밍 중 늦게 기록되는 로그에도 유용하다.
  - trace_id/span_id 컬럼으로 게이트웨이, 에이전트, 토론 라운드를 한 요청 단위로 묶는다. span_id가 있으면 trace_id도 반드시 채우는 제약을 둔다. trace_id 인덱스를 둔다.
  - 서비스, 인스턴스 같은 Resource 값은 레코드마다 반복 저장하지 말고 별도 resource 테이블 참조나 서비스명 컬럼으로 줄인다. RAG 검색, LLM 호출, 토론 같은 사건 종류는 event_name 컬럼으로 구분하고 종류별 attributes 구조를 문서화한다.
- 스키마 요소: Timestamp, ObservedTimestamp, TraceId, SpanId, TraceFlags, SeverityText, SeverityNumber, Body, Resource, InstrumentationScope, Attributes, EventName
- 주의점: 이 문서는 전송/표현용 논리 모델이라 PostgreSQL 컬럼 타입, 인덱스, 파티션, 보존 기간에 대한 수치나 권고가 없다. 위 설계 시사점 중 컬럼 타입과 인덱스는 이 규격을 바탕으로 한 조사자의 추정이며 자료가 직접 말한 것은 아니다.

## [A082] Context propagation

- 출처: OpenTelemetry, 2026, https://opentelemetry.io/docs/concepts/context-propagation/
- 종류: 글
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 컨텍스트(trace ID, span ID)를 서비스 경계 너머로 전달해 trace, metric, log 를 서로 연결한다. 기본 전파는 W3C TraceContext 의 traceparent 헤더이고 형식은 <version>-<trace-id>-<parent-id>-<trace-flags>, 예는 00-a0892f3577b34da6a3ce929d0e0e4736-f03067aa0ba902b7-01 이다.
  - SDK 는 로그 레코드에 Trace ID 와 Span ID 를 주입해, 서비스를 가로질러 같이 속한 로그를 묶어 볼 수 있게 한다.
  - metric 도 컨텍스트로 호출 경로별(예: POST /cart/add > GET /product 는 초당 330건, 평균 130ms)로 집계할 수 있다.
  - 보안: 외부에서 들어오는 trace 헤더는 위조될 수 있어 무시하거나 정제하고, 외부로 나가는 컨텍스트에는 내부 구조가 드러나지 않게 한다. baggage 에는 자격증명, API 키, PII 를 넣지 않는다.
- 설계에 주는 것:
  - 모든 로그 테이블에 trace_id(32자 hex, 또는 uuid/bytea 16바이트)와 span_id(16자 hex, 8바이트)와 parent_span_id 컬럼을 두고, 게이트웨이와 에이전트가 같은 trace_id 를 행에 기록한다.
  - 게이트웨이는 traceparent 헤더로 에이전트에 ID 를 전달하고, 에이전트는 추출한 값으로 자기 span 을 만들어 parent_span_id 에 게이트웨이 span 을 저장한다. LLM 호출, RAG 검색, 토론 라운드를 각각 span 행으로 두면 한 요청의 흐름을 trace_id 하나로 복원할 수 있다.
  - trace_id 에 인덱스를 걸고 시간 파티션과 함께 쓴다. 이 점은 자료에 직접 없고 우리 추정이다.
  - 외부 클라이언트가 보낸 traceparent 는 그대로 신뢰하지 말고 게이트웨이에서 새로 발급하거나 검증한 뒤 저장한다. 외부 LLM API 로 나가는 호출에는 내부 trace 헤더를 붙이지 않는다.
  - baggage 성격의 값(사용자 식별자 등)을 로그 컬럼이나 전파 헤더에 넣을 때 PII, 키, 자격증명은 제외하고 필요하면 해시나 내부 ID 로 대체한다.
- 스키마 요소: traceparent, trace-id, parent-id, trace-flags, Trace ID, Span ID, baggage
- 주의점: 개념 설명 문서라 테이블 스키마, 인덱스, 보존 기간 같은 저장 설계는 없고 ID 전파와 보안 원칙만 근거가 된다. SSE 스트리밍이나 토론 라운드 같은 장기 작업에서 span 을 어떻게 나눌지는 다루지 않는다.

## [A083] Distributed Tracing - we've been doing it wrong

- 출처: Cindy Sridharan (copyconstruct), 2019, https://copyconstruct.medium.com/distributed-tracing-weve-been-doing-it-wrong-39fc92a857df
- 종류: 글
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - 스팬은 너무 낮은 단위다. 디버깅에 필요한 것은 전체 트레이스가 아니라 '무엇이 잘못됐나'를 요약한 상위 추상(백트레이스에 해당)과 그 주변 맥락이다.
  - 트레이스 뷰(간트 차트)는 구현 방식을 그대로 보여 줄 뿐이라 사람이 스팬을 일일이 훑어야 하고, 가설을 빠르고 싸게 검증하는 디버깅에 맞지 않는다.
  - 대안은 서비스 중심 뷰다. 이상치 요청만의 지연 분포, SLO 미달 때의 지연 분포, 재시도가 잦은 요청의 태그, 의존 서비스별 지연 분해를 스팬을 열기 전에 먼저 보여 준다.
  - 스팬 원본(특히 샘플링 안 한 것)은 보존 가치가 있다. 그것을 집계해 서비스 토폴로지와 트레이스 비교(배포 전후 응답시간)를 만드는 쪽이 낫다고 본다. 수치와 스키마 예시는 없다.
- 설계에 주는 것:
  - 스팬 원본 행(span 테이블)은 유지하되 사람이 직접 읽는 용도로 쓰지 않는다. 요청 단위 요약 테이블(요청 1행, 상태·총 지연·가장 느린 단계·재시도 수·오류 단계)을 따로 두어 먼저 조회한다. 이는 글의 주장에서 추정한 설계다.
  - 토론 검토 절차는 라운드·페르소나 단위 요약 행(라운드별 지연, 토큰, 실패 여부)을 두고 LLM 호출 스팬은 그 아래 상세로 둔다. 서비스 중심 질문(이상치 요청, 재시도 많은 요청)에 스팬 조인 없이 답하기 위해서다.
  - 이상치 질의를 위해 요청 요약 행에 latency_ms, status, retry_count, 의존 대상별 지연 분해 컬럼을 두고 (서비스, 시각) 복합 인덱스를 둔다. 글이 든 질의 예(SLO 미달 시 지연 분포, 의존 서비스별 분해)에서 따온 것이다.
  - 스팬은 trace_id 로 묶고 부모 span_id 와 서비스 이름(게이트웨이, 에이전트)을 남겨 두 서버 간 비교와 배포 전후 집계가 가능하게 한다. 스팬 테이블은 시간 파티션으로 짧게 보존하고 요약 테이블은 길게 보존하는 안은 글에 없는 조사자의 추정이다.
  - SSE 스트리밍처럼 길게 도는 요청은 전체 스팬 대신 이상 구간(느린 단계, 오류 단계)을 요약 행에 표시해 두면 가설 검증형 조회가 쉬워진다.
- 주의점: 저장 스키마, 수치, 운영 사례가 없는 UI·개념 비판 글이라 테이블 구조는 주장에서 추정해야 한다. 마이크로서비스 수백 개를 전제로 쓴 글이어서 서버 두 개 규모에는 과하다.

## [A084] Tracing at Slack: Thinking in Causal Graphs

- 출처: Suman Karumuri, Slack Engineering, 2020, https://slack.engineering/tracing-at-slack-thinking-in-causal-graphs/
- 종류: 글
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 트레이스를 SpanEvent 의 인과 그래프로 모델링하고, 스팬 하나를 테이블의 한 행으로 저장한다. 덕분에 SQL 로 바로 질의할 수 있다. Twitter 는 6개 테이블로 쪼개 질의가 어려웠다고 비교한다.
  - SpanEvent 는 평평한 구조다. 중첩 리스트(annotation)는 span type 이 다른 자식 스팬으로 표현하고, 모든 부가 정보는 타입이 있는 tags 로 둔다. 종료 시각 대신 duration 을 저장해 뺄셈 없이 읽는다.
  - 운영 수치는 하루 약 3.1억 트레이스, 약 85억 스팬, 약 2TB 다. 클라이언트 요청의 1%를 샘플링하고, 트래픽이 적은 서비스는 100% 추적한다. 대형 서비스는 1~2%를 샘플링한다.
  - 저장은 Kafka 에서 실시간 저장소(Honeycomb, 지연 5초 미만)와 데이터 웨어하우스(Presto, 지연 2시간)로 나뉜다. 클라이언트 로그도 같은 SpanEvent 형식으로 보내 트레이스와 로그를 같은 파이프라인에 태웠다.
- 설계에 주는 것:
  - 스팬 테이블은 한 스팬이 한 행인 평평한 단일 테이블로 둔다. 컬럼은 id, parent_id, trace_id, name, type, span_type, start_timestamp, duration, tags 로 잡는다. 정규화로 테이블을 쪼개지 않는다.
  - 시작 시각과 duration_micros(bigint)를 저장하고 종료 시각 컬럼은 두지 않는다. LLM 호출 지연, RAG 검색 시간, 토론 라운드 시간을 duration 으로 바로 집계할 수 있다.
  - tags 는 JSONB 한 컬럼으로 두되, 자주 거르는 값(persona, round, model, endpoint)은 예약 키로 정하거나 별도 컬럼으로 승격한다. 타입이 있는 값으로 저장한다는 점이 핵심이다.
  - 토론 3라운드와 페르소나 호출은 parent_id 로 이어 인과 그래프로 만든다. 한 요청 전체는 trace_id 로 묶는다. 인덱스는 (trace_id), (parent_id), (start_timestamp)를 우선 후보로 본다. 이 인덱스 선택은 자료에 없는 조사자의 추정이다.
  - 애플리케이션 로그도 같은 스팬 형식의 이벤트(duration 0 인 스팬)로 저장하면 테이블 하나로 로그와 트레이스를 함께 질의할 수 있다. 쓰기 경로는 앱에서 바로 쓰지 않고 버퍼를 거쳐 비동기로 보내 장애 때도 기록이 남게 한다. 샘플링 비율은 서비스별로 달리 둔다.
- 스키마 요소: SpanEvent, Id, Timestamp, Duration, Parent Id, Trace Id, Name, Type, Tags, Span type, id, parent_id, trace_id, name, start_timestamp_micros, duration_micros, tags, key, v_type, v_str, service_name
- 주의점: Slack 은 하루 85억 스팬 규모에서 Kafka, Honeycomb, Presto 를 쓰는 환경이라 PostgreSQL 한 대에 그대로 옮기기 어렵다. 인덱스나 파티션 설계는 글에 없고, 글은 PostgreSQL 이나 LLM 로그를 다루지 않는다.

## [A085] A simple way to get more value from tracing

- 출처: Dan Luu (Twitter 추적 인프라 팀의 작업을 정리), 2020, https://danluu.com/tracing-analytics
- 종류: 글
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 기존 스키마는 trace 안에 span, span 안에 annotation 이 든 집합의 집합이었다. trace 단위 색인과 요약이 없어서 trace 하나를 질의하려면 span 을 전부 읽고 그래프를 다시 만들어야 했다. 그래서 사람들은 '조건에 맞는 span 몇 개 가져오기' 만 실행했다.
  - 해결은 날짜별 파티션 표 6개였다. trace_index, span_index, anno_index, span_metrics, flat_annotation, trace_graph 이다. 자주 묻는 질의가 많은 일을 하지 않도록 구조를 잡았고, SQL(Presto) 로 질의했다. 이 표들만으로 추적이 본전을 뽑았다고 한다.
  - 샘플링 결정이 여러 곳에 흩어져 있어 실제 비율을 알 수 없었다. RPC 마다 따로 샘플링해서 leaf 근처의 1-span trace 가 대부분이 됐다. 해법은 부모 포인터가 없을 때만 traceid 를 만들고 샘플링을 결정하는 것이다. 이러면 샘플된 trace 는 완결된다. 또 trace id 를 DB 키로 쓰면 1M span trace 가 같은 키에 쓰기 1M 번을 몰아서 hot key 로 거절된다. collector 를 큐로 바꿔 쓰기를 분산했고 GC 튜닝만으로 collector 장애가 약 100배 줄었다.
  - 시계 오차 보정이 없어 같은 호스트 안에서도 음수 duration 이 나왔다. 작업량은 2인년 미만이고, 몇 주 만에 본전을 넘겼다. 추적과 메트릭은 상호보완이어서 SQL join 으로 합칠 때 가장 흥미로운 분석이 나온다고 한다.
- 설계에 주는 것:
  - 로그를 한 덩어리 JSON 이나 blob 으로 두지 말고 계층별로 나눈다. 요청(trace) 요약 표, 단계(span) 표, 가변 속성 표로 가른다. 우리 구조로는 요청 1건당 1행인 요약 표와 LLM 호출·RAG 검색·토론 라운드를 담는 span 표가 대응한다.
  - 요청 요약 표에는 root 여부, 엔드포인트, 상태 같은 자주 거르는 값을 컬럼으로 둔다. span 표에는 duration 같은 계산 값을 미리 저장한 컬럼을 둔다(span_metrics 방식). 자주 쓰는 표준 속성(payload 크기, 시작·종료 시각)은 컬럼으로 승격한다.
  - 자주 쓰지 않는 속성은 flat_annotation 처럼 key/value 행이나 JSONB 로 따로 둔다. 컬럼으로 승격한 속성에 없는 것을 물을 때의 탈출구다.
  - 표를 날짜별로 파티션한다. 보존은 파티션 단위 삭제로 처리한다. 이 글이 직접 보존 기간을 말하지는 않으므로, 파티션 삭제는 날짜 파티션 구조에서 따라오는 추론이다.
  - trace_id 를 유일 키로 한 행에 이벤트를 계속 덧붙이지 않는다. span 마다 행을 INSERT 하고, 쓰기는 큐나 배치로 분산한다. 샘플링을 쓴다면 시작 지점 한 곳에서만 결정하고 그 비율을 trace 행에 기록해 두어야 집계가 편향되지 않는다. 부모 id 컬럼과 단조 시계 기준 시각을 함께 둔다.
- 스키마 요소: trace_index, span_index, anno_index, span_metrics, flat_annotation, trace_graph
- 주의점: Twitter 규모의 분산 RPC 추적 이야기다. 저장소가 Presto/Scalding 이고 컬럼 단위 스키마나 인덱스 정의는 나오지 않아서, PostgreSQL 의 타입·인덱스·파티션 문법으로 옮기는 부분은 우리가 정해야 한다. 샘플링 편향 논의는 우리처럼 전수 기록하면 해당이 적다.

## [A086] Metrics, tracing, and logging

- 출처: Peter Bourgon, 2017, https://peter.bourgon.org/blog/2017/02/21/metrics-tracing-and-logging
- 종류: 글
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - 메트릭의 정의 특성은 집계 가능성이다. 게이지(마지막 값 우선), 카운터(합산), 히스토그램(시간 버킷 요약)으로 합쳐진다.
  - 로그의 정의 특성은 개별 이벤트다. 디버그·에러 메시지, 감사 이벤트(audit trail), 요청별 메타데이터가 예시다.
  - 트레이스의 정의 특성은 요청 범위(request-scoped)다. 외부 RPC 소요 시간, 실행한 SQL 문, 상관 ID(correlation ID)처럼 한 요청의 생애에 묶이는 정보다.
  - 운영 비용은 메트릭이 가장 낮고(압축이 잘 됨) 로그가 가장 높으며, 로그량이 처리 중인 실제 트래픽 양을 넘기도 한다. 트레이스는 중간이다. 수치 실측은 없다.
- 설계에 주는 것:
  - 테이블을 성격별로 나눈다. 개별 이벤트 로그(events), 요청 범위 트레이스(요청 1건에 묶인 span), 집계용 메트릭(시간 버킷별 합계)을 한 테이블에 섞지 않는다.
  - 요청 범위 정보(LLM 호출 시간, RAG 검색 쿼리, 토론 라운드별 소요)는 모든 행에 correlation/request ID 컬럼을 두고 인덱스를 건다. 게이트웨이와 에이전트 서버를 같은 ID로 이어 붙이기 위해서다.
  - 로그는 가장 빨리 커지므로 시간 기준 파티션과 짧은 보존 기간을 둔다. 감사성 이벤트는 별도 테이블로 분리해 보존을 길게 가져간다.
  - 토큰 수, 지연 같은 수치는 원본 이벤트에서 매번 세지 말고 시간 버킷 롤업(카운터는 합, 게이지는 마지막 값, 지연은 히스토그램 버킷) 테이블로 따로 집계해 둔다.
  - 요청과 무관한 정보(프로세스 시작, 컴포넌트 진단, 문서 적재 배치)는 request ID가 없을 수 있다. 해당 컬럼을 nullable 로 두거나 별도 테이블로 분리한다.
- 주의점: 개념 분류용 짧은 글이고 스키마, 필드 목록, 실측 수치가 없다. 테이블·인덱스·파티션 결론은 이 글에서 직접 나온 것이 아니라 분류 틀에서 추론한 것이다.

## [A087] Logging v. instrumentation

- 출처: Peter Bourgon, 2016, https://peter.bourgon.org/blog/2016/02/07/logging-v-instrumentation.html
- 종류: 글
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - 서비스는 조치 가능한 정보만 로그로 남긴다. 사람이 읽을 심각한 오류와 기계가 읽을 구조화 데이터 두 종류뿐이다.
  - 사람용 로그는 드물어야 하고 문제가 없으면 조용해야 한다. 기계용 로그는 버전 있는 스키마로 잘 정의한다.
  - 로그는 비싸다. 요청마다 로그를 남기는 것은 거의 확실히 실수이고, 대량 데이터는 계측(카운터·게이지·히스토그램)이 맞다. 예시 지표는 RED(요청률·오류율·지속시간)와 USE(사용률·포화·오류)다.
  - 로그는 이벤트 스트림으로 보고 stdout 에 쓰며 라우팅과 저장은 인프라가 맡는다(12factor). 운영 로그 레벨은 하나로 두고 런타임 레벨 설정을 피한다.
- 설계에 주는 것:
  - DB 로그 테이블은 두 종류로 나눈다. 하나는 장애·예외 같은 소수의 오류 이벤트 테이블이고, 다른 하나는 토론 결론, 과금 근거 같은 후처리 대상 이벤트 테이블이다.
  - 요청별 HTTP 접근 로그, SSE 청크, 토큰 단위 이벤트는 DB 에 넣지 않는다. 카운터·히스토그램 같은 지표(Prometheus 류)나 집계 컬럼으로 처리한다.
  - 기계 소비용 이벤트 테이블에는 event_type 과 schema_version 컬럼을 두고 payload 는 JSONB 로 저장해 스키마를 버전으로 관리한다.
  - DB 쓰기는 앱이 직접 저장소를 관리하기보다 stdout 이벤트 스트림을 수집기가 적재하는 구조를 검토한다. 최소한 로그 쓰기 실패가 요청 경로를 막지 않게 분리한다.
  - 지표 성격의 값(요청 수, 지연, 오류 수, 큐 깊이)은 로그 행이 아니라 RED/USE 기준의 별도 집계 테이블이나 계측 시스템에 둔다. 로그 레벨 컬럼은 단순하게 유지한다.
- 스키마 요소: http_request_duration
- 주의점: 글쓴이 의견이고 수치 근거는 없다. 또 DB 테이블 설계가 아니라 로그와 계측의 역할 구분 원칙만 다룬다. LLM 호출·RAG·토론 감사 기록처럼 조치 가능성과 무관하게 남겨야 하는 이력은 이 기준만으로 판단할 수 없다.

## [C025] robbert229/jaeger-postgresql (Jaeger 저장 플러그인의 PostgreSQL 구현)

- 출처: robbert229 (GitHub), 연도 미기재, https://github.com/robbert229/jaeger-postgresql
- 종류: 코드 저장소
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 스팬을 services, operations, spans 세 테이블로 정규화한다. 서비스명과 작업명은 별도 테이블에 한 번만 저장하고 spans 는 BIGINT 외래 키로 참조한다.
  - 가변 속성(tags, process_tags, logs, refs)은 JSONB 한 열에 넣고, 조회에 쓰는 start_time, duration, service_id, operation_id, trace_id 는 일반 열로 둔다. tags 에 GIN 인덱스는 없다.
  - 보존은 파티션이 아니라 DELETE FROM spans WHERE start_time < prune_before (CleanSpans)로 한다. spans 는 파티션 없는 단일 테이블이고 크기는 pg_total_relation_size('spans')로 잰다.
  - 쓰기는 스팬당 INSERT 한 건(InsertSpan)이고, services 와 operations 는 ON CONFLICT DO NOTHING 으로 upsert 한다. 성능 수치와 벤치마크는 자료에 없다.
- 설계에 주는 것:
  - 서비스명, 단계명, 페르소나명처럼 값 종류가 적고 반복되는 문자열은 lookup 테이블(id BIGSERIAL + name UNIQUE)로 빼거나 PG ENUM 으로 둔다. 로그 행 크기를 줄이는 방법으로 쓸 수 있다.
  - 공통 조회 열(시간, 소요시간, 서비스, 작업, trace_id)은 일반 열로 두고, 이벤트별로 다른 내용(LLM 요청 파라미터, RAG 검색 조건, 토론 라운드별 발언)은 JSONB 로 둔다. 3라운드 토론의 라운드와 페르소나는 자주 거르므로 JSONB 가 아니라 열로 빼는 편이 낫다.
  - 인덱스는 trace_id(한 요청의 전체 이력 조회), start_time(기간 조회와 보존 삭제), (operation_id, service_id) 복합으로 최소 구성한다. 자료의 인덱스에는 중복이 있다. UNIQUE 가 이미 인덱스를 만드는데 idx_services_name 을 또 만들었고, start_time 단독 인덱스는 (start_time, duration) 복합과 겹친다. 그대로 베끼지 않는다.
  - 보존은 시간 기준 DELETE 로 구현돼 있어 대량 삭제 시 bloat 와 vacuum 부담이 생긴다. 우리는 start_time 기준 range 파티션을 두고 파티션 단위로 DROP 하는 쪽을 검토할 가치가 있다. 이 부분은 자료에 없는 추론이다.
  - trace_id 를 BYTEA 로 저장하고 span_id 를 PK 로 쓰지 않았다(Zipkin 호환상 유일하지 않아서 hack_id BIGSERIAL 을 PK 로 둠). 우리 SSE 요청 하나를 trace_id 로 묶어 게이트웨이와 에이전트 로그를 잇는 구조에 참고된다. 우리는 UUID 타입이 더 자연스럽다.
- 스키마 요소:
  - internal/sql/migrations/001_initial.sql: CREATE TYPE SPANKIND AS ENUM ('server','client','unspecified','producer','consumer','ephemeral','internal')
  - 001_initial.sql: services(id BIGSERIAL PRIMARY KEY, name TEXT NOT NULL UNIQUE)
  - 001_initial.sql: operations(id BIGSERIAL PRIMARY KEY, name TEXT NOT NULL, service_id BIGINT REFERENCES services(id) NOT NULL, kind SPANKIND NOT NULL, UNIQUE (name, kind, service_id))
  - 001_initial.sql: spans(hack_id BIGSERIAL PRIMARY KEY, span_id BYTEA NOT NULL, trace_id BYTEA NOT NULL, operation_id BIGINT REFERENCES operations(id) NOT NULL, flags BIGINT NOT NULL, start_time TIMESTAMP NOT NULL, duration INTERVAL NOT NULL, tags JSONB, service_id BIGINT REFERENCES services(id) NOT NULL, process_id TEXT NOT NULL, process_tags JSONB NOT NULL, warnings TEXT[], logs JSONB, kind SPANKIND NOT NULL, refs JSONB NOT NULL)
  - 002_indexes.sql: idx_trace_id ON spans (trace_id); idx_services_name ON services(name); idx_operations_name ON operations(name); idx_spans_operation_service ON spans(operation_id, service_id); idx_spans_start_duration ON spans(start_time, duration); idx_spans_start_time ON spans(start_time); idx_spans_duration ON spans(duration)
  - internal/sql/query.sql: InsertSpan, UpsertService/UpsertOperation (ON CONFLICT DO NOTHING), GetTraceSpans (WHERE trace_id = ...), FindTraceIDs (service/operation/start_time/duration 선택 필터, LIMIT num_traces), CleanSpans (DELETE FROM spans WHERE start_time < prune_before), GetSpansDiskSize (pg_total_relation_size('spans')), GetSpansCount
- 주의점: 이 스키마는 Jaeger 스팬 모델용이라 LLM 토큰 수, 프롬프트와 응답 본문, RAG 청크 같은 항목이 없고 파티션과 성능 측정도 없다. start_time 이 TIMESTAMP(시간대 없음)이고 002_indexes.sql 의 Down 구문(DROP INDEX ... ON ...)은 PG 문법상 틀려서, 이 저장소는 참고용이지 검증된 설계가 아니다.

## [C026] timescale/promscale_extension: PostgreSQL 추적 스키마 (012-tracing, 015-tracing-redesign, 007-tracing-tags, 009-tracing-views)

- 출처: Timescale (promscale_extension, 보관 처리됨), 2021-2022, https://github.com/timescale/promscale_extension
- 종류: 코드 저장소
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 012 의 초기 설계는 반복되는 태그를 _ps_trace.tag_key(key 유일) 와 _ps_trace.tag(key, value 유일, 64개 해시 파티션)로 정규화했다. 스팬 본체에는 span_tags·resource_tags 를 jsonb(tag_map) 로 두고 GIN(jsonb_path_ops) 인덱스를 걸었다.
  - 015 에서 trace_id 를 uuid 도메인에서 전용 타입으로 바꾸려고 link·event·span·tag 테이블을 DROP 하고 데이터를 버렸다. tag 는 해시 파티션을 없애고 PRIMARY KEY(id) 하나와 (key, jsonb_digest(value)) 유일 인덱스로 바꿨다. 이유는 주석에 있다. value 가 커서 (key, value) 를 인덱스에 담을 수 없다.
  - span·event·link 는 시간 기준 하이퍼테이블이고 chunk_time_interval 은 012 에서 약 8시간(07:57:57 등 어긋난 값)이었다가 015 에서 1 hours 로 줄었다. 압축은 라이선스가 apache 가 아닐 때만 켜고, segmentby 대신 compress_orderby='trace_id,span_id,start_time' 을 쓰며 1시간 주기 add_job 으로 압축한다.
  - span 의 PRIMARY KEY 는 (span_id, trace_id, start_time) 이고 (trace_id, parent_span_id) INCLUDE (span_id) 인덱스가 재귀 CTE 로 트레이스 트리를 따라가는 용도다. 쓰기 권한은 prom_writer 에게 SELECT, INSERT 만 주고 UPDATE, DELETE 는 prom_modifier 로 분리했다. 보존 정책은 이 파일들에서 찾지 못했다.
- 설계에 주는 것:
  - 로그 본체는 시간 기준 파티션 테이블로 두고, 자주 반복되는 문자열 값(model, persona, 도구 이름)은 작은 조회 테이블로 분리한 뒤 bigint id 로 참조한다. operation 테이블이 (service_name_id, span_name, span_kind) 유일 제약으로 같은 방식을 쓴다.
  - 자유 속성은 jsonb 한 칼럼(attributes)에 담고 GIN jsonb_path_ops 인덱스를 건다. 자료가 이 연산자 클래스를 고른 이유로 든 것은 json_ops 보다 쓰기가 빠르다는 점이다. 자주 거르는 필드(status, model, run_id)는 별도 칼럼과 B-tree 로 뺀다.
  - 상위 실행(요청·토론 세션)과 하위 단계(라운드·페르소나 호출)는 trace_id, span_id, parent_span_id 로 연결하고 (trace_id, parent_span_id) INCLUDE (span_id) 인덱스를 둔다. 트리는 재귀 CTE 로 읽는다. 상태와 종류는 enum(ok/error, internal/client 등)으로 둔다.
  - SSE 처럼 한 호출 안에서 생기는 부분 사건(토큰 청크, 도구 호출, 오류)은 span 과 분리한 event 테이블에 (time, trace_id, span_id, event_nbr, name, tags) 로 쌓는다. 시간을 파티션 키로 두고 조회는 (trace_id, span_id) B-tree 로 한다.
  - 파티션 단위는 시간으로 하되 청크 크기는 실측 후 정한다. 자료도 약 8시간에서 1시간으로 바꿨다. 쓰기 계정에 INSERT 만 주고 UPDATE, DELETE 는 별도 역할로 나누면 로그가 변조되지 않는다. 식별자 타입을 바꾸면 데이터를 버려야 하니 처음부터 trace_id 타입을 확정한다. 보존 삭제는 이 자료에 없으니 일반 PG 라면 파티션 DROP 으로 별도 설계한다.
- 스키마 요소:
  - migration/incremental/012-tracing.sql: _ps_trace.tag_key (id BIGINT GENERATED ALWAYS AS IDENTITY PK, tag_type, key tag_k; UNIQUE INDEX (key) INCLUDE (id, tag_type))
  - 012-tracing.sql: _ps_trace.tag (id, tag_type, key_id, key REFERENCES tag_key(key) ON DELETE CASCADE, value tag_v; UNIQUE (key, value) INCLUDE (id, key_id); PARTITION BY HASH (key), tag_1..tag_64 MODULUS 64)
  - 012-tracing.sql: _ps_trace.operation (id, service_name_id, span_kind, span_name; UNIQUE (service_name_id, span_name, span_kind))
  - 012-tracing.sql: _ps_trace.schema_url (id, url UNIQUE), _ps_trace.instrumentation_lib (id, name, version, schema_url_id REFERENCES schema_url(id); UNIQUE(name, version, schema_url_id))
  - 012-tracing.sql: _ps_trace.span (trace_id, span_id, parent_span_id, operation_id, start_time, end_time, duration_ms GENERATED STORED, trace_state, span_tags, dropped_tags_count, event_time tstzrange, dropped_events_count, dropped_link_count, status_code, status_message, instrumentation_lib_id, resource_tags, resource_dropped_tags_count, resource_schema_url_id; PRIMARY KEY (span_id, trace_id, start_time); CHECK (start_time <= end_time))
  - 012-tracing.sql 스팬 인덱스: BTREE (trace_id, parent_span_id) INCLUDE (span_id); GIN (span_tags jsonb_path_ops); BTREE (operation_id); GIN (resource_tags jsonb_path_ops)
  - 012-tracing.sql: _ps_trace.event (time, trace_id, span_id, event_nbr, name, tags, dropped_tags_count; GIN (tags jsonb_path_ops); BTREE (trace_id, span_id))
  - 012-tracing.sql: _ps_trace.link (trace_id, span_id, span_start_time, linked_trace_id, linked_span_id, link_nbr, trace_state, tags, dropped_tags_count; BTREE (trace_id, span_id); GIN (tags jsonb_path_ops))
  - 012-tracing.sql 하이퍼테이블: span(start_time), event(time), link(span_start_time), partitioning_column trace_id, number_partitions 1, chunk_time_interval '07:57:57.345608' 등, compress_segmentby 'trace_id,span_id'
  - migration/incremental/015-tracing-redesign.sql: DROP TABLE _ps_trace.link/event/span/tag CASCADE; span_kind enum ('unspecified','internal','server','client','producer','consumer'); status_code enum ('unset','ok','error')
  - 015-tracing-redesign.sql: _ps_trace.tag (id PK, key_id, tag_type, key REFERENCES tag_key(key) ON DELETE CASCADE, value _ps_trace.tag_v; UNIQUE INDEX tag_key_value_id_key_id_key_idx ON (key, _prom_ext.jsonb_digest(value)) INCLUDE (id, key_id))
  - 015-tracing-redesign.sql: chunk_time_interval '1 hours', compress_orderby 'trace_id,span_id,start_time' (event 는 time, link 는 span_start_time), _ps_trace.execute_tracing_compression_job 을 add_job INTERVAL '1 hour' 로 등록
  - 015-tracing-redesign.sql 권한: prom_writer 는 SELECT, INSERT 만, prom_modifier 는 SELECT, INSERT, UPDATE, DELETE. span 소유자 prom_admin
  - migration/idempotent/009-tracing-views.sql: ps_trace.span, ps_trace.event, ps_trace.link 뷰
  - migration/idempotent/007-tracing-tags.sql: _ps_trace.tag_map_denormalize, ps_trace.tag_map_object_field, ps_trace.tag_v_eq 등 태그 비교 함수
- 주의점: 타임스케일DB 하이퍼테이블, 압축 작업, 전용 타입(tag_map, trace_id)에 기대는 설계라 일반 PostgreSQL 에 그대로 옮기기 어렵고, 보존 삭제 정책은 읽은 네 파일에서 찾지 못했다. 또한 OpenTelemetry 트레이스 중심이라 LLM 토큰·비용·프롬프트 본문 같은 칼럼은 없고, 007·009 는 함수와 뷰 위주라 끝까지 정독하지 않았다.

## [C027] timescale/promscale pkg/migrations/sql (추적 스키마 마이그레이션)

- 출처: Timescale, 2021-2022 (보관 처리됨), https://github.com/timescale/promscale
- 종류: 코드 저장소
- 열람 수준: partial
- 근거 수준: production_case
- 핵심 내용:
  - 추적 데이터를 span / event / link 세 테이블로 나눈다. 스팬은 start_time 기준 시간 파티션(Timescale 하이퍼테이블)이고 event, link 는 time 기준이다. 청크 간격은 약 8시간(07:57:57 같은 어긋난 값)이다.
  - 반복되는 문자열(서비스명, 스팬명, 태그 키·값, 계측 라이브러리, schema_url)은 별도 사전 테이블(_ps_trace.operation, tag_key, tag, instrumentation_lib, schema_url)에 한 번만 저장하고 span 은 id 로 참조한다. 태그 테이블은 key 해시로 64개 파티션이다.
  - span 의 가변 속성은 span_tags / resource_tags (jsonb 도메인 tag_map, 객체만 허용) 에 담고 GIN(jsonb_path_ops) 인덱스를 건다. 주석에 'jsonb_ops 보다 적재가 빠르다'고 적혀 있다.
  - 보존은 파티션(청크) 단위 drop 으로 처리한다. ps_trace.set_trace_retention_period(interval) 로 기간을 설정하고 maintenance.sql 이 만료 청크를 지운다. Timescale 이 없으면 일반 테이블로 동작하고 압축은 확장이 있을 때만 켠다.
- 설계에 주는 것:
  - 로그를 용도별로 나눈다: 실행(run/trace) 단위 헤더 테이블, 스팬성 단계 테이블(LLM 호출, RAG 검색, 토론 라운드), 이벤트 테이블(SSE 청크나 토큰 이벤트 같은 세부). span/event/link 분리 방식을 따른다.
  - 시간 컬럼(start_time/time)을 모든 테이블의 파티션 키로 두고 PK 에 포함한다(span PK = span_id, trace_id, start_time). PG 선언적 파티션이면 일 또는 주 단위 RANGE 로 옮기고, 보존은 파티션 DROP 으로 처리하면 DELETE 부하와 bloat 가 없다.
  - duration_ms 는 GENERATED ALWAYS AS (extract(epoch from end_time-start_time)*1000) STORED 로 두고 CHECK(start_time<=end_time) 를 건다. 지연 시간을 저장 오류 없이 일관되게 얻는다.
  - model, persona, 서비스명처럼 값 종류가 적고 반복되는 문자열은 사전 테이블(operation 방식, UNIQUE(service_name_id, span_name, span_kind)) 이나 ENUM(span_kind, status_code 방식)으로 뺀다. 단 적재 시 id 조회가 필요해 쓰기 경로가 복잡해진다.
  - 가변 속성은 jsonb 한 컬럼에 담되 CHECK(jsonb_typeof='object') 도메인을 걸고 GIN(jsonb_path_ops) 를 쓴다. 트리 조회용으로 BTREE(trace_id, parent_span_id) INCLUDE(span_id) 를 두면 토론 라운드 같은 부모-자식 재귀 CTE 에 쓸 수 있다. 자주 거르는 값은 jsonb 대신 일반 컬럼으로 뺀다.
- 스키마 요소:
  - pkg/migrations/sql/preinstall/010-tracing.sql: _ps_trace.span (trace_id uuid 도메인, span_id bigint, parent_span_id bigint NULL, operation_id bigint, start_time timestamptz, end_time timestamptz, duration_ms double precision GENERATED STORED, trace_state, span_tags ps_trace.tag_map, dropped_tags_count int, event_time tstzrange, dropped_events_count, dropped_link_count, status_code ps_trace.status_code, status_message text, instrumentation_lib_id, resource_tags tag_map, resource_dropped_tags_count, resource_schema_url_id, PRIMARY KEY (span_id, trace_id, start_time), CHECK (start_time <= end_time))
  - span 인덱스: BTREE (trace_id, parent_span_id) INCLUDE (span_id); GIN (span_tags jsonb_path_ops); BTREE (operation_id); GIN (resource_tags jsonb_path_ops)
  - _ps_trace.event (time timestamptz, trace_id, span_id, event_nbr int, name text, tags tag_map, dropped_tags_count) 인덱스: GIN(tags jsonb_path_ops), BTREE(trace_id, span_id)
  - _ps_trace.link (trace_id, span_id, span_start_time, linked_trace_id, linked_span_id, link_nbr int, trace_state, tags, dropped_tags_count) 인덱스: BTREE(trace_id, span_id), GIN(tags)
  - _ps_trace.operation (id bigint identity PK, service_name_id, span_kind ps_trace.span_kind, span_name text, UNIQUE(service_name_id, span_name, span_kind))
  - _ps_trace.tag_key (id, tag_type smallint 비트맵, key; UNIQUE INDEX(key) INCLUDE(id, tag_type)); _ps_trace.tag (id, tag_type, key_id, key REFERENCES tag_key(key) ON DELETE CASCADE, value jsonb, UNIQUE(key,value) INCLUDE(id,key_id)) PARTITION BY HASH(key) 64개 (MODULUS 64)
  - _ps_trace.instrumentation_lib (id, name, version, schema_url_id REFERENCES schema_url(id), UNIQUE(name, version, schema_url_id)); _ps_trace.schema_url (id, url UNIQUE)
  - ENUM ps_trace.span_kind (SPAN_KIND_UNSPECIFIED/INTERNAL/SERVER/CLIENT/PRODUCER/CONSUMER), ps_trace.status_code (STATUS_CODE_UNSET/OK/ERROR); 도메인 trace_id, tag_k, tag_v, tag_map
  - pkg/migrations/sql/idempotent/maintenance.sql: ps_trace.set_trace_retention_period(interval), get_trace_retention_period(), _prom_catalog.default key 'trace_retention_period'
- 주의점: preinstall/010-tracing.sql 은 끝까지, base.sql 등은 훑기만 했고 이후 versions/015-tracing-redesign.sql 과 쓰기 경로(Go 코드)는 열지 않았다. 청크 간격과 보존 처리는 TimescaleDB 하이퍼테이블이 전제라 순수 PostgreSQL 에서는 선언적 파티션과 pg_partman 류로 따로 구현해야 한다.

## [C028] openzipkin/zipkin 저장소 스키마 (mysql.sql, zipkin2-schema.cql)

- 출처: OpenZipkin, 2026 (master 브랜치 기준), https://github.com/openzipkin/zipkin
- 종류: 코드 저장소
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - MySQL v1 스키마는 스팬 한 건을 zipkin_spans 한 행으로 두고, 주석과 태그는 zipkin_annotations 로 분리한다. 두 테이블은 (trace_id_high, trace_id, span_id) 로 이어진다.
  - zipkin_spans 의 PK 는 (trace_id_high, trace_id, id) 이다. 보조 인덱스는 4개(trace_id 쌍, name, remote_service_name, start_ts)이고, start_ts 는 범위 조회와 TTL 구현에 쓴다.
  - Cassandra 스키마는 span 한 테이블에 tags map 과 annotations list 를 넣었다. PRIMARY KEY 는 (trace_id, ts_uuid, id), 클러스터링은 ts_uuid DESC 이다.
  - Cassandra 는 보존과 압축을 테이블 옵션으로 정한다. span 은 default_time_to_live 604800초(7일)에 TimeWindowCompactionStrategy 이고, dependency 는 259200초(3일)이다.
- 설계에 주는 것:
  - 실행 단위(요청, 라운드, LLM 호출, RAG 검색)를 스팬 테이블 한 곳에 두고 trace_id, span_id, parent_id 열로 트리를 만든다. 3라운드 토론은 라운드별 부모 스팬 아래 페르소나 호출 스팬을 자식으로 둔다.
  - 가변 속성(모델명, 토큰 수, 검색 파라미터)은 별도 주석 테이블 대신 PostgreSQL 에서는 jsonb 열 하나로 두는 편이 단순하다. Zipkin 은 MySQL 에 jsonb 가 없어 테이블을 나눴고, Cassandra 판은 map 으로 한 테이블에 넣었다. 이 해석은 조사자의 추정이다.
  - 시각 열(start_ts 에 해당, timestamptz)에 인덱스를 두고 조회 범위와 보존 삭제의 기준으로 쓴다. 스팬 길이는 duration 열로 따로 저장해 느린 호출 필터에 쓴다.
  - 보존은 시각 기준 파티션(일 또는 주 단위)을 만들고 오래된 파티션을 통째로 버리는 방식이 어울린다. Cassandra 판이 TTL 7일과 시간창 압축을 함께 쓰는 것과 같은 발상이다.
  - 중복 쓰기를 무시하는 유니크 키를 둔다. Zipkin 은 zipkin_annotations 에 UNIQUE(trace_id_high, trace_id, span_id, a_key, a_timestamp)를 두고 'Ignore insert on duplicate' 로 쓴다. 재시도가 있는 SSE 환경에서는 ON CONFLICT DO NOTHING 에 대응한다.
- 스키마 요소:
  - zipkin-storage/mysql-v1/src/main/resources/mysql.sql: TABLE zipkin_spans (trace_id_high BIGINT NOT NULL DEFAULT 0, trace_id BIGINT NOT NULL, id BIGINT NOT NULL, name VARCHAR(255) NOT NULL, remote_service_name VARCHAR(255), parent_id BIGINT, debug BIT(1), start_ts BIGINT 'epoch micros, TTL 구현용', duration BIGINT 'micros', PRIMARY KEY (trace_id_high, trace_id, id)) ENGINE=InnoDB ROW_FORMAT=COMPRESSED
  - mysql.sql: zipkin_spans INDEX(trace_id_high, trace_id) 'for getTracesByIds', INDEX(name), INDEX(remote_service_name), INDEX(start_ts)
  - mysql.sql: TABLE zipkin_annotations (trace_id_high BIGINT NOT NULL DEFAULT 0, trace_id BIGINT NOT NULL, span_id BIGINT NOT NULL, a_key VARCHAR(255) NOT NULL, a_value BLOB '64KB 미만', a_type INT NOT NULL '-1 이면 Annotation', a_timestamp BIGINT 'TTL 구현용', endpoint_ipv4 INT, endpoint_ipv6 BINARY(16), endpoint_port SMALLINT, endpoint_service_name VARCHAR(255))
  - mysql.sql: zipkin_annotations UNIQUE KEY(trace_id_high, trace_id, span_id, a_key, a_timestamp) 'Ignore insert on duplicate'; INDEX(trace_id_high, trace_id, span_id) 'for joining with zipkin_spans'; INDEX(trace_id_high, trace_id); INDEX(endpoint_service_name); INDEX(a_type); INDEX(a_key); INDEX(trace_id, span_id, a_key) 'for dependencies job'
  - mysql.sql: TABLE zipkin_dependencies (day DATE NOT NULL, parent VARCHAR(255) NOT NULL, child VARCHAR(255) NOT NULL, call_count BIGINT, error_count BIGINT, PRIMARY KEY (day, parent, child))
  - zipkin-storage/cassandra/src/main/resources/zipkin2-schema.cql: TYPE zipkin2.endpoint (service text, ipv4 inet, ipv6 inet, port int); TYPE zipkin2.annotation (ts bigint, v text)
  - zipkin2-schema.cql: TABLE zipkin2.span (trace_id text, ts_uuid timeuuid, id text, trace_id_high text, parent_id text, kind text, span text, ts bigint, duration bigint, l_ep Endpoint, r_ep Endpoint, annotations list<frozen<annotation>>, tags map<text,text>, debug boolean, shared boolean, PRIMARY KEY (trace_id, ts_uuid, id)) CLUSTERING ORDER BY (ts_uuid DESC), TimeWindowCompactionStrategy, default_time_to_live 604800, gc_grace_seconds 3600
  - zipkin2-schema.cql: TABLE zipkin2.dependency (day date, parent text, child text, errors bigint, calls bigint, PRIMARY KEY (day, parent, child)) LeveledCompactionStrategy, default_time_to_live 259200
- 주의점: Zipkin 스키마는 분산 추적 전용이다. 64비트 trace_id 쌍(trace_id_high)과 BLOB 주석은 PostgreSQL 에서 uuid 와 jsonb 로 바꿔야 한다. 이 저장소에는 LLM 토큰, 프롬프트, 에러 본문 같은 필드가 없으므로 그 부분은 따로 설계해야 한다.

## [C029] jaegertracing/jaeger v004.cql.tmpl (Cassandra 스키마)

- 출처: Jaeger 프로젝트 (CNCF), 2026, https://github.com/jaegertracing/jaeger
- 종류: 코드 저장소
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 스팬 본문은 traces 테이블 하나에 두고, 조회용 색인은 service_name_index, service_operation_index, duration_index, tag_index 로 따로 둔다. 색인은 trace_id 만 가리키고 본문은 traces 에서 다시 읽는다.
  - 모든 색인의 start_time 은 DESC 정렬이고, 시간 해상도는 마이크로초(bigint)다. duration_index 는 시간 버킷을 1시간 단위로 잘라 파티션 키에 넣는다.
  - traces 와 색인 테이블은 모두 default_time_to_live = trace_ttl 로 보존 기간을 두고, 1시간 창 TimeWindowCompactionStrategy 로 만료 데이터를 통째로 버린다. service_names·operation_names_v2 같은 작은 목록 테이블은 SizeTiered 를 쓴다.
  - tag_index 에는 주석으로 'a bucketing strategy may have to be added for tag queries'라고 적혀 있어, 태그 색인은 파티션이 커질 수 있다는 한계를 스스로 인정한다.
- 설계에 주는 것:
  - 본문 테이블(예: llm_call, rag_event, debate_turn 같은 이벤트 행)과 조회용 색인을 분리하는 선택지를 둔다. PostgreSQL 에서는 색인 테이블 대신 복합 B-tree 인덱스로 대체할 수 있다. 예: (service, operation, start_time DESC), (duration_us DESC) 부분 인덱스.
  - 한 요청의 모든 이벤트를 묶는 trace_id 컬럼을 둔다. 게이트웨이와 에이전트 두 서버가 같은 값을 공유하게 하고, 토론 라운드와 페르소나는 span_id/parent_id 로 계층을 표현한다.
  - 시간은 마이크로초 bigint 또는 timestamptz 로 저장하고 duration 은 별도 컬럼(us 단위)으로 둔다. 느린 호출 조회용 인덱스를 duration 기준으로 따로 만든다.
  - 고정 컬럼 외 가변 속성은 tags(key/type별 value_string·value_bool·value_long·value_double) 구조를 참고해 PostgreSQL 에서는 jsonb 한 컬럼으로 받고, 자주 찾는 키만 GIN 이나 식 인덱스를 건다. 태그 전체 색인은 파티션이 커지므로 피한다.
  - 보존은 시간 파티션(일 또는 시간 단위 RANGE 파티션)으로 구현해 오래된 파티션을 DROP 한다. 이는 Jaeger 의 TTL 과 TWCS 시간 창 만료와 같은 목적이다. 서비스명·작업명 목록은 별도 소형 테이블로 두면 UI 드롭다운 조회가 싸다.
- 스키마 요소:
  - internal/storage/v1/cassandra/schema/v004.cql.tmpl
  - TYPE keyvalue(key text, value_type text, value_string text, value_bool boolean, value_long bigint, value_double double, value_binary blob)
  - TYPE log(ts bigint, fields frozen<list<frozen<keyvalue>>>)
  - TYPE span_ref(ref_type text, trace_id blob, span_id bigint)
  - TYPE process(service_name text, tags frozen<list<frozen<keyvalue>>>)
  - TABLE traces(trace_id blob, span_id bigint, span_hash bigint, parent_id bigint, operation_name text, flags int, start_time bigint, duration bigint, tags list<frozen<keyvalue>>, logs list<frozen<log>>, refs list<frozen<span_ref>>, process frozen<process>, PRIMARY KEY (trace_id, span_id, span_hash)) TWCS, default_time_to_live=${trace_ttl}, gc_grace_seconds=10800
  - TABLE service_names(service_name text, PRIMARY KEY (service_name)) SizeTiered
  - TABLE operation_names_v2(service_name text, span_kind text, operation_name text, PRIMARY KEY ((service_name), span_kind, operation_name))
  - TABLE service_operation_index(service_name, operation_name, start_time bigint, trace_id blob, PRIMARY KEY ((service_name, operation_name), start_time)) CLUSTERING ORDER BY (start_time DESC) TWCS 1 HOURS
  - TABLE service_name_index(service_name text, bucket int, start_time bigint, trace_id blob, PRIMARY KEY ((service_name, bucket), start_time)) CLUSTERING ORDER BY (start_time DESC)
  - TABLE duration_index(service_name text, operation_name text, bucket timestamp, duration bigint, start_time bigint, trace_id blob, PRIMARY KEY ((service_name, operation_name, bucket), duration, start_time, trace_id)) CLUSTERING ORDER BY (duration DESC, start_time DESC)
  - TABLE tag_index(service_name text, tag_key text, tag_value text, start_time bigint, trace_id blob, span_id bigint, PRIMARY KEY ((service_name, tag_key, tag_value), start_time, trace_id, span_id)) CLUSTERING ORDER BY (start_time DESC)
  - TYPE dependency(parent text, child text, call_count bigint, source text)
  - TABLE dependencies_v2(ts_bucket timestamp, ts timestamp, dependencies list<frozen<dependency>>, PRIMARY KEY (ts_bucket, ts)) CLUSTERING ORDER BY (ts DESC)
  - TABLE operation_throughput(bucket int, ts timeuuid, throughput text, PRIMARY KEY(bucket, ts))
  - TABLE sampling_probabilities(bucket int, ts timeuuid, hostname text, probabilities text, PRIMARY KEY(bucket, ts))
  - TABLE leases(name text, owner text, PRIMARY KEY (name))
- 주의점: Cassandra 는 쿼리마다 테이블을 따로 만드는 비정규화 모델이라, 색인 테이블 분리는 PostgreSQL 에서는 인덱스로 대체되는 경우가 많다. 이 파일은 스키마만 담고 있어 실제 쓰기 지연이나 용량 같은 실측 수치는 없다.

## [C030] SigNoz/signoz-otel-collector 스키마 마이그레이션 (logs, traces, audit)

- 출처: SigNoz, 2026, https://github.com/SigNoz/signoz-otel-collector
- 종류: 코드 저장소
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 로그 스키마는 3세대로 바뀌었다. 1세대(squashed logs)는 타입별 키/값 배열 쌍(attributes_string_key/value, attributes_int64_*, attributes_float64_*, attributes_bool_*)이었다. 2세대(logs_v2)는 ts_bucket_start + resource_fingerprint 로 정렬하고 자원 라벨을 별도 logs_v2_resource 로 분리했다. 3세대는 ClickHouse JSON 타입 컬럼(attributes, resource, body, scope)이다. 같은 속성을 다루는 방식이 구조를 세 번 바꿨다는 점이 핵심이다.
  - 자주 쓰는 속성만 열로 승격하고 나머지는 맵에 둔다. traces 의 signoz_index_v3 는 attributes_string 맵을 두면서 resource_string_service$$name, attribute_string_http$$route, attribute_string_db$$system 등을 LowCardinality(String) 열로 따로 만들고(Default 로 맵에서 값을 꺼냄), serviceName·httpRoute·dbSystem 같은 ALIAS 로 옛 이름을 유지했다. 승격한 열에는 bloom_filter 인덱스(idx_http_route 등)를, 맵 전체에는 mapKeys tokenbf_v1 과 mapValues ngrambf_v1 인덱스를 붙였다.
  - 보존·파티션 방식이 일관된다. 로그 파티션은 toDate(timestamp / 1000000000), TTL 은 초기 15일(1296000초)이었다. audit 로그는 180일이고 ttl_only_drop_parts=1 로 파티션 단위로 통째로 지운다. 키 목록 테이블(logs_attribute_keys, tag_attributes_v2, span_attributes)도 15일/2일 TTL 로 따로 짧게 보관한다.
  - audit_migrations.go 의 audit 로그는 일반 로그와 같은 구조(JSON 컬럼, ts_bucket_start)이지만 별도 데이터베이스(SignozAuditDB)와 별도 테이블에 180일 보관한다. 즉 감사 성격 로그는 보존 기간이 달라서 테이블을 분리했다. 정렬 키는 (ts_bucket_start, resource_fingerprint, severity_text, timestamp, id)다.
- 설계에 주는 것:
  - 테이블을 성격별로 나눈다. 일반 로그와 감사성 로그(누가 무엇을 했나)는 보존 기간이 다르므로 SigNoz 가 audit 용 logs 테이블을 따로 둔 것처럼 분리한다. 우리라면 일반 앱 로그, LLM 호출 로그, 토론 절차 이력, 감사 이벤트를 보존 기간 기준으로 나눠 볼 수 있다.
  - 자주 거르는 값(service, severity, trace_id, span_id, event_name)은 일반 컬럼으로 승격하고 나머지 속성은 JSONB 한 컬럼에 둔다. SigNoz 도 처음엔 타입별 배열 쌍을 쓰다가 승격 열 + 맵/JSON 으로 옮겼다. PostgreSQL 에서는 JSONB 와 필요한 키에 대한 GIN 또는 표현식 인덱스로 대응한다. 승격 목록은 처음부터 완벽히 정하지 말고 자주 쓰는 순서대로 마이그레이션으로 늘린다.
  - 자원(서비스·호스트 같은 반복되는 라벨)을 로그 행마다 복사하지 않고 resource_fingerprint 로 참조하는 분리 테이블(logs_v2_resource 의 labels, fingerprint, seen_at_ts_bucket_start)을 둔다. 우리에서는 서버 2개의 인스턴스·버전 정보를 별도 테이블에 두고 로그에는 id 만 넣는 방식이 가능하다.
  - 시간 파티션을 기본으로 하고 보존은 파티션 통째 삭제로 처리한다(ttl_only_drop_parts=1 에 해당). PostgreSQL 에서는 일 단위 선언적 파티션 + 오래된 파티션 DROP 이 맞다. 로그 본문 인덱스는 비용이 크므로 SigNoz 도 body 를 ngram 에서 JSON 경로 토큰 인덱스로 바꿨다. 우리도 본문 전문 검색 인덱스는 나중에 필요할 때 추가한다.
  - 스키마 변경은 번호가 매겨진 UpItems/DownItems 마이그레이션으로 쌓고, 컬럼 추가(AlterTableAddColumn)와 인덱스 추가(AlterTableAddIndex)를 작은 단위로 나눈다. 우리 로그 테이블도 처음부터 변경 이력을 번호 있는 마이그레이션으로 관리하고 되돌리기(Down)를 함께 쓴다.
- 스키마 요소:
  - cmd/signozschemamigrator/schema_migrator/squashed_logs_migrations.go: signoz_logs.logs (timestamp UInt64 DoubleDelta,LZ4; observed_timestamp; id String; trace_id; span_id; trace_flags UInt32; severity_text LowCardinality(String); severity_number UInt8; body String ZSTD(2); resources_string_key/value Array; attributes_string_key/value; attributes_int64_key/value; attributes_float64_key/value; attributes_bool_key/value; scope_name; scope_version; scope_string_key/value)
  - squashed_logs_migrations.go: logs 인덱스 id_minmax(minmax), severity_number_idx(set(25)), severity_text_idx(set(25)), trace_flags_idx(bloom_filter), body_idx(lower(body), ngrambf_v1(4, 60000, 5, 0)), scope_name_idx(tokenbf_v1)
  - squashed_logs_migrations.go: PartitionBy toDate(timestamp / 1000000000), OrderBy (timestamp, id), TTL toIntervalSecond(1296000), ttl_only_drop_parts=1
  - squashed_logs_migrations.go: distributed_logs (Distributed, ShardingKey cityHash64(id)), logs_attribute_keys(name, datatype) ReplacingMergeTree, distributed_logs_attribute_keys, MV attribute_keys_bool/float64/int64/string_final_mv
  - logs_migrations.go: tag_attributes_v2 (PartitionBy toDate(unix_milli / 1000), OrderBy (tag_key, tag_type, tag_data_type, string_value, number_value), TTL 1296000초), distributed_tag_attributes_v2
  - logs_migrations.go: logs_v2, distributed_logs_v2, logs_resource_keys, 필드 키 테이블 constants.LocalFieldKeysTable (OrderBy (signal, field_context, name, datatype), PartitionBy toDate(last_seen / 1000000000))
  - logs_migrations.go: MigrationID 1004 AlterTableAddColumn resource JSON(MaxDynamicPaths 100) ZSTD(1); MigrationID 1005 trace_id_idx tokenbf_v1(10000, 5,0), span_id_idx tokenbf_v1(5000, 5,0)
  - traces_migrations.go: signoz_index_v3, distributed_signoz_index_v3: ts_bucket_start UInt64, resource_fingerprint, attributes_string Map(LowCardinality(String), String), resource_string_service$$name, attribute_string_http$$route, attribute_string_messaging$$system, attribute_string_messaging$$operation, attribute_string_db$$system, attribute_string_rpc$$system, attribute_string_rpc$$service, attribute_string_rpc$$method, attribute_string_peer$$service (Default attributes_string['...']), ALIAS serviceName, httpRoute, msgSystem, msgOperation, dbSystem, rpcSystem, rpcService, rpcMethod, peerService
  - traces_migrations.go: 인덱스 idx_http_route, idx_rpc_method(bloom_filter, 4), attributes_string_idx_key(mapKeys tokenbf_v1(1024, 2, 0)), attributes_string_idx_val(mapValues ngrambf_v1(4, 5000, 2, 0)); OrderBy (ts_bucket_start, resource_fingerprint, has_error, name, timestamp)
  - squashed_traces_migrations.go: signoz_index_v2 (events Array(String) ZSTD(2), resourceTagsMap Map(LowCardinality(String), String); PartitionBy toDate(timestamp); OrderBy (serviceName, hasError, toStartOfHour(timestamp), name, timestamp); TTL 1296000초), durationSort(OrderBy (durationNano, timestamp)), signoz_error_index_v2(OrderBy (timestamp, groupID)), signoz_spans(OrderBy (traceID)), dependency_graph_minutes_v2, usage_explorer, top_level_operations, span_attributes (TTL 172800초), span_attributes_keys, usage(OrderBy (tenant, collector_id, exporter_id, timestamp))
  - audit_migrations.go: SignozAuditDB.logs, distributed_logs, logs_resource, distributed_logs_resource. 컬럼 ts_bucket_start, resource_fingerprint, timestamp, observed_timestamp, id, trace_id, span_id, trace_flags, severity_text LowCardinality, severity_number, body JSON(message String, MaxDynamicPaths 0), scope JSON(name, version, attributes), attributes JSON(MaxDynamicPaths 128), resource JSON(MaxDynamicPaths 128), event_name
  - audit_migrations.go: logs OrderBy (ts_bucket_start, resource_fingerprint, severity_text, timestamp, id), PartitionBy toDate(timestamp / 1000000000), TTL toIntervalDay(180), ttl_only_drop_parts=1, 인덱스 body_paths_token_idx tokenbf_v1(1024, 2, 0)
  - audit_migrations.go: logs_resource (labels String ZSTD(5), fingerprint String, seen_at_ts_bucket_start Int64; ReplacingMergeTree, OrderBy (labels, fingerprint, seen_at_ts_bucket_start), ngrambf_v1 인덱스 idx_labels, idx_labels_v1, TTL 180일 + 1800초)
- 주의점: ClickHouse 전용 문법(MergeTree, LowCardinality, Map, JSON 타입, 스킵 인덱스, ttl_only_drop_parts, Distributed 엔진)이라 PostgreSQL 로 그대로 옮길 수 없고 설계 판단만 참고해야 한다. 대량 수집용 OpenTelemetry 백엔드라서 우리 규모(서버 2대, 토론 이력)에는 과하다. 성능 수치나 벤치마크는 코드에 없고, 왜 바꿨는지 설명도 없어 변경 이유는 구조 차이로 추정했다.
