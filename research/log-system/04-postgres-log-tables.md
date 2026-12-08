# PostgreSQL 로그·이벤트 테이블 설계: 조사 기록

논문 6건 · 글 18건 · 코드 저장소 6건, 합계 30건

## [P019] Scuba: Diving into Data at Facebook

- 출처: Abraham, Allen, Barykin, Borkar, Chopra, Gerea, Merl, Metzler, Reiss, Subramanian, Wiener, Zed (Facebook), 2013, https://www.vldb.org/pvldb/vol6/p1057-wiener.pdf
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 이벤트를 행 단위로 추가만 하는 넓은 테이블 모델이다. 컬럼 타입은 정수·문자열·문자열 집합·문자열 벡터 넷뿐이고, 부동소수점은 오차가 쌓여 지원하지 않는다. 소수는 자릿수를 정해 정수로 바꿔 저장하라고 권한다(예: X×10^5 를 truncate).
  - 모든 행에 필수 timestamp 가 있고, 이 값은 처리 시각이 아니라 실제 사건이 일어난 시각이다. 인덱스는 어떤 테이블에도 없다. 한 배치의 행은 짧은 시간 창에 모이지만 서버가 여러 대라 배치끼리는 겹칠 수 있다. 사건 발생부터 조회 가능까지 보통 1분 안이다.
  - 삭제는 두 기준이다. Age(timestamp 가 너무 오래됨)와 Space(테이블이 용량 한도를 넘으면 가장 오래된 행부터). 대부분 테이블의 기본값은 30일과 100GB이고, 트래픽이 큰 테이블만 한도를 올린다. 삭제는 15분마다 도는 cron 이 한다. 장기 보관은 Scuba 밖의 디스크 기반 시스템 몫이다.
  - 선택 행 표본 비율(sample rate)을 행에 기록한다(1/100 ~ 1/1,000,000). 집계 때 표본 비율로 보정한다. 한도보다 오래 두려면 특정 나이를 넘은 행을 균일 표본으로만 남기는 서브샘플링을 쓴다. 전체 규모는 서버 수백 대, 압축 후 약 70TB, 테이블 1000개 이상, 초당 수백만 행이다. 문자열은 컬럼별 사전 인코딩으로 8바이트 정수와 원문 문자열 대비 6배 이상 줄었다.
- 설계에 주는 것:
  - 로그 테이블마다 사건 발생 시각 컬럼(timestamptz, NOT NULL)을 필수로 둔다. 수집·적재 시각과 분리하고, 보존 삭제와 시간 범위 조회의 기준 컬럼으로 쓴다.
  - 같은 종류의 사건(LLM 호출, RAG 검색, 토론 라운드 등)은 컬럼이 넓은 단일 테이블에 추가만 한다. 컬럼은 정수·짧은 문자열·문자열 배열(text[])·가변 속성(jsonb) 정도로 단순하게 시작한다. 금액이나 지연처럼 소수가 필요한 값은 단위를 정해 정수(ms, 마이크로 달러 등)로 저장하는 방식을 따른다.
  - 보존은 age 기준(예: 30일)과 space 기준(테이블 크기 한도) 둘을 함께 정한다. 시간 기준 파티션(일 또는 주 단위)을 만들어 오래된 파티션을 DROP 하는 방식이 Scuba 의 15분 주기 evict 에 해당한다. 구체적 파티션 단위는 논문에 없어 우리가 정해야 한다.
  - 고빈도 이벤트(SSE 토큰 청크 등)에는 sample_rate 컬럼을 두고 일부만 기록하게 한다. 집계 때 1/sample_rate 로 보정한다. 서브샘플링은 오래된 행의 일부만 남기는 2단계 보존에 쓸 수 있다.
  - 쓰기는 배치 단위 추가만 하고 갱신하지 않는다. 인덱스는 최소로 두거나 시간 컬럼 위주로만 둔다(논문은 인덱스 없이 전체 훑기로 1초 안 응답). 우리는 PostgreSQL 이라 시간 컬럼 BRIN 이나 B-tree 정도를 검토하고, 장기 보관이 필요하면 별도 저장소로 내보내는 경로를 따로 둔다.
- 스키마 요소: timestamp (필수 컬럼) · sample rate (행의 선택 필드) · fbflow (테이블 이름, 네트워크 트래픽) · ads metrics (테이블 이름) · 기본 보존 30 days / 100GB
- 주의점: Scuba 는 메모리 상주 분산 DB 이고 로그 저장 후 분석 용도라, 서버 두 대와 PostgreSQL 한 개인 우리에게는 보존 기준과 컬럼 철학만 옮길 수 있다. 압축·사전 인코딩·무인덱스 전체 훑기는 그대로 쓸 수 없다. 논문은 PostgreSQL 파티션이나 구체 DDL 을 다루지 않는다. PDF 텍스트는 직접 추출했고 그림 안 내용은 읽지 못했다.

## [P020] LittleTable: A Time-Series Database and Its Uses

- 출처: Sean Rhea, Eric Wang, Edmund Wong, Ethan Atkins, Nat Storer (Cisco Meraki), 2017, https://meraki.cisco.com/wp-content/uploads/2022/06/lt-paper.pdf
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 설계 핵심은 두 방향 클러스터링이다. 행을 timestamp 로 나누고, 각 구간 안에서는 계층 키(network, device, ts)로 정렬한다. 기본 키의 마지막 컬럼은 반드시 ts 이다. 키 범위 x 시간 범위 직사각형이 디스크에서 연속에 가깝게 놓인다.
  - 행은 추가만 하고(append-only), 한 종류의 데이터는 한 프로세스만 쓰며(single-writer), 갱신 없이 TTL 로 나이가 차면 지운다. TTL 이 지난 조각(tablet)은 파일째 통째로 삭제하고, 일부만 만료된 조각은 조회 때 걸러낸다. 최근 몇 분 데이터는 장비에서 다시 받을 수 있어 잃어도 되게 약한 내구성을 택했다.
  - 시간 구간은 최근일수록 잘게 나눈다. 최근 하루는 4시간 단위 6개, 최근 주는 일 단위 7개, 그 이전은 주 단위이다. 서로 다른 구간의 조각은 합치지 않는다. 단일 구간 안에서 조각이 1년치면 하루 조회가 365배를 훑게 되므로, 조각 수와 조각 크기의 균형을 맞춘 것이다. 실제로 테이블당 구간마다 조각은 여섯 개 안팎이었고, 읽은 행/반환 행 평균 비는 1.4, 테이블의 80%는 3.3 이하였다.
  - 실측이다. 128바이트 행 테이블에서 첫 행 31ms, 이후 초당 50만 행(디스크 처리량의 약 50%). 512행 배치 삽입은 디스크 처리량의 42%. 16MB 단위로 메모리 조각을 내려 쓰면 쓰기 속도의 약 95%를 낼 수 있다. 10분마다 내려쓰는 작은 조각이 한 주에 1000개 넘게 쌓이면 시크만 8초라서 백그라운드 병합이 필수였다. 운영은 320TB, 최대 인스턴스 6.7TB, 테이블의 절반이 평균 128행 이상 배치로 삽입하고 하위 20%는 1행씩 넣는다.
- 설계에 주는 것:
  - 로그를 종류별로 테이블을 나눈다(LLM 호출, 검색, 문서 적재, 토론 이벤트, 요청 접근 로그). 논문은 지표 종류마다 별도 테이블을 두고 테이블 사이 일관성은 요구하지 않았다. 각 테이블은 추가 전용으로 두고 UPDATE 를 설계에서 뺀다.
  - 기본 키 또는 대표 인덱스를 (계층 키..., ts) 순서로 잡는다. 예를 들어 (session_id 또는 debate_id, round, ts) 처럼 자주 묶어 보는 범위를 앞에, ts 를 마지막에 둔다. 다만 키 접두사로 최신 행 하나를 찾는 질의는 ts 가 마지막이라 전체를 훑게 된다고 논문이 한계로 적었으므로, 필요하면 ts DESC 인덱스를 따로 둔다.
  - PostgreSQL 에서는 ts 기준 범위 파티션(declarative partitioning)으로 옮기고, 보존은 파티션을 DROP 하는 방식으로 한다. 논문의 통째 삭제와 같은 취지이다. 파티션 폭은 로그 양을 보고 정하며, 논문처럼 최근은 잘게 오래된 것은 넓게 두는 방법도 있지만 PostgreSQL 에서는 일 단위 하나로 시작하는 쪽이 단순하다(이는 논문 내용이 아니라 조사자의 판단이다).
  - 쓰기는 한 건씩이 아니라 배치로 모은다. 논문 측정에서 배치 크기가 커질수록 삽입 처리량이 올랐고, 운영 테이블 절반이 128행 이상 배치를 썼다. SSE 스트리밍 도중 토큰마다 INSERT 하지 말고, 메모리에 모았다가 한 번에 쓰거나 완료 시 요약 행으로 쓴다.
  - 이벤트에 장비가 붙인 단조 증가 id 와 발생 시각을 함께 두면 재시작 후 어디까지 저장했는지 이어받기 쉽다. 논문의 EventsGrabber 방식이다. 우리에게는 request_id, 토론 라운드별 seq 컬럼으로 옮길 수 있다. 늦게 도착한 행의 ts 가 과거일 수 있으니 ts 는 도착 시각이 아니라 발생 시각으로 쓰되, 오래된 파티션 쓰기를 허용할지 정해 둔다.
- 스키마 요소: ts · network · device · (network, device, ts) 기본 키 · event id (장비의 단조 증가 카운터) · tablet · timespan · TTL · table descriptor file · sentinel value (장비별 최신 event id) · EventsGrabber · UsageGrabber · MotionGrabber
- 주의점: LittleTable 은 자체 C++ 저장 엔진(LSM 계열)이라 PostgreSQL 의 힙과 B-tree 에는 그대로 옮겨지지 않고, 시크가 큰 회전 디스크를 전제로 한 최적화가 많다. 로그 테이블의 컬럼 목록(필드명)은 논문에 없고 키 구조와 TTL, 클러스터링 원리만 얻을 수 있으며, 단일 쓰기자와 약한 내구성 가정은 감사용 로그에는 맞지 않을 수 있다.

## [P021] Gorilla: A Fast, Scalable, In-Memory Time Series Database

- 출처: Pelkonen, Franklin, Teller, Cavallaro, Huang, Meza, Veeraraghavan (Facebook), VLDB 2015, 2015, https://www.vldb.org/pvldb/vol8/p1816-teller.pdf
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - Facebook ODS 질의의 대부분이 최근 26시간 데이터를 대상으로 했다. 그래서 Gorilla 는 최근 26시간만 메모리에 두는 쓰기 통과 캐시이고, 더 오래된 데이터는 기존 HBase 장기 저장소가 맡는다. 2015년 봄 기준 시계열 20억 개, 초당 약 1,200만 점이며 HBase 에는 약 2PB 가 있었다.
  - 데이터 모델은 문자열 키, 64비트 타임스탬프, 배정밀도 실수값 한 점이다. 점당 16바이트가 평균 1.37바이트(12배 감소)로 줄었고, 시간은 델타의 델타로, 값은 직전 값과 XOR 로 압축한다. 타임스탬프의 약 96%가 델타의 델타 0 이라 1비트로 저장된다.
  - 데이터는 2시간 단위 블록으로 쪼개고, 현재 블록은 append-only 로 쓰고 닫힌 블록은 불변이다. 디스크에는 샤드별 디렉터리에 key list, append-only log, 2시간마다 한 개씩 쓰는 complete block 파일, checkpoint 파일을 둔다. 블록 파일이 완성되면 checkpoint 를 찍고 해당 로그를 지운다.
  - 가용성을 일관성보다 우선한다. 쓰기는 두 지역에 중복 기록하고, 로그는 1~2초 분량을 버퍼링하므로 장애 시 수 초 분량이 유실될 수 있다. 쿼리 지연은 HBase 대비 73배 이상, 처리량은 14배 줄인 메모리로 개선됐다고 보고한다. ODS 의 HBase 계층은 오래된 데이터를 시간 롤업해 해상도가 낮아진다.
- 설계에 주는 것:
  - 핫/콜드 2계층으로 나눈다. 최근 며칠치 원본 로그는 PostgreSQL 파티션 테이블에 두고, 오래된 로그는 롤업 요약 테이블이나 파일 보관으로 넘긴다. 이 논문의 근거는 최근 데이터에 질의가 몰린다는 점이다. 우리 질의 분포는 별도로 재야 한다.
  - 시간 범위 파티션을 쓰고 단위는 짧게 잡는다. 논문은 2시간 블록을 쓰고, 더 길게 늘려도 압축 이득이 작다고 한다. 로그는 일 단위 파티션이 현실적이고, 보존은 DROP PARTITION 으로 처리하면 DELETE 부하가 없다.
  - 쓰기는 append-only 로만 하고 UPDATE 를 하지 않는다. 닫힌 구간은 불변으로 취급하며, 늦게 도착한 로그는 짧은 허용 창 안에서만 받는다. 요청 단위 이벤트는 INSERT 전용 테이블로 둔다.
  - 로그 저장 실패가 서비스 응답을 막지 않게 한다. 논문은 일관성보다 가용성을 택해 소량 유실을 허용한다. SSE 응답 경로에서는 로그를 비동기 큐나 배치 INSERT 로 쓰고, 실패는 별도로 세어 둔다.
  - 원본 이벤트와 집계를 분리한다. 오래된 데이터를 롤업해 해상도를 낮추는 ODS 방식을 따라, 호출별 토큰·지연 같은 숫자는 시간 단위 집계 테이블에 보존하고 원본 본문은 짧게 보관한다. 시계열 키는 서버·모델·페르소나 같은 문자열로 일정하게 정한다.
- 스키마 요소: ShardMap · TSmap · key list · append-only log · complete block · checkpoint file · block header (aligned to two hour window)
- 주의점: 메트릭 숫자 시계열용 메모리 DB 논문이라 로그 본문, 오류 메시지, 대화 기록 같은 비정형 데이터에는 압축 수치(1.37바이트)나 26시간 기준이 그대로 맞지 않는다. PostgreSQL 스키마나 컬럼은 나오지 않으며, 보존 계층과 쓰기 방식의 원리만 참고할 수 있다. 26시간은 Facebook 질의 분포에서 나온 값이라 우리 값은 직접 재서 정해야 한다. 메모리 쪽 세부(ShardMap 등)는 PostgreSQL 로 옮길 일이 없다.

## [P022] Small Materialized Aggregates: A Light Weight Index Structure for Data Warehousing

- 출처: Guido Moerkotte (Universität Mannheim), 1998, https://www.vldb.org/conf/1998/p476.pdf
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - SMA 는 물리적으로 연속된 튜플 묶음(bucket, 한 페이지 이상)마다 min, max, count, sum 같은 집계를 계산해 별도 SMA-file 에 버킷 순서대로 저장한다. 파일엔 다른 정보가 없고 크기는 버킷 수에 선형이다. 버킷은 반드시 디스크 물리 순서와 일치해야 한다.
  - 데이터가 생성 시각 순으로 쌓여 날짜 컬럼이 대략 정렬된 경우(논문의 diagonal data distribution)에 잘 작동한다. min/max 로 버킷을 qualifying, disqualifying, ambivalent 로 나누고 ambivalent 버킷만 실제로 읽는다. 군집이 깨지면 ambivalent 가 늘어난다.
  - 실측(TPC-D 1GB, Sparc Ultra I, AODB): LINEITEM 733.33MB 에 대해 SMA 전체 33.776MB(약 4%), SMA 하나당 생성 2분 미만. 같은 데이터에 B+tree 는 약 230MB 이고 생성에 15분 이상. 날짜순 정렬 시 Query 1 은 SMA 없이 128s, 있으면 4.9s(cold) 1.9s(warm)으로 두 자릿수 배 빨라졌다.
  - 손익분기점은 ambivalent 버킷이 전체의 약 25% 일 때다. 잘못 적용돼도 오버헤드는 총 실행 시간의 2% 미만이다. 버킷이 작으면 SMA 파일이 커져 I/O 가 늘고, 크면 ambivalent 가 많아진다. 해법으로 2단계 계층 SMA 를 제시하며 페이지보다 작은 버킷은 의미 없다고 한다.
- 설계에 주는 것:
  - 시간순 append 전용 로그 테이블(llm_call_log, sse_event_log, rag_ingest_log 등)에는 created_at(timestamptz)에 BRIN 인덱스를 쓴다. B-tree 대비 공간이 약 4%대로 작고(논문 4% vs B+tree 약 30%) 적재 시 유지 비용이 낮다. 이 효과는 물리 삽입 순서와 시간이 상관될 때만 나온다.
  - BRIN 의 pages_per_range 는 논문의 버킷 크기 트레이드오프에 해당한다. 작으면 인덱스가 커지고 크면 불필요한 범위를 읽는다. 기본 128페이지에서 시작해 실제 쿼리로 측정해 조정한다. 논문 기준으로 페이지보다 작은 단위는 의미가 없다.
  - 과거 행을 UPDATE 하거나 늦게 도착한 행을 끼워 넣으면 군집이 깨져 ambivalent 가 늘어난다. 로그는 append-only 로 두고, 토론 라운드 상태처럼 갱신이 잦은 것은 별도 테이블로 분리하거나 종료 시점에 한 번에 INSERT 한다.
  - 범위 쿼리 선택도가 낮아 전체 버킷의 약 25% 이상을 읽어야 하면 SMA 효과가 사라진다(손익분기점). 최근 N시간 조회처럼 좁은 시간 범위는 BRIN 에 맞고, 넓은 범위 집계는 일 단위 요약 테이블(미리 계산한 count/sum)로 따로 둔다.
  - 논문의 핵심 아이디어인 버킷별 미리 계산한 집계는 롤업 테이블로 옮길 수 있다. 시간 구간 x 서버 x 모델별 count, sum(tokens), sum(latency)를 저장해 대시보드 쿼리가 원본 로그를 건드리지 않게 한다. 파티션을 시간 단위로 나누면 보존 기간이 지난 파티션만 DROP 할 수 있고 파티션 안에서 BRIN 군집이 더 잘 유지된다(이 둘은 논문에 없는 추정).
- 스키마 요소: L_SHIPDATE · L_COMMITDATE · L_RECEIPTDATE · L_RETURNFLAG · L_LINESTATUS · LINEITEM · define sma max / min / count / qty / dis / ext / extdis / extdistax · SMA-file · SMA-Scan · SMA-GAggr · grade (qualifying / disqualifying / ambivalent)
- 주의점: 1998년 TPC-D 1GB 단일 서버 구형 하드웨어 실험이고, PostgreSQL BRIN 은 이 아이디어를 구현했다는 점은 논문 밖의 지식이다. 논문은 분석 쿼리(고선택도 스캔)용이며 JSON 로그, 동시 쓰기, SSE 이벤트 같은 운영 로그는 다루지 않는다. 쪽 8,9,11,12 와 3쪽은 직접 읽지 못했다(관련 업데이트·참고문헌 부분으로 추정).

## [P023] Hippo: A Fast, yet Scalable, Database Indexing Approach

- 출처: Jia Yu, Mohamed Sarwat (Arizona State University), 2016, https://arxiv.org/abs/1604.03234
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - B+-Tree 는 테이블 대비 5~15% 추가 저장을 쓴다. TPC-H Lineitem 에서 200GB 일 때 인덱스 25GB, 생성 8000초, 0.1% 삽입 반영 42000초가 걸렸다.
  - Hippo 는 튜플 포인터 대신 페이지 범위(첫·끝 페이지 ID)와 부분 히스토그램 비트맵만 저장하는 희소 인덱스다. PostgreSQL 9.5 커널에 구현해 비교했다.
  - 실측에서 크기는 B+-Tree 의 약 1/25(200GB 기준 기본 설정 1012MB, density 80% 는 145MB). 삽입 유지 시간은 최대 1200배 빠르고, 질의 시간은 선택도 0.001~0.1% 에서 약간 느리며 1% 에서 격차가 크다.
  - Hippo 는 정확한 결과를 보장한다(후보 페이지를 다시 검사). 삭제는 VACUUM 때 지연 반영한다. 튜닝값은 partial histogram density(기본 20%)와 histogram resolution(기본 400)이다.
- 설계에 주는 것:
  - 로그 테이블은 append-only 이고 시간순으로 쌓이므로 물리 순서와 값(created_at)이 상관된다. 이 경우 큰 로그 테이블의 시간 컬럼 인덱스는 B-tree 대신 요약형 블록 인덱스(PostgreSQL 의 BRIN, Hippo 와 같은 계열)가 저장·삽입 비용에서 유리하다고 볼 수 있다. 논문은 BRIN 을 직접 다루지 않아 이 연결은 추정이다.
  - 쓰기가 많은 로그 테이블(LLM 호출, SSE 청크, 토론 라운드 이벤트)에는 인덱스 수를 최소로 둔다. B+-Tree 는 삽입마다 트리 탐색과 분할이 생겨 데이터가 커질수록 유지 시간이 늘었다(200GB 에서 Hippo 대비 1200배).
  - id·request_id 같은 점 조회용 컬럼에만 B-tree 를 두고, 기간 범위 조회용 created_at 에는 가벼운 요약 인덱스를 두는 식으로 인덱스 종류를 나눈다.
  - 논문 데이터는 균일 분포이고 질의 선택도가 1% 로 커지면 요약 인덱스가 급격히 느려졌다. 넓은 기간을 훑는 질의가 잦다면 월 단위 파티션으로 범위를 먼저 좁히는 방식이 필요하다.
  - 삭제를 지연 반영하는 설계는 보존 정책에 시사점을 준다. 행 단위 DELETE 대신 파티션 DROP 으로 오래된 로그를 지우면 VACUUM 과 인덱스 정리 비용을 피한다(논문에서 직접 다루지 않은 추론).
- 스키마 요소: lineitem · partkey · hippo_idx · partial histogram density · histogram resolution
- 주의점: Hippo 는 PostgreSQL 에 포함되지 않은 연구용 패치(커널 수정)라 그대로 쓸 수 없고, 실험은 TPC-H 균일 분포 분석 질의 기준이다. 로그 스키마, 시계열 파티션, JSONB 는 다루지 않으며, 로그에는 표준 BRIN 으로 옮겨 생각해야 한다.

## [P024] Two Birds, One Stone: A Fast, yet Lightweight, Indexing Scheme for Modern Database Systems (Hippo)

- 출처: Jia Yu, Mohamed Sarwat (Arizona State University), 2016, https://www.vldb.org/pvldb/vol10/p385-yu.pdf
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - B+-Tree 인덱스는 테이블 대비 약 5~15% 저장공간을 더 쓰고, 삽입 때 인덱스 페이지를 찾아 고치는 비용이 크다. Table 1 에서 TPC-H 200GB 기준 인덱스 25GB, 생성 8000초, 삽입 42000초이다.
  - Hippo 는 튜플 포인터 대신 디스크 페이지 범위와 부분 히스토그램을 저장한다. B+-Tree 보다 인덱스가 최대 2자릿수 작고, 선택도 0.1~1% 범위 질의에서 비슷한 속도를 낸다. 0.1% 에서는 저장공간이 25~30배 적다.
  - PostgreSQL 9.5 에 구현해 BRIN 과 직접 비교했다. TPC-H 질의 6, 7, 12, 14, 15, 20 에서 응답시간은 B+-Tree 와 비슷하고 BRIN 보다 약 2배 빠르다(예: Q6 은 B+-Tree 2450초, Hippo 2700초, BRIN 5600초). BRIN 은 인덱스가 가장 작고, 설정을 BRIN-32 에서 BRIN-512 로 키울수록 더 작아진다.
  - 유지보수는 삽입이면 즉시 갱신하고, 삭제면 VACUUM 때 한꺼번에 처리한다. 논문은 BRIN 과 B+-Tree 대비 유지보수 비용이 최대 3자릿수 적고, 읽기와 갱신이 섞인 부하의 처리량이 최대 1자릿수 높다고 보고한다. 데이터가 완전히 정렬돼 있으면 Hippo 는 이점이 없다.
- 설계에 주는 것:
  - 시간순으로 쌓이는 append-only 로그 테이블(LLM 호출, SSE 이벤트, 검색 기록)은 created_at 과 물리 순서가 거의 일치한다. 이런 테이블의 시간 컬럼에는 B-tree 대신 BRIN 인덱스를 먼저 고려한다. 논문에서 BRIN 은 인덱스가 가장 작고 생성도 빨랐다. 단, 이 논문은 BRIN 을 시간순 적재 로그가 아닌 TPC-H 등의 데이터로 비교했다.
  - 삽입이 잦은 로그 테이블에는 인덱스를 최소로 둔다. 인덱스가 많을수록 삽입 때마다 갱신할 인덱스 페이지가 늘어나기 때문이다. 실제로 필요한 조회(예: request_id, 시간 범위)만 남기고, 나머지 컬럼은 인덱스 없이 둔다.
  - 인덱스 크기를 줄이는 것이 목적이면 BRIN 의 pages_per_range 를 조절한다. 논문에서 BRIN-512 가 BRIN-32 보다 작았고, 대신 질의 때 읽을 페이지가 늘어난다. 이 값은 로그 조회 패턴으로 직접 재서 정해야 한다.
  - BRIN 이든 Hippo 든 물리 순서와 키 값의 상관이 낮으면 효과가 떨어진다. 논문의 정렬 데이터 사례가 이를 보여준다. 그러므로 로그를 시간 파티션에 순서대로 넣고, 대량 UPDATE 나 재정렬을 피하는 쓰기 방식을 권한다. (이 항목은 논문 결과에서 추정한 설계이다.)
  - 삭제는 즉시 인덱스를 고치지 않고 VACUUM 때 반영하는 방식이 논문 구조이다. 이를 근거로 보존기간 만료 로그는 행 단위 DELETE 보다 월 또는 일 단위 파티션 DROP 으로 지우는 쪽을 검토한다. 파티션 DROP 은 논문에 없는 내용이라 별도 근거가 필요하다.
- 스키마 요소: Lineitem · L_ShipDate · L_ReceiptDate · PartKey · SuppKey · partial histogram density D (기본 20%) · complete histogram resolution H (기본 400) · Hippo index entries sorted list · BRIN-32 · BRIN-512
- 주의점: Hippo 는 PostgreSQL 에 들어 있지 않은 연구용 프로토타입이라 직접 쓸 수 없고, 쓸 수 있는 것은 BRIN 비교 수치뿐이다. 실험은 TPC-H, Wikipedia, NYCTaxi 같은 분석 데이터로 했고 로그 부하는 아니다. 응답시간이 수천 초 단위로 나오는 대형 데이터라 우리 규모에 그대로 옮기기 어렵다. PDF 텍스트에서 공백이 빠져 있어 일부 수치는 문자열 검색으로 확인했다.

## [A054] PostgreSQL Documentation: 5.13 Table Partitioning (현재판 19)

- 출처: PostgreSQL Global Development Group, 2026, https://www.postgresql.org/docs/current/ddl-partitioning.html
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 파티션의 DROP TABLE 또는 ALTER TABLE DETACH PARTITION 은 대량 DELETE 보다 훨씬 빠르고, DELETE 가 남기는 VACUUM 부담도 없다. 문서는 '수백만 행을 즉시 지울 수 있다'고 쓴다. 단 DROP 은 부모 테이블에 ACCESS EXCLUSIVE 락이 필요하고, DETACH CONCURRENTLY 는 SHARE UPDATE EXCLUSIVE 락만 쓴다.
  - 파티셔닝은 테이블이 매우 클 때 이득이 난다. 경험칙은 테이블 크기가 DB 서버 물리 메모리를 넘을 때다. 파티션 키는 WHERE 절에 가장 자주 나오는 열로 잡고, 한꺼번에 지울 데이터가 한 파티션에 모이게 설계하라고 권한다.
  - PRIMARY KEY 와 UNIQUE 제약은 파티션 키 열을 모두 포함해야 하고, 키에 표현식이나 함수 호출을 쓸 수 없다. 범위의 하한은 포함, 상한은 제외라 인접 파티션이 경계값을 공유할 수 있다. 맞는 파티션이 없는 행을 INSERT 하면 오류가 나서 파티션을 미리 만들어야 한다.
  - 파티션이 너무 많으면 계획 시간과 세션별 메모리가 늘어난다. 플래너는 가지치기가 되는 조건에서 수천 개까지 무난하게 다룬다고 한다. 너무 적으면 인덱스가 커지고 캐시 적중률이 떨어진다. 미리 만든 테이블을 ATTACH PARTITION 하면 SHARE UPDATE EXCLUSIVE 락만 쓰고, 먼저 CHECK 제약을 걸어 두면 검증 스캔을 피한다.
- 설계에 주는 것:
  - 로그 테이블(LLM 호출, RAG 검색, 토론 라운드, 요청 이벤트처럼 쌓이기만 하는 것)은 시간 열(예: created_at timestamptz) 기준 PARTITION BY RANGE 로 선언한다. 월 단위가 문서 예시와 같고, 일 단위는 로그량을 보고 정한다. 보존 기간이 지난 파티션은 DETACH PARTITION CONCURRENTLY 후 백업하고 DROP 하는 방식으로 지운다.
  - PK 는 (id, created_at) 처럼 파티션 키를 포함한 복합키로 잡는다. 단독 id PK 는 걸 수 없다. 'id 하나로 유일'이 필요하면 UUIDv7 같은 시간 정렬 id 를 쓰되 유일성은 애플리케이션이 보장하고, 다른 테이블이 로그 id 를 외래키로 참조하는 구조는 피한다. 이 두 줄은 제약 규칙에서 조사자가 끌어낸 추정이다.
  - 파티션 생성은 자동화한다. 맞는 파티션이 없으면 INSERT 가 실패하므로 cron 이나 pg_partman 같은 스크립트로 다음 달 파티션을 미리 만들고, 로그 유실을 막으려면 DEFAULT 파티션을 두는 방안을 검토한다. 단 DEFAULT 파티션이 있으면 ATTACH 때 그 파티션 스캔과 락이 생기므로 CHECK 제약으로 피한다.
  - 인덱스는 부모 테이블에 선언하면 모든 파티션에 자동 적용된다. 운영 중 새 인덱스는 CREATE INDEX ... ON ONLY 후 파티션별 CONCURRENTLY 생성과 ALTER INDEX ... ATTACH PARTITION 순서로 한다. 조회가 최근 데이터에 몰리는 로그 특성상 시간 열 인덱스와 request_id·session_id 같은 상관 열 인덱스를 둔다. 이 열 이름은 문서가 아니라 우리 쪽 가정이다.
  - 파티션 수는 보존 기간에 맞춰 작게 유지한다(예: 일 단위 90개, 월 단위 12~36개). 조회에는 항상 시간 범위 조건을 넣어 가지치기가 되게 한다. 문서가 말하는 상한은 가지치기가 될 때 수천 개다. 게이트웨이와 에이전트 서버가 같은 파티션 로그 테이블에 쓸 때는 서버 구분 열(source 등)을 두는 편이 낫다. 이것도 문서가 아니라 조사자의 제안이다.
- 스키마 요소: measurement · city_id · logdate · peaktemp · unitsales · measurement_y2006m02 · PARTITION BY RANGE (logdate) · FOR VALUES FROM ... TO ... · DETACH PARTITION ... CONCURRENTLY · ATTACH PARTITION · CREATE INDEX ... ON ONLY · enable_partition_pruning · constraint_exclusion · DEFAULT partition
- 주의점: 공식 문서라 실측 수치가 없고, 예시는 일일 측정 테이블(measurement)이라 로그 스키마는 직접 주지 않는다. 쓰기 처리량, 파티션 크기 권장값, 로그 단위(일·월)는 우리 로그량에 맞춰 따로 정해야 한다. 이 문서는 현재판(19) 기준이라 실제 운영 PostgreSQL 버전이 낮으면 일부 기능(예: DETACH CONCURRENTLY 는 14 이상으로 알고 있으나 이 문서에서 확인하지 못함)을 따로 확인해야 한다.

## [A055] PostgreSQL Documentation: BRIN Indexes (65.5, 문서 판 19)

- 출처: PostgreSQL Global Development Group, 2026, https://www.postgresql.org/docs/current/brin.html
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - BRIN 은 테이블 안 물리 위치와 컬럼 값에 자연스러운 상관이 있는 매우 큰 테이블용이다. 페이지 묶음(block range)마다 요약(minmax 는 최소·최대)만 저장하고, 질의는 비트맵 스캔으로 받으며 lossy 라서 실행기가 해당 범위의 튜플을 다시 검사한다.
  - pages_per_range 는 인덱스 생성 때 정한다. 인덱스 항목 수는 테이블 페이지 수를 pages_per_range 로 나눈 값이다. 값이 작으면 인덱스가 커지는 대신 요약이 정밀해져 더 많은 블록을 건너뛴다. 이 문서에서 기본값 숫자는 읽지 못했다.
  - 요약 유지: 생성 시 기존 페이지를 전부 요약한다. 이미 요약된 범위는 새 튜플이 들어오면 갱신된다. 마지막 요약 범위를 벗어나 새로 생긴 페이지의 범위는 요약이 없는 상태로 남고, VACUUM(자동 포함)이나 brin_summarize_new_values(regclass), brin_summarize_range(regclass, bigint)로 요약된다. 요약이 없는 범위는 질의 때 건너뛰지 못하므로 매번 읽는다는 점은 이 문서에 직접 쓰여 있지 않다(추정).
  - autosummarize 는 기본 꺼짐이다. 켜면 다음 범위 첫 페이지의 첫 항목이 삽입될 때 autovacuum 에 요약 요청을 보낸다. 요청 큐가 차면 기록되지 않고 로그에 'request for BRIN range summarization ... was not recorded' 가 남으며, 다음 vacuum 이나 수동 함수 호출 때까지 미요약으로 남는다. brin_desummarize_range 는 값이 바뀌어 요약이 어긋난 범위를 비운다. 연산자 클래스는 minmax, minmax-multi(values_per_range 8~256, 기본 32), bloom(false_positive_rate 0.0001~0.25 기본 0.01, n_distinct_per_range 기본 -0.1), inclusion 이 있다.
- 설계에 주는 것:
  - 추가만 하는 로그 테이블(LLM 호출, 검색, SSE 이벤트, 토론 라운드)의 created_at(timestamptz)에는 BTREE 대신 BRIN(timestamptz_minmax_ops)을 후보로 둔다. 삽입 시각 순으로 쌓이면 물리 순서와 상관이 높아 인덱스가 매우 작다.
  - 상관이 전제이므로 로그 테이블에서 UPDATE/DELETE 를 피하고 INSERT 전용으로 둔다. 상태를 나중에 고치는 행(요청 진행 상태 등)은 별도 테이블로 나눈다. 일반 삭제로 빈 공간이 재사용되면 물리 순서가 깨져 BRIN 효과가 떨어진다는 점은 이 문서 밖의 일반 지식이므로 확인이 필요하다.
  - 시간 범위 조회가 대부분이면 BRIN 하나로 충분하다. trace_id, session_id, persona 같은 값으로 한 건을 찾는 조회는 BRIN 으로 안 되니 그 컬럼에만 BTREE 를 따로 둔다. 같은 값이 여러 범위에 퍼지는 컬럼은 bloom 연산자 클래스를 검토한다.
  - pages_per_range 를 정할 때는 작게 하면 정밀하고 인덱스가 커진다는 관계만 문서가 준다. 우리 행 크기와 질의 시간 폭(최근 1시간, 하루)으로 실측해서 정한다. 로그 규모가 작으면 BRIN 이득이 거의 없으므로 큰 테이블부터 적용한다.
  - 요약 유지를 위해 로그 테이블에도 autovacuum 이 돌게 하고, 필요하면 autosummarize 를 on 으로 둔다. 큐 포화 시 로그에 남는 메시지를 모니터링하고, 새 범위가 미요약이면 brin_summarize_new_values 를 주기 작업으로 부른다. 시간 파티션과 함께 쓰면 파티션별로 작은 BRIN 을 두는 구성도 가능하나 이 문서에는 파티션 언급이 없다.
- 스키마 요소: pages_per_range · autosummarize · brin_summarize_new_values(regclass) · brin_summarize_range(regclass, bigint) · brin_desummarize_range(regclass, bigint) · values_per_range · n_distinct_per_range · false_positive_rate · date_minmax_ops · date_minmax_multi_ops · date_bloom_ops
- 주의점: 공식 문서라 수치 실측이 없고, pages_per_range 기본값(128)과 로그 규모별 권장값은 이 페이지에서 확인하지 못했다. 파티션, 보존, 삭제 후 상관 저하에 대한 내용은 이 페이지에 없다.

## [A056] PostgreSQL Documentation: 66.2. TOAST

- 출처: The PostgreSQL Global Development Group, 2026, https://www.postgresql.org/docs/current/storage-toast.html
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 행 크기가 TOAST_TUPLE_THRESHOLD(보통 2kB)를 넘을 때만 TOAST가 동작한다. 압축이나 행 밖 이동을 TOAST_TUPLE_TARGET(보통 2kB, 테이블별 조정 가능)보다 짧아질 때까지 한다. 값 하나의 논리 크기 한계는 1GB다.
  - 저장 전략은 4가지다. PLAIN은 압축과 행 밖 저장을 막는다. EXTENDED(대부분 기본)는 압축을 먼저 시도하고 그래도 크면 행 밖으로 보낸다. EXTERNAL은 행 밖만 허용하고 압축은 안 해서 text·bytea 부분 문자열 연산이 빠르다. MAIN은 압축만 허용하고 행 밖 저장은 최후 수단이다. ALTER TABLE ... SET STORAGE로 컬럼별 변경한다.
  - 행 밖 값은 압축 뒤 최대 약 2000바이트 청크(페이지당 4행 기준)로 쪼개 TOAST 테이블에 저장한다. 컬럼은 chunk_id, chunk_seq, chunk_data이고 (chunk_id, chunk_seq) 유니크 인덱스를 쓴다. 본 테이블의 포인터는 값 크기와 무관하게 18바이트다.
  - UPDATE에서 행 밖 컬럼이 바뀌지 않으면 TOAST 비용이 없다. 공식 문서의 간이 테스트에서 HTML 페이지와 URL 테이블은 TOAST 포함 원본의 약 절반 크기였다. 본 테이블은 전체의 약 10%였고, 7kB로 자른 비교 테이블과 실행 시간 차이는 없었다. 압축 방식은 컬럼의 COMPRESSION 옵션이나 default_toast_compression으로 정한다.
- 설계에 주는 것:
  - 프롬프트·응답 본문은 별도 컬럼에 두어도 TOAST가 자동으로 행 밖에 보관한다. 요청 로그의 본 테이블(시각, 모델, 토큰 수, 지연, 상태)은 작게 유지되어 집계·필터 쿼리가 빠르다. 본문을 따로 분리한 테이블은 필수가 아니고 선택이다. 이 점은 문서 서술에서 추론한 것이다.
  - 본문 텍스트 컬럼은 기본 EXTENDED(압축)를 유지한다. LLM 프롬프트와 응답은 압축이 잘 되는 텍스트라 저장량이 줄어든다. 압축률 자체는 이 문서에 수치가 없다. 일부 구간만 잘라 읽는 일이 잦으면 EXTERNAL을 검토하되 저장 공간이 늘어난다.
  - 자주 조회하는 작은 메타 컬럼(상태, 토큰 수, 라운드 번호, 페르소나 ID)은 본문과 같은 행에 두어도 된다. 행이 2kB를 넘을 때만 큰 컬럼부터 밖으로 나가기 때문이다. 다만 행이 2kB 안팎이면 어느 컬럼이 밖으로 나갈지 예측하기 어렵다.
  - SSE 청크나 토론 라운드 중간 상태를 같은 행에 반복 UPDATE하는 설계는 피한다. 본문 컬럼이 바뀌면 새 TOAST 청크를 다시 쓴다. 바뀌지 않는 컬럼은 비용이 없다는 점을 이용해, 본문은 한 번 INSERT하고 이후에는 작은 컬럼만 UPDATE하거나 이벤트를 append-only 행으로 쌓는다.
  - 보존·삭제는 파티션 DROP이 유리하다. 대용량 본문을 DELETE하면 본 테이블과 TOAST 테이블 양쪽에 죽은 행이 생겨 vacuum 부담이 커진다. 이 점은 TOAST가 별도 테이블이라는 구조에서 추론한 것으로, 문서가 직접 말한 내용은 아니다. 값 하나는 1GB를 넘을 수 없으니 거대한 문서 적재 본문은 별도 저장소나 분할을 고려한다.
- 스키마 요소: pg_class.reltoastrelid · chunk_id · chunk_seq · chunk_data · TOAST_TUPLE_THRESHOLD · TOAST_TUPLE_TARGET · TOAST_MAX_CHUNK_SIZE · toast_tuple_target · default_toast_compression · PLAIN · EXTENDED · EXTERNAL · MAIN · ALTER TABLE ... SET STORAGE
- 주의점: 공식 문서라 로그 설계 지침이 아니라 저장 메커니즘 설명이며, 압축률이나 로그 워크로드 실측은 없다. 비교 테스트는 HTML 페이지 기준이고 vacuum·파티션 관련 시사점은 구조에서 추론한 것이다.

## [A057] PostgreSQL Documentation: JSON Types (8.14)

- 출처: PostgreSQL Global Development Group, 2026, https://www.postgresql.org/docs/current/datatype-json.html
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - json 은 입력 텍스트를 그대로 저장해 매번 다시 파싱한다. jsonb 는 분해된 이진 형식이라 입력은 약간 느리지만 처리는 크게 빠르고 인덱싱도 된다. 문서는 특별한 사정이 없으면 jsonb 를 쓰라고 권한다.
  - jsonb 는 공백, 키 순서, 중복 키를 보존하지 않는다(중복 키는 마지막 값만 남는다). 숫자는 numeric 으로 저장돼 범위를 벗어나면 거부되고 NaN·infinity 는 안 된다. 문자열에 \u0000 은 들어갈 수 없다.
  - GIN 인덱스는 두 가지다. 기본 jsonb_ops 는 ?, ?|, ?&, @>, @?, @@ 를 지원한다. jsonb_path_ops 는 @>, @?, @@ 만 지원하지만 인덱스가 보통 훨씬 작고 검색이 빠르다. 단 값이 없는 구조({"a": {}})는 인덱스 항목이 없어 전체 인덱스 스캔이 된다. 인덱스가 색인된 컬럼에 직접 적용된 연산자에만 쓰이므로 jdoc->'tags' ? 'qui' 는 표현식 인덱스 GIN ((jdoc -> 'tags')) 가 있어야 탄다. 표현식 인덱스는 전체 GIN 보다 작고 빠르다.
  - 문서 설계 권고는 두 가지다. 유연해도 JSON 구조는 어느 정도 고정하라. 갱신은 행 전체에 row-level lock 을 걸므로 문서 크기를 제한하고, 더 쪼갤 수 없는 원자 단위 데이터를 담아라. 수치 기준(바이트 한도 등)은 문서에 없다.
- 설계에 주는 것:
  - 페이로드 컬럼(LLM 요청·응답 본문, RAG 검색 결과, 페르소나 발언 메타, 도구 호출 인자)은 json 이 아니라 jsonb 로 둔다. 원문 바이트 보존이 필요한 경우만 text 나 json 을 쓴다.
  - 자주 거르고 조인하는 값(timestamp, trace_id, request_id, 서버 구분, 레벨, 이벤트 종류, 토론 라운드, 페르소나)은 jsonb 안에 넣지 말고 일반 컬럼으로 뺀다. 문서가 말하는 고정 구조 권고와, 일반 컬럼에는 btree 를 쓸 수 있다는 점에 근거한 판단이다(후자는 문서에 직접 나오지 않으며 추정).
  - jsonb 검색이 필요하면 전체 GIN 하나 대신 질의 패턴별 표현식 GIN 이나 jsonb_path_ops 를 고른다. 쓰기가 많은 로그 테이블에서 인덱스 크기를 줄이는 방향이다. 단 쓰기 비용은 이 문서에 수치가 없어 확인하지 못했다.
  - 로그 한 행은 이벤트 하나의 원자 단위로 둔다. 토론 3라운드 전체나 SSE 스트림 전체를 한 jsonb 문서에 모아 UPDATE 로 덧붙이지 않는다. 갱신이 행 전체를 잠그기 때문에 청크·라운드마다 INSERT 하는 append-only 가 맞고, 필요하면 완료 시점에 요약 행을 따로 쓴다.
  - jsonb 는 \u0000 을 거부하고 중복 키·키 순서·공백을 잃는다. 외부 LLM 응답 원문을 그대로 감사용으로 보존해야 하면 jsonb 와 별개로 text 컬럼을 두거나 저장 전에 \u0000 을 제거하는 처리를 쓰기 경로에 넣는다. 큰 수·NaN 도 거부 대상이다.
- 스키마 요소: json · jsonb · jsonpath · jsonb_ops · jsonb_path_ops · api · jdoc · websites · doc · CREATE INDEX idxgin ON api USING GIN (jdoc) · CREATE INDEX idxginp ON api USING GIN (jdoc jsonb_path_ops) · CREATE INDEX idxgintags ON api USING GIN ((jdoc -> 'tags'))
- 주의점: 범용 공식 문서라 로그 저장 전용 조언, 파티션, 보존, 쓰기 처리량 수치는 없고, 예시 테이블(api, websites)도 로그가 아닌 일반 문서 데이터다. 인덱스 크기와 쓰기 비용의 차이는 '보통 훨씬 작다' 같은 정성 표현뿐이라 우리 워크로드로 직접 측정해야 한다.

## [A058] PostgreSQL Documentation: Routine Vacuuming

- 출처: PostgreSQL Global Development Group, 2026, https://www.postgresql.org/docs/current/routine-vacuuming.html
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 삽입만 있는 테이블도 vacuum 이 필요하다. 이유는 가시성 맵 갱신(index-only scan 가속, 다음 vacuum 이 페이지를 건너뜀)과 동결(freeze)이다. XID 는 32비트이고 모든 테이블은 20억 트랜잭션 안에 한 번은 vacuum 되어야 랩어라운드 데이터 손실을 피한다.
  - 삽입 전용 테이블은 autovacuum_freeze_max_age(기본 2억 트랜잭션)에 도달하면 강제 autovacuum 이 돈다. 이 값을 20억까지 올리면 pg_xact 약 0.5GB, pg_commit_ts 약 20GB 가 든다. 기본값은 pg_xact 약 50MB, pg_commit_ts 약 2GB 다.
  - 삽입 기반 발동 조건은 vacuum insert threshold = autovacuum_vacuum_insert_threshold + autovacuum_vacuum_insert_scale_factor * reltuples * (1 - relallfrozen/relpages) 이다. 삽입만 하는 테이블에는 autovacuum_freeze_min_age 를 낮추면 일찍 동결된다고 문서가 말한다.
  - 랩어라운드 경고는 한계 1억 트랜잭션 전부터 나온다. 3백만 트랜잭션 미만이면 새 XID 발급을 거부한다. autovacuum 설정은 테이블별 storage parameter 로 덮어쓸 수 있다.
- 설계에 주는 것:
  - 로그 테이블은 삽입 전용이라 dead tuple 기준 vacuum 은 돌지 않는다. autovacuum_vacuum_insert_threshold 와 insert_scale_factor 를 테이블별 storage parameter 로 낮춰 가시성 맵을 자주 채운다. 큰 테이블일수록 기본 비율(스케일 팩터)이 발동을 늦춘다.
  - 로그 테이블에는 UPDATE/DELETE 를 하지 않고 append-only 로 설계한다. 그러면 freeze 비용만 남는다. 테이블별 autovacuum_freeze_min_age 를 낮춰 일찍 동결시킬 수 있다.
  - 보존 삭제는 DELETE 대신 시간 범위 파티션을 DROP 하는 방식을 쓴다. 이는 문서에 직접 나온 내용이 아니라 추론이다. 근거는 dead tuple 과 vacuum 부하를 피한다는 점이다. 파티션 단위로 vacuum 대상이 작아지고 오래된 파티션은 전부 동결된 정적 상태가 된다.
  - index-only scan 이 필요한 조회(예: 요청 ID 로 조회)가 있으면 가시성 맵이 최신이어야 한다. 이 경로에는 커버링 인덱스를 두고 삽입 기반 vacuum 을 자주 돌리도록 맞춘다.
  - 여러 로그 행을 한 트랜잭션에 묶어 쓰면 XID 소모가 준다. 이 역시 문서의 직접 내용이 아닌 추론이다. 초당 트랜잭션이 많은 서버는 기본값 2억 트랜잭션에 빨리 닿으므로 pg_stat 의 age(relfrozenxid) 를 모니터링하고 필요하면 freeze_max_age 를 올린다.
- 스키마 요소: pg_class.relfrozenxid · pg_class.relminmxid · pg_class.reltuples · pg_class.relpages · pg_class.relallfrozen · autovacuum_freeze_max_age · vacuum_freeze_min_age · vacuum_freeze_table_age · autovacuum_vacuum_insert_threshold · autovacuum_vacuum_insert_scale_factor · autovacuum_vacuum_threshold · autovacuum_vacuum_scale_factor · autovacuum_vacuum_max_threshold · autovacuum_analyze_threshold · autovacuum_analyze_scale_factor · pg_stat_progress_vacuum · pg_xact · pg_commit_ts
- 주의점: 로그 테이블 스키마 자료가 아니라 운영 설정 문서라서 컬럼 설계에 직접 주는 것은 없다. 파티션 DROP 과 트랜잭션 배칭은 이 문서에 없고 조사자가 추론한 것이다.

## [A059] pg_partman documentation (pg_partman.md)

- 출처: pgpartman 프로젝트 (공식 저장소 development 브랜치), 2025, https://github.com/pgpartman/pg_partman/blob/development/doc/pg_partman.md
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - pg_partman 5.x 는 PostgreSQL 14 이상이고 선언적 파티셔닝만 쓴다. 범위 파티션은 시간과 정수 id 기준, 기본 파티션(default)이 자동 생성되어 범위 밖 데이터를 잡는다. check_default() 로 감시하고 partition_data_* 로 옮긴다.
  - premake 기본값은 4이고 현재 파티션 포함 최소 5개를 미리 만든다. 일 단위면 오늘과 이후 4일치가 생긴다. 새 파티션은 기존 데이터 기준으로 만들어지므로 입력될 시간 범위를 premake 가 덮도록 높여야 한다. 기본 4는 jobmon 이 연속 3회 실패에 경보를 내기 전에 사람이 개입할 여유를 두려는 값이다.
  - retention 컬럼에 '1 month' 같은 interval 문자열을 넣으면 그보다 오래된 데이터만 든 파티션을 정리한다. 기본은 DROP 이 아니라 detach 이고(retention_keep_table 기본 true, retention_keep_index 기본 true), false 로 바꾸면 실제 삭제한다. retention_schema 를 쓰면 다른 스키마로 옮기며 keep_table 보다 우선한다. 마지막 파티션 1개는 지우지 않는다.
  - run_maintenance() 는 premake 부족분만 만들기 때문에 자주 돌려도 안전하다. 여러 파티션 세트가 있으면 run_maintenance_proc() 이 세트마다 commit 해 락 경합을 줄인다. 내장 BGW 는 이 프로시저를 호출하는 스케줄러일 뿐이다. UTC 운영을 강하게 권하고, 템플릿 테이블로 PK/유니크 인덱스를 파티션별로 적용하되 전체 유일성은 보장되지 않는다.
- 설계에 주는 것:
  - 로그 테이블은 created_at(timestamptz, UTC) 를 control 컬럼으로 하는 range 파티션으로 만들고 pg_partman 의 create_parent 로 등록한다. 일 단위로 시작하고 premake 는 기본 4 이상으로 둔다(주말 점검 등 유지보수 공백을 덮도록).
  - 보존 기간은 테이블 종류별로 part_config.retention 을 다르게 준다. 예를 들어 LLM 호출 원본·SSE 이벤트는 짧게(예 30일), 토론 결론·감사 성격은 길게 잡는다. 행 DELETE 대신 파티션 단위로 지워 VACUUM 부담을 없앤다.
  - 삭제 전에 보관이 필요하면 retention_keep_table=true(기본)로 detach 만 하거나 retention_schema='archive' 로 옮긴 뒤 덤프하고 지운다. 실제 DROP 은 retention_keep_table=false 일 때만 일어난다. 처음에는 detach 로 시작해 안전하게 운영한다.
  - PK 나 유니크 제약은 파티션 키(created_at)를 포함해야 한다. 로그 id 는 (id, created_at) 복합으로 잡거나 UUIDv7 처럼 시간순 키를 쓰고, 전체 유일성이 필요한 컬럼은 check_unique_constraints.py 로 별도 점검한다. 인덱스는 템플릿 테이블 또는 부모에 만들어 새 파티션에 자동 적용한다.
  - 유지보수는 pg_cron 또는 BGW 로 run_maintenance_proc() 을 주기 실행하고 check_default() 로 기본 파티션 유입을 알림에 연결한다. 게이트웨이와 에이전트 두 서버가 같은 DB 를 쓰므로 유지보수 잡은 한 곳에서만 돌린다. 파티션 수가 많아지면 max_locks_per_transaction(기본 64) 조정이 필요하다.
- 스키마 요소: part_config · part_config_sub · parent_table · control · partition_interval · partition_type · premake · automatic_maintenance · template_table · retention · retention_schema · retention_keep_index · retention_keep_table · retention_keep_publication · epoch · constraint_cols · optimize_constraint · infinite_time_partitions · datetime_string · jobmon · undo_in_progress · inherit_privileges · constraint_valid · ignore_default_data · maintenance_order · maintenance_last_run · async_partitioning_in_progress · run_maintenance() · run_maintenance_proc() · create_partition() · check_default() · partition_data_* · drop_partition_time() · drop_partition_id() · pg_partman_bgw.jobmon · check_unique_constraints.py
- 주의점: 공식 설정 문서라 로그 쓰기 속도나 파티션 크기 같은 실측 수치가 없고, 일·월 중 어느 단위가 맞는지는 우리 로그량으로 따로 정해야 한다. 확장 설치가 필요해 관리형 PostgreSQL 에서 pg_partman 이나 pg_cron 지원 여부를 별도로 확인해야 한다. 본문 중 jobmon 연동과 서브파티션 세부는 훑기만 했다.

## [A060] Postgres Indexing: When Does BRIN Win?

- 출처: Paul Ramsey, Crunchy Data, 2022, https://www.crunchydata.com/blog/postgres-indexing-when-does-brin-win
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - BRIN 은 시간처럼 물리 저장 순서와 상관이 큰 컬럼에서만 효과가 있다. 로그 테이블, GPS 점, IoT 측정값이 예로 나온다. 상관이 없는 random 키에서는 전체 스캔과 같아서(207~250ms) 쓸모가 없었다.
  - 100만 행, 42MB 테이블에서 인덱스 크기는 B-tree 21MB, BRIN 24kB(기본 pages_per_range=128)였다. BRIN 이 약 1000배 작고, 삽입 비용도 훨씬 낮다.
  - 100~1000행을 읽는 좁은 조회는 B-tree 가 빠르다(0.5~2ms 대 BRIN 10~11ms). 10만 행에서는 BRIN seq 67ms 가 B-tree seq 85ms 를 앞섰다. 결과가 커질수록 BRIN 이 유리하다.
  - pages_per_range 를 조회 폭에 맞춰 줄이면 좁은 조회가 빨라진다. 100행 조회가 128일 때 11ms, 8일 때 2.5ms 였다. 1만 행 이상 조회는 값에 상관없이 비슷했다. 이 테이블은 페이지당 약 156행이다.
- 설계에 주는 것:
  - created_at 같은 시간 컬럼은 append-only 로그 테이블에서 물리 순서와 일치하므로 B-tree 대신 BRIN 인덱스를 기본 후보로 둔다. 인덱스가 테이블의 0.1% 수준이라 쓰기 부담이 거의 없다.
  - 행을 UPDATE 하거나 DELETE 하면 상관이 깨지고 BRIN 이 약해진다. LLM 호출, 토론 라운드, 적재 이벤트 로그는 insert 전용으로 설계한다. 상태 변경은 새 행으로 추가한다.
  - 특정 request_id 나 trace_id 한 건을 찾는 좁은 조회는 BRIN 으로 느리다. 이런 id 컬럼에는 B-tree 를 따로 둔다. 시간 범위 조회만 BRIN 에 맡기는 이중 구성을 쓴다.
  - 자주 쓰는 시간 범위 폭이 좁으면(수백 행) pages_per_range 를 32 이하로 낮춘다. 로그 행이 넓으면 페이지당 행 수가 줄어 같은 값이라도 효과가 달라지므로, 실제 행 크기로 측정해 정한다.
  - 행 폭이 큰 payload 컬럼(프롬프트, 응답 본문)은 페이지당 행 수를 줄여 BRIN 범위 효율을 떨어뜨린다. 본문은 별도 테이블로 분리하거나 좁은 요약 로그 테이블과 나누는 것을 검토한다. 이 항목은 글에서 직접 다루지 않아 추론이다.
- 스키마 요소: test · random · sequential · value · btree_random_x · btree_sequential_x · brin_random_x · brin_sequential_x · pages_per_range
- 주의점: 테스트는 100만 행 float8 합성 테이블이고 완전 상관(sequential)과 완전 무상관(random) 두 극단만 비교했다. 실제 로그는 중간 상관이고, 글 위쪽 갱신 안내에 따르면 대규모 비정렬 테이블에는 minmax_multi 와 PG18 이후 재측정이 권장된다. 파티셔닝과 보존은 다루지 않는다.

## [A061] When Good Correlation is Not Enough

- 출처: Haki Benita, 2023, https://hakibenita.com/postgresql-correlation-brin-multi-minmax
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - BRIN 은 인접 페이지 묶음마다 최솟값과 최댓값만 저장해서, 시간순으로 쌓이는 로그 테이블에서 인덱스가 520kB 로 B-Tree 21MB 의 약 1/40 이다. 100만 행, 1분 범위 조회가 BRIN 8.5ms, B-Tree 0.145ms, 인덱스 없음 1334ms 이다.
  - 상관도 0.97 로 높아도 70행마다 1년 뒤 값이 한 개씩 섞이면 BRIN minmax 조회가 3257ms 로 느려진다. 정상일 때의 약 300배이고 전체 스캔보다 약 3배 느리며 Rows Removed by Index Recheck 가 999940 이다.
  - PG14 의 timestamptz_minmax_multi_ops 는 범위 안에 값과 구간을 여러 개 담아 이상치를 따로 둔다. 같은 조회가 29.6ms, 인덱스 크기는 1304kB 이다.
  - 운영 사례에서 결제 프로세스 created 컬럼 상관도가 약 0.97 이었다. 만료 처리 UPDATE 가 최근 행을 빈 옛 블록으로 옮겨 이상치가 생겼고, 쿼리가 5분 넘게 걸렸다. multi-minmax 로 바꾸자 인덱스 1.6MB 에서 12MB 로 커지고 5초에 끝났다.
- 설계에 주는 것:
  - 로그 테이블은 INSERT 전용으로 쌓고 UPDATE 와 DELETE 를 피한다. UPDATE 는 새 행을 빈 옛 블록에 써서 BRIN 범위를 오염시킨다. 상태 변경(예: 토론 진행중에서 종료)은 별도 행을 추가하는 이벤트 방식이나 별도 상태 테이블로 둔다.
  - 시간 컬럼(created_at timestamptz)에는 B-Tree 대신 BRIN 인덱스를 검토한다. 크기가 약 1/40 이고 시간 범위 조회에 충분하다. pages_per_range 는 글에서 10 을 썼으므로 실측 후 정한다.
  - 늦게 도착하거나 재적재되는 행이 생기면 minmax 대신 timestamptz_minmax_multi_ops(PG14 이상)를 쓴다. SSE 스트림이 끝난 뒤 한꺼번에 기록하거나 문서 적재를 재시도하는 경로가 이런 이상치 후보이다. 인덱스 크기가 약 2.5배 커지는 비용을 감수한다.
  - pg_stats.correlation 값만 믿지 않는다. 0.97 이어도 망가진다. 운영 중 pageinspect 의 brin_page_items 로 범위 폭을 확인하고, EXPLAIN 에서 Rows Removed by Index Recheck 가 큰지 점검하는 절차를 둔다.
  - 시간 파티션을 쓰면 파티션 하나가 작아져 이상치의 영향 범위도 줄어든다. 이 부분은 글에 없고 설계 추론이다. 건별 정확 조회(request_id, trace_id)는 BRIN 이 맞지 않으므로 B-Tree 를 따로 둔다.
- 스키마 요소: t(id, happened_at, padding) · t_outliers · happened_at timestamptz · pages_per_range=10 · values_per_range · timestamptz_minmax_multi_ops · int4_minmax_multi_ops · pg_stats.correlation · brin_page_items · brin_metapage_info · payment process 테이블의 creation date 컬럼
- 주의점: 글의 100만 행 실험은 이상치를 70행마다 하나씩 넣은 인위적 설정이고, 운영 사례의 수치(1.6MB, 12MB, 5초)는 자기 환경 한 건이다. 로그 테이블 구조 자체(컬럼, 이벤트 종류)는 다루지 않으므로 인덱스 선택 근거로만 쓸 수 있다.

## [A062] The Surprising Impact of Medium-Size Texts on PostgreSQL Performance

- 출처: Haki Benita, 2020, https://hakibenita.com/sql-medium-text-performance
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - TOAST 는 행이 약 2KB(toast_tuple_target 기본값)를 넘을 때만 값을 별도 테이블로 뺀다. 압축 후 크기가 기준이다. 약 1800자짜리 중간 크기 텍스트는 인라인에 남아 행을 넓힌다.
  - 50만 행 실측: 인덱스 없이 id 로 1행을 찾는 전체 스캔이 small 25ms, large(4096자, TOAST) 37ms, medium(1800자, 인라인) 173ms 였다. 테이블 크기는 small 21MB, large 25MB(TOAST 1953MB 별도), medium 977MB 였다.
  - 인덱스로 1행을 찾으면 세 테이블 모두 0.6~0.8ms 로 같았다. 인덱스로 절반(25만 행)을 읽으면 small 60ms, large 70~86ms, medium 284ms(첫 실행 3199ms)였다. 문제는 많은 행을 읽는 쿼리에서 나타난다.
  - 해결책 둘: toast_tuple_target 을 최소 128바이트까지 낮춰 중간 텍스트를 TOAST 로 밀어내기, 또는 중간 텍스트 컬럼을 별도 테이블로 분리하기. 저자는 파이썬 traceback 을 담은 오류 테이블이 빠르게 커져 쿼리가 느려지자 오류 본문을 별도 테이블로 옮겨 빨라졌다고 쓴다.
- 설계에 주는 것:
  - 스택 트레이스, 프롬프트, 응답 본문처럼 수백~수천 자 텍스트는 이벤트 로그 본문 테이블에 두지 않는다. 오류 상세와 LLM 요청/응답 본문은 별도 테이블(예: log_event_payload, FK 는 event_id)로 분리하고, 메타 테이블은 좁게 유지한다.
  - 시간대별 집계나 상태 조회처럼 많은 행을 훑는 쿼리가 주 용도인 좁은 테이블(id, ts, level, service, trace_id, status, latency_ms 등 고정폭 위주)을 따로 두면 스캔 IO 가 작아진다.
  - 분리가 번거로운 테이블에는 ALTER TABLE ... SET (toast_tuple_target=128) 로 중간 텍스트를 TOAST 로 밀어낼 수 있다. 다만 새로 쓰는 행에만 적용되므로 테이블을 만들 때 정한다.
  - 인덱스 접근으로 한두 행을 찾는 조회(trace_id 로 한 요청 추적)는 행 폭에 영향이 거의 없다. 폭 문제는 기간 범위 스캔과 집계에서 생기므로, 두 용도를 테이블로 갈라 설계한다.
  - TOAST 는 본문을 읽을 때 추가 IO 가 든다(large 의 LIKE 스캔 7.3초). 본문 검색은 인덱스나 별도 검색 구조 없이 전체 스캔하지 않도록, 본문 컬럼은 메타 필터로 행을 줄인 뒤에만 읽게 한다.
- 스키마 요소: toast_test_small · toast_test_medium · toast_test_large · toast_test_value (fk, value) · toast_test (id, value_id) · toast_tuple_target · pg_toast.chunk_id · pg_toast.chunk_seq · pg_toast.chunk_data · pg_table_size · pg_relation_size · pg_total_relation_size
- 주의점: 실험은 랜덤 문자열 50만 행, 단일 컬럼, 병렬 쿼리를 끈 환경이라 실제 로그 분포와 다르다. 로그 전용 스키마나 파티션, 보존, 쓰기 방식은 다루지 않고, PostgreSQL 버전도 명시되지 않았다(2020년 글).

## [A063] Postgres large JSON value query performance

- 출처: Evan Jones (evanjones.ca), 2022, https://www.evanjones.ca/postgres-large-json-performance.html
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 값이 약 2kiB(정확히 2032바이트, 8kiB 페이지에 튜플 4개 기준)를 넘으면 압축 후 TOAST 별도 테이블로 밀려, JSON·JSONB·HSTORE·TEXT·BYTEA 모두 조회가 2~10배 느려진다.
  - 100만 행, 키 10쌍 측정(ms). JSONB는 인라인 비압축 746, 인라인 압축 1178, TOAST 비압축 3393, TOAST 압축 7624. 압축은 약 2배, TOAST는 약 5배 느리다.
  - JSONB 키 접근은 BYTEA 접두 조회(380ms)보다 약 2배 느리다. HSTORE는 JSONB보다 10~20% 빠르다. JSON 타입은 10797~22197ms로 사용하지 말라고 한다.
  - 권고는 일반 스키마리스 데이터에 JSONB, Postgres 14 이상은 LZ4 압축, 조회 성능이 중요하면 큰 JSON을 여러 행으로 분할하는 것이다. LZ4는 직접 측정하지 않았다.
- 설계에 주는 것:
  - JSON 타입은 쓰지 않고 JSONB로 둔다. 로그의 가변 필드(payload, 메타데이터)는 JSONB 컬럼 하나로 받는다.
  - 자주 거르고 집계하는 값(시각, 레벨, 요청 ID, 페르소나, 라운드, 토큰 수, 지연 시간)은 JSONB 안에 넣지 않고 일반 타입 컬럼으로 뺀다. 큰 값을 읽을 때만 TOAST 비용이 든다.
  - LLM 프롬프트·응답 본문, RAG 검색 결과 같은 2kiB 넘는 큰 페이로드는 이벤트 테이블과 분리한 본문 전용 테이블(1:1 또는 청크 행)에 둔다. 목록·집계 쿼리가 TOAST를 건드리지 않게 하려는 것이다.
  - 큰 텍스트·JSONB 컬럼에는 Postgres 14 이상이면 ALTER COLUMN ... SET COMPRESSION lz4(또는 default_toast_compression)를 지정한다. 효과는 이 글이 아니라 인용된 다른 글 기준이므로 우리 데이터로 재측정한다.
  - SSE 청크나 토론 라운드 단위로 쪼개 한 행을 2kiB 안쪽으로 유지하는 설계를 검토한다. 행 분할은 글이 권고한 방식이다. 다만 행 수가 늘어나므로 파티션과 보존 정책과 함께 정한다.
- 스키마 요소: SET max_parallel_workers_per_gather = 0 · EXPLAIN ANALYZE · JSONB · HSTORE · BYTEA · TOAST
- 주의점: 측정은 PostgreSQL 13.4(GCP Cloud SQL, 4 vCPU), 전부 캐시에 올린 상태, 행당 하나의 컬럼, 단일 키 존재 여부 카운트 쿼리에 한정된다. LZ4 효과와 쓰기 비용, 로그 테이블 전용 스키마 예시는 글에 없다.

## [A064] 5mins of Postgres E3: Postgres performance cliffs with large JSONB values and TOAST

- 출처: Lukas Fittl, pganalyze, 2022, https://pganalyze.com/blog/5mins-postgres-jsonb-toast
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - Postgres 페이지는 8KB이고 페이지당 최소 4행이라 한 행은 약 2KB를 넘기면 먼저 압축을 시도하고, 그래도 안 맞으면 TOAST 별도 테이블로 밀려난다.
  - JSONB 값이 2KB 한계를 넘어 TOAST(압축 또는 비압축)로 가면 조회 성능이 크게 나빠진다. 글은 Evan Jones 의 측정 글을 인용할 뿐 수치는 싣지 않는다.
  - TOAST 값은 일부만 고쳐도 항상 값 전체를 복제한다. 1MB JSONB 문서의 키 하나만 갱신해도 전체 사본이 생기고, 그 결과 정리할 저장 공간과 WAL 트래픽이 늘며 눈에 잘 띄지 않는다.
  - 개선 패치가 Postgres 15에 여러 개 제안됐지만 TOAST 가 코어와 얽혀 있어 확장으로는 해결할 수 없다고 한다.
- 설계에 주는 것:
  - 큰 페이로드(LLM 프롬프트·응답 전문, RAG 청크 본문, 토론 라운드 전문)는 2KB를 넘기기 쉬우므로 자주 조회하는 메타 컬럼(시각, 요청 ID, 페르소나, 상태, 토큰 수)과 페이로드를 별도 테이블로 나눠 목록 조회가 TOAST를 건드리지 않게 한다.
  - 로그 행은 한 번 INSERT 하고 수정하지 않는 append-only 로 설계한다. 큰 JSONB 를 UPDATE 하면 전체 TOAST 값이 복제돼 WAL 과 dead tuple 이 늘기 때문이다.
  - SSE 스트리밍 중 토큰이나 청크를 하나의 큰 JSONB 컬럼에 계속 덧붙이는 UPDATE 방식은 피하고, 청크마다 행을 INSERT 하거나 완료 시 한 번만 기록한다.
  - 상태가 바뀌는 값(진행 상태, 라운드 결과 요약)은 작은 일반 컬럼으로 두고, 크고 불변인 본문만 JSONB 나 text 로 둔다. 검색이나 필터에 쓰는 필드는 JSONB 안에 묻지 않고 컬럼으로 승격한다.
  - 큰 본문 테이블은 시간 파티션으로 나눠 보존 기간이 지난 파티션을 DROP 하면 TOAST 정리 부담과 vacuum 비용을 줄일 수 있다. 이 부분은 글에 없는 추론이다.
- 주의점: 글은 5분짜리 영상 해설 요약이라 자체 실측 수치가 없고 Evan Jones 글과 PGConf NYC 2021 발표를 전달할 뿐이다. 2022년 글이며 이후 버전의 TOAST 개선 여부는 확인하지 못했다. 로그 설계에 대한 직접 권고는 없어 위 설계 시사점 중 일부는 글의 사실로부터 조사자가 끌어낸 추론이다.

## [A065] When To Avoid JSONB In A PostgreSQL Schema

- 출처: Dan Robinson, Heap, 2016, https://www.heap.io/blog/when-to-avoid-jsonb-in-a-postgresql-schema
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - JSONB 필드 안의 값은 PostgreSQL 이 통계를 쌓지 않는다. 플래너가 고정 추정치 0.1% 를 쓰기 때문에 조건 3개가 겹치면 약 1행으로 잘못 추정해 nested loop join 을 고르고, 같은 질의가 정규 컬럼일 때 약 300ms 인데 JSONB 일 때 584초(약 2000배 느림)였다. 행 수 추정 오차는 124,616배였다.
  - Heap 은 실제로 이 문제로 운영 장애를 겪었고, 전역 설정 enable_nestloop = off 로만 우회했다. 분석성 질의와 JSONB 를 같이 쓸 때 잘 터지고, 키-값/문서 저장 용도에서는 덜 문제가 된다.
  - JSONB 는 모든 행에 키 문자열을 반복 저장하고 중복을 제거하지 않는다. 1백만 행 예제에서 정규 컬럼 79MB, JSONB 164MB(2배 이상)였다. Heap 실데이터에서는 자주 쓰는 필드 45개를 컬럼으로 빼서 디스크를 약 30% 줄였다.
  - 컬럼 배치 기준: 컬럼은 행당 약 1비트(실제로는 처음 8컬럼 1바이트, 이후 64컬럼마다 8바이트)가 들므로, 10자 키는 80비트이니 그 필드가 전체 행의 1/80 이상에 존재하면 정규 컬럼이 이득이다. 대부분 행에 있는 값은 컬럼으로, 드문 선택 필드는 JSONB 로 두는 것이 권고이다.
- 설계에 주는 것:
  - 필터·정렬·조인·집계에 쓰는 필드(timestamp, request_id, session_id, persona, round, model, status, latency_ms, token 수, 오류 코드 등)는 JSONB 가 아니라 정규 컬럼으로 둔다. 로그를 'id + data blob' 한 칼럼으로 만들지 않는다.
  - 거의 모든 행에 있는 필드(모델명, 토큰 수, 단계명 등)는 키 반복 비용이 크므로 컬럼으로 빼고, 일부 이벤트에만 있는 선택 필드(도구 인자, RAG 검색 옵션, 예외 상세)만 JSONB 한 컬럼(예: extra/payload)에 둔다. 기준은 존재 비율 약 1/80 이상이면 컬럼이다.
  - 로그를 통계 질의(라운드별 지연 집계, 페르소나별 토큰 합, 로그와 다른 테이블 조인)에 쓸 예정이면 JSONB 안 값으로 WHERE 하지 않는다. 필요하면 JSONB 안 자주 쓰는 키를 생성 컬럼이나 정규 컬럼으로 승격하고, 승격 후 ANALYZE 로 통계를 확보한다.
  - 행 수가 많이 쌓이는 SSE 청크·LLM 호출 로그는 JSONB 키 반복이 용량에 직접 영향을 주므로(JSONB 가 2배 가까이 큼) 컬럼 중심 좁은 테이블로 설계하고, 파티션과 보존 기간 정책으로 총량을 관리한다. 페이로드 본문 같은 큰 값은 TOAST 로 따로 처리되는 별도 테이블이나 JSONB 컬럼으로 분리한다.
  - JSONB 조건이 섞인 질의는 EXPLAIN 으로 예상 행 수와 실제 행 수 차이를 점검하는 절차를 둔다. enable_nestloop = off 같은 전역 우회는 최후 수단으로만 쓴다.
- 스키마 요소: measurements · scientist_labs · value_1 · value_2 · value_3 · scientist_id · lab_name · properties · id · data · record ->> 'value_2' · enable_nestloop = off
- 주의점: 2016년 글이고 PostgreSQL 9.x 기준이라 최신 버전의 플래너 개선이나 JSONB 압축 변화는 반영되지 않았다. 584초 수치는 JSONB 필드로 분석성 조인을 하는 인위적 예제이고, 단순 적재 후 request_id 로 조회하는 로그 용도에서는 영향이 훨씬 작을 수 있다.

## [A066] PostgreSQL anti-patterns: Unnecessary json/hstore dynamic columns

- 출처: EDB Team (원 저자는 Craig Ringer 로 알려졌으나 페이지에는 EDB Team 으로만 표기), 2020, https://www.enterprisedb.com/blog/postgresql-anti-patterns-unnecessary-jsonhstore-dynamic-columns
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - json/jsonb 한 컬럼에 모든 데이터를 넣는 'JSON blob 테이블'은 EAV 의 새 형태다. 플래너가 컬럼 통계로 계획을 세우지 못하고, 인덱스·스캔 방식 대부분을 못 쓰며, 자기 조인과 필터가 늘어난다. 같은 질의가 관계형 스키마에서는 (type, phoneno) 인덱스로 더 빠르고 디스크 읽기도 적다고 주장한다(수치 측정은 없음).
  - jsonb 는 타입에 민감하다. '12345678'::jsonb = '"12345678"'::jsonb 는 false 다. 타입이 고정되지 않아 같은 필드에 숫자와 문자열이 섞여 들어오면 질의가 조용히 틀린다.
  - json 안의 값에는 CHECK 제약, ENUM, DOMAIN, 정규화 트리거를 쓰기 어렵다. 'Mobile' 과 'mobile', '1234 5678' 과 '12345678' 같은 표기 흔들림을 DB 가 막지 못한다.
  - json 을 써도 되는 기준은 정상적인 관계형 모델에 안 맞는 동적 속성이다. 주된 속성은 관계형 컬럼으로 두고 사용자 정의 추가 속성만 json 필드에 둔다. 인덱싱·질의 안 할 값이면 plain json 이 더 작고 송수신이 빠르다. 신규 앱은 hstore 대신 jsonb 를 쓴다.
- 설계에 주는 것:
  - 자주 필터·집계하는 필드(trace_id, session_id, 페르소나, 라운드 번호, 이벤트 종류, 상태, 지연 ms, 토큰 수, 모델명, 서버 구분)는 정규 컬럼(uuid, text, int, timestamptz)으로 둔다. 로그 한 줄 전체를 jsonb 한 컬럼에 넣는 설계는 피한다.
  - jsonb 는 모양이 제각각인 부가 정보에만 쓴다(LLM 요청·응답 원문, RAG 검색 파라미터, 도구 호출 인자, 에러 상세). 컬럼 이름은 payload 또는 extra 같은 하나로 두고 정규 컬럼과 역할을 분리한다.
  - 이벤트 종류·상태·레벨처럼 값이 정해진 필드는 ENUM 또는 CHECK 제약이나 DOMAIN 으로 묶어 표기 흔들림을 DB 에서 막는다. jsonb 안에서는 이 제약을 걸 수 없다.
  - jsonb 안 키를 자주 조건으로 쓰게 되면 그 키를 정규 컬럼으로 승격한다. 승격 전에는 jsonb 안에서 숫자와 문자열이 섞이지 않도록 쓰는 쪽(FastAPI 모델)에서 타입을 고정한다.
  - 원문을 검색하지 않고 통째로 저장만 하는 큰 본문(프롬프트, 응답 전문)은 jsonb 대신 json 또는 text 컬럼을 고려하거나 별도 테이블로 분리한다. 글은 json 이 더 작고 송수신이 빠르다고 말하지만 수치는 없어, 우리 환경에서 직접 재야 한다.
- 스키마 요소: people(id serial primary key, data jsonb not null) · person · phone · phone.type · phone.phoneno · phone.person_id · person.name · data -> 'phonenumbers' · jsonb_array_elements · object_id / key / value (EAV 구조)
- 주의점: 이 글은 로그가 아니라 사람·전화번호 같은 업무 엔티티 예시이고, 성능 비교는 수치 없이 주장만 있으며 2020년 글이라 이후 jsonb 인덱스(GIN 등) 발전은 다루지 않는다. 쓰기만 많고 읽기가 드문 로그에는 jsonb 단점의 일부(조인, 제약)가 덜 해당될 수 있다.

## [A067] A deeper look at old UUIDv4 vs new UUIDv7 in PostgreSQL 18

- 출처: Josef Machytka, credativ GmbH, 2025, https://www.credativ.de/en/blog/postgresql-en/a-deeper-look-at-old-uuidv4-vs-new-uuidv7-in-postgresql-18/
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 1M행 기본 키 인덱스 비교: UUIDv7 은 index_size 약 31.6MB, UUIDv4 는 약 40MB 로 v4 가 26~27% 크다. leaf_pages 는 3832 대 4861, avg_leaf_density 는 약 90 대 71, leaf_fragmentation 은 0 대 약 50 이다.
  - 5천만 행 삽입 시간은 빈 테이블에서 v7 1분 46초, v4 20분 39초이고, 이미 5천만 행이 있는 테이블에서는 v7 1분 40초, v4 46분 16초다. 인덱스 크기는 1504MB 대 1981MB, 3008MB 대 3956MB 다.
  - 1M행 ORDER BY id 인덱스 스캔은 v7 이 113ms(buffers hit 2821, read 7383), v4 가 318ms(hit 1004700)로 버퍼 접근이 약 100배 적다. pg_stats correlation 은 v7 이 1, v4 가 약 -0.0025 다.
  - v7 은 앞 48비트에 밀리초 Unix 시각을 담아 생성 시각이 노출된다. uuid_extract_timestamp(id) 로 꺼낼 수 있어 별도 시각 컬럼 없이 간격을 분석할 수 있지만 요청률이 새는 단점이 있다.
- 설계에 주는 것:
  - 추가만 하는 로그 테이블의 기본 키는 uuid DEFAULT uuidv7() 으로 둔다. v4 처럼 인덱스 리프가 흩어지지 않아 삽입이 시간순으로 한쪽 끝에만 쌓인다(PostgreSQL 18 필요).
  - 게이트웨이와 에이전트 두 서버가 각자 ID 를 만들어도 시간순이 대체로 유지되므로, 중앙 시퀀스 없이 요청·LLM 호출·토론 라운드 로그 행 ID 를 앱이나 DB 어느 쪽에서든 만들 수 있다. 단 서버 간 시계 오차에 따른 순서 어긋남은 이 글에서 확인하지 못했다.
  - 행 ID 의 시각 부분을 쓰면 별도 ts 컬럼 없이 uuid_extract_timestamp() 로 생성 시각을 구할 수 있다. 다만 조회와 보존 기준에는 명시적 timestamptz 컬럼을 같이 두는 편이 안전하다.
  - 시간 범위 파티션을 쓸 때 v7 키는 최신 파티션의 인덱스 오른쪽 끝에만 쓰기가 몰려 인덱스가 작게 유지된다. 오래된 파티션을 DROP 하는 보존 정책과 잘 맞는다(글에는 파티션 언급 없음, 추정).
  - v7 은 생성 시각이 ID 에 드러나므로 외부 응답이나 SSE 로 노출하는 ID 라면 요청률 정보가 새는지 검토한다. 내부 로그 전용 키는 문제가 적다.
- 스키마 요소: uuidv4_demo · uuidv7_demo · id uuid PRIMARY KEY DEFAULT uuidv7() · id uuid PRIMARY KEY DEFAULT uuidv4() · ord bigint GENERATED ALWAYS AS IDENTITY · uuidv7() · uuidv4() · gen_random_uuid() · uuid_extract_timestamp() · pgstatindex · bt_multi_page_stats · pg_stats.correlation · leaf_fragmentation · avg_leaf_density
- 주의점: 테스트는 id 와 ord 두 컬럼뿐인 단순 테이블이고 INSERT ... SELECT 단일 세션 순차 삽입이라, 여러 서버가 동시에 쓰는 실제 로그의 시계 오차나 동시성 효과는 측정하지 않았다. 파티셔닝, 보존, JSONB 같은 로그 특유의 설계는 다루지 않고 PostgreSQL 18 이 필요하다.

## [A068] Goodbye integers. Hello UUIDv7!

- 출처: Gordon Chan, Buildkite, 2023, https://buildkite.engineering/goodbye-integers-hello-uuids/
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - Buildkite 는 정수 기본키와 UUID 보조키를 함께 쓰다가, 새 테이블부터 UUIDv7 하나를 기본키로 쓰기로 했다. 외부 API 와 내부 외래키에 같은 값을 쓴다.
  - 무작위 UUID(v4)는 B-tree 인덱스의 임의 위치에 삽입돼 지역성이 나쁘다. 최근 데이터가 인덱스 전체에 흩어져 캐시 적중률이 떨어지고, 최신 데이터 조회에 많은 인덱스 페이지를 읽는다. 순차 키는 최신 데이터가 인덱스 오른쪽 끝에 모인다.
  - 앞 48비트를 타임스탬프로 바꾼 UUIDv4 호환 키를 시험했다. 다른 변경 여러 건과 함께 6주 동안 진행했고, 주 DB 의 WAL 발생률이 50% 줄었으며 쓰기 IO 도 비슷하게 줄었다. 키 변경만의 효과는 분리하지 못했다.
  - UUIDv7 은 상위 48비트에 밀리초 Unix 시각을 넣고, 6비트는 버전·변종, 나머지 74비트는 난수다. Postgres 의 기존 uuid 컬럼을 그대로 쓴다. 크기는 128비트로 64비트 대안의 두 배지만 행 전체에 비하면 작다고 판단했다.
- 설계에 주는 것:
  - 로그 테이블 기본키는 UUIDv7(uuid 컬럼)을 쓴다. 시간순으로 쌓여 B-tree 오른쪽 끝에 삽입되므로 무작위 UUIDv4 보다 인덱스 쓰기 부담이 작다. 별도의 순번 컬럼과 uuid 보조키를 둘 필요도 없다.
  - 한 요청을 여러 서버와 로그 테이블이 공유하는 trace_id, request_id 도 UUIDv7 로 만들면 서버 간 조정 없이 만들 수 있고 시간 정렬도 된다. 3라운드 토론의 라운드·페르소나 이벤트 행 키도 같은 방식으로 만든다.
  - 최근 로그를 자주 조회하므로 키나 시각 컬럼 인덱스가 최신 구간에 모이게 한다. 시간 파티션을 쓸 때 UUIDv7 키만으로 시각 범위를 가를 수 있는지는 자료에 없으므로, 파티션 키는 따로 created_at 으로 둔다.
  - WAL 50% 감소는 키 변경 외 다른 변경과 섞인 수치다. 로그처럼 쓰기가 많은 테이블에서 키 지역성이 쓰기 부하를 줄일 가능성의 근거로만 쓰고, 우리 환경에서는 직접 재야 한다.
  - 외부 시스템이 UUID 버전을 검사할 수 있으면 v7 이 걸릴 수 있다는 사례가 있다(Buildkite 고객 시스템). 로그 ID 를 외부에 노출한다면 호환을 확인한다. 내부 전용이면 문제없다.
- 스키마 요소: unix_ts_ms · rand_a · rand_b
- 주의점: 원문은 로그 테이블이 아니라 일반 OLTP 기본키 이야기이고, 파티션·보존·JSONB 같은 로그 설계 내용이 없다. WAL 50% 감소 수치는 여러 변경이 섞인 것이라 UUIDv7 단독 효과로 읽으면 안 된다.

## [A069] RFC 9562: Universally Unique IDentifiers (UUIDs)

- 출처: IETF (K. Davis, B. Peabody, P. Leach), 2024, https://www.rfc-editor.org/rfc/rfc9562
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - UUIDv4 같은 비시간순 UUID는 DB 인덱스 지역성이 나쁘다. 연속 생성한 값이 인덱스에서 멀리 떨어져 B-tree 삽입이 무작위 위치에서 일어나고, 성능 악화가 '극적'일 수 있다(서문, 6.11).
  - UUIDv7 비트 구성은 unix_ts_ms 48비트(밀리초, big-endian) + ver 4비트(0b0111) + rand_a 12비트 + var 2비트(0b10) + rand_b 62비트다. 무작위 74비트는 선택적으로 sub-ms 시간 분수(최대 12비트), 시드된 카운터, 난수로 채울 수 있다(5.7).
  - UUIDv6/v7은 원시 바이트로 정렬하면 시간순이 된다. 시간순 단조 UUID는 인덱스 지역성이 좋아 무작위 삽입 대비 성능 차이가 '한 자릿수 배(order of magnitude) 이상'이라고 적혀 있다. 실측 표는 없다(6.11).
  - DB에는 텍스트(288비트)가 아니라 128비트 이진값으로 저장해야 한다(SHOULD). 같은 밀리초 안 배치 생성은 카운터로 단조성을 보장하고, 카운터 롤오버 시 타임스탬프가 넘어갈 때까지 멈추는 것이 권고다. 단일 DB가 생성하는 UUID가 단조성이 가장 좋다(6.2, 6.13).
- 설계에 주는 것:
  - 모든 로그 테이블의 PK 는 PostgreSQL uuid 타입(16바이트 이진)으로 두고 text/varchar 로 저장하지 않는다. 텍스트는 288비트로 규격이 직접 비효율이라 지적한다.
  - 로그 행 ID 는 UUIDv7 로 만든다. 시간순 삽입이라 PK B-tree 오른쪽 끝에만 쓰여 append-only 로그의 쓰기 지역성이 좋다. v4 는 무작위 삽입이라 쓰지 않는다.
  - UUIDv7 상위 48비트가 밀리초 시각이라 id 정렬이 곧 시간 정렬이다. 시간 범위 조회는 id 범위로 가능하고, 별도 created_at 인덱스를 줄일 수 있다. 다만 시각 컬럼(timestamptz)은 질의와 파티션 키용으로 따로 둔다(규격은 UUID 파싱을 피하라고 권고, 6.12).
  - SSE 스트리밍 청크나 토론 3라운드처럼 같은 밀리초에 여러 행이 생기면 단조성이 깨질 수 있다. 카운터 또는 sub-ms 방식(rand_a)을 지원하는 생성기를 쓰거나, 순서가 중요한 행에는 seq 정수 컬럼을 따로 둔다.
  - 서버 두 대가 각자 ID 를 만들면 서버 간 완전한 단조성은 보장되지 않는다(규격은 단일 DB 생성이 최선이라고 적음). 로그 정렬은 id 와 시각 컬럼을 함께 쓰고, 한 요청의 추적용 trace_id 는 요청 시작 시 한 번 만든 UUIDv7 을 서버 간에 전달한다.
- 스키마 요소: unix_ts_ms · ver · rand_a · var · rand_b
- 주의점: 규격이라 '한 자릿수 배 이상' 성능 차이에 실측 수치나 출처가 없고, 로그 테이블 파티션·보존·인덱스 설계는 다루지 않는다. PostgreSQL 의 uuidv7() 내장 여부는 이 문서에 없어 확인하지 못했다.

## [A070] UUID Benchmark War

- 출처: Jeremy Schneider (Ardent Performance Computing), 2024, https://ardentperf.com/2024/02/03/uuid-benchmark-war/
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - PostgreSQL 에서 기본키 4종(text uuid, uuidv4, uuidv7, bigint identity)을 같은 조건으로 비교했다. 2,000만 행 테이블에 100만 행 삽입과 동시 조회를 pgbench 10 클라이언트로 돌렸다.
  - 100만 행 삽입 시간과 최종 크기는 uuid::text 410초·4.31GB, uuidv4 375초·2.65GB, uuidv7 290초·2.47GB, bigint 290초·1.97GB 였다. uuidv7 은 uuidv4 보다 30% 빠르고 7% 작았다. bigint 는 uuidv7 보다 25% 작았다.
  - uuidv4 는 데이터 지역성이 없어 PK 인덱스가 버퍼 캐시를 많이 차지했다. 그 결과 IO:DataFileRead 대기가 늘고 전체 작업이 느려졌다. 작업 집합(working set)이 커지는 효과다.
  - bigint 와 uuidv7 의 속도가 같게 나왔다. 저자는 동시 조회가 uuid 컬럼을 쓰지 않아 캐시 압박이 약했기 때문으로 추정하며 아직 검증하지 못했다고 밝힌다.
- 설계에 주는 것:
  - 로그 PK 는 uuidv4 를 피하고 bigint generated as identity 나 시간순 uuidv7 로 한다. 무작위 키는 삽입 시 인덱스 전체를 건드려 캐시를 소모한다.
  - UUID 를 text 컬럼에 저장하지 않고 native uuid 타입을 쓴다. text 는 같은 100만 행에서 크기가 약 63% 더 컸다(4.31GB 대 2.65GB).
  - append-only 로그는 단일 서버 DB 안에서 생성하는 bigint identity(cache 20)가 가장 작고 빠르다. 외부에 노출하거나 서비스 간에 합쳐야 하는 id(trace/request id)만 uuidv7 으로 둔다.
  - 여러 서버(게이트웨이·에이전트)가 같은 로그 테이블로 쓰면 identity 시퀀스는 한 DB 가 발급하고, 서버 쪽에서 미리 만들어야 하는 id 는 uuidv7 로 한다. 시간순이라 인덱스 지역성이 유지된다.
  - FK 컬럼과 보조 인덱스에도 id 타입 크기가 그대로 반복된다. 로그 테이블이 많은 FK 를 가지면 uuid 16바이트 대 bigint 8바이트 차이가 인덱스 전체 크기에 곱해진다.
- 스키마 요소: records · id · foreign_table_id · data · bigint generated by default as identity (cache 20) · gen_random_uuid() · uuidv7() · pg_buffercache · pg_buffercache_usage_counts() · IO:DataFileRead
- 주의점: 1 코어 2GB 메모리, shared_buffers 1GB 의 소형 인스턴스 한 대에서 3회 반복한 결과다. uuidv7 은 당시 PostgreSQL 17 커밋페스트 패치(v17)라 문법과 동작이 바뀔 수 있다. 쓰기 위주의 단일 테이블 벤치라 파티션, JSONB 페이로드, 다중 인덱스 로그 테이블의 결과와 다를 수 있다. 그리고 bigint 와 uuidv7 의 차이는 이 실험에서 분리되지 않았다.

## [A071] Performance implications of partitioning by UUIDv7 range in PostgreSQL v18

- 출처: Jonathan Reis 질문, David Rowley, Greg Sabino Mullane(Crunchy Data), Laurenz Albe(Cybertec), Olof Salberger 답변 (pgsql-performance), 2025, https://www.postgresql.org/message-id/CAE_7N37Amq_G6bZDpv9tbxcZJNGVhSv8mt2MJgdZTqGO5Pdbnw%40mail.gmail.com
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - UUIDv7 id 컬럼 자체를 PARTITION BY RANGE (id) 로 걸 수 있다. 조건이 상수(id BETWEEN uuidv7_floor(ts1) AND uuidv7_floor(ts2))면 플래너가 파티션을 잘라낸다. uuid_extract_timestamp(id) 같은 함수로 감싼 조건은 파티션 가지치기가 안 된다(David Rowley). 다른 테이블의 컬럼 값과 비교하면 플래너는 못 자르고 실행기가 자를 수 있다.
  - uuid_extract_timestamp(id) 식으로 파티션하면 파티션 경계가 날짜로 읽히고 쿼리가 단순해지며 pg_partman 도 쓸 수 있다. 그러나 PK 는 파티션 키를 포함해야 해서 id 단독 PK 를 전체 테이블에 걸 수 없다. 파티션마다 PK 를 따로 만들면 되지만 그 테이블을 외래키로 참조할 수 없다(Laurenz Albe, David Rowley).
  - id 로 파티션하면 PK 와 외래키가 되지만 경계값이 UUID 로 보여 사람이 읽기 어렵고, 시각을 UUIDv7 하한값으로 바꾸는 uuidv7_floor 같은 함수가 필요하다. pg_partman 은 p_time_encoder := 'partman.uuid7_time_encoder', p_time_decoder := 'partman.uuid7_time_decoder' 옵션으로 UUIDv7 컬럼을 일 단위로 파티션할 수 있다(Greg).
  - 파티션을 쓰는 주목적이 오래된 데이터를 파티션째 DROP 하는 것이면 외래키를 쓰지 않으니 파티션별 PK 로 충분하다(질문자 결론). 질문자는 두 방식을 부하 테스트하겠다고 했고 스레드에 성능 수치는 없다. 예제 데이터는 파티션 3개에 11만~33만 행 규모이고 EXPLAIN 으로 가지치기만 확인했다.
- 설계에 주는 것:
  - 로그 행 id 를 uuidv7 로 하고 시간 범위 파티션(일 또는 월 단위)을 거는 구성이 실제 사례로 있다. 별도 created_at 없이 id 하나로 시간 순서와 파티션 키를 겸하는 선택지가 된다. 다만 사람이 읽을 시각 컬럼(created_at timestamptz)도 같이 두는 편이 조회에 안전하다.
  - 파티션 키를 id 자체로 두면 PK(id)와 파티션 키가 같아 PRIMARY KEY 제약이 그대로 된다. 시각 식(uuid_extract_timestamp)으로 파티션하면 전체 테이블 PK 를 못 건다. 로그 테이블은 외래키로 참조될 일이 적으므로 어느 쪽이든 되고, 단순함을 원하면 id 키 파티션이 맞다.
  - 조회 쿼리는 시각 범위를 상수로 uuidv7 하한값으로 바꿔 id BETWEEN 형태로 보내야 파티션이 잘린다. 앱이나 SQL 함수(uuidv7_floor)로 변환을 한 곳에 모아 두고, WHERE 에 uuid_extract_timestamp(id) 를 쓰지 않는다.
  - 보존은 파티션 DROP 또는 DETACH 로 한다. 외래키가 없으면 DROP 때 참조 검사가 없다. 파티션 생성과 삭제 자동화는 pg_partman 의 uuid7 encoder/decoder 옵션을 쓰면 된다.
  - 파티션별 인덱스를 따로 만들 필요 없이 PK 인덱스(id)가 파티션마다 생기고, UUIDv7 은 시간순이라 최근 파티션의 인덱스 끝쪽에만 쓰기가 몰려 랜덤 UUID 보다 유리하다고 볼 수 있다. 이 점은 스레드에서 직접 측정되지 않았고 Olof 의 한 줄 언급 수준이다.
- 스키마 요소: message · message2 · id uuidv7 PRIMARY KEY · payload jsonb · received_at timestamptz DEFAULT now() · PARTITION BY RANGE (id) · PARTITION BY RANGE (uuid_extract_timestamp(id)) · uuidv7_floor(ts timestamptz) · uuid_extract_timestamp(id) · uuidv7() · message_2025_10_22 · partman.create_parent · p_control · p_interval · p_time_encoder := 'partman.uuid7_time_encoder' · p_time_decoder := 'partman.uuid7_time_decoder'
- 주의점: 스레드는 질문과 의견 위주이고 성능 측정값이 없다. 가지치기 동작은 David Rowley 의 설명과 EXPLAIN 출력 일부에 근거한다. uuidv7 타입은 PostgreSQL 18 기준이며 우리 서버 버전이 18 미만이면 uuidv7() 함수가 없어 앱에서 생성해야 한다. 스레드의 message 테이블 예시는 로그 전용이 아니라 로그 컬럼 설계에는 직접 쓸 필드가 없다.

## [C019] pg_partman (PostgreSQL Partition Manager)

- 출처: pgpartman 프로젝트 (development 브랜치), 2026, https://github.com/pgpartman/pg_partman
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 보존 정책은 part_config 한 행(parent_table 기준)에 선언한다. 시간 파티션은 retention 에 interval 문자열을 넣으며, 기본값은 retention_keep_table=true 라 드롭하지 않고 DETACH 만 한다. 실제 삭제는 retention_keep_table=false 로 바꿔야 한다. retention_schema 를 주면 다른 스키마로 옮긴다.
  - run_maintenance() 는 pg_try_advisory_xact_lock(hashtext('pg_partman run_maintenance')) 로 동시 실행을 막는다. premake(기본 4)만큼 미래 파티션을 미리 만들고 같은 호출에서 보존 정책도 실행한다. 여러 번 호출해도 premake 를 채웠으면 새로 만들지 않는다.
  - drop_partition_time 은 파티션 경계 끝이 (기준시각 - retention) 보다 앞서는 파티션만 오래된 순으로 처리한다. 마지막 파티션은 절대 드롭하지 않고 경고한다. 보존 기간이 파티션 크기의 배수가 아니어도 안전하다.
  - 모든 파티션 세트에 DEFAULT 파티션이 자동 생성되고 check_default() 로 감시한다. PK·유니크 제약은 template table 로 각 자식에만 걸리므로, 파티션 키가 없는 컬럼은 전체 유일성이 보장되지 않는다. 서브파티션은 수백 TB 규모가 아니면 성능 이득이 없다고 문서가 말한다.
- 설계에 주는 것:
  - 로그 테이블(예: llm_call_log, rag_event, debate_round_log)은 PARTITION BY RANGE (created_at) 선언형 파티션으로 만들고, 일 단위 파티션에 premake 를 4~7 정도로 둔다. 이 값은 자료의 기본값 4를 따른 제안이다.
  - PK 는 (id, created_at) 처럼 파티션 키를 포함해야 한다. 자료는 키 없는 PK 를 각 자식에만 거는 우회를 쓰지만 전체 유일성은 깨진다. 우리는 UUID/ULID 를 id 로 쓰고 중복은 허용 가능한 로그로 보는 편이 단순하다.
  - 보존 정책은 코드 상수가 아니라 설정 테이블 한 행으로 둔다. 로그 종류별 retention interval 과 keep_table 여부를 분리하면, 디버그성 로그는 30일 후 드롭하고 토론 결론·감사성 로그는 길게 두거나 retention_schema(아카이브 스키마)로 옮기는 식으로 나눌 수 있다.
  - 삭제는 DELETE 가 아니라 파티션 DETACH 후 DROP 으로 한다. 대량 DELETE 의 bloat·vacuum 부담이 없다. 먼저 DETACH 만 하고 확인한 뒤 DROP 하는 2단계(detach_before_drop, keep_table 기본 true)가 안전하다.
  - DEFAULT 파티션을 두어 유지보수가 멈춰도 쓰기가 실패하지 않게 하고, 그곳에 행이 쌓이는지 감시한다. 유지보수는 pg_cron 같은 스케줄러나 BGW 로 주기 실행하고, 두 서버가 겹쳐 돌려도 advisory lock 으로 한 곳만 실행되게 한다.
- 스키마 요소:
  - sql/tables/tables.sql: part_config (PK parent_table; parent_table text NOT NULL, control text NOT NULL, partition_interval text NOT NULL, partition_type text NOT NULL, premake int NOT NULL DEFAULT 4, automatic_maintenance text NOT NULL DEFAULT 'on', template_table text, retention text, retention_schema text, retention_keep_index boolean NOT NULL DEFAULT true, retention_keep_table boolean NOT NULL DEFAULT true, epoch text NOT NULL DEFAULT 'none', infinite_time_partitions boolean NOT NULL DEFAULT false, jobmon boolean NOT NULL DEFAULT true, undo_in_progress boolean NOT NULL DEFAULT false, ignore_default_data boolean NOT NULL DEFAULT true, maintenance_order int, maintenance_last_run timestamptz, detach_before_drop BOOLEAN DEFAULT false, maintenance_role TEXT DEFAULT current_user, async_partitioning_in_progress text, CONSTRAINT positive_premake_check CHECK (premake > 0))
  - sql/tables/tables.sql: CREATE INDEX part_config_type_idx ON part_config (partition_type)
  - sql/tables/tables.sql: part_config_sub (PK sub_parent; sub_control, sub_partition_interval, sub_partition_type, sub_premake, sub_retention, sub_retention_keep_table 등 part_config 와 같은 설정에 sub_ 접두; FK part_config_sub_sub_parent_fkey REFERENCES part_config(parent_table) ON DELETE CASCADE ON UPDATE CASCADE DEFERRABLE INITIALLY DEFERRED)
  - sql/tables/tables.sql: VIEW table_privs, 함수 check_automatic_maintenance_value, check_epoch_type, check_partition_type
  - sql/functions/run_maintenance.sql: run_maintenance(p_parent_table text DEFAULT NULL, p_analyze boolean, p_jobmon boolean DEFAULT true), 대상 정렬 ORDER BY maintenance_order ASC NULLS LAST, parent_table ASC NULLS LAST
  - sql/functions/drop_partition_time.sql: drop_partition_time(p_parent_table, p_retention interval DEFAULT NULL, p_keep_table, p_keep_index, p_retention_schema text DEFAULT NULL, p_reference_timestamp)
  - doc/pg_partman.md: create_parent(p_interval, p_type DEFAULT 'range', p_premake int DEFAULT 4, p_start_partition, p_automatic_maintenance, p_template_table)
- 주의점: pg_partman 은 로그 컬럼을 정의하지 않는 파티션 관리 도구라 로그 테이블 스키마 자체는 자료에 없다. 확장 설치 가능 여부(관리형 PostgreSQL 포함)와 PG 14 이상 요구는 우리 환경에서 확인하지 못했다. 또 이 장은 문서와 소스를 읽은 결과이며 성능 실측은 없다.

## [C020] Hatchet 작업 실행 엔진의 OLAP/코어 스키마 (v1-olap.sql, v1-core.sql)

- 출처: hatchet-dev (Hatchet), 2026, https://github.com/hatchet-dev/hatchet
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 실행 이력 테이블(v1_tasks_olap, v1_dags_olap, v1_runs_olap, v1_task_events_olap, v1_payloads_olap, v1_events_olap)이 모두 시간 컬럼 기준 PARTITION BY RANGE 이고, 파티션은 하루 단위이다. create_v1_range_partition 이 <table>_YYYYMMDD 이름으로 FROM/TO 하루 구간을 ATTACH 한다.
  - 파티션을 만들 때마다 autovacuum_vacuum_scale_factor=0.1, analyze_scale_factor=0.05, vacuum/analyze_threshold=25, cost_delay=10, cost_limit=1000, fillfactor(기본 100)를 파티션에 직접 지정한다. 반면 insert 전용인 v1_stream_message 의 시간 단위 파티션은 기본 autovacuum 값을 유지한다고 주석에 적혀 있다.
  - 보존은 get_v1_partitions_before_date 로 파티션 상한이 기준일 이하인 파티션을 찾아 통째로 처리하는 방식이다. 행 단위 DELETE 가 아니다.
  - 상태가 자주 바뀌는 큐 성격의 임시 테이블(v1_task_events_olap_tmp, v1_task_status_updates_tmp)은 task_id/dag_id 해시 파티션이고 FOR UPDATE SKIP LOCKED 로 배치 소비한다. 큰 페이로드는 payload_reference_id 로 v1_payloads_olap 에 분리하고 location(INLINE/EXTERNAL) 으로 본문 위치를 구분한다.
- 설계에 주는 것:
  - 로그 본문 테이블(LLM 호출, RAG 검색, 토론 이벤트)은 inserted_at 기준 RANGE 파티션으로 두고 기본키를 (inserted_at, id)로 잡는다. Postgres 는 파티션 키가 기본키에 들어가야 한다. 이벤트 테이블이 (task_id, task_inserted_at, id) 를 쓰는 것처럼 자식 로그는 부모의 시간 컬럼을 같이 들고 다닌다.
  - 보존은 파티션 DROP 으로 한다. 파티션 이름에 날짜를 넣어 두고 상한 기준으로 오래된 것을 찾는 함수를 만든다. 단위는 Hatchet 처럼 일 단위가 기본이고, 쓰기량이 많은 SSE 청크 로그만 시간 단위를 검토한다.
  - insert 전용 로그 파티션은 기본 autovacuum 값을 두고, 상태 갱신이 있는 실행 요약 테이블(토론 라운드 진행 상태 등)만 파티션별로 scale_factor 0.1 과 threshold 25, cost_limit 1000 으로 낮춘다. 갱신 테이블은 fillfactor 를 100 미만으로 낮추는 것도 같은 함수 인자로 제공된다.
  - 테이블을 역할별로 나눈다. 실행 한 건의 요약(runs), 실행 안의 단계(tasks), 단계별 상태 변화 이벤트(task_events), 외부 입력 이벤트(events), 큰 본문(payloads)이다. 본문 JSONB 는 payload_reference_id 로 분리하면 요약 조회가 가벼워진다.
  - additional_metadata 같은 임의 속성은 JSONB 에 두고 jsonb_path_ops GIN 인덱스로 포함(@>) 검색만 지원한다. 목록 조회는 (tenant_id, inserted_at DESC, readable_status, workflow_id) 복합 인덱스, 실패 건은 WHERE readable_status='FAILED' 부분 인덱스를 쓴다. 우리 쪽도 tenant 대신 서버·세션 키로 바꿔 같은 모양으로 둘 수 있다.
- 스키마 요소:
  - sql/schema/v1-olap.sql: CREATE TABLE v1_tasks_olap (tenant_id UUID NOT NULL, id BIGINT NOT NULL, inserted_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP, external_id UUID, queue TEXT, action_id TEXT, workflow_id UUID, workflow_run_id UUID, input JSONB NOT NULL, additional_metadata JSONB, readable_status v1_readable_status_olap NOT NULL DEFAULT 'QUEUED', latest_retry_count INT, dag_id BIGINT, dag_inserted_at TIMESTAMPTZ, payload_reference_id UUID, PRIMARY KEY (inserted_at, id)) PARTITION BY RANGE(inserted_at); 인덱스 v1_tasks_olap_workflow_id_idx (tenant_id, workflow_id), v1_tasks_olap_worker_id_idx (tenant_id, latest_worker_id) WHERE latest_worker_id IS NOT NULL
  - sql/schema/v1-olap.sql: v1_runs_olap (tenant_id, id, inserted_at, external_id, readable_status, kind v1_run_kind('TASK','DAG'), workflow_id, additional_metadata JSONB, finished_at TIMESTAMPTZ, PRIMARY KEY (inserted_at, id)) PARTITION BY RANGE(inserted_at); 인덱스 ix_v1_runs_olap_tenant_ins_at_status_wf (tenant_id, inserted_at DESC, readable_status, workflow_id), ix_v1_runs_olap_additional_metadata_gin USING gin (additional_metadata jsonb_path_ops), ix_v1_runs_olap_tenant_failed_finished_at (tenant_id, finished_at) WHERE readable_status = 'FAILED'
  - sql/schema/v1-olap.sql: v1_task_events_olap (tenant_id, id bigint GENERATED ALWAYS AS IDENTITY, inserted_at, external_id, task_id BIGINT, task_inserted_at TIMESTAMPTZ, event_type v1_event_type_olap, event_timestamp, readable_status, retry_count, error_message TEXT, output JSONB, worker_id, additional__event_data TEXT, additional__event_message TEXT, payload_reference_id, PRIMARY KEY (task_id, task_inserted_at, id)) PARTITION BY RANGE (task_inserted_at)
  - sql/schema/v1-olap.sql: v1_task_events_olap_tmp (tenant_id, requeue_after, requeue_retries, id, task_id, task_inserted_at, event_type, readable_status, retry_count, worker_id, PRIMARY KEY (tenant_id, requeue_after, task_id, id)) PARTITION BY HASH(task_id); list_task_events_tmp 는 FOR UPDATE SKIP LOCKED LIMIT 로 배치 조회
  - sql/schema/v1-olap.sql: v1_payloads_olap (tenant_id, external_id UUID, location v1_payload_location_olap('INLINE','EXTERNAL'), external_location_key TEXT, inline_content JSONB, inserted_at, updated_at, PRIMARY KEY (tenant_id, external_id, inserted_at), CHECK (location='INLINE' OR (location='EXTERNAL' AND inline_content IS NULL AND external_location_key IS NOT NULL))) PARTITION BY RANGE(inserted_at); v1_payloads_olap_offloaded_block_index (payload_inserted_at_date DATE, block_external_id_range uuidrange, index_file_key TEXT, EXCLUDE USING GIST)
  - sql/schema/v1-olap.sql: v1_events_olap (tenant_id, id, external_id, seen_at TIMESTAMPTZ, key TEXT, payload JSONB, additional_metadata JSONB, scope TEXT, triggering_webhook_name TEXT, payload_reference_id, PRIMARY KEY (tenant_id, seen_at, id)) PARTITION BY RANGE(seen_at); v1_events_olap_key_idx (tenant_id, key); v1_events_olap_scope_idx WHERE scope IS NOT NULL
  - sql/schema/v1-olap.sql: v1_lookup_table_olap (tenant_id, external_id UUID, task_id, dag_id, inserted_at) PARTITION BY RANGE (inserted_at), 주석에 각 파티션에만 external_id UNIQUE 가 있고 부모에는 없다고 적음; v1_event_lookup_table_olap, v1_event_to_run_olap, v1_dag_to_task_olap, v1_statuses_olap(PARTITION BY RANGE, 상태별 LIST 파티션을 create_v1_partition_with_status 로 생성)
  - sql/schema/v1-olap.sql: 함수 get_v1_partitions_before_date(targetTableName, targetDate), create_v1_partition_with_status, create_v1_hash_partitions(targetTableName, num_partitions)
  - sql/schema/v1-core.sql:52-85 create_v1_range_partition(targetTableName text, targetDate date, fillfactor integer DEFAULT 100): CREATE TABLE ... (LIKE ... INCLUDING INDEXES INCLUDING CONSTRAINTS), ALTER TABLE SET (fillfactor, autovacuum_vacuum_scale_factor='0.1', autovacuum_analyze_scale_factor='0.05', autovacuum_vacuum_threshold='25', autovacuum_analyze_threshold='25', autovacuum_vacuum_cost_delay='10', autovacuum_vacuum_cost_limit='1000'), ATTACH PARTITION FOR VALUES FROM ('YYYYMMDD') TO (다음날)
  - sql/schema/v1-core.sql:~89 create_v1_hourly_range_partition(targetTableName, targetTime timestamptz): <table>_YYYYMMDDHH 이름, v1_stream_message 용, 주석 'Partitions keep default autovacuum settings: v1_stream_message is insert-only apart from retention deletes'
  - sql/schema/v1-core.sql:~570 v1_task (... payload_reference_id UUID, CONSTRAINT v1_task_pkey PRIMARY KEY (id, inserted_at)) PARTITION BY RANGE(inserted_at); v1_lookup_table (PRIMARY KEY (external_id, inserted_at)) PARTITION BY RANGE (inserted_at)
- 주의점: Hatchet 은 멀티테넌트 작업 큐 엔진이라 tenant_id 중심 키와 상태 enum 이 많고, 규모와 쓰기량 수치는 파일에 없어 autovacuum 값이 어떤 측정에서 나왔는지는 확인하지 못했다. cmd/hatchet-migrate/migrate/migrations/ 는 열어 보지 않았고, 파티션 생성·삭제를 호출하는 Go 코드(보존 기간 값)도 읽지 않았다.

## [C021] Windmill 마이그레이션 3종: audit_partitioned, job_logs, otel_traces

- 출처: windmill-labs, 2024-2026, https://github.com/windmill-labs/windmill
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 감사 로그를 일 단위 RANGE 파티션 테이블 audit_partitioned 로 옮겼다. 기존 audit 테이블과 나란히 만들고, 새 쓰기는 새 테이블로 보내고, 읽기는 두 테이블을 UNION ALL 한다. 옛 테이블은 보존 정리로 저절로 비는 방식이라 데이터 이전 없이 전환한다(주석 원문).
  - 기본 키가 PRIMARY KEY (id, timestamp) 이다. 파티션 키(timestamp)가 기본 키에 들어가야 해서다. id 는 기존 시퀀스 audit_id_seq 를 그대로 쓴다. 오늘부터 3일 뒤까지 일 파티션 4개를 DO 블록으로 미리 만든다.
  - 인덱스는 부모 테이블에 한 번 만들면 현재·미래 파티션에 자동 전파된다. 인덱스는 (timestamp DESC), (workspace_id, timestamp DESC), 그리고 로그인류 operation 3종만 거는 부분 인덱스(WHERE operation IN (...)) 세 개다. 가변 내용은 parameters JSONB 하나에 담는다.
  - 실행 로그 job_logs 는 job_id uuid PK 와 logs TEXT 한 컬럼뿐이다. OpenTelemetry 스팬 otel_traces 는 PK (trace_id, span_id) BYTEA, attributes·events·links 는 JSONB, 시간은 BIGINT 나노초이고 인덱스는 (trace_id, start_time) 과 시간 단독 둘이다. 후자에는 파티션이 없고 시간 인덱스로 정리하는 것으로 보인다(주석에 retention 언급).
- 설계에 주는 것:
  - 이벤트성 로그(LLM 호출, RAG 검색, 토론 라운드)는 timestamp 기준 일 단위 RANGE 파티션으로 만든다. 기본 키는 (id, timestamp) 로 둔다. 보존은 오래된 파티션을 DROP 하는 것으로 처리해 DELETE 부하를 피한다.
  - 기존 테이블이 있으면 새 파티션 테이블을 나란히 만들고 쓰기만 먼저 옮긴다. 읽기는 UNION ALL 로 잇는다. 우리는 새로 만드는 단계라 처음부터 파티션으로 시작하면 이 전환 비용이 없다.
  - 파티션을 미리 만들어 두는 작업이 필요하다. Windmill 은 마이그레이션에서 오늘+3일을 만든다. 우리도 매일 앞으로 며칠 치를 만드는 작업(pg_partman 이나 크론)이 필요하다. 이후 생성 방식은 이 자료 범위 밖이라 확인하지 못했다.
  - 인덱스는 부모 테이블에 (timestamp DESC) 와 (서비스 구분 컬럼, timestamp DESC) 만 두고, 자주 찾는 operation 값에만 부분 인덱스를 건다. 가변 속성(모델명, 토큰 수, 페르소나)은 JSONB parameters 컬럼 하나에 둔다.
  - 한 요청 안의 단계는 trace_id 로 묶고 span 단위 행을 둔다. 스트리밍 응답이나 토론 3라운드의 단계를 부모-자식(parent_span_id)으로 표현할 수 있다. 큰 텍스트(전체 출력)는 job_logs 처럼 별도 테이블에 TEXT 로 분리한다.
- 스키마 요소:
  - backend/migrations/20260311100000_audit_partitioning.up.sql: audit_partitioned (workspace_id VARCHAR(50) NOT NULL, id BIGINT NOT NULL DEFAULT nextval('audit_id_seq'), timestamp TIMESTAMPTZ NOT NULL DEFAULT now(), username VARCHAR(255) NOT NULL, operation VARCHAR(50) NOT NULL, action_kind ACTION_KIND NOT NULL, resource VARCHAR(255), parameters JSONB, email VARCHAR(255), span VARCHAR(255), PRIMARY KEY (id, timestamp)) PARTITION BY RANGE (timestamp)
  - 같은 파일: 일 파티션 audit_YYYYMMDD ... PARTITION OF audit_partitioned FOR VALUES FROM (date) TO (date + 1 day)
  - 같은 파일: ix_audit_partitioned_timestamps ON (timestamp DESC); idx_audit_partitioned_workspace ON (workspace_id, timestamp DESC); idx_audit_partitioned_recent_login_activities ON (timestamp, username) WHERE operation IN ('users.login','oauth.login','users.token.refresh')
  - 같은 파일: ENABLE ROW LEVEL SECURITY, 정책 admin_policy, see_own, schedule, schedule_audit, webhook
  - backend/migrations/20240315143613_large_logs_table.up.sql: job_logs (job_id uuid PRIMARY KEY, workspace_id VARCHAR(255), created_at TIMESTAMPTZ DEFAULT now(), logs TEXT)
  - backend/migrations/20260112000000_otel_traces.up.sql: otel_traces (trace_id BYTEA NOT NULL, span_id BYTEA NOT NULL, trace_state TEXT, parent_span_id BYTEA NOT NULL DEFAULT '', flags INTEGER, name TEXT NOT NULL, kind INTEGER NOT NULL, start_time_unix_nano BIGINT NOT NULL, end_time_unix_nano BIGINT NOT NULL, attributes JSONB DEFAULT '[]', dropped_attributes_count INTEGER, events JSONB DEFAULT '[]', dropped_events_count INTEGER, links JSONB DEFAULT '[]', dropped_links_count INTEGER, status JSONB, PRIMARY KEY (trace_id, span_id))
  - 같은 파일: otel_traces_trace_time_idx ON (trace_id, start_time_unix_nano); otel_traces_time_idx ON (start_time_unix_nano); 주석 'trace_id = job_id.as_bytes()'
- 주의점: 세 파일 모두 마이그레이션 SQL 뿐이라 쓰기량, 파티션 자동 생성·삭제 코드, 성능 수치는 확인하지 못했다. Windmill 은 Rust 앱에 행 단위 보안(RLS)을 쓰는 감사 용도라 우리 LLM 호출 로그와 용도가 다르다. otel_traces 에 파티션이 없는 점은 시간 인덱스 정리를 쓴다는 주석에 근거한 추정이다.

## [C022] supa_audit (supa_audit--0.3.1.sql)

- 출처: Supabase, 2022, https://github.com/supabase/supa_audit
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - audit.record_version 한 테이블이 모든 감사 대상 테이블의 INSERT/UPDATE/DELETE/TRUNCATE 를 받는다. 기본 키는 bigserial id, 시각은 ts timestamptz not null default now(), 변경 내용은 record·old_record JSONB 이다.
  - op 는 enum audit.operation('INSERT','UPDATE','DELETE','TRUNCATE') 이다. 주석에 text 보다 디스크·메모리를 덜 쓰려는 목적이라고 적혀 있다.
  - 인덱스는 용도별로 나눴다. ts 는 BRIN, record_id 와 old_record_id 는 'where ... is not null' 부분 B-tree, table_oid 는 일반 B-tree 이다.
  - check 제약으로 op 별 필수 컬럼을 강제한다. INSERT/UPDATE 면 record_id·record 필수, UPDATE/DELETE 면 old_record_id·old_record 필수이다. 쓰기는 row 단위 AFTER 트리거(audit_i_u_d)와 TRUNCATE 문장 트리거(audit_t)이다.
- 설계에 주는 것:
  - 시간 정렬로 쌓이는 append-only 로그의 ts 인덱스는 B-tree 대신 BRIN 으로 두면 인덱스 크기와 쓰기 비용이 작다. 단 삽입 순서와 시간 순서가 거의 같을 때만 효과가 있다.
  - 특정 값(예: trace_id, request_id)처럼 일부 행에만 채워지는 컬럼은 'where col is not null' 부분 인덱스로 만들어 인덱스를 줄일 수 있다.
  - op·status·level 같은 값 종류가 고정된 컬럼은 text 대신 enum(또는 check 제약 text)으로 두는 선택지가 있다. 단 enum 값 추가는 마이그레이션이 필요하다.
  - 이벤트 종류마다 필수 컬럼이 달라지면 check 제약으로 '이 종류면 이 컬럼 필수' 를 DB 에서 강제할 수 있다. LLM 호출·RAG·토론 라운드 이벤트 테이블에 응용할 수 있다.
  - 스냅샷 본문은 JSONB 로 한 컬럼에 넣고, 조회 키(table_oid, record_id 등)는 별도 컬럼과 인덱스로 뺀다. 이 구조는 자유 형식 payload 와 검색 키를 분리하는 예가 된다.
- 스키마 요소:
  - supa_audit--0.3.1.sql: create schema audit
  - supa_audit--0.3.1.sql: create type audit.operation as enum ('INSERT','UPDATE','DELETE','TRUNCATE')
  - supa_audit--0.3.1.sql: audit.record_version.id bigserial primary key
  - supa_audit--0.3.1.sql: audit.record_version.record_id uuid
  - supa_audit--0.3.1.sql: audit.record_version.old_record_id uuid
  - supa_audit--0.3.1.sql: audit.record_version.op audit.operation not null
  - supa_audit--0.3.1.sql: audit.record_version.ts timestamptz not null default (now())
  - supa_audit--0.3.1.sql: audit.record_version.table_oid oid not null
  - supa_audit--0.3.1.sql: audit.record_version.table_schema name not null
  - supa_audit--0.3.1.sql: audit.record_version.table_name name not null
  - supa_audit--0.3.1.sql: audit.record_version.record jsonb
  - supa_audit--0.3.1.sql: audit.record_version.old_record jsonb
  - supa_audit--0.3.1.sql: audit.record_version.auth_uid uuid default (auth.uid()) (supabase 환경에서만 alter table 로 추가)
  - supa_audit--0.3.1.sql: audit.record_version.auth_role text default (auth.role()) (supabase 환경에서만 추가)
  - supa_audit--0.3.1.sql: index record_version_record_id on audit.record_version(record_id) where record_id is not null
  - supa_audit--0.3.1.sql: index record_version_old_record_id on audit.record_version(old_record_id) where old_record_id is not null
  - supa_audit--0.3.1.sql: index record_version_ts on audit.record_version using brin(ts)
  - supa_audit--0.3.1.sql: index record_version_table_oid on audit.record_version(table_oid)
  - supa_audit--0.3.1.sql: triggers audit_i_u_d (after insert or update or delete, for each row), audit_t (after truncate, for each statement)
  - supa_audit--0.3.1.sql: pg_extension_config_dump('audit.record_version','') 로 덤프 포함
- 주의점: 이 스키마는 DB 행 변경 감사용이라 LLM 호출·SSE·토론 라운드 같은 애플리케이션 이벤트에는 그대로 맞지 않는다. 파티션, 보존, 외래 키가 없고 성능 수치도 없어서 BRIN 효과와 테이블 증가 대응은 별도 근거가 필요하다. 저장소는 보관 상태이며 head 300줄만 출력해 트리거 함수까지 읽었고, 뒤쪽 내용은 확인하지 못했다.

## [C023] audit-trigger (audit.sql)

- 출처: 2ndQuadrant (PostgreSQL wiki Audit_trigger_91plus 에 실린 코드), 연도 미확인, https://github.com/2ndQuadrant/audit-trigger
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - audit.logged_actions 한 테이블에 모든 감사 이벤트를 넣는다. 공통 속성은 정규 컬럼이고 행 내용만 반정형(row_data hstore, changed_fields hstore)이다.
  - 시각을 세 개 둔다. action_tstamp_tx(트랜잭션 시작, current_timestamp), action_tstamp_stm(문장 시작, statement_timestamp()), action_tstamp_clk(실제 시계, clock_timestamp())이다. 모두 TIMESTAMPTZ NOT NULL이다. transaction_id(txid_current())는 wrap 될 수 있어 action_tstamp_tx 와 짝으로만 유일하다고 주석에 적혀 있다.
  - 인덱스는 3개뿐이다: relid, action_tstamp_stm, action. 파일 주석이 인덱스와 컬럼 추가는 쓰기를 느리게 하고 공간을 먹는다며 꼭 필요한 것만 두라고 하고, hstore GIST 인덱스는 특히 비싸다고 적었다. 분석은 일부를 임시 테이블로 복사해 거기서 인덱스를 만들라고 권한다.
  - 쓰기 방식은 AFTER 트리거에서 같은 트랜잭션 안의 INSERT 이고, SECURITY DEFINER 로 실행한다. UPDATE 는 이전 행 전체(row_data)와 바뀐 필드의 새 값(changed_fields)만 저장하고, 무시할 컬럼만 바뀌면 기록을 건너뛴다. 파티션과 보존 정책은 파일에 없다.
- 설계에 주는 것:
  - 한 테이블에 공통 정규 컬럼(누가, 언제, 무엇을, 종류)을 두고 이벤트별로 달라지는 내용만 jsonb 한 컬럼에 넣는 구조를 기준 사례로 쓸 수 있다. hstore 는 jsonb 로 바꿔 읽으면 된다(이 변환은 조사자의 추정이다).
  - 시각은 최소 둘로 나눈다. 요청 시작 시각(트랜잭션/문장 시작에 해당)과 실제 기록 시각(clock_timestamp 에 해당)이다. SSE 스트리밍과 3라운드 토론처럼 길게 이어지는 작업은 이 구분이 있어야 순서와 소요 시간을 재구성할 수 있다.
  - 한 요청이나 토론을 묶는 식별자 컬럼(audit-trigger 의 transaction_id 에 해당)을 정규 컬럼으로 둔다. 다만 이 자료도 transaction_id 는 wrap 되므로 시각과 짝으로만 유일하다고 밝힌다. 우리는 wrap 없는 UUID 형태의 요청/토론 ID 를 쓰는 편이 안전하다(추정).
  - 인덱스는 처음에 3개 안팎(대상 종류, 시각, 행동 종류)으로 제한하고, 반정형 컬럼의 GIN/GIST 인덱스는 처음부터 두지 않는다. 분석이 필요하면 복사본이나 별도 요약 테이블에서 한다.
  - UPDATE 는 변경분만 저장하는 방식으로 용량을 줄이고, 의미 없는 변경은 기록하지 않는 필터(ignored_cols)를 둔다. 파티션과 보존은 이 자료가 다루지 않으므로 다른 자료에서 따로 가져와야 한다.
- 스키마 요소:
  - audit.sql: CREATE SCHEMA audit
  - audit.sql: audit.logged_actions
  - event_id bigserial primary key
  - schema_name text not null
  - table_name text not null
  - relid oid not null
  - session_user_name text
  - action_tstamp_tx TIMESTAMP WITH TIME ZONE NOT NULL
  - action_tstamp_stm TIMESTAMP WITH TIME ZONE NOT NULL
  - action_tstamp_clk TIMESTAMP WITH TIME ZONE NOT NULL
  - transaction_id bigint
  - application_name text
  - client_addr inet
  - client_port integer
  - client_query text
  - action TEXT NOT NULL CHECK (action IN ('I','D','U','T'))
  - row_data hstore
  - changed_fields hstore
  - statement_only boolean not null
  - CREATE INDEX logged_actions_relid_idx ON audit.logged_actions(relid)
  - CREATE INDEX logged_actions_action_tstamp_tx_stm_idx ON audit.logged_actions(action_tstamp_stm)
  - CREATE INDEX logged_actions_action_idx ON audit.logged_actions(action)
  - audit.if_modified_func()
  - audit.audit_table(regclass, boolean, boolean, text[])
  - VIEW audit.tableslist
- 주의점: 이 스키마는 DB 행 변경 감사용이라 LLM 호출, RAG 검색, 토론 라운드 같은 애플리케이션 이벤트에는 컬럼 의미(relid, schema_name, table_name, action I/D/U/T)가 그대로 맞지 않는다. 파티션, 보존, 성능 수치가 없고 작성 연도도 파일에서 확인하지 못했다.

## [C024] pgMemento (PostgreSQL 변경 감사 스키마)

- 출처: Felix Kunde (pgMemento 프로젝트), 2020 (SCHEMA.sql 이력 기준 0.7.x), https://github.com/pgMemento/pgMemento
- 열람 수준: partial
- 근거 수준: spec
- 핵심 내용:
  - 로그를 세 단계 테이블로 나눈다. transaction_log(트랜잭션 1건, 세션 메타), table_event_log(트랜잭션 안의 테이블 단위 이벤트), row_log(행 단위 변경)이다. 상위가 하위를 FK 로 묶고 행 로그는 event_key 로 이벤트에 붙는다.
  - row_log 는 old_data·new_data 를 JSONB 로 저장하고 각각에 GIN 인덱스를 둔다. 변경된 값만 담는 설계라 이 파일들만으로는 확인하지 못했고 저장 방식은 SETUP.sql 의 트리거 함수에 있다.
  - 스키마 변경 이력은 audit_schema_log·audit_table_log·audit_column_log 에 txid_range(트랜잭션 범위 타입, GIST 인덱스)로 유효 기간을 기록한다.
  - 파티션은 없다. 보존·삭제 정책도 이 파일들에는 없고 FK 에 ON DELETE CASCADE 만 걸려 있다.
- 설계에 주는 것:
  - 우리 로그도 요청 1건(transaction_log 형)과 단계 이벤트(table_event_log 형)와 세부 기록(row_log 형)의 3층으로 쪼갤 수 있다. 예를 들어 요청(request), 토론 라운드, 페르소나 발언의 순서이다. 부모 id FK 에 BTREE 인덱스를 둔다.
  - 가변 필드(LLM 요청 파라미터, 검색 결과 메타)는 JSONB 컬럼 하나로 두고 GIN 인덱스를 건다. pgMemento 가 session_info·old_data·new_data 에 쓴 방식이다. 단 GIN 은 쓰기 비용이 크므로 쓰기량이 많은 테이블에는 필요한 키만 골라 건다.
  - 이벤트 간 연결에는 사람이 읽는 고유 키(event_key TEXT, UNIQUE 인덱스)를 두는 방식이 있다. 우리는 UUID 또는 trace_id 컬럼으로 게이트웨이와 에이전트 로그를 잇는 데 쓸 수 있다.
  - txid_time + txid 유니크 인덱스처럼 시간과 식별자를 묶은 인덱스를 시간순 조회용으로 둔다. 우리는 created_at timestamptz 와 id 의 복합 인덱스에 해당한다.
  - pgMemento 는 파티션과 보존이 없어서 이 부분은 참고할 수 없다. SSE 스트리밍 청크처럼 양이 큰 로그는 별도 근거로 월별 파티션과 보존 기간을 정해야 한다.
- 스키마 요소:
  - src/SCHEMA.sql: pgmemento.transaction_log(id SERIAL PK, txid BIGINT NOT NULL, txid_time TIMESTAMPTZ NOT NULL, process_id INTEGER, user_name TEXT, client_name TEXT, client_port INTEGER, application_name TEXT, session_info JSONB)
  - src/SCHEMA.sql: pgmemento.table_event_log(id SERIAL PK, transaction_id INTEGER NOT NULL, stmt_time TIMESTAMPTZ NOT NULL, op_id SMALLINT NOT NULL, table_operation TEXT, table_name TEXT NOT NULL, schema_name TEXT NOT NULL, event_key TEXT NOT NULL)
  - src/SCHEMA.sql: pgmemento.row_log(id BIGSERIAL PK, audit_id BIGINT NOT NULL, event_key TEXT NOT NULL, old_data JSONB, new_data JSONB)
  - src/SCHEMA.sql: FK table_event_log_txid_fk (transaction_id) REFERENCES transaction_log(id) MATCH FULL ON DELETE CASCADE ON UPDATE CASCADE
  - src/SCHEMA.sql: audit_schema_log, audit_table_log, audit_column_log (txid_range 컬럼, audit_column_log_fk (audit_table_id) 에서 audit_table_log(id) 참조)
  - src/SCHEMA.sql: UNIQUE INDEX transaction_log_unique_idx BTREE(txid_time, txid); transaction_log_session_idx GIN(session_info)
  - src/SCHEMA.sql: table_event_log_fk_idx BTREE(transaction_id); UNIQUE table_event_log_event_idx BTREE(event_key)
  - src/SCHEMA.sql: row_log_audit_idx BTREE(audit_id); UNIQUE row_log_event_audit_idx BTREE(event_key, audit_id); row_log_old_data_idx GIN(old_data); row_log_new_data_idx GIN(new_data)
  - src/SCHEMA.sql: table_log_range_idx GIST(txid_range); column_log_range_idx GIST(txid_range); sequences audit_id_seq, schema_log_id_seq, table_log_id_seq
  - src/SETUP.sql: 뷰 audit_tables, audit_tables_dependency (테이블이 아니라 뷰)
- 주의점: 테이블 DDL 은 지정된 세 파일이 아니라 src/SCHEMA.sql 에 있어 그 파일을 읽었고, SETUP.sql·LOG_UTIL.sql·DDL_LOG.sql 은 테이블 정의 부분만 훑어 트리거 함수 본문은 읽지 못했다. DB 변경 감사용이라 애플리케이션 이벤트 로그(LLM 호출, SSE)에 그대로 옮기기 어렵고 성능 수치도 없다.
