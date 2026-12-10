# 03. 선택지와 되묻기

AI 채팅 UX 조사의 한 주제다. 조사한 에이전트가 직접 열어 읽었다고 보고한 출처 28건과, 거기서 뽑은 설계 규칙 14개를 적는다.

- 내용은 에이전트가 요약한 것이다. 사람이 원문과 다시 대조하지 않았다.
- 규칙의 근거 수준은 측정(실험이나 측정), 가이드라인(공식 권고), 관행(제품 관행이나 전문가 의견) 셋으로 나눈다.

## 설계 규칙

1. **(측정)** 선택지는 3개를 기본으로 두고 2~4개 범위를 지킨다. 2개짜리 선택지는 예·아니오 확인에만 쓴다
   - 이유: Claude AskUserQuestion은 선택지 2~4개로 제한한다. MIMICS-Duo에서 '좋음' 비율이 2개 0.65, 3개 0.75, 4개 0.84였고 MIMICS에서도 2개가 가장 낮았다. Bing 로그에서 3~5개 사이 차이는 작았다
   - 근거: [ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/2402.01934), [ar5iv.arxiv.org](https://ar5iv.arxiv.org/html/2006.00166), [code.claude.com](https://code.claude.com/docs/en/agent-sdk/user-input), [help.gladly.com](https://help.gladly.com/docs/quick-reply-buttons)
2. **(가이드라인)** 검토 재실행 선택지 3개 중 마지막을 '직접 말하기'로 둔다. 누르면 입력창에 포커스가 가고, 입력창에 쓴 글은 그대로 그 질문의 답으로 처리한다
   - 이유: Anthropic은 선택지 뒤에 자유 입력 'Other'를 두고 사용자 글을 답 값으로 쓰라고 한다. NN/g 8명 연구는 버튼과 자유 입력이 둘 다 있어야 한다고 결론냈다. Gladly는 'Something else' 버튼을 권한다
   - 근거: [code.claude.com](https://code.claude.com/docs/en/agent-sdk/user-input), [nngroup.com](https://www.nngroup.com/articles/chatbots/), [help.gladly.com](https://help.gladly.com/docs/quick-reply-buttons)
3. **(가이드라인)** 선택지 버튼은 굵은 라벨(한글 12자 안팎)과 회색 한 줄 설명으로 나눈다. 예: '검토 다시 돌리기' / '페르소나 3명이 처음부터 다시 토론합니다(약 1분)'
   - 이유: Claude 질문 형식은 label과 description을 나누고 header를 12자로 제한한다. Messenger는 제목 20자 제한이며 긴 답장은 잘린다고 적었다. 한글 글자 수 기준은 찾지 못해 12자는 추정이다
   - 근거: [code.claude.com](https://code.claude.com/docs/en/agent-sdk/user-input), [developers.facebook.com](https://developers.facebook.com/docs/messenger-platform/send-messages/quick-replies)
4. **(가이드라인)** 선택하면 버튼 묶음을 접고, 고른 라벨을 사용자 메시지 띠로 남긴다. 사용자가 버튼을 누르지 않고 입력창으로 보내도 버튼은 접고 '선택하지 않음'으로 흐리게 표시한다
   - 이유: Messenger와 Bot Framework 모두 선택 뒤 버튼을 없애고 선택 값을 사용자 입력처럼 표시한다. Bot Framework는 이것이 오래된 버튼을 누르는 일을 막는다고 설명한다
   - 근거: [developers.facebook.com](https://developers.facebook.com/docs/messenger-platform/send-messages/quick-replies), [learn.microsoft.com](https://learn.microsoft.com/en-us/azure/bot-service/bot-builder-howto-add-suggested-actions)
5. **(가이드라인)** 숫자키(1·2·3) 선택은 선택지 묶음에 포커스가 있을 때만 동작시킨다. 입력창에 포커스가 있으면 숫자는 글자로 입력되게 둔다. 입력창에서 선택지로 가는 키(예: 입력창이 비었을 때 ↑ 또는 Tab)를 단축키 안내 줄에 적는다
   - 이유: WCAG 2.1.4는 한 글자 단축키를 포커스 중일 때만 동작하게 하거나 끌 수 있게 하라고 요구한다(Level A). 입력창을 막지 않는 지금 시안에서 전역 숫자 단축키는 '3명' 같은 입력을 가로챈다. APG 툴바는 입력 영역에서 툴바로 건너뛰는 단축키를 문서화하라고 권한다
   - 근거: [w3.org](https://www.w3.org/WAI/WCAG21/Understanding/character-key-shortcuts.html), [w3.org](https://www.w3.org/WAI/ARIA/apg/patterns/toolbar/)
6. **(가이드라인)** 선택지 묶음은 탭 정지 하나로 만들고(로빙 tabindex) 좌우·위아래 화살표로 이동, Enter·Space로 선택, Home·End로 처음·끝 이동을 넣는다. 화살표 이동만으로는 선택되지 않게 한다
   - 이유: APG는 복합 위젯이 탭 순서에 요소 하나만 두라고 한다. 툴바 안 라디오는 화살표가 이동만 하고 Space·Enter로 고른다
   - 근거: [w3.org](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/), [w3.org](https://www.w3.org/WAI/ARIA/apg/patterns/toolbar/), [w3.org](https://www.w3.org/WAI/ARIA/apg/patterns/radio/)
7. **(측정)** 비용이 큰 '검토 다시 돌리기'를 1번 자리와 기본 포커스에 두지 않는다. 1번에는 되돌리기 쉬운 '지금 결과로 계속'을 둔다
   - 이유: Bing 로그에서 같은 선택지가 위 칸에 있을 때 더 많이 눌린 비율이 대개 50%를 넘었다(예: 56.34%). NN/g도 첫 칸 제안이 더 많이 눌린다고 적었다. 위치 편향이 비싼 행동 쪽으로 쏠리지 않게 하려는 판단이다
   - 근거: [ar5iv.arxiv.org](https://ar5iv.arxiv.org/html/2006.00166), [nngroup.com](https://www.nngroup.com/articles/designing-use-case-prompt-suggestions/)
8. **(측정)** 되묻기는 의도가 실제로 갈릴 때만 하고, 한 번에 질문 하나만 묻는다. 답변 뒤 고정 버튼은 두지 않고, 재검토 제안은 반복 질문·불만 조건이 맞을 때만 띄운다
   - 이유: HAX 10은 불확실할 때만 되물으라고 한다. Zou 89명 연구에서 품질 낮은 되묻기는 사용자를 방해했고, 좋은 것만 보일 때 이득이 컸다. intent-sim은 10%만 되물을 때 무작위 대비 이득이 두 배였다. Intercom Fin은 답변 뒤 빠른 답장을 없애고 답을 못 찾았을 때만 버튼 하나를 붙인다
   - 근거: [microsoft.com](https://www.microsoft.com/en-us/haxtoolkit/guideline/scope-services-when-in-doubt/), [dare.uva.nl](https://www.dare.uva.nl/id/2cbf36e0-24e3-4be3-bc5c-01e332c33c9c), [arxiv.org](https://arxiv.org/abs/2311.09469), [intercom.com](https://www.intercom.com/help/en/articles/11433030-conversational-fin-experience)
9. **(가이드라인)** 사용자가 무시하거나 '계속'을 고른 재검토 제안은 같은 대화에서 곧바로 다시 띄우지 않는다. 다시 띄울 때는 새 근거(예: 같은 질문 3번째)를 문구에 적는다
   - 이유: NN/g는 무시된 후속 제안을 반복하면 봇이 강요하고 부주의하게 느껴진다고 했다. PAIR는 참여 요청을 최소화하고, 반복 요청은 효과가 줄어든다고 적었다. 다시 띄우는 간격 수치는 찾지 못했다
   - 근거: [nngroup.com](https://www.nngroup.com/articles/ai-chatbots-design-guidelines/), [pair.withgoogle.com](https://pair.withgoogle.com/chapter/feedback-controls/)
10. **(측정)** 재검토 질문 문구는 무엇이 막혔는지 구체적으로 쓴다. 예: '비용 항목 답이 두 번 엇갈렸습니다. 이 부분만 다시 검토할까요?' 처럼 범위를 짚고, '다시 할까요?' 같은 일반 문구를 쓰지 않는다
   - 이유: Bing 로그에서 구체적 문형과 일반 문형의 참여 차이가 약 500%까지 났다. MIMICS 분석에서 특정 측면을 묻는 질문이 넓은 질문보다 유용했다. PAIR는 반복 거절 시 피드백을 요청하라고 한다
   - 근거: [ar5iv.arxiv.org](https://ar5iv.arxiv.org/html/2006.00166), [ar5iv.labs.arxiv.org](https://ar5iv.labs.arxiv.org/html/2402.01934), [pair.withgoogle.com](https://pair.withgoogle.com/chapter/errors-failing/)
11. **(측정)** 되묻기에 답한 뒤의 답변에는 근거 줄에 '선택: 비용 항목만' 처럼 사용자가 고른 범위를 함께 적어, 범위 안 내용도 다시 확인하게 한다
   - 이유: 180명 실험에서 되묻기는 만족도를 높였지만 검토 시간을 줄이고 오류를 그대로 받아들이게 했다. 특히 되묻기가 다룬 부분의 오류를 더 받아들였다
   - 근거: [arxiv.org](https://arxiv.org/abs/2611.01087)
12. **(관행)** 답변이 끝난 뒤에만 후속 질문 칩을 답변 아래·입력창 위에 1줄로 보인다. 누르면 바로 보내지 말고 입력창에 넣어 고칠 수 있게 한다
   - 이유: NN/g는 후속 질문을 직전 답변 아래, 입력창 근처에 두라고 하고, 칩이 바로 보내거나 입력창에 넣는 방식 둘 다 가능하다고 적었다. 업무 질문은 다듬어 보내는 경우가 많다고 보고 편집 방식을 골랐다. 이 선택은 추정이다
   - 근거: [nngroup.com](https://www.nngroup.com/articles/prompt-suggestions/), [nngroup.com](https://www.nngroup.com/articles/designing-use-case-prompt-suggestions/), [nngroup.com](https://www.nngroup.com/articles/ai-chatbots-design-guidelines/)
13. **(관행)** 후속 질문 칩 3개는 서로 다른 방향(근거 보기, 반대 의견, 다음 할 일)으로 만들고, 사용자가 이미 물은 것은 빼고, 아이콘만 있는 칩을 만들지 않는다
   - 이유: Smart Reply는 의미가 다른 제안을 핵심 과제로 꼽았다. NN/g는 이미 지나간 것을 다시 꺼내지 말고, 아이콘에는 라벨을 붙이라고 한다. Tix 연구에서 사용자는 생각을 끌어내는 질문을 더 높게 쳤다
   - 근거: [arxiv.org](https://arxiv.org/abs/1606.04870), [nngroup.com](https://www.nngroup.com/articles/ai-chatbots-design-guidelines/), [nngroup.com](https://www.nngroup.com/articles/prompt-controls-genai/), [arxiv.org](https://arxiv.org/abs/2407.12017)
14. **(관행)** 검토 재실행처럼 몇 분 걸리는 작업은 버튼을 누른 뒤 바로 돌리지 말고, 무엇을 다시 할지 한 줄 계획을 보이고 '시작'과 '고치기'를 둔다
   - 이유: OpenAI deep research는 긴 작업 전에 되묻고, 계획을 보여 주고 고치게 한다. HAX 10A는 행동 전에 되물으라고 한다
   - 근거: [help.openai.com](https://help.openai.com/en/articles/10500283-deep-research), [microsoft.com](https://www.microsoft.com/en-us/haxtoolkit/guideline/scope-services-when-in-doubt/)

## 출처

### 1. Analyzing and Learning from User Interactions for Search Clarification

- 발행처: Microsoft Research (Zamani 외), SIGIR 2020 (논문)
- 주소: <https://ar5iv.arxiv.org/html/2006.00166>
- Bing 검색의 되묻기 창은 선택지를 최대 5개까지 보여 주며, 노출 7,460만 건에서 평균 개수는 2.99개였다
- 선택지 개수별 상대 참여율은 2개 0.95, 3개 1.05, 4개 1.03, 5개 1.03이었다. 저자는 개수가 참여를 강하게 가르는 요인은 아니라고 썼다
- 위치 편향이 있다. 같은 선택지가 위 칸에 있을 때 클릭이 더 많은 비율이 56.34%(2개 중 1·2번 칸) 등 대체로 50%를 넘었다
- 구체적인 질문 문형이 일반 문형보다 참여가 높았고, 문형 간 차이는 약 500%까지 벌어졌다
- 되묻기가 있는 세션의 불만족률은 전체보다 16.6% 낮았다. 여러 선택지를 클릭한 상호작용은 7.30%였다

### 2. Clarifying the Path to User Satisfaction: An Investigation into Clarification Usefulness

- 발행처: Rahmani 외, EACL Findings 2024 (논문)
- 주소: <https://ar5iv.labs.arxiv.org/html/2402.01934>
- MIMICS-Duo에서 선택지 개수별 '좋음' 비율은 2개 0.65, 3개 0.75, 4개 0.84, 5개 0.85였다. '나쁨'은 0.049에서 0.023으로 줄었다
- MIMICS에서는 2개가 0.05로 가장 낮았고 3~5개는 0.12~0.16이었다. 2개보다 3~5개가 나았다
- '[질의]에 대해 무엇을 알고 싶으세요?' 같은 세부를 묻는 문형이 단순 되풀이 요청 문형보다 점수가 높았다(합산 1.69)
- 여러 측면을 한꺼번에 다루는 넓은 질문은 덜 유용했고, 특정 측면에 집중한 질문이 더 유용했다

### 3. Is That Clear? The Impacts of Clarifying Questions on Human-LLM Interaction

- 발행처: Zheng 외, arXiv 2026 (논문)
- 주소: <https://arxiv.org/abs/2611.01087>
- 180명, 6개 일상 의사결정 시나리오에서 되묻기가 있는 조건과 없는 조건을 비교했다
- 되묻기는 체감 이해도와 만족도를 높였다
- 되묻기를 받은 참가자는 답변 검토 시간이 줄었고, 오류가 있는 답변도 그대로 받아들이는 경우가 늘었다
- 특히 되묻기가 다룬 하위 결정 안의 오류를 다른 곳의 오류보다 더 자주 받아들였다

### 4. Asking Clarifying Questions: To benefit or to disturb users in Web search?

- 발행처: Zou 외, Information Processing and Management 2023 (논문)
- 주소: <https://www.dare.uva.nl/id/2cbf36e0-24e3-4be3-bc5c-01e332c33c9c>
- 웹 검색 사용자 89명이 과제를 수행한 사용자 연구다
- 품질 낮은 되묻기가 앞에 나오면 사용자가 결과 페이지와 덜 상호작용했다
- 저자 결론은 '모든 되묻기를 항상 보여 주는 것은 위험하며 품질 낮은 되묻기는 사용자를 방해한다'이다
- 품질 높은 되묻기만 보이고 나머지를 숨기면 더 적은 노력으로 더 큰 이득을 얻었다

### 5. Asking Clarifying Questions in Open-Domain Information-Seeking Conversations

- 발행처: Aliannejadi 외, SIGIR 2019 (논문)
- 주소: <https://arxiv.org/abs/1907.06554>
- 오라클 모델 기준으로 좋은 질문 하나만 물어도 P@1 검색 성능이 170% 넘게 올랐다
- 198개 TREC 주제, 762개 측면에 대해 1만 건 넘는 질문·답 쌍(Qulac)을 만들었다

### 6. Clarify When Necessary: Resolving Ambiguity Through Interaction with LMs

- 발행처: Zhang & Choi, arXiv 2023 (논문)
- 주소: <https://arxiv.org/abs/2311.09469>
- 되묻기를 언제 물을지, 무엇을 물을지, 받은 정보로 어떻게 답할지의 세 단계로 나눴다
- 사용자 의도의 엔트로피로 되묻기가 도움이 될지 판단하는 intent-sim 방법을 제안했다
- 되묻기를 전체의 10%에만 허용했을 때 무작위로 고른 경우보다 성능 이득이 두 배였다

### 7. Modeling Future Conversation Turns to Teach LLMs to Ask Clarifying Questions

- 발행처: Zhang, Knox, Choi, ICLR 2025 (논문)
- 주소: <https://arxiv.org/abs/2410.13788>
- 기존 LLM은 모호한 요청에 해석 하나를 전제하고 답해 다른 뜻으로 물은 사용자를 좌절시킨다
- 미래 턴 결과를 시뮬레이션해 선호를 매기는 방식으로 F1이 5% 올랐다
- 되물을지 바로 답할지 판단하는 정확도가 기존 방법보다 3% 올랐다

### 8. CLAM: Selective Clarification for Ambiguous Questions with Generative Language Models

- 발행처: Kuhn, Gal, Farquhar, arXiv 2022 (논문)
- 주소: <https://arxiv.org/abs/2212.07769>
- 현재 언어모델은 모호한 질문에 되묻는 일이 드물고 틀린 답을 내는 경향이 있다
- 모호한지 먼저 판정하고, 모호할 때만 되묻고, 그 뒤 답하는 방식으로 정확도를 높였다

### 9. Follow-Up Questions Improve Documents Generated by Large Language Models

- 발행처: Tix, arXiv 2024 (논문)
- 주소: <https://arxiv.org/abs/2407.12017>
- 후속 질문에 답한 뒤 만든 문서와 요청만으로 만든 문서를 비교하게 했고, 질문 과정의 분명한 이점을 보고했다
- 사용자는 단순 정보 수집 질문보다 생각을 끌어내는 열린 질문, 새로운 통찰을 주는 질문을 더 가치 있게 여겼다

### 10. Smart Reply: Automated Response Suggestion for Email

- 발행처: Google (Kannan 외), KDD 2016 (논문)
- 주소: <https://arxiv.org/abs/1606.04870>
- Inbox by Gmail 모바일 답장의 10%를 이 답장 제안 기능이 도왔다
- 의미가 서로 다른 제안을 만드는 것(응답 다양성)을 핵심 과제로 꼽았다

### 11. Enhancing Discoverability in Enterprise Conversational Systems with Proactive Question Suggestions

- 발행처: Adobe (Shen 외), arXiv 2024 (논문)
- 주소: <https://arxiv.org/abs/2412.10933>
- Adobe Experience Platform AI Assistant 실데이터로 후속 질문 제안 틀을 평가했다
- 유용성과 기능 발견성이 좋아졌다고 보고했으나 초록에 수치는 없다

### 12. Guideline 10: Scope services when in doubt

- 발행처: Microsoft HAX Toolkit (가이드라인)
- 주소: <https://www.microsoft.com/en-us/haxtoolkit/guideline/scope-services-when-in-doubt/>
- 사용자 목표가 불확실할 때 되묻거나 서비스를 줄여서 제공하라고 권한다
- '모호한 상황에서는 적을수록 낫다'. 되묻는 비용이 잘못 행동하는 비용보다 작을 수 있다
- 하위 패턴은 10A 행동 전에 되묻기, 10B 선호를 먼저 받아 냉시작 피하기, 10C 다른 전략으로 물러서기다

### 13. Errors + Graceful Failure

- 발행처: Google PAIR (가이드라인)
- 주소: <https://pair.withgoogle.com/chapter/errors-failing/>
- 입력을 의도 후보와 비교해 행동 전에 확인하라고 권한다. 예: 'XYZ를 검색하려던 건가요?'
- AI가 실패하면 사용자에게 통제권을 돌려주고 이어서 할 단계를 주라고 권한다
- 사용자가 결과를 반복해서 거절할 때는 특히 피드백을 요청하라고 권한다

### 14. Adding UI Controls to Prompting

- 발행처: Nielsen Norman Group (사용성 연구)
- 주소: <https://www.nngroup.com/articles/prompt-controls-genai/>
- 프롬프트 컨트롤은 텍스트 입력을 대체하지 않고 보조하며 표현의 장벽을 낮춘다
- Perplexity는 답변 뒤 관련 질문 3개를 제안했다
- 라벨 없는 아이콘은 발견성을 해쳤다. Ernie의 마술봉 아이콘은 모든 참가자를 헷갈리게 했다
- 'Think Carefully' 같은 모호한 이름은 사용자가 뜻을 되묻게 만들었다

### 15. Prompt Suggestions

- 발행처: Nielsen Norman Group (사용성 연구)
- 주소: <https://www.nngroup.com/articles/prompt-suggestions/>
- 후속 질문 제안은 이전 입력과 출력에 기반하며 보통 직전 답변 아래에 놓인다
- 세 유형 중 후속 질문 제안이 가장 관련성 높고 유용한 경향이 있다
- 제안이 맞지 않는 자리에 있거나 쓸모없어 보이면 사용자는 흔히 무시한다

### 16. Designing Use-Case Prompt Suggestions

- 발행처: Nielsen Norman Group (사용성 연구)
- 주소: <https://www.nngroup.com/articles/designing-use-case-prompt-suggestions/>
- 사용 중에는 시선이 머무는 입력창 근처에 제안을 두라고 권한다
- 알약형 버튼은 누르면 바로 보내거나, 입력창에 넣어 편집하게 할 수 있다
- 첫 칸이나 입력창 근처 제안이 더 많이 눌리므로 시험할 때는 순서를 섞으라고 권한다
- 구체적인 제안일수록 관련성을 빨리 판단한다

### 17. The User Experience of Chatbots

- 발행처: Nielsen Norman Group (사용성 연구)
- 주소: <https://www.nngroup.com/articles/chatbots/>
- 미국 참가자 8명 연구다
- 고를 수 있는 것을 타이핑하게 만들면 참가자가 불만을 표했다
- 저자 결론은 '두 입력 방식 모두 중요하며 둘 다 있어야 한다'이다
- 자유 입력을 없앤 봇은 웹사이트처럼 동작해 사용자의 길을 막았다

### 18. The User Experience of Customer-Service Chat

- 발행처: Nielsen Norman Group (사용성 연구)
- 주소: <https://www.nngroup.com/articles/chat-ux/>
- 구체적 답에 필요한 세부는 물어야 한다. Dell 상담원은 노트북 기종을 묻지 않고 모니터를 찾았다
- 사용자가 이미 준 정보를 다시 묻지 말라고 권한다
- 질문을 다시 입력하게 만들지 말라고 권한다

### 19. Handle approvals and user input (AskUserQuestion)

- 발행처: Anthropic (제품 문서)
- 주소: <https://code.claude.com/docs/en/agent-sdk/user-input>
- 되묻기 한 번에 질문 1~4개, 질문마다 선택지 2~4개다
- 선택지는 label과 description을 가지며, 질문에는 12자 이내 header가 붙는다
- 미리 정한 선택지가 늘 맞지는 않으므로 선택지 뒤에 자유 입력을 받는 'Other'를 두라고 권한다. 답 값은 'Other'가 아니라 사용자가 쓴 글이다
- 예제는 번호를 입력해 고르거나 바로 자유 글을 쓰게 한다. 질문 카드를 닫고 일반 답을 쓰는 경우는 response 필드로 따로 보낸다

### 20. Deep research in ChatGPT

- 발행처: OpenAI (제품 문서)
- 주소: <https://help.openai.com/en/articles/10500283-deep-research>
- 긴 작업 전에 목표를 확인하려고 되묻기를 할 수 있다고 적었다
- 시작 전 연구 계획을 보고 고칠 수 있고, 진행 중에 끼어들어 방향을 바꿀 수 있다

### 21. Conversational Fin experience

- 발행처: Intercom (제품 문서)
- 주소: <https://www.intercom.com/help/en/articles/11433030-conversational-fin-experience>
- '대화형 설계는 경직된 버튼 흐름 없이 가장 잘 작동한다'며 Fin 답변 뒤 빠른 답장 버튼을 없앴다
- 예외로 답을 찾지 못했을 때만 상담원 연결 버튼 하나를 붙인다
- Fin은 가끔 상황을 이해하려고 후속 질문을 하고, 사용자는 글로 예·아니오를 답할 수 있다

### 22. Quick Replies (Messenger Platform)

- 발행처: Meta (제품 문서)
- 주소: <https://developers.facebook.com/docs/messenger-platform/send-messages/quick-replies>
- 메시지당 빠른 답장은 최대 13개, 제목은 20자 제한이다
- 누르면 버튼이 사라지고 누른 제목이 대화에 메시지로 올라간다
- 빠른 답장은 다음 메시지가 오면 사라지므로 영구적인 행동에 쓰지 말라고 권한다

### 23. Use button for input (Suggested actions)

- 발행처: Microsoft (제품 문서)
- 주소: <https://learn.microsoft.com/en-us/azure/bot-service/bot-builder-howto-add-suggested-actions>
- 제안 행동 버튼은 한 턴에만 보이고 선택 후 사라진다
- 이렇게 하면 오래된 버튼을 누르는 일을 막는다. 카드 안 버튼은 선택 뒤에도 남는다
- 누른 버튼의 값은 사용자가 입력한 것처럼 대화에 표시된다

### 24. Quick Reply Buttons

- 발행처: Gladly (제품 문서)
- 주소: <https://help.gladly.com/docs/quick-reply-buttons>
- 붐비지 않게 버튼을 5개 이하로 두라고 권한다
- 'Something else' 같은 일반 문의용 버튼을 하나 두라고 권한다

### 25. Character Key Shortcuts (Understanding SC 2.1.4)

- 발행처: W3C WAI (가이드라인)
- 주소: <https://www.w3.org/WAI/WCAG21/Understanding/character-key-shortcuts.html>
- 숫자·문자 같은 출력 가능한 키 하나짜리 단축키는 끄기, 바꾸기, 해당 컴포넌트에 포커스가 있을 때만 동작 중 하나를 만족해야 한다(Level A)
- 목록상자처럼 포커스가 있을 때만 동작하는 단축키는 이 기준에 걸리지 않는다

### 26. Developing a Keyboard Interface

- 발행처: W3C WAI-ARIA APG (가이드라인)
- 주소: <https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/>
- 복합 위젯은 탭 순서에 요소 하나만 넣어야 한다
- 로빙 tabindex: 하나만 tabindex=0, 나머지는 -1로 두고 화살표로 옮긴다
- 단축키는 탐색을 보강할 뿐 대체하지 않는다. 모든 대상은 먼저 Tab과 화살표로 닿아야 한다
- 수정키+Tab·Enter·Space·Escape 등 운영체제 조합을 피하라고 권한다

### 27. Toolbar Pattern

- 발행처: W3C WAI-ARIA APG (가이드라인)
- 주소: <https://www.w3.org/WAI/ARIA/apg/patterns/toolbar/>
- 툴바는 탭 정지 하나를 차지하고, 처음 들어오면 첫 컨트롤에 포커스가 간다
- 좌우 화살표로 이동하고 끝에서 처음으로 감는 것은 선택 사항이다. Home·End도 선택 사항이다
- 편집기 입력 영역처럼 관련 콘텐츠에서 툴바로 건너뛰는 단축키를 문서화하라고 권한다

### 28. Radio Group Pattern

- 발행처: W3C WAI-ARIA APG (가이드라인)
- 주소: <https://www.w3.org/WAI/ARIA/apg/patterns/radio/>
- Tab으로 그룹에 들어오면 선택된 항목, 없으면 첫 항목에 포커스가 간다
- 툴바 안 라디오 그룹은 화살표가 선택을 바꾸지 않고 이동만 한다. Space(선택적으로 Enter)로 고른다

## 찾지 못한 것

근거를 찾지 못한 것: (1) 한국어 선택지 라벨의 적정 글자 수. 영어 20자·12자 기준만 찾았다. (2) 스트리밍 중 선택지를 언제 보여야 하는지(답변 완료 후 vs 도중). 실험이나 가이드를 찾지 못했다. (3) 같은 질문이 몇 번 반복되면 재검토를 제안해야 하는지, 무시된 제안을 몇 턴 뒤 다시 띄울지에 대한 수치. (4) 대화 하나에서 되묻기를 몇 번까지 해도 되는지 LLM 채팅 기준 실측. (5) 채팅 선택지의 숫자키 단축키 사용성 실험. 열지 못해 sources에서 뺀 것: SAP Fiori·BTP 빠른 답장 가이드(403), Material 3 chips(본문 없음), Zou 2022 PDF·Ma 2024 CIKM PDF·UCL Chatbots as advisers PDF(텍스트 추출 실패), IJHCI 2024 버튼 vs 자유 입력 실험(403), uxdesign.cc 버튼 사용률 글(403). 검색 요약에서만 본 Dashbot의 '버튼 사용 40% 미만' 수치와 IJHCI 2024의 '버튼 선호' 결과는 원문을 열지 못해 근거로 쓰지 않았다.
