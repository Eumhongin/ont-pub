# 비동기 서버의 로그 쓰기 경로: 조사 기록

논문 6건 · 글 16건 · 코드 저장소 5건 (총 27건)

## [P036] Aether: A Scalable Approach to Logging

- 출처: Ryan Johnson, Ippokratis Pandis, Radu Stoica, Manos Athanassoulis, Anastasia Ailamaki (CMU, EPFL), 2010, https://www.vldb.org/pvldb/vol3/R61.pdf
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - DB 엔진 로그 병목은 4가지다. 작은 I/O 다량, 커밋 flush 동안 락 보유, flush마다 일어나는 컨텍스트 스위칭, 로그 버퍼 경합이다. TPC-B 64코어에서 락 경합만으로 CPU 75%가 놀았다.
  - Flush Pipelining은 에이전트가 트랜잭션을 큐에 맡기고 다른 일을 하게 하고, 데몬 스레드 하나가 'X건, L바이트, T시간 중 먼저 오는 쪽' 정책으로 묶어 flush한 뒤 완료를 알린다. 비동기 커밋과 같은 처리량이면서 내구성을 잃지 않는다. TATP에서 기준 대비 68% 향상, 로그 버퍼 개선은 7% 추가였다.
  - Early Lock Release는 커밋 레코드를 쓴 직후 flush를 기다리지 않고 락을 놓는다. 단 클라이언트 응답은 durable 이후에만 한다. 편중 접근에서 최대 35배, 플래시(100us)에서도 2배, 논문 요약은 15~164% 향상을 보고한다.
  - 로그 버퍼 삽입은 consolidation array(경합 시 요청을 묶어 대표 스레드 하나만 공간 확보)와 decoupled fill(LSN 확보 후 락을 풀고 복사는 병렬, 해제는 LSN 순서)을 합쳤다. 120B 레코드에서 단일 뮤텍스 기준 약 140MB/s가 한계였고 합친 방식은 1.8GB/s 이상이었다. 평균 레코드 크기는 약 120B(40B와 264B 두 봉우리)이고 10회x30초 평균, 편차 2% 이내다.
- 설계에 주는 것:
  - 로그 행을 한 건씩 INSERT+COMMIT하지 않는다. 요청 경로는 메모리 큐에 넣고 반환하며, 백그라운드 writer 하나가 'N건 또는 L바이트 또는 T ms 중 먼저'로 묶어 multi-row INSERT/COPY 한 번에 커밋한다. 이는 group commit과 flush pipelining에 해당하며, 커밋 수가 줄어 WAL fsync와 컨텍스트 스위칭이 준다.
  - SSE 스트리밍 응답, 토론 라운드, LLM 호출 같은 요청 경로가 로그 flush를 기다리지 않게 한다. 감사성 로그(과금, 결론)와 진단 로그(토큰 청크, 중간 단계)를 테이블이나 쓰기 경로로 나눈다. 진단 로그는 synchronous_commit=off 또는 유실 허용 배치로 쓰고, 유실하면 안 되는 행만 동기 커밋한다. 논문은 비동기 커밋이 유실 위험이라고 지적하므로 이 구분이 필요하다.
  - 서버(게이트웨이, 에이전트)마다 프로세스 안에 큐와 단일 writer를 두어 DB 쪽 로그 삽입 경합을 writer 하나로 모은다. 논문의 consolidation array는 경합 시 요청을 합쳐 대표만 공유 자원에 접근하게 한다는 발상이고, 우리 환경에서는 프로세스 내 배치 큐가 대응한다. 여러 서버가 같은 테이블에 쓰므로 서버별 writer 수는 소수로 유지한다.
  - append-only 로그 테이블은 UPDATE와 락 경합이 없게 설계한다. 행마다 단조 증가하는 순서 키(bigserial 또는 시간 정렬 id)를 두고, 같은 요청의 행을 trace_id와 seq로 묶는다. 논문의 LSN처럼 순서 키가 곧 복구와 재생 기준이 되고, 구멍 없이 순서대로 보이게 해야 재구성이 쉽다.
  - 레코드 크기 분포가 한 봉우리에 모여야 삽입 성능이 안정적이다(큰 레코드 0.01%가 파이프라인을 막을 수 있음). 프롬프트 전문이나 RAG 청크 같은 큰 페이로드는 본 로그 행에서 분리해 별도 테이블이나 TOAST 후보 컬럼으로 두고, 본 행에는 해시나 참조 id와 작은 메타만 둔다. 하나의 큰 행이 뒤 행의 flush를 늦추는 일을 줄이기 위함이다.
- 스키마 요소: LSN (log sequence number) · commit log record · log record header + payload · log buffer · release_lsn / next_release_lsn · slot state (FREE, OPEN, PENDING, READY, COPYING, DONE)
- 주의점: 1코어 64컨텍스트 Sun Niagara II와 단일 노드 Shore-MT(메모리 상주 DB)의 WAL 내부 구조를 다룬 논문이라, 락-프리 알고리즘 자체는 PostgreSQL 위의 애플리케이션 로그 테이블에 적용되지 않는다. 테이블 스키마나 컬럼 정의는 나오지 않으며, 옮길 수 있는 것은 배치 flush 정책, 내구성 등급 구분, 순서 키, 레코드 크기 분포라는 원칙 수준이다.

## [P037] Rethink the Sync

- 출처: Edmund B. Nightingale, Kaushik Veeraraghavan, Peter M. Chen, Jason Flinn (University of Michigan), 2006, https://www.usenix.org/legacy/event/osdi06/tech/nightingale.html
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - external synchrony: 동기 I/O 와 외부에서 구분되지 않는 출력만 보장하면 된다. 호출 프로세스에는 commit dependency 를 붙여 즉시 반환하고, 화면·네트워크로 나가는 출력만 해당 트랜잭션이 커밋될 때까지 OS 가 버퍼링한다.
  - 실측: xsyncfs 는 비동기 ext3 대비 7% 이내(Postmark 등), Apache 빌드는 3% 이내. 동기 ext3 대비 최대 두 자릿수 배(약 100배) 빠르고, write barrier 를 쓴 ext3 보다는 100배 이상 빠르다. MySQL TPC-C 변형은 비동기 ext3 위보다 최대 3배 빠르다.
  - output-triggered commit: 외부 출력이 생기면 그때 커밋을 촉발하고, 출력이 없으면 처리량을 위해 배치한다. 출력이 없어도 5초마다 커밋한다. 이 5초는 비동기 ext3 기본값과 같다.
  - 한계(2.5절): 응답 후 물리 쓰기가 실패하면 앱이 알 방법이 없다. 두 파일시스템에 걸친 변경은 한 트랜잭션으로 묶기 어렵다. 출력이 없을 때 커밋이 무기한 미뤄지면 크래시 때 유실이 커진다.
- 설계에 주는 것:
  - 유실 허용 기준 두 단계로 나눈다. 사용자가 이미 본 응답과 연결되는 감사성 로그(요청 수신, 최종 응답 요약, 과금성 LLM 호출)는 응답이 나가기 전에 커밋하거나 늦어도 응답 직후 한 트랜잭션에 묶는다. 디버그·스트림 청크 로그는 유실을 허용하고 배치로 쓴다.
  - 쓰기 방식: 요청 처리 중에는 메모리 큐에 쌓고, SSE 종료 시점(출력 완료) 또는 N초마다 한꺼번에 INSERT(멀티 row 또는 COPY)한다. 논문의 '출력 트리거 + 5초 상한' 패턴이다. 상한 시간은 설정값으로 둔다.
  - 동기식 durability 비용이 지배적이다(write barrier 적용 시 100배 이상 느림). 일반 로그 테이블 연결은 synchronous_commit=off 로 쓰고, 감사성 로그만 on 으로 두는 분리를 검토한다. 이 매핑은 논문에 없고 내 추정이다.
  - 한 요청의 로그를 여러 테이블에 나눠 쓰면 원자성이 깨진다는 논문의 다중 파일시스템 한계가 대응된다. 같은 요청의 요약 행과 상세 행은 한 DB 트랜잭션으로 같이 커밋하도록 같은 DB·같은 커넥션으로 둔다.
  - 쓰기 실패를 앱이 나중에야 안다는 한계가 있다. 비동기 로그 적재 실패를 센 카운터(dropped_count)나 실패 로그를 별도로 남기고, 요청 행에 request_id 를 두어 누락 구간을 사후에 찾을 수 있게 한다.
- 주의점: 파일시스템 커널 수준 논문이라 로그 테이블 스키마나 필드는 없고, 설계 시사점은 유추다. PDF 텍스트 추출이 깨져 있어 일부 수치(두 자릿수 배 등)는 원문 문장 기준이며 그림의 정확한 초 단위 값은 읽지 못했다.

## [P038] NanoLog: A Nanosecond Scale Logging System

- 출처: Stephen Yang, Seo Jin Park, John Ousterhout (Stanford University), 2018, https://www.usenix.org/conference/atc18/presentation/yang-stephen
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 요청 경로의 log 호출은 로그 id, 시각, 동적 값만 스레드별 버퍼에 쓴다. 포맷팅과 시간순 정렬과 디스크 I/O는 백그라운드 스레드와 사후 처리로 미룬다. 호출 지연은 마이크로벤치 8ns, 실제 앱 18ns이고, 다른 로깅 시스템보다 18~500배 낮다. 처리량은 단순 메시지에서 최대 8천만 건/초다.
  - 고정 문자열(파일명, 줄번호, 심각도, 포맷 문자열, 인자 타입)은 사전(dictionary)에 한 번만 저장하고, 각 로그 행에는 사전 id와 가변 값만 둔다. 정적 메시지는 로그당 3~4바이트로 줄고, 보통 50~100바이트인 일반 로그보다 한 자릿수 이상 작다.
  - 한 버퍼 단위(buffer extent)의 머리에 thread id와 크기를 한 번만 적고, 각 메시지는 이를 상속한다. 시각은 직전 메시지와의 차이로 적고, 정수는 필요한 최소 바이트로 줄인다. gzip 같은 무거운 압축은 계산 시간이 커서 오히려 느렸다. 로그 파일은 7.6GB에서 747MB로 줄었고, 이 파일을 직접 읽는 집계는 4.4초로 35초 이상 걸리던 awk, Python, C++ 대비 약 8배 빨랐다.
  - 한계: 로그 저장소가 원격 DB이면 처리량이 저장소 속도에 묶인다. 논문은 대부분의 구조화 저장소(DB 포함)가 NanoLog 성능을 크게 떨어뜨릴 만큼 느리다고 밝힌다. 로그는 정적 printf 형식에서만 이득이 있고, 시간순 정렬은 하지 않아 사후에 정렬한다. RAMCloud에 적용했을 때 쓰기 지연은 3~4% 증가, 쓰기 처리량은 2% 감소였고, 다른 로깅 시스템은 지연 1.6~3배, 쓰기 처리량 절반 이하였다.
- 설계에 주는 것:
  - 요청 경로에서는 INSERT 한 번에 필요한 최소 컬럼(시각, 이벤트 종류 id, 요청/세션 id, 값)만 만든다. 문장 조립과 요약 같은 가공은 메모리 큐와 백그라운드 워커로 미룬다. 논문 근거로 보면 DB 쓰기는 NanoLog가 피하려던 느린 저장소에 해당하므로, 요청 경로에서 동기 INSERT 대신 비동기 배치 INSERT나 COPY로 쓰는 편이 안전하다. 이것은 논문 수치에서 직접 나온 값이 아니라 한계 절의 서술에서 이끌어낸 설계 판단이다.
  - 고정 정보는 별도 사전 테이블(예: log_event_type: event_id, 레벨, 이름, 메시지 템플릿, 필드 타입)로 분리한다. 로그 본 테이블에는 event_id(smallint나 int)와 가변 값만 둔다. 같은 메시지 템플릿 문자열이 수백만 행에 반복 저장되는 것을 막는다.
  - 스레드별 버퍼 머리에 thread id를 한 번만 두는 방식을 테이블에 옮기면, 요청·세션·토론 단위로 상위 행(예: debate_run, round)을 두고 하위 로그 행은 그 id만 참조하게 된다. 하위 행의 반복 컬럼이 줄어든다.
  - 시각은 이전 행과의 차이(delta)로 줄이는 방법이 논문에 있지만, SQL 테이블에서는 조회가 불편하므로 그대로 쓰기는 어렵다. 대신 timestamptz 하나와 요청 시작 대비 경과 ms(int)처럼 작은 타입을 고르고, 시간 범위 파티션과 BRIN 인덱스로 저장량과 인덱스 크기를 줄인다. 이 부분은 논문 내용을 우리 상황에 맞춰 바꾼 제안이다.
  - 무거운 압축은 쓰기 경로에서 손해라는 결과에 따라, 쓰기 시점에는 압축하지 않고 파티션이 식은 뒤 일괄로 압축하거나 보존 기간이 지나면 폐기한다. 자주 쓰는 집계(토큰 사용량, 라운드별 지연)는 원문 텍스트 파싱 대신 숫자 컬럼에서 바로 계산하도록 값을 컬럼으로 분리해 둔다. 논문은 압축 로그를 직접 읽는 집계가 약 8배 빨랐음을 보였다.
- 스키마 요소: Header (TSC와 wall time 대응, conversion factor) · Dictionary (lineNumber:32, filename, formatString) · Buffer Extent (thread id, 크기) · Log Message (log identifier, 직전 메시지와의 time difference, nibble, 인자) · record() · compact() · NANO_LOG()
- 주의점: C++ 인프로세스 저널 로거 논문이라 로그 행 수준의 구조(사전, 상속, delta)를 SQL 테이블 설계로 옮길 때는 해석이 필요하고, 나노초 단위 수치는 DB 쓰기에 적용되지 않는다. 논문은 스키마나 DB 테이블을 다루지 않고, 구조화 저장소가 너무 느리다고만 언급한다. 본문은 r.jina.ai 텍스트 변환본으로 읽었고 도표 이미지는 보지 못했으며, 그림 4 설명은 캡션과 본문으로 확인했다.

## [P039] Log2: A Cost-Aware Logging Mechanism for Performance Diagnosis

- 출처: Rui Ding, Hucheng Zhou, Jian-Guang Lou, Hongyu Zhang, Qingwei Lin (Microsoft Research), Qiang Fu, Dongmei Zhang, Tao Xie (UIUC), 2015, https://www.usenix.org/conference/atc15/technical-session/presentation/ding
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 예산을 '시간 구간당 최대 로그 용량(logging bandwidth)'으로 정의하고, 두 단계 필터로 남길 로그를 고른다. 1단계 local filter는 스레드별로 utility score가 임계값 이하인 로그를 버리고, 2단계 global filter는 30초마다 버퍼를 점수순으로 정렬해 예산 용량만큼만 디스크에 일괄 기록한다.
  - utility score는 MCR(감시 코드 구간)별 실행시간의 평균 µ와 표준편차 σ를 O(1)로 갱신(지수평활 α=0.01)해 구한다. 식은 (t-µ-τ)/σ, t, t-µ-τ 세 가지이고 τ 기본값은 25ms다. 임계값은 Secant 방식으로 30초마다 조정되며 5회 반복 만에 수렴했다.
  - BlogEngine 실험(사용자 101명, 2시간, MCR 약 1000개)에서 구간당 평균 기록량이 3,800건에서 104건으로 97% 넘게 줄었고 예산 120건/구간을 넘지 않았다. 샘플링률 3%에 해당하는 예산에서 Log2는 주입한 문제를 거의 100% 잡았고, 카운터·시간 샘플링은 각각 2%, 6%만 잡았다. CPU는 63.4±3.0% 대 70.6±4.1%(기준선)로 오히려 낮았다.
  - Microsoft ServiceX 실제 로그(12개 데이터셋, 1시간씩, 원본 500MB)에서 예산 100건/구간(샘플링률 0.77%)일 때 상위 0.3% 느린 구간의 98%를 잡았고 기록량은 4.5MB였다. 설문(84명)에서 80%가 로깅 부하를 문제로 꼽았고 상위 우려는 저장공간 60%, I/O 58%, CPU 56%였다. 별도로 보고된 경험으로, 로깅 CPU 상한을 3~5%로 본다는 의견과 I/O 예산을 200KB/s로 두라는 의견이 있다.
- 설계에 주는 것:
  - PostgreSQL 쓰기량에 예산을 둔다. 예: 서비스·로그 종류별로 초당 또는 30초당 최대 행 수/바이트를 정하고, 넘으면 점수가 낮은 이벤트부터 버린다. 부하가 높을 때 버릴 대상을 정하는 기준이 된다.
  - 중요도를 한 컬럼으로 저장할 수 있다. 예: 지연 시간이 평소(평균+표준편차)에서 벗어난 정도를 `utility_score real`로 저장하거나 `is_anomaly boolean`으로 남기고, 정상 범위 호출은 행으로 쓰지 않고 카운터·집계(호출 수, 평균, 표준편차)만 별도 요약 테이블에 갱신한다. LLM 호출, RAG 검색, 토론 라운드별 지연이 이 대상이다.
  - 쓰기는 30초 안팎 버퍼에 모았다가 배치(COPY 또는 multi-row INSERT)로 한 번에 넣는다. 요청 스레드와 플러시 스레드는 이중 버퍼(swap buffer)로 분리해 락 경합을 없애고, 버퍼에는 메모리 상한(논문은 50MB)을 두어 넘으면 신규 로그를 버린다. FastAPI에서는 SSE 응답 경로를 막지 않도록 비동기 큐와 배치 플러시로 옮긴다.
  - 성능 로그 한 건의 최소 필드는 시각, 실행시간, 코드 구간 ID, 스레드 ID다. 테이블은 `perf_log(ts, region_id, duration_ms, thread_id)` 수준으로 좁게 만들고 `ts` 기준 시간 파티션을 둔다. 구간 통계(평균, 표준편차, 갱신 횟수)는 구간 ID별 한 행짜리 요약 테이블로 분리한다. 오류·감사 로그는 성격이 달라 버리지 않는 별도 테이블에 둔다. 논문도 실패 진단 로그는 다루지 않았다.
  - 무작위 샘플링은 드문 이상 이벤트를 놓친다(0.77~3% 샘플링에서 2~6%만 포착). 그러므로 부하 시 대응은 고정 비율 샘플링이 아니라 이상 점수 기반 선택으로 하고, 임계값은 직전 구간의 기록량과 예산의 차이로 조정한다. 한산한 시간에 임계값이 바닥까지 내려가 폭주하는 것을 막는 하한도 둔다.
- 스키마 요소: Monitored Code Region (MCR) · Log2.Begin / Log2.End · utility score · local filter · global filter · swap buffer · flush interval (30s) · adjust interval (30s) · logging budget (logs/interval) · tolerance factor τ (25ms) · weighting factor α (0.01) · MoS log: log time, execution time of the MCR, code region ID, thread ID
- 주의점: 이 논문은 시작·끝 시각으로 이루어진 성능(지연) 로그만 다루며 실패·감사·토론 내용 같은 의미 있는 로그나 SQL 스키마는 나오지 않는다. 또 이상 판단이 실행시간 분포에 의존하고, 버려진 로그는 복구할 수 없으며, 예산 단위는 DB 행이 아닌 디스크 바이트(C#, 단일 서비스)라서 PostgreSQL 설계에는 개념만 옮길 수 있다.

## [P040] The Benefit of Hindsight: Tracing Edge-Cases in Distributed Systems

- 출처: Lei Zhang, Zhiqiang Xie, Vaastav Anand, Ymir Vigfusson, Jonathan Mace (Emory, Princeton, MPI-SWS), 2023, https://www.usenix.org/conference/nsdi23/presentation/zhang-lei
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - head sampling(입구에서 일부만 추적)은 문제 요청을 거의 못 잡고, tail sampling(전부 추적 후 선별 저장)은 앱 부하와 적재 비용이 크다. 93서비스 Alibaba 토폴로지에서 edge-case 1%를 심은 실험으로 비교했다.
  - head 1% 는 edge-case 의 약 1%만 잡았다(최대 1.64건/초). tail 은 14% 낮은 최대 처리량에서 2,000 r/s 에 71%, 3,000 r/s 에 28% 만 온전한 trace 를 잡았다. 최대 부하에서는 캡처된 trace 의 98.8%가 불완전했다. 네트워크는 최대 78MB/s 였다.
  - tail 을 동기 전송으로 바꾸면 더 많이 잡지만(최대 47건/초, 72.2MB/s) 요청 지연이 늘고 최대 처리량이 42% 줄었다.
  - Hindsight 는 모든 요청을 로컬 공유메모리 버퍼(기본 32kB 고정 크기, 요청 하나당 버퍼 하나)에 쓰고, 오래된 것은 evict 한다. 오류, 높은 지연, 큐 적체 같은 증상 trigger 가 발동한 요청만 traceId 기준으로 수집해 백엔드에 비동기로 보낸다. 데이터와 제어를 분리해 에이전트는 메타데이터만 만진다. 초록 기준 수준은 요청당 나노초 오버헤드, 노드당 GB/s 처리, 초당 수백만 요청이다.
- 설계에 주는 것:
  - 우리 서버는 요청 하나가 LLM 호출, RAG 검색, 3라운드 토론 등 수십 개 이벤트를 만든다. 이벤트를 전부 PostgreSQL 에 바로 쓰면 tail sampling 처럼 쓰기 병목이 된다. 요청 단위로 메모리에 모았다가 요청이 끝난 뒤 한 번에 INSERT 하는 쓰기 방식이 맞다.
  - trace 단위 일관성이 핵심이다. 일부 이벤트만 남은 불완전한 trace 는 쓸모가 없다고 본다. 한 요청의 로그는 전부 저장하거나 전부 버리는 단위로 다루고, 모든 이벤트 행에 같은 trace_id 컬럼을 두며 인덱스를 건다.
  - 저장 대상을 둘로 나누는 설계가 가능하다. 요청 요약 테이블(상태, 지연, 토큰 수, 오류 여부)은 전량 적재하고, 상세 이벤트 테이블(프롬프트, 청크, 토론 라운드별 발화)은 오류, 느림, 검토 불일치 같은 증상이 있는 요청만 영속화한다. 증상 컬럼(error_code, latency_ms)에 인덱스를 둔다.
  - 에이전트 서버를 호출하는 게이트웨이와 에이전트 서버는 다른 프로세스이므로 같은 trace_id 를 헤더로 전파하고, 한쪽이 증상을 발견하면 상대 쪽 상세도 남기게 해야 한다. 논문은 breadcrumb(요청이 거친 다른 노드 주소)로 이를 푼다. 우리는 단순히 trace_id 와 source_service 컬럼을 공유하는 정도로 충분할 수 있다.
  - 과부하 때는 조용히 임의로 버리지 말고 우선순위로 버린다. 논문은 trigger 종류별 우선순위와 traceId 일관 해시로 버릴 trace 를 정한다. 우리 쪽에서는 로그 쓰기 큐에 상한을 두고, 요약 행은 지키고 상세 행부터 버리는 규칙, 버린 건수를 세는 컬럼이나 카운터를 둔다.
- 스키마 요소: traceId · bufferId · triggerId · lateralTraceIds · breadcrumb · tracepoint · sampled flag · PercentileTrigger · TriggerSet
- 주의점: Hindsight 는 C 로 만든 공유메모리 버퍼와 에이전트 프로세스를 쓰는 대규모 분산 추적 시스템이고, 영속화 대상도 PostgreSQL 이 아닌 trace 백엔드다. 서버 두 개 규모에서는 버퍼 풀 구조를 따라 만들 필요가 없고, 뒤늦은 선별 저장 개념과 trace 단위 일관성만 가져오면 된다. 단 프로세스가 죽으면 메모리 버퍼의 증거가 사라진다는 점은 이 논문이 다루지 않은 것으로 확인했고, 그 부분은 조사자가 추가한 우려다.

## [P041] SEDA: An Architecture for Well-Conditioned, Scalable Internet Services

- 출처: Matt Welsh, David Culler, Eric Brewer (UC Berkeley), 2001, http://www.sosp.org/2001/papers/welsh.pdf
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 서비스를 단계(stage)의 그물로 나누고 단계마다 입력 이벤트 큐를 둔다. 큐는 유한할 수 있어 임계치에 닿으면 enqueue 가 실패할 수 있다. 호출자는 가득 찬 큐에서 막기(backpressure), 이벤트 버리기(load shedding), 오류 응답, 품질 낮춘 대체 처리 중에서 고른다.
  - batching controller 는 단계의 출력률을 이동평균으로 재고, 처리량이 떨어지기 직전까지 batching factor(한 번에 처리하는 이벤트 수)를 줄인다. 처리량이 조금 떨어지면 조금 늘리고, 부하가 급감하면 최댓값으로 되돌린다. 묶어 처리하면 처리량이 오르지만 배치가 크면 응답시간이 늘어난다.
  - thread pool controller 는 큐 길이를 주기적으로 표집해 임계치를 넘으면 스레드를 하나 더한다(단계당 최대 상한 있음). 일정 시간 놀면 스레드를 뺀다.
  - 잘 조절된 서비스는 부하가 용량을 넘어도 처리량을 유지하고 응답시간만 선형으로 늘어난다(graceful degradation). 평가는 Haboob(10단계, SPECweb99 정적 부하, 파일 3.31GB, 1000연결 기준)에서 Apache(150프로세스)·Flash 와 비교했고, SEDA 서버가 부하 증가에도 처리량과 공정성을 유지했다. 본문 6쪽 판에서 확인한 수치는 구성값 위주이고 그래프 수치는 읽지 못했다.
- 설계에 주는 것:
  - 로그 쓰기를 요청 경로에서 떼어 둔다. 요청 처리 코드는 메모리 큐에 enqueue 만 하고, 별도 writer 단계가 PostgreSQL 에 쓴다. 큐 위치가 곧 격리 경계이므로 DB 지연이 SSE 응답 지연으로 번지지 않는다.
  - 큐는 크기 상한을 둔다(예: asyncio.Queue(maxsize=N)). 가득 찼을 때 정책을 로그 종류별로 나눈다. 감사·과금성 로그(LLM 호출 비용, 토론 결론)는 await 로 막거나 디스크 스풀로 넘기고, 디버그·진단성 로그는 버리고 dropped 건수를 센다. 이 건수를 담는 컬럼 또는 별도 카운터 테이블(log_drop_count 류)을 둘 것을 권한다. 논문에는 테이블 정의가 없고 이는 정책 적용에 따른 제안이다.
  - writer 는 한 번에 하나가 아니라 묶어서 INSERT 한다(multi-row INSERT 또는 COPY). 배치 크기는 고정하지 않고 큐 깊이와 쓰기 지연을 보고 늘리고 줄이는 적응형을 고려한다. 시작값은 측정으로 정하며 논문이 숫자를 주지는 않는다.
  - 큐 길이 임계치로 상태를 본다. 큐 깊이, 배치 크기, 드롭 수, flush 지연을 주기 표집해 별도 메트릭 테이블이나 파티션된 시계열 테이블에 남기면 로그 시스템 자체의 건강을 볼 수 있다. 단계별로 큐를 나누는 구조이므로 이벤트에 stage 컬럼(gateway, rag_search, ingest, persona_round 등)을 두면 단계별 추적이 된다.
  - 이벤트가 단계 사이를 흐르는 경로를 추적할 수 있다는 논문의 논점에 맞춰, 한 요청을 묶는 request_id(와 토론 라운드·페르소나 식별자)를 모든 로그 행에 공통 컬럼으로 둔다.
- 스키마 요소: stage · event queue · enqueue · batching factor · thread pool controller · batching controller · HttpParse · HttpRecv · PageCache · CacheMiss · HttpSend
- 주의점: 원문은 웹서버·패킷 라우터의 스레드와 이벤트 처리 구조를 다루며 로그 기록 형식이나 DB 스키마는 없다. 그래서 큐 상한, 역압, 배치 조절 같은 원리만 쓸 수 있고, 받은 6쪽 판(SOSP 2001 원문 PDF)에서 그래프 속 수치는 텍스트로 읽지 못했다. 열람은 PDF 에서 추출한 텍스트(공백 소실)로 했다.

## [A105] Background Tasks - FastAPI

- 출처: FastAPI 공식 문서 (tiangolo), 2026, https://fastapi.tiangolo.com/tutorial/background-tasks/
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - BackgroundTasks 는 응답을 반환한 뒤 같은 프로세스에서 함수를 실행한다. async def 와 일반 def 모두 되고, 의존성 여러 단계에서 add_task 한 작업이 하나로 합쳐져 응답 뒤에 돈다.
  - 예제 write_log(message) 는 log.txt 에 mode="a" 로 이어 쓴다. 로그 한 줄 쓰기 같은 작은 작업이 대표 용도다. 이메일 발송은 수 초가 걸리는 느린 작업의 예로 든다.
  - Caveat: 무거운 계산이고 같은 프로세스일 필요가 없으면 Celery 같은 큐 도구를 권한다. 큐는 RabbitMQ 나 Redis 같은 메시지 관리자가 필요하고 여러 프로세스와 서버에서 실행할 수 있다.
  - 앱의 변수나 객체에 접근해야 하거나 작은 작업이면 BackgroundTasks 로 충분하다고 한다. 재시도, 영속성, 실패 처리, 큐 길이 한도에 대한 수치나 보장은 문서에 없다.
- 설계에 주는 것:
  - 기준선 경로: 요청 처리 중 로그 행을 메모리에 모았다가 응답 뒤 background_tasks.add_task 로 INSERT 하면 응답 지연에 DB 쓰기가 들어가지 않는다. 로그 테이블 쓰기 함수는 add_task 로 넘길 수 있는 작은 단일 함수로 설계한다.
  - SSE 스트리밍 응답은 스트림이 끝난 뒤에 작업이 돈다고 추정한다(문서에 명시 없음, 확인 필요). 스트림 도중의 토큰이나 라운드 이벤트 로그는 BackgroundTasks 에 맡기지 말고 요청 안에서 큐나 버퍼로 쓰는 별도 경로를 둔다.
  - BackgroundTasks 는 프로세스가 죽으면 작업이 사라지고 재시도가 없다. 유실되면 안 되는 감사성 로그(LLM 호출 비용, 토론 결론)는 요청 트랜잭션 안에서 INSERT 하거나 outbox 형태 테이블로 분리하고, 유실 허용 진단 로그만 이 경로로 보낸다.
  - 작업 안에서 DB 를 쓸 때는 요청 스코프 세션이 이미 닫혔을 수 있으므로 작업 함수가 자기 세션이나 커넥션을 새로 연다. 로그 쓰기를 다량 처리하려면 행 단위 INSERT 대신 배치 INSERT 용 큐를 둔다(자료에 없는 판단, 설계 추론).
  - 게이트웨이와 에이전트가 서로 다른 프로세스이므로 상관 키(request_id, trace_id 등)를 컬럼으로 두어 양쪽 행을 이어 붙인다. 이 키는 문서에 없는 우리 쪽 설계 추가 사항이다.
- 스키마 요소: BackgroundTasks · add_task · write_log · write_notification · log.txt · starlette.background.BackgroundTask
- 주의점: 공식 튜토리얼이라 로그 테이블, 컬럼, 인덱스, 보존에 관한 내용은 없고 쓰기 경로 선택의 기준선만 준다. 큐 한도, 유실, 재시도, SSE 와의 실행 순서는 문서에 명시되지 않아 우리 환경에서 직접 실측해야 한다.

## [A106] Dependencies with yield - FastAPI

- 출처: FastAPI 공식 문서 (tiangolo), 2026, https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - yield 의존성의 yield 이후 코드(종료 코드)는 기본적으로 응답이 클라이언트로 전송된 뒤에 실행된다. 기본 scope 는 request 다.
  - Depends(get_x, scope="function") 를 쓰면 경로 함수가 반환된 직후, 응답 전송 전에 종료 코드가 실행된다. function scope 의존성은 function·request 하위 의존성을 가질 수 있지만, request scope 의존성의 하위는 반드시 request 여야 한다.
  - 백그라운드 작업은 응답 전송 후 실행되며 그 안의 예외는 백그라운드 코드에서 처리해야 한다. 본 페이지의 다이어그램에서 종료 코드와 백그라운드 작업의 상세 순서 변천은 별도 고급 문서(Dependencies with yield, HTTPException, except and Background Tasks)로 넘긴다. 이 문서는 StreamingResponse 순서를 직접 다루지 않는다.
  - yield 의존성 안에서 except 로 예외를 잡고 다시 raise 하지 않으면 서버에 로그나 흔적이 남지 않고 클라이언트는 500만 받는다. 잡았으면 raise 로 다시 던져야 한다.
- 설계에 주는 것:
  - 로그 쓰기는 요청용 DB 세션 종료 코드에 의존하지 않는다. 요청 세션은 기본적으로 응답 후에 닫히므로, SSE 스트리밍 중이나 백그라운드 작업에서 같은 세션을 재사용하면 닫힌 세션 접근 위험이 있다(스트리밍 순서는 이 문서에서 확인하지 못함). 로그 전용 커넥션 풀이나 세션을 별도로 두는 것을 권한다.
  - 응답 직전까지 쓸 요청 로그 세션은 scope="function" 으로 일찍 닫고, 응답 후 쓰는 로그(스트림 종료, 토론 라운드 결과)는 독립 세션으로 쓰는 두 경로를 구분한다.
  - except 로 예외를 삼키면 서버 로그가 비므로, 에러 로그 테이블에 쓰는 코드는 yield 의존성의 except 블록에서 기록한 뒤 반드시 raise 한다. 로그 테이블에 error_type, error_message 컬럼을 두고 이 지점에서 채운다.
  - 백그라운드 작업 예외는 응답이 이미 나간 뒤라 클라이언트에 전달되지 않는다. 비동기 로그 기록 실패를 알 수 있도록 로그 쓰기 실패용 카운터나 별도 실패 기록(예: 로그 실패 테이블 또는 stderr 폴백)을 설계에 넣는다.
  - 요청 로그 행은 시작 시 INSERT 하고 종료 시 UPDATE(status, duration_ms, finished_at)하는 두 단계가 가능하다. 단 종료 UPDATE 가 응답 후 실행되므로, 비정상 종료 시 finished_at 이 NULL 로 남는 행을 허용하는 스키마(nullable 컬럼)로 설계한다.
- 주의점: 공식 튜토리얼이라 로그 스키마 내용은 없고 실행 순서만 다룬다. SSE/StreamingResponse 와 yield 종료 시점의 상호작용, 백그라운드 작업 순서의 버전별 변화는 이 페이지에 없고 고급 문서에 있어 확인하지 못했다.

## [A107] Server-Sent Events (SSE) - FastAPI

- 출처: FastAPI 공식 문서 (tiangolo), 2025, https://fastapi.tiangolo.com/tutorial/server-sent-events/
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - FastAPI 0.135.0부터 response_class=EventSourceResponse 와 경로 함수의 yield 로 SSE 를 보낸다. async/sync 생성기 모두 되고, 반환 타입이 있으면 Pydantic 으로 직렬화한다.
  - ServerSentEvent 필드는 data(JSON 인코딩), raw_data(인코딩 없음, [DONE] 같은 표식용), event, id, retry(예시 5000), comment 이다. data 와 raw_data 는 동시에 쓸 수 없다.
  - 메시지가 없으면 15초마다 keep-alive ping 주석을 보내고, Cache-Control: no-cache 와 X-Accel-Buffering: no 헤더를 자동으로 붙인다.
  - 재접속 시 브라우저가 Last-Event-ID 헤더로 마지막 id 를 보내고, 서버는 그 뒤부터 다시 보낸다. POST 로도 SSE 가 가능하다(/chat/stream 예시, 마지막에 event=done 과 raw_data=[DONE]).
- 설계에 주는 것:
  - 이 페이지는 생성기 수명, 클라이언트 연결 끊김, 취소, 정리(try/finally)를 다루지 않는다. 로그 행 확정 위치는 이 자료로 정하지 못하고, 설치 버전의 소스나 reference/sse 페이지로 확인해야 한다.
  - 스트림 요청 로그는 시작 시 행을 만들고(status=running) 종료 시 UPDATE 로 확정하는 2단계 쓰기가 안전하다. 종료 지점이 정상 종료와 끊김 두 가지일 수 있어서, 이 판단은 자료가 아니라 우리 추정이다.
  - SSE 이벤트 자체에 id, event 필드가 있으므로 스트림 이벤트 로그가 필요하면 stream_id, seq(event id), event_type 컬럼으로 대응시킬 수 있다. 토큰 단위 이벤트는 행으로 남기지 말고 요약(개수, 첫 토큰 시각, 종료 사유)만 요청 행에 둔다.
  - 종료 표식 event=done 과 raw_data=[DONE] 을 보낸 시점을 completed_at 과 finish_reason 으로 기록하면, 정상 완료와 중간 끊김(done 미송신)을 구분할 수 있다.
  - Last-Event-ID 재접속이 있으므로 같은 요청이 다시 들어올 수 있다. 로그에 request_id 와 별개로 last_event_id, reconnect 여부 컬럼을 두어 중복 행을 구분한다.
- 스키마 요소: EventSourceResponse · ServerSentEvent · data · raw_data · event · id · retry · comment · Last-Event-ID · Cache-Control: no-cache · X-Accel-Buffering: no
- 주의점: WebFetch 요약본으로 읽었고 원문 전체를 직접 대조하지는 않았다. 찾은 이유였던 생성기 종료 시점과 연결 끊김 처리는 이 페이지에 없어서, 로그 확정 위치를 정하는 근거로는 쓸 수 없다.

## [A108] Background Tasks - Starlette

- 출처: Starlette (공식 문서), 2026, https://starlette.dev/background/
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - BackgroundTask 는 프로세스 안에서 도는 작업이며 응답이 전송된 뒤에 한 번만 실행된다.
  - BackgroundTasks 로 여러 작업을 한 응답에 붙일 수 있고 add_task 순서대로 실행된다.
  - 한 작업이 예외를 내면 뒤에 붙은 작업은 실행 기회를 얻지 못한다. 공식 문서가 Important 로 경고한다.
  - 페이지 상단 배너가 관측성은 Pydantic Logfire 를 권장한다고 안내한다. 수치나 스키마 예시는 없다.
- 설계에 주는 것:
  - 로그 INSERT 는 응답 뒤 백그라운드에서 쓰면 응답 지연이 없다. 다만 SSE 에서 응답이 끝난 뒤에 실행되므로 스트림 도중 이벤트 로그는 별도 경로가 필요하다.
  - 작업 하나의 예외가 뒤 작업을 막으므로 로그 쓰기 함수 안에서 try/except 로 감싸 실패를 삼키고, 실패 건수는 따로 남긴다.
  - 여러 로그 테이블(예: LLM 호출, 검색, 토론 단계)에 쓸 때 add_task 를 여러 개 두지 말고 하나의 쓰기 함수에서 격리해 처리한다. 앞 로그가 실패해도 뒤 로그가 유실되지 않는다.
  - BackgroundTask 는 프로세스 안 작업이라 서버가 죽으면 쓰지 못한 로그가 사라진다. 중요한 감사 로그는 요청 안에서 동기로 쓰거나 별도 큐를 둔다.
- 주의점: 테이블이나 컬럼 설계 내용은 없고 쓰기 시점과 실패 격리 동작만 다룬다. 지속성(프로세스 종료 시 유실)은 문서에 명시되지 않아 in-process 라는 설명에서 추론한 것이다.

## [A109] Background tasks are cancelled if the client closes connection (Starlette issue #1438)

- 출처: jhominal (보고자), Kludex, kigawas 등 Starlette 이슈 토론, 2022, https://github.com/Kludex/starlette/issues/1438
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 재현 조건: uvicorn 아래에서 BaseHTTPMiddleware 가 하나라도 있고, 클라이언트가 응답을 받자마자 TCP 소켓을 닫으면 Response 의 BackgroundTasks 가 취소된다. 작업 1은 await 지점에서 CancelledError 로 끊기고 작업 2는 시작도 못 한다.
  - 미들웨어를 빼거나, hypercorn 으로 돌리거나, 클라이언트가 연결을 유지하면 재현되지 않는다. 즉 로그 유실 여부가 배포 구성(서버·미들웨어)에 따라 달라진다.
  - 댓글에서 원인은 BaseHTTPMiddleware 와 StreamingResponse 가 같은 task_group 을 쓰고, http.disconnect 가 오면 그룹 전체가 취소되는 구조로 추정된다. 메인테이너의 수정 PR #1441 은 회귀가 생겨 닫혔다.
  - 제안된 임시 해결은 BackgroundTask 호출을 anyio.CancelScope(shield=True) 로 감싸는 것이다. 이슈 상태는 closed 이다.
- 설계에 주는 것:
  - SSE 응답이 끝나거나 끊긴 뒤에 쓰는 로그(최종 토큰 수, 결과, 소요 시간)는 취소로 유실될 수 있다. 요청 시작 시점에 행을 먼저 INSERT 하고, 종료 시점에 UPDATE 하는 2단계 쓰기로 설계해야 한다.
  - 요청·토론 실행 테이블에 status 컬럼(running, completed, client_disconnected, error 등)과 started_at, ended_at(NULL 허용)을 둔다. 종료 기록이 없는 행이 곧 중단·유실 후보가 된다.
  - ended_at 이 NULL 이면서 오래된 행을 정리하는 주기 작업(스윕)으로 running 상태를 interrupted 로 확정한다. 이를 위해 (status, started_at) 부분 인덱스(WHERE status='running')를 둔다.
  - 라운드·페르소나 단위 이벤트(토론 3라운드 등)는 스트림 종료를 기다리지 않고 발생 시점에 별도 행으로 바로 INSERT 하는 append-only 테이블로 둔다. 스트림이 끊겨도 그때까지의 진행이 남는다.
  - 로그 쓰기를 응답 후 백그라운드에 맡기는 구조라면 취소로부터 보호(shield)하거나, 응답 경로 밖의 큐·별도 태스크로 분리해야 한다. 로그 기록 방식이 서버와 미들웨어 구성에 의존하므로 구성 변경 시 재검증이 필요하다.
- 주의점: 로그 스키마를 다루는 글이 아니라 프레임워크 버그 이슈이므로 테이블·컬럼 예시는 없고, 상태 컬럼과 2단계 쓰기의 필요성은 이 사례에서 조사자가 끌어낸 추론이다. 2022년 Starlette 0.18 기준이라 현재 버전에서 같은 동작인지는 확인하지 못했다.

## [A110] Background tasks don't work with middleware that subclasses BaseHTTPMiddleware (Starlette issue #919)

- 출처: retnikt 등 커뮤니티, 유지보수자 Kludex (GitHub Starlette), 2020-2024, https://github.com/Kludex/starlette/issues/919
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - BaseHTTPMiddleware 의 dispatch/call_next 는 내부 응답을 StreamingResponse 와 큐로 감싸고, 하위 앱이 끝날 때까지(백그라운드 작업 포함) 반환하지 않아 요청이 막힌다. 순수 ASGI __call__ 로 쓴 같은 미들웨어는 막히지 않았고 wrk 5연결 기준 초당 약 2,500 요청을 오류 없이 처리했다. dispatch 판은 5개만 처리되고 연결마다 RuntimeError(handler is closed)가 났다.
  - 유지보수 논의의 결론은 BaseHTTPMiddleware 를 지양하고 순수 ASGI 미들웨어(scope, receive, send)를 쓰라는 것이다. StreamingResponse/FileResponse 엔드포인트와 함께 쓰지 말라는 권고도 나왔다.
  - Starlette 0.15(anyio 도입) 이후 원 증상은 재현되지 않았다는 보고가 있다(2022-07). 남은 증상은 취소 문제(#1438)다. 예를 들어 호출자가 Connection: close 헤더를 보내면 미들웨어 아래의 BackgroundTask 가 취소되어 끝까지 실행되지 않는다. asyncio.shield 로 감싼 작업은 완료됐다.
  - 순수 ASGI 로 요청 컨텍스트를 넘기는 방법은 scope 에 인스턴스를 넣고 try/finally 로 정리하는 것이다. 응답 헤더 추가는 send 를 감싸 http.response.start 메시지에서 처리한다. 우회책으로 asyncio.create_task 와 run_in_executor 가 언급됐다.
- 설계에 주는 것:
  - 요청 로그 수집은 BaseHTTPMiddleware 가 아니라 순수 ASGI 미들웨어에서 한다. send 래퍼로 http.response.start 의 status 와 헤더를 잡고, 끝 시점에 한 행을 만든다. 이렇게 하면 SSE 스트리밍 응답이 버퍼링되지 않고 request_logs 의 duration_ms, status_code 가 스트림 종료 시점 기준으로 정확해진다.
  - 요청 로그 행은 요청 시작 시점에 만들지 않고 종료 시점(finally 블록)에 한 번 INSERT 한다. 그래야 취소·연결 끊김(Connection: close, 클라이언트 중단)에서도 status_code 가 비거나 행이 빠지지 않는다. 취소 시에도 기록되도록 finally 안에서 asyncio.shield 로 쓰고, 컬럼에 disconnected(boolean) 같은 종료 사유를 둔다.
  - DB 쓰기는 요청 경로의 await 에 두지 않는다. 메모리 큐에 넣고 별도 워커가 배치 INSERT 하는 방식이 BackgroundTask 취소와 응답 지연 문제를 피한다. 큐 유실에 대비해 shutdown 때 flush 하고, 유실 허용 범위를 정한다.
  - 요청 단위 상관관계 ID(request_id, uuid 또는 text)를 scope 에 넣어 LLM 호출, RAG 검색, 토론 라운드 로그가 같은 값을 공유하게 한다. 하위 테이블은 request_id 에 인덱스를 둔다. 게이트웨이와 에이전트 서버 사이는 헤더로 전달한다.
  - BackgroundTask 에서 일어나는 작업(문서 적재, 후처리)은 요청 응답 종료 뒤에도 돌 수 있고 취소될 수 있다. 그래서 request_logs 와 별도로 작업 단위 job_logs(status: started/succeeded/failed/cancelled, started_at, finished_at)를 두어 취소를 실패와 구분해 남긴다.
- 스키마 요소: BaseHTTPMiddleware · dispatch · call_next · BackgroundTask · BackgroundTasks · StreamingResponse · scope · send_wrapper · http.response.start · http.response.body · more_body · request.state · Connection: close
- 주의점: 이슈는 로그 테이블 스키마 자료가 아니라 미들웨어와 백그라운드 작업 충돌 사례이고, 설계 시사점은 거기서 우리가 추론한 것이다. 원 증상은 Starlette 0.15 이후 재현되지 않는다는 보고가 있어 현재 버전에서의 정확한 영향은 확인하지 못했다. 다만 취소 문제와 순수 ASGI 권고는 여전히 유효하다.

## [A111] Lifespan Protocol - ASGI 3.0 specification

- 출처: ASGI Team, 2019, https://asgi.readthedocs.io/en/latest/specs/lifespan.html
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - lifespan.shutdown 이벤트는 서버가 새 연결을 받지 않고 활성 연결을 모두 닫은 뒤에 앱에 전달된다. 그래서 스트리밍 요청이 끝난 뒤에 큐를 비울 수 있다.
  - 서버는 앱이 lifespan.shutdown.complete 를 보낼 때까지 종료하지 않고 기다린다. 앱은 이 전에 정리 작업(큐 flush, 풀 닫기)을 끝내야 한다.
  - 정리에 실패하면 lifespan.shutdown.failed(message 선택 필드, 기본값 빈 문자열)를 보내고, 서버는 메시지를 기록한 뒤 종료한다.
  - lifespan 은 이벤트 루프(프로세스, 스레드)마다 한 번 실행된다. DB 연결 풀은 요청과 같은 이벤트 루프에서 만들고 닫아야 한다. scope["state"] 로 풀을 요청에 넘길 수 있다. 시간 제한 수치는 규격에 없다.
- 설계에 주는 것:
  - 로그를 메모리 큐에 모아 배치로 INSERT 한다면 lifespan 의 shutdown 단계에서 큐를 마지막으로 flush 한다. 이때 DB 풀이 아직 열려 있어야 하므로 flush 후에 풀을 닫는다. 이 순서는 규격 문장에서 추론한 것이다.
  - shutdown 은 활성 연결이 닫힌 뒤에 오므로 SSE 응답 도중 생긴 로그가 flush 대상에 모두 들어온다. 요청 단위 로그 행은 응답 종료 전에 큐에 넣게 한다.
  - 서버는 프로세스(워커)마다 lifespan 을 따로 돌린다. 워커마다 큐와 writer 가 있으므로 로그 테이블에 worker_id 또는 pid 컬럼을 두고, 기본키는 큐 순번이 아니라 uuid 나 DB 시퀀스로 잡아 충돌을 막는다.
  - shutdown.failed 나 시간 초과로 flush 가 실패할 수 있다. 큐 잔량과 flush 실패 사실을 별도 오류 로그 행이나 로컬 파일에 남기고, 어느 구간 로그가 유실됐는지 알 수 있게 한다.
  - 시작 시 풀과 큐 writer 를 scope["state"] 에 넣어 요청 핸들러가 같은 이벤트 루프의 풀을 쓰게 한다. 로그 쓰기를 별도 스레드나 루프에서 하지 않는다.
- 스키마 요소: lifespan.startup · lifespan.startup.complete · lifespan.startup.failed · lifespan.shutdown · lifespan.shutdown.complete · lifespan.shutdown.failed · scope["state"] · message
- 주의점: 로그 테이블 설계 자료가 아니라 종료 신호의 규격이어서 컬럼·인덱스에 직접 주는 내용은 없고 쓰기 방식(종료 시 flush)에만 근거가 된다. 종료 대기 시간 상한은 규격이 아니라 서버 구현(uvicorn 등)의 설정에 달려 있고, 강제 종료(SIGKILL, 크래시)에서는 이 절차가 돌지 않아 큐가 유실될 수 있다.

## [A112] Server Behavior - Uvicorn

- 출처: Uvicorn (Encode / Kludex) 공식 문서, 2026, https://uvicorn.dev/server-behavior/
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 종료 시 Uvicorn은 유휴 연결을 닫고 응답 중인 연결과 백그라운드 태스크(응답은 보냈으나 asyncio 태스크가 안 끝난 것)가 끝나길 기다린다. 응답과 태스크는 설정된 타임아웃 안에 끝나야 한다. 이 페이지에는 종료 대기 시간의 숫자 기본값이 없다.
  - 쓰기 흐름 제어는 high water mark를 넘으면 send가 low water mark 아래로 비워질 때까지 반환하지 않는다. 읽기도 high water mark에서 멈춘다. 느린 클라이언트가 있으면 SSE 스트림 쓰기가 막힌다.
  - 응답 헤더와 상태 코드는 앱이 보내는 즉시 나간다. 200을 보낸 뒤 예외가 나도 상태는 200으로 남고, 예외는 error 레벨로 stdout에 기록된다. SSE 중간 실패는 HTTP 상태로 드러나지 않는다.
  - 제한 기본값: keep-alive 5초, --limit-concurrency 없음(초과 시 즉시 503, 큐잉 안 함, 유휴 keep-alive 연결도 포함), --backlog 2048, --limit-max-requests 없음, --limit-connection-max-age 없음(설정 시 최대 10% 무작위로 짧아짐).
- 설계에 주는 것:
  - 종료 중 진행 중 요청과 백그라운드 태스크는 끝까지 기다려 주므로, 로그 쓰기를 응답 뒤 백그라운드 태스크로 두면 정상 종료 때는 유실이 적다. 단 대기 시간 숫자는 이 문서에 없으므로 timeout-graceful-shutdown 값은 별도 확인해 flush 제한 시간을 그 안에 맞춘다.
  - SIGKILL이나 타임아웃 초과 시 메모리 버퍼는 사라지므로, 버퍼 배치 크기와 flush 주기(예: 수 초)를 유실 허용 범위로 명시하고, 감사성 이벤트(토론 결론, 문서 적재 완료)는 버퍼링 없이 동기 INSERT로 분리한다.
  - SSE는 200 헤더가 먼저 나가므로 HTTP 접근 로그의 status만으로는 스트림 중간 실패를 알 수 없다. 요청 단위 테이블에 stream_status, error_code, finished_at 같은 별도 종료 상태 컬럼을 두고 스트림 종료 시점에 갱신한다.
  - write flow control로 느린 클라이언트가 send를 막으므로 로깅을 스트리밍 경로에서 await 하면 지연이 전파된다. 로그는 인메모리 큐에 넣고 별도 워커가 PostgreSQL에 배치 INSERT(COPY 또는 executemany)하게 하고, 큐 상한과 드롭 카운터 컬럼 또는 메트릭을 둔다.
  - limit-concurrency 초과 503은 앱에 도달하기 전 거절되어 앱 로그에 남지 않는다. 이런 거절은 앱 테이블이 아니라 프록시나 서버 접근 로그에서 별도 수집하거나, 접근 로그용 테이블을 분리해 기록한다.
- 스키마 요소: --timeout-keep-alive · --limit-concurrency · --backlog · --limit-max-requests · --limit-connection-max-age · http.disconnect · Connection: close
- 주의점: 로그 스키마 자료가 아니라 서버 동작 문서이며, graceful shutdown 대기 시간(--timeout-graceful-shutdown) 숫자는 이 페이지에 없다. 설계 함의는 이 문서의 동작 설명에서 추정한 것이고, FastAPI 백그라운드 태스크의 종료 시 보장 범위는 확인하지 못했다.

## [A113] sse-starlette README (client disconnect detection, cooperative shutdown, send_timeout)

- 출처: sysid (sse-starlette 저장소), 2026, https://github.com/sysid/sse-starlette
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - SSE 스트림이 끝나는 경로는 최소 네 가지다. 클라이언트 끊김(request.is_disconnected() 또는 CancelledError), 서버 종료(shutdown_event 설정 후 shutdown_grace_period 안에 정상 종료하거나 초과 시 강제 취소), send_timeout 초과(죽은 연결), 인코딩 실패나 전송 중단 뒤 cleanup_timeout 초과(기본 30.0초, 경고 로그 후 취소).
  - 기본 파라미터 값은 ping 15초, send_timeout None, shutdown_grace_period 0, cleanup_timeout 30.0이다. README는 shutdown_grace_period를 uvicorn의 --timeout-graceful-shutdown보다 작게 두라고 한다. 그렇지 않으면 유예가 끝나기 전에 프로세스가 죽는다.
  - 협조적 종료를 쓰면 종료 시 제너레이터가 farewell 이벤트(event: shutdown)를 보내고 CancelledError 없이 끝낼 수 있다. 유예를 넘기면 강제 취소된다. 따라서 정상 종료와 강제 취소가 구분된다.
  - 프록시와 로드밸런서가 스트림을 버퍼링하거나 연결을 끊을 수 있다. nginx는 약 16KB, Cloudflare는 약 100KB를 모은다. HAProxy는 timeout을 ping 주기보다 길게 잡아야 한다. 이런 경우 끊김 원인이 앱 밖에 있을 수 있다.
- 설계에 주는 것:
  - 스트림 한 건을 한 행으로 두는 stream_session 류 테이블을 만든다. 끝난 사유를 enum 컬럼 end_reason에 저장한다. 값은 completed, client_disconnect, server_shutdown_graceful, server_shutdown_forced, send_timeout, cleanup_timeout, error 정도로 둔다. 근거는 README에 나온 종료 경로다.
  - 같은 행에 started_at, ended_at, events_sent(int)를 둔다. README의 monitored_stream 예제가 끊김 시점의 전송 이벤트 수를 남기는 방식이다. 끊김이 생긴 단계(페르소나, 라운드)를 알 수 있도록 last_event_id 또는 last_stage 컬럼도 둔다.
  - 서버 종료 때 유예 안에 끝났는지 강제 취소됐는지 구분하는 불리언이나 end_reason 값을 둔다. 배포 시점에 끊긴 스트림만 모아 보는 부분 인덱스(end_reason LIKE 'server_shutdown%')를 만들 수 있다.
  - 종료 기록은 제너레이터의 finally 또는 CancelledError 처리부에서 쓴다. 취소 중에는 DB 쓰기가 막힐 수 있어 보호(shield)나 별도 큐를 쓰는 방안이 있다. README도 cleanup_timeout이 중첩 shield나 블로킹 호출은 못 멈춘다고 적었다. 이 쓰기 방식은 자료에 직접 나오지 않아 추정이다.
  - 설정값(ping, send_timeout, shutdown_grace_period)을 세션 행의 jsonb 컬럼 config에 스냅샷으로 남기면 같은 사유의 끊김을 설정별로 비교할 수 있다. 프록시 계층 끊김과 앱 계층 끊김을 가르도록 client_ip, 프록시 헤더, 경과 시간 컬럼도 고려한다.
- 스키마 요소: ping · send_timeout · shutdown_event · shutdown_grace_period · cleanup_timeout · request.is_disconnected() · asyncio.CancelledError · ServerSentEvent(data, event, id, retry, comment) · AppStatus.should_exit · --timeout-graceful-shutdown · X-Accel-Buffering
- 주의점: README는 로그 스키마를 직접 다루지 않는다. 종료 사유 분류는 라이브러리 파라미터에서 추론한 것이다. 수치는 기본값과 프록시 버퍼 크기(약 16KB, 약 100KB)뿐이며 실측이 아니다. 테이블 설계 부분은 모두 조사자의 추정이다.

## [A114] asyncpg API Reference (Connection.copy_records_to_table)

- 출처: MagicStack (asyncpg), 2026, https://magicstack.github.io/asyncpg/current/api/index.html#asyncpg.connection.Connection.copy_records_to_table
- 열람 수준: partial
- 근거 수준: spec
- 핵심 내용:
  - copy_records_to_table(table_name, *, records, columns=None, schema_name=None, timeout=None, where=None) 는 바이너리 COPY 로 레코드를 넣고 'COPY 2' 같은 상태 문자열을 돌려준다.
  - records 는 행 튜플을 내놓는 iterable 이고, 0.24.0 부터 비동기 iterable(async generator)도 받는다.
  - columns 로 넣을 컬럼 이름 목록을 지정하면 튜플 값은 그 순서와 짝지어진다. 생략하면 테이블 컬럼 순서를 따른다.
  - where 인자는 PostgreSQL 12 이상의 COPY FROM ... WHERE 문법이 필요하고 0.29.0 에 추가됐다. timeout 은 초 단위다.
- 설계에 주는 것:
  - 메모리에 모은 로그 행을 튜플 리스트로 만들어 copy_records_to_table 한 번으로 넣는 배치 쓰기를 쓴다. 행마다 INSERT 를 보내지 않는다.
  - columns 를 명시해 튜플 순서를 고정한다. 그러면 id, created_at 같은 기본값 컬럼은 빼고 로그 컬럼만 넣을 수 있다.
  - 바이너리 COPY 이므로 튜플의 파이썬 값이 컬럼 타입과 맞아야 한다(예: timestamptz 에는 datetime, jsonb 는 문자열 변환 필요 여부를 별도 확인). 컬럼 타입은 단순하게 유지한다.
  - SSE 스트리밍 중에는 async generator 를 records 로 넘겨 큐에서 꺼낸 로그를 흘려 넣을 수 있다. 다만 배치 크기와 flush 주기는 별도로 정해야 한다.
  - COPY 는 커넥션 하나를 점유하고 timeout 이 있으므로 로그 전용 커넥션 또는 풀 크기를 분리해 요청 처리와 경합하지 않게 한다.
- 스키마 요소: table_name · records · columns · schema_name · timeout · where
- 주의점: 공식 API 문서라 성능 수치나 권장 배치 크기는 없다. jsonb 등 타입별 바이너리 변환 규칙은 이 항목에 나오지 않아 확인하지 못했다. 이 메서드 항목만 읽었고 페이지 전체는 읽지 않았다.

## [A115] Using COPY TO and COPY FROM - psycopg 3

- 출처: Daniele Varrazzo and The Psycopg Team, 2020-2026 (psycopg 3.3.10 문서), https://www.psycopg.org/psycopg3/docs/basic/copy.html
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - psycopg 3 의 Cursor.copy() 는 COPY ... FROM STDIN 을 with 블록으로 감싸고, write_row() 로 행 단위, write() 로 이미 COPY 형식인 블록 단위로 쓴다. 블록을 정상 종료하면 COPY 가 끝난다.
  - with 블록 안에서 예외가 나면 COPY 가 중단되고 그때까지 넣은 레코드는 모두 버려진다. 한 COPY 안에서는 행 단위로 건너뛰거나 부분 성공하지 않고 전체가 실패한다.
  - COPY 도 일반 트랜잭션 규칙을 따른다. autocommit 이 아니면 COPY 뒤에 commit 을 해야 하고 rollback 도 된다. AsyncConnection 은 async with cursor.copy(...) 와 await copy.write()/write_row() 로 같은 방식을 지원한다.
  - FORMAT BINARY 는 보통 더 빠르지만 타입이 정확히 맞아야 한다. 예를 들어 정수 100 이 smallint 로 전달되면 integer 컬럼에서 거부된다. 해결책은 set_types() 지정이다. 문서에 처리량 수치는 없다.
- 설계에 주는 것:
  - 쓰기 방식: 로그 배치는 INSERT 여러 건 대신 COPY 로 쓰면 효율이 좋다. 한 배치는 한 COPY 와 한 트랜잭션이라서, 한 행이 잘못되면 배치 전체가 버려진다.
  - 실패 범위: 버퍼링 쓰기 계층에서 COPY 가 실패하면 배치 크기만큼 로그가 사라진다. 배치를 작게 잡고, 실패 시 재시도하거나 로컬 파일/덜 엄격한 테이블로 보내는 폴백이 필요하다.
  - 타입: 로그 컬럼 타입을 단순하게 둔다. 본문 payload 는 text/jsonb 로 두고 시간, id, 정수는 명확한 타입으로 둔다. 문서에는 JSONB 사례가 없어, 이는 위 binary 경고에서 추정한 것이다. 바이너리 COPY 를 쓰면 정수·타임스탬프 타입 불일치로 배치 전체가 실패할 수 있어 기본은 텍스트 COPY 가 안전하다.
  - 트랜잭션: 로그 쓰기는 요청 처리 트랜잭션과 분리된 별도 연결/커넥션에서 한다. 요청이 롤백돼도 로그가 남고, 로그 COPY 가 실패해도 요청이 영향받지 않는다.
  - 비동기: FastAPI 비동기 서버는 AsyncConnection 의 async with cursor.copy() 로 백그라운드 태스크가 큐를 비우는 방식으로 쓴다. SSE 스트리밍 경로에서는 write 를 기다리지 않고 큐에만 넣는다.
- 주의점: 공식 사용 문서라서 처리량 수치, 로그 스키마, 부분 실패 복구 패턴이 없다. 제약 위반이나 연결 끊김 때의 정확한 오류 동작은 이 페이지에 없고 '예외 시 중단·폐기'만 있어, 배치 범위 판단은 일부 추정이다.

## [A116] Pipeline mode support - psycopg 3

- 출처: Daniele Varrazzo and The Psycopg Team, 2026, https://www.psycopg.org/psycopg3/docs/advanced/pipeline.html
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 파이프라인 모드는 이전 쿼리 결과를 읽지 않고 다음 쿼리를 보내, 여러 쿼리를 한 번의 네트워크 왕복으로 처리한다. 예시로 왕복 지연 300ms 서버에서 100문장은 파이프라인 없이 지연만 30초, 있으면 0.3초 안팎이다.
  - 한 문장이라도 오류가 나면 서버는 현재 트랜잭션을 중단하고 다음 동기화 지점까지 뒤따르는 명령을 실행하지 않는다. 그 명령마다 PipelineAborted 예외가 난다. 동기화 지점 이후에는 처리가 재개된다.
  - autocommit 이어도 서버는 Sync 가 올 때까지의 문장을 암묵적 트랜잭션 하나로 묶는다. 같은 Sync 구간에서 앞서 성공한 INSERT 도 오류 한 건 때문에 함께 버려지고, 시퀀스 값은 소모된다. 오류 예외가 올라오는 파이썬 줄 위치도 서버 flush 시점에 따라 달라진다.
  - 동기화 지점은 Pipeline.sync(), commit()/rollback(), 파이프라인 블록 끝에서 생긴다. COPY 는 파이프라인 모드에서 지원되지 않는다. executemany() 는 3.1부터 내부적으로 파이프라인을 쓴다. 기능은 실험적이며 libpq 14 이상이 필요하다.
- 설계에 주는 것:
  - 로그 배치 INSERT 는 COPY 대신 executemany() 나 pipeline() 으로 보낼 수 있다. COPY 는 파이프라인 안에서 못 쓰므로 둘 중 하나를 고르는 경로로 비교한다.
  - 한 건이라도 제약 위반이 나면 같은 Sync 구간의 로그가 전부 사라진다. 로그 컬럼은 NOT NULL·CHECK·FK 를 최소화하고, 타입이 안 맞을 값(JSON 등)은 jsonb 하나로 받아 배치가 통째로 실패할 확률을 낮춘다.
  - 배치 크기가 곧 손실 단위다. 일정 건수(예: 수십~수백 건)마다 p.sync() 를 호출해 실패 범위를 제한하고, 실패한 배치는 한 건씩 재시도하거나 별도 dead-letter 테이블로 보낸다.
  - 시퀀스 값이 실패 시 소모되므로 bigserial id 에 빈 번호가 생긴다. 로그 정렬과 중복 판단은 id 연속성이 아니라 (타임스탬프, 요청 ID, 시퀀스 번호) 같은 별도 컬럼으로 한다.
  - 로그는 요청 처리 경로에서 직접 쓰지 말고 메모리 큐에 모은 뒤 백그라운드 태스크가 파이프라인으로 쓴다. 왕복 지연이 낮은 같은 호스트 DB 에서는 이득이 작고, 문서도 쿼리가 왕복 시간의 여러 배 걸리면 효과가 적다고 말한다.
- 스키마 요소: mytable (id, data) · PipelineAborted · Pipeline.sync() · conn.pipeline() · executemany() · has_pipeline
- 주의점: 테이블 스키마가 아니라 쓰기 경로 문서이고, 성능 수치는 측정이 아니라 300ms 왕복을 가정한 설명 예시다. 실험적 기능이라는 경고가 있고, 비동기 FastAPI 에서 쓰려면 AsyncConnection 의 같은 API 를 따로 확인해야 하지만 이 페이지에서는 확인하지 못했다.

## [A117] Asynchronous I/O (asyncio) - SQLAlchemy 2.0

- 출처: SQLAlchemy 프로젝트 공식 문서, 2.0 판 (현행), https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - AsyncSession 은 진행 중인 단일 트랜잭션을 나타내는 가변·상태 객체다. asyncio.gather() 같은 동시 작업에서는 작업마다 별도의 AsyncSession 을 써야 한다고 명시한다.
  - AsyncSession 생성 시 expire_on_commit=False 를 권장한다. commit 뒤 객체 속성을 읽을 때 암묵적 IO 가 일어나 asyncio 에서 실패하기 때문이다.
  - AsyncEngine 을 서로 다른 이벤트 루프가 공유하면 'Task got Future attached to a different loop' RuntimeError 가 날 수 있다. 공유해야 하면 poolclass=NullPool 로 풀링을 끄거나 dispose() 를 호출한다.
  - asyncio 용 풀은 asyncio.Queue 로 연결을 관리하며, 엔진은 asyncpg 같은 비동기 드라이버(postgresql+asyncpg://)로 만든다.
- 설계에 주는 것:
  - 로그 쓰기는 요청 처리용 AsyncSession 과 분리한 전용 async_sessionmaker 로 한다. 요청 트랜잭션 롤백이 로그 INSERT 를 같이 지우지 않게 하고, 한 세션을 gather 로 도는 작업 간에 공유하지 않는다.
  - SSE 스트리밍 중 토론 페르소나나 RAG 검색이 병렬로 돌면 작업(태스크)마다 세션을 따로 열어 로그 행을 쓴다. 공유 세션에 여러 태스크가 INSERT 하는 구조는 쓰지 않는다.
  - 로그 전용 엔진 또는 풀을 따로 두고 풀 크기를 요청용과 분리하면 로그 폭주가 요청용 연결을 고갈시키지 않는다. 이 분리 자체는 문서가 직접 말하지 않은 추론이다.
  - 로그는 쓰기 후 객체를 다시 읽지 않는 append-only 이므로 expire_on_commit=False 로 두거나 ORM 객체 대신 Core insert 로 쓰면 암묵적 IO 문제가 없다.
  - 게이트웨이와 에이전트가 별개 프로세스이므로 엔진은 프로세스마다 독립이다. 스레드로 이벤트 루프를 따로 돌리는 백그라운드 로그 워커를 쓴다면 NullPool 이나 루프별 엔진이 필요하다.
- 스키마 요소: AsyncSession · async_sessionmaker · expire_on_commit · create_async_engine · NullPool · AsyncEngine.dispose() · AsyncAttrs · async_scoped_session
- 주의점: 이 문서는 세션·엔진 사용 규칙이며 로그 테이블의 컬럼, 인덱스, 파티션, 보존에 대한 내용은 없다. 로그 쓰기를 별도 세션으로 분리하라는 결론은 동시 작업별 세션 규칙에서 끌어낸 추론이다.

## [A118] Working with Engines and Connections, "Insert Many Values" Behavior for INSERT statements (SQLAlchemy 2.0)

- 출처: SQLAlchemy 프로젝트 (공식 문서), 2023, https://docs.sqlalchemy.org/en/20/core/connections.html
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - insertmanyvalues 는 2.0 에서 추가된 기능이다. executemany 로 list of dict 를 넘기거나 ORM 의 Session.add_all 을 쓰면, INSERT ... RETURNING 이 있는 백엔드(PostgreSQL 포함)에서 cursor.executemany 대신 여러 행을 담은 INSERT 하나를 cursor.execute 로 보낸다. 따로 켤 필요가 없다.
  - 배치 크기 기본값은 대부분의 백엔드에서 1000행이다. 바인드 파라미터 총수 상한은 별도로 있어 최대 32700이다. PostgreSQL 한계가 32767 이라 여유를 둔 값이다. 둘 중 먼저 닿는 쪽에서 문장이 나뉜다.
  - 크기는 create_engine(insertmanyvalues_page_size=N), 실행 옵션 execution_options={'insertmanyvalues_page_size': N}, 문장의 .execution_options() 로 바꾼다. 값 하나가 큰 행(큰 JSON 등)은 SQL 크기와 메모리 때문에 작게 잡는 편이 낫다고 한다.
  - RETURNING 행과 입력 행의 순서를 맞추려면(sort_by_parameter_order) 센티널 컬럼이 필요하다. 보통 기본키에서 자동으로 고른다. 서버가 만든 키를 순서대로 돌려줄 수 없는 테이블이면 행마다 INSERT 하는 비배치 모드로 내려가 느려진다. 클라이언트에서 uuid4 로 키를 만들면 배치가 유지된다. 배치마다 INSERT 가 따로 로깅되고 이벤트도 따로 발생한다.
- 설계에 주는 것:
  - 로그 테이블 기본키를 클라이언트가 만든 UUID(앱에서 uuid4 또는 시간순 UUID)로 두면 RETURNING 순서 보장이 필요해도 배치 모드가 유지된다. 서버 생성 키라도 PostgreSQL 은 배치가 되지만, 순서 보장 요구 시 비배치로 내려갈 수 있다. 자료에 기본키 형식 권고는 없고 이 문서의 센티널 설명에서 따온 추정이다.
  - 로그는 읽어올 값이 없으므로 RETURNING 을 쓰지 않는 쪽이 단순하다. 쓰기 전용 이벤트 로그는 Core 의 insert().values 나 executemany 로 보내고, 필요하면 id 를 앱에서 미리 만든다. ORM 의 add_all 은 PK 를 되받으려 RETURNING 을 쓰므로 이 경로에선 센티널 조건을 확인한다.
  - 배치 크기는 기본 1000행이 출발점이다. 행당 컬럼 수 x 행 수가 32700 을 넘으면 자동으로 쪼개진다. 컬럼이 20개면 1000행이 20000 파라미터라 한도 안이다. 프롬프트·응답 본문 같은 큰 text/jsonb 가 들어가는 LLM 호출 로그 테이블은 insertmanyvalues_page_size 를 100 안팎으로 낮춰 실측하는 것을 권한다. 이 숫자는 문서가 아니라 문서 예시값(100)에서 가져온 시작점이다.
  - 스트리밍 SSE 요청 경로에서 매 토큰·청크마다 INSERT 하지 않는다. 메모리 큐에 모아 1000행 이하 묶음으로 한 번에 flush 하는 쓰기 방식이 이 기능의 전제(여러 행을 한 문장으로)와 맞는다. 요청당 한 행 INSERT 는 이 이점을 받지 못한다.
  - 지표·이벤트 훅(before_cursor_execute)은 배치마다 호출되므로, 로그 적재 자체의 쿼리 로깅은 꺼두거나 샘플링해 로그가 로그를 낳는 순환을 막는다.
- 스키마 요소: insertmanyvalues_page_size · use_insertmanyvalues · sort_by_parameter_order · insert_sentinel · _sentinel · implicit_returning · Insert.returning()
- 주의점: 공식 문서라 성능 수치(행/초)는 이 페이지에 없고, 측정치는 링크된 ORM 대량 INSERT 문서에 있어 열지 못했다. 설계 시사점 중 UUID 키, 페이지 크기 100 안팎, 큐 flush 는 문서에서 끌어낸 추정이며 로그 테이블 전용 권고가 아니다. 비동기 드라이버(asyncpg)에서의 동작 차이는 이 절에서 확인하지 못했다.

## [A119] Populating a Database (PostgreSQL 19 문서 14.4)

- 출처: PostgreSQL Global Development Group, 2026, https://www.postgresql.org/docs/current/populate.html
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - INSERT를 행마다 커밋하면 행당 작업량이 크다. 한 트랜잭션으로 묶으면 부하가 줄고, 실패 시 부분 적재도 남지 않는다.
  - COPY 는 INSERT 보다 오버헤드가 훨씬 적다. COPY 를 못 쓰면 PREPARE 한 INSERT 를 쓰지만, 그래도 COPY 가 거의 항상 더 빠르다고 명시한다. 수치는 없다.
  - 인덱스는 행 적재 때마다 점진 갱신되므로 비싸다. 기존 데이터에 나중에 만드는 쪽이 더 빠르다. 외래 키도 행마다 트리거 이벤트가 쌓여, 수백만 행 적재 시 이벤트 큐가 메모리를 넘어 실패할 수 있다고 한다.
  - 대량 적재 뒤에는 ANALYZE 를 권한다. 적재 중에는 max_wal_size 를 키워 체크포인트 빈도를 줄이고, maintenance_work_mem 은 인덱스·외래 키 재생성 속도에만 영향을 준다.
- 설계에 주는 것:
  - 로그 테이블에는 외래 키를 걸지 않는다. trace_id, session_id 같은 참조는 값 컬럼으로만 두고 정합성은 앱에서 맞춘다. 행마다 외래 키 검사 트리거가 돌기 때문이다.
  - 로그 테이블의 인덱스는 꼭 필요한 시간 컬럼과 trace_id 정도로 최소화한다. 인덱스 하나마다 삽입 비용이 붙는다. 조회용 인덱스는 보조 요약 테이블이나 나중에 만든다.
  - 쓰기는 SSE 요청 경로에서 행마다 커밋하지 않는다. 메모리 큐에 모아 배치로 한 트랜잭션에 넣고, 가능하면 COPY(asyncpg copy_records_to_table 등)를 쓴다. 이 구현 이름은 자료에 없어 우리가 덧붙인 추정이다.
  - 문서 적재나 과거 로그 이관처럼 대량으로 넣을 때는 COPY 후 인덱스를 만드는 순서를 쓴다. 파티션을 새로 만들어 적재한 뒤 인덱스를 붙이는 방식이 맞다. 파티션은 자료에 없는 우리 추정이다.
  - 대량 적재나 이관 뒤에는 ANALYZE 를 돌린다. 일상 로그 삽입은 autovacuum 의 자동 ANALYZE 에 맡길 수 있다고 자료가 말한다.
- 스키마 요소: maintenance_work_mem · max_wal_size · wal_level · archive_mode · max_wal_senders · checkpoint_timeout
- 주의점: 이 글은 최초 적재와 복원 기준이다. 상시로 들어오는 로그 쓰기에는 인덱스 삭제 후 재생성 같은 조언을 그대로 쓸 수 없다. 수치 측정이 없어 방향 근거로만 쓸 수 있고, 로그 스키마 필드는 다루지 않는다.

## [A120] Asynchronous Commit (PostgreSQL 19 문서, 28.4절)

- 출처: PostgreSQL Global Development Group, 2026, https://www.postgresql.org/docs/current/wal-async-commit.html
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 비동기 커밋은 WAL 이 디스크에 flush 되기 전에 성공을 돌려줘서 짧은 트랜잭션의 처리량을 크게 올린다. 잃는 것은 마지막 몇 개 트랜잭션뿐이고 데이터 손상은 없다. 복구는 flush 된 마지막 WAL 까지 재생해 일관된 상태로 돌아간다.
  - 위험 구간은 WAL writer 가 wal_writer_delay 밀리초마다 flush 하므로 제한된다. 실제 최대치는 wal_writer_delay 의 3배다. immediate 모드 종료도 crash 와 같아서 미flush 커밋을 잃는다.
  - synchronous_commit 은 트랜잭션마다 고를 수 있어서 동기와 비동기 트랜잭션이 동시에 돈다. 값은 커밋이 시작되는 시점의 설정을 따른다. 이벤트 로깅은 문서가 직접 든 허용 사례이고, 외부 행동이 그 기록에 의존하면 쓰지 말라고 한다.
  - fsync=off 와 다르다. fsync=off 는 서버 전체에 적용되고 OS crash 시 임의로 심한 손상이 날 수 있다. 비동기 커밋은 fsync=off 로 얻는 성능 대부분을 손상 위험 없이 준다. commit_delay 는 동기 방식이라 비동기 커밋 중에는 무시된다. DROP TABLE 과 PREPARE TRANSACTION 은 설정과 무관하게 항상 동기다.
- 설계에 주는 것:
  - 로그 INSERT 트랜잭션에만 SET LOCAL synchronous_commit = off 를 적용한다. 에이전트 서버의 로그 기록 전용 커넥션이나 롤에 ALTER ROLE ... SET 으로 걸 수도 있다. 서버 전체 설정은 건드리지 않는다.
  - 적용 대상은 유실돼도 재생성되거나 부수 효과가 없는 로그로 제한한다. 예는 SSE 청크 이벤트, RAG 검색 trace, 토론 라운드 중간 발언 로그다. 과금·크레딧 차감·최종 결론처럼 외부 행동이 기대는 기록은 같은 DB 에서 동기 커밋 트랜잭션으로 따로 쓴다.
  - 로그 테이블을 내구성 등급으로 나누는 근거가 된다. 이벤트 로그 테이블은 비동기, 감사·결제성 테이블은 동기로 둔다. 한 트랜잭션 안에서 두 등급을 섞지 않는다. 커밋 모드는 트랜잭션 단위라서 섞으면 동기 쪽으로 끌려갈 수 있다(이 추론은 문서 문장에서 도출한 것이고 문서가 직접 말하지는 않는다).
  - 손실 허용 창을 운영 기준으로 적는다. 기본 wal_writer_delay 는 이 문서에 없어서 확인하지 못했다. 설정값의 3배가 최대 유실 구간이므로 그 값을 로그 보증 수준으로 문서화한다. 순서 보장은 있어서 부분 유실은 없고 꼬리만 사라진다. 같은 요청의 로그 중 앞 이벤트는 있고 뒤 이벤트는 없는 상태는 가능하지만 그 반대는 없다.
  - INSERT 를 배치로 묶거나 별도 큐로 보내는 설계와는 선택 관계다. 비동기 커밋만으로 커밋당 flush 대기가 사라지므로, 먼저 이것을 적용해 보고 그래도 부족할 때 배치나 COPY 를 검토한다. 파티션 DROP 은 항상 동기 커밋이라는 점도 보존 정책 운영 때 알아 둔다.
- 스키마 요소: synchronous_commit · wal_writer_delay · fsync · commit_delay
- 주의점: 처리량 향상 수치가 없는 공식 문서라서 얼마나 빨라지는지는 우리 환경에서 직접 재야 한다. 복제본 대기(synchronous_standby_names)와의 상호작용은 이 페이지에서 다루지 않아 확인하지 못했다.

## [C037] tensorzero/tensorzero: PostgreSQL 배치 기록기와 추론 테이블 마이그레이션

- 출처: TensorZero, 2026, https://github.com/tensorzero/tensorzero
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - batching.rs 는 추론 종류별(chat, json, model) 채널 3개와 flush 작업 3개를 따로 둔다. 요청 경로는 try_send 로 채널에 넣기만 하고, 쓰는 일은 백그라운드 작업이 flush_interval_ms 또는 max_rows 에 닿을 때 묶어서 INSERT 한다.
  - write_queue_capacity 를 정하면 채널이 유한해지고, 가득 차면 새 행을 버리며 tracing::error 로 남긴다. 설정하지 않으면 무한 채널이라 안 버리지만 메모리가 늘 수 있다. 주석이 OOM 방지와 데이터 유실을 맞바꾼다고 밝힌다.
  - 종료 처리는 spawn_blocking 으로 쓰기 작업을 띄워 런타임 종료가 끝날 때까지 기다리게 하고, 모든 sender 가 drop 되면 남은 배치를 처리한다. INSERT 실패는 로그만 남기고 재시도하지 않는다(코드의 TODO 가 재시도 여부를 묻는다).
  - chat_inferences, json_inferences, model_inferences 는 created_at 일 단위 RANGE 파티션이고 PK 는 (id, created_at)이다. pg_cron 이 매일 00:05 UTC 에 미래 파티션을 만들고 00:30 UTC 에 보존일 초과 파티션을 지운다. pg_cron 이 없으면 외부에서 돌리도록 안내한다. DEFAULT 파티션은 백필용이다.
- 설계에 주는 것:
  - 쓰기 경로를 분리한다. SSE 응답 중에는 메모리 큐에 넣기만 하고, 백그라운드 작업이 N행 또는 T밀리초마다 멀티 로우 INSERT 로 쓴다. 에이전트 서버의 LLM 호출, RAG, 토론 로그가 요청 지연에 얹히지 않는다.
  - 큐를 유한으로 두고 가득 차면 버릴지 막을지를 정한다. 로그는 버리고 로그를 남기는 쪽이 TensorZero 의 선택이다. 감사용 이벤트(토론 결론 등)는 버리면 안 되므로 별도 큐나 동기 쓰기로 나누는 편이 안전하다. 이 부분은 자료에 없고 조사자의 추정이다.
  - 한 요청과 그 안의 모델 호출을 두 테이블로 나눈다. inferences 는 요청 단위(function_name, variant_name, episode_id, processing_time_ms, ttft_ms, tags)이고 model_inferences 는 호출 단위(inference_id, model_name, model_provider_name, input_tokens, output_tokens, finish_reason, cached)로, 한 요청에 여러 호출(폴백, 재시도)이 붙는다. 우리는 토론 라운드와 페르소나 호출을 호출 단위 행으로 둘 수 있다.
  - 큰 본문(raw_request, raw_response, input, output)은 메타 행과 다른 INSERT 로 쓴다(spawn_flush_task 의 build_meta, build_data 두 쿼리). 조회·집계가 가벼운 메타 테이블과 무거운 본문 저장을 분리하는 근거다. 본문 테이블의 정의는 이번에 읽은 마이그레이션에 없다.
  - created_at 일 단위 RANGE 파티션, PK (id, created_at), 시간순 UUIDv7 id 를 쓰고, 보존은 파티션 DROP 으로 처리한다. 인덱스는 소수로 둔다(episode_id, (function_name, id), tags 의 GIN, (inference_id, id)). 모델 호출 테이블에는 (model_name, model_provider_name, created_at)이 있다.
- 스키마 요소:
  - crates/tensorzero-core/src/db/postgres/migrations/20260116194140_inference_tables.sql: tensorzero.uuid_v7_to_timestamp(p_uuid UUID) RETURNS TIMESTAMPTZ (IMMUTABLE STRICT)
  - tensorzero.chat_inferences PARTITION BY RANGE (created_at): id UUID NOT NULL, function_name TEXT NOT NULL, variant_name TEXT NOT NULL, episode_id UUID NOT NULL, input JSONB NOT NULL, output JSONB NOT NULL, tool_params JSONB NOT NULL, inference_params JSONB NOT NULL, processing_time_ms INTEGER, ttft_ms INTEGER, tags JSONB NOT NULL DEFAULT '{}', extra_body JSONB NOT NULL DEFAULT '[]', dynamic_tools JSONB, dynamic_provider_tools JSONB, allowed_tools JSONB, tool_choice TEXT, parallel_tool_calls BOOLEAN, snapshot_hash BYTEA, created_at TIMESTAMPTZ NOT NULL, PRIMARY KEY (id, created_at)
  - tensorzero.json_inferences PARTITION BY RANGE (created_at): chat_inferences 와 같은 공통 컬럼 + output_schema JSONB NOT NULL, auxiliary_content JSONB NOT NULL, PRIMARY KEY (id, created_at)
  - 인덱스: idx_chat_inferences_function_variant_episode (function_name, variant_name, episode_id), idx_chat_inferences_episode_id (episode_id), idx_chat_inferences_function_id (function_name, id), idx_chat_inferences_tags USING GIN (tags). json_inferences 도 같은 네 개
  - tensorzero.create_partitions('chat_inferences'), tensorzero.drop_old_partitions('chat_inferences', 'inference_retention_days'), pg_cron 작업 tensorzero_create_inference_partitions ('5 0 * * *'), tensorzero_drop_old_inference_partitions ('30 0 * * *')
  - tensorzero.chat_inferences_default, tensorzero.json_inferences_default (PARTITION OF ... DEFAULT)
  - crates/tensorzero-core/src/db/postgres/migrations/20260203185758_model_inferences.sql: tensorzero.model_inferences PARTITION BY RANGE (created_at): id UUID NOT NULL, inference_id UUID NOT NULL, raw_request TEXT NOT NULL, raw_response TEXT NOT NULL, system TEXT, input_messages JSONB NOT NULL, output JSONB NOT NULL, input_tokens INTEGER, output_tokens INTEGER, response_time_ms INTEGER, model_name TEXT NOT NULL, model_provider_name TEXT NOT NULL, ttft_ms INTEGER, cached BOOLEAN NOT NULL DEFAULT false, finish_reason TEXT, snapshot_hash BYTEA, created_at TIMESTAMPTZ NOT NULL, PRIMARY KEY (id, created_at)
  - idx_model_inferences_inference_id (inference_id, id), idx_model_inferences_model_provider (model_name, model_provider_name, created_at), tensorzero.model_inferences_default
  - crates/tensorzero-core/src/db/postgres/batching.rs: PostgresBatchSender, ChannelSender::{Bounded, Unbounded}, BatchWritesConfig(write_queue_capacity, flush_interval_ms, max_rows, max_rows_postgres), spawn_flush_task(build_meta, build_data)
- 주의점: 원본은 Rust 와 tokio 채널 기반이고 FastAPI 에서는 asyncio.Queue 로 옮겨야 한다. 쓰기 실패 재시도와 프로세스 비정상 종료 시 큐 유실은 처리하지 않는다. 채널을 비우는 함수(db/batching.rs 의 process_channel_with_capacity_and_timeout)와 본문을 담는 data 테이블 정의는 읽지 못했다. 파일 3개는 main 브랜치 raw 로 끝까지 읽었다.

## [C038] janbjorge/pgqueuer

- 출처: janbjorge (pgqueuer 저장소), 2026, https://github.com/janbjorge/pgqueuer
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - TimedOverflowBuffer 는 큐가 max_size 에 차거나 timeout(기본 0.1초, 0.8~1.2배 지터)이 지나면 비운다. flush_items 가 실패하면 항목을 큐에 되돌려 넣고 다음 주기에 재시도한다.
  - 종료 시에는 최대 5회 재시도로 마지막 비우기를 하고, 그래도 못 쓴 항목은 unlogged 리스트에 모아 호출자에게 돌려준다.
  - 작업 로그는 상태 전이마다 한 줄씩 쌓는 append-only 표다. log_jobs 는 UNNEST 배열 인자 하나로 CTE 안에서 큐 삭제와 로그 INSERT 를 한 문장에 처리한다.
  - 원본 로그는 aggregated 플래그로 초 단위 통계표에 접고, 로그표와 통계표에는 autovacuum 을 느슨하게(scale_factor 0.95, threshold 1,000,000) 설정하며 UNLOGGED 로 바꿀 수 있다.
- 설계에 주는 것:
  - 로그 쓰기는 요청 경로에서 직접 INSERT 하지 말고 메모리 버퍼에 모은 뒤 배치 INSERT 한다. 크기(예: 수백 건)와 시간(0.1초 안팎, 지터) 두 조건으로 비우고, 실패하면 되돌려 넣어 재시도하며, 종료 시 재시도 횟수와 미기록 건 반환 규칙을 둔다. SSE 스트리밍 중 토큰 단위 이벤트도 이 방식이 맞다.
  - 배치 INSERT 는 executemany 대신 UNNEST($1::bigint[], $2::jsonb[]) 같은 배열 인자 한 문장으로 쓴다. 왕복이 한 번으로 줄고, 한 문장 안에서 상태 변경과 로그 기록을 함께 처리할 수 있다.
  - 상태 전이 로그표는 id bigint identity PK, created timestamptz default now(), 대상 id bigint, status(enum), entrypoint text, traceback jsonb 로 둔다. 우리 쪽은 run_id, persona, round, 단계 이름, 오류 상세를 jsonb 로 두는 식으로 옮긴다.
  - 인덱스는 4개만 둔다. (created) 범위 조회용, (대상 id, created DESC) 이력 조회용, 오류 상태만 건 부분 인덱스 (created DESC) WHERE status='exception', 미집계 행만 건 부분 인덱스 WHERE NOT aggregated. 정상 행은 오류 인덱스에 들어가지 않아 쓰기 비용이 준다.
  - 보존은 파티션이 아니라 집계 방식이다. 원본 로그를 초 단위 (entrypoint, priority, status) 버킷으로 접어 통계표(unique 인덱스 + created 인덱스)에 넣는다. 로그표에는 autovacuum 임계를 크게 잡고 필요하면 UNLOGGED 로 둔다. 우리 요구에는 파티션 후 DROP 방식을 별도로 검토해야 한다.
- 스키마 요소:
  - pgqueuer/domain/schema/queue_log.py: queue_log_table (settings.queue_table_log)
  - id bigint NOT NULL identity PRIMARY KEY
  - created timestamptz NOT NULL DEFAULT now()
  - job_id bigint NOT NULL
  - status {queue_status_type} NOT NULL
  - priority integer NOT NULL
  - entrypoint text NOT NULL
  - traceback jsonb
  - aggregated boolean DEFAULT false
  - index {log}_not_aggregated USING btree ((1)) WHERE (NOT aggregated)
  - index {log}_created USING btree (created)
  - index {log}_status USING btree (created DESC) WHERE (status = 'exception'::{status})
  - index {log}_job_id_status USING btree (job_id, created DESC)
  - pgqueuer/domain/schema/statistics.py: statistics_table (settings.statistics_table)
  - id bigint serial PRIMARY KEY; created timestamptz NOT NULL DEFAULT date_trunc('sec', now()); count bigint NOT NULL; priority integer NOT NULL; status {queue_status_type} NOT NULL; entrypoint text NOT NULL
  - unique index {statistics}_unique_count (priority, date_trunc('sec', timezone('UTC', created)), status, entrypoint)
  - index {statistics}_created USING btree (created)
  - pgqueuer/adapters/persistence/qb.py LOG_AUTOVACUUM: autovacuum_vacuum_scale_factor 0.95, autovacuum_vacuum_threshold 1000000, autovacuum_analyze_scale_factor 0.05, autovacuum_analyze_threshold 10000
  - pgqueuer/core/buffers.py: TimedOverflowBuffer(max_size, timeout=0.1s, unwritten), JobStatusLogBuffer, HeartbeatBuffer
  - pgqueuer/adapters/persistence/qb.py: build_log_job_query (UNNEST 배열, CTE deleted/held/requested/merged), build_aggregate_log_data_to_statistics_query, build_job_log_history_query
- 주의점: 작업 큐의 상태 전이 로그라서 LLM 호출, 토큰, 지연 같은 컬럼과 파티션 구성은 없다. 버퍼는 프로세스 메모리 안에서만 보장돼 서버가 비정상 종료하면 미기록분이 사라진다. 스키마 파일은 열었지만 ddl 렌더링(schema_ddl.py)은 일부만 읽었다.

## [C039] procrastinate-org/procrastinate (schema.sql, queries.sql, worker.py)

- 출처: procrastinate-org, 2026, https://github.com/procrastinate-org/procrastinate
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 작업 상태는 procrastinate_jobs 한 행을 UPDATE 로 바꾸고, 상태 변화 이력은 procrastinate_events(id, job_id, type, at)에 INSERT 만 한다. 이벤트는 앱 코드가 아니라 DB 트리거(procrastinate_trigger_function_status_events_insert_v1/update_v1)가 OLD.status→NEW.status 전이를 보고 기록한다.
  - 이벤트 type 은 enum(deferred, started, deferred_for_retry, failed, succeeded, cancelled, abort_requested, aborted, scheduled, retried) 10종이다. 상태 전이가 아닌 'scheduled'는 at 에 NEW.scheduled_at 을 넣어 예정 시각을 기록한다.
  - 인덱스는 procrastinate_events(job_id) 하나뿐이다. 부분 인덱스(priority desc,id asc WHERE status='todo'; worker_id WHERE status='doing')와 부분 유니크 인덱스(lock WHERE status='doing')로 현재 상태 조회를 빠르게 한다. 파티션은 없다.
  - 보존은 queries.sql 의 삭제 쿼리가 한다. 종료 상태이고 마지막 이벤트가 nb_hours 보다 오래된 job 만 지우며, events 는 job_id FK 의 ON DELETE CASCADE 로 함께 지워진다. 주석에 'job 을 먼저 거른 뒤 events 를 읽어라, 전부 조인하면 훨씬 느리다'고 적혀 있다.
- 설계에 주는 것:
  - 상태가 바뀌는 대상(토론 세션, 문서 적재 작업)은 현재 상태 테이블 1개와 append-only 이벤트 테이블 1개로 나눈다. 이벤트 컬럼은 id bigserial, 대상 id FK, type enum, at timestamptz DEFAULT now() 정도로 최소화할 수 있다.
  - 이벤트 기록을 트리거로 DB 안에 두면 상태 UPDATE 와 이벤트 INSERT 가 같은 트랜잭션에서 일어나 누락이 없다. 라운드·페르소나 단계 전이 로그에 같은 방식을 쓸 수 있다.
  - 이벤트 type 은 PostgreSQL enum 이나 CHECK 로 닫힌 집합을 둔다. 다만 enum 값 추가에 마이그레이션이 필요하므로 LLM 호출·SSE 토큰 같은 열린 이벤트는 text 로 두는 편이 낫다(자료에 없는 판단, 추정).
  - 현재 상태 조회용 인덱스는 전체가 아니라 부분 인덱스(WHERE status='todo' 등)로 만든다. 이벤트 테이블은 FK 인덱스 하나로 시작해도 된다.
  - 보존은 부모 행 삭제 + ON DELETE CASCADE 로 한다. 이 자료는 파티션을 쓰지 않으므로, 이벤트 양이 큰 우리 로그는 시간 파티션 DROP 을 별도로 검토해야 한다.
- 스키마 요소:
  - procrastinate/sql/schema.sql: procrastinate_events(id bigserial PRIMARY KEY, job_id bigint NOT NULL REFERENCES procrastinate_jobs ON DELETE CASCADE, type procrastinate_job_event_type, at timestamp with time zone DEFAULT NOW() NULL)
  - procrastinate/sql/schema.sql: INDEX procrastinate_events_job_id_fkey_v1 ON procrastinate_events(job_id)
  - procrastinate/sql/schema.sql: procrastinate_jobs(id bigserial, queue_name varchar(128), task_name varchar(128), priority integer, lock text, lock_mode, queueing_lock text, args jsonb DEFAULT '{}', status procrastinate_job_status, scheduled_at timestamptz, attempts integer, abort_requested boolean, worker_id bigint REFERENCES procrastinate_workers(id) ON DELETE SET NULL)
  - procrastinate/sql/schema.sql: procrastinate_workers(id bigint GENERATED ALWAYS AS IDENTITY, last_heartbeat timestamptz DEFAULT NOW()) + INDEX idx_procrastinate_workers_last_heartbeat
  - procrastinate/sql/schema.sql: procrastinate_periodic_defers(job_id FK, task_name, defer_timestamp bigint, periodic_id, UNIQUE(task_name, periodic_id, defer_timestamp))
  - procrastinate/sql/schema.sql: procrastinate_jobs_priority_idx_v1 (priority desc, id asc) WHERE status='todo'; procrastinate_jobs_lock_idx_v1 UNIQUE (lock) WHERE status='doing'; procrastinate_jobs_queueing_lock_idx_v1 UNIQUE (queueing_lock) WHERE status='todo'
  - procrastinate/sql/schema.sql: triggers procrastinate_trigger_status_events_insert_v1, procrastinate_trigger_status_events_update_v1, procrastinate_trigger_scheduled_events_v1, procrastinate_trigger_abort_requested_events_v1, procrastinate_trigger_delete_jobs_v1
  - procrastinate/sql/queries.sql: 종료 상태 job 삭제 쿼리(nb_hours, procrastinate_events 의 at 기준 NOT EXISTS)
- 주의점: 이 저장소는 로그 시스템이 아니라 작업 큐라 events 에 payload·에러 메시지·토큰 수 컬럼이 없고, 파티션과 대량 쓰기 최적화도 없다. 아웃박스(업무 트랜잭션 안 job 등록) 구조는 schema.sql 에서 직접 확인했지만 worker.py 는 훑는 수준이라 세부 동작은 확인하지 못했다.

## [C040] langfuse/langfuse-python: SDK 쪽 배치와 flush (span_processor.py, score_consumer.py)

- 출처: Langfuse, 2026, https://github.com/langfuse/langfuse-python
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - LangfuseSpanProcessor 는 OpenTelemetry BatchSpanProcessor 를 상속한다. flush_at 은 max_export_batch_size 로, flush_interval(초)은 schedule_delay_millis(밀리초)로 넘기고, 환경변수 LANGFUSE_FLUSH_AT·LANGFUSE_FLUSH_INTERVAL 로도 정한다. 내보내기는 OTLP HTTP 이고 기본 gzip 압축이다. (span_processor.py:130-234)
  - ScoreConsumer 는 별도 스레드가 queue.Queue 에서 꺼내 POST /api/public/scores 로 보낸다. 기본값은 flush_at 15건, flush_interval 1초, max_retries 3이다. 건수가 차거나 시간이 지나면 보낸다. (score_consumer.py:88-90, 107-113)
  - 배치에 바이트 상한이 있다. 서버 본문 한도 1MiB 에 맞춰 기본 1,000,000바이트로 두고, 환경변수로 더 크게 줘도 그 값으로 자른다. 상한에 걸려 못 담은 항목은 다음 배치의 첫 항목이 된다. (score_consumer.py:24-38, 91-92)
  - 재시도는 전송 오류, 상태코드 5xx, 429 에서만 하고 나머지는 포기한다. 전송이 성공한 뒤에야 task_done 으로 큐 항목을 확정한다. 스팬은 on_end 에서 should_export_span 필터로 걸러 보낼지 정한다. (score_consumer.py:43-51, 211-213)
- 설계에 주는 것:
  - 쓰기 방식: 요청 처리 중에는 메모리 큐에 넣기만 하고, 백그라운드 워커가 N건 또는 T초마다 한 번에 INSERT 한다. 시작값으로 15건·1초가 쓰인 선례가 있다. SSE 응답 경로가 로그 INSERT 를 기다리지 않게 된다.
  - 배치는 건수와 바이트 둘 다 상한을 둔다. LLM 프롬프트·응답 본문은 한 행이 커서 건수만으로는 한 번의 쓰기 크기가 안 잡힌다. 큰 본문은 별도 컬럼이나 테이블로 뺀다.
  - 재시도할 오류와 포기할 오류를 구분하고(5xx·429·연결 오류만 재시도), 최대 3회로 제한한다. 로그 쓰기가 끝내 실패해도 요청은 실패시키지 않는다.
  - 로그 행에 export 여부를 정하는 필터를 둔다. 필터가 던져도 스팬은 버려질 뿐 요청은 영향이 없다. 우리도 기록 대상 종류를 설정으로 거를 수 있게 하는 편이 낫다. 큐에 한도가 있어 가득 차면 버릴지 막을지 정해야 한다(이 파일들에서는 확인하지 못함).
  - 종료 시 flush 가 필요하다. 큐가 남은 채 프로세스가 내려가면 유실되므로, 배치 워커는 종료 신호에서 큐를 비운 뒤 끝나게 한다. 유실 허용 범위(최대 flush_interval 만큼)를 설계 문서에 적는다.
- 스키마 요소:
  - langfuse/_client/span_processor.py: class LangfuseSpanProcessor(BatchSpanProcessor), 인자 timeout, flush_at, flush_interval, should_export_span, span_exporter
  - span_processor.py: max_export_batch_size=flush_at, schedule_delay_millis=flush_interval*1000, export_timeout_millis=timeout*1000
  - span_processor.py: LANGFUSE_FLUSH_AT, LANGFUSE_FLUSH_INTERVAL, LANGFUSE_OTEL_MAX_BATCH_SIZE_BYTES, LANGFUSE_OTEL_COMPRESSION
  - langfuse/_task_manager/score_consumer.py: class ScoreConsumer(threading.Thread), 인자 score_queue, flush_at(기본 15), flush_interval(기본 1), max_retries(기본 3)
  - score_consumer.py: _SCORES_BODY_LIMIT_BYTES = 1_000_000, MAX_BATCH_SIZE_BYTES, LANGFUSE_MAX_BATCH_SIZE_BYTES
  - score_consumer.py: POST /api/public/scores, CreateScoresRequest
- 주의점: 이 저장소는 클라이언트라 DB 테이블·컬럼·인덱스·파티션 정의가 없다. 스키마는 서버 저장소 langfuse/langfuse 를 따로 봐야 한다. 코드는 HTTP 로 보내는 구조라 우리처럼 같은 프로세스에서 PostgreSQL 로 직접 쓰는 경우는 큐와 배치 패턴만 옮길 수 있다. 큐 최대 크기와 가득 찼을 때 동작, 종료 시 flush 는 읽은 두 파일에서 확인하지 못했다.

## [C041] Chainlit/chainlit asyncpg 데이터 계층과 chainlit-datalayer 마이그레이션

- 출처: Chainlit, 2025, https://github.com/Chainlit/chainlit
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 대화 로그를 Step 한 테이블에 넣는다. type 은 ENUM StepType 10종(assistant_message, embedding, llm, retrieval, rerank, run, system_message, tool, undefined, user_message)이고, parentId 자기참조 FK(ON DELETE CASCADE)로 실행 트리를 만든다. threadId 는 Thread FK 다.
  - 쓰기는 asyncpg 풀(create_pool)에서 단건 INSERT ... ON CONFLICT (id) DO UPDATE 로 한다. create_step 과 update_step 이 같은 upsert 이고, 이미 있는 값은 COALESCE/NULLIF 로 보존하며 startTime 은 LEAST, endTime 은 COALESCE 로 갱신한다. 스트리밍 중 같은 id 로 반복 쓰기가 가능한 구조다.
  - queue_until_user_message 데코레이터는 첫 사용자 메시지 전까지 호출을 deque 에 쌓았다가 이후 실행한다. 배치 쓰기가 아니라 빈 대화 스레드를 DB 에 만들지 않으려는 지연이다. 호출 수 제한이나 배치 INSERT 는 없다.
  - Step 인덱스는 단일 컬럼 7개(createdAt, endTime, parentId, startTime, threadId, type, name)와 복합 1개(threadId, startTime, endTime)다. 파티션은 없고, 가변 정보는 metadata JSONB(NOT NULL)에, input/output 은 TEXT 에 둔다.
- 설계에 주는 것:
  - 실행 단위 한 테이블(step)에 type enum(llm, retrieval, rerank, embedding, tool, run 등)과 parent_id 자기참조를 두면 LLM 호출, RAG 검색, 토론 라운드를 한 트리로 묶을 수 있다. 토론은 run(검토) > 라운드 > 페르소나 llm 호출로 매핑한다.
  - 스트리밍 응답은 같은 step id 로 시작 시 INSERT, 종료 시 UPDATE 하는 upsert(ON CONFLICT (id))로 처리하고, output 이 빈 문자열이면 기존 값을 유지하게 NULLIF 를 쓴다. 중간 청크마다 쓰지 말고 시작과 종료 두 번이 안전하다.
  - start_time, end_time 을 분리하고 (thread_id, start_time, end_time) 복합 인덱스를 둔다. 지연 시간 계산과 한 대화의 시간순 조회에 쓴다.
  - 자료가 반면교사인 점. 파티션, 보존 기간, 토큰 수, 비용, 모델명 전용 컬럼이 없고 전부 metadata JSONB 에 들어간다. 우리는 토큰 수, 모델명, 지연 ms, 상태를 일반 컬럼으로 빼야 집계가 된다. 또 Step 의 FK ON DELETE CASCADE 는 로그를 삭제 연쇄에 묶으므로 로그 테이블에는 쓰지 않는 편이 낫다.
  - 쓰기 지연은 요청 경로 밖(큐나 백그라운드 태스크)에서 하고, 쓰기 실패가 응답을 막지 않게 한다. 이 자료의 지연은 첫 메시지 전까지만 미루는 것이라 그대로 쓰지는 못한다.
- 스키마 요소:
  - backend/chainlit/data/chainlit_data_layer.py: asyncpg.create_pool(self.database_url)
  - backend/chainlit/data/chainlit_data_layer.py: create_step / update_step: INSERT INTO "Step" ... ON CONFLICT (id) DO UPDATE SET (COALESCE, NULLIF, LEAST)
  - backend/chainlit/data/utils.py: queue_until_user_message() 데코레이터, context.session.thread_queues (deque)
  - prisma/migrations/20250103173917_init_data_layer/migration.sql: CREATE TYPE "StepType" AS ENUM ('assistant_message','embedding','llm','retrieval','rerank','run','system_message','tool','undefined','user_message')
  - migration.sql: "Step"(id TEXT PK DEFAULT gen_random_uuid(), createdAt/updatedAt TIMESTAMP(3), parentId TEXT, threadId TEXT, input TEXT, metadata JSONB NOT NULL, name TEXT, output TEXT, type StepType NOT NULL, showInput TEXT DEFAULT 'json', isError BOOLEAN DEFAULT false, startTime TIMESTAMP(3) NOT NULL, endTime TIMESTAMP(3) NOT NULL)
  - migration.sql: "Thread"(id, createdAt, updatedAt, deletedAt, name, metadata JSONB NOT NULL, userId)
  - migration.sql: "User"(id, metadata JSONB, identifier TEXT UNIQUE), "Feedback"(stepId, name, value DOUBLE PRECISION, comment), "Element"(threadId, stepId, metadata JSONB, mime, name, objectKey, url, props JSONB)
  - migration.sql: INDEX Step_createdAt, Step_endTime, Step_parentId, Step_startTime, Step_threadId, Step_type, Step_name, Step_threadId_startTime_endTime_idx(threadId, startTime, endTime)
  - migration.sql: FK Step_parentId_fkey -> Step(id) ON DELETE CASCADE; Step_threadId_fkey -> Thread(id) ON DELETE CASCADE; Feedback_stepId_fkey ON DELETE SET NULL; Thread_userId_fkey ON DELETE SET NULL
- 주의점: 대화 UI 저장용 스키마라 토큰, 비용, 모델명, 보존, 파티션이 없고 시각 컬럼은 TIMESTAMP(3) 로 시간대가 없다. 쓰기도 단건 upsert 이고 배치나 비동기 큐는 없어서 고빈도 로그에는 그대로 못 쓴다. 코드는 main 브랜치 raw 파일을 읽었고 일부 구간(스레드 조회 등)은 훑지 않았다.
