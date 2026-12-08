# 멀티 에이전트·토론 기록: 조사 기록

종류별 건수: 논문 6건, 글 18건, 코드 저장소 6건 (합계 30건)

## [P007] Improving Factuality and Reasoning in Language Models through Multiagent Debate

- 출처: Yilun Du, Shuang Li, Antonio Torralba, Joshua B. Tenenbaum, Igor Mordatch (MIT CSAIL, Google Brain), 2023, https://arxiv.org/abs/2305.14325
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 절차: 같은 질문에 여러 에이전트(LLM 인스턴스)가 각자 독립 답을 내고, 이후 라운드마다 다른 에이전트들의 답을 이어 붙인 합의 프롬프트(consensus prompt)를 받아 자기 답을 고친다. 이를 여러 라운드 반복한다. 블랙박스 API 호출만 필요하다.
  - 실험 기본 설정은 에이전트 3개, 2라운드. 산술 정확도 단일 67.0%, 토론 81.8%. GSM8K 77.0%에서 85.0%. 전기문 66.0%에서 73.8%. MMLU 63.9%에서 71.1%. 체스 수 유효성 29.3%에서 45.2%.
  - 에이전트 수와 라운드 수를 늘리면 산술 성능이 단조 증가하지만 4라운드 이후는 비슷하다. 에이전트가 많으면 다른 에이전트 답을 요약해 넣어 컨텍스트 길이 오류를 피했고 성능도 올랐다. 페르소나(교수·의사·수학자)별 초기화 프롬프트로 MMLU가 71.1에서 74.2로 올랐다.
  - 한계: 호출 비용이 에이전트 수 x 라운드 수로 늘어난다. 토론이 길어지면 모델이 최근 발화에만 집중한다. 합의된 답이 틀려도 모델이 확신하며, 수렴이 곧 정답은 아니다. 모델이 자신 있는 사실은 설득되지 않아 설득 용이성이 확신도 지표가 될 수 있다.
- 설계에 주는 것:
  - 발화 테이블 한 행의 자연키를 (debate_id, round_no, agent_id)로 둔다. 라운드 0은 독립 초기 답, 1 이상은 합의 프롬프트 이후 수정 답이다. UNIQUE 제약과 (debate_id, round_no) 인덱스를 건다.
  - 각 행에 발화 전문(text), 추출한 최종 답(answer, 비교용 정규화 값), 근거 요약을 분리 컬럼으로 둔다. 논문이 라운드별 답 수렴과 정답 비교를 분석 단위로 쓰므로 답만 따로 집계할 수 있어야 한다. 페르소나는 persona_id 또는 init_prompt 컬럼으로 남긴다.
  - 라운드 입력으로 쓴 '다른 에이전트 답 묶음'을 재현할 수 있게 입력 행 참조 배열(input_message_ids int[]/uuid[])이나 summarized_context 텍스트를 저장한다. 요약을 쓰면 요약 원문과 요약 모델을 함께 기록한다. 논문의 구조에서 가져온 설계이며 논문에 필드명은 없다.
  - 토론 단위 헤더 테이블(debate_run)에 agent_count, max_rounds, 합의 프롬프트 변형(short/long), 모델명, 최종 결론, 수렴 라운드, 합의 여부를 둔다. 비용이 에이전트 x 라운드에 비례하므로 행마다 prompt_tokens, completion_tokens, latency_ms를 둔다. 이 컬럼들은 설계 제안이며 논문이 정의한 것은 아니다.
  - 토론 결과를 정답과 구분해 저장한다. 합의됐으나 틀릴 수 있다는 한계가 있으므로 converged(bool)와 별도로 사람 검증 또는 평가 결과 컬럼을 둔다. 발화 본문은 크므로 TOAST에 맡기고, 집계용 작은 컬럼과 본문 테이블을 분리하는 것도 검토한다. 쓰기는 라운드 종료 시 에이전트별 행을 배치 INSERT하고 불변으로 둔다.
- 스키마 요소: consensus prompt, [other answers], Debate Length Prompt (Short / Long), Single Agent, Single Agent (Reflection), Multi-Agent (Majority), Multi-Agent (Debate)
- 주의점: 논문은 저장 스키마를 정의하지 않고 알고리즘과 정확도 벤치마크만 다루므로, 테이블과 컬럼은 절차에서 추론한 설계이다. 실험은 chatGPT 기반 단답형 과제(산술, GSM8K, MMLU 등)이고 에이전트 3개·2라운드 기준이라, 페르소나가 3라운드로 긴 문서를 검토하는 우리 절차와 발화 길이와 구조가 다르다.

## [P008] Encouraging Divergent Thinking in Large Language Models through Multi-Agent Debate

- 출처: Tian Liang, Zhiwei He, Wenxiang Jiao, Xing Wang, Yan Wang, Rui Wang, Yujiu Yang, Zhaopeng Tu, Shuming Shi (Tsinghua, SJTU, Tencent AI Lab), 2023, https://arxiv.org/abs/2305.19118
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - MAD는 찬성(affirmative)·반대(negative) 토론자 N명이 고정된 순서로 이전 토론 기록 H를 보고 발언하고, 심판(judge)이 관리하는 구조이다. 심판은 Discriminative Mode(매 라운드 끝에 해답이 나왔는지 True/False 판정, True면 토론 종료)와 Extractive Mode(반복 한도 안에 해답이 없으면 전체 기록에서 최종 해답 a를 추출) 두 가지로 동작한다.
  - adaptive break(심판이 조기 종료)와 적절한 수준의 tit for tat이 성능에 필요하다고 분석했다. tit for tat 강도는 level 0(전면 합의)부터 단계별 프롬프트로 조절했고, 복잡한 문제일수록 라운드가 더 필요하다고 보고했다.
  - 비용은 생성 토큰 기준으로 CoT 1.0배, Self-Reflect 1.83배, MAD 2.46배이다(Table 12). 한계 절은 라운드가 늘수록 시간이 늘고 긴 문맥에서 일관성을 잃을 수 있다고 인정한다.
  - 심판 편향 관찰: 같은 LLM이면 심판이 반대(negative)측을 일관되게 더 채택했고, 토론자와 심판이 서로 다른 LLM이면 심판이 자기와 같은 모델의 답을 선호했다. 토론자 품질이 성능 상한을 정하고 심판은 부차적이다(Table 5: Turbo 토론자에 Vicuna-13b 심판 COMET 83.2, Turbo 심판 84.4). 이 외 성능 수치는 GSM 70.2(CoT)에서 73.8(MAD), AddSub 87.3에서 92.1이다.
- 설계에 주는 것:
  - 토론 한 건을 부모 테이블(debate_session: topic, 토론자 수, 반복 한도 max_iterations, tit-for-tat 수준, 최종 결과, 종료 사유)로 두고, 발언은 자식 테이블(turn: session_id, round, speaker_order, role, content)로 분리하는 구조를 권한다. 논문의 H(토론 기록)가 곧 turn 행의 순서 모음이라 재생과 감사에 그대로 쓰인다.
  - role 컬럼은 affirmative / negative / judge를 구분하는 enum 또는 text+CHECK로 둔다. 우리 페르소나 토론에서는 페르소나 이름 컬럼을 role과 따로 둔다(논문에는 페르소나 개념이 없어 이 분리는 조사자의 추가 판단이다).
  - 심판 판정은 라운드마다 한 행(judge_decision: session_id, round, mode(discriminative|extractive), solution_obtained boolean, 판정 근거 텍스트)으로 기록한다. 조기 종료 사유(심판 True 판정 / 반복 한도 도달 후 extractive 추출)는 session 종료 컬럼(end_reason)에 남겨 라운드 수 분포를 집계할 수 있게 한다.
  - 토큰 수(prompt/completion)와 모델명을 turn 단위 컬럼으로 저장하고 session 단위로 합산해 CoT 대비 배수 같은 비용 지표를 낼 수 있게 한다. 심판과 토론자의 모델이 다르면 편향이 생기므로 turn마다 model 컬럼이 필요하다.
  - 라운드 간 의견 불일치(disagreement) 같은 분석 지표는 원문 turn 위에서 계산하는 파생값이므로 별도 컬럼이나 뷰로 두고, 원문 content는 불변 append-only로 보존한다. 긴 토론은 content가 커지므로 content를 별도 테이블이나 TOAST에 맡기고 조회용 인덱스는 (session_id, round, speaker_order)에 둔다.
- 스키마 요소: Meta Prompts, Debaters D = {D_i}, debate history H, Judge J, Discriminative Mode J_d(H), Extractive Mode J_e(H), affirmative side, negative side, iteration limit, adaptive break, debate level (tit for tat, level 0 이상), Cost (# Generated Tokens)
- 주의점: 논문은 저장 스키마를 제시하지 않으며, 위 테이블·컬럼 구성은 논문의 역할·판정 구조에서 조사자가 추론한 것이다. 실험은 번역과 산술 같은 단일 정답 과제의 2인 토론이라, 여러 페르소나가 3라운드로 결론을 내는 우리 절차에 그대로 옮기기 어렵다.

## [P009] ChatEval: Towards Better LLM-based Evaluators through Multi-Agent Debate

- 출처: Chi-Min Chan, Weize Chen, Yusheng Su, Jianxuan Yu, Zhiyuan Liu (Tsinghua University), 2023, https://arxiv.org/abs/2308.07201
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 여러 페르소나(role_description)가 토론하며 응답을 평가하는 ChatEval 프레임워크이다. 공통 프롬프트 템플릿에 {role_description}, {chat_history}, {agent_name} 슬롯을 채워 호출하고, 사람 개입 없이 돈다. temperature 0, GPT-4와 ChatGPT를 썼다.
  - 역할 다양성이 핵심이다. FairEval에서 ChatGPT 정확도가 단일 에이전트 53.8%, 같은 역할 다중 53.8%(Kappa 0.25), 다른 역할 다중 60%(Kappa 0.33)였다. 다중 에이전트는 ChatGPT +6.2%p, GPT-4 +2.5%p(63.8%)로 올랐다.
  - 발화 순서 전략 세 가지(One-By-One, Simultaneous-Talk, Simultaneous-Talk-with-Summarizer) 중 One-by-One이 60%/0.33, 나머지 둘이 55%/0.28, 55%/0.27로 낮았다. 요약자는 각 라운드 끝에 지금까지의 발화를 요약해 모든 에이전트의 chat history에 덧붙인다.
  - 역할 수는 3~4개에서 정확도 62.5%로 정점이고 5개에서 떨어졌다. 토론 라운드를 늘려도 뚜렷한 향상이 없고 맥락이 길어져 정체되거나 나빠질 수 있다고 한다. 합의를 강제하지 않는다.
- 설계에 주는 것:
  - 토론 실행 한 건(debate_run)과 발언 한 건(debate_turn)을 나눈다. debate_turn 컬럼 후보는 run_id, round_no, speaker_order, persona_id, role_description 스냅샷, 입력 chat_history, 출력, 점수이다.
  - 페르소나 정의는 persona 테이블로 두되, 발언마다 role_description 원문 또는 해시·버전을 같이 저장한다. 역할 문구가 정확도를 좌우하므로 나중에 프롬프트가 바뀌어도 재현할 수 있어야 한다.
  - 발화 순서 방식(sequential, simultaneous, simultaneous_with_summarizer)을 debate_run의 enum 컬럼으로 두고, speaker_order와 요약자 발화는 turn_kind(speaker, summarizer)로 구분해 같은 테이블에 넣는다. 방식별 품질 비교 쿼리를 가능하게 한다.
  - debate_run에 persona 수, 라운드 수, 모델명, temperature, 최종 결론을 저장한다. 역할 수와 라운드 수에 따른 품질 비교가 논문의 분석 축이기 때문이다. 라운드별 입력 토큰 수도 같이 두면 맥락 증가 영향을 볼 수 있다.
  - 각 발언이 직전까지의 발화를 입력으로 받으므로 chat_history는 전문을 중복 저장하지 않고 앞선 turn_id 참조 목록(또는 요약 turn 참조)으로 복원한다. 쓰기는 발언 완료 시 한 번 insert하는 추가 전용 방식이 맞다.
- 스키마 요소: role_description, chat_history, agent_name, One-By-One, Simultaneous-Talk, Simultaneous-Talk-with-Summarizer, discuss turn T, agents number N
- 주의점: 논문은 로그 저장 구조를 다루지 않고 테이블이나 필드 이름은 프롬프트 슬롯과 알고리즘 변수뿐이라, 위 설계는 실험 설정에서 추론한 것이다. 평가 정확도 실험이며 벤치마크(FairEval 80문항 규모, Topical-Chat)가 작고, 우리 검토 절차의 결론 생성과 직접 비교하기 어렵다. 한계 절은 본문에서 찾지 못했다.

## [P010] ReConcile: Round-Table Conference Improves Reasoning via Consensus among Diverse LLMs

- 출처: Justin Chih-Yao Chen, Swarnadeep Saha, Mohit Bansal (UNC Chapel Hill), 2023 (v3 2024-06), https://arxiv.org/abs/2309.13007
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 에이전트 n개(서로 다른 LLM)가 매 라운드 (답 a_i^(r), 설명 e_i^(r), 확신도 p_i^(r) in [0,1]) 세 값을 낸다. 0라운드는 zero-shot, 이후 라운드는 직전 라운드의 모든 에이전트 답·설명·확신도를 답 종류별로 묶은 토론 프롬프트를 받는다.
  - 종료는 최대 R라운드(실험은 3)이거나 모든 에이전트가 같은 답을 내는 즉시이다. 매 라운드 끝에 팀 답 â^(r)을 확신도 가중 투표 argmax_a Σ f(p_i)·1(a_i=a) 로 만든다. LLM 호출은 인스턴스당 3, 6, 9회로 달라진다.
  - 확신도는 모델에게 말로 묻는 post-hoc 값이라 항상 높게 나온다. 그래서 구간표 f(p)로 재보정한다: 1.0이면 1.0, 0.9~1.0이면 0.8, 0.8~0.9이면 0.5, 0.6~0.8이면 0.3, 그 외 0.1. 원값과 재보정값을 둘 다 쓰는 구조이다.
  - 실측: StrategyQA 100문항 3회 평균 ReConcile 79.0, 모델을 ChatGPT 하나로 통일하면 72.2, 확신도 없이 다수결 77.7, 근거 묶기 없이 76.7, convincing sample 제거 74.5. 단일모델 토론은 라운드가 갈수록 같은 의견으로 쏠리는 echo chamber 가 있다. 합의 도달 비율과 합의 시 정확도를 라운드별로 분석했다.
- 설계에 주는 것:
  - 토론 테이블을 (run_id, round, agent_id) 단위 한 행으로 둔다. 컬럼은 answer text, explanation text, confidence_raw real(0~1), confidence_calibrated real, model 이름, 프롬프트 토큰·응답 토큰이다. 논문의 a·e·p 세 값과 라운드가 그대로 키가 된다.
  - 라운드 요약 테이블을 따로 둔다: (run_id, round) 당 consensus_reached boolean, team_answer, 답별 가중 합계 jsonb, 해당 라운드 참여 에이전트 수. 합의 도달 비율과 합의 시 정확도를 SQL 로 바로 집계할 수 있다. 재보정 함수가 바뀔 수 있으니 raw 값을 지우지 말고 calibrated 는 파생 컬럼으로 두는 편이 안전하다.
  - 종료 사유(합의로 조기 종료 vs 최대 라운드 도달)와 실제 진행 라운드 수를 run 단위 컬럼에 둔다. 호출 수가 3, 6, 9로 달라지므로 비용 집계는 호출 로그(llm_call)를 라운드 행에서 FK 로 연결해 합산한다.
  - 토론 프롬프트에 직전 라운드 전원의 답·설명·확신도가 들어가므로, 각 에이전트 호출이 어떤 이전 행들을 입력으로 받았는지 (입력 row id 배열 또는 prompt_hash) 를 기록하면 재현과 감사가 된다. 프롬프트 전문은 큰 text 라 별도 테이블이나 압축 저장을 고려한다.
  - 인덱스는 (run_id, round, agent_id) 복합 유니크가 기본이다. 논문 규모는 문항당 최대 9개 응답이라 파티션은 필요 없고, 운영 로그는 시간 기준 파티션과 보존 기간을 별도로 정하면 된다 (이 논문에는 해당 내용 없음).
- 스키마 요소: a_i^(r) (answer), e_i^(r) (explanation), p_i^(r) (confidence, [0,1]), f(p_i^(r)) (recalibrated confidence), â^(r) (team answer per round), D_i^(r) (discussion prompt), C_i (convincing samples: q, a, e), R (max rounds), consensus (all agents same answer)
- 주의점: 저장 스키마를 다룬 논문이 아니라 알고리즘 논문이라, 테이블·컬럼 이름은 수식 기호를 우리가 옮긴 것이다. 정확도 수치는 문항 100개 표본, 추론 정답이 있는 벤치마크 기준이라 정답 없는 실서비스 검토 절차에는 합의 여부와 확신도만 옮길 수 있다. PDF 는 열지 못했고 HTML 판으로만 읽었다.

## [P011] AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation

- 출처: Wu 외, Microsoft Research 등, 2023, https://arxiv.org/abs/2308.08155
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 모든 에이전트가 send/receive 와 generate_reply 라는 같은 대화 인터페이스를 가진다. 메시지를 받으면 자동 응답(auto-reply)을 보내고, 종료 조건이 충족될 때까지 반복한다.
  - 응답 방식은 LLM 추론, 코드·함수 실행, 사람 입력 세 가지이고, LLM 추론 계층에 결과 캐시·오류 처리·메시지 템플릿 기능이 있다. 제어 흐름은 에이전트 사이 메시지 교환이 결정한다.
  - 평가는 응용 6종(A1~A6)으로 했다. OptiGuide 에서 사용자 상호작용이 평균 3~5배 줄었고(2000문항, 5개 응용), 수학 데이터셋 정확도는 AutoGen 69.48%, GPT-4 55.18%였다.
  - 로그·저장 스키마, 테이블, 필드 정의는 본문에 없다. 대화 이력은 LLM 입력 맥락으로만 다뤄지고 영속 저장 모델은 설명하지 않는다. 에이전트 수가 늘면 비용과 안전 문제가 생긴다고만 언급한다.
- 설계에 주는 것:
  - 메시지 로그 한 줄을 sender, receiver, 메시지 종류(role/종류 enum), content, 시각으로 구성하는 근거로 쓸 수 있다. 이 컬럼 구성은 논문의 send/receive 모델에서 추정한 것이고 논문이 제시한 스키마는 아니다.
  - 페르소나 토론 3라운드는 같은 conversation_id 아래 round, turn 순번 컬럼을 둔 한 메시지 테이블로 표현한다. 라운드별 발언 순서 재현은 (conversation_id, seq) 복합 인덱스로 처리한다.
  - 응답 방식이 LLM·코드·사람 세 가지이므로 reply_kind 컬럼을 두고, LLM 호출 상세(모델, 토큰, 지연, 캐시 적중)는 별도 llm_call 테이블에 FK 로 연결한다. 캐시 적중 여부 컬럼은 논문의 결과 캐싱 기능에서 착안했다.
  - 종료 사유(termination condition 충족, 최대 반복 도달 등)를 대화 단위 테이블에 status/termination_reason 으로 남긴다. 논문이 종료 조건을 흐름의 핵심으로 다루기 때문이다.
  - 에이전트 수가 늘면 비용이 늘어난다는 논문 언급에 맞춰, 대화별 LLM 호출 수와 토큰 합계를 대화 테이블에 집계해 두면 비용 추적이 쉽다.
- 스키마 요소: send, receive, generate_reply, auto-reply, conversable agents
- 주의점: 논문은 로그 저장 구조를 다루지 않는 에이전트 프레임워크 논문이라, 메시지 모델의 개념적 출발점으로만 쓸 수 있고 컬럼과 인덱스는 우리가 따로 정해야 한다. 수치는 과제 성공률과 상호작용 횟수이며 로깅 성능과는 무관하다.

## [P012] AgenTracer: Who Is Inducing Failure in the LLM Agentic Systems?

- 출처: Guibin Zhang 외 (OPPO, NUS, CUHK, NTU), 2025, https://arxiv.org/abs/2509.03312
- 열람 수준: full
- 근거 수준: measured
- 핵심 내용:
  - 실패 귀속(failure attribution)은 실패한 실행 기록에서 결정적 오류(decisive error), 즉 고치면 실패가 성공으로 바뀌는 가장 이른 (agent i*, step t*) 쌍을 찾는 일이다. 기존 추론 LLM의 정확도는 대체로 10% 미만이고, Who&When automated 에서 DeepSeek-R1 이 step 단위 31.32%, GPT-4.1 이 29.52% 이다.
  - AgenTracer 는 실패 기록에 반사실 재생(counterfactual replay)을 적용한다. 각 step t 의 행동만 교정한 행동 a't 로 바꾸고 이후를 재실행해 성공 여부 Ω 를 보며, 처음 성공으로 바뀌는 t 를 정답으로 표시한다. 성공 기록에는 프로그램적 결함 주입(fault injection)을 해 정답을 알고 있는 합성 실패를 만든다.
  - TracerTraj 는 시스템 6개, 데이터셋 6개에서 모은 궤적 4,655건(코딩 2,170, 수학 1,185, 일반 에이전트 1,300)이며 오류 step 주석은 2,000건 이상(TracerTraj-2.5K: 1288 / 630 / 558)이다. 사람이 단 주석 MAST 200건, Who&When 127건에 비해 크다.
  - Qwen3-8B 를 RL 로 학습한 AgenTracer-8B 는 Who&When 에서 Gemini-2.5-Pro 를 최대 18.18%, DeepSeek-R1 을 약 12.21% 앞서고, MetaGPT·MaAS 에 피드백을 주면 성능이 4.8~14.2% 오른다. 정답(G)을 주어도 정확도가 항상 오르지는 않는다(Claude-4-Sonnet 46.03% 대 50.79%).
- 설계에 주는 것:
  - 기록 단위는 step 으로 하고, 한 실행(trajectory) 안에서 step 에 0부터 연속 번호를 붙인다. 귀속 결과가 (agent, step) 쌍이므로 trace 테이블과 step 테이블을 나누고 (run_id, step_index) 를 유일 키로 둔다. 토론의 3라운드는 round 컬럼을 따로 두되 step_index 는 전체 순서를 유지한다.
  - step 마다 행위자(agent/persona 이름), 입력 상태와 직전 이력, 행동(LLM 출력 또는 도구 호출)을 남긴다. 논문의 교정 함수가 (s_t, a_t, H_t, F, G) 를 받고 μ(t) 로 step 의 행위자를 얻기 때문이다. 이력은 앞 step 을 가리켜 복원할 수 있게 하고 같은 문맥을 복제 저장하지 않는다.
  - 도구 오류와 실행 오류 같은 환경 피드백(F)을 별도 컬럼이나 이벤트로 구조화해 남긴다. 응답 본문과 섞어 두면 귀속 때 오류 단서를 찾을 수 없다. LLM 호출의 모델, 프롬프트 원문, 응답 원문은 JSONB 로 보관한다.
  - 실행 단위의 결과 라벨(Ω 에 해당하는 성공/실패, 검토 결론 채택 여부)을 run 테이블에 저장한다. 성공 기록도 결함 주입용으로 쓰이므로 실패만 남기지 않고 성공 기록도 같은 보존 기간으로 둔다.
  - 귀속 결과는 원본 로그를 고치지 않고 별도 annotation 테이블(run_id, mistake_step, mistake_agent, reason, suggested_fix, 주석 방식: 사람 또는 자동)에 넣는다. 재실행 재료를 쓰려면 원본 step 로그를 불변(append-only)으로 두는 편이 맞다. 논문 프롬프트의 JSON 출력 필드가 이 컬럼의 근거이다.
- 스키마 요소: mistake_step, mistake_agent, reason, suggested_fix, task_id, question, ground_truth, model_prediction, history_str, TracerTraj, TracerTraj-2.5K, TracerTraj-math, TracerTraj-agentic, (i*, t*), Ω(τ), μ(t), ℱ (environmental feedback), 𝒢 (ground truth)
- 주의점: 논문은 로그 저장 구조를 직접 다루지 않고 귀속 알고리즘과 데이터셋 구축이 중심이라, 테이블 설계는 입력으로 필요한 정보에서 추정한 것이다. 반사실 재생은 정답과 재실행 환경이 있어야 하는데, 토론형 검토 절차에는 정답이 없을 수 있다. 한계 절은 따로 확인하지 못했다(결론 절에 한계 서술 없음).

## [A018] Runtime Logging with AG2 (agentchat logging notebook)

- 출처: AG2 (ag2ai), 2026, https://docs.ag2.ai/latest/docs/use-cases/notebooks/notebooks/agentchat_logging/
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - autogen.runtime_logging.start()/stop() 로 로깅을 켜고 끄며, 기본 저장소는 SQLite(logs.db)이고 logger_type="file" 로 파일(runtime.log) 모드도 고를 수 있다.
  - SQLite의 chat_completions 테이블을 SELECT * 로 읽어 보면 request, response, cost, session_id 열이 있다. request 와 response 는 JSON 문자열로 저장된다.
  - 토큰 수는 별도 열이 없고 response JSON 의 usage.total_tokens 를 파싱해 얻는다. 요청 본문은 request JSON 의 messages 에서 꺼낸다.
  - 비용 집계는 cost 열의 합계로 하고, 세션별 집계는 session_id 로 필터링한다. start() 가 logging_session_id 를 돌려준다. 문서에 수치 실측은 없다.
- 설계에 주는 것:
  - LLM 호출 로그 테이블(예: llm_calls)에 session_id, request, response, cost 를 기본 열로 둔다. PostgreSQL 에서는 request 와 response 를 text 대신 jsonb 로 둔다.
  - 토큰 수는 response JSON 안에만 두면 집계마다 파싱해야 한다. prompt_tokens, completion_tokens, total_tokens 를 정수 열로 따로 뽑아 저장한다. 이는 자료의 불편함에서 끌어낸 제안이다.
  - 비용과 토큰의 세션별 합계가 핵심 조회이므로 session_id 에 인덱스를 둔다. 토론 한 건(3라운드)을 하나의 session_id 로 묶으면 같은 방식으로 집계된다.
  - 저장소를 DB 와 파일 두 모드로 바꿀 수 있게 한 구조를 참고해, 쓰기 계층을 분리한다. 요청 경로에서는 비동기 큐로 쓴다. 이 부분은 자료가 직접 말하지 않는 추정이다.
  - 자료에는 모델명, 지연시간, 에러, 에이전트 이름 열이 보이지 않는다. 우리 테이블에는 model, latency_ms, status, error, persona, round 열을 추가한다.
- 스키마 요소: autogen.runtime_logging.start, autogen.runtime_logging.stop, logger_type, logs.db, runtime.log, chat_completions, request, response, cost, session_id, usage.total_tokens, logging_session_id
- 주의점: 노트북은 사용법 예제라서 CREATE TABLE 정의, 인덱스, 보존 기간, 쓰기 성능 수치가 없다. 열 목록은 SELECT * 결과와 코드에서 유추한 것이고, SQLite 단일 프로세스 기준이라 동시 쓰기가 많은 PostgreSQL 환경에는 그대로 옮기기 어렵다.

## [A019] logger.base_logger (AutoGen 0.2 API reference)

- 출처: AutoGen Authors (Microsoft), 2026, https://microsoft.github.io/autogen/0.2/docs/reference/logger/base_logger
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - BaseLogger 는 추상 클래스이고 기록 종류를 메서드 6개로 나눈다. log_chat_completion, log_new_agent, log_event, log_new_wrapper, log_new_client, log_function_use 이다.
  - start() 가 session_id 를 돌려주고 stop() 이 닫는다. 모든 기록이 세션 단위로 묶인다. get_connection() 은 sqlite3.Connection 을 돌려주므로 저장소는 SQLite 이다.
  - chat completion 한 번은 여러 실제 호출로 갈라질 수 있다. llm_config 목록, 오류, 재시도 때문이다. 그래서 invocation_id(uuid) 로 호출 묶음을 식별하고 client_id, wrapper_id 로 실제 클라이언트를 구분한다.
  - chat completion 기록 필드는 invocation_id, client_id, wrapper_id, source, request(dict), response, is_cached(0/1 정수), cost(float), start_time(문자열)이다. 토큰 수나 지연시간 전용 필드는 없다.
- 설계에 주는 것:
  - 로그를 종류별로 나눈다. LLM 호출(chat_completions), 에이전트·페르소나 생성, 일반 이벤트(events), 도구·함수 사용(function_calls) 테이블을 따로 둔다. 우리는 RAG 검색과 문서 적재가 function_calls 나 events 로 들어간다.
  - 모든 테이블에 session_id 컬럼을 두고 인덱스를 건다. 토론 한 건(3라운드)을 session_id 하나로 묶어 조회하고, 그 아래에 invocation_id 를 둔다.
  - LLM 호출 테이블에 invocation_id(uuid), source(페르소나 이름), request(jsonb), response(jsonb), is_cached(boolean), cost(numeric), start_time(timestamptz)을 둔다. 자료의 start_time 은 문자열이므로 timestamptz 로 바꾸는 편이 낫다.
  - 한 논리 호출이 재시도로 여러 번 나갈 수 있으므로 invocation_id 하나에 시도 행 여러 개를 허용한다. 시도 순번과 오류 컬럼은 자료에 없어 우리가 추가해야 한다.
  - 에이전트 생성 로그는 init_args 를 jsonb 로 통째로 저장하는 구조이다. 페르소나 설정 스냅샷 테이블로 옮기면 나중에 어떤 설정으로 토론했는지 재현할 수 있다.
- 스키마 요소: BaseLogger, start, session_id, log_chat_completion, invocation_id, client_id, wrapper_id, source, request, response, is_cached, cost, start_time, log_new_agent, init_args, log_event, name, kwargs, log_new_wrapper, log_new_client, log_function_use, function, args, returns, stop, get_connection
- 주의점: API 레퍼런스이고 실제 SQL 스키마와 인덱스, 보존, 파티션 내용은 없다. 단일 프로세스 SQLite 전제라 FastAPI 서버 두 개가 동시에 쓰는 PostgreSQL 환경, SSE 스트리밍, 토큰 수, 지연시간은 다루지 않는다.

## [A020] Managing State (AutoGen AgentChat)

- 출처: Microsoft AutoGen 팀, 2025, https://microsoft.github.io/autogen/stable/user-guide/agentchat-user-guide/tutorial/state.html
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - AutoGen AgentChat 은 에이전트와 팀의 상태를 save_state()/load_state() 로 dict(JSON) 로 내보내고 다시 불러온다. 목적은 상태 없는 웹 엔드포인트가 요청마다 저장소에서 상태를 읽어 오는 것이다.
  - AssistantAgent 의 상태는 model_context 뿐이다. 필드는 type 'AssistantAgentState', version '1.0.0', llm_messages 이고 각 메시지는 content, source, type(UserMessage/AssistantMessage) 을 가진다.
  - 팀 상태(TeamState)는 type, version, team_id, agent_states 를 가진다. agent_states 는 '<컴포넌트명>/<team_id>' 키별로 중첩되며 토론 관리자는 message_thread, current_turn, next_speaker_index 를 저장한다. 각 에이전트 컨테이너는 agent_state 와 message_buffer 를 저장한다.
  - 메시지에는 models_usage(prompt_tokens, completion_tokens)가 붙는다. 실행 요약에는 Number of messages, Finish reason, 총 토큰, Duration 이 나온다(예시 값 29/34 토큰, 0.71초). 저장 없이 reset 하면 이전 대화를 잃고, load_state 하면 이어진다.
- 설계에 주는 것:
  - 토론 중간 상태는 라운드 단위 스냅샷 테이블(예: debate_state)로 저장한다. 컬럼은 run_id, round_no, current_turn, next_speaker, state JSONB, schema_version 으로 두고 (run_id, round_no) 에 유니크 인덱스를 건다.
  - 모든 상태 JSON 에 type 과 version 필드를 넣고, 같은 값을 schema_version 컬럼으로도 뺀다. 이렇게 하면 형식이 바뀌어도 옛 행을 읽을 수 있다.
  - message_thread 는 한 JSON 덩어리가 아니라 행 단위 메시지 테이블(run_id, seq, source, role, content, prompt_tokens, completion_tokens)로 나눈다. 스냅샷과 이력을 분리하면 재개와 조회가 모두 쉽다.
  - 토큰 수(models_usage)를 메시지 행의 정수 컬럼으로 두고, 실행 요약(finish_reason, 총 토큰, duration_ms)은 run 테이블에 저장한다. 그러면 SQL 집계로 비용을 볼 수 있다.
  - 재개용 상태는 run 당 최신 행만 쓰므로 upsert 로 덮어쓰고, 이력은 append-only 로 쌓는다. 에이전트별 하위 상태는 agent_id 컬럼으로 구분한다.
- 스키마 요소: save_state, load_state, AssistantAgentState, TeamState, RoundRobinManagerState, ChatAgentContainerState, type, version, llm_messages, agent_states, message_thread, current_turn, next_speaker_index, message_buffer, team_id, models_usage, prompt_tokens, completion_tokens, source, content, stop_reason
- 주의점: 공식 튜토리얼이라 메모리 안 객체를 직렬화하는 예시이고, DB 테이블 설계나 보존, 인덱스 이야기는 없다. 전체 상태를 통째로 저장하는 방식이라 대화가 길어지면 크기가 커진다는 점은 자료에 없는 조사자의 추정이다.

## [A021] Multi-Agent Debate (AutoGen design pattern)

- 출처: Microsoft AutoGen 문서, 2025, https://microsoft.github.io/autogen/stable/user-guide/core-user-guide/design-patterns/multi-agent-debate.html
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 솔버 에이전트 4개와 집계 에이전트 1개가 고정 라운드(max_round=3) 동안 이웃의 답을 받아 자기 답을 고치고, 마지막 라운드에 FinalSolverResponse 를 내면 집계자가 다수결로 결론을 낸다.
  - 메시지 종류가 5개로 나뉜다. Question, Answer, SolverRequest, IntermediateSolverResponse, FinalSolverResponse.
  - 중간 응답(IntermediateSolverResponse)에는 content, question, answer, round 필드가 있고, 최종 응답에는 answer 만 있다. 즉 중간과 최종은 모양이 다르다.
  - 솔버는 각자 _history(대화 기록)와 라운드별 _buffer 를 메모리에 두고, 이웃이 모두 답해야(num_neighbors=2) 다음 라운드가 시작된다. 토폴로지는 A-B-C-D 고리형 희소 연결이다.
- 설계에 주는 것:
  - 토론 이벤트 테이블에 round(int), speaker(솔버 type 또는 에이전트 id), message_kind(question/solver_request/intermediate/final/answer) 열을 둔다. 자료의 메시지 5종이 근거이다.
  - 중간 응답의 content 는 text, answer 는 별도 text 열로 분리한다. 자료가 content 와 answer 를 따로 갖기 때문이다. 최종 응답은 answer 만 있으므로 content 는 NULL 을 허용한다.
  - 누가 누구의 답을 보고 고쳤는지(이웃 관계)는 자료에서 구독 설정으로만 존재하고 메시지에는 안 남는다. 우리는 source_message_ids(uuid[]) 또는 별도 참조 테이블을 두어 재구성 가능하게 해야 한다.
  - 한 토론을 묶는 키(debate_id)는 자료에 없다. question 이 메시지마다 복사되어 다닐 뿐이므로, 우리는 debate_id 또는 trace_id 를 직접 만들어 모든 행에 넣고 (debate_id, round, speaker) 복합 인덱스를 건다.
  - 집계 결과(다수결 answer)와 투표 분포는 토론 요약 행(debate 테이블)에 따로 저장한다. 자료의 집계자는 answers 리스트에서 max 로 고르기만 하고 분포를 남기지 않아, 그대로 따르면 근거 추적이 안 된다.
- 스키마 요소: Question, Answer, SolverRequest, IntermediateSolverResponse, FinalSolverResponse, content, question, answer, round, _history, _buffer, num_neighbors, max_round, topic_type, source
- 주의점: 예제는 GSM8K 수학 문제용 메모리 내 구현이라 저장 스키마나 로깅 설명이 없고, 필드 이름은 로그 테이블 열의 힌트로만 쓸 수 있다. 페이지 뒤쪽(토론 실행 출력 부분)은 출력이 잘려 끝까지 확인하지 못했다.

## [A022] Persistence (LangGraph docs)

- 출처: LangChain (LangGraph 공식 문서), 2026 (열람 시점 판, 연도 표기 없음), https://docs.langchain.com/oss/python/langgraph/persistence
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 현재 판의 이 페이지는 개요 수준이다. 저장 계층을 둘로 나눈다. Checkpointer 는 스레드 단위 그래프 상태 스냅샷(단기 기억, 재개, 시간 되돌리기, 장애 복구)이고, Store 는 스레드를 가로지르는 앱 정의 키-값 데이터(장기 기억)이다.
  - 접근 키는 config 의 thread_id 하나이다. PostgresSaver 에서는 thread_id 컬럼 길이가 제한돼 255자를 넘기면 DB 오류가 난다. UUID 나 해시를 쓰라고 권한다(uuid7()[:255] 예시).
  - 체크포인트는 긴 대화에서 계속 쌓여 지연과 저장 비용을 키운다. 해법은 주기적 정리나 보존 정책이고, 예시는 'N일 지난 체크포인트를 지우는 cron' 이다. 수치는 없다.
  - PostgresSaver.setup() 이 인덱스까지 포함해 테이블을 만들고, 서브그래프는 자체 체크포인트 네임스페이스를 가진다. 스레드·체크포인트·대기 중 쓰기(pending writes)의 상세 구조는 이 페이지에 없고 별도 Checkpointers 페이지로 넘어갔다.
- 설계에 주는 것:
  - 실행 상태(토론 3라운드 진행 상태 등)와 사건 로그는 테이블을 분리한다. LangGraph 가 Checkpointer(스레드별 스냅샷)와 Store(스레드 간 지식)를 나누듯, 상태 스냅샷 테이블과 append-only 이벤트 로그 테이블을 따로 둔다.
  - 대화·실행 묶음 키는 thread_id 에 해당하는 컬럼 하나를 모든 로그 테이블에 공통으로 둔다. 타입은 길이 제한이 있는 문자열보다 uuid(가능하면 시간순 uuid7)가 안전하다. 문서가 255자 초과 오류를 경고한다.
  - 상태 스냅샷은 라운드·단계마다 쌓이므로 무한히 늘어난다. created_at 기준 파티션(월 단위 등)과 N일 보존 후 파티션 삭제 또는 cron 삭제를 처음부터 설계한다.
  - 하위 실행(페르소나 단위 호출)은 서브그래프처럼 네임스페이스가 따로 있어 상위에서 바로 안 보인다. parent_id 또는 namespace 컬럼을 두어 상위 실행과 연결한다. 이는 문서 내용에서 추정한 설계이며 컬럼 구조 자체는 문서에 없다.
  - 테이블 생성은 setup() 같은 초기화 단계에서 인덱스와 함께 만드는 방식이 표준 사례이다. 우리도 마이그레이션에 키 조회 인덱스(thread_id, 시간)를 함께 넣는다.
- 스키마 요소: thread_id, checkpointer, store, PostgresSaver, AsyncPostgresSaver, checkpointer.setup(), InMemorySaver, SqliteSaver
- 주의점: 이 페이지에는 checkpoint_id, checkpoint_ns, pending writes 같은 컬럼·테이블 정의와 보존 수치가 없어 키 구조의 직접 근거로는 약하다. 해당 구조는 Checkpointers 페이지나 저장소 소스(postgres 구현의 DDL)를 따로 열어야 확인할 수 있으며, 이번에 열지 않았다.

## [A023] MIGRATIONS (langgraph.checkpoint.postgres base.py)

- 출처: LangChain / LangGraph 프로젝트, 2026, https://reference.langchain.com/python/langgraph.checkpoint.postgres/base/MIGRATIONS
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 테이블은 세 개로 나뉜다. checkpoints 는 스냅샷 메타(checkpoint JSONB, metadata JSONB), checkpoint_blobs 는 채널 값 본문(BYTEA), checkpoint_writes 는 단계 중간에 쌓이는 쓰기다.
  - 스키마 버전은 MIGRATIONS 리스트의 위치가 곧 버전 번호다. checkpoint_migrations(v INTEGER PRIMARY KEY) 테이블이 적용된 번호를 기록한다. 총 10개 항목이다.
  - 기본키가 모두 thread_id 로 시작하는 복합키다. checkpoints 는 (thread_id, checkpoint_ns, checkpoint_id), blobs 는 (thread_id, checkpoint_ns, channel, version), writes 는 (thread_id, checkpoint_ns, checkpoint_id, task_id, idx)다. 뒤늦게 thread_id 단독 인덱스 3개를 CREATE INDEX CONCURRENTLY 로 추가했다.
  - 쓰기 방식은 두 가지다. blobs 는 ON CONFLICT DO NOTHING 으로 같은 버전이면 다시 쓰지 않고, checkpoints 는 ON CONFLICT DO UPDATE 로 checkpoint 와 metadata 만 덮어쓴다. 나중에 checkpoint_writes 에 task_path TEXT NOT NULL DEFAULT '' 열이 ALTER 로 붙었다.
- 설계에 주는 것:
  - 큰 본문과 가벼운 메타를 테이블로 나눈다. 예를 들어 토론 라운드 로그는 가벼운 행(run_id, round, persona, 상태, JSONB 메타)과 본문 테이블(프롬프트·응답 전문, 필요하면 압축)로 분리하면 목록 조회가 가벼워진다.
  - 행을 묶는 키(thread_id 에 해당하는 run_id 또는 request_id)를 모든 테이블의 복합 기본키 맨 앞에 둔다. 한 요청의 로그를 한 번에 읽는 접근이 대부분이기 때문이다. 다만 이 자료는 기본키 앞머리만으로 부족해 thread_id 단독 인덱스를 나중에 따로 추가했다. 처음부터 인덱스 계획에 넣는 편이 낫다.
  - SSE 스트리밍 중간 조각처럼 순서가 있는 부분 결과는 (부모 id, task_id, idx) 같은 순번 열로 쌓는다. 중복 재시도에 대비해 ON CONFLICT 로 멱등하게 쓴다.
  - 스키마 변경은 번호 매긴 마이그레이션 목록과 적용 이력 테이블로 관리한다. 운영 중 인덱스 추가는 CREATE INDEX CONCURRENTLY, 열 추가는 NOT NULL DEFAULT '' 로 해서 기존 행을 깨지 않는다.
  - 변하지 않는 내용은 (채널, 버전) 키로 한 번만 저장하고 ON CONFLICT DO NOTHING 으로 중복을 막는다. RAG 청크나 같은 시스템 프롬프트처럼 반복되는 큰 본문의 중복 저장을 줄이는 데 쓸 수 있다.
- 스키마 요소: checkpoint_migrations (v), checkpoints (thread_id, checkpoint_ns, checkpoint_id, parent_checkpoint_id, type, checkpoint JSONB, metadata JSONB), checkpoint_blobs (thread_id, checkpoint_ns, channel, version, type, blob BYTEA), checkpoint_writes (thread_id, checkpoint_ns, checkpoint_id, task_id, task_path, idx, channel, type, blob BYTEA), checkpoints_thread_id_idx, checkpoint_blobs_thread_id_idx, checkpoint_writes_thread_id_idx
- 주의점: 이 DDL 은 에이전트 상태를 복원하는 체크포인트용이지 관측·감사 로그용이 아니다. 파티션, 보존 기간, 시간 열(created_at)이 없고 재현에 쓰는 바이너리 직렬화(BYTEA) 중심이라, 우리 로그에는 시간 기준 파티션과 보존 정책을 따로 설계해야 한다. 공식 reference 페이지가 아니라 GitHub 소스(main 브랜치, 앞 150줄)를 읽었고, 기록 연도는 추정이다.

## [A024] How to handle growing checkpoint blob? (LangChain Forum)

- 출처: hks(질문), keenborder786, skamalj (LangChain Forum 답변), 2026, https://forum.langchain.com/t/how-to-handle-growing-checkpoint-blob/4448
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - LangGraph PostgresSaver 에서 durability 'exit' 로 요청당 체크포인트 1건만 남겨도 checkpoint_blobs 가 checkpoints 보다 훨씬 빨리 커진다. 큰 채널 값(messages 등)은 checkpoints 행이 아니라 checkpoint_blobs 에 저장된다.
  - messages 채널은 그 채널을 건드린 단계마다 통째로 다시 쓰인다. n 번째 턴의 blob 에 메시지 n개가 전부 들어가서 스레드 하나의 blob 총량이 길이의 제곱으로 늘어난다. keep_latest 로 옛 버전을 지워도 살아남는 blob 하나가 대화 전체를 담는다.
  - 공식 정리 수단은 prune(thread_ids, strategy='keep_latest')(네임스페이스별 최신 체크포인트만 남기고 옛 체크포인트·blob·writes 를 함께 삭제), delete_thread(thread_id), 서버의 langgraph.json TTL(strategy keep_latest)이다. checkpoint_blobs 와 checkpoint_writes 를 직접 DELETE 하지 말라고 권고한다(시간 여행·재개 일관성 때문).
  - 증가의 두 축은 보존할 체크포인트 수와 체크포인트 하나의 크기다. 둘째 축은 저장 시점에 메시지를 최대 N개(예 max_messages=20)로 제한하면 막을 수 있고, 제3자 ReducingSaver 로 측정했더니 창이 차면 최신 blob 이 더 커지지 않았다(수치 없이 정성 보고). DeltaChannel 에서는 keep_latest 가 조상 writes 를 지우면 복원이 깨질 수 있다.
- 설계에 주는 것:
  - 스냅샷(통째 저장)과 이벤트(증분 추가)를 다른 테이블로 나눈다. 토론 3라운드나 SSE 대화 로그를 매 단계 전체 messages 로 저장하면 길이의 제곱으로 커진다. 로그는 메시지·이벤트 한 건당 한 행으로 추가만 하고, 전체 상태는 필요할 때만 별도 스냅샷 테이블에 둔다.
  - 큰 payload(JSONB, 프롬프트·응답 본문)는 메타데이터 행과 분리한 별도 테이블로 둔다(checkpoints 대 checkpoint_blobs 구조 참고). 목록·집계 조회는 작은 행만 읽고 본문은 id 로 조회한다. 본문 컬럼은 TOAST 압축에 맡기거나 필요 시 외부 저장으로 뺀다.
  - 스냅샷 계열 테이블은 스레드(세션) 단위 키(thread_id, 네임스페이스, 단계 번호)로 묶고 그 키에 인덱스를 둔다. 보존 정책은 '완료된 세션은 최신 1건만 남김'과 '기한 지난 세션은 통째 삭제'를 분리해 정한다. 삭제는 자식 행(blob, writes)과 같은 트랜잭션에서 한다.
  - 삭제 단위가 세션이면 세션 키 기준 일/월 파티션 또는 세션 단위 DROP 이 대량 DELETE 보다 쉽다. 단 자료는 파티션을 다루지 않으므로 이 부분은 자료 밖의 설계 판단이다. 직접 삭제하지 말라는 권고는 FK·참조 일관성을 코드 한 곳에서만 지우게 하라는 뜻으로 옮길 수 있다.
  - 저장 시점에 상태 크기에 상한(최근 N개 메시지, 잘린 앞부분은 장기 기억/아카이브 훅으로 한 번씩 이동)을 둔다. 에이전트 서버의 토론 상태와 RAG 컨텍스트도 저장용 스냅샷에는 상한을 두고 원문은 별도 로그 테이블에 한 번만 쓴다.
- 스키마 요소: checkpoints, checkpoint_blobs, checkpoint_writes, thread_id, durability: "exit", prune(thread_ids, strategy="keep_latest"), delete_thread(thread_id), strategy: "keep_latest", langgraph.json TTL, DeltaChannel, ReducerConfig(max_messages=20), ReducingSaver
- 주의점: 포럼 글 세 건의 답변이라 실측 표나 테이블 크기 수치가 없고, 이차 증가는 설명으로만 제시된다. 또한 LangGraph 체크포인터 전용 구조라 로그 테이블에 그대로 옮기기보다 '통째 스냅샷 대 증분 이벤트' 원리만 가져와야 하며, ReducingSaver 는 작성자 본인이 홍보하는 제3자 라이브러리이다.

## [A025] CrewAI Tracing

- 출처: CrewAI, 2026, https://docs.crewai.com/en/observability/tracing
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 추적 범위는 에이전트 결정, 작업 실행 타임라인, 도구 사용(호출과 결과), LLM 호출(프롬프트와 응답), 성능 지표(실행 시간·토큰·비용), 오류(스택 트레이스)이다.
  - 실행 기록은 OpenTelemetry(OTLP) 스팬으로 남기고, 스팬마다 타임스탬프와 부모 관계, 사람 개입(HITL) 일시정지·재개 연결을 보존한다.
  - 동의 전 로컬 버퍼는 메모리에만 두며 한도는 스팬 1,000개와 인코딩된 OTLP 8 MiB이다. 넘치면 가장 오래된 스팬부터 버리고, 한도보다 큰 단일 스팬은 버린다. 한도는 환경변수 CREWAI_EPHEMERAL_TRACE_MAX_SPANS·CREWAI_EPHEMERAL_TRACE_MAX_BYTES로 조정한다.
  - 트레이스에는 프롬프트·입력·출력이 들어갈 수 있다고 경고하며, 마스킹(redaction)은 호스트 책임이라고 밝힌다. 실행마다 별도 권한 토큰(grant)을 받아 내보내고, 텔레메트리와 트레이싱은 따로 관리한다.
- 설계에 주는 것:
  - 실행 1건을 trace 테이블, 단계를 span 테이블로 나누고 span 에 parent_span_id, started_at, ended_at, kind(agent·task·tool·llm 등)를 둔다. 3라운드 토론은 라운드·페르소나 스팬을 부모-자식으로 묶으면 된다.
  - LLM 호출 스팬에는 모델, 토큰 수, 비용, 지연 시간을 숫자 컬럼으로 분리하고, 프롬프트·응답 본문은 JSONB 나 별도 테이블로 떼어 둔다. 집계 쿼리가 본문을 읽지 않게 하기 위함이다.
  - 도구 호출(RAG 검색, 문서 적재 포함)은 도구 이름, 입력, 결과, 오류(메시지와 스택)를 span 속성으로 남기고, tool_name·status 에 인덱스를 둔다.
  - 프롬프트·입력·출력에 민감 정보가 들어가므로 저장 전 마스킹 단계를 쓰기 경로에 두고, 본문 테이블만 보존 기간을 짧게 잡거나 시간 기준 파티션으로 먼저 지울 수 있게 한다.
  - 스팬을 메모리 버퍼에 모아 일괄 INSERT 하되 개수·바이트 상한을 두고, 초과 시 오래된 것부터 버리는 정책을 정한다. SSE 응답 경로가 로그 쓰기에 막히지 않게 하며, 버린 건수는 따로 세어 둔다.
- 스키마 요소: tracing, CREWAI_TRACING_ENABLED, CREWAI_EPHEMERAL_TRACE_MAX_SPANS, CREWAI_EPHEMERAL_TRACE_MAX_BYTES, CREWAI_USER_PAT, telemetry_session, providers, processors, log_emitter
- 주의점: 테이블이나 컬럼 스키마는 나오지 않고, 쓰기 방식과 한도는 SaaS 업로드용 로컬 메모리 버퍼 기준이라 PostgreSQL 저장에 그대로 옮길 수 없다. 보존 기간, 인덱스, 파티션 언급은 없어서 위 시사점 중 테이블 구조는 조사자의 추론이다.

## [A026] Event Listeners (CrewAI)

- 출처: CrewAI 공식 문서, 2026, https://docs.crewai.com/en/concepts/event-listener
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - CrewAI 는 싱글턴 이벤트 버스(CrewAIEventsBus)와 BaseEvent, BaseEventListener 로 수명주기 이벤트를 내보낸다. 로그·모니터링·감사는 이 이벤트를 구독해서 만든다.
  - 이벤트는 Crew, Agent, Task, Tool Usage, MCP, Knowledge, LLM Guardrail, Flow, Human In The Loop, LLM, Memory, Reasoning, Observation 범주로 나뉜다. 대부분 Started, Completed, Failed 세 짝으로 구성된다.
  - LLM 범주에는 LLMCallStartedEvent, LLMCallCompletedEvent, LLMCallFailedEvent, LLMStreamChunkEvent, LLMThinkingChunkEvent 가 있다. 스트리밍 청크가 별도 이벤트다.
  - 이벤트별 페이로드가 문서에 적혀 있다. 예: MCPToolExecutionCompletedEvent 는 서버명, 도구명, 결과, 실행 시간(ms). MemoryQueryCompletedEvent 는 쿼리, 결과, limit, 점수 임계값, 쿼리 실행 시간. MCPConnectionFailedEvent 의 error_type 값은 timeout, authentication, network 등. 이 문서에는 보존 기간이나 저장소 스키마 수치는 없다.
- 설계에 주는 것:
  - event_type 열은 {범주}_{동작}_{started|completed|failed} 규칙으로 값을 정하고, 범주는 crew·agent·task·tool·llm·knowledge·memory·guardrail·human_feedback·reasoning 처럼 별도 category 열이나 enum 으로 둔다. 우리 시스템에는 debate_round, persona_turn, rag_search, ingest 범주를 추가한다.
  - 시작·완료·실패를 세 행으로 쌓되 같은 호출을 묶는 run_id(또는 span_id)와 parent_id 열을 둔다. 실행 시간은 completed 행의 duration_ms 열로 저장한다(MCP·Memory 이벤트가 이 방식).
  - 실패 이벤트에는 error_type 열(timeout, authentication, network, validation, server_error 같은 분류값)과 error_message 열을 분리해 두면 집계가 쉽다. retry_count 도 열로 둔다(LLMGuardrail 이벤트가 포함).
  - LLM 스트리밍 청크(LLMStreamChunkEvent)는 호출마다 수십~수백 건이라 본 이벤트 테이블에 넣지 않는다. 별도 청크 테이블로 분리하거나 기본은 저장하지 않고 완료 행에 총 청크 수와 첫 청크까지 시간만 남긴다. 이 문서에 청크 저장 권고는 없고 분리는 조사자의 추정이다.
  - 이벤트마다 페이로드가 다르므로 공통 열(event_type, run_id, task_id, agent_role, started_at, duration_ms, status)은 정규 열로 두고 나머지는 jsonb payload 열에 둔다. 토론의 라운드 번호는 Reasoning 이벤트의 attempt number, Evaluation 이벤트의 iteration number 처럼 정수 열로 승격한다.
- 스키마 요소: CrewAIEventsBus, BaseEvent, BaseEventListener, CrewKickoffStartedEvent, CrewKickoffCompletedEvent, CrewKickoffFailedEvent, AgentExecutionStartedEvent, AgentExecutionCompletedEvent, AgentExecutionErrorEvent, TaskStartedEvent, TaskCompletedEvent, TaskFailedEvent, ToolUsageStartedEvent, ToolUsageFinishedEvent, ToolUsageErrorEvent, MCPToolExecutionCompletedEvent, KnowledgeRetrievalStartedEvent, KnowledgeQueryFailedEvent, LLMCallStartedEvent, LLMCallCompletedEvent, LLMCallFailedEvent, LLMStreamChunkEvent, LLMThinkingChunkEvent, MemoryQueryCompletedEvent, MemorySaveCompletedEvent, LLMGuardrailStartedEvent, FlowStartedEvent, HumanFeedbackReceivedEvent, AgentReasoningCompletedEvent, PlanReplanTriggeredEvent, error_type, retry_count
- 주의점: 이 문서는 이벤트 이름과 페이로드 설명만 있고 저장 스키마, 인덱스, 파티션, 보존 기간, 쓰기 성능 수치는 없다. 이벤트 분류 체계의 참고로만 쓸 수 있다. 본문 뒤쪽(Observation 이후 일부)은 앞부분만 읽었다.

## [A027] Microsoft Agent Framework Workflows - Checkpoints

- 출처: Microsoft (Learn 공식 문서), 2026, https://learn.microsoft.com/en-us/agent-framework/workflows/checkpoints
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 체크포인트는 superstep(한 단계 묶음) 종료 시점마다 만들어진다. 그 단계의 모든 executor 가 끝난 뒤에 저장한다.
  - 체크포인트에 담기는 것은 네 가지다. 모든 executor 의 현재 상태, 다음 단계로 넘어갈 대기 메시지, 대기 중인 요청과 응답, 공유 상태.
  - Python 1.13.0 부터는 첫 superstep 전에 입력을 기록하는 entry checkpoint 와, 요청 응답이 도착할 때의 entry checkpoint 를 추가로 만든다. 실행 전체를 재생할 수 있게 하려는 목적이다.
  - 저장소는 InMemory, File, CosmosCheckpointStorage 세 가지가 있다. Cosmos 는 /workflow_name 을 파티션 키로 쓰고 workflow_name 으로 조회한다. 재개하려면 워크플로 구조와 executor 식별자가 체크포인트를 만든 쪽과 같아야 한다.
- 설계에 주는 것:
  - 체크포인트는 로그와 다른 테이블로 둔다. 키는 (workflow_name 에 해당하는 검토 절차 이름, checkpoint_id)이고 조회 인덱스는 workflow_name 에 둔다. 토론 한 건 단위의 run_id 컬럼도 필요하다. 문서는 Cosmos 에서 /workflow_name 을 파티션 키로 쓴다고만 말하고 run_id 는 언급하지 않는다.
  - 토론 3라운드의 라운드 끝마다 한 행을 저장한다. 한 행에 executor_states, pending_messages, pending_requests_responses, shared_state 네 묶음을 JSONB 컬럼으로 나눠 담는다. 이 구분은 문서의 네 항목에서 가져왔다.
  - 입력을 기록하는 시작 시점 행과 사람 응답이 들어온 시점 행을 종류 컬럼(예: kind = entry/superstep)으로 구분해 쌓는다. 그러면 실행 전체를 재생할 수 있다. 문서의 entry checkpoint 개념에서 가져왔다.
  - 에이전트 상태는 cache, full_conversation, agent_session, pending_agent_requests, pending_responses_to_agent 다섯 필드로 나눠 JSONB 에 저장한다. 알 수 없는 필드는 무시하고 알려진 필드가 깨졌으면 예외를 내는 방식으로 읽는다. 상태 JSONB 에 schema_version 컬럼을 두는 근거가 된다.
  - 페르소나 식별자는 요청마다 달라지는 값(요청 ID, 대화 ID, 사용자 ID, 개인정보, 비밀값)이 아니라 역할을 나타내는 고정값으로 쓴다. 식별자가 바뀌면 이전 체크포인트에서 재개할 수 없고 새 세션부터 시작해야 한다. 쓰기 전에 읽어서 복원 가능한지 검증하고, 저장소는 신뢰 경계로 보아 접근 권한을 제한한다.
- 스키마 요소: CheckpointInfo, checkpoint_id, workflow_name, AgentExecutorCheckpointState, cache, full_conversation, agent_session, pending_agent_requests, pending_responses_to_agent, CheckpointStorage, list_checkpoints, SuperStepCompletedEvent, allowed_checkpoint_types, ChatClientAgentOptions.Id
- 주의점: 공식 사용 설명서라 실측 수치가 없고 테이블 DDL 도 없다. 저장소가 Cosmos, 파일, 메모리 기준이고 직렬화가 Python pickle 제한 방식이라, PostgreSQL 에서는 JSONB 로 바꿔 설계해야 한다. 체크포인트는 재개용 상태 저장이라 감사용 이벤트 로그나 LLM 호출 로그를 대신하지 못한다. 문서 본문 12,000자 뒤의 보안 절 일부(allowed_checkpoint_types 예시 이후)는 읽지 않았다.

## [A028] Events (Agent Development Kit)

- 출처: Google (ADK 공식 문서), 2026, https://adk.dev/events/
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - ADK 의 Event 는 사용자 입력, 에이전트 답변, 도구 호출 요청, 도구 결과, 상태 변경, 제어 신호, 오류를 모두 한 종류의 레코드로 담는다. 모든 구성요소가 이 Event 로 통신한다.
  - Event 필드는 id(이벤트 고유), invocation_id(한 번의 실행 전체), author('user' 또는 에이전트 이름), timestamp, content(텍스트·function_call·function_response), partial(스트리밍 조각 여부), turn_complete, branch(계층 경로), long_running_tool_ids, error_code, error_message, actions 다.
  - actions(EventActions)에 부수효과와 제어 신호를 분리해 담는다. state_delta({key:value}), artifact_delta({filename:version}), transfer_to_agent, escalate, skip_summarization 이다. 상태 변경은 즉시 저장하지 않고 다음 이벤트에 delta 로 실어 SessionService.append_event 가 적용해 시간순으로 묶는다.
  - Best Practices: invocation_id 로 한 상호작용의 이벤트를 묶고 event.id 로 개별 건을 가리킨다. 이벤트 목록(session.events)을 디버깅의 1차 도구로 쓴다. 최종 응답은 is_final_response() 로 판별하고 UI 가 로직을 복제하지 않는다. 수치나 성능 데이터는 없다.
- 설계에 주는 것:
  - 발화·도구 호출·도구 결과·오류를 한 테이블(예: agent_events)의 한 행으로 두고 kind 컬럼(message, tool_call, tool_result, error, state_change)으로 구분하는 방식이 가능하다. 토론 라운드의 페르소나 발화도 author 컬럼 한 행으로 맞는다.
  - 상관 키 두 층을 둔다. 요청 한 건 전체를 묶는 invocation_id(uuid, 인덱스)와 행 고유 id(uuid 또는 bigint)다. 토론에는 round, 페르소나용 branch(text) 같은 계층 경로 컬럼을 추가해 (invocation_id, timestamp) 복합 인덱스로 시간순 재구성한다.
  - SSE 조각은 partial=true 로 행마다 저장하지 말고, 완성된 이벤트만 partial=false 행으로 저장하는 쪽이 행 수를 줄인다. 조각 저장 여부는 자료에 없어 우리가 결정할 사항이다. 완료 여부 판정용 boolean(is_final)과 turn_complete 도 컬럼으로 둔다.
  - content 는 jsonb 한 컬럼(text, function_call 의 name·args, function_response 의 response)으로, 상태 변경은 state_delta jsonb 와 artifact_delta jsonb 로 분리한다. 자주 거르는 author, kind, error_code 는 일반 컬럼으로 뺀다. RAG 적재 중 문서 버전 변화는 artifact_delta 식으로 {파일명:버전} 을 기록할 수 있다.
  - 오류는 별도 테이블 대신 같은 이벤트 행의 error_code, error_message 컬럼으로 두고 부분 인덱스(WHERE error_code IS NOT NULL)를 건다. 제어 신호(transfer_to_agent, escalate)는 토론 종료·결론 전환 같은 라운드 이동 기록에 대응시킬 수 있다.
- 스키마 요소: Event, id, invocation_id, author, timestamp, content, partial, turn_complete, branch, long_running_tool_ids, error_code, error_message, actions, EventActions, state_delta, artifact_delta, transfer_to_agent, escalate, skip_summarization, session.events, function_call, function_response, function_call_id, SessionService.append_event
- 주의점: 공식 개념 문서라 저장 스키마(DDL), 인덱스, 파티션, 보존 기간, 쓰기량 수치는 없고 메모리상 이벤트 구조만 설명한다. 토큰 수, 지연 시간, 비용 같은 LLM 호출 계측 필드도 없어 별도 설계가 필요하다. adk.dev 페이지는 curl 로 내비게이션만 받아져 같은 내용의 GitHub 원본 마크다운으로 읽었다.

## [A029] Mastering Google ADK DatabaseSessionService and Events: Complete Guide to Event Injection and Extraction

- 출처: Claret Ibeawuchi (dev.to, 필자명은 댓글 작성자 표기로 추정), 2025, https://dev.to/greyisheepai/mastering-google-adk-databasesessionservice-and-events-complete-guide-to-event-injection-and-pdm
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - 이 글에는 이벤트 전체를 JSONB 로 저장하라는 조언이 없다. DB 테이블 정의, 컬럼 타입, 인덱스, 보존 기간도 나오지 않는다. 선정 이유와 달리 DDL 근거는 아니다.
  - ADK 의 Event 는 불변 기록 하나이다. 사용자 메시지, 에이전트 답, 도구 호출과 결과, 상태 변경, 제어 신호, 오류를 모두 같은 Event 로 담고 session.events 에 시간순으로 쌓는다.
  - 상태 변경은 본문 없는 Event 의 actions.state_delta 로 기록하고, 저장 시 session.state 에 병합한다. 상태 키에 session: 와 user: 접두사를 쓴다.
  - 운영 팁은 호출 단위 고유 ID(invocation_id), 타임스탬프 정렬, 10건씩 배치 쓰기, 오래된 이벤트 필터링, 페이지네이션이다. 수치 측정은 없다.
- 설계에 주는 것:
  - 이벤트 한 줄 구조를 참고할 수 있다. 고정 열은 id, session_id, invocation_id, author, timestamp, partial 여부로 두고, content(parts)와 actions 는 JSONB 로 두는 쪽이 이 글의 Event 모델과 맞다. 이는 글의 개념 구조에서 추정한 것이고 글이 컬럼 형태를 명시하지는 않는다.
  - invocation_id 를 호출 한 번의 묶음 키로 두고 인덱스를 거는 안이 가능하다. 토론 3라운드, RAG 검색, LLM 호출을 한 요청 아래로 묶어 조회할 수 있다. 글은 접두사 + 타임스탬프 + uuid 앞 8자 형식의 ID 를 권한다.
  - 상태 변경은 별도 종류(state_delta 전용 이벤트)로 두거나 JSONB 열 하나로 분리한다. 대화 본문 이벤트와 상태 이벤트가 같은 테이블에 섞이면 조회 때 거르는 조건이 필요하다. 종류를 나타내는 열(event_type)을 고정 열로 두면 거르기 쉽다.
  - SSE 스트리밍 조각은 partial 플래그로 구분하고, 최종 응답만 영속 저장하는 방식을 고려할 수 있다. 글은 partial 조각을 누적해 최종 응답을 만드는 패턴을 보인다. 조각 단위 저장 여부는 글에 없어 우리가 정해야 한다.
  - 쓰기는 append-only 로 하고, 한 번에 10건 정도 묶어 쓰며, 로그 쓰기 실패가 요청을 막지 않게 예외를 삼키고 기록한다. 조회는 최근 N시간 필터와 페이지네이션을 쓰는 안이다. 이 글의 예제는 세션 전체를 메모리로 읽어 자르는 방식이라, 우리는 DB 쪽 LIMIT/OFFSET 이나 키셋 조회로 바꿔야 한다.
- 스키마 요소: Event, EventActions, state_delta, artifact_delta, transfer_to_agent, escalate, invocation_id, author, content, content.parts, partial, timestamp, is_final_response(), session.events, session.state, append_event(), DatabaseSessionService, session:auth_token, user:time_zone, message_type, metadata, ChatRoom
- 주의점: 글은 ADK 라이브러리 사용 패턴 안내이고 PostgreSQL 스키마는 나오지 않는다. 이벤트를 JSONB 로 저장하라는 말은 글에 없으므로, 그 판단은 ADK 소스의 DatabaseSessionService 테이블 정의 같은 다른 자료로 확인해야 한다. 성능 수치와 보존 정책도 없다.

## [A030] Semantic Conventions for GenAI agent and framework spans

- 출처: OpenTelemetry GenAI Semantic Conventions SIG, 2026, https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-agent-spans.md
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 에이전트 작업을 create_agent, invoke_agent(client 와 internal 두 종류), invoke_workflow, plan, execute_tool 스팬으로 나눈다. 구분은 gen_ai.operation.name 값으로 한다. 앱이 제어 흐름을 정하면 invoke_workflow, 에이전트가 정하면 invoke_agent 이고, 스팬 이름은 '{operation.name} {agent.name}' 이다.
  - 에이전트 식별 속성은 gen_ai.agent.id(호스팅 에이전트의 공급자 부여 안정 식별자), gen_ai.agent.name(사람이 읽는 이름), gen_ai.agent.description, gen_ai.agent.version 이다. 모두 Conditionally Required(해당될 때)이고, 문서 상태는 Development(불안정)이다.
  - 대화·검색 연결 속성은 gen_ai.conversation.id(라이브러리나 앱이 식별자를 갖고 있을 때만), gen_ai.data_source.id(RAG 근거 데이터 저장소), gen_ai.provider.name(openai, anthropic 등 열거값)이다. 토큰은 gen_ai.usage.input_tokens 와 gen_ai.usage.output_tokens, 요청 파라미터는 gen_ai.request.temperature·top_p·max_tokens·seed·stop_sequences·frequency_penalty·presence_penalty·choice.count, 종료 사유는 gen_ai.response.finish_reasons 이다.
  - 프롬프트와 응답 본문(gen_ai.input.messages, gen_ai.output.messages, gen_ai.system_instructions, gen_ai.tool.definitions)은 Opt-In 이다. 각각에 대응하는 *_ref 속성이 있고, 값은 외부 저장소 URI(예 s3://.../<해시>_tool.definitions.json)이다. 본문을 본 행에 두지 않고 별도 저장하는 방식을 표준이 인정한다. 실패는 error.type 으로 적고, 에이전트 예외는 gen_ai.invoke_agent.exception 이벤트로 남긴다.
- 설계에 주는 것:
  - 스팬 모델을 그대로 따르면 한 테이블에 부모 자식 관계가 생긴다. agent_spans(trace_id, span_id, parent_span_id, operation_name, started_at, duration_ms, status, error_type)를 두고, operation_name 은 invoke_agent, plan, execute_tool, invoke_workflow 같은 값으로 한다. 3라운드 토론은 invoke_workflow 아래에 페르소나별 invoke_agent 가 달리는 트리로 표현할 수 있다.
  - 에이전트 식별 열 이름을 agent_id, agent_name, agent_description, agent_version 으로 하고, 열 이름이나 JSONB 키를 gen_ai.agent.* 와 맞춘다. 페르소나 한 명을 agent_name 하나로 대응시키고, 프롬프트가 바뀌면 agent_version 을 올려 같은 페르소나의 버전별 비교가 되게 한다.
  - 공통 열은 일반 컬럼으로 승격한다. gen_ai.conversation.id(세션·토론 묶음), provider_name, request_model, input_tokens·output_tokens(integer), finish_reasons(text[]), temperature·top_p·max_tokens·seed 는 인덱스와 집계에 쓰므로 컬럼으로 둔다. 표준에 없는 값은 attributes JSONB 하나로 받는다.
  - 프롬프트와 응답 본문, system_instructions, tool_definitions 는 Opt-In 이라 기본 저장에서 뺄 수 있다. 본문 테이블(span_payloads)을 따로 두고 스팬 행에는 input_messages_ref 같은 참조 열만 둔다. 본문 테이블을 따로 파티션하고 보존기간을 짧게 잡으면 개인정보와 용량 부담이 줄어든다. 도구 정의처럼 반복되는 큰 값은 내용 해시를 키로 중복 제거하는 방식을 표준 예시(해시가 든 URI)에서 따올 수 있다.
  - RAG 검색은 gen_ai.data_source.id 열로 어느 코퍼스를 조회했는지 남기고 execute_tool 스팬에 연결한다. SSE 스트리밍은 응답이 끝난 뒤 스팬을 한 행으로 닫아 쓰고, 스팬 이름과 operation_name 은 분리해 저장한다.
- 스키마 요소: gen_ai.operation.name, gen_ai.agent.id, gen_ai.agent.name, gen_ai.agent.description, gen_ai.agent.version, gen_ai.agent.invocation.root, gen_ai.conversation.id, gen_ai.data_source.id, gen_ai.provider.name, gen_ai.output.type, gen_ai.request.choice.count, gen_ai.request.seed, gen_ai.request.temperature, gen_ai.request.top_p, gen_ai.request.max_tokens, gen_ai.request.stop_sequences, gen_ai.request.frequency_penalty, gen_ai.request.presence_penalty, gen_ai.response.finish_reasons, gen_ai.usage.input_tokens, gen_ai.usage.output_tokens, gen_ai.input.messages, gen_ai.input.messages_ref, gen_ai.output.messages, gen_ai.output.messages_ref, gen_ai.system_instructions, gen_ai.system_instructions_ref, gen_ai.tool.definitions, gen_ai.tool.definitions_ref, error.type, gen_ai.invoke_agent.exception, create_agent, invoke_agent, invoke_workflow, plan, execute_tool
- 주의점: 문서 상태가 Development 라서 속성 이름이 바뀔 수 있고, 스팬(트레이스) 전송 형식 규격이라 PostgreSQL 테이블 구조나 인덱스, 파티션, 보존 수치는 없다. 열 이름과 분류 체계만 가져오고 저장 구조는 우리가 정해야 한다. gen_ai.agent.invocation.root 의 뜻과 invoke_agent 클라이언트 스팬 세부, 실제 예시 문서(non-normative/examples-agent-calls.md)는 읽지 않았다.

## [A031] Instrumenting AI Agents (Honeycomb Docs)

- 출처: Honeycomb, 2026, https://docs.honeycomb.io/send-data/use-cases/agents
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - 호출하는 에이전트가 invoke_agent {agent_name} 스팬을 남기고, 호출된 에이전트는 자기 이름으로 chat, execute_tool 등의 스팬을 남긴다. 호출한 쪽 invoke_agent 가 호출된 쪽 스팬의 부모다.
  - 에이전트마다 고유한 gen_ai.agent.name 을 줘야 하고 하위 에이전트가 부모 이름을 물려받으면 안 된다. 이름이 없으면 타임라인에 Unknown 으로 뜬다.
  - 모든 스팬에 gen_ai.conversation.id, gen_ai.agent.name, gen_ai.operation.name 이 필요하다. operation.name 은 9종(chat, create_agent, embeddings, execute_tool, generate_content, invoke_agent, invoke_workflow, retrieval, text_completion)이다.
  - 토큰은 gen_ai.usage.input_tokens/output_tokens 로 두며 규약상 input 은 캐시 읽기·쓰기를 포함한다. 프롬프트·응답은 PII 가 있을 수 있어, 큰 본문은 외부에 저장하고 스팬에서 참조하며 GenAI 텔레메트리는 샘플링하지 말라고 한다.
- 설계에 주는 것:
  - 로그를 스팬형 테이블 하나(예: agent_spans)로 두고 trace_id, span_id, parent_span_id, conversation_id, agent_name, operation_name, started_at, duration_ms, status 컬럼을 둔다. 페르소나 3라운드 토론은 부모 invoke_agent 아래 페르소나별 invoke_agent 자식 행으로 표현한다.
  - agent_name 은 페르소나마다 고유값으로 저장하고 부모 이름을 상속하지 않는다. 필요하면 round 번호를 별도 컬럼이나 attributes 에 둔다. (round 는 자료에 없는 우리 쪽 추가안이다.)
  - operation_name 은 chat, embeddings, retrieval, execute_tool, invoke_agent 등 고정 목록의 enum/CHECK 로 두고 RAG 검색은 retrieval, LLM 호출은 chat, 임베딩은 embeddings 로 구분한다. conversation_id 에 인덱스를 걸어 한 대화의 전체 스팬을 모아 본다.
  - LLM 호출 행에는 request_model, response_model(서로 다를 수 있음), input_tokens, output_tokens, cache_read_tokens, cache_creation_tokens, finish_reasons(text[])를 정수·배열 컬럼으로 둔다. input_tokens 에 캐시 토큰을 포함하는지 기준을 정해 둔다.
  - 프롬프트·응답 본문(input_messages, output_messages JSONB)은 PII 위험과 크기 때문에 별도 테이블이나 외부 저장소로 분리하고 스팬 행은 참조 키만 둔다. 에러는 error_type, error_message, stacktrace 컬럼으로 두고 실패가 부모 스팬 status 로 전파되게 한다. 샘플링 없이 전량 기록하는 전제로 파티션·보존을 잡는다.
- 스키마 요소: invoke_agent, gen_ai.agent.name, gen_ai.conversation.id, gen_ai.operation.name, gen_ai.usage.input_tokens, gen_ai.usage.output_tokens, gen_ai.usage.cache_read.input_tokens, gen_ai.usage.cache_creation.input_tokens, gen_ai.request.model, gen_ai.response.model, gen_ai.response.finish_reasons, gen_ai.tool.name, gen_ai.tool.call.id, gen_ai.tool.call.arguments, gen_ai.tool.call.result, gen_ai.input.messages, gen_ai.output.messages, gen_ai.evaluation.result, error.type, error.message, error.stacktrace
- 주의점: OpenTelemetry 스팬과 Honeycomb 같은 외부 백엔드를 전제로 한 문서라 PostgreSQL 테이블 구조, 인덱스, 파티션, 보존 기간은 다루지 않는다. 본문은 WebFetch 요약으로 읽었기 때문에 표현이나 세부 수치가 원문과 다를 수 있다.

## [A032] How we built our multi-agent research system

- 출처: Anthropic (Engineering), 2025, https://www.anthropic.com/engineering/multi-agent-research-system
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 에이전트는 같은 프롬프트에도 실행마다 결정이 달라서, '왜 못 찾았는가'를 알려면 운영 환경 전체 추적(full production tracing)이 필요했다. 이것으로 원인을 체계적으로 진단했다.
  - 대화 내용은 보지 않고 에이전트의 결정 패턴과 상호작용 구조만 추적했다(개인정보 보호).
  - 장기 실행 에이전트는 오류가 나면 처음부터가 아니라 중단 지점에서 재개한다. 재시도 로직과 정기 체크포인트를 쓰고, 리더가 계획을 외부 메모리에 저장한다(컨텍스트 200,000 토큰 초과 시 잘림). 하위 에이전트는 산출물을 외부에 저장하고 참조만 넘긴다.
  - 토큰 사용량은 채팅의 약 4배, 멀티에이전트는 약 15배다. 토큰이 BrowseComp 분산의 80%를 설명하고, 토큰·도구 호출·모델 선택 셋이 95%를 설명한다. 하위 에이전트 병렬 3-5개, 도구 병렬 3개 이상으로 연구 시간을 최대 90% 줄였다.
- 설계에 주는 것:
  - 실행 단위(run) 테이블과 하위 에이전트 단계(span) 테이블을 분리하고 parent_id 로 트리를 만든다. 페르소나·라운드 토론의 각 발언과 도구 호출이 한 run 에 묶여야 비결정적 실패를 재구성할 수 있다.
  - 결정 기록(어떤 도구를 골랐나, 어떤 검색어를 썼나, 계속할지 멈출지)을 구조화 컬럼으로 두고, 대화·문서 본문은 별도 테이블이나 JSONB 로 분리해 접근 권한과 보존 기간을 따로 정한다.
  - 체크포인트 테이블을 두어 run_id, 단계 번호, 상태(JSONB), 생성 시각을 저장한다. 재개 시 마지막 성공 단계부터 이어 가기 위해 (run_id, step_no) 유니크 인덱스를 둔다.
  - 토큰 수(입력·출력)를 span 마다 정수 컬럼으로 저장한다. 비용과 성능의 주요 설명 변수이므로 run 별 합계와 라운드별 집계가 쉬워야 한다.
  - 리더 계획과 하위 에이전트 산출물은 본문 대신 참조(id, 경로)를 로그에 남기는 구조를 쓴다. 로그 행이 커지는 것을 막고 재조회 가능성을 유지한다.
- 주의점: 글에 로그 스키마, 필드명, 추적 도구 내용이 없어 테이블 설계는 운영 원칙에서 추론한 것이다. WebFetch 요약본으로 읽었으며 원문 전체를 직접 대조하지는 못했다.

## [A033] How to Trace Agent Handoffs in Multi-Agent LLM Systems

- 출처: Fiddler Team (Fiddler AI), 2026, https://www.fiddler.ai/blog/trace-agent-handoffs-multi-agent-llm-systems
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 에이전트 사이 전달(핸드오프) 경계가 사각지대다. 사례에서 B의 출력 14,000토큰이 C 입력에서 8,000토큰으로 조용히 잘렸고, 모든 에이전트는 성공으로 기록돼 로그에 오류가 없었다. 사례는 가상 시나리오로 보이며 측정치가 아니다.
  - 평평한 JSON 로그는 부모-자식 관계가 없어 역추적이 안 된다. 하루 50만 트레이스(500K traces/day)에서는 timestamp 수작업 대조가 불가능하다고 주장한다. 계층 모델은 application > session > agent > trace > span 5단계다.
  - 핸드오프가 남길 5요소는 trace ID 전파(W3C Trace Context), 페이로드 스키마(보낸이·받은이·발동 조건·컨텍스트 스냅샷·추론 요약), 결정 메타데이터(신뢰도·정책 평가·도구 호출 결과), 컨텍스트 차이(context diff), 가드레일 상태다.
  - 실패 4유형은 조용한 컨텍스트 잘림, 가드레일 상속 실패(상속 수 0이면 경보), 순환 핸드오프(세션당 5~10회 상한 max_handoff_depth), 경계마다 외부 평가 호출 시 지연(핸드오프당 200~500ms)이다. 비동기 큐 기반 핸드오프는 부모-자식 스팬 모델로 못 잡는 미해결 영역이라고 인정한다.
- 설계에 주는 것:
  - 에이전트 간 전달을 별도 이벤트 테이블(예 agent_handoff)로 둔다. 컬럼은 session_id, trace_id, parent_span_id, span_id, source_agent, target_agent, trigger_type, confidence_score(numeric), context_token_count(int), policy_evaluation(jsonb)로 한다. 우리 3라운드 페르소나 토론의 발언자 간 전달이 이 행에 해당한다.
  - 컨텍스트 손실은 sent_token_count와 received_token_count 두 정수와 context_keys_dropped(text[] 또는 jsonb)를 따로 컬럼으로 둔다. 잘림 여부를 SQL로 바로 걸러내려면 jsonb 안에 묻지 않는 편이 낫다. 글의 14,000 대 8,000 사례가 근거다.
  - 계층 키(application/session/agent/trace/span)를 모든 로그 테이블 공통 컬럼으로 둬 게이트웨이, 에이전트, LLM 호출, RAG 검색 행이 trace_id로 조인되게 한다. 인덱스는 (session_id, created_at)과 trace_id에 둔다. 글은 평평한 로그 대신 부모-자식 구조를 권한다.
  - 가드레일 상태는 guardrails_inherited를 text[]로 저장하고 빈 배열을 찾는 부분 인덱스나 조회로 경보 조건을 만든다. 순환 방지용으로 handoff_depth 정수 컬럼을 두고 세션당 5~10 상한 초과를 조회할 수 있게 한다. 이 상한 수치는 글의 일반 권고다.
  - 감사용 핸드오프 기록은 INSERT 전용(수정·삭제 금지)으로 두고 월 단위 파티션과 별도 보존 기간을 정한다. SSE 스트리밍 중에는 메모리에 모았다가 종료 시 한 번 쓰는 방식을 검토한다. 이 쓰기 방식은 글에 없는 우리 쪽 추정이다.
- 스키마 요소: agent.handoff, handoff.source_agent, handoff.target_agent, handoff.trigger_type, handoff.confidence_score, handoff.context_token_count, handoff.guardrails_inherited, handoff.policy_evaluation, handoff.context_keys_dropped, max_context_tokens, max_handoff_depth, context_keys_dropped, guardrails_inherited
- 주의점: 글 끝에 Fiddler 제품 홍보가 섞여 있고, 14,000대 8,000토큰 사례는 실측이 아닌 시나리오이다. 스팬 속성 이름은 OpenTelemetry 예시일 뿐 PostgreSQL 테이블 스키마, 인덱스, 파티션 정보는 글에 없어서 테이블 설계는 이 글을 근거로 한 우리 쪽 추론이다.

## [A034] The Handoff Is Where Agents Break

- 출처: Pratik Patel (dev.to, 원문 pratik.pa.tel), 2025, https://dev.to/prpatel05/the-handoff-is-where-agents-break-3pga
- 열람 수준: full
- 근거 수준: opinion
- 핵심 내용:
  - MAST 분류 연구는 에이전트 7개 시스템의 실행 기록 1,642건을 분석했고 실패율은 41%에서 86.7%이다. 이 수치는 서로 다른 벤치마크라 직접 비교할 수 없다고 글이 밝힌다.
  - 실패의 32.3%가 에이전트 간 불일치이다. 세부는 추론과 행동 불일치 13.2%, 과제 이탈 7.4%, 되묻기 실패 6.8%, 대화 초기화 2.2%, 타 입력 무시 1.9%, 정보 숨김 0.85%이다.
  - 처방은 문단 대신 구조화된 전달물이다. 예시는 { file, change, constraints[], unresolved[] } 이고, 모르는 것을 적는 unresolved 목록을 정상 값으로 둔다.
  - 전달물은 만들어진 직후 계약에 맞는지 검사하고, 각 제약의 출처(사용자, 상위 에이전트, 자기 추론)를 적고, 원문 요청을 가리키는 포인터를 함께 넘기라고 제안한다.
- 설계에 주는 것:
  - 라운드 사이 전달물을 자유 텍스트가 아니라 JSONB 로 저장한다. 필드는 constraints, unresolved 를 분리하고, 필수 키가 빠졌는지 검사할 수 있게 CHECK 제약이나 앱 검증을 둔다.
  - 제약마다 출처 컬럼을 둔다. 값은 user, upstream_agent, inference 같은 enum 으로 하고, 가능하면 상위 레코드 id 를 함께 저장해 추적할 수 있게 한다.
  - 토론 라운드 로그에 원문 요청을 가리키는 FK(예: request_id, source_message_id)를 넣어, 요약본과 원문을 조인해 비교할 수 있게 한다.
  - 검증 결과를 기록하는 컬럼(handoff_valid boolean, validation_errors jsonb)을 라운드 경계 행에 둔다. 경계에서 걸러낸 횟수와 재시도 횟수도 셀 수 있다.
  - 실패 유형 분류 컬럼(예: failure_mode)을 MAST 6개 하위 유형 같은 enum 으로 두면 사후 분석에 쓸 수 있다. 이 컬럼은 글의 제안이 아니라 인용된 수치에서 끌어낸 조사자의 추정이다.
- 스키마 요소: file, change, constraints[], unresolved[]
- 주의점: 글은 로그 DB 설계가 아니라 에이전트 전달물의 계약 설계를 다루는 의견글이라, 테이블이나 인덱스 수준의 내용은 없고 저장 구조는 조사자가 옮겨 적은 추정이다. 제시된 실패율은 MAST 논문을 인용한 것이며 직접 확인하지 못했다.

## [A035] DBOS System Database

- 출처: DBOS, Inc., 2026, https://docs.dbos.dev/explanations/system-tables
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - DBOS 는 실행 기록을 dbos 스키마의 시스템 테이블 십여 개에 나눠 저장한다. 워크플로 한 건이 workflow_status 한 행이고, 입력(workflow_input)과 출력(workflow_output)은 별도 테이블로 뺐다.
  - 단계별 재개의 핵심은 operation_outputs 다. 워크플로당 단계마다 한 행을 쓰고, function_id(실행 순서대로 증가하는 번호), function_name, output, error, started_at_epoch_ms, completed_at_epoch_ms 를 둔다. 슬립·메시지 전송·자식 워크플로 시작도 단계로 기록한다.
  - 상태 컬럼 status 는 PENDING, SUCCESS, ERROR, MAX_RECOVERY_ATTEMPTS_EXCEEDED, ENQUEUED, DELAYED, SUSPENDED, CANCELLED 중 하나다. recovery_attempts, executor_id, application_version, parent_workflow_id, forked_from 으로 재시도와 계보를 추적한다.
  - 큰 본문 테이블(workflow_input, workflow_output, operation_outputs)에는 retention_timestamp(epoch ms)를 두어 보존 정책 삭제에 쓴다. 직렬화 형식은 serialization 컬럼에 이름으로 남기고, 사용자 정의 속성은 attributes(GIN 인덱스 JSONB)에 둔다.
- 설계에 주는 것:
  - 페르소나 3라운드 토론처럼 단계가 있는 절차는 run 헤더 테이블(상태·시작·종료·재시도 횟수·부모 run·앱 버전)과 step 테이블(run_id, step_seq, step_name, output, error, started_at, completed_at)로 나눈다. step 은 (run_id, step_seq) 복합 기본키로 두면 재개 시 순서대로 조회된다.
  - 큰 본문(프롬프트·LLM 응답·검색 결과)은 헤더에서 떼어 별도 입력/출력 테이블이나 step 의 output 컬럼에 둔다. 헤더 테이블은 목록 조회용으로 가볍게 유지된다.
  - 모든 본문 행에 retention_timestamp 같은 기록 시각 컬럼을 두고 이 값 기준으로 오래된 행을 삭제하거나 파티션 단위로 버린다. 보존 정책 삭제를 쉽게 하려는 구조이다.
  - 유연한 태그(페르소나 이름, 라운드, 문서 ID 등)는 attributes JSONB 컬럼에 GIN 인덱스를 걸어 검색한다. serialization 컬럼으로 본문 형식 버전을 구분하면 나중에 형식을 바꿔도 옛 행을 읽을 수 있다.
  - SSE 스트림 조각은 streams 테이블처럼 (run_id, key, offset, value, step_seq) 로 한 조각을 한 행에 쓰는 방식이 있다. 토큰 단위로 쓰면 행이 폭증하므로 청크 단위 묶음 저장은 우리가 따로 판단해야 한다.
- 스키마 요소: dbos.workflow_status, dbos.workflow_input, dbos.workflow_output, dbos.operation_outputs, dbos.notifications, dbos.workflow_events, dbos.workflow_events_history, dbos.streams, dbos.external_objects, dbos.application_versions, dbos.workflow_schedules, dbos.queues, dbos.dbos_migrations, workflow_uuid, status, recovery_attempts, executor_id, application_version, parent_workflow_id, forked_from, created_at, updated_at, completed_at, started_at_epoch_ms, attributes, function_id, function_name, output, error, child_workflow_id, completed_at_epoch_ms, serialization, retention_timestamp, inputs, offset, key, value, archive_pending, owner_xid
- 주의점: 컬럼 이름과 의미만 나열한 참조 문서라 인덱스 정의, 파티션, 행 수, 성능 수치는 없다. DBOS 는 워크플로 재개 엔진용 구조이므로, 관측용 로그(토큰 사용량, 지연 시간, 호출 추적)에는 그대로 맞지 않고 재개용 상태 테이블 설계의 참고로만 쓸 수 있다.

## [C007] langgraph checkpoint-postgres (base.py 마이그레이션과 SQL)

- 출처: LangChain (langchain-ai/langgraph), 2026, https://github.com/langchain-ai/langgraph
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - MIGRATIONS 리스트 위치가 곧 버전 번호이고 checkpoint_migrations(v INTEGER PRIMARY KEY)가 적용 버전을 기록한다. 총 10개 항목(테이블 4, 인덱스 3, ALTER 2, no-op 1).
  - 상태를 3개 테이블로 나눈다. checkpoints는 JSONB 본문과 metadata, checkpoint_blobs는 채널별 큰 값(BYTEA), checkpoint_writes는 단계별 쓰기(task_id, idx 단위)이다.
  - 블롭은 (thread_id, checkpoint_ns, channel, version) 키로 한 번만 저장하고 INSERT ... ON CONFLICT DO NOTHING으로 중복을 막는다. 체크포인트는 channel_versions로 블롭을 참조한다.
  - 보존은 prune 전략 keep_latest / delete로 구현한다. 오래된 체크포인트를 지운 뒤 어떤 남은 체크포인트도 참조하지 않는 블롭만 삭제하고, REPEATABLE READ 스냅샷 안에서 조인 없이 기본키 조회로 처리한다.
- 설계에 주는 것:
  - 큰 페이로드(프롬프트·응답 전문·RAG 청크 원문)는 이벤트 행에서 분리해 별도 blob 테이블(키: 실행 ID + 채널/종류 + 버전·해시, 타입 컬럼 포함)에 두고, 이벤트 행은 JSONB 요약과 참조 키만 갖게 한다.
  - 토론 3라운드의 단계별 출력은 checkpoint_writes처럼 (run_id, 단계 id, task_id, idx) 복합 기본키로 두고 ON CONFLICT DO NOTHING 또는 DO UPDATE로 멱등 쓰기를 한다. 재시도와 SSE 재전송에도 중복 행이 생기지 않는다.
  - 모든 테이블에 thread_id(우리 쪽은 요청·세션 ID) 단독 인덱스를 둔다. 자료에서도 기본키 뒤에 thread_id 인덱스를 CREATE INDEX CONCURRENTLY로 나중에 추가했다. 운영 중 인덱스는 CONCURRENTLY로 만든다.
  - 스키마 버전은 마이그레이션 번호 테이블 하나로 관리하고, 새 컬럼은 ALTER TABLE ADD COLUMN IF NOT EXISTS ... DEFAULT로 추가해 기존 행을 깨지 않는다.
  - 보존은 삭제 단위를 요청·세션 단위로 잡고, 본문 테이블을 지운 뒤 참조가 끊긴 블롭만 정리하는 2단계로 한다. 자료는 파티션을 쓰지 않고 DELETE로 처리하므로, 로그 양이 크면 시간 파티션은 우리가 따로 판단해야 한다.
- 스키마 요소:
  - libs/checkpoint-postgres/langgraph/checkpoint/postgres/base.py MIGRATIONS:
  - checkpoint_migrations(v INTEGER PRIMARY KEY)
  - checkpoints(thread_id TEXT NOT NULL, checkpoint_ns TEXT NOT NULL DEFAULT '', checkpoint_id TEXT NOT NULL, parent_checkpoint_id TEXT, type TEXT, checkpoint JSONB NOT NULL, metadata JSONB NOT NULL DEFAULT '{}', PRIMARY KEY (thread_id, checkpoint_ns, checkpoint_id))
  - checkpoint_blobs(thread_id TEXT NOT NULL, checkpoint_ns TEXT NOT NULL DEFAULT '', channel TEXT NOT NULL, version TEXT NOT NULL, type TEXT NOT NULL, blob BYTEA, PRIMARY KEY (thread_id, checkpoint_ns, channel, version)) ; ALTER COLUMN blob DROP not null
  - checkpoint_writes(thread_id TEXT NOT NULL, checkpoint_ns TEXT NOT NULL DEFAULT '', checkpoint_id TEXT NOT NULL, task_id TEXT NOT NULL, idx INTEGER NOT NULL, channel TEXT NOT NULL, type TEXT, blob BYTEA NOT NULL, PRIMARY KEY (thread_id, checkpoint_ns, checkpoint_id, task_id, idx)) ; ADD COLUMN task_path TEXT NOT NULL DEFAULT ''
  - CREATE INDEX CONCURRENTLY IF NOT EXISTS checkpoints_thread_id_idx ON checkpoints(thread_id)
  - CREATE INDEX CONCURRENTLY IF NOT EXISTS checkpoint_blobs_thread_id_idx ON checkpoint_blobs(thread_id)
  - CREATE INDEX CONCURRENTLY IF NOT EXISTS checkpoint_writes_thread_id_idx ON checkpoint_writes(thread_id)
  - PRUNE_STRATEGIES = ("keep_latest", "delete")
- 주의점: 이 스키마는 로그가 아니라 에이전트 재개용 상태 저장소라 최신 상태 보존과 재생이 목적이며, 시간순 조회·집계·파티션 설계는 없다. 외래 키도 없고 참조는 JSONB 안의 channel_versions로 맺으므로 로그 테이블에는 그대로 옮기기 어렵다. 읽은 범위는 base.py 앞 330줄(마이그레이션, 업서트, prune SQL)이며 나머지 약 550줄은 열지 못했다.

## [C008] microsoft/autogen 런타임 로깅 SqliteLogger 와 AutoGen Studio DB 모델

- 출처: Microsoft (autogen), 2024-2025, https://github.com/microsoft/autogen
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 0.2 SqliteLogger 는 SQLite 7개 테이블로 나눈다. chat_completions(호출 단위), agents·oai_wrappers·oai_clients(객체 구성 스냅샷), events(일반 이벤트), function_calls(도구 호출), version(스키마 버전 1행)이다.
  - chat_completions 는 request·response 를 TEXT(JSON)로 통째로 저장하고, cost REAL, is_cached, start_time/end_time, invocation_id, session_id 를 따로 둔다. 인덱스와 외래 키는 없다.
  - 쓰기는 INSERT 한 건마다 전역 threading.Lock 안에서 execute 후 즉시 commit 한다. 실패하면 예외를 던지지 않고 logger.error 만 남긴다. 배치나 비동기 쓰기는 없다.
  - Studio main 의 db.py 는 SQLModel 로 Team, Session, Run, Message 를 둔다. 구성·결과는 JSON 컬럼이고, Run.status 는 enum, 관계는 FK(Message.run_id ON DELETE CASCADE, Run.session_id CASCADE)로 잇는다. 모든 테이블에 id, created_at, updated_at 이 있다.
- 설계에 주는 것:
  - 호출 단위 테이블(llm_calls)을 따로 둔다. 컬럼은 invocation_id, session_id, source_name(어느 에이전트·페르소나), cost, is_cached, start_time, end_time 을 참고한다. 단 우리는 토큰 수, 모델명, 상태, 첫 토큰 시간을 추가해야 한다(자료에는 없는 부분이다).
  - request/response 본문은 JSONB 컬럼 하나로 두되, 조회에 쓰는 값(cost, 시간, 에이전트명, 라운드)은 별도 컬럼으로 뺀다. AutoGen 은 TEXT JSON 이라 본문 안 검색이 안 된다. PostgreSQL 에서는 JSONB 와 큰 본문 분리를 검토한다.
  - 도구·함수 호출(function_calls: function_name, args, returns)과 범용 이벤트(events: event_name, source_name, json_state)를 LLM 호출 테이블과 분리한다. RAG 검색과 문서 적재도 같은 방식으로 별도 테이블 또는 event_name 구분으로 둘 수 있다.
  - Run → Message 계층(session_id, run_id, FK CASCADE)과 Run.status enum 을 본떠, 검토 절차 1회를 run, 라운드·페르소나 발언을 하위 행으로 두는 구조를 쓸 수 있다. AutoGen 로거에는 FK 가 없어 상호 연결이 약하므로 우리는 run_id FK 와 인덱스를 직접 설계해야 한다.
  - 쓰기는 AutoGen 처럼 건건 commit 하지 않는다. SSE 응답 경로를 막지 않도록 큐 후 배치 insert 로 하고, 로그 실패가 본 요청을 깨뜨리지 않게 하는 점(에러를 삼키고 기록만)은 참고한다. version 1행 테이블로 스키마 버전을 두는 방식도 쓸 만하나 우리는 마이그레이션 도구가 대신할 수 있다.
- 스키마 요소:
  - autogen/logger/sqlite_logger.py (0.2): chat_completions(id INTEGER PRIMARY KEY, invocation_id TEXT, client_id INTEGER, wrapper_id INTEGER, session_id TEXT, source_name TEXT, request TEXT, response TEXT, is_cached INEGER, cost REAL, start_time DATETIME DEFAULT CURRENT_TIMESTAMP, end_time DATETIME DEFAULT CURRENT_TIMESTAMP)
  - agents(id INTEGER PRIMARY KEY, agent_id INTEGER, wrapper_id INTEGER, session_id TEXT, name TEXT, class TEXT, init_args TEXT, timestamp DATETIME, UNIQUE(agent_id, session_id))
  - oai_wrappers(id, wrapper_id INTEGER, session_id TEXT, init_args TEXT, timestamp, UNIQUE(wrapper_id, session_id))
  - oai_clients(id, client_id INTEGER, wrapper_id INTEGER, session_id TEXT, class TEXT, init_args TEXT, timestamp, UNIQUE(client_id, session_id))
  - version(id INTEGER PRIMARY KEY CHECK (id = 1), version_number INTEGER NOT NULL)
  - events(event_name TEXT, source_id INTEGER, source_name TEXT, agent_module TEXT DEFAULT NULL, agent_class_name TEXT DEFAULT NULL, id INTEGER PRIMARY KEY, json_state TEXT, timestamp DATETIME DEFAULT CURRENT_TIMESTAMP)
  - function_calls(source_id INTEGER, source_name TEXT, function_name TEXT, args TEXT DEFAULT NULL, returns TEXT DEFAULT NULL, timestamp DATETIME DEFAULT CURRENT_TIMESTAMP)
  - python/packages/autogen-studio/autogenstudio/datamodel/db.py (main): BaseDBModel(id primary_key, created_at, updated_at)
  - Team(component JSON)
  - Message(config JSON, session_id FK session.id ondelete NO ACTION, run_id FK run.id ondelete CASCADE, message_meta JSON)
  - Session(team_id FK team.id ondelete CASCADE)
  - Run(session_id FK session.id CASCADE NOT NULL, status RunStatus enum, task JSON, team_result JSON, messages JSON)
  - EvalRunDB(task_id FK evaltaskdb.id SET NULL, status, start_time, end_time, run_result JSON, score_result JSON)
- 주의점: SqliteLogger 는 SQLite 단일 프로세스용이라 인덱스·파티션·보존·토큰 수 컬럼이 없고, agent_id 는 Python id() 값이라 재시작 후 의미가 없다. Studio 의 Message 는 앱 화면용 대화 기록이어서 운영 로그보다는 제품 데이터에 가깝다. autogen_agentchat 의 _states.py 는 열어 보지 못했다.

## [C009] crewAIInc/crewAI 체크포인트·이벤트·태스크 출력 저장 코드

- 출처: crewAIInc (CrewAI), 2026, https://github.com/crewAIInc/crewAI
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 체크포인트 저장은 checkpoints 테이블 한 개이고 컬럼이 5개뿐이다(id, created_at, parent_id, branch, data). 실행 상태 전체는 data 한 칸에 JSONB 로 넣고, 분기(branch)와 부모(parent_id)로 재실행 계보를 표현한다. 오래된 행은 branch 별로 최근 N개만 남기는 DELETE(rowid DESC LIMIT)로 정리한다.
  - 이벤트는 테이블이 아니라 메모리 그래프(EventRecord, nodes 딕셔너리)로 보관한다. 모든 이벤트가 event_id, parent_event_id, previous_event_id, triggered_by_event_id, started_event_id, emission_sequence 를 갖고, 이 관계가 간선 8종(parent, child, trigger, triggered_by, next, previous, started, completed_by)으로 연결된다. 시작 이벤트와 완료 이벤트는 started_event_id 로 짝을 맺는다.
  - 이벤트 종류는 type 문자열로 구분하고 도메인별 파일 22개로 나뉜다(agent, task, llm, tool_usage, reasoning, memory, knowledge, mcp, flow, checkpoint 등). 대부분 *_started, *_completed, *_failed 3종 쌍이다. LLM 이벤트는 call_id 로 호출을 묶고 model, usage, finish_reason, response_id, 샘플링 파라미터(temperature, top_p, max_tokens, seed 등)를 기록한다.
  - latest_kickoff_task_outputs 는 task_id 를 기본키로 하는 8컬럼 테이블이다. output·inputs 는 JSON, was_replayed 로 재실행 여부를 표시하고 WAL 모드를 쓴다. 이름대로 '가장 최근 실행'만 남기는 덮어쓰기 저장이며 이력 테이블이 아니다. task_key 는 ALTER TABLE ADD COLUMN 으로 나중에 추가했다.
- 설계에 주는 것:
  - 이벤트 한 줄 테이블(append-only)을 하나 둔다. 공통 컬럼은 event_id uuid PK, type text, timestamp timestamptz, emission_sequence bigint 이고, 종류별 필드는 payload jsonb 로 둔다. type 이 수십 종이어도 테이블 하나로 충분하다는 사례이다.
  - 인과 관계용 컬럼 4개를 정규 컬럼으로 둔다. parent_event_id(호출 트리), previous_event_id(순서), triggered_by_event_id(원인), started_event_id(시작-완료 짝)이다. 토론 3라운드, 페르소나, 도구 호출, LLM 호출을 트리로 복원할 수 있고 각 컬럼에 인덱스를 건다.
  - LLM 호출은 call_id 로 started, completed, failed 이벤트를 묶고, model, usage, finish_reason, response_id, 샘플링 파라미터를 전용 컬럼이나 jsonb 키로 남긴다. SSE 스트리밍도 호출 단위 한 건으로 요약해 저장할 수 있다.
  - 재실행용 상태 스냅샷은 이벤트 로그와 별도 테이블로 분리한다. checkpoints 형태(id, created_at, parent_id, branch, data jsonb)를 따라 하되, 보존은 branch 별 최근 N개만 남기는 방식으로 정리한다. 토론 라운드 경계마다 스냅샷을 찍는 용도로 맞다.
  - 공통 컬럼에 task_id, task_name, agent_id, agent_role 이 있다. 우리는 request_id, session_id, persona_id, round 로 바꿔 정규 컬럼에 둔다. 태스크 출력 테이블(task_id PK, output jsonb, inputs jsonb, was_replayed bool, timestamp)은 토론 결과 저장에 참고하되, 덮어쓰기 대신 이력을 남기려면 PK 를 바꿔야 한다.
- 스키마 요소:
  - lib/crewai/src/crewai/state/provider/sqlite_provider.py: CREATE TABLE IF NOT EXISTS checkpoints (id TEXT PRIMARY KEY, created_at TEXT NOT NULL, parent_id TEXT, branch TEXT NOT NULL DEFAULT 'main', data JSONB NOT NULL)
  - sqlite_provider.py: INSERT INTO checkpoints (id, created_at, parent_id, branch, data) VALUES (?, ?, ?, ?, jsonb(?)); SELECT json(data) FROM checkpoints WHERE id = ?
  - sqlite_provider.py: _PRUNE = DELETE FROM checkpoints WHERE branch = ? AND rowid NOT IN (SELECT rowid FROM checkpoints WHERE branch = ? ORDER BY rowid DESC LIMIT ?); PRAGMA journal_mode=WAL
  - lib/crewai/src/crewai/memory/storage/kickoff_task_outputs_storage.py: latest_kickoff_task_outputs (task_id TEXT PRIMARY KEY, task_key TEXT, expected_output TEXT, output JSON, task_index INTEGER, inputs JSON, was_replayed BOOLEAN, timestamp DATETIME DEFAULT CURRENT_TIMESTAMP)
  - kickoff_task_outputs_storage.py: ALTER TABLE latest_kickoff_task_outputs ADD COLUMN task_key TEXT; 조회는 ORDER BY task_index
  - lib/crewai/src/crewai/events/base_events.py BaseEvent: timestamp, type, source_fingerprint, source_type, fingerprint_metadata, task_id, task_name, agent_id, agent_role, event_id, parent_event_id, previous_event_id, triggered_by_event_id, started_event_id, emission_sequence
  - lib/crewai/src/crewai/state/event_record.py: EdgeType = parent, child, trigger, triggered_by, next, previous, started, completed_by; EventNode(event, edges: dict[EdgeType, list[str]]); EventRecord(nodes: dict[str, EventNode])
  - events/types/llm_events.py: LLMEventBase(model, call_id); llm_call_started(messages, tools, temperature, top_p, max_tokens, stream, seed, stop_sequences, frequency_penalty, presence_penalty, n); llm_call_completed(response, call_type, usage, finish_reason, response_id); llm_call_failed(error)
  - events/types/tool_usage_events.py: ToolUsageEvent(tool_name, tool_args, tool_class, run_attempts, delegations, plan_step_number, plan_step_description); tool_usage_finished(started_at, finished_at, from_cache, output, failure); tool_usage_error(error)
  - events/types/task_events.py: task_started(context), task_completed(output), task_failed(error, error_type), task_evaluation(evaluation_type)
  - events/types 파일 목록: a2a, agent, artifact, checkpoint, crew, env, flow, hook, knowledge, llm, llm_guardrail, logging, mcp, memory, observation, reasoning, skill, system, task, tool_usage
- 주의점: 저장소는 SQLite 기반이라 인덱스, 파티션, 외래 키 정의가 없다(PK 외 인덱스는 확인하지 못했다). 이벤트는 DB 테이블이 아니라 메모리 그래프라서, PostgreSQL 이벤트 테이블 DDL 은 이 자료에서 얻지 못하고 필드 목록만 참고할 수 있다. reasoning, agent, memory 이벤트 파일은 필드까지 열어 보지 못했다.

## [C010] camel-ai/camel Workforce 로거와 이벤트 (workforce_logger.py, events.py, workforce_metrics.py, records.py)

- 출처: CAMEL-AI.org, 2026, https://github.com/camel-ai/camel
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - events.py 가 이벤트 13종을 event_type Literal 로 고정한다. log, stream_chunk, task_decomposed, task_created, task_assigned, task_started, task_updated, task_completed, task_failed, worker_created, worker_deleted, queue_status, all_tasks_completed. 모든 이벤트가 공통 필드 event_type, timestamp(UTC), metadata(dict)를 가지며 모델은 frozen, extra='forbid' 이다.
  - WorkforceLogger 는 log_entries 를 메모리 리스트에 쌓는 평면 dict(timestamp, workforce_id, event_type, 이벤트별 필드)로 기록하고 dump_to_json 으로 파일에 내보낸다. DB 테이블은 없다. 영속 저장과 인덱스는 정의되지 않는다.
  - 작업 계층은 task_id, parent_task_id 로 트리를 표현하고 task_decomposed 는 parent_task_id 와 subtask_ids 를 한 이벤트에 담는다. task_completed 는 processing_time_seconds, token_usage(Dict[str,int]), result_summary 를 갖고, task_failed 는 error_message 를 갖는다.
  - stream_chunk 는 기본 로깅이 꺼져 있다(log_stream_chunks=False). 켜도 청크당 stream_chunk_text_limit=1000자로 자른다. 메모리 무한 증가를 막기 위한 설계로 주석에 명시돼 있다. get_kpis 는 로그 재생으로 생성/완료/실패 수, 워커 가동률, 대기 시간을 계산한다.
- 설계에 주는 것:
  - 이벤트 테이블 하나에 공통 컬럼(id, ts timestamptz, workflow_id, event_type, task_id, parent_task_id, worker_id)을 두고 이벤트별 나머지 필드는 payload jsonb 에 넣는 구조가 camel 의 평면 dict + metadata 와 같다. event_type 은 text + CHECK 또는 enum 으로 13종 수준의 닫힌 목록을 둔다. 토론 절차라면 round_created, persona_assigned, persona_started, persona_completed, persona_failed 처럼 옮긴다.
  - 작업 트리는 parent_task_id 자기참조 컬럼(인덱스 포함)으로 두고, 분해 이벤트의 subtask_ids 배열은 중복이므로 task_created 의 parent_task_id 만으로 복원 가능하게 한다. (workflow_id, task_id, ts) 복합 인덱스가 한 작업 이력 조회에 맞다.
  - 완료 이벤트의 processing_time_seconds, token_usage 는 jsonb 안에 두지 말고 duration_ms, prompt_tokens, completion_tokens 정수 컬럼으로 빼면 집계가 쉽다. camel 은 dict 로 둬서 get_kpis 가 매번 로그를 재생해야 한다.
  - SSE 청크 같은 고빈도 이벤트는 기본 off, 켜더라도 텍스트 길이 상한을 두는 camel 방식을 따른다. 별도 테이블이나 짧은 보존 기간으로 분리하고 청크 본문은 잘라 저장한다.
  - task_updated 의 update_type(replan, reassign, manual)과 old_value, new_value 처럼 상태 변경을 덮어쓰지 않고 이벤트로 추가하는 append-only 방식을 쓴다. 현재 상태는 이벤트 재생 또는 별도 요약 테이블로 얻는다.
- 스키마 요소:
  - camel/societies/workforce/events.py: WorkforceEventBase(event_type: Literal[13종], metadata: Optional[Dict[str, Any]], timestamp: datetime = now(UTC)), model_config frozen=True extra='forbid'
  - events.py LogEvent: message: str, level: Literal[debug,info,warning,error,critical], color
  - events.py StreamChunkEvent: text: str, stream_accumulate_mode: str='accumulate', task_id, worker_id
  - events.py WorkerCreatedEvent: worker_id, worker_type, role; WorkerDeletedEvent: worker_id, reason
  - events.py TaskDecomposedEvent: parent_task_id, subtask_ids: List[str]
  - events.py TaskCreatedEvent: task_id, description, parent_task_id, task_type
  - events.py TaskAssignedEvent: task_id, worker_id, queue_time_seconds, dependencies: List[str]
  - events.py TaskStartedEvent: task_id, worker_id
  - events.py TaskUpdatedEvent: task_id, worker_id, update_type: Literal[replan,reassign,manual], old_value, new_value, parent_task_id, metadata
  - events.py TaskCompletedEvent: task_id, worker_id, parent_task_id, result_summary, processing_time_seconds: float, token_usage: Dict[str,int]
  - events.py TaskFailedEvent: task_id, parent_task_id, error_message: str, worker_id
  - events.py QueueStatusEvent: queue_name, length: int, pending_task_ids; AllTasksCompletedEvent (공통 필드만)
  - workforce_logger.py _log_event 의 log_entry 키: timestamp(isoformat), workforce_id, event_type, **kwargs; WorkforceLogger(workforce_id, log_stream_chunks=False, stream_chunk_text_limit=1000)
  - workforce_logger.py 메모리 구조: log_entries: List[Dict], _task_hierarchy{parent, children, status, description, assigned_to}, _worker_information{current_task_id, status, tasks_completed}
  - workforce_metrics.py WorkforceMetrics(ABC): reset_task_data, dump_to_json(file_path), get_ascii_tree_representation, get_kpis
  - get_kpis 출력 키: total_tasks_created, total_tasks_completed, total_tasks_failed, worker_utilization, current_pending_tasks, total_workforce_running_time_seconds
  - camel/memories/records.py MemoryRecord: message, role_at_backend: OpenAIBackendRole, uuid: UUID(uuid4), extra_info: Dict[str,str], timestamp: float(time_ns/1e9), agent_id: str
- 주의점: DB 테이블, 인덱스, 파티션, 보존 정책이 없고 메모리 리스트와 JSON 덤프뿐인 이벤트 형식이라 컬럼 타입과 인덱스는 우리가 정해야 한다. LLM 호출 단위(모델, 지연, 비용) 로그와 RAG 검색 로그는 이 자료에 없다. records.py 는 대화 메모리 레코드라 운영 로그와 성격이 다르다.

## [C011] letta-ai/letta 0.16.8 ORM 모델 (runs, steps, messages, groups, step_metrics, run_metrics, provider_traces)

- 출처: Letta (letta-ai), 2026, https://github.com/letta-ai/letta
- 열람 수준: full
- 근거 수준: production_case
- 핵심 내용:
  - 실행 단위가 runs(요청 1건) → steps(LLM 호출 1회) → messages 3단 계층이다. steps.run_id 와 messages.run_id/step_id 는 모두 ON DELETE SET NULL 이라 상위가 지워져도 하위 기록이 남는다.
  - 실패 사유가 두 층에 있다. runs.stop_reason(String)은 StopReasonType 열거형 13종(end_turn, error, llm_api_error, invalid_llm_response, invalid_tool_call, max_steps, max_tokens_exceeded, no_tool_call, tool_rule, cancelled, insufficient_credits, requires_approval, context_window_overflow_in_system_prompt)이고, 열거형이 run status 를 결정한다. steps 에는 status(pending/success/failed), error_type, error_data(JSON)가 있다.
  - 토큰은 steps 의 정수 열로 따로 둔다(prompt/completion/total 은 default 0, cached_input/cache_write/reasoning 은 NULL 허용으로 '제공자가 보고 안 함'과 0을 구분). 제공자별 세부는 JSON(prompt_tokens_details, completion_tokens_details)에 둔다.
  - 시간 지표와 원문 페이로드를 본 테이블에서 분리했다. step_metrics·run_metrics 는 본 행 id 를 PK 겸 FK(ON DELETE CASCADE)로 쓰는 1:1 확장 테이블이고 시간은 BigInteger 나노초다. provider_traces 는 request_json/response_json 전문을 step_id 인덱스로 따로 보관한다.
- 설계에 주는 것:
  - 3단 계층 테이블을 둔다: 검토 절차 1회 = run, LLM 호출 1회 = step(페르소나·라운드 번호 열 추가), 메시지는 별도. 하위 FK 는 ON DELETE SET NULL 로 해서 보존 기간이 달라도 기록이 깨지지 않게 한다.
  - 실패 사유 열은 'stop_reason(고정 열거형 문자열) + error_type + error_data JSON' 세 겹으로 둔다. 우리도 llm_api_error, max_steps, cancelled, 컨텍스트 초과 같은 값 집합을 먼저 정하고 문자열 열에 넣으면 PG enum 변경 마이그레이션 부담을 피한다(Letta 는 String 사용).
  - 토큰 열은 정수 컬럼으로 빼 집계 쿼리를 쉽게 하고, 캐시·추론 토큰은 NULL 허용으로 '미보고'와 0을 구분한다. 제공자 원본 세부는 JSONB 로 둔다. 비용 집계가 목적이면 model, provider, model_endpoint 도 steps 에 같이 둔다.
  - 지연시간(TTFT, LLM 호출 시간, 도구 실행 시간)은 steps 본 행이 아니라 1:1 metrics 테이블에 나노초 BigInteger 로 두고, SSE 의 ttft_ns 는 runs 에 둔다. 요청·응답 원문은 별도 trace 테이블로 분리해 보존 기간을 짧게 가져갈 수 있다.
  - 인덱스는 최소로 간다: runs(created_at,id), runs(agent_id), steps(run_id), step_metrics(run_id), messages(run_id,sequence_id), messages(step_id), provider_traces(step_id). 순서 보장용 sequence_id 는 서버가 채우는 unique BigInteger 로 둔다. 멀티 에이전트 그룹은 messages.group_id 와 sender_id 로 표현한다.
- 스키마 요소:
  - letta/orm/run.py: runs (id String PK 'run-<uuid>', status String default created, completed_at, stop_reason String, background Boolean, metadata_ JSON, request_config JSON, agent_id FK agents.id NOT NULL, conversation_id FK conversations.id ON DELETE SET NULL, callback_url, callback_sent_at, callback_status_code, callback_error, ttft_ns BigInteger, total_duration_ns BigInteger; Index ix_runs_created_at(created_at,id), ix_runs_agent_id, ix_runs_organization_id, ix_runs_conversation_id)
  - letta/orm/step.py: steps (id 'step-<uuid>', origin, organization_id FK ON DELETE RESTRICT, provider_id FK RESTRICT, run_id FK runs.id ON DELETE SET NULL, agent_id, provider_name, provider_category, model, model_handle, model_endpoint, context_window_limit, completion_tokens default 0, prompt_tokens default 0, total_tokens default 0, cached_input_tokens, cache_write_tokens, reasoning_tokens, completion_tokens_details JSON, prompt_tokens_details JSON, stop_reason, tags JSON, tid, trace_id, request_id, feedback, error_type, error_data JSON, status; Index ix_steps_run_id)
  - letta/orm/message.py: messages (id PK, role, text, content, model, name, tool_calls, tool_call_id, step_id FK steps.id ON DELETE SET NULL, run_id FK runs.id ON DELETE SET NULL, otid, tool_returns, group_id, sender_id, batch_item_id, conversation_id FK SET NULL, is_err, approval_request_id, approve, denial_reason, approvals, sequence_id BigInteger server_default FetchedValue unique not null; Index idx_messages_on_updated_at, ix_messages_agent_created_at(agent_id,created_at), ix_messages_agent_conversation_sequence(agent_id,conversation_id,sequence_id), ix_messages_created_at(created_at,id), ix_messages_agent_sequence(agent_id,sequence_id), ix_messages_org_agent(organization_id,agent_id), ix_messages_run_sequence(run_id,sequence_id), idx_messages_step_id(step_id))
  - letta/orm/step_metrics.py: step_metrics (id FK steps.id ON DELETE CASCADE PK, organization_id FK RESTRICT, provider_id FK RESTRICT, run_id FK runs.id SET NULL, step_start_ns, llm_request_start_ns, llm_request_ns, tool_execution_ns, step_ns all BigInteger, base_template_id, template_id; Index ix_step_metrics_run_id)
  - letta/orm/run_metrics.py: run_metrics (id FK runs.id ON DELETE CASCADE PK, run_start_ns BigInteger, run_ns BigInteger, num_steps Integer, tools_used JSON)
  - letta/orm/provider_trace.py: provider_traces (id 'provider_trace-<uuid>', request_json JSON not null, response_json JSON not null, step_id String nullable, agent_id, agent_tags JSON, call_type, run_id, source, org_id, user_id, compaction_settings JSON, llm_config JSON; Index ix_step_id(step_id)); step_id/run_id 는 FK 가 아닌 일반 String
  - letta/orm/group.py: groups (id 'group-<uuid>', description, manager_type, manager_agent_id FK agents.id RESTRICT, termination_token, max_turns, turns_counter, last_processed_message_id, hidden, agent_ids JSON); 보조 테이블 groups_agents, groups_blocks
  - letta/schemas/letta_stop_reason.py: StopReasonType 열거형 13종
  - alembic/versions 중 확인한 파일명: 5fb8bba2c373_add_step_metrics, a1b2c3d4e5f6_add_index_to_step_metrics_run_id, 3e54e2fa2f7e_add_usage_columns_to_steps, 175dd10fb916_add_prompt_tokens_details_to_steps, 9275f62ad282_add_v2_protocol_fields_to_provider_traces, a1b2c3d4e5f8_create_provider_trace_metadata_table, 89b595051e48_replace_composite_runs_index
- 주의점: ORM 모델 7개와 stop_reason 열거형 파일은 전문을 읽었지만 alembic 마이그레이션 167개는 파일명 목록만 보고 내용은 열지 않았다(인덱스·파티션의 실제 DDL, 보존 정책은 확인하지 못했다). 파티셔닝과 보존 기간 설정은 ORM 코드에서 찾지 못했고, 모든 로그가 JSON(B 아님)·String 기반이라 우리가 쓸 PostgreSQL 전용 타입(JSONB, enum, 파티션)과는 다르다. Letta 는 단일 에이전트 중심이라 3라운드 토론의 라운드·페르소나 단위는 직접 열을 추가해야 한다.

## [C012] google/adk-python 세션·이벤트 DB 스키마 (v0 pickle, v1 JSON)

- 출처: Google (adk-python, Apache-2.0), 2026, https://github.com/google/adk-python
- 열람 수준: full
- 근거 수준: spec
- 핵심 내용:
  - v0 events 테이블은 author, actions(pickle), branch, content, usage_metadata, partial, turn_complete, error_code, error_message, interrupted 등 컬럼이 20개 가까이 되었다. v1은 events를 id·app_name·user_id·session_id·invocation_id·timestamp·event_data(JSON) 로 줄이고 나머지를 event_data 한 칸에 넣는다(schemas/v1.py).
  - events 의 PK 는 (id, app_name, user_id, session_id) 4열 복합키이고, (app_name, user_id, session_id) 가 sessions 를 가리키는 FK 에 ondelete=CASCADE 다. 조회용 인덱스 idx_events_app_user_session_ts_id 는 (app_name, user_id, session_id, timestamp DESC, id DESC) 다.
  - 스키마 버전은 adk_internal_metadata(key varchar(128) PK, value varchar(256)) 에 key='schema_version' 으로 저장한다(버전 '0' pickle, '1' JSON). 마이그레이션은 MIGRATIONS 딕셔너리 {시작버전: (끝버전, 함수)} 를 따라 순차 실행하며, 제자리 변환은 막고 원본과 대상 DB 를 다르게 받는다.
  - 키 길이 상수는 DEFAULT_MAX_KEY_LENGTH=128, DEFAULT_MAX_VARCHAR_LENGTH=256 이다. JSON 은 PostgreSQL 에서 JSONB 가 아니라 JSON 타입을 쓴다. JSONB 가 키 순서를 바꾸고 -0.0, 1e23 같은 실수를 고쳐 쓰기 때문이라고 주석에 적혀 있다(schemas/shared.py:63 부근).
- 설계에 주는 것:
  - 이벤트 표는 고정 컬럼(id, 세션 키, invocation_id 에 해당하는 실행 ID, 시각)과 가변 본문 JSON 한 칸으로 나눈다. ADK 가 v0 의 컬럼 다수 구조에서 v1 의 JSON 한 칸으로 옮긴 것은 필드가 자주 늘어 마이그레이션이 잦았다는 뜻으로 추정한다(주석에 이유가 명시돼 있지는 않다). 검색·집계에 쓸 값(종류, 에이전트명, 오류 코드, 토큰 수)은 컬럼으로 빼 둔다.
  - 자식 이벤트 표에 부모 세션으로 가는 복합 FK 와 ON DELETE CASCADE 를 둔다. 토론 한 건(세션) 삭제 시 라운드·발언 로그가 같이 지워지고, 보존 정책을 세션 단위로 걸 수 있다. 다만 로그를 길게 보존하려면 CASCADE 를 쓰지 않거나 파티션 DROP 으로 대체해야 한다.
  - 조회 인덱스는 (세션 키, timestamp DESC, id DESC) 형태로 둔다. 한 세션의 이벤트를 최신순 또는 순서대로 읽는 경로에 맞고, 같은 시각 이벤트의 순서를 id 로 결정한다. SSE 청크처럼 같은 시각이 많은 로그에 맞는 패턴이다.
  - 스키마 버전을 adk_internal_metadata 같은 key/value 표에 저장하고 앱 기동 시 읽어 호환성을 판단한다. 우리 시스템도 Alembic 과 별개로 로그 payload 의 스키마 버전을 컬럼(schema_version)으로 두면 event_data JSON 이 바뀌어도 옛 행을 읽을 수 있다.
  - 타임스탬프는 UTC 로 저장하고, JSON payload 안에 원본 epoch 를 함께 둔다. ADK 는 timestamp 컬럼이 naive 로컬 시각이라 서머타임 때 순서가 뒤바뀐 버그를 payload 의 epoch 를 우선 읽어 피했다. 우리는 timestamptz 를 쓰면 이 문제를 피할 수 있다. JSON 컬럼 타입은 JSONB 를 기본으로 하되 원문 보존이 필요한 요청·응답 본문은 JSON 이나 text 로 따로 두는 선택지를 검토한다.
- 스키마 요소:
  - src/google/adk/sessions/schemas/v1.py: adk_internal_metadata(key String(128) PK, value String(256))
  - v1.py: sessions(app_name String(128) PK, user_id String(128) PK, id String(128) PK default uuid, state MutableDict DynamicJSON default dict, create_time PreciseTimestamp default func.now(), update_time PreciseTimestamp default func.now(), 낙관적 동시성용 get_update_marker)
  - v1.py: events(id String(128) PK, app_name String(128) PK, user_id String(128) PK, session_id String(128) PK, invocation_id String(256), timestamp PreciseTimestamp default func.now(), event_data DynamicJSON nullable)
  - v1.py events: ForeignKeyConstraint([app_name,user_id,session_id] -> sessions.[app_name,user_id,id], ondelete=CASCADE)
  - v1.py events: Index idx_events_app_user_session_ts_id (app_name, user_id, session_id, desc(timestamp), desc(id))
  - v1.py: app_states(app_name PK, state DynamicJSON, update_time onupdate=func.now()), user_states(app_name PK, user_id PK, state DynamicJSON, update_time onupdate=func.now())
  - schemas/v0.py events 추가 컬럼: author String(256), actions DynamicPickleType, long_running_tool_ids_json Text, branch String(256), content/grounding_metadata/custom_metadata/usage_metadata/citation_metadata DynamicJSON, partial/turn_complete/interrupted Boolean, error_code String(256), error_message Text, input_transcription/output_transcription JSON
  - schemas/shared.py: DEFAULT_MAX_KEY_LENGTH=128, DEFAULT_MAX_VARCHAR_LENGTH=256, DynamicJSON(PostgreSQL 은 postgresql.JSON), PreciseTimestamp(MySQL DATETIME(fsp=6), MSSQL DATETIME2(6))
  - migration/_schema_check_utils.py: SCHEMA_VERSION_KEY='schema_version', SCHEMA_VERSION_0_PICKLE='0', SCHEMA_VERSION_1_JSON='1', LATEST_SCHEMA_VERSION
  - migration/migration_runner.py: MIGRATIONS={'0': ('1', migrate_from_sqlalchemy_pickle.migrate)}, upgrade(source_db_url, dest_db_url, allow_unsafe_unpickling)
  - events/event.py: Event(LlmResponse) 필드 id, invocation_id, author, actions(EventActions), output, node_info(NodeInfo: path, output_for, message_as_output), custom_metadata
- 주의점: ADK 는 대화 세션 저장소이지 운영 로그·추적 시스템이 아니라서 파티션, 보존 기간, 비동기 배치 쓰기, 비용 컬럼이 없다. 키가 String(128) 복합 PK 라 여러 DB 를 지원하는 대신 PostgreSQL 전용 최적화(uuid, timestamptz, JSONB, 파티션)는 쓰지 않았다. 마이그레이션은 Alembic 이 아니라 원본에서 다른 DB 로 복사하는 방식이어서 운영 중 무중단 변경에는 맞지 않는다. v0 에서 v1 로 옮긴 이유는 코드에 직접 적혀 있지 않아 추정이다.
