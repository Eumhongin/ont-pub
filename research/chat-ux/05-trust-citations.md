# 05. 신뢰, 출처, 피드백

AI 채팅 UX 조사의 한 주제다. 조사한 에이전트가 직접 열어 읽었다고 보고한 출처 17건과, 거기서 뽑은 설계 규칙 13개를 적는다.

- 내용은 에이전트가 요약한 것이다. 사람이 원문과 다시 대조하지 않았다.
- 규칙의 근거 수준은 측정(실험이나 측정), 가이드라인(공식 권고), 관행(제품 관행이나 전문가 의견) 셋으로 나눈다.

## 설계 규칙

1. **(가이드라인)** 답변 아래 '검토 결과에서 답함' 근거 줄을 실제 근거로 바꾼다. 어느 페르소나의 어느 라운드 발언인지 이름을 적고(예: '근거: 2라운드 · 보안 담당 의견'), 클릭하면 검토 결과의 해당 문단으로 스크롤해 강조한다.
   - 이유: NN/g는 모호한 'Source' 라벨 대신 구체적 이름을 쓰고 근거 문서의 특정 부분으로 직접 연결하라고 권한다. 링크만 주면 사용자가 구절을 직접 찾아야 해 검증 비용이 커진다.
   - 근거: [nngroup.com](https://www.nngroup.com/articles/explainable-ai/), [nngroup.com](https://www.nngroup.com/articles/ai-chatbots-discourage-error-checking/)
2. **(가이드라인)** 인용 표시는 문단 끝 문장부호 뒤에 작은 번호 칩([1])으로 붙이고, 답변 끝에 몰아 두지 않는다. 칩에 마우스를 올리면 검토 결과 원문 구절 미리보기를, 클릭하면 해당 위치 이동을 준다.
   - 이유: OpenAI 인용 가이드는 블록 단위 인용을 문단 끝 문장부호 뒤에 두고 응답 끝에 몰지 말라고 한다. Shape of AI는 호버 미리보기와 클릭 이동의 이중 접근을 권한다.
   - 근거: [developers.openai.com](https://developers.openai.com/api/docs/guides/citation-formatting), [shapeof.ai](https://shapeof.ai/patterns/citations)
3. **(측정)** 검토 결과에 근거가 없는 답(일반 지식이나 추론)에는 근거 줄을 숨기지 말고 '검토 결과에 없는 내용입니다' 처럼 근거 없음을 명시한다. 근거가 없는데 근거 줄을 채워 넣지 않는다.
   - 이유: 출처를 쓸 수 없으면 직접 알리라는 권고가 있다. 또 인용은 무작위여도 신뢰를 높이고, 출처가 있다는 사실만으로 신뢰가 오를 수 있어 근거 없는 근거 줄은 과신을 부른다.
   - 근거: [shapeof.ai](https://shapeof.ai/patterns/citations), [arxiv.org](https://arxiv.org/abs/2501.01303), [learn.microsoft.com](https://learn.microsoft.com/en-us/ai/playbook/technology-guidance/overreliance-on-ai/overreliance-on-ai)
4. **(측정)** 근거가 약하거나 페르소나 의견이 갈린 질문에는 답변 첫 문장에 1인칭 불확실성 표현을 넣는다(예: '저는 이 부분을 확신하지 못합니다. 검토에서 의견이 둘로 갈렸습니다'). '불확실합니다' 같은 주어 없는 표현을 쓰지 않는다.
   - 이유: 404명 실험에서 1인칭 표현만 과의존을 줄이고 정답률을 높였다. 비인칭 표현은 효과가 약하고 유의하지 않았다.
   - 근거: [arxiv.org](https://arxiv.org/abs/2405.00623), [nngroup.com](https://www.nngroup.com/articles/ai-hallucinations/)
5. **(측정)** 3라운드 토론에서 페르소나끼리 결론이 엇갈린 지점은 답변에서 숨기지 말고 드러낸다(예: '보안 담당은 A, 운영 담당은 B로 봤습니다'). 단계별 추론 설명을 길게 붙여 확신을 연출하지 않는다.
   - 이유: 308명 실험에서 설명은 맞는 답과 틀린 답 모두에 대한 의존을 높였고, 출처와 설명 속 불일치는 틀린 답에 대한 의존을 낮췄다. Bansal 연구에서도 설명은 정오와 관계없이 수용률만 높였다.
   - 근거: [arxiv.org](https://arxiv.org/abs/2502.08554), [arxiv.org](https://arxiv.org/abs/2006.14779), [nngroup.com](https://www.nngroup.com/articles/explainable-ai/)
6. **(가이드라인)** 'AI는 틀릴 수 있습니다' 같은 일반 문구를 화면 하단 작은 글씨로 매번 두지 않는다. 입력창 바로 위 단축키 안내 줄에 행동 문구 하나('중요한 결정 전에 근거를 열어 확인하세요')를 두고, 근거 없음이나 의견 분열처럼 틀릴 가능성이 높은 답에만 답변 안 경고를 띄운다.
   - 이유: NN/g는 하단 면책 문구는 무시되고 반복 경고는 배경 잡음이 된다고 한다. 입력창 근처에 두고 사용자가 할 행동을 함께 쓰며, 부정확할 가능성이 높은 순간에 경고하라고 권한다.
   - 근거: [nngroup.com](https://www.nngroup.com/articles/explainable-ai/), [nngroup.com](https://www.nngroup.com/articles/ai-hallucinations/), [developer.apple.com](https://developer.apple.com/design/human-interface-guidelines/generative-ai.md)
7. **(가이드라인)** 신뢰도를 퍼센트 숫자로 보여 주지 않는다. 표시한다면 '근거 있음 / 일부 근거 / 근거 없음' 세 범주로 하고, 범주마다 사용자가 할 행동(예: '근거 없음: 원문 검토 결과를 직접 확인하세요')을 함께 적는다.
   - 이유: PAIR는 범주형 표시에 범주별 행동을 명시하고, 효과가 없으면 표시하지 말라고 한다. NN/g는 LLM이 만든 확신도는 통계가 아니며 범주형이 과도한 정밀도 착시를 줄인다고 한다.
   - 근거: [pair.withgoogle.com](https://pair.withgoogle.com/chapter/explainability-trust/), [nngroup.com](https://www.nngroup.com/articles/ai-hallucinations/)
8. **(가이드라인)** '생각하는 중' 단계 이름에 의인화 표현을 줄이고 실제로 하는 일을 쓴다(예: '생각하는 중' 대신 '검토 결과에서 관련 문단 찾는 중', '답변 작성 중').
   - 이유: NN/g는 사람처럼 생각한다는 표현이 능력 과대평가를 부른다고 한다. Apple HIG는 'Processing…' 대신 실제 작업을 구체적으로 알리라고 한다.
   - 근거: [nngroup.com](https://www.nngroup.com/articles/explainable-ai/), [developer.apple.com](https://developer.apple.com/design/human-interface-guidelines/generative-ai.md)
9. **(관행)** 모든 답변 아래에 복사, 좋아요, 싫어요 아이콘을 표준 모양으로 두고 호버 툴팁에 한국어 라벨('복사', '도움됨', '도움 안 됨')을 붙인다. 답변을 받는 중에는 이 행을 숨기거나 비활성화하고, 완료 후 표시한다.
   - 이유: NN/g는 라벨 없는 비표준 아이콘이 발견을 막는다고 하고, 답변 하단처럼 예측 가능한 위치를 권한다. Apple은 흐름을 방해하지 않는 명확한 위치에 빠른 좋아요/싫어요를 두라고 한다.
   - 근거: [nngroup.com](https://www.nngroup.com/articles/prompt-controls-genai/), [developer.apple.com](https://developer.apple.com/design/human-interface-guidelines/generative-ai.md), [assistant-ui.com](https://www.assistant-ui.com/elements/message-actions)
10. **(관행)** 복사 버튼을 누르면 클립보드 쓰기가 성공한 뒤에만 아이콘을 체크로 바꾸고 '복사했습니다'를 약 3초 보여 준다. 복사 내용은 인용 칩 마커를 뺀 본문 텍스트로 하고, 모바일 길게 누르기의 기본 텍스트 선택은 막지 않는다.
   - 이유: assistant-ui는 성공 후에만 체크 표시를 3초 유지한다. NN/g는 표준 제스처를 가로채면 혼란을 준다고 한다. OpenAI는 원시 인용 마커를 제거하고 보여 주는 흐름을 설명한다.
   - 근거: [assistant-ui.com](https://www.assistant-ui.com/elements/message-actions), [nngroup.com](https://www.nngroup.com/articles/prompt-controls-genai/), [developers.openai.com](https://developers.openai.com/api/docs/guides/citation-formatting)
11. **(가이드라인)** 싫어요를 누르면 서로 겹치지 않는 사유 칩 3~4개(예: '근거와 다름', '질문과 상관없음', '너무 김', '기타')와 선택 입력칸을 펼친다. 제출 후 감사 인사만 하지 말고 반영 범위를 알린다(예: '이 피드백은 검토 품질 점검에 쓰입니다'). 즉시 반영되지 않으면 즉시 바뀐다고 암시하지 않는다.
   - 이유: PAIR는 선택지를 상호 배타적이고 포괄적으로 만들고, 피드백이 언제 어떤 범위에서 반영되는지 알리라고 한다. 526명 설문에서 피드백 반영 경로가 보이지 않는다는 점이 지적됐다.
   - 근거: [pair.withgoogle.com](https://pair.withgoogle.com/chapter/feedback-controls/), [arxiv.org](https://arxiv.org/html/2408.15066v1), [microsoft.com](https://www.microsoft.com/en-us/haxtoolkit/library/)
12. **(가이드라인)** 싫어요가 같은 대화에서 두 번 이상 나오거나 같은 질문이 반복되면, 지금의 '검토를 다시 돌릴지' 선택지 버튼을 그 신호에 연결해 띄운다. 피드백을 눌렀으면 다시 누를 때 해제할 수 있게 한다.
   - 이유: PAIR는 사용자가 AI 결과를 반복해서 거부하면 피드백을 요청하고 작업을 계속할 경로를 주라고 한다. HAX G9는 틀렸을 때 수정과 복구를 쉽게 하라고 한다.
   - 근거: [pair.withgoogle.com](https://pair.withgoogle.com/chapter/errors-failing/), [microsoft.com](https://www.microsoft.com/en-us/haxtoolkit/library/), [assistant-ui.com](https://www.assistant-ui.com/elements/message-actions)
13. **(가이드라인)** 첫 메시지(검토 결과) 위에 이 결과가 페르소나 토론으로 생성됐다는 짧은 라벨과 펼침 설명을 둔다. 펼침 안에는 '개요 · 참여 페르소나와 라운드 · 원문 자료 · 다시 돌리기' 순서로 넣는다.
   - 이유: HAX G1·G2와 Apple HIG는 AI가 어디서 무엇을 하는지, 얼마나 잘하는지 알리라고 한다. Carbon은 AI 라벨 팝오버를 개요, 근거, 자료, 추가 동작 네 섹션으로 구성하라고 한다.
   - 근거: [carbondesignsystem.com](https://carbondesignsystem.com/components/ai-label/usage/), [microsoft.com](https://www.microsoft.com/en-us/haxtoolkit/library/), [developer.apple.com](https://developer.apple.com/design/human-interface-guidelines/generative-ai.md)

## 출처

### 1. Overreliance on AI: Risk Identification and Mitigation Framework

- 발행처: Microsoft Learn (가이드라인)
- 주소: <https://learn.microsoft.com/en-us/ai/playbook/technology-guidance/overreliance-on-ai/overreliance-on-ai>
- 과의존은 사용자가 틀리거나 불완전한 AI 출력을 받아들이는 것이며, 주로 설계가 오류 발견을 어렵게 만들어 생긴다고 정의한다.
- 적절한 의존을 위한 UX 목표 셋: 현실적인 멘탈 모델 만들기, 언제 검증할지 신호 주기, 검증 부담 줄이기.
- 검증 신호 예시로 불확실성 표현(낮은 확률 토큰 강조, 말로 표현)과 인지 강제 장치(마찰, 생각할 시간, 확인 대화상자, AI 비평, AI 질문)를 든다.
- 완화책은 역효과가 날 수 있다고 경고한다. 설명은 틀려도 신뢰를 높일 수 있고, 출처가 있다는 사실만으로 신뢰가 오를 수 있다. 사용자 조사 근거가 필수라고 한다.

### 2. "I'm Not Sure, But...": Examining the Impact of Large Language Models' Uncertainty Expression on User Reliance and Trust

- 발행처: FAccT 2024 (Kim, Liao, Vorvoreanu, Ballard, Vaughan) (논문)
- 주소: <https://arxiv.org/abs/2405.00623>
- 사전 등록 실험, 참여자 404명, 의료 질문 과제.
- 1인칭 불확실성 표현('I'm not sure, but...')은 시스템 신뢰와 동의 경향을 낮추고 정답률을 높였다. 틀린 답에 대한 과의존이 줄었지만 완전히 없어지지는 않았다.
- 비인칭 표현('It's not clear, but...')은 같은 방향이지만 효과가 약했고 통계적으로 유의하지 않았다. 정확한 표현이 결과를 좌우하므로 배포 전 사용자 테스트를 권한다.

### 3. Fostering Appropriate Reliance on Large Language Models: The Role of Explanations, Sources, and Inconsistencies

- 발행처: CHI 2025 (Kim, Vaughan, Liao, Lombrozo, Russakovsky) (논문)
- 주소: <https://arxiv.org/abs/2502.08554>
- 사전 등록 통제 실험, 참여자 308명.
- 설명은 맞는 답과 틀린 답 모두에 대한 의존을 높였다.
- 출처 제공은 틀린 답에 대한 의존을 낮췄다.
- 설명 안에 불일치가 드러나면 틀린 답에 대한 의존이 줄었다.

### 4. Citations and Trust in LLM Generated Responses

- 발행처: AAAI 2025 (Ding et al.) (논문)
- 주소: <https://arxiv.org/abs/2501.01303>
- 답변에 인용을 0개, 1개, 5개 붙이고, 관련 있는 인용과 무작위 인용을 섞어 실험했다.
- 인용이 있으면 자기보고 신뢰가 유의하게 올랐고, 무작위 인용에서도 같았다.
- 참가자가 인용을 실제로 확인하면 신뢰가 유의하게 떨어졌다.

### 5. Evaluating Verifiability in Generative Search Engines

- 발행처: Findings of EMNLP 2023 (Liu, Zhang, Liang) (논문)
- 주소: <https://arxiv.org/abs/2304.09848>
- Bing Chat, NeevaAI, perplexity.ai, YouChat 4개를 사람이 평가했다.
- 생성 문장 중 인용으로 완전히 뒷받침되는 비율은 평균 51.5%였다.
- 인용 중 해당 문장을 실제로 뒷받침하는 비율은 74.5%였다. 저자는 이를 우려될 만큼 낮다고 평가한다.

### 6. Relying on the Unreliable: The Impact of Language Models' Reluctance to Express Uncertainty

- 발행처: ACL 2024 (Zhou, Hwang, Ren, Sap) (논문)
- 주소: <https://arxiv.org/abs/2401.06730>
- 확신을 표현한 응답의 오류율이 평균 47%였다.
- 사용자는 불확실성 표시 여부와 관계없이 모델 응답에 크게 의존했다.
- 선호도 주석 데이터에서 사람들은 불확실성이 담긴 텍스트를 낮게 평가하는 편향을 보였다.

### 7. Does the Whole Exceed its Parts? The Effect of AI Explanations on Complementary Team Performance

- 발행처: CHI 2021 (Bansal et al.) (논문)
- 주소: <https://arxiv.org/abs/2006.14779>
- AI 보조로 팀 성능 향상은 있었지만 설명이 그 향상을 키우지는 않았다.
- 설명은 AI 추천이 맞든 틀리든 사람이 그 추천을 받아들일 확률을 높였다.

### 8. Information Foraging with Generative AI: A Study of 3 Chatbots

- 발행처: Nielsen Norman Group (사용성 연구)
- 주소: <https://www.nngroup.com/articles/generative-ai-diary/>
- 참가자 18명, 2주 일기 연구, 대화 425건.
- 대화의 22.43%만 봇 답변을 검증하는 후속 행동으로 이어졌다. 검증은 고위험 과업, 신규 사용자, 실패가 의심될 때 주로 일어났다.
- 출처 확인은 링크를 열고 본문을 훑고 돌아와야 해서 번거로웠고, 답변을 잃을까 걱정한 참가자도 있었다.
- 도구가 출처를 빠르고 쉽게 재확인하도록 돕고, 근거가 약한 정보에는 경고를 표시해야 한다고 권한다.

### 9. AI Chatbots Discourage Error Checking

- 발행처: Nielsen Norman Group (글)
- 주소: <https://www.nngroup.com/articles/ai-chatbots-discourage-error-checking/>
- AI 출력 검증을 6단계(전체 검토, 검증 대상 식별, 주장 검증, 논리 검증, 수정 전달, 재검증)로 나누고 어렵고 시간이 든다고 설명한다.
- 인용 구절로 바로 가는 딥링크나 출처 안 해당 구절 미리보기를 제공하면 검증 비용이 크게 준다고 권한다. 지금 챗봇 대부분은 링크만 줘서 사용자가 구절을 직접 찾아야 한다고 지적한다.

### 10. AI Hallucinations: What Designers Need to Know

- 발행처: Nielsen Norman Group (글)
- 주소: <https://www.nngroup.com/articles/ai-hallucinations/>
- 저확신 답변 앞에 'I'm not completely sure, but…' 같은 1인칭 문장을 붙이라고 권한다.
- 출처를 답변 상단에 두면 링크가 있다는 이유만으로 검증을 소홀히 할 수 있다고 주의한다.
- 수치가 정확하지 않다면 High/Medium/Low 같은 범주형 표시가 과도한 정밀도의 착시를 줄인다고 한다. LLM이 스스로 낸 확신도 문장은 통계적 추정치가 아니라고 한다.
- 채팅 하단의 작은 일반 면책 문구는 무시되고 법적 책임 회피에 그친다. 반복 경고는 배경 잡음이 되므로 부정확할 가능성이 높은 순간에 경고하라고 권한다.

### 11. Generative AI

- 발행처: Apple Human Interface Guidelines (가이드라인)
- 주소: <https://developer.apple.com/design/human-interface-guidelines/generative-ai.md>
- 생성 모델은 날짜나 인물 정보 같은 세부를 틀릴 수 있으므로 AI 생성 콘텐츠에 오류가 있을 수 있다고 분명히 알리라고 한다.
- Edit, Undo, Retry, Adjust 같은 조작을 생성 결과 가까이 두고, 사용자가 조정하면 그 행동이 효과가 있었다는 신호를 주라고 한다.
- 피드백은 항상 자발적이어야 하고, 흐름을 방해하지 않는 명확한 위치에 둔다. 좋아요/싫어요처럼 빠른 방식과 복잡한 문제용 상세 피드백을 함께 고려하라고 한다.
- 생성 중에는 'Processing…' 대신 실제로 하는 일을 구체적으로 알리라고 한다(2026-06-08 추가).

### 12. Citation formatting

- 발행처: OpenAI (제품 문서)
- 주소: <https://developers.openai.com/api/docs/guides/citation-formatting>
- 인용 단위는 문서, 블록, 줄 범위 셋이고 블록 단위를 기본으로 권한다. 줄 범위는 가장 정밀하지만 모델이 만들기 더 어렵다.
- 같은 출처는 실행마다 같은 ID를 유지하고, 모델은 소스 ID만 내보내며 하이라이트 위치(로케이터) 표시는 앱이 맡으라고 한다.
- 인용은 문단 끝 문장부호 뒤에 두고, 응답 끝에 몰아 두거나 인용만 있는 줄을 만들지 말라고 한다. 굵게나 코드 펜스 안에는 넣지 않는다.

### 13. Citations

- 발행처: Shape of AI (글)
- 주소: <https://shapeof.ai/patterns/citations>
- 인용 변형을 인라인 하이라이트(Adobe Acrobat), 직접 인용(Granola), 다중 출처 참조(Perplexity), 경량 링크(Copy.ai)로 나눈다.
- 호버로 짧은 미리보기, 클릭으로 원문 이동을 함께 주는 이중 접근을 권한다.
- 출처를 쓸 수 없으면 숨기지 말고 직접 알리라고 한다. 빈 상태 메시지는 신뢰를 유지하고 채워 넣은 내용은 신뢰를 떨어뜨린다고 한다.
- 문장 단위 주장에는 인라인 단서를, 긴 탐색에는 패널이나 서랍을 쓰고 위치를 일관되게 유지하라고 한다.

### 14. AI label

- 발행처: IBM Carbon Design System (가이드라인)
- 주소: <https://carbondesignsystem.com/components/ai-label/usage/>
- AI 라벨은 AI 관여를 표시하고 설명 팝오버로 들어가는 진입점이다. 텍스트 옆 작은 인스턴스용 Inline 변형이 있다.
- 설명 팝오버 권장 템플릿은 Overview, Supporting details, Artifacts and resources, Additional actions 네 섹션이다.
- AI 라벨을 장식이나 '재생성' 같은 AI 작업 트리거로 쓰지 말라고 한다.
- 사용자가 AI 제안을 수정하고 원래 제안으로 되돌리는 Revert를 제공하라고 한다.

### 15. Introducing Citations on the Anthropic API

- 발행처: Anthropic (제품 문서)
- 주소: <https://claude.com/resources/articles/introducing-citations-api>
- 내부 평가에서 내장 인용이 대부분의 자체 구현보다 나았고 recall 정확도를 최대 15% 높였다.
- Endex 사례에서 출처 환각과 형식 문제가 10%에서 0%로 줄고, 응답당 참조 수가 20% 늘었다.
- 각 주장을 원문 구절까지 추적할 수 있게 해 사용자가 출처를 확인할 수 있다고 설명한다.

### 16. Constraining Participation: Affordances of Feedback Features in Interfaces to Large Language Models

- 발행처: arXiv (논문)
- 주소: <https://arxiv.org/html/2408.15066v1>
- ChatGPT 피드백 제출 경험자 526명 설문(2023년 5월).
- 가장 많이 쓴 방식은 좋아요/싫어요 76.0%, 재생성 후 평가 62.9%였고 주관식은 29.0%였다.
- 응답자 상당수가 피드백 기능의 존재를 몰랐고, 제출 후 수정도 할 수 없었다.
- 피드백이 실제로 어떻게 반영되는지 알 수 없다는 점을 지적하고 양방향 소통 구조를 권한다.

### 17. MessageActions

- 발행처: assistant-ui (제품 문서)
- 주소: <https://www.assistant-ui.com/elements/message-actions>
- 답변 아래 행에 복사, 좋아요/싫어요, 재생성, 더보기(⋯)를 둔다. 더보기에 Markdown 내보내기를 넣을 수 있다.
- 복사가 성공하면 아이콘이 체크로 바뀌고 라벨이 'Copied response'로 바뀌어 기본 3초 유지된다. 클립보드 쓰기가 성공한 뒤에만 표시된다.
- 복사할 텍스트가 없으면 복사 버튼을, 생성 중이면 재생성 버튼을 비활성화한다.
- 런타임 기본 구성에서는 제출한 반응을 되돌리는 방법이 없고, standalone에서는 다시 눌러 해제할 수 있다.

## 찾지 못한 것

다음은 찾으려 했으나 직접 연 페이지에서 근거를 확인하지 못했습니다. (1) 인용 UI 형태(번호 칩 vs 카드 vs 호버)를 직접 비교해 신뢰나 검증 행동을 잰 실험: 형태별 관행 정리(Shape of AI)와 인용 유무 실험(Ding 2025)만 찾았습니다. (2) 'AI는 실수할 수 있습니다' 문구의 표현별 효과를 잰 Google·Ad Council 연구(1,503명 설문): 검색 요약에만 나왔고 원문 PDF는 접근이 막혀(AAAI 서버 차단) sources에서 뺐습니다. (3) 한국어 업무 환경에서 불확실성 표현이나 피드백 UI를 시험한 연구는 찾지 못했습니다. (4) 좋아요/싫어요 버튼의 실제 클릭률을 공개한 제품 데이터는 찾지 못했습니다. (5) 2026년 6월 발표된 조직 AI 상담 환각 경고 리뷰(arXiv 2606.23491)는 PDF가 바이너리로만 받아져 내용을 읽지 못해 넣지 않았습니다. (6) 복사 시 인용 마커를 어떻게 처리할지에 대한 공식 권고는 찾지 못했고, 해당 규칙은 제품 관행을 바탕으로 한 제안입니다.
