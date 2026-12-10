# 04. 오류, 끊김, 대화 복구

AI 채팅 UX 조사의 한 주제다. 조사한 에이전트가 직접 열어 읽었다고 보고한 출처 22건과, 거기서 뽑은 설계 규칙 21개를 적는다.

- 내용은 에이전트가 요약한 것이다. 사람이 원문과 다시 대조하지 않았다.
- 규칙의 근거 수준은 측정(실험이나 측정), 가이드라인(공식 권고), 관행(제품 관행이나 전문가 의견) 셋으로 나눈다.

## 설계 규칙

1. **(관행)** 스트림이 끊기면 이미 받은 글자를 지우지 않는다. 커서를 없애고 답 아래에 '답변이 중간에 끊겼습니다' 줄을 붙인 뒤, 주 버튼 '이어서 받기'와 보조 버튼 '처음부터 다시(현재 답 대체)'를 둔다
   - 이유: Gloo는 보인 출력을 조용히 사라지게 하지 말라고 하고 이어 붙이기를 주, 대체를 보조로 권한다. Carbon과 Smashing도 멈춘 답에 'Response stopped' 라벨을 붙인다
   - 근거: [docs.gloo.com](https://docs.gloo.com/best-practices/completions-streaming-failures.md), [chat.carbondesignsystem.com](https://chat.carbondesignsystem.com/tag/latest/docs/documents/Server_communication.html), [smashingmagazine.com](https://smashingmagazine.com/2026/05/designing-stable-interfaces-streaming-content/)
2. **(가이드라인)** Esc나 멈추기로 사용자가 직접 멈춘 경우와 네트워크·서버 오류로 끊긴 경우를 다른 문구로 구분한다. 직접 멈춤은 '멈춤' 회색 줄만, 오류는 원인 한 줄과 다시 시도 버튼을 보여준다
   - 이유: NN/g는 오류의 영향도에 맞춰 표시 강도를 정하라고 하고, MUI는 retryable 플래그로 재시도 버튼 표시를 결정한다. 사용자가 멈춘 것은 오류가 아니다
   - 근거: [nngroup.com](https://www.nngroup.com/articles/error-message-guidelines/), [mui.com](https://mui.com/x/react-chat/behavior/error-handling/)
3. **(관행)** '생각하는 중' 단계에서 첫 글자가 오기 전 연결이 실패하면 바로 오류를 띄우지 않고 2회까지 조용히 재시도하며 진행 목록을 유지한다. 재시도를 다 쓰면 그때 오류 줄을 띄운다
   - 이유: Gloo는 내용이 보이기 전에는 재시도 예산을 다 쓸 때까지 오류 대신 로딩 상태를 보여주고, 전체 재시도 2회(백오프 상한 약 2초)를 권한다
   - 근거: [docs.gloo.com](https://docs.gloo.com/best-practices/completions-streaming-failures.md)
4. **(가이드라인)** 오류 문구는 서버 원문을 노출하지 않고 쉬운 한국어 한 줄과 해결 행동으로 쓴다(예: '연결이 끊겨 답변을 다 받지 못했습니다. 이어서 받을 수 있습니다'). 오류 코드와 대화 ID는 접힌 '자세히' 안에 둔다
   - 이유: Vercel은 서버 응답 본문을 사용자에게 보이지 말라고 하고, NN/g는 사람이 읽는 말과 해결 방법을 요구하며 코드는 진단용으로만 남기라고 한다. Copilot Studio On Error는 오류 코드·대화 ID·시각을 디버깅용으로 함께 남긴다
   - 근거: [ai-sdk.dev](https://ai-sdk.dev/v7/docs/ai-sdk-ui/error-handling), [nngroup.com](https://www.nngroup.com/articles/error-message-guidelines/), [learn.microsoft.com](https://learn.microsoft.com/microsoft-copilot-studio/authoring-system-topics)
5. **(가이드라인)** 오류는 화면 위 배너가 아니라 실패한 답변 바로 아래에 인라인으로 표시하고, 아이콘과 문구를 함께 써서 색에만 의존하지 않는다
   - 이유: NN/g는 오류를 원인 가까이에 표시하고 색만이 아닌 중복 표시를 쓰라고 한다. MUI도 오류 카드를 실패한 메시지 아래에 렌더링한다
   - 근거: [nngroup.com](https://www.nngroup.com/articles/error-message-guidelines/), [mui.com](https://mui.com/x/react-chat/behavior/error-handling/)
6. **(가이드라인)** 전송이 실패해도 사용자 메시지 띠는 대화에 남기고 입력창 내용도 비우지 않는다. 재시도는 질문을 다시 입력하지 않고 버튼 한 번으로 한다
   - 이유: NN/g는 사용자 입력을 보존하라고 하고, MUI는 실패한 사용자 메시지를 대화에 남기고 입력창을 다시 활성화한다. Smashing은 재시도용으로 마지막 질문을 보관하라고 한다
   - 근거: [nngroup.com](https://www.nngroup.com/articles/error-message-guidelines/), [mui.com](https://mui.com/x/react-chat/behavior/error-handling/), [smashingmagazine.com](https://smashingmagazine.com/2026/05/designing-stable-interfaces-streaming-content/)
7. **(가이드라인)** 각 답변 아래 근거 줄 옆에 '다시 생성'을, 각 사용자 메시지에 '수정'을 둔다. 수정이나 다시 생성으로 생긴 이전 답은 지우지 않고 '2/2' 같은 이전·다음 전환으로 남긴다
   - 이유: HAX G9는 AI가 틀렸을 때 편집·다듬기·복구를 쉽게 하라고 하고 부분적으로 맞은 출력을 편집 가능하게 남기라고 한다. Vercel은 regenerate로 마지막 답을 다시 만들고, OpenAI는 이전 답에서 가지를 치는 'Branch in new chat'을 제공한다
   - 근거: [microsoft.com](https://www.microsoft.com/en-us/haxtoolkit/wp-json/wp/v2/guideline/43), [ai-sdk.dev](https://ai-sdk.dev/v7/docs/ai-sdk-ui/error-handling), [help.openai.com](https://help.openai.com/en/articles/7996703)
8. **(관행)** 새 질문을 보내거나 다시 생성하면 진행 중인 스트림을 먼저 멈춘다. 늦게 도착한 이전 요청의 글자는 요청 ID로 걸러 화면에 붙이지 않는다
   - 이유: Smashing은 새 스트림 전에 기존 스트림을 멈추지 않으면 두 응답이 섞인다고 한다. Carbon은 재시작 뒤 이전 요청 ID의 답을 무시한다
   - 근거: [smashingmagazine.com](https://smashingmagazine.com/2026/05/designing-stable-interfaces-streaming-content/), [chat.carbondesignsystem.com](https://chat.carbondesignsystem.com/tag/latest/docs/documents/Server_communication.html)
9. **(관행)** 새로고침이나 일시적 끊김 뒤 같은 대화를 열면 서버에 진행 중 답변이 있는지 확인해 이어 붙인다. 단, 이 방식은 멈추기와 충돌하므로 멈추기 요청은 별도 API로 서버에 알린다
   - 이유: Vercel 문서는 resume이 진행 중 스트림에 다시 붙지만 abort(멈추기)와 호환되지 않는다고 명시한다. 시안에는 Esc 멈추기가 있어 둘을 함께 설계해야 한다
   - 근거: [ai-sdk.dev](https://ai-sdk.dev/v5/docs/ai-sdk-ui/chatbot-resume-streams)
10. **(관행)** '검토를 다시 돌릴지' 선택지는 같은 취지의 질문이 2번째 반복될 때 처음 제안하고, 거절되면 바로 다음 턴에 다시 띄우지 않는다. 같은 질문이 3번째 오면 원인 설명 없이 바로 선택지를 앞에 둔다
   - 이유: Intercom Fin은 같은 질문을 두 번 하면 사람 연결을 제안하는 예시를 들고, 3턴 반복 시 제안하며, 제안을 연속 두 번 하지 않는다. Salesforce는 사용자가 3번 넘게 바꿔 말하고 싶어하지 않는다고 한다
   - 근거: [intercom.com](https://www.intercom.com/help/en/articles/12396892-manage-fin-ai-agent-s-escalation-guidance-and-rules), [salesforce.com](https://www.salesforce.com/blog/broken-ai-conversations-design/)
11. **(측정)** 반복·불만 판단은 욕설 같은 키워드가 아니라 전체 대화 맥락(같은 요청 반복, '아니', '그게 아니라' 같은 부정)으로 한다. 대화가 3턴 이하로 짧을 때는 반복 횟수 규칙으로 보완한다
   - 이유: 실서비스 555건 연구에서 키워드 규칙은 재현율 1%였고 전체 대화를 본 LLM이 macro-F1 0.86~0.87이었다. 반복과 부정이 강한 신호이고 3턴 이하에서는 정확도가 떨어졌다
   - 근거: [arxiv.org](https://arxiv.org/html/2411.17437v2)
12. **(측정)** 선택지 버튼 3개는 '검토 다시 돌리기 / 질문을 바꿔 다시 묻기 / 담당자에게 넘기기'처럼 앞으로 나아갈 행동으로 구성하고, 막연한 '다시 말씀해 주세요'만 내놓지 않는다
   - 이유: CHI 2019 연구(203명)에서 선택지 제공과 설명이 선호됐다. ICIS 2025(357명)에서 되묻기는 신뢰를 높이지 못했고 반사실적 선택지는 높였다. 행동 중심 Repair가 설명 중심 Inform보다 복구 품질을 높였다
   - 근거: [api.semanticscholar.org](https://api.semanticscholar.org/graph/v1/paper/DOI:10.1145/3290605.3300484?fields=title,abstract,year,venue), [aisel.aisnet.org](https://aisel.aisnet.org/icis2025/user_behav/user_behav/4), [aisel.aisnet.org](https://aisel.aisnet.org/icis2025/hti/hti/6/), [dl.gi.de](https://dl.gi.de/items/fc4a4839-dbc9-4bd6-8dfa-27f00cc012b3/full)
13. **(측정)** '질문을 바꿔 다시 묻기' 선택지에는 사용자의 직전 질문을 다듬은 문장을 미리 채워 보여주고, 사용자가 고친 뒤 보내게 한다
   - 이유: 불만 턴 직전 질문을 다시 쓰면 응답 승률이 73.3%~86.8%였다. 다만 19%는 더 나빠졌고 의도 보존이 완전하지 않아 자동 전송보다 사용자 확인이 안전하다
   - 근거: [arxiv.org](https://arxiv.org/html/2503.16789v1)
14. **(측정)** 틀린 답을 인정할 때는 '죄송합니다'만 쓰지 않고, 무엇이 틀렸고 왜 그랬는지 한 문장으로 설명한 뒤 고친 답을 준다. 설명은 한 문장을 넘기지 않는다
   - 이유: 162명 연구에서 사실 오류에는 설명적 사과가 형식적·공감적 사과를 이겼다(p<.001). 형식적 사과는 모든 상황에서 가장 덜 선호됐고, 설명적 사과의 가장 흔한 불만은 불필요한 정보(18.59%)였다. PAIR도 실수를 인정하고 한계를 설명하라고 한다
   - 근거: [arxiv.org](https://arxiv.org/html/2507.02745v1), [pair.withgoogle.com](https://pair.withgoogle.com/chapter/errors-failing/)
15. **(관행)** 사용자가 반박해도 검토 결과에 근거가 있으면 무조건 사과하지 않고, 근거 줄을 보여주며 어느 부분을 다르게 보는지 묻는다
   - 이유: Who's Sorry Now 저자들은 사용자가 싫어하는 모든 것에 기본으로 사과하기보다 반박하거나 명확화를 묻는 보정을 주장한다. HAX G11은 시스템이 왜 그렇게 했는지 분명히 하라고 한다
   - 근거: [arxiv.org](https://arxiv.org/html/2507.02745v1), [microsoft.com](https://www.microsoft.com/en-us/haxtoolkit/library/pattern/11,18/)
16. **(가이드라인)** 사람에게 넘길 때는 넘긴다는 안내 한 줄을 먼저 보여주고, 대화 전체와 검토 결과·반복된 질문 요약을 함께 넘겨 사용자가 같은 설명을 반복하지 않게 한다. 연결 체계가 없으면 담당 부서 연락 방법을 대신 보여준다
   - 이유: Copilot Studio는 전환 메시지를 먼저 보내고 전체 대화 이력과 변수를 넘기며, 허브가 없으면 지원 URL이나 연락 방법을 넣으라고 한다. PAIR는 사용자가 시스템이 멈춘 곳에서 바로 이어받게 하라고 한다
   - 근거: [learn.microsoft.com](https://learn.microsoft.com/microsoft-copilot-studio/advanced-hand-off), [pair.withgoogle.com](https://pair.withgoogle.com/chapter/errors-failing/)
17. **(관행)** 사용자가 '담당자', '사람' 등으로 사람을 명확히 요청하면 선택지를 묻지 않고 바로 넘긴다
   - 이유: Intercom Fin은 명확한 사람 요청에 제안 없이 즉시 넘기고, Copilot Studio도 'talk to agent' 입력 시 Escalate로 바로 넘어간다. 불만 탐지 연구도 사람 요청을 불만 신호로 본다
   - 근거: [intercom.com](https://www.intercom.com/help/en/articles/12396892-manage-fin-ai-agent-s-escalation-guidance-and-rules), [learn.microsoft.com](https://learn.microsoft.com/microsoft-copilot-studio/authoring-system-topics), [arxiv.org](https://arxiv.org/html/2411.17437v2)
18. **(관행)** 답변이 멈춰 보이는 시간이 길어지면(예: 생각하는 중 30초 이상) 진행 표시 옆에 '멈추고 다시 시도' 링크를 띄운다
   - 이유: OpenAI 도움말은 응답이 멈추면 30~60초 기다린 뒤 멈추고 재생성하라고 안내한다. 사용자가 이 순서를 직접 찾지 않게 화면에서 제시한다
   - 근거: [help.openai.com](https://help.openai.com/en/articles/7996703)
19. **(관행)** 멈추거나 끊기면 포커스를 '이어서 받기' 버튼으로 옮기고, 버튼의 접근성 라벨에 원래 질문을 넣으며, 중단 사실을 polite live region으로 알린다
   - 이유: Smashing은 중단을 polite live region으로 알리고 재시도 라벨에 원래 질문을 넣고 포커스를 옮기라고 한다. MUI도 오류를 role=alert 또는 aria-live로 알린다
   - 근거: [smashingmagazine.com](https://smashingmagazine.com/2026/05/designing-stable-interfaces-streaming-content/), [mui.com](https://mui.com/x/react-chat/behavior/error-handling/)
20. **(측정)** 오류를 겪은 사용자가 다음 질문에서 성공하면 오류 표시를 대화에 그대로 두되 강조를 낮춘다(회색 처리). 지나간 실패를 계속 붉게 남기지 않는다
   - 이유: TOCHI 2024(257명)에서 이후 과업 성공 뒤 신뢰와 감정이 회복되는 bounce-back 효과가 나왔다. PAIR는 실패를 제품의 자연스럽고 지루한 일부로 만들라고 한다
   - 근거: [api.crossref.org](https://api.crossref.org/works/10.1145%2F3690383), [pair.withgoogle.com](https://pair.withgoogle.com/chapter/errors-failing/)
21. **(가이드라인)** 답변마다 좋아요·싫어요를 두고, 싫어요를 누르면 '사실이 틀림 / 질문과 다른 답 / 너무 김' 같은 짧은 이유 선택을 띄운다. 연속으로 싫어요가 나오면 검토 다시 돌리기 선택지로 잇는다
   - 이유: HAX G15는 세분화된 피드백을, PAIR는 오류 시와 반복 거절 시 피드백 요청을 권한다
   - 근거: [microsoft.com](https://www.microsoft.com/en-us/haxtoolkit/library/pattern/11,18/), [pair.withgoogle.com](https://pair.withgoogle.com/chapter/errors-failing/)

## 출처

### 1. Support efficient correction (Guideline 9)

- 발행처: Microsoft HAX Toolkit (가이드라인)
- 주소: <https://www.microsoft.com/en-us/haxtoolkit/wp-json/wp/v2/guideline/43>
- 가이드라인 9의 설명은 'Make it easy to edit, refine, or recover when the AI system is wrong.'이다
- 부분적으로 맞은 AI 출력은 편집 가능하게 남겨 사용자가 목표에 도달할 수 있게 하라고 적혀 있다

### 2. HAX Toolkit library: guidelines and patterns

- 발행처: Microsoft HAX Toolkit (가이드라인)
- 주소: <https://www.microsoft.com/en-us/haxtoolkit/library/pattern/11,18/>
- 18개 가이드라인 중 G8 'Support efficient dismissal', G9 'Support efficient correction', G10 'Scope services when in doubt', G11 'Make clear why the system did what it did', G15 'Encourage granular feedback'이 오류 복구와 관련된다
- G9 패턴으로 9B 'Rich and detailed edits', 9C 'Undo automated actions'가 있다
- G16 패턴 16A는 행동 전에 결과를 알리는 Feedforward, 16B는 행동 후 결과를 알리는 Feedback이다

### 3. Error-Message Guidelines

- 발행처: Nielsen Norman Group (사용성 연구)
- 주소: <https://www.nngroup.com/articles/error-message-guidelines/>
- 오류 메시지는 오류가 난 곳 가까이에 표시하라고 한다
- 색에만 의존하지 말고 아이콘·테두리 같은 중복 표시를 쓰라고 한다
- 영향도에 맞춰 설계하라: 작은 문제는 은은한 알림, 차단 모달은 심각한 오류에만 쓴다
- 사람이 읽는 말로 쓰고 오류 코드는 기술 진단용으로만 남기라고 한다
- 사용자를 탓하지 말고 해결 방법(constructive advice)을 제시하라고 한다
- 사용자가 입력한 내용을 보존해 처음부터 다시 쓰지 않게 하라고 한다

### 4. Errors (Conversation design)

- 발행처: Google Assistant Conversation Design (가이드라인)
- 주소: <https://developers.google.com/assistant/conversation-design/errors?authuser=2>
- 1차 No Match는 짧은 사과와 질문의 압축된 재진술(rapid reprompt)로 대응하고 원래 질문을 그대로 반복하지 말라고 한다
- 2차에서는 선택지·예시·시각 정보를 추가하고 최선의 추측을 제시하라고 한다
- No Match 수집 시도 2회 후 대화를 끝내고, 사용자가 스스로라도 끝낼 수 있는 다른 방법을 제시하라고 한다
- 연속된 No Input·No Match 오류를 3회 넘게 겪지 않게 하라고 적혀 있다
- 시스템 오류는 과도한 기술 세부 없이 쉬운 말로 이유를 설명하고 다음 단계를 제시하라고 한다
- 가능성이 낮은데 '나중에 다시 시도'를 권하지 말라고 한다

### 5. Use system topics - Microsoft Copilot Studio

- 발행처: Microsoft Learn (제품 문서)
- 주소: <https://learn.microsoft.com/microsoft-copilot-studio/authoring-system-topics>
- Escalate 토픽은 'talk to agent'가 매칭되거나 Escalate 이벤트가 호출되면 실행되고, Question 노드는 유효한 답을 받지 못하면 에스컬레이션하도록 설정할 수 있다
- Fallback 토픽은 질문을 토픽에 매칭하지 못했음을 알리고 다시 시도를 요청한다
- On Error 토픽은 오류 코드, 대화 ID, 오류 시각을 메시지에 포함해 나중에 디버깅에 쓰게 한다
- Multiple Topics Matched('did you mean')는 사용자가 의도한 토픽을 고르게 한다

### 6. Hand off to a live agent - Microsoft Copilot Studio

- 발행처: Microsoft Learn (제품 문서)
- 주소: <https://learn.microsoft.com/microsoft-copilot-studio/advanced-hand-off>
- 핸드오프 시 전체 대화 이력과 관련 변수를 넘겨 상담원이 전체 맥락으로 이어받게 한다
- 의도를 파악하지 못하거나 사용자가 'talk to agent'를 입력하면 암시적으로 Escalate로 넘어간다
- 연결 허브가 없으면 Escalate 토픽에 지원 사이트 URL·티켓 시스템·연락 방법을 넣을 수 있다
- 전환 직전에 전환이 일어난다는 메시지를 먼저 보내도록 구성 단계가 안내돼 있다

### 7. Manage Fin AI Agent's escalation guidance and rules

- 발행처: Intercom (제품 문서)
- 주소: <https://www.intercom.com/help/en/articles/12396892-manage-fin-ai-agent-s-escalation-guidance-and-rules>
- 기본 에스컬레이션 조건은 명시적 사람 요청, 강한 불만·분노 감지, 반복 루프 세 가지다
- 고객이 3턴에 걸쳐 같은 말을 반복하면 바로 넘기지 않고 사람 연결을 '제안'한다
- 명확하게 사람을 요청하면 제안 없이 즉시 넘긴다
- 제안을 연속 두 번 하지 않으며, 제안 직후 조건이 다시 발생하면 바로 넘긴다
- 예시 가이던스로 '같은 질문을 두 번 하면 사람 연결을 제안하라'가 제시돼 있다

### 8. Error Handling (AI SDK UI)

- 발행처: Vercel AI SDK (제품 문서)
- 주소: <https://ai-sdk.dev/v7/docs/ai-sdk-ui/error-handling>
- 사용자에게는 'Something went wrong.' 같은 일반 메시지를 보여주고 서버 응답 본문을 그대로 노출하지 말라고 권한다
- error가 있으면 재시도 버튼을 보여주고 regenerate()를 호출하라고 한다
- 오류 상태에서는 입력을 막는 예시를 제시한다
- 새 입력으로 대체할 때 스트리밍이 시작됐었다면 부분 답변과 직전 사용자 메시지를 함께 제거(slice(0,-2))하는 방법을 보여준다

### 9. Chatbot Resume Streams

- 발행처: Vercel AI SDK (제품 문서)
- 주소: <https://ai-sdk.dev/v5/docs/ai-sdk-ui/chatbot-resume-streams>
- resume을 켜면 마운트 시 GET /api/chat/[id]/stream으로 진행 중인 스트림에 다시 붙는다
- 네트워크 끊김으로 중단된 경우 페이지가 다시 보일 때 재연결한다
- 활성 스트림이 없으면 204를 반환한다
- 스트림 재개는 abort(멈추기) 기능과 호환되지 않으며, 멈추기가 필요하면 resume: true를 쓰지 말라고 적혀 있다

### 10. Troubleshooting ChatGPT error messages

- 발행처: OpenAI Help Center (제품 문서)
- 주소: <https://help.openai.com/en/articles/7996703>
- 응답이 멈추면 30~60초 기다린 뒤 멈추고 Regenerate로 다시 시도하라고 안내한다
- 'There was an error generating a response.'는 일회성일 수 있어 재생성을 첫 해결책으로 권한다
- 대화 길이 한도에 닿으면 새 대화를 열거나 이전 답변에서 'Branch in new chat'을 쓰라고 안내한다

### 11. Completions streaming failures (best practices)

- 발행처: Gloo (제품 문서)
- 주소: <https://docs.gloo.com/best-practices/completions-streaming-failures.md>
- 'Never make displayed output disappear silently.' 이미 보인 답을 새 스트림으로 바꾸지 말라고 한다
- 복구에 실패하면 답을 '중단됨'으로 표시하고 주 버튼은 이어 붙이는 Continue, 보조 버튼은 현재 답을 대체한다고 명시한 Try again으로 두라고 한다
- 내용이 보이기 전에는 재시도 예산을 다 쓸 때까지 오류 대신 로딩 상태를 보여준다
- 수치: 화면에 내용이 나오기 전 전체 재시도 2회(지터 백오프 상한 약 2초), 내용이 보인 뒤 자동 Continue 1회, 콘텐츠 필터 중단은 재시도 0회
- 이어 붙인 부분은 이음새 없이 하나의 답처럼 읽히므로 사실성 콘텐츠는 Try again이나 사용자 검토를 권한다

### 12. Designing Stable Interfaces For Streaming Content

- 발행처: Smashing Magazine (글)
- 주소: <https://smashingmagazine.com/2026/05/designing-stable-interfaces-streaming-content/>
- 멈춤 시 커서를 지우고 'response stopped' 같은 라벨을 붙여 부분 답임을 알리라고 한다
- 재시도 시 질문을 다시 입력하지 않도록 마지막 질문을 보관하라고 한다
- 새 스트림을 시작하기 전에 진행 중 스트림을 멈추라고 한다. 그렇지 않으면 두 응답이 섞인다
- 중단을 polite live region으로 알리고, 재시도 버튼 라벨에 원래 질문을 넣고, 멈춘 뒤 포커스를 재시도 버튼으로 옮기라고 한다
- 사용자가 위로 스크롤하면 자동 스크롤을 멈추고(바닥과 60px 이내 판단) 새 스트림마다 플래그를 초기화하라고 한다
- reduced motion 설정이면 커서 깜빡임을 멈추라고 한다

### 13. Error handling (MUI X Chat)

- 발행처: MUI (제품 문서)
- 주소: <https://mui.com/x/react-chat/behavior/error-handling/>
- 오류 카드를 실패한 메시지 아래에 표시한다
- retryable 플래그가 재시도 버튼 표시 여부를 결정한다
- 전송 실패 시 사용자 메시지는 대화에 남고 입력창은 다시 활성화된다
- 스트림 끊김 시 메시지 상태를 'error'로 바꾸고 isDisconnect: true로 알린다
- 오류는 role=alert 또는 aria-live=polite로 보조기술에 알린다

### 14. How to Design for Broken AI Conversations

- 발행처: Salesforce (글)
- 주소: <https://www.salesforce.com/blog/broken-ai-conversations-design/>
- 복구가 6턴을 넘기면 대화가 무너질 수 있어 6턴 안에 복구를 끝내는 것을 목표로 하라고 한다
- 사용자는 3번 넘게 바꿔 말하고 싶어하지 않는다고 적혀 있다
- 예시 규칙: 사용자가 2번 넘게 바꿔 말하거나 반복하거나, 불만 언어를 쓰거나, 연속 2번 확인 질문을 하고도 해결하지 못하면 어려움을 인정하고 구체적으로 무엇을 도울지 묻는다
- 약 12턴으로 테스트해 어디서 깨지고 회복되는지 보라고 한다

### 15. Resilient Chatbots: Repair Strategy Preferences for Conversational Breakdowns (CHI 2019)

- 발행처: Ashktorab, Jain, Liao, Weisz (ACM CHI 2019, Semantic Scholar 초록) (논문)
- 주소: <https://api.semanticscholar.org/graph/v1/paper/DOI:10.1145/3290605.3300484?fields=title,abstract,year,venue>
- 확인, 선택지 제공 등 8가지 복구 전략을 비교했다
- Mechanical Turk 203명 시나리오 연구다
- 참가자들은 선택지 제공과 설명을 대체로 선호했다. 챗봇의 주도성을 보여주고 앞으로 나아갈 길을 주기 때문이라고 초록에 적혀 있다

### 16. Who's Sorry Now: User Preferences Among Rote, Empathic, and Explanatory Apologies from LLM Chatbots

- 발행처: arXiv (논문)
- 주소: <https://arxiv.org/html/2507.02745v1>
- 사전등록 연구, 162명, 형식적·설명적·공감적 사과를 편향·환각·사실 오류 세 맥락에서 비교했다
- 전체적으로 설명적 사과가 가장 선호됐고 형식적 사과는 모든 시나리오에서 가장 덜 선호됐다(p<.001)
- 사실 오류에서는 설명적 사과가 나머지 둘을 이겼다(p<.001). 편향에서는 공감적 사과가 설명적보다 선호됐다(p=.001)
- 설명적 사과를 고른 이유의 50.66%가 설명이 좋아서였고, 형식적 사과를 고른 이유의 61.39%가 짧아서였다. 불필요한 정보가 가장 흔한 불만이었다
- 저자들은 사용자가 싫어하는 모든 것에 기본으로 사과하기보다 반박하거나 명확화를 묻는 보정(calibration)을 주장한다

### 17. "Stupid robot, I want to speak to a human!" User Frustration Detection in Task-Oriented Dialog Systems

- 발행처: arXiv (논문)
- 주소: <https://arxiv.org/html/2411.17437v2>
- 실서비스 대화 555건, 전문가 3명이 불만 여부를 라벨링(Fleiss κ 0.48)
- 키워드 규칙은 정밀도 100%지만 재현율 1%로 대부분의 불만을 놓쳤다
- 전체 대화를 본 LLM 탐지가 macro-F1 0.86~0.87로 가장 높았다(키워드 0.41, 감성 0.65, 대화 붕괴 탐지 0.71)
- 요청·질문의 반복과 부정 표현이 강한 신호이며, 불만은 명시적 표현보다 맥락과 반복으로 드러난다고 적혀 있다
- 약 3턴 이하의 짧은 대화에서는 LLM 탐지 정확도가 떨어진다
- 사람을 명시적으로 요청하는 것도 불만 신호로 다뤄야 한다고 한다

### 18. Conversational User-AI Intervention: A Study on Prompt Rewriting for Improved LLM Response Generation

- 발행처: arXiv (논문)
- 주소: <https://arxiv.org/html/2503.16789v1>
- WildChat에서 불만(DSAT) 턴 직전의 사용자 질문을 LLM으로 다시 써서 응답을 비교했다
- gpt-4o 기준 다시 쓴 질문의 응답 승률은 도메인별 73.3%~86.8%였다
- 5턴 이상 긴 대화에서 승률이 높아졌다(gpt-4o 78.27%에서 82.97%)
- 다시 쓴 질문의 74%가 의도 보존 점수 2.5~3을 받았고, gpt-4o도 19%는 더 나쁜 응답을 냈다

### 19. Restoring Service Quality: Repair vs Inform strategies for chatbot failures (ICIS 2025)

- 발행처: AIS eLibrary (ICIS 2025) (논문)
- 주소: <https://aisel.aisnet.org/icis2025/hti/hti/6/>
- 설명 중심(Inform)과 행동 중심(Repair) 복구 전략을 비교했다
- Repair가 복구 품질을 유의하게 높였고 Inform 단독은 효과가 제한적이었다
- 생성형 AI 기반 복구는 복잡한 상호작용에서 해결률을 높일 수 있으나 사용자의 인지 부담이 커질 수 있다(예비 결과)

### 20. Konopka & Wiesche: chatbot trust repair strategies (ICIS 2025)

- 발행처: AIS eLibrary (ICIS 2025) (논문)
- 주소: <https://aisel.aisnet.org/icis2025/user_behav/user_behav/4>
- 357명 온라인 실험, 모의 전자상거래 고객 상담 챗봇
- 사과, 국소 설명, 반사실적 선택지 제시는 무복구 대비 사후 신뢰를 유의하게 높였다
- 되묻기(asking questions)는 신뢰를 유의하게 높이지 못했다
- 사용자 도움이 필요한 복구보다 에이전트 스스로의 복구가 더 효과적이었다

### 21. Conversational Breakdown in a Customer Service Chatbot: Impact of Task Order and Criticality on User Trust and Emotion

- 발행처: ACM TOCHI (Følstad, Law, van As, 2024, Crossref 메타데이터) (논문)
- 주소: <https://api.crossref.org/works/10.1145%2F3690383>
- 2x4 요인 온라인 실험, 257명
- 대화 붕괴는 신뢰와 감정에 유의한 영향을 주었고 붕괴 시점(순서)이 전체 신뢰에 뚜렷한 영향을 주었다
- 이후 과업을 성공하면 과업별 신뢰와 감정이 회복되는 bounce-back 효과가 있었다
- 과업 중요도는 상호작용 후 효과가 없었다

### 22. Troubleshooting Conversations: Exploring Chatbot Repair Strategies

- 발행처: Gesellschaft für Informatik Digital Library (논문)
- 주소: <https://dl.gi.de/items/fc4a4839-dbc9-4bd6-8dfa-27f00cc012b3/full>
- 다시 말해 달라는 요청, 의도 후보 제안, 공손함 세 가지 복구 전략을 비교했다
- 의도 후보 제안이 인지된 정확도와 호감도에 긍정적 효과를 냈다
- 초록에는 표본 수와 수치가 적혀 있지 않다

## 찾지 못한 것

1) SSE가 끊긴 뒤 '이어서 받기'와 '처음부터 다시' 중 사용자가 어느 쪽을 더 쓰는지 측정한 실험은 찾지 못했다. Gloo 등 제품 문서의 관행만 있다. 2) 메시지 수정 시 이전 버전을 가지(2/2 전환)로 남기는 방식의 사용성을 비교한 연구는 찾지 못했다. Anthropic 공식 도움말의 수정·재시도 문서는 검색 결과에 본문이 나오지 않아 열지 못했다. 3) 첫 글자까지 몇 초가 넘으면 오류로 봐야 하는지에 대한 측정 근거는 찾지 못했다. OpenAI 도움말의 30~60초는 문제 해결 안내다. 4) 한국어 사용자나 업무용(사내) AI 채팅에 한정한 오류·복구 연구는 찾지 못했다. 5) Google PAIR 오류 워크시트 PDF, Ashktorab CHI 2019 원문 PDF, CHI 2026 'Feedback by Design' PDF는 텍스트를 추출하지 못해 본문을 읽지 못했다. Ashktorab는 Semantic Scholar 초록 요약만 반영했다. 6) Apple HIG 생성형 AI 페이지, SAP Fiori의 AI 오류 상태·Joule 오류 처리 페이지, Braggaar 2023 논문은 본문을 열지 못해 제외했다. 7) Copilot Studio의 'cux-handle-errors' 주소는 다른 문서로 연결돼 제외했다. 그래서 'Fallback이 최대 2번 바꿔 말하기를 요청한 뒤 넘긴다'는 내용은 검색 요약에만 있고 원문으로 확인하지 못했다.
