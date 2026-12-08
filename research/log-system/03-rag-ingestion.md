# RAG 검색과 적재 기록: 조사 기록

종류별 건수: 논문 6건 · 글 18건 · 코드 저장소 6건 (합계 30건)

## [P013] Ragas: Automated Evaluation of Retrieval Augmented Generation

- 출처: Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert (Exploding Gradients, Cardiff University, AMPLYFI), 2023, https://arxiv.org/abs/2309.15217
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 정답 없이 RAG를 재는 세 지표를 제안한다. 충실도(답변 주장이 컨텍스트에서 추론 가능한 비율 F=|V|/|S|), 답변 관련성(답변에서 생성한 질문 n개와 원 질문의 임베딩 코사인 평균), 컨텍스트 관련성(핵심 문장 수/컨텍스트 전체 문장 수).
  - 입력은 질문 q, 가져온 컨텍스트 c(q), 생성 답변 a_s(q) 세 가지뿐이다. 모든 프롬프트는 gpt-3.5-turbo-16k, 임베딩은 text-embedding-ada-002로 평가했다.
  - WikiEval(위키 50쪽, 사람 주석 2명, 일치율 충실도·컨텍스트 약 95%, 답변 관련성 약 90%)에서 사람과의 일치 정확도는 Ragas 0.95/0.78/0.70(충실도/답변/컨텍스트), GPT Score 0.72/0.52/0.63, GPT Ranking 0.54/0.40/0.52였다.
  - 컨텍스트 관련성이 가장 어렵다. 긴 컨텍스트에서 핵심 문장 선별이 약했다. 컨텍스트가 길면 중간 정보 활용이 떨어진다는 Liu 2023도 인용한다.
- 설계에 주는 것:
  - RAG 호출 1건당 질문·가져온 컨텍스트·최종 답변 세 값을 같은 행(또는 같은 request_id로 묶인 행)에 남긴다. 사후 평가에 필요한 최소 필드다. 평가는 비동기 배치로 돌릴 수 있어 쓰기 경로에 넣지 않는다.
  - 컨텍스트는 문장·청크 단위로 복원 가능해야 한다. 컨텍스트 관련성이 문장 수 비율이므로 청크 id 배열과 순서(rank), 본문 스냅샷(text 또는 해시+원문 참조)을 저장한다. 청크가 나중에 갱신돼도 당시 컨텍스트를 재현할 수 있다.
  - 평가 결과는 원본 로그와 분리된 별도 테이블로 둔다(예: rag_eval: request_id, metric, score real, judge_model, prompt_version, evaluated_at). 심판 모델과 프롬프트가 바뀌면 점수가 달라지므로 버전 컬럼이 필요하다.
  - 토론 3라운드처럼 한 질문에 답변이 여러 개이면 각 최종 결론 단위로 (question, context, answer) 트리플을 식별할 수 있게 debate_run_id와 round 컬럼을 둔다. 이 논문은 단일 답변만 다루므로 이 부분은 자료에 없고 추론이다.
  - 원문 텍스트는 크므로 질의·답변·컨텍스트는 text 또는 jsonb로 두고 request_id, 시각 인덱스와 월 단위 파티션으로 보존기간을 관리한다. 평가용 표본 추출을 위해 created_at 범위 조회가 빠르면 된다. 이 항목은 논문 근거가 아니라 설계 판단이다.
- 스키마 요소: question q · context c(q) · answer a_s(q) · statements S(a_s(q)) · verdict V (Yes/No) · Faithfulness F · Answer relevance AR · Context relevance CR · WikiEval
- 주의점: 이 논문은 로그 저장 스키마를 정의하지 않고 평가 지표만 다루므로, 필드 요구는 지표 입력에서 거꾸로 유추한 것이다. 단일 턴 QA(위키 50건)만 실험했고 다중 페르소나 토론·SSE 스트리밍·토큰/지연 같은 운영 지표는 다루지 않는다.

## [P014] ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems

- 출처: Saad-Falcon, Khattab, Potts, Zaharia (Stanford, Databricks, UC Berkeley), 2023 (v2 2024), https://arxiv.org/abs/2311.09476
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - RAG 평가를 context relevance(검색 문맥이 질문에 맞는가), answer faithfulness(답이 문맥에 근거하는가), answer relevance(답이 질문에 맞는가) 세 축으로 나눠 query-document-answer 삼조(triple) 단위로 판정한다.
  - LLM 판정기(DeBERTa-v3-Large, 304M)가 라벨 없는 대량 triple을 판정하고, 사람이 라벨한 검증 세트 약 150~300건으로 prediction-powered inference(PPI)의 rectifier를 학습해 95% 신뢰구간을 낸다. 시스템 순위는 구간 중앙값으로 매긴다.
  - 사람 라벨은 소량(150건 이상)이면 되고, 판정은 시스템 단위 평균 점수에 신뢰구간을 붙이는 방식이다. 합성 질의 생성에는 FLAN-T5 XXL, 비교 기준선으로 gpt-3.5-turbo-16k와 RAGAS 0.0.18을 썼다.
  - 한계: 전문 분야는 도메인 전문가 라벨러가 필요하고, 생성·미세조정에 약 32GB GPU가 필요하며, 실험은 영어 데이터뿐이다.
- 설계에 주는 것:
  - 평가 결과 테이블에 judge_type(model/human/synthetic)과 judge_model·judge_version 컬럼을 두고, 같은 triple에 대해 판정자별로 여러 행을 허용한다. PPI는 같은 항목의 모델 판정과 사람 판정을 짝지어야 하므로 (target_id, metric, judge_id) 복합 유일키가 필요하다.
  - RAG 한 건을 query, 검색된 contexts(청크 id 배열), answer로 묶는 triple 키(request_id)를 로그에 남기고, 평가 행은 이 키를 참조한다. 청크 id와 점수는 별도 retrieval 로그 테이블에 두어 context relevance를 청크 단위로 붙일 수 있게 한다.
  - metric은 context_relevance, answer_faithfulness, answer_relevance 세 값을 enum 또는 text로 두고 score는 이진(boolean/smallint)과 실수를 모두 담을 수 있게 numeric으로 둔다. 논문 판정이 이진 라벨 평균이라 평균은 집계 쿼리로 얻는다.
  - 시스템 단위 집계 테이블(eval_run_summary)에 run_id, metric, ci_lower, ci_upper, alpha(0.05), n_labeled, n_unlabeled를 둔다. 사람 라벨 건수와 판정 건수를 함께 남겨야 신뢰구간을 재계산할 수 있다.
  - 사람 라벨 검증 세트는 원본 로그와 분리된 human_label 테이블로 두고 보존 기간을 길게 잡는다. 라벨러 id, 라벨 시각, 라벨 기준 버전을 남긴다. 판정 대상 로그는 파티션으로 지우더라도 라벨된 triple의 본문 스냅샷은 남겨야 재판정이 된다.
- 스키마 요소: context relevance · answer faithfulness · answer relevance · query-document-answer triple · human preference validation set · rectifier function · alpha (95%)
- 주의점: 논문은 DB 스키마를 제시하지 않고 평가 방법론만 다루므로 컬럼 제안은 방법론에서 추론한 것이다. 실험은 영어 데이터와 단일 턴 QA 중심이라 한국어 다중 페르소나 토론 로그에는 그대로 옮기기 어렵다.

## [P015] RAGChecker: A Fine-grained Framework for Diagnosing Retrieval-Augmented Generation

- 출처: Dongyu Ru 외 (Amazon AWS AI, 상하이교통대, 웨스트레이크대), 2024, https://arxiv.org/abs/2408.08067
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 입력은 질의 q, 문서 D, 정답 gt의 튜플이고, 파이프라인은 retriever R이 top-k 청크를 내고 generator G가 응답 m을 만든다. 평가는 텍스트를 claim으로 분해하는 extractor와 claim이 참조 텍스트에 함의되는지 판정하는 checker 두 부품으로 한다. 구현은 Llama3-70B 기반 RefChecker다.
  - 검색 쪽 지표는 claim recall(정답 claim 중 검색된 청크가 덮는 비율)과 context precision(관련 청크 수/k)이다. 정밀도는 청크 단위로 잰다. 청크 하나에 관련 claim과 무관한 내용이 섞이기 때문이다.
  - 생성 쪽 지표는 6개다. faithfulness, relevant noise sensitivity, irrelevant noise sensitivity, hallucination, self-knowledge, context utilization이다. 틀린 claim이 관련 청크, 무관 청크, 어느 청크에도 없는 곳 중 어디서 왔는지로 오류 원인을 가른다.
  - 메타 평가는 280쌍 응답으로 했고 RAGChecker의 인간 선호 상관은 Pearson 61.93(전체 평가), 최강 기준선 RAGAS는 48.31, 사람끼리는 70.09였다. 벤치마크는 10개 도메인 4,162 질의, 8개 RAG 시스템을 평가했다.
- 설계에 주는 것:
  - 검색 단위와 답변 단위를 별 테이블로 둔다. 예를 들어 retrieval_chunks(요청 id, 순위, 청크 id, 점수, 선택된 k)와 answer_claims(요청 id, claim 순번, 텍스트)로 나누고, 요청 id로 묶는다. 이는 논문 구조에서 추론한 설계이고 논문이 스키마를 준 것은 아니다.
  - claim과 청크의 판정 결과는 연결 테이블 claim_support(claim id, 청크 id, 함의 여부 entailed/neutral/contradiction)로 둔다. 이 한 테이블에서 faithfulness, hallucination(어떤 청크에도 함의되지 않은 claim 비율), 노이즈 민감도를 SQL 집계로 낼 수 있다. 논문 한계절이 neutral과 contradiction의 구분을 못 했다고 하므로 3값 enum으로 저장해 두는 편이 낫다.
  - 청크 행에 relevant 여부를 따로 저장할 수 있게 boolean(nullable)을 둔다. context precision이 청크 단위 관련성에 기대기 때문이다. 정답 데이터가 없는 운영 로그에서는 null이고 오프라인 평가 때 채운다.
  - 평가 결과(claim 추출과 판정)는 요청 로그와 분리한 후행 쓰기 테이블로 둔다. 판정자가 LLM이라 비동기 배치로 채워진다. 판정 모델명과 버전 컬럼을 같이 둬야 점수가 재현된다.
  - 토론 3라운드 로그에도 같은 구조를 쓸 수 있다. 페이지 응답 하나를 claim으로 쪼개 어느 청크 또는 어느 페르소나 발언에 근거하는지 연결하는 방식이다. 다만 이것은 논문이 다루지 않은 확장 추정이다.
- 스키마 요소: query q · documents D · ground-truth answer gt · chunk_j · response m · claim c_i · claim recall · context precision · r-chunk · irr-chunk · faithfulness · relevant noise sensitivity · irrelevant noise sensitivity · hallucination · self-knowledge · context utilization · Entailment / Neutral / Contradiction
- 주의점: 논문은 평가 지표 프레임워크이고 로그 테이블 스키마나 저장, 인덱스, 보존 방식은 다루지 않으므로 설계 시사점은 지표 정의에서 추론한 것이다. 정답 gt와 영어 벤치마크를 전제하며, 운영 환경에는 정답이 없고 한국어라서 claim 판정 품질을 따로 확인해야 한다.

## [P016] Seven Failure Points When Engineering a Retrieval Augmented Generation System

- 출처: Barnett, Kurniawan, Thudumu, Brannelly, Abdelrazek (Deakin University, Applied AI Institute), 2024, https://arxiv.org/abs/2401.05856
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 세 사례(Cognitive Reviewer, AI Tutor, BioASQ 질의응답)에서 RAG 실패 지점 7개를 뽑았다: FP1 내용 없음, FP2 상위 순위 놓침, FP3 컨텍스트 미포함(통합 전략 한계), FP4 추출 실패, FP5 형식 오류, FP6 구체성 부적절, FP7 불완전 답변.
  - BioASQ 실험은 문서 4017개, 질문 1000개를 색인해 돌렸다. OpenEvals로 평가하고 40건과 부정확 판정 전부를 사람이 수동 검토했다. 자동 평가가 사람보다 비관적이었다.
  - 교훈 표: 컨텍스트 8K가 4K보다 정확했다. 파일명과 청크 번호를 컨텍스트에 넣으면 검색과 추출이 나아졌다. 시맨틱 캐시는 비용과 지연을 줄인다.
  - 시스템은 런타임에 알 수 없는 입력을 받으므로 지속적 보정과 모니터링이 필요하고, 성능 특성은 런타임에서만 측정된다. 논문은 로그 스키마를 제시하지 않는다.
- 설계에 주는 것:
  - 검색 로그에 실패 단계를 구분할 컬럼을 둔다. 예: 후보 전체 순위, top-K 컷오프, 컨텍스트에 실제 포함된 청크 id 집합을 따로 저장한다. 그래야 FP2(순위 밖)와 FP3(컨텍스트 미포함)를 구분해 집계할 수 있다.
  - retrieval 로그를 청크 단위 자식 테이블(query_id, chunk_id, rank, score, in_context boolean)로 분리한다. 인덱스는 (query_id, rank)와 (chunk_id)에 둔다.
  - FP1 판별을 위해 검색 최고 점수, 'I don't know' 응답 여부를 기록한다. 응답 형식 요청과 실제 형식 준수 여부(FP5)는 평가 결과 컬럼으로 남긴다.
  - RAG 설정(chunk size, embedding model, chunking/retrieval/consolidation strategy, context size, prompt 버전)을 요청마다 jsonb 스냅샷이나 config_version 외래키로 남긴다. 설정 변경 전후 비교가 가능하다.
  - 답변 품질 판정(자동 평가 점수, 사람 검토 여부, 실패 유형 FP1~7 라벨)을 별도 evaluation 테이블에 두고 요청 id로 연결한다. 자동 평가가 틀릴 수 있으니 판정자(auto/human)를 구분한다.
- 스키마 요소: FP1 Missing Content · FP2 Missed the Top Ranked Documents · FP3 Not in Context - Consolidation strategy Limitations · FP4 Not Extracted · FP5 Wrong Format · FP6 Incorrect Specificity · FP7 Incomplete
- 주의점: 논문은 실패 분류와 사례 경험을 다루고 로그 테이블이나 필드 스키마는 제시하지 않는다. 위 설계 함의는 실패 분류에서 내가 추론한 것이다. 다중 페르소나 토론과 SSE 스트리밍은 다루지 않는다.

## [P017] Evaluation of Retrieval-Augmented Generation: A Survey

- 출처: Hao Yu, Aoran Gan, Kai Zhang, Shiwei Tong, Qi Liu, Zhaofeng Liu (Tencent, McGill, USTC), 2024, https://arxiv.org/abs/2405.07437
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - RAG를 검색(Retrieval)과 생성(Generation) 두 부분으로 나누고, 평가를 쌍 관계로 정의한다. 검색은 Relevance(문서↔질의)와 Accuracy(문서↔후보 문서), 생성은 Relevance(응답↔질의), Faithfulness(응답↔관련 문서), Correctness(응답↔정답 예시)이다. 이를 Auepora라 부른다.
  - Table 1은 2023.07~2024.06의 프레임워크 약 15개(TruEra RAG Triad, LangChain Bench., Databricks Eval, RAGAs, RECALL, ARES, RGB, MultiHop-RAG, CRUD-RAG, MedRAG, FeB4RAG, CDQA, DomainRAG, ReEval, FiD-Light 등)를 대상·지표별로 정리한다. 지표 입력은 정답 문서와 정답 응답이 필요한 쪽(MAP, MRR, Hit@K, F1, ROUGE, BLEU)과, 정답 없이 LLM 판정으로 되는 쪽(RAGAs, TruEra, ARES)으로 갈린다.
  - 추가 요구사항으로 Latency, Diversity, Noise Robustness, Negative Rejection, Counterfactual Robustness를 든다. 지연은 FiD-Light와 LangChain Bench.의 Execution Time처럼 일부만 측정한다. 대부분의 지표는 질의, 검색 문서, 생성 응답, 정답의 4가지 입력으로 계산된다.
  - 논의 절은 중간 산출물(검색 문서)과 최종 응답 사이의 관계 분석이 더 필요하다고 한다. LLM-as-a-Judge는 사람 판단과의 정렬, 채점 척도, 프롬프트가 표준화되지 않았고 자원이 많이 든다고 한다. 실측 성능 수치는 없는 서베이이다.
- 설계에 주는 것:
  - RAG 검색 로그는 요청 단위 행(질의 원문, 질의 임베딩 모델명)과 결과 단위 행(request_id, rank, chunk_id, score, retriever 종류 dense/sparse/rerank)으로 나눈다. Recall@k, MRR, MAP, Hit@K는 순위와 점수가 있어야 사후 계산되므로 rank를 정수 컬럼으로 저장한다.
  - 생성 로그에는 응답 본문과 함께 그 응답에 실제로 들어간 컨텍스트 chunk_id 목록을 같은 request_id로 묶어 둔다. Faithfulness, Context Relevance, Groundedness는 질의, 컨텍스트, 응답 세 가지가 한 쌍으로 있어야 LLM 판정이 되기 때문이다. 큰 본문은 별도 테이블이나 TOAST 되는 text 컬럼에 둔다.
  - 정답 의존 지표(Correctness, F1, ROUGE)를 쓰려면 정답 응답과 정답 문서 id를 담는 평가용 데이터셋 테이블(dataset_id, query, gt_answer, gt_chunk_ids jsonb)을 운영 로그와 분리한다. 평가 결과도 별도 eval_result(request_id, metric, value, judge_model, judge_prompt_version)로 두고 운영 로그는 불변으로 둔다.
  - LLM 판정 점수는 판정 모델과 프롬프트 버전에 따라 달라지므로(논문이 표준화 부재를 지적) judge_model, judge_prompt_version, 원점수 척도를 컬럼으로 남긴다. 재채점할 수 있게 append-only로 쌓는다.
  - Latency는 단계별로 따로 잰다. 검색, 재순위, 생성 구간의 시작과 끝 시각 또는 소요 ms를 span 형태 컬럼으로 두고 requested_at으로 파티션한다. 3라운드 토론 로그에는 round, persona 컬럼과 라운드별 검색 결과 연결 키를 추가한다. 이 논문에는 토론 구조가 없어 이 부분은 우리 설계로 확장한 것이다.
- 스키마 요소: Context Relevance · Answer Relevance · Groundedness · Faithfulness · Correctness · Execution Time · Recall@k · MRR · MAP · Hit@K · Misleading Rate · Mistake Reappearance Rate · Error Detection Rate · Latency · Diversity · Noise Robustness · Negative Rejection · Counterfactual Robustness
- 주의점: 테이블이나 컬럼 설계를 다루는 글이 아니라 평가 지표의 입력 데이터를 간접으로 알려 주는 서베이이다. 컬럼 제안은 지표 정의에서 추론한 것이다. 위 스키마 요소는 로그 필드가 아니라 평가 지표 이름이다. 또 2024.06까지의 프레임워크만 다루고 다중 에이전트 토론이나 SSE 스트리밍은 다루지 않는다.

## [P018] Retrieval Augmented Generation Evaluation in the Era of Large Language Models: A Comprehensive Survey

- 출처: Aoran Gan, Hao Yu, Kai Zhang 외 (USTC, McGill, Tencent, iFLYTEK), 2025, https://arxiv.org/abs/2504.14891
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - RAG 평가는 검색(Relevance·Comprehensiveness·Correctness)과 생성(Relevance·Faithfulness·Correctness)을 질의·검색 문서·후보 문서·정답·응답 사이의 쌍 관계로 정의하며, 외부 평가로 안전성과 효율성을 따로 다룬다.
  - 효율성 지표는 TTFT(첫 토큰까지 시간)와 총 응답 시간이다. 총 응답 시간은 검색, 처리, 생성 시간을 합친 값이다. Single Query Latency는 질의 하나의 검색과 생성 전체 종단 시간이다.
  - 2022년 가을 이후 NLP·AI 학회 논문 582편을 집계한 결과 검색·생성 평가가 대부분이고 안전성·효율성 평가는 적었다. 전통 지표가 주류이고 LLM 심사는 2024 하반기와 2025 상반기에 가장 많이 늘었다.
  - LLM 심사 방식은 LLM 버전과 프롬프트 설정을 연구마다 같게 맞추기 어렵다. RAGBench는 충실성을 TRACe(Util, Rel, Adh, Compl)로 나눠 재는 벤치마크로 소개된다.
- 설계에 주는 것:
  - 검색 기록은 질의, 검색된 후보 문서 전체(순위·점수), 최종 사용 문서를 모두 남겨야 한다. 그래야 Relevance·Correctness(순위)·Comprehensiveness를 사후에 계산할 수 있다. 검색 단계 테이블을 질의와 분리해 (request_id, rank, chunk_id, score, used) 행 단위로 둔다.
  - 생성 평가(Faithfulness)를 하려면 응답 본문과 프롬프트에 들어간 컨텍스트 문서 ID를 같은 요청 ID로 묶어 저장해야 한다. 응답과 컨텍스트 참조를 한 키로 조인할 수 있게 한다.
  - 지연 시간은 TTFT, 검색 시간, 생성 시간, 총 시간을 각각 별도 숫자 컬럼(ms, integer)으로 둔다. SSE 스트리밍이므로 첫 토큰 시각을 반드시 기록한다. 시간 기준 파티션과 인덱스를 건다.
  - 평가를 LLM 심사로 다시 돌릴 수 있게 심사 모델 버전, 프롬프트 버전, 점수를 담는 평가 결과 테이블을 로그와 분리한다. 같은 요청에 여러 평가 행이 붙는 1:N 구조로 한다.
  - 안전성과 효율성은 비용(토큰 수)과 지연을 함께 보는 영역이라고 논문이 지적한다. 요청별 입력·출력 토큰 수와 모델명 컬럼을 두고, 3라운드 토론은 라운드·페르소나 단위 행으로 나눠 합산할 수 있게 한다.
- 스키마 요소: TTFT · Single Query Latency · total latency · TRACe (Util, Rel, Adh, Compl)
- 주의점: 평가 방법을 정리한 설문이라 로그 테이블이나 필드 이름 같은 저장 구조는 나오지 않는다. 위 설계 시사점은 평가 지표가 요구하는 기록 항목을 내가 추정해 옮긴 것이며, 582편 집계는 학술 논문 기준이라 운영 로그 현실과 거리가 있다.

## [A036] RAG Tracing: What to Capture and How to Debug Pipelines

- 출처: MLflow Project (블로그 글, 서명 Kevin), 2026, https://mlflow.org/articles/rag-tracing/
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - RAG 요청 하나를 span 트리 하나로 기록한다. 루트(rag_pipeline) 아래에 rewrite_query, embed_query, vector_search, rerank, build_prompt, generate_answer 단계가 붙는다. 일반 로그로는 어떤 청크가 어떤 순서·유사도로 검색됐는지 알 수 없다.
  - 검색 span에 넣을 필드는 재작성 질의, 인덱스·스냅샷 버전, top-k, 필터, 하이브리드 가중치, 청크 ID, 점수, 순위, 소스 URI, ACL 필터 건수, 임베딩 모델 버전이다. 청크 ID+점수+순위가 최우선이고, 인덱스 스냅샷 버전과 필터·ACL 건수가 그 다음이다.
  - 루트 span 필드는 trace·session ID, 가명 처리한 user·tenant, 앱·프롬프트 버전, 환경, 마스킹한 입력, 인용 포함 최종 출력, 상태, 지연, 첫 토큰 시간, 토큰, 비용, LLM 호출·도구 호출·에이전트 단계 수다. 생성 span은 모델, 토큰, finish reason, 지연을 기록한다.
  - 개인정보는 청크 원문 대신 ID·URI 포인터를 저장하고, 프롬프트 원문 저장은 기본 꺼두며, 사용자는 해시 ID로 남긴다. 에이전트는 트레이스 깊이가 가변이라 고정 스키마가 아닌 트리와 단계 수가 필요하다. 수치 실측은 없다.
- 설계에 주는 것:
  - 테이블을 요청 단위(request 루트)와 단계 단위(span: trace_id, parent_span_id, span_type, 시작·종료 시각, 상태)로 나누고, 3라운드 토론·반복 검색은 parent_span_id 트리로 표현한다. 깊이가 가변이라 라운드·페르소나를 고정 컬럼으로 만들지 않는다.
  - 검색 단계는 별도 retrieval_log로 두고 rewritten_query, index_snapshot_version, embedding_model_version, top_k, filters(jsonb), hybrid_weights, acl_filtered_count를 컬럼으로 둔다. 후보 청크는 자식 테이블 retrieval_hit(span_id, chunk_id, source_uri, score, rank_before_rerank, rank_after_rerank, in_prompt bool)로 행을 나눠, 랭크 9번 청크가 프롬프트에서 잘렸는지를 SQL로 조회할 수 있게 한다.
  - 요청 루트에는 trace_id, session_id, 해시 user_id·tenant_id, app_version, prompt_version, environment, status, latency_ms, ttft_ms, input/output 토큰, cost, llm_call_count, tool_call_count, step_count를 둔다. prompt_version·app_version에 인덱스를 걸어 버전별 비교를 빠르게 한다.
  - LLM 호출 단계 필드는 provider, request_model, response_model, input/output 토큰, finish_reason, 지연, ttft(SSE의 첫 청크 시간)다. 이름은 OpenTelemetry GenAI 속성(gen_ai.*)과 맞추면 나중에 이전하기 쉽다.
  - 프롬프트·청크 원문은 기본 비저장으로 하고, 필요하면 별도 테이블(payload)로 분리해 접근 권한과 보존 기간을 짧게 따로 둔다. 요청·span 메타는 길게 보존하는 이원 구조다. 품질 점수(groundedness, context relevance)는 trace_id를 키로 하는 eval_score 테이블로 붙인다.
- 스키마 요소: rag_pipeline · rewrite_query · embed_query · vector_search · rerank · build_prompt · generate_answer · gen_ai.input.messages · gen_ai.output.messages · TRACELOOP_TRACE_CONTENT · doc_id · score · SpanType.RETRIEVER · SpanType.LLM · trace ID · session ID · prompt version · application version · index or snapshot version · embedding model version · top-k · filters · hybrid weights · ACL-filter counts · source URIs · finish reason · time to first token
- 주의점: 테이블 DDL이나 수치 실측이 없는 개념 가이드이고 MLflow 제품 홍보 성격이 있다. 필드 목록 상당수는 외부 글(agentic RAG 가이드)과 OpenTelemetry 문서를 재인용한 것이며, PostgreSQL 저장·파티션·보존·쓰기 방식은 다루지 않는다. 다중 페르소나 토론이나 SSE 스트리밍 청크 로그도 직접 다루지 않는다.

## [A037] RAG Pipeline Observability: What to Trace at Every Stage

- 출처: Sejal Pandey, Last9, 2026, https://last9.io/blog/rag-pipeline-observability/
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - RAG 요청 하나를 trace 하나로 두고 6단계(query rewrite, embed, retrieve, rerank, assemble, generate)마다 자식 span을 둔다. 단계별로 남길 값이 다르다. 예: retrieve는 data source, top_k, result count, top score, embed는 모델과 차원 수, assemble은 chunk 수와 context 토큰과 잘림 여부, generate는 모델과 입출력 토큰과 비용과 TTFT.
  - 기본 저장은 문서 ID, 점수, 개수만 남긴다. 질문 원문과 검색된 문서 본문은 OpenTelemetry GenAI 규격에서도 opt-in이다. 본문은 샘플링한 요청에만 담고 수집 단계에서 마스킹한다.
  - 검색 최고 점수 분포, 빈 결과 비율, 요청당 context 토큰, 단계별 p50/p95 지연이 품질 저하의 조기 신호다. 점수는 임베딩 모델 간 비교가 안 되므로 인덱스·모델·파이프라인 버전을 라벨로 붙인다. 사용자 ID, 질문, 문서 ID는 메트릭 라벨이 아니라 span에 둔다.
  - faithfulness, context precision 같은 평가 점수는 LLM 판정이라 호출 비용이 든다. 전수가 아니라 샘플에만 돌리고 trace와 join 할 수 있게 저장한다. 프롬프트 안 chunk 위치도 ID·점수와 함께 기록한다(Lost in the Middle).
- 설계에 주는 것:
  - 단계별 이벤트 테이블이나 공통 span 테이블을 둔다. 공통 컬럼은 trace_id, span_id, parent_span_id, stage(enum), started_at, duration_ms, status, pipeline_version이다. 단계별 속성은 JSONB로 두거나 retrieval만 별도 테이블로 뺀다. 자료는 저장 방식을 규정하지 않으므로 이는 해석이다.
  - 검색 단계 테이블에는 data_source_id, top_k, result_count, top_score를 일반 컬럼으로 둔다. 문서 ID와 점수와 프롬프트 내 위치는 별도 자식 테이블(trace_id, rank, doc_id, score, position)이나 배열 컬럼으로 둔다. 질문 원문과 문서 본문 컬럼은 두지 않는다.
  - 원문은 샘플링 플래그가 켜진 요청에만 별도 content 테이블에 넣는다. 보존 기간을 짧게 하고 쓰기 전에 마스킹한다. 집계용 테이블과 분리해 두면 보존·삭제 정책을 따로 걸 수 있다.
  - generate 단계에는 model, input_tokens, output_tokens, cost, ttft_ms, error_type을 둔다. assemble 단계에는 chunk_count, context_tokens, truncated(bool)을 둔다. SSE 스트리밍이라 TTFT 컬럼이 필요하다.
  - 평가 점수는 trace_id로 join 하는 별도 테이블(metric_name, score, judged_at, pipeline_version, index_version)에 샘플 요청만 적재한다. 인덱스와 모델과 파이프라인 버전 컬럼으로 릴리스 전후를 비교한다. trace_id와 시간 기준 인덱스 및 시간 파티션이 필요하다는 것은 자료에 없는 추정이다.
- 스키마 요소: gen_ai.operation.name · gen_ai.request.model · gen_ai.embeddings.dimension.count · gen_ai.usage.input_tokens · gen_ai.data_source.id · gen_ai.retrieval.top_k · gen_ai.retrieval.documents · gen_ai.retrieval.query.text · rag.retrieval.result_count · rag.retrieval.top_score · rag.retrieval.doc_ids · rag.pipeline.version · rag.eval.faithfulness · workflow.id · workflow.type · conversation_id · user_id · gen_ai.client.operation.duration · gen_ai.client.inference.time_to_first_chunk · error.type · db.vector.query.top_k · db.vector.query.result_count · db.vector.query.top_score
- 주의점: OpenTelemetry trace/metric 백엔드를 전제로 쓴 벤더(Last9) 블로그다. PostgreSQL 테이블 설계, 인덱스, 파티션, 용량은 다루지 않고 실측 수치도 없다. 3라운드 페르소나 토론과 문서 적재 단계도 다루지 않으므로 이 부분은 직접 확장해야 한다.

## [A038] Observability in RAG

- 출처: Benedict Thekkel (DL_methods 노트), 2024 (예시 타임스탬프 기준 추정, 게시일 확인하지 못했다), https://bthek1.github.io/DL_methods/LLM/RAG/observability.html
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - 요청 1건당 로그 레코드 하나에 query, retrieved_chunks(id, score, text), 단계별 지연(query_embedding_ms, retrieval_ms, reranker_ms, generation_ms), prompt_tokens, completion_tokens, answer, total_latency_ms를 함께 남긴다.
  - 재현을 위해 청크 ID만이 아니라 청크 내용(text)을 남겨야 한다. 인덱스가 바뀌면 재검색으로는 실패를 재현하지 못하기 때문이다. 재생은 저장된 청크로 생성 단계만 다시 돌린다.
  - 재생에는 버전 고정이 필요하다: 임베딩 모델, 인덱스 스냅샷, 프롬프트 버전, LLM 버전.
  - 단계별 지연 전형값은 임베딩 10~30ms, 벡터검색 5~50ms, 리랭킹 50~300ms, 생성 500~3000ms이고 p50/p95/p99로 본다. 알림 기준은 오류율 1% 초과(5분), p95 5초 초과(10분), zero-hit 15% 초과(30분)이며, LLM 판정은 5~10%를 표본 추출한다. 실측이 아니라 예시 수치다.
- 설계에 주는 것:
  - 검색 로그 테이블(rag_retrieval_log 등)에 청크 스냅샷을 JSONB 컬럼(chunk_id, score, text, rank)으로 저장한다. ID만 두면 재적재 뒤 재현이 안 된다. 용량이 크면 청크 본문은 content hash로 별도 chunk_snapshot 테이블에 중복 제거해 저장하고 로그에는 hash만 둔다.
  - 요청 단위 헤더 행(request_id, trace_id, started_at, total_latency_ms, 상태)과 단계별 span 행(span_name, duration_ms, parent_span_id)을 분리한다. 단계별 지연을 컬럼으로 두면 p95 집계가 쉽고, span 행으로 두면 토론 3라운드처럼 단계가 늘어나는 흐름에 맞는다.
  - 재현용 버전 컬럼을 요청 행에 둔다: embedding_model, index_snapshot_id, prompt_version, llm_model. 문서 적재 시 인덱스 버전을 증가시켜 같은 값을 기록해야 한다.
  - 토큰 컬럼(prompt_tokens, completion_tokens)은 정수로, 지연은 ms 정수로 둔다. started_at 기준 월별 파티션과 BRIN 또는 (started_at) 인덱스, status/에러 단계 부분 인덱스로 오류율 알림 쿼리를 받친다. 본문 스냅샷은 짧게, 지표 행은 길게 보존 기간을 나눈다.
  - PII는 쓰기 전에 마스킹하거나 해시한다(user_id 해시 컬럼). 품질 점수용으로 judge_score와 user_feedback 컬럼(또는 별도 eval 테이블)을 nullable로 두고 5~10% 표본만 채운다.
- 스키마 요소: request_id · timestamp · query · query_embedding_ms · retrieved_chunks · id · score · text · retrieval_ms · reranker_ms · prompt_tokens · completion_tokens · generation_ms · answer · total_latency_ms · trace_id
- 주의점: 수치는 모두 예시이고 실측이나 운영 사례가 아니다. SSE 스트리밍(첫 토큰 시각), 여러 페르소나 토론, 문서 적재 로그, 보존·파티션 방안은 다루지 않아 우리 구조에 맞게 따로 설계해야 한다.

## [A039] Semantic conventions for generative client AI spans (Retrievals section) 및 하위 retrieval.md

- 출처: OpenTelemetry GenAI SIG (open-telemetry/semantic-conventions-genai), 2026, https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-spans.md
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - gen-ai-spans.md의 Retrievals 절은 본문이 없고 retrieval.md로 넘기는 링크뿐이다. 실제 규격은 retrieval.md(약 8.7KB)에 있고, 둘 다 전문을 읽었다. 상태는 Development(불안정)다.
  - gen_ai.retrieval span은 kind가 INTERNAL이고 이름은 {gen_ai.operation.name}이다. 속성은 gen_ai.operation.name(Required, 값 retrieval), error.type(오류 시 필수), gen_ai.retrieval.top_k(int, 권장), gen_ai.retrieval.documents(any, Opt-In), gen_ai.retrieval.query.text(string, Opt-In)다.
  - documents는 JSON 배열이고 각 원소에 id(string)와 score(double)를 넣는다. query.text는 민감 정보가 들어갈 수 있다는 경고가 붙어 있고, 쿼리·프롬프트·응답 본문 수집은 명시적 opt-in 설정으로만 켠다.
  - 메트릭 gen_ai.retrieval.duration은 Histogram(단위 s)이고 span 길이와 같아야 한다. 버킷 경계는 [0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10, 30, 60]이다. span이 상위 gen_ai.main_agent 엔티티에 연결된다.
- 설계에 주는 것:
  - 검색 로그 테이블(예: retrieval_log)의 컬럼을 operation_name(고정값 'retrieval'), query_text(text), top_k(int), error_type(text, 저카디널리티), duration_ms 또는 started_at/ended_at으로 표준 이름에 맞춘다.
  - 검색 결과는 documents를 JSONB 한 컬럼으로 두거나 자식 테이블(retrieval_hit: retrieval_id, doc_id, score double precision, rank)로 편다. 규격은 원소를 {id, score}로 정한다. 문서 단위로 조회·집계하려면 자식 테이블이 낫다. 이는 규격이 아니라 우리 판단이다.
  - query_text와 documents는 Opt-In 대상이다. 본문 컬럼은 따로 분리하거나 별도 테이블에 둬서, 보존기간을 짧게 잡거나 마스킹·삭제할 수 있게 한다. 메타(top_k, 지연, error_type)는 더 오래 보관한다.
  - error_type은 오류 클래스 이름처럼 값 종류가 적은 text로 두고 인덱스를 건다(표준 well-known 값은 _OTHER뿐이고 나머지는 자유). 지연 분포는 위 버킷 경계를 그대로 써서 히스토그램을 집계하면 OTel 메트릭과 호환된다.
  - 검색 로그에 상위 작업과 연결할 trace_id/span_id/parent_span_id 같은 키를 두면 에이전트 실행에 연결된다. 규격이 span을 gen_ai.main_agent에 연결하라고 하므로, 토론 라운드·페르소나는 같은 trace의 상위 span으로 표현하는 구성이 자연스럽다. 이 키 이름은 OTel trace 일반 개념이고 이 문서가 직접 정한 필드는 아니다.
- 스키마 요소: gen_ai.retrieval · gen_ai.operation.name · gen_ai.retrieval.top_k · gen_ai.retrieval.documents · gen_ai.retrieval.query.text · error.type · gen_ai.retrieval.duration · gen_ai.main_agent · gen_ai.memory.query.text · gen_ai.memory.records · gen_ai.input.messages · gen_ai.output.messages · gen_ai.tool.call.arguments · gen_ai.tool.call.result
- 주의점: 요청서가 말한 gen_ai.data_source.id는 두 문서 어디에도 없다(grep 0건). 규격 전체가 Development 상태라 이름이 바뀔 수 있다. 표준은 span 속성 규격이라 PostgreSQL 컬럼 타입·인덱스·파티션 지침은 없고, 위 설계 항목은 규격에서 추론한 것이다.

## [A040] OpenInference Semantic Conventions

- 출처: Arize, 2026, https://arize.com/docs/ax/concepts/tracing/semantic-conventions
- 열람 수준: partial
- 근거 수준: spec
- 핵심 내용:
  - 지정 주소는 otel-openinference/semantic-conventions로 넘어갔다. 이 페이지는 개념 설명이고 reranker 필드 정의는 없다. 필드 정의는 Span Kinds 페이지와 OpenInference 저장소에 있다.
  - OpenInference는 span kind 12종(LLM, TOOL, AGENT, CHAIN, RETRIEVER, EMBEDDING, RERANKER, GUARDRAIL, EVALUATOR, PROMPT, DECISION, UNKNOWN)과 공통 속성(input.value, output.value, input.mime_type, output.mime_type, metadata, session.id, user.id, tag.tags)을 정한다.
  - 저장소 Python semconv에서 직접 확인한 문서 속성은 document.id, content, score, metadata, mime_type, name, url이다. reranker 속성은 reranker.input_documents, output_documents, query, top_k, model_name이다.
  - 토큰 수는 llm.token_count.prompt/completion/total로 나누고, 세부로 cache_read, cache_write, reasoning이 있다. gen_ai.*는 아직 불안정해서 OpenInference가 더 안정적이라고 주장한다.
- 설계에 주는 것:
  - span 단위 공통 테이블 하나(trace_id, span_id, parent_span_id, kind, session_id, input, output, metadata jsonb)를 두고 kind를 enum으로 둔다. LLM·RETRIEVER·RERANKER·AGENT·TOOL·GUARDRAIL을 구분하는 근거다.
  - 검색 문서는 별도 행 테이블로 뺀다(span_id, stage[retrieved|rerank_in|rerank_out], rank, doc_id, score, content 또는 해시, metadata jsonb). 리랭커 전후 순위와 점수 비교가 SQL로 가능해진다. OpenInference는 span 속성 배열로 담지만 DB에서는 행이 낫다는 판단은 내 추정이다.
  - 리랭커 스팬에는 query, top_k, model_name을 컬럼으로 둔다. 같은 이름이 spec에 있어 재현 조건이 된다.
  - LLM 호출 행에는 prompt_tokens, completion_tokens, total_tokens와 cache_read, cache_write, reasoning 토큰 컬럼을 둔다.
  - session_id를 모든 행에 넣고 인덱스를 건다. 3라운드 토론은 AGENT 부모 span 아래 라운드·페르소나 자식 span으로 표현할 수 있다. 이 매핑은 내 제안이다.
- 스키마 요소: retrieval.documents · reranker.input_documents · reranker.output_documents · reranker.query · reranker.top_k · reranker.model_name · document.id · document.content · document.score · document.metadata · document.mime_type · document.name · document.url · llm.token_count.prompt · llm.token_count.completion · llm.token_count.total · llm.token_count.prompt_details.cache_read · llm.token_count.prompt_details.cache_write · llm.token_count.completion_details.reasoning · llm.input_messages · input.value · output.value · input.mime_type · output.mime_type · metadata · session.id · user.id · tag.tags · gen_ai.operation.name
- 주의점: 지정 페이지 본문에는 reranker 필드가 없어 필드 이름은 GitHub 저장소 semconv 파이썬 파일에서 확인했다. Span Kinds 페이지는 열지 못했다. 규격은 OTel span 속성(키-값) 기준이라 PostgreSQL 컬럼 설계, 인덱스, 파티션, 보존에 대한 내용은 없다.

## [A041] Document Annotations (Phoenix client)

- 출처: Arize AI (Phoenix 문서), 2026, https://www.arize.com/docs/phoenix/sdk-api-reference/typescript/packages/phoenix-client/document-annotations
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 검색된 문서 한 건마다 spanId + documentPosition(0부터 시작하는 순번)으로 가리키고, 관련성 label/score/explanation/metadata를 붙인다. 이 라벨로 nDCG, Precision@K, MRR, Hit Rate를 계산한다.
  - 고유 키는 (name, spanId, documentPosition)이다. span 주석에 있던 identifier 필드는 문서 주석에서 지원하지 않는다.
  - annotatorKind는 HUMAN(기본값), LLM, CODE 세 종류다. 자동 검색 지표 계산에는 LLM이면서 숫자 score가 있는 행만 쓰이고, HUMAN과 CODE는 저장만 된다.
  - 같은 문서에 name을 달리해 relevance, recency 같은 여러 축을 매길 수 있다. 재순위 전후는 spanId를 달리해 같은 방식으로 비교한다. 배치 기록 함수(logDocumentAnnotations)가 따로 있다.
- 설계에 주는 것:
  - 문서 단위 평가 테이블을 따로 둔다: retrieval_doc_eval(span_id, document_position smallint, name text, annotator_kind, label, score, explanation, metadata jsonb). 검색 span 한 건에 문서 N건이 붙으므로 span 테이블과 1:N으로 분리한다.
  - 기본 키(또는 UNIQUE)를 (name, span_id, document_position)으로 잡는다. 같은 평가를 다시 돌리면 INSERT ... ON CONFLICT DO UPDATE로 덮어쓴다. 평가 이력을 남기려면 run_id나 created_at을 키에 추가해야 하는데, 이 자료는 그 경우를 다루지 않는다.
  - annotator_kind를 enum/CHECK(HUMAN, LLM, CODE) 컬럼으로 두고, 지표 집계 쿼리는 LLM이고 score가 NULL이 아닌 행만 대상으로 한다. 사람 라벨은 같은 테이블에 저장하되 집계에서 구분한다.
  - score는 numeric(또는 real), label은 text, explanation은 text, metadata는 jsonb로 둔다. label, score, explanation 중 하나는 반드시 있어야 하므로 CHECK 제약을 건다. 평가 모델명은 metadata에 넣는 예시가 있다.
  - 한 번에 N건씩 쓰는 배치 INSERT로 기록한다. 검색 한 번당 문서 수(top-K)만큼 행이 생기므로, 조회는 span_id 인덱스로 하고 보존 기간은 span과 같이 맞춘다. 재순위기를 쓰면 재순위 단계도 별도 span으로 기록해 전후를 비교한다.
- 스키마 요소: DocumentAnnotation · spanId · documentPosition · name · annotatorKind · label · score · explanation · metadata · identifier · (name, spanId, documentPosition) · logDocumentAnnotations · addDocumentAnnotation
- 주의점: 클라이언트 SDK 사용 설명서라서 Phoenix 서버 내부의 실제 테이블 구조, 인덱스, 보존 정책은 나오지 않는다. 위 컬럼과 타입 제안은 필드 목록을 PostgreSQL로 옮긴 추정이며, 수치나 성능 측정도 없다.

## [A042] Scores Data Model

- 출처: Langfuse (ClickHouse, Inc.), 2026, https://langfuse.com/docs/evaluation/scores/data-model
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - Score는 평가 결과를 담는 별도 객체이고, 하나의 Score는 Trace, Observation, Session, DatasetRun 중 정확히 하나만 참조한다. trace가 가장 흔한 대상이다.
  - 데이터 타입은 NUMERIC, CATEGORICAL, BOOLEAN, TEXT 4종이다. value(number)는 숫자·불리언에 항상 있고, stringValue는 범주·불리언·텍스트에 쓴다. TEXT는 1~500자 제한이다.
  - source는 API, EVAL, ANNOTATION 3종이다. 사람 주석, SDK/API 호출, LLM-as-a-Judge 자동 평가가 같은 테이블에 들어간다. id는 멱등 키로 써서 점수를 갱신할 수 있다.
  - ScoreConfig는 점수 이름, dataType, minValue/maxValue, categories로 스키마를 강제한다. 설정은 불변이고 isArchived로 보관만 한다.
- 설계에 주는 것:
  - 평가 테이블(예: eval_scores)을 로그 본문(trace/observation)과 분리하고 로그 행은 갱신하지 않는다. 평가는 나중에 행으로 덧붙인다.
  - 대상 참조는 trace_id, observation_id, session_id, dataset_run_id 같은 nullable 컬럼으로 두고 CHECK로 정확히 하나만 채워지게 한다. 우리 쪽에서는 토론 라운드, 페르소나 발언 같은 대상에도 같은 방식으로 붙일 수 있다.
  - 값 컬럼은 value double precision, string_value text, data_type enum(NUMERIC, CATEGORICAL, BOOLEAN, TEXT)으로 나눈다. source enum(API, EVAL, ANNOTATION)과 comment text를 둔다.
  - 점수 이름과 허용 범위는 score_configs 테이블(name, data_type, min_value, max_value, categories jsonb, is_archived)로 관리한다. 삭제 대신 보관 처리해 과거 점수의 의미를 유지한다.
  - 점수 id를 클라이언트 생성 키로 받아 INSERT ... ON CONFLICT로 멱등 갱신한다. 대상별 조회용으로 (trace_id, name) 같은 부분 인덱스를 둔다. 인덱스 구성은 자료에 없어 우리가 추정한 것이다.
- 스키마 요소: Score · ScoreConfig · id · name · value · stringValue · dataType · source · comment · traceId · observationId · sessionId · datasetRunId · configId · isArchived · minValue · maxValue · categories · description · NUMERIC · CATEGORICAL · BOOLEAN · TEXT · API · EVAL · ANNOTATION
- 주의점: 공식 데이터 모델 문서라서 실측 수치, 인덱스, 파티션, 보존 기간 내용은 없다. 로그는 불변이고 평가는 나중에 덧붙인다는 원칙도 이 페이지에 명시돼 있지 않고, 별도 테이블 구조에서 읽어낸 것이다. 저장소는 Langfuse 내부(ClickHouse 등) 기준이라 PostgreSQL 컬럼 타입은 우리가 옮겨 정해야 한다.

## [A043] File search guide (OpenAI Responses API, file_search tool)

- 출처: OpenAI, 2026, https://developers.openai.com/api/docs/guides/tools-file-search
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 응답 output에는 두 항목이 나온다. file_search_call(id, status, queries, search_results)와 message(content[].annotations[])다.
  - file_search_call의 search_results는 기본값 null이다. include: ["file_search_call.results"]를 줘야 검색 결과(filename, text 등)가 채워진다.
  - 인용은 annotations의 file_citation 항목이며 필드는 type, index(본문 내 글자 위치), file_id, filename이다. 예시에서 같은 index에 같은 인용이 2번씩 중복 나온다.
  - max_num_results로 결과 수를 줄여 토큰과 지연을 낮출 수 있으나 답변 품질이 떨어질 수 있다. filters(type in, key, value)로 파일 attributes 메타데이터 필터링을 한다.
- 설계에 주는 것:
  - 검색 호출 테이블(예: retrieval_call)을 둔다. 컬럼은 id(fs_ 접두 문자열), status, queries(text[] 또는 jsonb), 호출 요청에 쓴 max_num_results, filters(jsonb)를 둔다. queries가 배열이라 한 호출에 질의가 여러 개일 수 있다.
  - 검색 결과 행은 호출 테이블과 분리한 자식 테이블로 둔다. 원본이 기본 null이고 include로 켤 때만 나오는 선택 항목이며 text가 커서 본 로그와 분리하고 짧게 보존하는 편이 맞다. 컬럼은 call_id, rank, file_id, filename, text, 점수와 attributes(jsonb)로 둔다.
  - 인용 테이블(citation)은 message_id, type='file_citation', index(int), file_id, filename으로 둔다. 응답 형식과 맞추면 원본 매핑이 쉽다. 단 원본은 같은 index 중복이 있으니 (message_id, index, file_id) 유니크 제약 여부는 중복 제거 정책과 함께 정해야 한다.
  - file_id와 filename을 인용 행에 그대로 비정규화해 저장한다. 문서가 나중에 지워지거나 이름이 바뀌어도 당시 인용을 재현할 수 있다. file_id는 문서 테이블 FK가 아니라 값으로 두는 쪽이 안전하다.
  - 문서 적재 상태(vector store file의 completed 등 status)를 적재 로그의 status 컬럼으로 두고, filters에 쓴 attributes는 jsonb에 담아 GIN 인덱스 후보로 본다.
- 스키마 요소: file_search_call · id · status · queries · search_results · message · annotations · file_citation · index · file_id · filename · include: file_search_call.results · max_num_results · vector_store_ids · filters (type, key, value) · attributes
- 주의점: 공식 사용 가이드라 저장 구조나 보존, 인덱스에 대한 권고는 없고 응답 필드만 보여 준다. search_results 안의 개별 결과 필드(점수 등)는 이 페이지 예시에 없어서 확인하지 못했다. 인용의 index는 본문 글자 위치이고 청크 번호가 아니다.

## [A044] Citations (Claude API 공식 문서)

- 출처: Anthropic, 2026, https://platform.claude.com/docs/en/build-with-claude/citations
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 인용 한 건은 type, cited_text, document_index, document_title에 위치 필드 한 쌍을 더한 구조다. 위치 필드는 문서 종류별로 다르다. plain text는 char_location(start_char_index, end_char_index, 0부터, 끝 제외), PDF는 page_location(start_page_number, end_page_number, 1부터, 끝 제외), custom content는 content_block_location(start_block_index, end_block_index, 0부터, 끝 제외)이다.
  - 응답은 여러 text 블록으로 쪼개진다. 주장이 담긴 블록 하나에 citations 배열이 붙고, 인용 없는 연결 문장은 별도 블록이다. 한 구간이 여러 인용을 가질 수 있다(1:N).
  - 스트리밍에서는 content_block_delta 안의 citations_delta가 인용을 한 건씩 보낸다. 인용 하나가 현재 text 블록의 citations 목록에 추가되는 방식이고, 블록은 content_block_start와 content_block_stop 사이에서 index로 구분된다.
  - cited_text는 출력 토큰에 세지 않고 다음 턴 입력에도 세지 않는다. document_index는 요청 전체의 document 블록 순서(0부터)다. title은 길이 제한이 있어 메타데이터는 context 필드에 문자열이나 JSON으로 넣으라고 권한다. 평문 문서는 문장 단위로 자동 청킹되고, RAG 청크를 인용 단위로 쓰려면 청크마다 문서 하나(또는 custom content 블록)로 넣으라고 안내한다.
- 설계에 주는 것:
  - 답변-인용 관계는 별도 citations 테이블로 둔다. 컬럼은 message_id, block_index(응답 text 블록 순번), citation_seq(블록 내 순서), type이다. 한 구간에 인용 여러 개가 붙을 수 있어서 메시지 행의 JSON 칼럼에 넣기보다 행으로 분리하는 편이 조회에 낫다.
  - 위치는 location_type과 start_pos, end_pos 정수 두 칸으로 일반화한다. 끝 제외, 0부터인지 1부터인지는 type별로 다르므로(page는 1부터) 규약 컬럼이나 주석으로 남긴다. 우리 RAG는 청크 단위 인용이 되므로 chunk_id(FK)와 문서 내 문자 오프셋을 함께 저장한다.
  - cited_text는 원문 청크에서 재구성 가능한 파생값이다. 그래도 청크가 재적재나 삭제로 바뀌면 근거가 사라지므로, 감사용 로그에는 인용 당시의 cited_text 스냅샷(text)과 문서 버전 또는 해시를 같이 남긴다. 용량이 걱정되면 해시만 두고 원문은 청크 테이블 참조로 대체한다.
  - document_index는 요청마다 달라지는 상대 번호라 영구 키로 쓸 수 없다. 요청 시점의 document_index에서 실제 doc_id/chunk_id로의 매핑을 요청 로그(예: retrieval 행의 rank/position 칼럼)에 같이 저장해야 나중에 인용을 청크로 되짚을 수 있다.
  - SSE로 인용이 한 건씩 도착하므로 쓰기는 스트림 종료 후 한 번에 batch insert 하는 방식이 맞다(delta마다 insert 하지 않는다). 메모리에 블록별 citations를 모았다가 content_block_stop이나 메시지 완료 시 저장한다. 중간에 끊긴 스트림은 부분 인용 여부를 status로 표시한다.
- 스키마 요소: type · cited_text · document_index · document_title · char_location · start_char_index · end_char_index · page_location · start_page_number · end_page_number · content_block_location · start_block_index · end_block_index · citations · citations_delta · content_block_delta · citations.enabled · context · cache_control · file_id
- 주의점: Anthropic 인용 기능 전용 응답 형식이라 OpenAI 형식 API에는 없고, 우리 로그는 이 구조를 본뜬 자체 스키마로 만들어야 한다. 또 이 문서는 API 응답 규격만 설명할 뿐 저장 방식, 인덱스, 보존은 다루지 않으며, 인용과 structured outputs는 함께 쓸 수 없다(400 오류).

## [A045] UBI index schemas (User Behavior Insights)

- 출처: OpenSearch Project (Linux Foundation), 2025, https://docs.opensearch.org/latest/search-plugins/ubi/schemas/
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - UBI는 저장소를 둘로 나눈다. ubi_queries는 질의와 결과(query_response_hit_ids 배열)를 담고, ubi_events는 클릭·장바구니 같은 사용자 행동을 담는다.
  - 두 저장소는 query_id(질의마다 고유, 같은 질의어라도 매번 다른 값)와 client_id로 이어진다. 두 쪽의 값이 반드시 일치해야 한다.
  - ubi_events의 최소 필드는 application, action_name, query_id, client_id, timestamp(ISO 8601), message_type, message이고, 문자열 필드 크기는 100자, message는 1,024자로 제한한다.
  - 확장 정보는 event_attributes(position.ordinal, position.xy, object.object_id 등)에 두며, 동적 매핑이라 새 필드가 늘면 인덱스가 부풀 수 있다고 경고한다.
- 설계에 주는 것:
  - 검색 질의 로그 테이블과 행동·피드백 이벤트 로그 테이블을 분리하고, query_id(UUID)를 이벤트 테이블의 외래 키 성격 컬럼으로 둔다. 질의가 한 번 실행될 때마다 새 query_id를 발급한다.
  - 질의 로그에는 결과로 반환한 문서 ID 목록을 같이 남긴다. PostgreSQL에서는 text[] 또는 jsonb 컬럼과 순위를 담은 별도 필드로 둔다. 그래야 나중에 클릭 위치와 결과를 대조할 수 있다.
  - 이벤트 테이블은 action_name, message_type 같은 짧은 분류 컬럼(varchar 100 정도)과 timestamptz, client_id, query_id를 고정 컬럼으로 두고, 나머지 가변 맥락은 event_attributes 같은 jsonb 한 컬럼에 모은다. query_id와 timestamp에 인덱스를 건다.
  - 문서 식별자는 내부 PK와 외부에서 통용되는 ID(object_id)를 구분해 저장한다. 청크 단위로 검색하면 chunk_id와 원문 document_id를 둘 다 남기는 식이다.
  - jsonb 확장 필드는 자유롭게 늘리면 부풀기 때문에, 자주 조회하는 키는 정식 컬럼으로 승격하고 jsonb에 들어갈 키 목록을 문서로 관리한다.
- 스키마 요소: ubi_queries · ubi_events · timestamp · query_id · client_id · query_response_hit_ids · application · action_name · message_type · message · event_attributes · event_attributes.position.ordinal · event_attributes.position.xy.{x,y} · event_attributes.object.internal_id · event_attributes.object.object_id · event_attributes.object.object_id_field · event_attributes.object.description · event_attributes.object.object_detail
- 주의점: OpenSearch 인덱스 기준 문서라 PostgreSQL의 타입, 인덱스, 파티션, 보존 기간에 대한 내용은 없다. 검색 클릭 분석용 스키마이므로 LLM 호출 토큰이나 지연 시간, 스트리밍, 다중 라운드 토론 같은 에이전트 로그에는 직접 맞지 않는다.

## [A046] Evaluation Sample (SingleTurnSample)

- 출처: Ragas (vibrantlabsai/ragas) 공식 문서, 2026, https://docs.ragas.io/en/stable/concepts/components/eval_sample/
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 평가 샘플은 LLM 애플리케이션의 상호작용 한 건을 담는 구조화 단위이고, SingleTurnSample과 MultiTurnSample 두 클래스로 나뉜다.
  - SingleTurnSample 예시 필드는 user_input, retrieved_contexts(문자열 리스트), response, reference, rubric(딕셔너리)이다. 본문 예시에는 reference_contexts가 나오지 않는다.
  - MultiTurnSample의 user_input은 HumanMessage, AIMessage, ToolMessage의 순서 있는 리스트다. AIMessage는 tool_calls=[ToolCall(name, args)]를 가진다.
  - 수치나 운영 경험은 없다. 페이지는 데이터 모델 정의와 코드 예시만 보여 준다.
- 설계에 주는 것:
  - RAG 호출 로그 한 행에 user_input(text), retrieved_contexts(text[] 또는 jsonb), response(text)를 함께 남겨야 평가 데이터셋으로 바로 변환된다. 청크 id만 저장하면 청킹이 바뀔 때 당시 본문을 잃으므로 본문 스냅샷이나 버전 있는 청크 참조가 필요하다.
  - reference, rubric은 운영 시점에 없는 값이라 로그 테이블에 두지 않고 별도 평가 라벨 테이블(log_id 외래키, reference text, rubric jsonb)로 분리하는 편이 낫다.
  - 토론 3라운드와 도구 호출은 메시지 단위 자식 테이블로 둔다. 컬럼은 conversation_id, seq, role(human/ai/tool), content, tool_calls jsonb이고 (conversation_id, seq)에 인덱스를 둔다.
  - 한 행을 단일 턴 샘플로 쓰려면 요청 단위 id로 질의, 검색 결과, 최종 응답이 모두 조인되어야 한다. SSE는 완료 시점에 합친 최종 response를 한 번 확정 기록해야 한다.
- 스키마 요소: SingleTurnSample · MultiTurnSample · user_input · retrieved_contexts · response · reference · rubric · HumanMessage · AIMessage · ToolMessage · ToolCall · tool_calls · name · args · content
- 주의점: Ragas의 파이썬 클래스 정의라서 저장 구조(타입, 인덱스, 파티션, 보존)에 대한 근거는 없고, 로그에 어떤 필드가 있어야 하는지만 알려 준다. 요청에서 언급된 reference_contexts는 이 페이지 본문 예시에서 확인하지 못했다.

## [A047] Schemas (Ragas evaluation schema reference)

- 출처: Ragas (vibrantlabsai/ragas), 2026, https://docs.ragas.io/en/latest/references/evaluation_schema/
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - SingleTurnSample은 user_input, retrieved_contexts, reference_contexts, retrieved_context_ids, reference_context_ids, response, multi_responses, reference, rubric, persona_name, query_style, query_length를 모두 Optional로 둔다. BaseSample.to_dict는 None인 필드를 뺀다.
  - MultiTurnSample은 user_input을 HumanMessage, AIMessage, ToolMessage 목록으로 둔다. 검증 규칙은 ToolMessage 앞에 tool_calls가 있는 AIMessage가 있어야 한다는 것이다.
  - 메시지 타입은 type이 human, ai, tool인 세 종류다. AIMessage는 tool_calls(name, args dict 목록)와 metadata(dict)를 가진다.
  - EvaluationResult는 scores(dict 목록), dataset, binary_columns, cost_cb, traces, ragas_traces, run_id(UUID)를 가지며 total_tokens, total_cost, to_pandas를 제공한다. 데이터셋은 CSV, JSONL, pandas, HF Dataset으로 내보낸다.
- 설계에 주는 것:
  - 평가 내보내기용 뷰는 Ragas 필드명(user_input, retrieved_contexts, response, reference)에 맞춰 컬럼 별칭을 만들면 바로 from_list로 읽힌다. retrieved_contexts는 text[], retrieved_context_ids는 text[]로 맞춘다.
  - 페르소나 토론의 메시지 로그는 turn 테이블로 두고 role(human, ai, tool) 컬럼과 순서 컬럼을 둔다. AI 행에는 tool_calls jsonb(name, args)와 metadata jsonb를 둔다. tool 행은 직전이 tool_calls가 있는 ai 행이어야 한다는 Ragas 검증 규칙을 내보내기 전에 쿼리로 검사한다.
  - RAG 검색 로그에는 검색된 청크의 id 목록을 text[]로 따로 저장한다. Ragas가 id를 str 또는 int로 받으므로 text로 통일하면 안전하다.
  - 평가 실행 결과 테이블에는 run_id uuid, metric 이름, score, 토큰 합계, 비용 합계 컬럼을 둔다. Ragas가 run_id와 total_tokens, total_cost를 결과 단위로 다루기 때문이다.
  - 선택 필드가 전부 Optional이므로 로그의 선택 컬럼은 NULL을 허용하고, 정해지지 않은 부가 정보는 jsonb로 둔다. 내보낼 때 NULL은 생략한다.
- 스키마 요소: SingleTurnSample · MultiTurnSample · user_input · retrieved_contexts · reference_contexts · retrieved_context_ids · reference_context_ids · response · multi_responses · reference · rubric · persona_name · query_style · query_length · reference_tool_calls · reference_topics · HumanMessage · AIMessage · ToolMessage · ToolCall · tool_calls · metadata · EvaluationResult · scores · binary_columns · cost_cb · traces · ragas_traces · run_id · total_tokens · total_cost · MetricAnnotation · SingleMetricAnnotation
- 주의점: 파이썬 클래스 정의 문서라 저장소 구조나 인덱스, 파티션, 보존에 대한 내용은 없다. 운영 로그 테이블이 아니라 평가 입출력 형식 참고용이다. MetricAnnotation 상세 필드는 목차 외에 읽지 못했다.

## [A048] Design and develop a RAG solution

- 출처: Microsoft (Azure Architecture Center), 2026, https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-solution-design-and-evaluation-guide
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 이 글은 RAG 설계 시리즈의 입구다. 준비, 청킹, 청크 보강, 임베딩, 검색, 언어모델 종단 평가 단계로 나누고 단계마다 따로 평가하라고 한다. 스키마나 수치는 없다.
  - 데이터 파이프라인은 청킹, 청크 보강(title, summary, keywords 같은 메타데이터 필드), 임베딩, 저장 순서로 돈다. 오케스트레이터는 검색 질의를 만들고 상위 N개 결과를 프롬프트에 넣어 모델을 호출한다.
  - 응답 평가 지표로 groundedness, completeness, utilization, relevancy를 든다.
  - 하이퍼파라미터와 평가 결과를 문서화하고 여러 질의 결과를 집계하라고 한다. 실험을 여러 번 돌려 저장하고 평가하는 RAG experiment accelerator 저장소를 소개한다.
- 설계에 주는 것:
  - 실험 기록 테이블을 둔다. 실험 단위 한 행에 청킹 방식, 임베딩 모델, 검색 종류(vector, full text, hybrid), 인덱스 설정, top N을 JSONB 컬럼 하나로 담아 하이퍼파라미터를 남긴다. 글이 하이퍼파라미터 기록을 요구한 데서 가져온 항목이다.
  - 검색 로그와 평가 결과를 분리한다. 검색 로그에는 질의, 검색 종류, 반환 청크 id와 점수를 두고, 평가 테이블에는 groundedness, completeness, utilization, relevancy 점수 컬럼(real 또는 numeric)을 둔다. 실험 id로 조인해 질의별 집계를 한다.
  - 청크 메타데이터 테이블에는 title, summary, keywords 컬럼과 원본 문서 id, 청킹 방식 버전을 둔다. 키워드 검색용으로 keywords에 GIN 인덱스를 검토한다.
  - 단계마다 따로 평가하라고 했으므로 로그 행에 stage 컬럼(chunk, enrich, embed, retrieve, generate)을 두고 (실험 id, stage) 복합 인덱스를 둔다. 이 컬럼 구성은 글에 없고 내가 추정한 것이다.
  - 에이전트형 RAG는 검색을 도구 호출로 다루므로, 한 요청 안에서 검색이 여러 번 일어날 수 있다는 전제로 요청 id 아래 검색 호출을 1:N 행으로 쌓는다. 이 구조도 글의 직접 명시가 아니라 내 해석이다.
- 스키마 요소: title · summary · keywords · groundedness · completeness · utilization · relevancy
- 주의점: 개요 글이라 테이블, 컬럼, 타입, 수치가 전혀 없고 세부는 시리즈 하위 글에 있다. Azure AI Search 인덱스 전제이며 PostgreSQL 로그 설계와 SSE 스트리밍, 다중 페르소나 토론 로그는 다루지 않아 위 항목 일부는 내 추정이다.

## [A049] Develop a RAG Solution on Azure: Large Language Model End-to-End Evaluation Phase

- 출처: Microsoft (Azure Architecture Center). 필자: Raouf Aliouat, Rob Bagby, Paul Butler, Prabal Deb, Soubhi Hadri, Ritesh Modi, Ryan Pfalz, Mahdi Setayesh, Randy Thurman, 2025, https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/rag/rag-llm-evaluation-phase
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - LLM 응답 평가 지표 5개를 둔다: groundedness(faithfulness), completeness, utilization, relevance, correctness. 각 지표는 0~1 점수로 다루며(예: groundedness 0.9, correctness 0.4), 응답이 비결정적이라 단일 목표값 대신 목표 범위를 권한다.
  - 지표는 조합해서 읽는다. groundedness 높고 correctness 낮으면 맥락은 쓰되 결론이 틀린 것이고, utilization 0.9이면서 completeness 0.3이면 검색은 정확하나 불완전하다는 뜻이다. 그래서 점수를 한 건에 여러 개 같이 저장해야 한다.
  - 하이퍼파라미터와 평가 결과를 둘 다 기록하고, 임베딩·검색 같은 단계별(granular)과 전체 end-to-end(macro) 두 수준으로 남긴다. 평가 실행이 수백 번, 결과가 수천 건이 될 수 있어 저장을 자동화하라고 한다. 문서와 질문이 계속 바뀌므로 과거 평가 기록 보존이 필수라고 한다.
  - 책임 있는 AI 평가로 콘텐츠 안전(혐오·폭력·자해·성적), 저작권, 간접 프롬프트 주입, 개인정보 항목을 점검하고, 검색 패턴 이상을 모니터링하라고 한다. 에이전트형 RAG는 도구 선택 정확도, 요청당 도구 호출 수, 추론 단계별 end-to-end 지연을 추가로 잰다.
- 설계에 주는 것:
  - 평가 실행 이력 테이블(eval_run)과 결과 테이블(eval_result)을 나눈다. eval_run에 top_k, 청크 크기, 임베딩 모델, 프롬프트 버전, LLM 모델·온도 같은 하이퍼파라미터를 jsonb로 두고, eval_result에는 run_id, 질문 id, 지표명, 점수를 둔다. 이 문서는 하이퍼파라미터와 결과를 함께 저장하라고만 하고 스키마는 주지 않으므로 컬럼은 우리가 정한다.
  - 지표 점수는 groundedness·completeness·utilization·relevance·correctness를 numeric(4,3) 또는 real 컬럼으로 두거나, (metric, score) 행 구조로 둔다. 지표가 늘어날 수 있으면 행 구조가 낫다고 본다(추정). 조합 분석(groundedness 대비 correctness)이 쉬워야 하므로 같은 run_id·질문 id로 묶어 조회할 인덱스를 둔다.
  - 단계별(검색, 청킹, 임베딩)과 전체 end-to-end 평가를 같은 테이블에 stage 컬럼으로 구분하거나 테이블을 나눈다. 우리는 RAG 검색 로그와 토론 3라운드가 있어 stage와 round 컬럼이 자연스럽다.
  - 과거 평가는 지우지 않고 보존한다. 평가 이력은 append-only로 쓰고, 문서 세트 버전과 질문 세트 버전을 run에 함께 남겨 시간이 지나도 비교 가능하게 한다.
  - 에이전트 단계 로그에 도구 호출 횟수와 단계별 지연(ms)을 컬럼으로 둔다. 비결정성 때문에 같은 입력을 여러 번 돌린 점수를 저장해 범위를 계산할 수 있게 sample_index 같은 컬럼을 둔다. LLM이 채점자인 경우 채점 모델 이름도 기록한다.
- 스키마 요소: groundedness · faithfulness · completeness · utilization · relevance · correctness · top-k · hyperparameters
- 주의점: 이 글은 평가 지표와 해석법을 설명할 뿐 테이블·컬럼 스키마, 인덱스, 보존 기간은 전혀 제시하지 않아 설계 시사점은 대부분 내 추론이다. 또한 오프라인 평가용이라 운영 중 요청 로그(SSE 스트리밍, 지연, 토큰)에는 직접 맞지 않는다.

## [A050] Systematically Improving Your RAG

- 출처: Jason Liu (jxnl.co), 2024, https://jxnl.co/writing/2024/05/22/systematically-improving-your-rag/
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 합성 질문을 청크마다 만들어 검색 기준선을 잰다. 에세이는 전문검색과 임베딩 성능이 같고 전문검색이 약 10배 빨랐다. 저장소 이슈 데이터는 recall이 전문검색 약 55%, 임베딩 약 65%였다.
  - 피드백 문구가 모호하면 어조·지연 때문에 오답이 아닌 답에도 thumbs down이 달린다. 문구를 'Did we answer the question correctly? Yes or no.'로 바꿔야 평가 데이터셋으로 쓸 수 있었다.
  - 질의를 주제(topic)와 능력(capability)으로 분류해 군집별 불만족 건수와 확률을 정기적으로 계산한다. 새 고객 온보딩 후 deadline 질문 비중이 2%에서 80%로 바뀐 사례가 있다.
  - 메타데이터(날짜 범위, 출처 등)를 질의에서 추출해 검색에 쓰며, 지연과 recall의 교환(recall 2배, 지연 +20%)을 합성 질문으로 재서 판단한다. 색인이 여러 곳이면 동기화가 깨져 단일 DB가 낫다고 한다.
- 설계에 주는 것:
  - 질의 로그 테이블에 user_feedback 컬럼(예 smallint, 정답 여부 yes/no 단일 질문 기준)과 feedback_at을 둔다. 어조·지연 불만은 별도 컬럼으로 분리해 섞이지 않게 한다.
  - 질의 로그에 topic, capability 분류 컬럼(text 또는 enum)을 두고 적재 시점에 태깅한다. 군집별 불만족률 집계를 위해 (topic, created_at) 인덱스를 둔다.
  - 검색 로그에 질의에서 추출한 메타데이터 필터(날짜 범위, 출처 필터)를 jsonb로 남긴다. 필터로 못 잡는 질문을 사후에 찾을 수 있다.
  - 검색 단계 로그에 검색 방식(fts, vector, hybrid), 검색 지연(ms), 반환 청크 ID 배열을 둔다. 방식별 recall과 지연 교환을 비교하는 데 쓴다.
  - 합성 평가 질문과 정답 청크 ID를 담는 별도 테이블을 두고, 운영 질의 로그와 분리해 기준선 재측정에 쓴다. 자료에 없는 보존·파티션 기준은 이 글에서 얻을 수 없다.
- 스키마 요소: synthetic questions per text chunk · precision / recall · thumbs up / thumbs down · topic clusters · capabilities · date range metadata · latency
- 주의점: 30분 대화를 바탕으로 한 개괄 글이라 테이블 스키마, 타입, 인덱스, 보존, 파티션 같은 구현 내용이 없다. 수치(97%, 55%, 65%)는 필자 사례라 우리 시스템에 일반화하기 어렵다. 멀티 에이전트 토론과 SSE 스트리밍 로그는 다루지 않는다.

## [A051] How to Systematically Improve RAG Applications

- 출처: Jason Liu, 2025, https://jxnl.co/writing/2025/01/24/systematically-improving-rag-applications/
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 검색 단계를 따로 측정해야 한다. 최종 답만 보면 검색 실패를 놓친다(absence bias). 정밀도보다 재현율이 중요하고, 재현율 50%면 절반은 정답 청크를 못 찾는다.
  - 합성 데이터로 질문→청크 쌍(청크당 5개 질문)을 만들어 재현율을 재고, 실사용 질문이 쌓이면 섞는다.
  - 전체 평균 재현율 70%가 특정 질의 유형의 5%를 숨길 수 있다. 주제, 복잡도(단일/다중 홉), 사용자 역할별로 나눠 측정하고, 실패 원인을 inventory(데이터 없음)와 capability(있으나 못 찾음)로 가른다.
  - 질의 라우팅은 tool recall/precision과 혼동 행렬로 측정한다. 사용자 피드백(좋아요/싫어요, 틀린 조각 표시, 수정)은 임베딩·리랭커 학습 데이터가 되고, 파인튜닝으로 재현율 10~30% 향상을 말한다.
- 설계에 주는 것:
  - 검색 단계 로그 테이블을 따로 둔다. 요청 id, 질의, 반환 청크 id 배열, 순위, 점수, 검색 방식(벡터/어휘/SQL 등)을 기록해야 재현율·정밀도를 사후에 계산할 수 있다.
  - 질의 로그에 분류 컬럼을 둔다. topic, complexity(single_hop/multi_hop), user_role 같은 text 또는 enum 컬럼에 인덱스를 걸어 유형별 지표 집계를 가능하게 한다. LLM 분류 결과는 나중에 채울 수 있게 nullable로 둔다.
  - 라우팅 로그를 둔다. 선택된 도구(tool)와 정답 도구(사후 라벨)를 함께 저장해 tool recall과 혼동 행렬을 뽑는다.
  - 평가용 테이블을 분리한다. 질문→정답 청크 쌍과 출처(synthetic/real)를 저장해 합성 데이터와 실사용 데이터를 구분하고, 같은 쌍으로 검색 재현율을 반복 측정한다.
  - 피드백 테이블을 만든다. 요청 id에 연결해 평점(up/down), 틀린 청크 id, 수정 텍스트를 저장한다. (query, 정답 청크, 부정 청크) 트리플 추출에 쓴다. 쓰기는 응답 경로 밖에서 비동기로 한다는 점은 자료에 없어 우리 판단이다.
- 스키마 요소: precision · recall · tool recall · doc_year=2023 · inventory · capability · (query, positive chunk, negative chunk)
- 주의점: 구체적인 테이블 스키마나 컬럼 정의는 없고 평가 방법론 중심의 글이다. 로그 저장 구조는 여기서 우리가 추론한 것이며, 토론 절차나 SSE 스트리밍 로그는 다루지 않는다.

## [A052] AI Evals: Everything You Need to Know (evals FAQ)

- 출처: Hamel Husain (hamel.dev), Shreya Shankar 등 인용, 2025-2026 (갱신형 FAQ, 정확한 판 날짜는 확인하지 못함), https://hamel.dev/blog/posts/evals-faq/
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - trace는 단일 사용자 질의부터 최종 응답까지 모든 행동, 메시지, 도구 호출, 검색 문서를 담은 완전한 기록이다. 벤더마다 trace와 span 정의가 다르다.
  - 멀티 에이전트 흐름은 요청마다 session 또는 trace ID를 붙이고, 모든 메시지를 출처(어느 에이전트나 도구), trace ID, 순서 위치와 함께 기록해야 전체 경로를 복원할 수 있다.
  - 리뷰 절차는 다양한 trace 약 100개 수집, 최소 30개 직접 주석(open coding), 실패 분류(axial coding) 순서다. 첫 번째 상류 실패만 먼저 주석한다. 이후 주 10~20개, 2~4주 주기로 100개 이상 신규 trace를 본다.
  - trace 샘플링은 무작위, 군집, 데이터 분석(지연이나 도구 수 극단값), 분류기 플래그, 사용자 피드백 방식이 있다. 매 배치에 무작위를 섞고, 재시도가 많거나 유난히 긴 세션 같은 이상치를 본다. RAG는 검색(Recall@k, Precision@k, MRR)과 생성(맥락 관련성, 답변의 맥락 충실도, 답변의 질문 적합성)을 따로 평가한다.
- 설계에 주는 것:
  - 한 사용자 요청 단위의 trace_id를 모든 로그 테이블의 공통 키로 두고, 그 아래에 에이전트 서버와 게이트웨이 단계를 잇는 span 형 행(parent_span_id, source, seq)을 둔다. 토론 3라운드와 페르소나는 같은 trace_id 아래 round, persona 컬럼으로 구분하는 안을 검토한다(자료는 trace_id, 출처, 순서 위치만 말하고 컬럼명은 지정하지 않는다).
  - 각 행에 출처(agent, tool, 서버 이름)와 trace 내 순번(seq) 컬럼을 두어 (trace_id, seq) 인덱스로 한 요청의 전체 경로를 순서대로 복원할 수 있게 한다.
  - RAG는 검색 단계 행에 질의, 반환 문서 ID와 순위, 점수를 남겨 Recall@k, Precision@k, MRR을 사후 계산할 수 있게 하고, 생성 단계 행에는 사용한 맥락과 답변을 남겨 충실도 평가가 가능하게 한다. 검색 결과 본문은 큰 JSONB나 별도 테이블로 분리하는 편이 낫다.
  - 샘플링과 이상치 탐색용 요약 컬럼(총 지연, 도구 호출 수, 재시도 수, 사용자 피드백, 자동 평가기 플래그, 에러 여부)을 trace 단위 행에 두고 인덱스를 건다. 사람 주석(첫 상류 실패 여부, 실패 유형 라벨, 메모)을 붙일 별도 annotation 테이블도 trace_id로 연결해 둔다.
  - 큰 trace는 점진적 공개를 전제로 대화 본문과 도구 출력을 분리 저장해, 목록 조회에서는 가벼운 컬럼만 읽고 상세만 펼쳐 읽게 한다. 자료에 보존 기간, 파티션, 쓰기 방식에 대한 수치는 없다.
- 스키마 요소: trace ID · session ID · trace 내 순서 위치 (position in the sequence) · 메시지 출처 (which agent or tool) · annotations.json (주석 파일) · Recall@k · Precision@k · MRR
- 주의점: 저장 스키마가 아니라 평가 절차 중심의 실무 조언이라 테이블 정의, 타입, 파티션, 보존, 쓰기 방식 근거는 거의 없고 위 설계 시사점 상당수는 자료 내용에서 추론한 것이다. 토론 3라운드, SSE 스트리밍 청크 같은 우리 구조에 대한 직접 언급도 없다.

## [A053] Ingestion Pipeline + Document Management

- 출처: LlamaIndex (공식 개발자 문서), 미확인 (페이지에 날짜 없음), https://developers.llamaindex.ai/python/examples/ingestion/document_management_pipeline/
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - docstore를 붙이면 document.doc_id 또는 node.ref_doc_id를 기준으로 중복 문서를 찾는다. 내부적으로 doc_id -> document_hash 맵을 저장한다.
  - 같은 doc_id가 다시 들어왔을 때 해시가 바뀌었으면 다시 처리하고, 해시가 같으면 건너뛴다.
  - 벡터 저장소가 없으면 중복 입력 검사만 하는 duplicates_only 전략으로 바뀌고, 벡터 저장소가 있어야 upsert가 된다.
  - 예제 결과: 파일 3개 중 수정 1개와 신규 1개만 노드 2개로 재적재됐고, docstore는 문서 3개를 추적했다. 캐시와 docstore는 persist로 저장하며, 원격 docstore로 Redis와 MongoDB가 언급된다.
- 설계에 주는 것:
  - 적재 대상 문서 테이블에 안정적인 문서 식별자(doc_id, 예: 파일명 기반 결정적 ID)와 content_hash 컬럼을 두고 doc_id를 UNIQUE로 잡는다. 같은 문서 재적재 여부를 이 둘로 판정한다.
  - 적재 쓰기 규칙은 INSERT ... ON CONFLICT (doc_id) DO UPDATE ... WHERE documents.content_hash IS DISTINCT FROM EXCLUDED.content_hash로 둔다. 해시가 같으면 갱신하지 않고 건너뛴 것으로 센다.
  - 적재 실행 로그(ingest_run 류)에 처리 결과 구분(신규·변경·건너뜀)과 건수 컬럼을 두면 중복 건너뜀을 추적할 수 있다. 이 컬럼명은 자료에 없고 제안이다.
  - 청크(노드)는 원본 문서를 가리키는 ref_doc_id를 가진다. 문서가 바뀌면 그 doc_id의 청크를 찾아 지우고 다시 넣을 수 있도록 chunks.doc_id에 인덱스를 둔다. 이 삭제 규칙은 LlamaIndex의 upsert 가이드에 있는 것으로 이 페이지에는 직접 없다.
  - 해시 맵은 로그가 아니라 상태 테이블이다. 추가 전용 이벤트 로그와 분리하고 doc_id당 한 행으로 유지한다.
- 스키마 요소: doc_id · document_hash · node.ref_doc_id · docstore · IngestionPipeline · SimpleDocumentStore · RedisDocumentStore · MongoDocumentStore · filename_as_id=True · duplicates_only · upserts
- 주의점: 짧은 사용 예제 페이지라 DB 스키마, 해시 알고리즘, 인덱스, 보존 정책은 나오지 않고 Redis·MongoDB·메모리 docstore 기준이다. PostgreSQL 컬럼 설계는 이 개념을 옮긴 제안이며 자료에 직접 있는 내용이 아니다.

## [C013] onyx-dot-app/onyx backend/onyx/db/models.py (적재 시도·검색·채팅 로그 모델)

- 출처: Onyx (onyx-dot-app), 2026, https://github.com/onyx-dot-app/onyx
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 적재 한 번을 index_attempt 한 행으로 두고 status, new_docs_indexed·total_docs_indexed·docs_removed_from_index, error_msg, full_exception_trace(실패 시만), checkpoint_pointer, total_batches·completed_batches·total_chunks, poll_range_start/end, celery_task_id, cancellation_requested를 한 행에 모은다. 다시 시작에 쓰는 checkpoint 본문은 DB가 아니라 FileStore에 두고 포인터만 저장한다.
  - 문서별 실패는 index_attempt_errors에 따로 둔다. is_resolved, resolved_reason(enum), resolved_by_index_attempt_id(ON DELETE SET NULL), resolved_at로 해소 이력을 남기고, 미해소 행만 부분 인덱스(WHERE NOT is_resolved)로 찾는다.
  - 단계별 소요시간은 이벤트 행이 아니라 index_attempt_stage_metric에 (index_attempt_id, stage)당 1행으로 집계만 둔다. event_count, total_duration_ms, m2_duration_ms(Welford/Chan), min/max, time_first_event/time_last_event를 저장하고 UNIQUE 제약으로 upsert 한다. 개별 표본은 저장하지 않는다.
  - 채팅 쪽은 chat_message(response_status, response_failure, request_params JSONB, token_count, citations JSONB, error, time_sent), tool_call(parent_tool_call_id 자기참조, turn_number, tab_index, operation_status, tool_call_arguments JSONB, tool_call_tokens), search_doc(document_id, chunk_ind, score, is_relevant, relevance_explanation), search_query(query, query_expansions TEXT[]), 피드백 테이블 2개로 나뉜다.
- 설계에 주는 것:
  - 실행 단위 한 건(문서 적재 시도, 토론 1회)을 부모 행으로 두고 상태·건수·error_msg·full_exception_trace(실패 때만 채움)·시작/끝 시각을 한 행에 둔다. 문서별·단계별 세부는 자식 테이블로 뺀다. 우리 토론은 debate_run 부모 + round/persona 자식으로 옮길 수 있다.
  - 적재 문서별 실패는 ingest_error 같은 별도 테이블에 두고 is_resolved, resolved_reason, resolved_by_attempt_id(SET NULL), resolved_at을 둔다. 인덱스는 (cc_pair_id, document_id) WHERE NOT is_resolved 부분 인덱스로 미해소 건만 가볍게 찾는다.
  - 단계별 소요시간(임베딩, 청킹, 검색, 라운드별 LLM 호출)은 (run_id, stage) 유일 키의 집계 행(count, sum, M2, min, max, first/last 시각)으로 upsert 하면 행 수가 늘지 않는다. 대신 p95 같은 분위수와 개별 표본은 못 구한다. 필요하면 원시 이벤트 테이블을 따로 둔다.
  - RAG 검색 결과는 검색 호출당 문서 행(document_id, chunk_ind, score, is_relevant, rank)으로 저장하고 본문은 저장하지 않는다. 재현이 필요하면 재검색한다. 질의 확장은 TEXT[] 한 컬럼, 인용은 {번호: search_doc_id} JSONB 한 컬럼으로 둔다. 피드백(clicked, document_rank, 긍정/부정)은 별도 테이블로 분리한다.
  - LLM 호출·도구 호출은 tool_call처럼 parent_tool_call_id 자기참조 + turn_number(같으면 병렬, 다르면 순차) + tab_index로 트리를 표현한다. 요청 파라미터는 request_params JSONB, 상태는 enum을 native_enum=False(VARCHAR)로 둬서 값 추가 시 마이그레이션 부담을 줄인다.
- 스키마 요소:
  - backend/onyx/db/models.py: class IndexAttempt, __tablename__ = "index_attempt"
  - index_attempt.connector_credential_pair_id: ForeignKey("connector_credential_pair.id"), nullable=False, index=True
  - index_attempt.status: Enum(IndexingStatus, native_enum=False, index=True)
  - index_attempt.new_docs_indexed / total_docs_indexed / docs_removed_from_index: Integer, default=0
  - index_attempt.error_msg: Text (status=failed 일 때만)
  - index_attempt.full_exception_trace: Text (처리 안 된 예외일 때만)
  - index_attempt.search_settings_id: ForeignKey("search_settings.id", ondelete="SET NULL")
  - index_attempt.poll_range_start / poll_range_end: DateTime(timezone=True)
  - index_attempt.checkpoint_pointer: String (FileStore 포인터)
  - index_attempt.connector_config_hash: String (sha256)
  - index_attempt.celery_task_id: String; cancellation_requested: Boolean
  - index_attempt.total_batches / completed_batches / total_failures_batch_level / total_chunks: Integer
  - index_attempt.stubs_listed / stubs_skipped: Integer; is_backfill / is_synthetic_seed / from_beginning: Boolean; connector_config_override: JSONB
  - backend/onyx/db/models.py: class IndexAttemptError, __tablename__ = "index_attempt_errors"
  - index_attempt_errors.index_attempt_id: ForeignKey("index_attempt.id"), nullable=False, index=True
  - index_attempt_errors.document_id / document_link / entity_id / error_type: String
  - index_attempt_errors.failed_time_range_start / failed_time_range_end: DateTime(timezone=True)
  - index_attempt_errors.failure_message: Text; is_resolved: Boolean default False
  - index_attempt_errors.resolved_reason: Enum(IndexAttemptErrorResolvedReason, native_enum=False)
  - index_attempt_errors.resolved_by_index_attempt_id: ForeignKey("index_attempt.id", ondelete="SET NULL")
  - index_attempt_errors.resolved_at / time_created: DateTime(timezone=True), time_created server_default=func.now()
  - index_attempt_errors.reader_hints: postgresql.ARRAY(String)
  - Index ix_index_attempt_errors_unresolved_cc_pair_document (connector_credential_pair_id, document_id) postgresql_where=text("NOT is_resolved")
  - Index ix_index_attempt_errors_resolved_by_index_attempt_id (resolved_by_index_attempt_id) postgresql_where=text("resolved_by_index_attempt_id IS NOT NULL")
  - backend/onyx/db/models.py: class IndexAttemptStageMetric, __tablename__ = "index_attempt_stage_metric"
  - index_attempt_stage_metric.index_attempt_id: ForeignKey("index_attempt.id", ondelete="CASCADE"), index=True
  - index_attempt_stage_metric.stage: Enum(IndexAttemptStage, native_enum=False, length=40)
  - index_attempt_stage_metric.event_count / total_duration_ms / min_duration_ms / max_duration_ms: BigInteger; m2_duration_ms: Float
  - index_attempt_stage_metric.time_first_event / time_last_event: DateTime(timezone=True)
  - UniqueConstraint(index_attempt_id, stage, name="uq_index_attempt_stage_metric_attempt_stage")
  - class CCPairRunResolution, __tablename__ = "cc_pair_run_resolution" (PK run_kind + attempt_id, resolved_at, resolved_by_user_id)
  - class ChatMessage, __tablename__ = "chat_message"; Index ix_chat_message_chat_session_id (chat_session_id)
  - chat_message.response_status (RunStatus enum), response_failure (PydanticType RunFailure), request_params JSONB, token_count Integer, citations JSONB (Mapped dict[int,int], 인용 번호 -> SearchDoc id), error Text, time_sent DateTime(timezone=True) server_default now(), parent_message_id FK index=True, chat_session_id FK ondelete CASCADE
  - class ToolCall, __tablename__ = "tool_call": operation_status, result, chat_session_id, parent_chat_message_id (index=True, CASCADE), parent_tool_call_id (자기참조, CASCADE), turn_number Integer, tab_index Integer, tool_id Integer (FK 아님), tool_call_id String, tool_call_arguments JSONB, tool_call_tokens Integer, generated_images JSONB
  - class SearchDoc, __tablename__ = "search_doc": document_id String, chunk_ind Integer, semantic_id, link, blurb, boost Integer, source_type, hidden Boolean, doc_metadata JSONB, score Float, match_highlights ARRAY(String), updated_at, is_internet, file_id, is_relevant Boolean nullable, relevance_explanation String
  - association tables ChatMessage__SearchDoc, ToolCall__SearchDoc (position 컬럼으로 반환 순서 보존)
  - class SearchQuery, __tablename__ = "search_query": id UUID PK, user_id FK(user.id, CASCADE), query String, query_expansions ARRAY(String), created_at server_default now()
  - class DocumentRetrievalFeedback, __tablename__ = "document_retrieval_feedback": chat_message_id (SET NULL), document_id FK, document_rank Integer, clicked Boolean, feedback enum SearchFeedbackType
  - class ChatMessageFeedback, __tablename__ = "chat_feedback": chat_message_id (SET NULL), is_positive, required_followup, feedback_text Text, predefined_feedback String
- 주의점: models.py만 읽었고 backend/alembic/versions/ 마이그레이션은 열지 않았다(인덱스 생성 시점·파티션 여부 확인 못 함). 모델 어디에도 파티션이 없고 보존 기간은 코드 주석(chat_message 인덱스 주석의 retention/GC 삭제)에만 언급되며, 로그 전용 설계가 아니라 제품 기능 모델이라 토론 라운드·페르소나·SSE 이벤트 구조는 없다.

## [C014] infiniflow/ragflow (internal/entity Go 엔티티: ingestion_task, document, dataset_version_change, conversation_history)

- 출처: InfiniFlow, 2026, https://github.com/infiniflow/ragflow
- 열람 수준: partial
- 근거 수준: production_case
- 핵심 내용:
  - ingestion_task는 문서당 한 행이다(document_id 유니크 인덱스). status, component_total(진행률 분모, 파이프라인 컴파일 때 한 번 기록), pipeline_log_id(현재 실행이 소유한 로그 행)를 가진다.
  - ingestion_task_log는 그 아래 단계 이벤트를 쌓는 추가 전용 표다. 컬럼은 task_id, pipeline_log_id, checkpoint(JSON), phase(int), event_type(int, 기본 4), component(size 64, 인덱스), message(text)이다. PK는 자동 증가 정수이다.
  - document는 현재 상태 요약만 둔다. progress(float), progress_msg, process_begin_at, process_duration, content_hash(size 32), pipeline_version_id, token_num, chunk_num이 있다. 실행 결과의 원본은 task에 두고, 복원(restore)은 restored_version이라는 별도 표지로 구분한다.
  - dataset_version_change는 별도 테이블이 아니다. dataset_version.changes 안의 JSON 배열이다. 항목은 entity(document/chunk/artifact), action(add/update/delete/parse/restore/rename/enable/disable), doc_id, chunk_id, name, previous_name이며, 수천 청크를 건드리므로 기록 개수에 상한을 두고 카운터가 전체를 말한다.
- 설계에 주는 것:
  - 적재 로그를 3층으로 나눈다. 실행 한 건(문서당 task 행: status, component_total), 단계 이벤트(추가 전용 task_log), 문서 현재값(progress, content_hash)이다. 우리 쪽도 run 행과 event 행을 분리하고, 같은 문서의 재실행은 run_id로 구분한다.
  - 이벤트 표 컬럼은 run_id(FK), seq(bigserial), phase(smallint), event_type(smallint), component(varchar 64), message(text), checkpoint(jsonb)로 둔다. 인덱스는 (run_id, seq)와 component에 둔다. 토론 3라운드의 persona·round도 phase와 component로 매핑할 수 있다.
  - 진행률 분모(component_total)를 run 행에 한 번만 기록해 두면, 프런트가 단계를 세지 않아도 퍼센트를 계산한다. 토론 절차의 총 단계 수나 라운드 수를 run 행에 같이 저장하는 데 쓴다.
  - 재실행 시 늦게 도착한 쓰기가 새 실행의 행을 덮지 않도록 현재 실행의 로그 ID를 run에 묶는 방식(pipeline_log_id)을 쓴다. 우리도 run_id를 모든 쓰기 조건에 넣어 낡은 실행의 쓰기를 막는다.
  - 변경 이력처럼 한 행 안에 묶이는 항목은 jsonb 배열로 넣되 개수 상한을 둔다. 개별 항목을 가로질러 조회할 일이 없을 때만 적합하다. 대화 메시지는 (conversation_id, position) 복합 PK와 usage·elapsed_ms·prompt 컬럼으로 토큰·지연을 같은 행에 남긴다.
- 스키마 요소:
  - internal/entity/ingestion_task.go: IngestionTask(table ingestion_task): id size32 PK; user_id size32 not null index idx_ingestion_task_user_id; document_id size32 not null uniqueIndex idx_ingestion_task_document_id; dataset_id size32 not null index idx_ingestion_task_dataset_status priority1; schema longtext(JSONMap); status size32 not null index idx_ingestion_task_dataset_status priority2 + index idx_ingestion_task_status; component_total int default 0; pipeline_log_id size32 nullable
  - internal/entity/ingestion_task.go: IngestionTaskLog(table ingestion_task_log): id int PK autoIncrement index idx_ingestion_task_log_pipeline_id priority2; task_id size32 not null index; pipeline_log_id size32 nullable index idx_ingestion_task_log_pipeline_id priority1; checkpoint longtext(JSONMap) not null; phase int; event_type int not null default 4; component size64 index; message text; BaseModel
  - internal/entity/document.go: Document(table document): id, kb_id size256 index, pipeline_id, pipeline_version_id size32 index, parser_config longtext, progress float64 default 0 index, progress_msg longtext, process_begin_at time index, process_duration float64 default 0, content_hash size32 index default '', token_num int64 index, chunk_num int64 index, restored_version int64 nullable, status size1 default '1'
  - internal/entity/dataset_version_change.go: DatasetVersionChange (JSON, stored in dataset_version.changes): doc_id, entity(document|chunk|artifact), action(add|update|delete|parse|restore|rename|enable|disable), chunk_id, commit_id, name, previous_name, meta_changes[MetadataFieldChange{key,before,after}]
  - internal/entity/conversation_history.go: conversation_message(PK conversation_id size32 + position int; composite index message_lookup on conversation_id, message_id, role, position; FK conversation_id references chat session ON DELETE CASCADE); fields message_id, role, content longtext, content_type, status, thumb_up, feedback, created_at float, prompt longtext, usage longtext JSON, elapsed_ms float, reference longtext JSON, metadata longtext
  - internal/entity/conversation_history.go: conversation_reference(PK conversation_id + position; reference longtext not null; message_position int); api_4_conversation_message, api_4_conversation_reference 는 API 대화용 같은 구조
- 주의점: GORM 엔티티 태그만 읽었고 실제 DDL, 마이그레이션, 파티션, 보존 정책, 이벤트 코드값(event_type 4의 의미)은 확인하지 못했다. MySQL 계열(longtext) 기준이라 PostgreSQL의 jsonb·파티션으로 옮길 때 다시 설계해야 한다. 요청의 파일 중 DB 모델 파일은 api/db/db_models.py가 아니라 Go 엔티티로 읽었다.

## [C015] SciPhi-AI/R2R (documents.py, chunks.py, conversations.py)

- 출처: SciPhi-AI, 2025, https://github.com/SciPhi-AI/R2R
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - documents 테이블 하나에 version(TEXT), ingestion_status·extraction_status(TEXT, 기본 'pending'), ingestion_attempt_number(INT, 기본 0), created_at·updated_at(TIMESTAMPTZ)을 두어 적재 상태와 재시도 횟수를 한 행으로 관리한다. 별도 적재 이력 테이블은 없다.
  - 상태 갱신은 serializable 트랜잭션에서 SELECT ... FOR UPDATE로 행을 잠근 뒤 한다. 상태가 'success'가 아닌 것에서 'success'로 바뀌거나 새 시도 번호가 더 클 때만 ingestion_attempt_number를 db값+1로 올린다 (documents.py:210-250).
  - 대화 로그는 conversations(id, user_id, created_at, name)와 messages(id, conversation_id, parent_id, content JSONB, metadata JSONB, created_at) 두 테이블이다. parent_id 자기참조 FK로 분기 가능한 트리를 만들고 본문은 JSONB에 둔다 (conversations.py:83-101).
  - 인덱스는 최소다. documents는 collection_ids GIN과 generated tsvector GIN이고, chunks는 document_id·owner_id B-tree와 collection_ids·text GIN이다. messages·conversations에는 CREATE INDEX가 없고 파티션도 없다.
- 설계에 주는 것:
  - 문서 적재처럼 상태가 바뀌는 대상은 상태 컬럼 + attempt 정수 + updated_at을 가진 현재 상태 테이블 한 개로 두고, 변경 이력은 append-only 이벤트 테이블로 따로 둔다. R2R은 이력 테이블이 없어서 재시도의 개별 시각과 실패 사유가 남지 않으므로 그 부분은 보강해야 한다.
  - 토론 3라운드·페르소나 메시지는 messages처럼 id, conversation_id FK, parent_id 자기참조, content JSONB, metadata JSONB, created_at 구조를 쓰되, round·persona는 JSONB가 아니라 별도 컬럼으로 빼 인덱스를 걸 수 있게 한다.
  - 상태 전이와 시도 번호 증가는 같은 트랜잭션에서 FOR UPDATE로 잠그고 처리해 동시 재적재가 시도 번호를 중복 증가시키지 못하게 한다.
  - 상태 값은 TEXT로 두고 전이 규칙을 코드에서 검사한다. 우리는 CHECK 제약이나 enum으로 값 집합을 DB에서 막는 쪽이 안전하다. R2R은 제약이 없다.
  - R2R의 messages는 인덱스·파티션·보존 정책이 없어 대량 로그에 그대로 못 쓴다. 우리 LLM 호출·SSE 로그는 created_at 기준 월 파티션, (conversation_id, created_at) 인덱스, 보존 기간 DROP PARTITION을 따로 설계해야 한다.
- 스키마 요소:
  - py/core/providers/database/documents.py:94 CREATE TABLE documents: id UUID PRIMARY KEY, collection_ids UUID[], owner_id UUID, type TEXT, metadata JSONB, title TEXT, summary TEXT NULL, summary_embedding vector NULL, version TEXT, size_in_bytes INT, ingestion_status TEXT DEFAULT 'pending', extraction_status TEXT DEFAULT 'pending', created_at TIMESTAMPTZ DEFAULT NOW(), updated_at TIMESTAMPTZ DEFAULT NOW(), ingestion_attempt_number INT DEFAULT 0, raw_tsvector tsvector GENERATED ALWAYS AS (...) STORED, total_tokens INT DEFAULT 0
  - documents.py:117 idx_collection_ids_{project} USING GIN (collection_ids); idx_doc_search_{project} USING GIN (raw_tsvector)
  - py/core/providers/database/chunks.py:166 CREATE TABLE chunks: id UUID PRIMARY KEY, document_id UUID, owner_id UUID, collection_ids UUID[], vec(vector_col), vec_binary(binary_col), text TEXT, metadata JSONB, fts tsvector GENERATED ALWAYS AS (to_tsvector('english', text)) STORED
  - chunks.py:177-180 idx_vectors_document_id (document_id), idx_vectors_owner_id (owner_id), idx_vectors_collection_ids GIN, idx_vectors_text GIN (to_tsvector('english', text))
  - py/core/providers/database/conversations.py:83 CREATE TABLE conversations: id UUID PRIMARY KEY DEFAULT uuid_generate_v4(), user_id UUID, created_at TIMESTAMPTZ DEFAULT NOW(), name TEXT
  - conversations.py:92 CREATE TABLE messages: id UUID PRIMARY KEY DEFAULT uuid_generate_v4(), conversation_id UUID NOT NULL, parent_id UUID, content JSONB, metadata JSONB, created_at TIMESTAMPTZ DEFAULT NOW(), FOREIGN KEY (conversation_id) REFERENCES conversations(id), FOREIGN KEY (parent_id) REFERENCES messages(id)
  - documents.py:214 SELECT ingestion_attempt_number, ingestion_status ... WHERE id = $1 FOR UPDATE (async with conn.transaction(isolation='serializable'))
  - py/migrations/versions/: 2fac23e4d91b_migrate_to_document_search.py, 3efc7b3b1b3d_add_total_tokens_count.py, 7eb70560f406_add_limits_overrides_to_users.py, 8077140e1e99_v3_api_database_revision.py, c45a9cf6a8a4_add_user_and_document_count_to_.py, d342e632358a_migrate_to_asyncpg.py (파일 이름만 확인, 내용은 열지 않음)
- 주의점: R2R은 RAG 제품의 업무 데이터 스키마이고 로그·추적 전용 설계가 아니다. 이력 테이블, 파티션, 보존 정책, 토큰·지연 같은 LLM 호출 로그가 없다. 마이그레이션 파일은 이름만 확인했고, 저장소의 지연·비용 로그 테이블 등 다른 파일은 열지 않았다.

## [C016] HKUDS/LightRAG lightrag/kg/postgres_impl.py (LIGHTRAG_DOC_STATUS)

- 출처: HKUDS (University of Hong Kong Data Intelligence Lab), 2026, https://github.com/HKUDS/LightRAG
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 문서 적재 상태를 한 표 LIGHTRAG_DOC_STATUS에 둔다. PK는 (workspace, id)이고 status varchar(64), error_msg TEXT, chunks_count int4, chunks_list JSONB로 상태·실패·청크 목록을 함께 저장한다 (postgres_impl.py:10744).
  - 중복 적재 판별용 content_hash TEXT 컬럼과 (workspace, content_hash) 부분 인덱스가 있다. 조건은 content_hash IS NOT NULL AND <> ''이다 (2446-2457행). 주석에 SHA-256 64자 hex를 쓰되 알고리즘이 바뀌어도 스키마를 안 바꾸려고 TEXT를 택했다고 적혀 있다.
  - 한 번의 업로드 묶음을 track_id varchar(255)로 묶고 idx_lightrag_doc_status_track_id 인덱스를 둔다 (2259행). metadata JSONB는 기본값 '{}'이다.
  - 목록·대시보드 조회용으로 (workspace, status, updated_at DESC), (workspace, status, created_at DESC), (workspace, updated_at DESC) 복합 인덱스를 CREATE INDEX CONCURRENTLY로 만든다 (3049-3060행). 컬럼은 ALTER TABLE ADD COLUMN으로 점진 마이그레이션한다.
- 설계에 주는 것:
  - 적재 로그는 이벤트 누적이 아니라 문서당 한 행 상태 표로 둘 수 있다. 우리 documents_ingest_status는 PK (workspace_id, doc_id), status varchar, error_msg TEXT, chunks_count int, created_at/updated_at으로 구성한다. 재시도 이력이 필요하면 별도 이벤트 표를 추가한다.
  - 중복 적재 판별은 content_hash TEXT 컬럼과 (workspace, content_hash) WHERE content_hash IS NOT NULL AND content_hash <> '' 부분 인덱스로 한다. 해시 알고리즘이 바뀌어도 스키마를 바꾸지 않도록 길이 제한 없는 TEXT를 쓴다.
  - 업로드 한 번에 여러 문서가 들어오는 흐름은 track_id 컬럼과 단일 인덱스로 묶어 추적한다. 에이전트 서버의 요청 단위 추적 id와 같은 방식으로 쓸 수 있다.
  - 상태별 목록 화면에 맞춘 (workspace, status, updated_at DESC) 복합 인덱스를 둔다. 운영 중인 큰 표에는 CREATE INDEX CONCURRENTLY로 락 없이 만든다.
  - 가변 부가 정보는 metadata JSONB DEFAULT '{}'로 두고, 자주 거르는 값(status, track_id, content_hash)은 전용 컬럼으로 뺀다. 이 자료에는 파티션과 보존 기간 정책이 없다.
- 스키마 요소:
  - lightrag/kg/postgres_impl.py:10744 TABLES["LIGHTRAG_DOC_STATUS"] CREATE TABLE LIGHTRAG_DOC_STATUS (workspace varchar(255) NOT NULL, id varchar(255) NOT NULL, content_summary varchar(255) NULL, content_length int4 NULL, chunks_count int4 NULL, status varchar(64) NULL, file_path TEXT NULL, chunks_list JSONB NULL DEFAULT '[]'::jsonb, track_id varchar(255) NULL, metadata JSONB NULL DEFAULT '{}'::jsonb, error_msg TEXT NULL, content_hash TEXT NULL, created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP, updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP, CONSTRAINT LIGHTRAG_DOC_STATUS_PK PRIMARY KEY (workspace, id))
  - idx_lightrag_doc_status_track_id ON LIGHTRAG_DOC_STATUS (track_id)
  - idx_lightrag_doc_status_workspace_content_hash ON LIGHTRAG_DOC_STATUS (workspace, content_hash) WHERE content_hash IS NOT NULL AND content_hash <> ''
  - idx_lightrag_doc_status_workspace_status_updated_at ON LIGHTRAG_DOC_STATUS (workspace, status, updated_at DESC)
  - idx_lightrag_doc_status_workspace_status_created_at ON LIGHTRAG_DOC_STATUS (workspace, status, created_at DESC)
  - idx_lightrag_doc_status_workspace_updated_at ON LIGHTRAG_DOC_STATUS (workspace, updated_at DESC)
  - idx_lightrag_doc_status_ws_status_created_nf_id (postgres_impl.py:2497)
  - LIGHTRAG_FULL_ENTITIES (id, workspace, entity_names JSONB, count, create_time, update_time, PK (workspace, id))
  - LIGHTRAG_FULL_RELATIONS (id, workspace, relation_pairs JSONB, count, create_time, update_time)
- 주의점: 이 표는 문서별 최신 상태만 덮어쓰는 구조라 시간순 이벤트 로그나 LLM 호출·SSE 이력에는 맞지 않는다. 파티션, 보존, 쓰기 방식 같은 로그 운영 정책은 이 파일에서 확인하지 못했고, status 허용값(enum)과 그 값을 쓰는 코드 경로는 열어 보지 않았다.

## [C017] 1Panel-dev/MaxKB 의 대화 기록·문서 상태 Django 모델

- 출처: 1Panel-dev (MaxKB), 2025, https://github.com/1Panel-dev/MaxKB
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 대화는 application_chat(세션)과 application_chat_record(한 턴) 두 테이블로 나뉜다. 한 턴에 problem_text(10240자), answer_text(40960자), message_tokens, answer_tokens, const(총 비용), run_time(Float), index, vote_status, source(JSON), ip_address가 한 행에 들어간다.
  - 단계별 실행 상세는 별도 테이블 없이 application_chat_record.details 한 JSONField에 담는다. 키는 runtime_node_id이고 get_node_details_runtime_node_id로 꺼낸다. 집계용 값(토큰, run_time)만 정규 컬럼으로 뺀다.
  - 문서·문단 작업 상태는 TaskType 4종(EMBEDDING=1, GENERATE_PROBLEM=2, SYNC=3, TOKENIZE=4)과 State 7종('0' 대기, '1' 실행, '2' 성공, '3' 실패, '4' 취소 요청, '5' 취소됨, 'n' 무시)을 한 글자씩 이어 붙인 문자열로 status 컬럼(CharField 20, db_index)에 저장한다. 시각 등 상세는 status_meta JSONField({'state_time': {}})에 둔다.
  - 세션 테이블에 star_num, trample_num, chat_record_count, mark_sum 같은 집계 카운터를 비정규화해 두고, 일 단위 접근 수는 application_chat_user_stats에 따로 둔다. 인덱스는 거의 없고 db_index=True와 (application_id, chat_user_id) 복합 인덱스 정도다. 파티션과 보존 정책 코드는 이 두 파일에 없다.
- 설계에 주는 것:
  - 턴 단위 테이블을 하나 두고(예: llm_turn) 질문, 답변, prompt_tokens, completion_tokens, duration_ms는 정규 컬럼으로, 단계별 상세는 details JSONB 한 컬럼으로 두는 방식이 실제 제품에서 쓰인다. 우리 토론 3라운드와 페르소나 호출은 이 JSONB 안이 아니라 자식 테이블(span/step)로 빼야 라운드·페르소나별 집계와 인덱스가 가능하다. MaxKB 방식은 단순하지만 details 안쪽 조회가 어렵다.
  - 세션(chat)과 턴(chat_record)을 분리하고 턴에 index 정수를 둔다. 우리도 session/request와 call을 나누고 순번 컬럼을 둔다.
  - PK를 uuid7(시간 정렬 가능)로 쓰므로 인덱스 지역성이 좋다. 로그 테이블 PK도 uuid v7 또는 bigint identity로 두는 것이 좋다.
  - RAG 적재 작업은 task_type과 state를 문자열 하나에 압축하지 말고, 작업 행(task_type, state, started_at, finished_at, error)으로 정규화하는 편이 인덱스와 조회에 낫다. MaxKB의 압축 방식은 where 조건이 어렵다. 상태 값 목록(대기, 실행, 성공, 실패, 취소 요청, 취소됨, 무시)은 그대로 참고할 만하다.
  - 답변 길이 제한(40960자)과 NUL 문자 제거(save에서 replace('\x00',''))가 코드에 있다. PostgreSQL은 text에 \x00을 저장하지 못하므로 로그 적재 전 제거 단계가 필요하다. 투표와 비용 같은 값은 턴 행에 두되, 보존·파티션은 직접 설계해야 한다.
- 스키마 요소:
  - apps/application/models/application_chat.py: application_chat (id UUID pk default uuid7, application FK, abstract CharField 1024, chat_user_id, chat_user_type, is_deleted, asker JSONField, meta JSONField, star_num, trample_num, chat_record_count, mark_sum, source JSONField, ip_address)
  - apps/application/models/application_chat.py: application_chat_record (id UUID pk uuid7, chat FK CASCADE, vote_status CharField 10 default '-1', vote_reason, vote_other_content, problem_text CharField 10240, answer_text CharField 40960, answer_text_list ArrayField(JSONField), message_tokens IntegerField, answer_tokens IntegerField, const IntegerField, details JSONField, improve_paragraph_id_list ArrayField(UUIDField), run_time FloatField, index IntegerField, source JSONField, ip_address)
  - apps/application/models/application_chat.py: application_chat_user_stats (chat_user_id, chat_user_type, application FK, access_num, intraday_access_num; indexes [application_id, chat_user_id])
  - apps/application/models/application_chat.py: application_chat_share_link (chat FK, application FK, share_type, chat_record_ids ArrayField(UUIDField))
  - apps/application/models/application_chat.py: application_long_term_memory (application FK, chat_user_id db_index, memory TextField; unique_together application+chat_user_id)
  - apps/knowledge/models/knowledge.py: document (id uuid7, knowledge FK, name db_index, char_length, status CharField 20 db_index, status_meta JSONField default {'state_time': {}}, is_active db_index, hit_handling_method, directly_return_similarity Float 0.9, meta JSONField)
  - apps/knowledge/models/knowledge.py: paragraph (document FK, knowledge FK, content CharField 102400, title db_index, status db_index, status_meta JSONField, hit_num IntegerField, is_active db_index, position db_index, chunks ArrayField(CharField))
  - apps/knowledge/models/knowledge.py: embedding (id CharField pk, source_id db_index, source_type, is_active, embedding VectorField, search_vector SearchVectorField, meta JSONField)
  - apps/knowledge/models/knowledge.py: TaskType(EMBEDDING=1, GENERATE_PROBLEM=2, SYNC=3, TOKENIZE=4), State(PENDING '0', STARTED '1', SUCCESS '2', FAILURE '3', REVOKE '4', REVOKED '5', IGNORED 'n'), class Status
  - apps/knowledge/models/knowledge.py: problem (content db_index, hit_num), problem_paragraph_mapping, knowledge, knowledge_workflow, knowledge_workflow_version, file (sha256_hash, loid), public_file_access (index [source_type, source_id])
- 주의점: 모델 정의만 읽었고 마이그레이션, 보존 정책, 파티션, 쓰기 방식(비동기 적재 여부)은 확인하지 못했다. MaxKB는 제품 UI용 대화 기록이라 라운드·페르소나 단위의 호출 추적, 지연 분해, 비용 단가 같은 운영 관측용 설계로는 얕다.

## [C018] MarquezProject/marquez Flyway 마이그레이션 (api/src/main/resources/marquez/db/migration/)

- 출처: Marquez Project (LF AI & Data, OpenLineage 참조 구현), 2018~2023 (V1~V74), https://github.com/MarquezProject/marquez
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 원본 이벤트와 정규화 테이블을 둘 다 둔다. lineage_events(event jsonb)는 받은 그대로 보관하고, runs·run_states·dataset_versions 등은 거기서 파생한 조회용 구조다.
  - 상태 전이는 이력 테이블로 쌓는다. run_states(uuid, transitioned_at, run_uuid, state)가 전이마다 한 행이고, runs.current_run_state·start_run_state_uuid·end_run_state_uuid가 현재값을 비정규화한다.
  - 가변 부가정보는 facet 테이블에 jsonb 한 컬럼으로 넣는다. run_facets(created_at, run_uuid, lineage_event_time, lineage_event_type, name, facet JSONB)에 run_uuid 인덱스만 있다. 이 구조는 dataset_facets·job_facets에도 같다.
  - 시행착오가 마이그레이션에 남아 있다. V17.2에서 PRIMARY KEY(event_time, event)로 jsonb 전체를 키에 넣었고, V20에서 PK를 제거했다. 시간 컬럼은 V1의 TIMESTAMP에서 V73의 TIMESTAMPTZ로 전부 바뀌었다. V63에서 FK 전체에 ON DELETE CASCADE를 일괄 추가했다.
- 설계에 주는 것:
  - 원본 보존 테이블과 조회용 테이블을 나눈다. 우리 쪽은 llm_call·rag_search·debate_round 같은 이벤트를 원본 jsonb 한 테이블에 받고, 자주 보는 필드는 별도 컬럼이나 테이블로 뺀다. lineage_events는 run_id text를 쓰고 BEFORE INSERT 트리거로 run_uuid uuid를 채웠다. 처음부터 uuid 컬럼을 두면 이 트리거와 백필 UPDATE(V33)가 필요 없다.
  - 토론 3라운드 같은 진행 상태는 run_states 식으로 전이 한 건을 한 행으로 쌓는다. 부모 테이블에 current 상태와 start/end 전이 uuid를 비정규화해 목록 조회가 조인 없이 되게 한다. 인덱스는 run_states(run_uuid), runs(parent_run_uuid)를 둔다(V62). 에이전트 하위 실행을 parent_run_uuid로 묶는 근거가 된다.
  - 페르소나별·라운드별처럼 모양이 바뀌는 값은 facet 방식의 (소유자 uuid, name, facet JSONB, 이벤트 시각, 이벤트 유형) 테이블 한 개로 받는다. 인덱스는 소유자 uuid에만 건다(V59.2). jsonb 내부 GIN 인덱스는 이 저장소에 없다.
  - 시간 컬럼은 처음부터 TIMESTAMPTZ로 한다. Marquez는 V73에서 전체 테이블을 AT TIME ZONE 'UTC'로 변환하느라 뷰 DROP까지 해야 했다. 이벤트 시각(event_time)과 수신 시각(created_at, 기본값 now())을 분리하고, created_at DESC 인덱스를 둔다(V54). 늦게 도착한 이벤트 대응에 쓴다.
  - 보존 삭제는 부모 삭제로 자식이 같이 지워지게 FK에 ON DELETE CASCADE를 건다(V63). 다만 이는 대용량 로그에 맞는 방식이 아니다. 우리 쪽은 시간 파티션을 쓰고 파티션 DROP으로 지우는 편이 낫다고 판단한다. Marquez에는 파티션이 없어 이 부분은 자료에서 얻지 못했다.
- 스키마 요소:
  - api/.../migration/V1__initial_schema.sql: runs(uuid UUID PK, created_at TIMESTAMP NOT NULL, updated_at TIMESTAMP NOT NULL, job_version_uuid UUID REFERENCES job_versions(uuid), run_args_uuid UUID REFERENCES run_args(uuid), nominal_start_time TIMESTAMP, nominal_end_time TIMESTAMP, current_run_state VARCHAR(64))
  - V1: run_states(uuid UUID PK, transitioned_at TIMESTAMP NOT NULL, run_uuid UUID REFERENCES runs(uuid), state VARCHAR(64) NOT NULL)
  - V1: run_args(uuid UUID PK, created_at, args VARCHAR(255) NOT NULL, checksum VARCHAR(255) UNIQUE NOT NULL)
  - V1: dataset_versions(uuid UUID PK, created_at TIMESTAMP NOT NULL, dataset_uuid UUID REFERENCES datasets(uuid), version UUID NOT NULL, run_uuid UUID, UNIQUE (dataset_uuid, version))
  - V1: runs_input_mapping(run_uuid UUID REFERENCES runs(uuid), dataset_version_uuid UUID REFERENCES dataset_versions(uuid), PRIMARY KEY (run_uuid, dataset_version_uuid))
  - V1: job_versions_io_mapping(job_version_uuid, dataset_uuid, io_type VARCHAR(64) NOT NULL, PRIMARY KEY (job_version_uuid, dataset_uuid, io_type))
  - V17.2__open_lineage.sql: lineage_events(event_time timestamp with time zone, event jsonb, event_type text, run_id text, job_name text, job_namespace text, producer text, CONSTRAINT lineage_event_pk PRIMARY KEY(event_time, event))
  - V33__index_lineage_events_run_id.sql: ADD run_uuid uuid; INDEX lineage_events_run_id_index(run_uuid); INDEX lineage_events_job_name_index(job_name, job_namespace); TRIGGER lineage_events_run_uuid BEFORE INSERT FOR EACH ROW EXECUTE write_run_uuid()
  - V47__add_lineage_event_indexes.sql: CREATE INDEX CONCURRENTLY lineage_events_event_time on lineage_events(event_time DESC)
  - V54__lineage_events_created_at_indexed.sql: lineage_events.created_at TIMESTAMP WITH TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC')::timestamptz; INDEX lineage_events_created_at_index (created_at desc NULLS LAST)
  - V55.3__add_run_facets.sql: run_facets(created_at TIMESTAMPTZ NOT NULL, run_uuid UUID REFERENCES runs(uuid), lineage_event_time TIMESTAMPTZ NOT NULL, lineage_event_type VARCHAR(64) NOT NULL, name VARCHAR(255) NOT NULL, facet JSONB NOT NULL); INDEX run_facets_run_uuid_idx(run_uuid)
  - V59.2__facet_tables_indexes.sql: dataset_facets_dataset_uuid_index, dataset_facets_dataset_version_uuid_index, dataset_facets_run_uuid_index, job_facets_job_uuid_index, job_facets_run_uuid_index
  - V62__index_run_states_and_parent_run.sql: run_states_uuid_index ON run_states(run_uuid); runs_parent_run_uuid_index; runs_start_run_state_uuid_index; runs_end_run_state_uuid_index (runs에 parent_run_uuid, start_run_state_uuid, end_run_state_uuid 컬럼)
  - V63__alter_tables_add_on_cascade_delete.sql: run_states, run_facets, runs_input_mapping, dataset_facets, job_facets, dataset_versions, column_lineage 등 FK에 ON DELETE CASCADE
  - V66.2__alter_lineage_events_add_event_type.sql: lineage_events._event_type VARCHAR(64) DEFAULT 'RUN_EVENT'
  - V69.1__dataset_schema_versions_table.sql: dataset_schema_versions(uuid UUID PK, dataset_uuid UUID REFERENCES datasets(uuid) ON DELETE CASCADE, created_at TIMESTAMPTZ NOT NULL)
  - V73__alter_all_timestamps_to_timestamptz.sql: 전 테이블 timestamp를 TIMESTAMPTZ로 변환 (USING col AT TIME ZONE 'UTC')
- 주의점: Marquez는 계보(메타데이터) 저장소라 쓰기량이 적고 파티션·보존 정책·부분 인덱스가 전혀 없다. 초당 많은 LLM 호출·SSE 청크 로그에 그대로 옮기기 어렵다. 또한 저장소에는 85개가 아니라 V1~V74의 마이그레이션이 있고, V69.2·V69.3·V55.1·V55.2·V20·V57.1 등은 읽지 않았다(주요 12개만 직접 읽음).
