# 02. 생각 과정과 진행 표시

AI 채팅 UX 조사의 한 주제다. 조사한 에이전트가 직접 열어 읽었다고 보고한 출처 20건과, 거기서 뽑은 설계 규칙 12개를 적는다.

- 내용은 에이전트가 요약한 것이다. 사람이 원문과 다시 대조하지 않았다.
- 규칙의 근거 수준은 측정(실험이나 측정), 가이드라인(공식 권고), 관행(제품 관행이나 전문가 의견) 셋으로 나눈다.

## 설계 규칙

1. **(가이드라인)** '생각하는 중' 표시는 질문을 보낸 뒤 1초 안에 띄운다. 첫 글자가 0.5초 안에 오면 띄우지 않고 바로 답을 그린다
   - 이유: 1초를 넘으면 시스템이 일하고 있음을 보여야 하고, 거의 즉시 끝나는 동작에 표시를 깜빡이면 소음이 된다. Cloudscape는 실제 추론이 없을 때 thinking을 로딩 대용으로 쓰지 말라고 한다
   - 근거: [nngroup.com](https://www.nngroup.com/articles/response-times-3-important-limits/), [nngroup.com](https://www.nngroup.com/articles/progress-indicators/), [cloudscape.design](https://cloudscape.design/patterns/genai/thinking/)
2. **(가이드라인)** 진행 중 라벨은 '생각하는 중'으로 고정하고, 끝나면 '4초 동안 생각함'처럼 반올림한 소요 시간으로 바꾼다. 실시간 초 카운터는 10초를 넘을 때만 붙인다
   - 이유: Cloudscape는 진행 중엔 일정한 라벨, 소요 시간은 완료 뒤에만 보이라고 한다. NN/g는 10초를 넘으면 주의가 끊기므로 시간 정보와 중단 수단을 주라고 한다. Stream은 실행 중 경과 시간을 세는 관행을 쓴다. 지금 시안의 '생각하는 중 · 4초'는 10초 미만 구간에서 숫자가 계속 바뀌어 시선을 끈다
   - 근거: [cloudscape.design](https://cloudscape.design/patterns/genai/thinking/), [nngroup.com](https://www.nngroup.com/articles/response-times-3-important-limits/), [getstream.io](https://getstream.io/chat/docs/sdk/react/ai-components/reasoning-and-tool-calls/)
3. **(관행)** 3단계 진행 목록은 서버가 실제로 보내는 단계 이벤트(예: 질문 이해, 검토 결과에서 근거 찾기, 답 작성)와 1:1로 묶는다. 타이머로 체크를 넘기는 가짜 진행은 쓰지 않는다
   - 이유: 실제 단계 상태를 반영하지 않는 진행 표시는 함정으로 꼽히고, 동적 체크리스트는 백엔드 단계 완료 이벤트로 움직여야 한다. 계획과 실행이 말없이 어긋나면 신뢰가 무너진다
   - 근거: [shapeof.ai](https://www.shapeof.ai/patterns/stream-of-thought), [smashingmagazine.com](https://smashingmagazine.com/2026/05/practical-interface-patterns-ai-transparency/), [shapeof.ai](https://shapeof.ai/patterns/action-plan)
4. **(관행)** 단계 문구는 '행동 + 대상 + 조건'으로 쓴다. 예: '처리 중' 대신 '검토 결과 3라운드에서 일정 관련 의견 찾는 중'. 1인칭('제가 생각해보니')과 감정 표현은 쓰지 않는다
   - 이유: 구체적 상태 문구는 멈춤과 진행을 구분하게 해 준다. 1인칭 설명은 모델 능력을 과대평가하게 만들고, 업무용 고위험 맥락에는 건조하고 정확한 말투가 맞다
   - 근거: [smashingmagazine.com](https://smashingmagazine.com/2026/05/practical-interface-patterns-ai-transparency/), [nngroup.com](https://www.nngroup.com/articles/explainable-ai/)
5. **(가이드라인)** 생각 과정(진행 목록)은 답이 나오기 시작하면 한 줄 요약으로 자동으로 접고, 눌러야 펼친다. 펼친 내용은 시간순으로 쌓인 그대로 두고 완료 뒤 고치지 않는다
   - 이유: 채팅에서는 답이 주 콘텐츠이므로 thinking을 기본으로 접는다. MUI는 스트리밍이 끝나면 자동으로 접고, Vercel AI Elements도 기본값이 접힘이다. 요약을 기본으로 보이고 요청 시 펼치는 방식이 권고된다
   - 근거: [cloudscape.design](https://cloudscape.design/patterns/genai/thinking/), [mui.com](https://mui.com/x/react-chat/ai-and-agents/reasoning/), [elements.ai-sdk.dev](https://elements.ai-sdk.dev/components/chain-of-thought), [arxiv.org](https://arxiv.org/html/2603.07306v1)
6. **(측정)** 모델의 원문 추론(긴 생각 텍스트)은 기본 화면에 노출하지 않는다. 보여줄 때는 단계 이름과 근거 위치만 담은 요약으로 제한한다
   - 이유: 전체 추론 기록 조건은 정답 수 5.46으로 답만(6.18)보다 낮았고 과대평가는 2.44문항으로 가장 컸다. 추론 기록은 정답 여부와 무관하게 수용률만 올리며, Anthropic도 보이는 생각이 내부를 그대로 반영한다고 확신하지 못한다고 밝힌다
   - 근거: [arxiv.org](https://arxiv.org/html/2605.25856v1), [arxiv.org](https://arxiv.org/abs/2605.10930), [anthropic.com](https://www.anthropic.com/news/visible-extended-thinking), [nngroup.com](https://www.nngroup.com/articles/explainable-ai/)
7. **(가이드라인)** 답변 아래 근거 줄('검토 결과에서 답함')을 클릭 가능한 출처로 만든다. 누르면 해당 페르소나와 라운드의 구절로 이동하고, 라벨은 '출처' 대신 '3라운드 법무 의견'처럼 구체적으로 쓴다
   - 이유: 출처는 해당 주장 옆에, 설명적 라벨로, 관련 구절로 연결하라고 권한다. 결과에 '어떻게 나왔는지 보기' 감사 기록을 상시 두면 실시간으로 보지 않은 사용자도 검증할 수 있다
   - 근거: [nngroup.com](https://www.nngroup.com/articles/explainable-ai/), [smashingmagazine.com](https://smashingmagazine.com/2026/05/practical-interface-patterns-ai-transparency/), [microsoft.com](https://www.microsoft.com/en-us/haxtoolkit/library/pattern/13/)
8. **(측정)** 검토 결과 안에서 페르소나 의견이 갈린 질문에는 '찬성 쪽 근거'와 '반대 쪽 근거'를 나란히 보여준다. 한쪽 결론만 확신하는 말투로 내지 않는다
   - 이유: 찬반 양쪽 논거를 주는 이중 설명만이 맞는 답과 틀린 답을 구분하는 능력을 높였다. 확신하는 말투는 추론의 질과 무관하게 채택률을 0.84에서 0.96으로 올리고 오류 탐지를 떨어뜨렸다
   - 근거: [arxiv.org](https://arxiv.org/abs/2605.10930), [arxiv.org](https://arxiv.org/html/2603.07306v1), [arxiv.org](https://arxiv.org/abs/2511.12001v2)
9. **(측정)** 검토 결과에 없는 내용을 물으면 '검토 결과에 이 내용은 없습니다'를 근거 줄에 밝히고, 사용자에게 검토가 모르는 사정이 있는지 묻는 선택지를 보여준다
   - 이유: 데이터가 없어 사용자 판단에 기대야 할 때는 알리라고 권한다. 추론을 보여주면 사람만 아는 정보로 얻는 정확도 이득이 18.2%에서 15.0%로 줄었고, 저자들은 AI가 놓친 것을 사용자가 꺼내도록 묻는 설계를 제안한다
   - 근거: [pair.withgoogle.com](https://pair.withgoogle.com/chapter/explainability-trust/), [arxiv.org](https://arxiv.org/html/2511.04050v1)
10. **(가이드라인)** '생각하는 중' 동안에도 멈추기 버튼과 Esc를 활성화한다. 멈추면 그때까지 끝난 단계는 체크된 채 남기고, 단계가 실패하면 실패한 단계만 표시하고 다시 시도 버튼을 붙인다
   - 이유: 10초를 넘는 대기에는 눈에 띄는 중단 수단을 주라고 한다. 건너뛰면 그때까지의 추론을 남기라는 지침과, 전체 실패 배너 대신 항목별 부분 성공을 보여주라는 권고가 있다
   - 근거: [nngroup.com](https://www.nngroup.com/articles/response-times-3-important-limits/), [cloudscape.design](https://cloudscape.design/patterns/genai/thinking/), [smashingmagazine.com](https://smashingmagazine.com/2026/05/practical-interface-patterns-ai-transparency/), [getstream.io](https://getstream.io/chat/docs/sdk/react/ai-components/reasoning-and-tool-calls/)
11. **(관행)** '검토 다시 돌리기'처럼 시간과 비용이 큰 작업은 실행 전에 무엇을 다시 하는지(페르소나 수, 라운드 수, 예상 시간)를 한두 줄로 보여주고 확인을 받는다. 일반 질문 답변에는 확인을 넣지 않는다
   - 이유: 비용이 큰 작업은 자원을 쓰기 전에 계획을 보여주되, 모든 작업에 확인을 받으면 마찰이 생긴다. 고영향 작업에만 의도 미리보기를 쓰라는 위험 분류와 같다
   - 근거: [shapeof.ai](https://shapeof.ai/patterns/action-plan), [smashingmagazine.com](https://smashingmagazine.com/2026/04/identifying-necessary-transparency-moments-agentic-ai-part1/)
12. **(가이드라인)** 진행 단계는 3~4개로 유지하고, 서버 핑이나 내부 함수 이름, 토큰 수, 시스템 프롬프트 같은 기술 이벤트는 화면에 내지 않는다
   - 이유: 모든 로그를 흘리면 알림 무감각이 생기고, 결정적이고 위험 낮은 단계는 숨기라고 한다. Cloudscape는 비밀값, 토큰 사용량, 시스템 프롬프트 노출을 금지한다
   - 근거: [smashingmagazine.com](https://smashingmagazine.com/2026/04/identifying-necessary-transparency-moments-agentic-ai-part1/), [cloudscape.design](https://cloudscape.design/patterns/genai/thinking/), [shapeof.ai](https://www.shapeof.ai/patterns/stream-of-thought)

## 출처

### 1. Explainability + Trust

- 발행처: Google PAIR (가이드라인)
- 주소: <https://pair.withgoogle.com/chapter/explainability-trust/>
- 신뢰를 최대화하지 말고 보정하라고 권한다. 믿을 만한 곳에서는 믿고, 아닌 곳에서는 다시 확인하게 만드는 것이 목표다
- 부분 설명이 대개 가장 낫다. 신뢰와 결정에 영향을 주는 부분만 설명하고, 더 알고 싶은 사람에게는 점진적 공개로 세부를 준다
- 기대대로 동작할 때는 설명을 생략해도 된다. 고위험 상황에서는 '무엇'만 말하지 말고 '왜'를 함께 말하라고 적혀 있다
- 데이터가 부족해 사용자가 스스로 판단해야 할 때는 그 사실을 알리라고 권한다
- 신뢰도 표시는 결정에 영향이 없거나 맹신을 부를 수 있으면 생략하라고 한다. 85.8%와 87% 같은 차이는 사용자 행동을 바꾸지 않는다는 예를 든다

### 2. Explainable AI in Chat Interfaces

- 발행처: Nielsen Norman Group (글)
- 주소: <https://www.nngroup.com/articles/explainable-ai/>
- 챗봇의 단계별 추론은 사후 합리화인 경우가 많고, 영향을 준 요인을 빠뜨리거나 틀린 답을 정당화할 수 있다고 적는다
- 확실성이나 투명성을 암시하는 단계별 설명 표시를 피하고, 출처와 한계를 명확히 밝히는 방식을 쓰라고 권한다
- '제가 문제를 생각해봤습니다' 같은 1인칭 설명은 모델 능력을 과대평가하게 만든다며 중립적이고 사실적인 표현을 권한다
- 출처는 해당 주장 바로 옆에 두고, '출처' 대신 설명적 라벨을 쓰고, 관련 구절로 연결하라고 권한다
- 면책 문구는 입력창 근처에 쉬운 말로 두고 구체적 행동과 짝지으라고 한다. 푸터나 도움말 아이콘 뒤의 문구는 무시된다

### 3. Thinking (Generative AI patterns)

- 발행처: AWS Cloudscape Design System (가이드라인)
- 주소: <https://cloudscape.design/patterns/genai/thinking/>
- 실제로 추가 추론이 있을 때만 thinking을 쓰고, 일반 로딩 대용으로 쓰지 말라고 한다
- 채팅처럼 답변이 주 콘텐츠인 화면에서는 thinking을 기본으로 접어 두고, 사용자가 원할 때 펼치게 하라고 한다
- 진행 중 라벨은 'Thinking...'처럼 바뀌지 않는 짧은 문구로, 완료 라벨은 'Thought for 14s'처럼 쓴다. 소요 시간은 완료되거나 건너뛴 뒤에만 반올림한 값으로 보여 준다
- 라벨 자리를 생각 내용으로 바꿔 끼우지 말라고 한다. 깜빡임이 생기므로 내용은 본문 영역에 둔다
- 도구 호출처럼 순서 있는 동작은 steps 컴포넌트로 보여 주고, 비밀값, 토큰 사용량, 시스템 프롬프트는 노출하지 말라고 한다
- 내용은 시간순으로 쌓이고 thinking이 끝난 뒤에는 바뀌지 않는다. 건너뛰기를 누르면 그때까지의 추론은 남긴다

### 4. HAX Design Library: Guidelines 1, 2, 11

- 발행처: Microsoft HAX Toolkit (가이드라인)
- 주소: <https://www.microsoft.com/en-us/haxtoolkit/library/pattern/13/>
- G1 '시스템이 무엇을 할 수 있는지 명확히 하라', G2 '얼마나 잘할 수 있는지 명확히 하라', G11 '시스템이 왜 그렇게 했는지 명확히 하라'를 제시한다
- G11의 패턴으로 지역 설명(11A), 전역 설명(11B), 출력 속성 제시(11C), 입력 속성과 출력 연결(11D), 예시 기반 설명(11F), '만약' 설명(11G)을 둔다

### 5. Guidelines for Human-AI Interaction

- 발행처: Microsoft Research (CHI 2019) (논문)
- 주소: <https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/>
- 일반 적용 가능한 인간-AI 상호작용 설계 지침 18개를 제시한다
- 디자인 실무자 49명이 인기 AI 제품 20개를 대상으로 지침을 검증했다

### 6. Revealing AI Reasoning Increases Trust but Crowds Out Unique Human Knowledge

- 발행처: arXiv (논문)
- 주소: <https://arxiv.org/html/2511.04050v1>
- 사전 등록 실험 N=752. 채용 판단 과제에서 추론 없음, 짧은 추론, 긴 추론을 비교했다
- AI가 모르는 정보를 사람이 가진 단계에서 AI 동의율이 77.3%(추론 없음)에서 81.3%(짧은 추론), 81.7%(긴 추론)로 올랐다
- 사람만 아는 정보로 얻는 정확도 이득이 18.2%에서 16.2%, 15.0%로 줄었다. 추론을 보여주면 사람의 고유 지식이 밀려났다
- 짧은 추론과 긴 추론 사이에는 신뢰와 동의율 차이가 유의하지 않았다. 추론을 줄이는 것만으로는 해결되지 않는다
- 저자들은 AI가 놓쳤을 수 있는 것을 사용자가 꺼내도록 묻는 설계를 제안한다

### 7. Rationales as double-edged: presentation, correctness and certainty of LLM reasoning (factual verification study)

- 발행처: arXiv (논문)
- 주소: <https://arxiv.org/html/2603.07306v1>
- N=68. 추론을 즉시, 지연, 요청 시(보기/숨기기 버튼)로 보여주는 형식은 신뢰와 채택에 유의한 차이를 내지 않았다(채택률 0.89, 0.95, 0.88)
- 확신 문구가 붙으면 정보 신뢰 4.14 대 3.75, 채택률 0.96 대 0.84로 불확실 문구보다 높았다. 추론의 질과 무관하게 확신 표현이 설득했다
- 추론과 최종 답이 서로 어긋날 때 신뢰가 가장 크게 떨어졌다
- 요약을 기본으로 보이고 필요할 때 펼치는 점진적 공개와, 증거에 묶인 단계별 추론을 권한다

### 8. Evaluating the False Trust Engendered by LLM Explanations

- 발행처: arXiv (논문)
- 주소: <https://arxiv.org/abs/2605.10930>
- 추론 기록, 그 요약, 사후 설명, 찬반 양쪽 논거를 함께 주는 이중 설명을 피험자 간 비교했다
- 추론 기록과 사후 설명은 정답 여부와 무관하게 수용률만 높였다(설득적이지만 정보적이지 않음)
- 이중 설명만이 맞는 답과 틀린 답을 가려내는 능력을 의미 있게 높였다

### 9. Explaining Too Much? Reasoning traces, performance and metacognition

- 발행처: arXiv (논문)
- 주소: <https://arxiv.org/html/2605.25856v1>
- 사전 등록 실험 N=559. 답만, 전체 추론 기록, 추론 요약 세 조건을 비교했다
- 10문항 중 점수: 답만 6.18, 전체 기록 5.46, 요약 6.11. 전체 기록 조건만 유의하게 낮았다
- 자기 성적 과대평가는 전체 기록 2.44문항, 답만 1.74문항이었다
- 두 추론 조건 모두 신뢰와 쾌감 점수를 올렸지만 정확도는 올리지 못했다. 저자들은 추론 기록을 정답의 증거처럼 제시하지 말라고 권한다

### 10. Critical or Compliant? Chain-of-thought explanations and user trust

- 발행처: arXiv (논문)
- 주소: <https://arxiv.org/abs/2511.12001v2>
- 사용자는 결론이 맞으면 추론이 틀려도 계속 의존했다
- 확신하는 말투는 오류 탐지를 떨어뜨리면서 의존은 유지시켰다

### 11. Interacting with Thoughtful AI

- 발행처: arXiv (논문)
- 주소: <https://arxiv.org/html/2502.18676v2>
- AI의 중간 생각을 사용자가 보고 다루는 상호작용 방식을 제안한다
- 끊임없이 생각을 보여주면 정보 과부하와 잦은 방해가 생길 수 있어 제어 수단이 필요하다고 적는다
- AI 생각에 노출되는 것이 사용자의 추론을 약화할지 강화할지는 열린 문제로 남긴다

### 12. Claude's extended thinking

- 발행처: Anthropic (제품 문서)
- 주소: <https://www.anthropic.com/news/visible-extended-thinking>
- 생각 과정을 보여주면 답을 이해하고 확인하기 쉬워진다고 이유를 든다
- 보이는 생각이 모델 내부를 실제로 반영하는지 확실히 알지 못하며, 모델이 추론에 언급하지 않은 요인으로 결정하는 경우가 많다고 밝힌다
- 보이는 추론은 더 건조하고 틀리거나 덜 된 생각을 포함해 일부 사용자에게 답답할 수 있다고 적는다
- Claude 3.7 Sonnet의 보이는 생각 과정은 연구 미리보기로 내놓았다

### 13. Stream of thought

- 발행처: Shape of AI (글)
- 주소: <https://www.shapeof.ai/patterns/stream-of-thought>
- 추론 흔적은 접을 수 있는 작은 컨테이너에 담고 세부는 클릭 뒤로 숨기는 형태가 일반적이다
- 단계를 상태로 다루라고 한다: 대기, 실행 중, 승인 대기, 오류, 재시도, 완료
- 모든 사용자와 작업에 같은 수준의 세부를 보여주는 것, 실제 단계 상태를 반영하지 않는 진행 표시, 짧은 요약 대신 긴 로그를 보여주는 것을 함정으로 든다
- 제안된 단계와 완료된 결과가 섞이지 않게 계획, 실행, 근거를 분리하라고 한다

### 14. Action plan

- 발행처: Shape of AI (글)
- 주소: <https://shapeof.ai/patterns/action-plan>
- 비용이 큰 작업은 자원을 쓰기 전에 계획을 보여주고 의도를 확인하라고 한다
- 계획은 몇 초 안에 훑을 수 있게 짧게 쓰고, 고위험 작업에만 승인을 요구하라고 한다. 모든 작업에 확인을 받으면 마찰이 생긴다
- 실행이 계획에서 벗어나면 계획을 고치거나 설명해야 하며, 말없이 벗어나면 신뢰가 빠르게 무너진다고 경고한다

### 15. Chain of Thought (AI Elements)

- 발행처: Vercel AI SDK (제품 문서)
- 주소: <https://elements.ai-sdk.dev/components/chain-of-thought>
- 추론을 단계 목록으로 보여주는 접이식 컴포넌트다. defaultOpen 기본값은 false라 접힌 채 시작한다
- 각 단계에 라벨, 설명, 상태(complete, active, pending)를 둔다
- 검색 결과를 배지 형태로 단계 안에 붙일 수 있다

### 16. Reasoning (MUI X Chat)

- 발행처: MUI (제품 문서)
- 주소: <https://mui.com/x/react-chat/ai-and-agents/reasoning/>
- 추론이 스트리밍되는 동안에는 펼쳐 두고, 끝나면 클릭 가능한 'Reasoning' 요약으로 자동으로 접힌다
- 스트리밍 중 라벨은 'Thinking…', 완료 뒤 라벨은 'Reasoning'이다

### 17. Reasoning and tool calls (Stream Chat React)

- 발행처: Stream (제품 문서)
- 주소: <https://getstream.io/chat/docs/sdk/react/ai-components/reasoning-and-tool-calls/>
- 도구 호출 상태를 waiting(승인 대기), in_progress, success, failed, cancelled 다섯 가지로 나눈다
- 도구는 'Checking the weather' 같은 표시용 제목을 가질 수 있고 실행 중 갱신할 수 있다
- 실행 중에는 시작 시각부터 경과 시간을 세고, 끝나면 실제 소요 시간을 보여 준다

### 18. Practical Interface Patterns For AI Transparency (Part 2)

- 발행처: Smashing Magazine (글)
- 주소: <https://smashingmagazine.com/2026/05/practical-interface-patterns-ai-transparency/>
- 도는 아이콘만으로는 사용자가 바쁜지, 멈췄는지, 실패했는지 구분할 수 없다고 지적한다
- 상태 문구 공식: 행동 단어 + 구체적 대상 + 조건. '항공편 검색 중' 대신 '루프트한자와 유나이티드 가격을 600달러 이하로 확인 중'
- 고위험 다단계 작업에는 완료, 진행 중, 대기를 보여주는 동적 체크리스트를 쓰라고 한다. 느린 단계가 멈춤으로 읽히지 않게 한다
- 결과에 '어떻게 계산했는지 보기' 같은 감사 기록을 상시 두라고 권한다. 고위험 작업에는 감정적 표현 대신 정확하고 건조한 말투를 쓰라고 한다
- 정량 실험 결과는 없다고 명시돼 있다

### 19. Identifying Necessary Transparency Moments In Agentic AI (Part 1)

- 발행처: Smashing Magazine (글)
- 주소: <https://smashingmagazine.com/2026/04/identifying-necessary-transparency-moments-agentic-ai-part1/>
- 너무 적게 보여주면(블랙박스) 핵심 입력을 확인했는지 알 수 없어 결과를 불신한다
- 너무 많이 보여주면(데이터 덤프) 알림 무감각이 생겨 정작 문제가 생길 때 맥락을 놓친다
- 확률적 판단이 있고 위험이 의미 있는 지점만 드러내고, 결정적이고 위험 낮은 단계는 숨기라고 한다
- 사용자가 '멈췄나? 왜 저러지?'라고 묻는 순간을 찾아 그 지점에 설명을 넣고, 긴 침묵은 라벨 붙은 단계로 쪼개라고 한다

### 20. Interface ChainOfThoughtStep

- 발행처: IBM Carbon AI Chat (제품 문서)
- 주소: <https://web-chat.global.assistant.watson.cloud.ibm.com/carbon-tsdocs/interfaces/ChainOfThoughtStep.html>
- 단계마다 title, tool_name, description, request, response, status를 둔다
- status를 생략하면 성공으로 간주한다. 이 스키마는 베타이며 에이전트가 최종 답에 이르기까지의 도구 호출과 단계를 보여주는 용도다

## 찾지 못한 것

찾지 못한 것: (1) LLM 채팅에서 첫 토큰 지연이 몇 초를 넘으면 이탈이 늘어나는지에 대한 측정 근거. NN/g의 일반 응답 시간 한계(0.1초, 1초, 10초)만 확인했다. (2) 경과 시간을 실시간 초 카운터로 보여주는 것과 완료 뒤에만 보여주는 것을 비교한 실험. 가이드(Cloudscape)와 제품 관행(Stream)이 서로 다르다. (3) 한국어 사용자 대상 생각 표시 연구. (4) 진행 단계 개수의 적정값에 대한 실험 근거. (5) Apple HIG 진행 표시 페이지와 Material 3 진행 표시 가이드라인은 열었지만 본문이 로드되지 않아 출처에서 뺐다. Harrison 등의 진행 막대 연구 페이지도 수치가 없어 뺐다. (6) OpenAI의 'Thought for N seconds' 라벨에 대한 공식 문서는 찾지 못했다.
