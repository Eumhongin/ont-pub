# 08. 접근성과 공식 가이드라인

AI 채팅 UX 조사의 한 주제다. 조사한 에이전트가 직접 열어 읽었다고 보고한 출처 19건과, 거기서 뽑은 설계 규칙 16개를 적는다.

- 내용은 에이전트가 요약한 것이다. 사람이 원문과 다시 대조하지 않았다.
- 규칙의 근거 수준은 측정(실험이나 측정), 가이드라인(공식 권고), 관행(제품 관행이나 전문가 의견) 셋으로 나눈다.

## 설계 규칙

1. **(가이드라인)** 스트리밍 답변 본문에는 aria-live를 달지 않는다. 대신 처음 HTML에 비어 있는 숨김 상태 영역 하나(role=status, aria-live=polite, aria-atomic=true)를 대화 기록 밖에 두고, '생각하는 중', '답변 완료', '답변을 멈췄습니다', '답변 실패' 를 각각 한 번씩만 넣는다.
   - 이유: 토큰마다 읽으면 듣기 어렵고, 완료 알림이 없으면 스크린 리더 사용자가 끝났는지 계속 확인해야 한다(claude.ai 점검, Rovo 버그). ChatGPT가 이 방식이고 VoiceOver에서 두 문구만 읽혔다. 라이브 영역은 미리 존재해야 읽힌다.
   - 근거: [w3.org](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html), [azukiazusa.dev](https://azukiazusa.dev/en/blog/accessible-streaming-chat-ui), [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Guides/Live_regions), [dev.to](https://dev.to/wiscer/screen-reader-experience-analysis-on-claudeai-433a), [jira.atlassian.com](https://jira.atlassian.com/browse/ROVO-978)
2. **(관행)** '생각하는 중 · 4초'의 초 숫자는 시각 표시만 하고 낭독하지 않는다. 대기가 5초를 넘으면 상태 영역에 현재 단계 이름(예: '검토 결과에서 근거 찾는 중')을 5초마다 한 번 알린다.
   - 이유: 초 단위 갱신을 읽으면 과한 알림이 된다. 애니메이션 로딩은 약 5초 뒤 알리고 5초마다 반복하라는 권고가 있고, 단계 문구를 바꾸면 멈췄다고 오해하지 않는다.
   - 근거: [smashingmagazine.com](https://smashingmagazine.com/2026/11/making-immersive-llm-chat-experiences-more-accessible/), [accessibility.blog.gov.uk](https://accessibility.blog.gov.uk/2016/12/09/patterns-for-accessible-webchats/)
3. **(측정)** 3단계 진행 목록의 문구는 '처리 중' 같은 일반어 대신 실제 하는 일로 쓴다(예: '질문 이해', '검토 결과에서 근거 찾기', '답 정리'). 10초를 넘으면 '시간이 걸리고 있습니다. 멈추려면 Esc' 한 줄을 덧붙인다.
   - 이유: Apple은 구체적 상태 문구가 불확실성을 줄인다고 한다. Nielsen 기준으로 2~10초는 가벼운 표시, 10초 이상은 진행 정보가 필요하다. 20초 대기에서 일부 참가자가 신뢰성을 의심했다.
   - 근거: [developer.apple.com](https://developer.apple.com/tutorials/data/design/human-interface-guidelines/generative-ai.json), [uxtigers.com](https://www.uxtigers.com/post/ai-response-time), [arxiv.org](https://arxiv.org/html/2604.06183)
4. **(측정)** 생각하는 중 상태를 억지로 짧게 꾸미지 않는다. 첫 글자가 2초 안에 나와도 인위적 지연은 넣지 않되, 빨리 나온 답이라고 '빠른 답'처럼 표시하지도 않는다.
   - 이유: CHI '26 실험(N=240)에서 2초 답이 9·20초보다 덜 사려 깊다고 평가됐지만 신뢰는 차이가 없었다. 저자는 인위적 지연을 쓰면 알려야 한다고 했다.
   - 근거: [arxiv.org](https://arxiv.org/html/2604.06183)
5. **(가이드라인)** 진행 단계 상태는 색만으로 구분하지 않는다. 체크·도는 원·빈 원 아이콘 모양을 유지하고, 각 줄에 숨김 텍스트 '끝남', '진행 중', '대기'를 붙인다. 아이콘은 배경 대비 3:1 이상으로 한다.
   - 이유: WCAG 1.4.1은 색을 유일한 수단으로 쓰지 못하게 하고, 1.4.11은 상태 아이콘에 3:1을 요구한다. 아이콘 모양은 시각 단서지만 스크린 리더에는 텍스트가 필요하다.
   - 근거: [w3.org](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html), [w3.org](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html)
6. **(가이드라인)** 연한 파란 메인 색은 배경·띠에만 쓴다. 그 위 본문 글자는 4.5:1, 근거 줄·단축키 안내 줄·입력창 플레이스홀더 같은 작은 회색 글자도 4.5:1, 포커스 링과 버튼 테두리·아이콘은 3:1 이상으로 맞춘다.
   - 이유: 작은 보조 글자도 1.4.3 대상이며 플레이스홀더도 포함된다. 포커스 같은 상태 표시는 1.4.11의 3:1 대상이다. 연한 파랑은 그대로 글자색으로 쓰면 기준을 넘기기 어렵다(시안 값은 측정하지 않았다).
   - 근거: [w3.org](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html), [w3.org](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html)
7. **(가이드라인)** prefers-reduced-motion: reduce 이면 깜빡이는 커서를 멈춘 막대로, 도는 원을 정지 아이콘 + '진행 중' 글자로 바꾼다. 애니메이션은 no-preference 쿼리 안에서만 켠다. 커서는 답변이 끝나면 즉시 없앤다.
   - 이유: 움직임으로 어지럼을 겪는 사용자를 위한 2.3.3이 있고, 다른 내용과 함께 5초 넘게 깜빡이는 요소는 2.2.2상 멈출 수단이 필요하다. reduce는 비본질적 움직임 제거이며 진행 표시는 남겨도 된다.
   - 근거: [w3.org](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html), [w3.org](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html), [web.dev](https://web.dev/articles/prefers-reduced-motion)
8. **(가이드라인)** 선택지 버튼의 숫자 키(1·2·3)는 선택지 그룹에 포커스가 있을 때만 동작하게 한다. 입력창에 포커스가 있으면 숫자는 그대로 입력된다. 단축키 안내에도 그렇게 적는다.
   - 이유: WCAG 2.1.4(A)는 한 글자 단축키를 끄거나, 수정키를 붙이거나, 포커스 있을 때만 동작하게 하라고 한다. 시안은 입력창을 막지 않으므로 전역 숫자 단축키는 입력과 충돌하고 음성 입력 사용자의 오작동을 부른다.
   - 근거: [w3.org](https://www.w3.org/WAI/WCAG22/Understanding/character-key-shortcuts.html)
9. **(가이드라인)** 선택지 3개는 Tab 한 번으로 들어가는 그룹으로 만들고(roving tabindex), 화살표로 이동하며 끝에서 처음으로 돈다. Enter·Space로 고른다. 선택지가 나타나도 포커스를 빼앗지 않고, 상태 영역에 '검토를 다시 돌릴지 묻는 선택지 3개가 있습니다'를 한 번 알린다.
   - 이유: APG 라디오 그룹·툴바 패턴의 키보드 규칙이다. 수동적으로 나타난 내용에는 포커스를 옮기지 말라는 권고가 있다. 반복 거절 때 피드백을 요청하라는 PAIR 지침이 이 선택지의 근거다.
   - 근거: [w3.org](https://www.w3.org/WAI/ARIA/apg/patterns/radio/), [tianpan.co](https://tianpan.co/blog/2026/06/29/streaming-tokens-meet-the-screen-reader), [pair.withgoogle.com](https://pair.withgoogle.com/chapter/errors-failing/)
10. **(관행)** 답변 받는 중과 완료 후에도 포커스는 입력창에 둔다. 멈추기 버튼에는 aria-label '답변 멈추기'를 달고, Esc와 같은 동작을 하게 한다. 멈춘 뒤 이미 받은 글은 남기고 상태 영역에 '답변을 멈췄습니다'를 알린다.
   - 이유: MUI와 azukiazusa 데모 모두 포커스를 입력창에 유지했다. 취소 상태도 상태 메시지로 한 번 알리는 구현이 소개됐다. 멈춤 알림을 사용자로 검증한 자료는 찾지 못했다.
   - 근거: [azukiazusa.dev](https://azukiazusa.dev/en/blog/accessible-streaming-chat-ui), [mui.com](https://mui.com/x/react-chat/accessibility/)
11. **(관행)** 대화 기록은 role=log(aria-live=off)로 두고, 각 메시지를 article로 감싸 숨김 헤딩('검토 결과', '내 질문', '답변')을 붙인다. section이나 landmark로 메시지를 감싸지 않는다.
   - 이유: 헤딩 단위 이동이 가능해지고, section으로 감싸면 랜드마크가 23개로 늘어난다(이 방식은 3개). ARIA23은 채팅 기록에 role=log를 쓴다.
   - 근거: [smashingmagazine.com](https://smashingmagazine.com/2026/11/making-immersive-llm-chat-experiences-more-accessible/), [w3.org](https://www.w3.org/WAI/WCAG22/Techniques/aria/ARIA23), [azukiazusa.dev](https://azukiazusa.dev/en/blog/accessible-streaming-chat-ui)
12. **(관행)** 왼쪽 대화 목록은 nav, 가운데는 main, 입력은 라벨 붙은 form으로 나누고, 맨 앞에 '입력창으로 건너뛰기' 링크를 둔다. 단축키 안내를 대화상자로 열면 포커스를 그 안으로 옮긴다.
   - 이유: claude.ai 점검에서 대화 목록 랜드마크가 없고 단축키 대화상자가 Blocker였다. GOV.UK도 입력창으로 가는 건너뛰기 링크를 권한다.
   - 근거: [smashingmagazine.com](https://smashingmagazine.com/2026/11/making-immersive-llm-chat-experiences-more-accessible/), [dev.to](https://dev.to/wiscer/screen-reader-experience-analysis-on-claudeai-433a), [accessibility.blog.gov.uk](https://accessibility.blog.gov.uk/2016/12/09/patterns-for-accessible-webchats/)
13. **(가이드라인)** 아래 고정 입력창 높이만큼 대화 영역에 scroll-padding-bottom을 준다. Tab으로 답변 안 링크나 선택지에 갈 때 입력창에 가려지지 않게 한다. 포커스 링은 항상 보이게 둔다.
   - 이유: WCAG 2.4.11(AA)은 고정 하단 요소가 포커스 항목을 완전히 가리면 실패로 보고 scroll-padding(C43)을 통과 사례로 든다. 2.4.7은 포커스 표시가 사라지면 안 된다고 한다.
   - 근거: [w3.org](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html), [w3.org](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html)
14. **(가이드라인)** '검토 결과에서 답함' 근거 줄을 누르면 어느 페르소나·어느 라운드 내용에서 왔는지 요약 팝오버를 보여 준다. 검토 결과에 없는 내용으로 답할 때는 '검토 결과에 없는 내용입니다'를 근거 줄에 명시한다.
   - 이유: Carbon은 AI 표시를 설명의 진입점으로 쓰고 요약 팝오버를 권한다. PAIR는 예측을 데이터와 연결하고 데이터에 없는 부분을 밝히라고 한다. HAX 11은 왜 그렇게 했는지 분명히 하라고 한다.
   - 근거: [carbondesignsystem.com](https://carbondesignsystem.com/guidelines/carbon-for-ai/), [pair.withgoogle.com](https://pair.withgoogle.com/chapter/explainability-trust/), [microsoft.com](https://www.microsoft.com/en-us/haxtoolkit/library/)
15. **(가이드라인)** 답변 아래에 다시 생성·복사·좋아요/싫어요를 근거 줄과 같은 줄에 작게 두되, 첫 화면 어딘가에 'AI 답변은 틀릴 수 있습니다' 한 줄을 둔다.
   - 이유: Apple은 생성 결과 근처의 Retry·Edit 제어, 흐름을 끊지 않는 피드백, 오류 가능성 고지를 권한다. HAX 15는 세밀한 피드백을 장려한다.
   - 근거: [developer.apple.com](https://developer.apple.com/tutorials/data/design/human-interface-guidelines/generative-ai.json), [microsoft.com](https://www.microsoft.com/en-us/haxtoolkit/library/)
16. **(가이드라인)** 오류는 '연결이 끊겨 답을 받지 못했습니다. 다시 시도를 누르세요'처럼 무슨 일과 다음 행동을 함께 쓰고, 입력한 질문은 입력창에 되살린다. role=alert는 이 오류에만 쓴다.
   - 이유: Apple과 PAIR 모두 쉬운 말 설명과 다음 단계를 요구한다. WCAG 4.1.3은 중요하지 않은 내용에 alert·assertive를 쓰지 말라고 한다.
   - 근거: [developer.apple.com](https://developer.apple.com/tutorials/data/design/human-interface-guidelines/generative-ai.json), [pair.withgoogle.com](https://pair.withgoogle.com/chapter/errors-failing/), [w3.org](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html)

## 출처

### 1. Generative AI \| Apple Developer Documentation (Human Interface Guidelines)

- 발행처: Apple (가이드라인)
- 주소: <https://developer.apple.com/tutorials/data/design/human-interface-guidelines/generative-ai.json>
- AI를 쓰는 곳을 알리고, AI 생성 내용에 오류가 있을 수 있음을 분명히 전하라고 한다
- 생성 결과 근처에 Edit, Undo, Retry, Adjust 같은 제어를 두라고 한다. 피드백은 자발적이고 흐름을 끊지 않는 위치에 두며, 엄지 위·아래 같은 빠른 신호를 권한다
- 대기 문구는 'Processing…' 대신 'Summarizing key themes from your notes'처럼 구체적으로 쓰라고 한다. 구체적 피드백이 불확실성을 줄인다고 적었다
- 문제가 생기면 무슨 일이 있었는지 쉬운 말로 설명하고 다음 단계를 제시하라고 한다
- AI 전용 접근성 지침은 따로 없고 Accessibility 지침을 참조하라고 한다. 멈춤·취소 컨트롤에 대한 명시 지침도 없다

### 2. Carbon for AI

- 발행처: IBM (가이드라인)
- 주소: <https://carbondesignsystem.com/guidelines/carbon-for-ai/>
- AI label을 AI가 있다는 것을 알리는 주 표시이자 설명(explainability) 진입점으로 쓴다. AI 스타일 컴포넌트에는 AI label과 설명 팝오버를 반드시 넣는다
- 설명은 요약을 팝오버로 먼저 주고, 필요하거나 사용자가 요청할 때만 보여 주의 분산을 줄인다
- AI 스타일(빛, 글로우, 그라데이션)은 AI 식별용이지 장식이 아니며, 글로우는 가독성을 해치지 않게 약하게 쓴다. 색 대비는 Carbon 기준으로 검증했다

### 3. ARIA23: Using role=log to identify sequential information updates

- 발행처: W3C WAI (가이드라인)
- 주소: <https://www.w3.org/WAI/WCAG22/Techniques/aria/ARIA23>
- role=log는 암묵적으로 aria-live=polite, aria-atomic=false다
- 예시 1이 채팅 기록이다. 'Chat History' 헤딩을 aria-labelledby로 연결한 role=log 영역에 새 메시지를 덧붙인다

### 4. ARIA live regions

- 발행처: MDN (가이드라인)
- 주소: <https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Guides/Live_regions>
- 보통은 polite만 쓴다. assertive는 현재 읽는 내용을 끊으므로 즉시 알려야 하는 중요한 알림에만 드물게 쓴다
- 보조기술은 동적 변경만 읽으므로, 라이브 영역은 내용을 넣기 전에 만들어 두어야 한다. 가장 확실한 방법은 처음 마크업에 넣는 것이다
- aria-atomic=true면 바뀐 부분이 아니라 영역 전체를 읽는다
- role=alert와 aria-live=assertive를 함께 쓰면 iOS VoiceOver에서 두 번 읽힌다. 라이브 영역은 일반 텍스트로 읽혀 링크·버튼이 전달되지 않을 수 있다

### 5. Accessible Streaming Chat UI

- 발행처: azukiazusa.dev (사례)
- 주소: <https://azukiazusa.dev/en/blog/accessible-streaming-chat-ui>
- ChatGPT는 답변 본문에 aria-live나 aria-busy를 두지 않는다. 별도의 숨김 요소(role=status, aria-live=polite, aria-atomic=true)로 시작 시 'Thinking', 끝날 때 'Response complete'를 알린다
- macOS VoiceOver + Chrome 151에서 확인한 결과, 'Thinking'과 'Response complete'만 읽히고 스트리밍 본문은 읽히지 않았다
- 저자 데모는 기록을 role=log, aria-live=off로 두고 별도 role=status로 시작·완료·취소·실패를 각각 한 번 알린다. 포커스는 입력창에 머물렀다

### 6. Accessibility (MUI X Chat)

- 발행처: MUI (제품 문서)
- 주소: <https://mui.com/x/react-chat/accessibility/>
- 메시지 목록은 role=log + aria-live=polite, 각 메시지는 role=article('Message from {author}'), 대화 목록은 role=navigation, 입력창은 라벨 붙은 form이다
- 스트리밍 중인 메시지는 완료될 때까지 aria-busy=true다. 숨김 role=status가 'Assistant is responding'과 'Response complete'를 각각 한 번 알린다
- 메시지 목록은 roving tabindex로 Tab 한 번에 들어가고 위·아래 화살표, Home/End로 이동한다. 메시지 안 컨트롤은 Enter로 들어가고 Escape로 나온다

### 7. Making Immersive LLM Chat Experiences More Accessible

- 발행처: Smashing Magazine (글)
- 주소: <https://smashingmagazine.com/2026/11/making-immersive-llm-chat-experiences-more-accessible/>
- 메시지마다 aria-live를 달지 말고 DOM 끝에 전용 라이브 영역 하나를 둔다. 토큰 단위 낭독은 'juddering and confusing'하다며 스트리밍이 끝난 뒤 한 번 알리라고 한다
- 로딩이 애니메이션이면 약 5초 뒤 'Loading'을 알리고 답이 올 때까지 5초마다 반복한다. 5초는 저자의 포용적 사용자 조사에서 나온 값이다
- 각 메시지를 article로 감싸고 숨김 헤딩('You said:', '{Agent} said:')을 넣어 헤딩 단위로 이동하게 한다. section으로 감싸면 VoiceOver 랜드마크가 23개, 이 방식은 3개였다
- prefers-reduced-motion이면 애니메이션을 기본 꺼짐으로 두고, 대화 목록은 nav, 메시지는 main, 입력은 form으로 나누며 건너뛰기 링크를 둔다

### 8. Streaming tokens meet the screen reader

- 발행처: Tian Pan (글)
- 주소: <https://tianpan.co/blog/2026/06/29/streaming-tokens-meet-the-screen-reader>
- 라이브 영역은 비어 있는 상태로 미리 DOM에 있어야 한다. 대화 기록과 분리하라. Bot Framework WebChat은 스크롤되는 기록 안에 라이브 영역을 두어 문제가 생겼다
- 기본은 완료 시 한 번 알리기. 아주 긴 답은 토큰 단위 대신 2~3초 간격으로 묶어 알린다
- aria-busy=true는 지원이 브라우저·스크린 리더마다 달라 단독으로 믿지 말라고 한다
- 스트리밍 답변 같은 수동적 내용이 올 때는 포커스를 옮기지 않는다. 확인 대화상자처럼 막는 상호작용일 때만 옮긴다

### 9. Screen Reader Experience Analysis on Claude.ai

- 발행처: DEV Community (사례)
- 주소: <https://dev.to/wiscer/screen-reader-experience-analysis-on-claudeai-433a>
- NVDA 2025.3.3 + Chrome 145로 점검했다. 답변 생성이 끝나도 아무 알림이 없어 사용자가 매번 대화 영역으로 가서 끝났는지 확인해야 했다(Barrier)
- 단축키 대화상자가 열려도 알림이 없고 포커스가 들어가지 않아 목록을 읽을 수 없었다(Blocker)
- 대화 목록으로 바로 가는 랜드마크가 없고, 입력창으로 가기·새 대화 같은 단축키가 없었다

### 10. Ask Rovo: Dynamically updating content not announced for screen reader users (ROVO-978)

- 발행처: Atlassian (사례)
- 주소: <https://jira.atlassian.com/browse/ROVO-978>
- 'Rovo Expert is thinking' 같은 생성 중 상태, 생성 시작, 스트리밍 추가 내용이 스크린 리더에 알려지지 않았다. WCAG 4.1.3(AA) 위반으로 분류했다
- 요청한 수정은 지속되는 role=status 또는 aria-live=polite 영역으로 완료 메시지를 포함한 주요 상태 변화를 알리되, 스트리밍 중 과하게 알리지 않고 포커스를 옮기지 않는 것이다. 2026-11-02 수정 완료

### 11. Understanding SC 1.4.1: Use of Color

- 발행처: W3C WAI (가이드라인)
- 주소: <https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html>
- A 기준. 색을 정보 전달의 유일한 시각 수단으로 쓰지 않는다
- 3:1 이상의 명도 차이는 추가 구분으로 인정되지만, 초록=유효·빨강=무효처럼 특정 색을 구분해야 뜻이 통하면 별도 표시가 필요하다
- 충분한 기법: G14(텍스트로도 제공), G182(추가 시각 단서)

### 12. Understanding SC 1.4.3: Contrast (Minimum)

- 발행처: W3C WAI (가이드라인)
- 주소: <https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html>
- AA 기준. 일반 텍스트 4.5:1, 큰 텍스트(18pt 또는 14pt 굵게, 약 24px·18.5px) 3:1
- 비활성 컨트롤과 장식 텍스트는 예외다. 플레이스홀더 텍스트와 hover·포커스 때 나오는 텍스트에도 기준이 적용된다

### 13. Understanding SC 1.4.11: Non-text Contrast

- 발행처: W3C WAI (가이드라인)
- 주소: <https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html>
- AA 기준. UI 컴포넌트 식별에 필요한 시각 정보와 선택·포커스 같은 상태 표시는 인접 색과 3:1 이상
- 기능을 전달하는 아이콘(상태 아이콘 등)도 3:1이 필요하다. 같은 정보가 텍스트로도 있으면 예외다. 비활성 컨트롤은 예외다

### 14. Understanding SC 2.3.3: Animation from Interactions

- 발행처: W3C WAI (가이드라인)
- 주소: <https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html>
- AAA 기준. 상호작용으로 시작된 움직임 애니메이션은 본질적이지 않으면 끌 수 있어야 한다
- 어지럼, 두통, 메스꺼움을 겪는 사용자를 위해서다. 충분한 기법은 prefers-reduced-motion을 쓰는 C39(CSS), SCR40(JS)이다
- 색·불투명도 변화는 움직임 애니메이션에 들어가지 않는다

### 15. prefers-reduced-motion: Sometimes less movement is more

- 발행처: Google web.dev (글)
- 주소: <https://web.dev/articles/prefers-reduced-motion>
- 값은 no-preference와 reduce 둘이다. 애니메이션을 @media (prefers-reduced-motion: no-preference) 안에 넣어 opt-in으로 쓰는 패턴을 권한다
- reduce는 움직임 0이 아니라 비본질적 움직임을 없애는 것이다. 피드백·진행 표시 같은 본질적 움직임은 남겨도 된다
- JS 애니메이션은 matchMedia로 읽고 변경을 감지해야 한다

### 16. Understanding SC 2.1.4: Character Key Shortcuts

- 발행처: W3C WAI (가이드라인)
- 주소: <https://www.w3.org/WAI/WCAG22/Understanding/character-key-shortcuts.html>
- A 기준. 숫자·문자 등 인쇄 가능한 키 하나로 된 단축키는 끄기, 수정키 포함으로 바꾸기, 해당 컴포넌트에 포커스가 있을 때만 동작 중 하나를 만족해야 한다
- 음성 입력 소프트웨어가 말을 키 입력으로 바꿔 단축키가 의도치 않게 실행되는 것을 막기 위한 기준이다

### 17. Understanding SC 2.4.7: Focus Visible

- 발행처: W3C WAI (가이드라인)
- 주소: <https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html>
- AA 기준. 키보드로 조작 가능한 UI에는 포커스 표시가 보이는 모드가 있어야 하고, 일정 시간 뒤 사라지면 안 된다

### 18. Understanding SC 2.4.11: Focus Not Obscured (Minimum)

- 발행처: W3C WAI (가이드라인)
- 주소: <https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html>
- AA 기준. 포커스 받은 컴포넌트가 작성자가 만든 내용에 완전히 가려지면 안 된다
- 고정 하단 영역은 scroll-padding(C43)으로 포커스 항목이 가려지지 않게 하면 통과한다. 포커스를 받지 않는 고정 채팅 창은 위험하다

### 19. AI Response Time (UX Tigers)

- 발행처: Jakob Nielsen (UX Tigers) (글)
- 주소: <https://www.uxtigers.com/post/ai-response-time>
- 0.1초는 즉각, 1초는 생각의 흐름 유지, 10초는 주의가 흩어지기 전 한계다
- 2~10초는 스피너 같은 가벼운 '작업 중' 표시, 10초 넘으면 진행률 표시, 긴 대기에는 중간 결과를 먼저 보여 주라고 한다

## 찾지 못한 것

확인하지 못한 것은 다섯 가지입니다. (1) 한국 스크린 리더(센스리더)와 한국어 TTS에서 role=status·aria-busy가 어떻게 동작하는지 다룬 자료를 찾지 못했습니다. (2) '완료 시 한 번 알림'과 '2~3초 묶음 알림'을 실제 시각장애 사용자로 비교한 실험은 찾지 못했습니다. 근거는 제품 관행과 개별 테스트입니다. (3) Material 3 진행 표시 접근성 페이지, Google PAIR 가이드북 목차 페이지, Apple HIG HTML 페이지는 본문이 렌더링되지 않았습니다. Apple은 JSON 주소로 읽었습니다. (4) Adnin & Das(ASSETS '24, 시각장애인 19명 인터뷰)와 PETRA '25 챗봇 스크린 리더 평가 논문은 PDF를 열지 못해(403·텍스트 추출 실패) sources에서 뺐습니다. (5) 멈추기 버튼과 멈춤 상태 알림, 숫자 단축키 선택지에 대한 공식 AI 가이드라인 문구는 찾지 못했습니다. IBM Carbon AI 채팅 컴포넌트의 접근성 세부도 확인하지 못했습니다.
