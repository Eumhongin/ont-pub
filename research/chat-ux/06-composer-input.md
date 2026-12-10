# 06. 입력창과 시작 화면

AI 채팅 UX 조사의 한 주제다. 조사한 에이전트가 직접 열어 읽었다고 보고한 출처 29건과, 거기서 뽑은 설계 규칙 14개를 적는다.

- 내용은 에이전트가 요약한 것이다. 사람이 원문과 다시 대조하지 않았다.
- 규칙의 근거 수준은 측정(실험이나 측정), 가이드라인(공식 권고), 관행(제품 관행이나 전문가 의견) 셋으로 나눈다.

## 설계 규칙

1. **(가이드라인)** 입력창 Enter 처리는 `key==='Enter' && !shiftKey` 안에서 `isComposing || keyCode===229` 이면 아무것도 하지 않는다. React 면 nativeEvent 에서 읽는다. macOS Safari·Chrome 에서 한글 '요' 로 끝나는 문장을 Enter 로 보내 마지막 글자가 중복되지 않는지 QA 항목으로 넣는다.
   - 이유: 한글 조합 중 Enter 가 전송으로 잡히면 마지막 글자가 한 번 더 들어가거나 미완성 글이 나간다. Safari 는 isComposing 이 이미 false 라 keyCode 229 검사가 따로 필요하다.
   - 근거: [developer.chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/forms/ime-safe-enter-submit), [junhyunny.github.io](https://junhyunny.github.io/react/typescript/korean-keyboard-event-error), [dev.classmethod.jp](https://dev.classmethod.jp/en/articles/react-ime-composition-pitfalls/)
2. **(관행)** 같은 IME 검사를 입력창 밖 모든 키 처리에도 넣는다. 선택지 버튼의 화살표·Enter·숫자 단축키와 Esc 멈추기는 조합 중이면 가로채지 않는다. 대화 이름 바꾸기 같은 보조 입력칸도 포함한다.
   - 이유: Cursor 는 메인 채팅은 맞게 처리했지만 보조 질문 폼에서 IME Enter 로 폼 전체가 제출됐다. 일본어 IME 는 Esc·화살표도 변환에 쓴다.
   - 근거: [forum.cursor.com](https://forum.cursor.com/t/critical-i18n-ime-enter-key-triggers-unintended-submission-in-chat-and-askquestion-completely-breaks-cjk-input-for-1-5-billion-users/154276), [dev.to](https://dev.to/yukimi-inu/why-16-billion-east-asians-are-quietly-raging-at-your-enter-key-handler-1po0), [developer.chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/forms/ime-safe-enter-submit)
3. **(관행)** 기본은 Enter 보내기·Shift+Enter 줄바꿈으로 두고, 설정에 'Enter 로 줄바꿈, Ctrl/⌘+Enter 로 보내기' 선택지를 하나 둔다. Ctrl+Enter 경로도 한글 조합 중 마지막 글자 중복이 없는지 따로 시험한다.
   - 이유: Slack 이 이 두 선택지를 공식 설정으로 제공한다. IME 사용자는 ChatGPT 등에 같은 설정을 계속 요청한다. Intercom 은 Ctrl+Enter 로 보낼 때 한·중·일 마지막 글자 복제 버그를 버그로 인정했다.
   - 근거: [slack.com](https://slack.com/help/articles/115005523006), [community.openai.com](https://community.openai.com/t/chatgpt-atlas-configurable-enter-key-behavior-for-ime-users/1380064), [community.intercom.com](https://community.intercom.com/proactive-support-11/ime-composition-issue-causing-duplicate-input-reported-in-april-still-unresolved-8596)
4. **(관행)** 입력창은 2줄 높이에서 시작해 내용에 맞춰 자라고, 최대 높이(예: 화면 높이의 약 40% 또는 8~10줄)에 닿으면 내부 스크롤로 바꾼다. field-sizing: content 를 쓰고 지원하지 않는 브라우저용 JS 대체를 둔다. 최소 높이를 반드시 지정한다.
   - 이유: 자동 높이와 최대 높이 뒤 스크롤은 Vercel AI Elements·UGA 디자인 시스템이 같은 방식이다. 최소 높이가 없으면 빈 칸이 줄어든다. Safari 지원은 26.2 부터라 대체가 필요하다. 최대 줄 수의 실험 근거는 찾지 못했다.
   - 근거: [developer.chrome.com](https://developer.chrome.com/docs/css-ui/css-field-sizing), [elements.ai-sdk.dev](https://elements.ai-sdk.dev/components/prompt-input), [design.online.uga.edu](https://design.online.uga.edu/components/chat/composer/)
5. **(관행)** 답을 기다리거나 받는 동안 textarea 를 disabled 로 만들지 않는다. 다음 질문을 미리 쓸 수 있게 두고, 보내기 자리만 멈추기 버튼으로 바꾼다. 이때 Enter 로 보낸 글은 입력창 위 '대기 중' 띠에 쌓고 수정·삭제 버튼을 준다. 큐를 만들지 않는다면 Enter 를 무시하고 초안을 그대로 둔다.
   - 이유: Open WebUI 는 큐를 기본값으로 두고 입력창을 비워 계속 쓰게 한다. ChatGPT 사용자도 일반 채팅에 큐를 요청한다. 넓은 비활성 영역은 사용자가 시스템이 멈춘 줄 알고 연타하게 만든다.
   - 근거: [docs.openwebui.com](https://docs.openwebui.com/features/chat-conversations/chat-features/message-queue), [community.openai.com](https://community.openai.com/t/feature-request-add-message-queue-to-chat-mode/1392884), [smashingmagazine.com](https://www.smashingmagazine.com/2021/08/frustrating-design-patterns-disabled-buttons/)
6. **(가이드라인)** 입력이 비어 보내기가 안 될 때는 disabled 대신 aria-disabled 를 쓰고 포커스를 유지한다. 아이콘만 있는 보내기·멈추기 버튼에는 aria-label 과 툴팁('보내기 Enter', '멈추기 Esc')을 단다. textarea 에는 보이지 않더라도 라벨을 준다. <button type="submit"> 을 남겨 단축키 없이도 보낼 수 있게 한다.
   - 이유: disabled 버튼은 포커스를 잃고 이유를 알려 주지 않는다. 라벨 없는 새 아이콘은 연구 참가자 전원이 알아보지 못한 사례가 있다. 단축키는 보조이고 네이티브 제출 경로가 있어야 한다.
   - 근거: [smashingmagazine.com](https://www.smashingmagazine.com/2021/08/frustrating-design-patterns-disabled-buttons/), [nngroup.com](https://www.nngroup.com/articles/prompt-controls-genai/), [developer.chrome.com](https://developer.chrome.com/docs/modern-web-guidance/guides/forms/ime-safe-enter-submit), [accessibility.blog.gov.uk](https://accessibility.blog.gov.uk/2016/12/09/patterns-for-accessible-webchats/)
7. **(가이드라인)** 검토 결과가 처음 뜬 직후, 결과 바로 아래 입력창 가까이에 그 검토 내용에서 뽑은 후속 질문 알약 3~4개를 둔다. 일반 예시('무엇을 도와드릴까요') 대신 '위험 등급이 높은 2건의 근거는?' 처럼 이 검토에 특정된 질문으로 쓴다. 누르면 바로 보내지 말고 입력창에 넣어 고칠 수 있게 한다.
   - 이유: NN/g 는 후속 질문 제안을 가장 유용한 유형으로 보고 답변 아래·입력창 근처에 두라고 한다. 구체적이지 않거나 자리가 틀리면 무시된다. Microsoft 선언형 에이전트도 선택 시 메시지 상자에 넣는다.
   - 근거: [nngroup.com](https://www.nngroup.com/articles/prompt-suggestions/), [nngroup.com](https://www.nngroup.com/articles/designing-use-case-prompt-suggestions/), [learn.microsoft.com](https://learn.microsoft.com/en-us/training/modules/copilot-declarative-agents-build-your-first/6-conversation-starters)
8. **(측정)** 후속 질문 알약은 '확장'(검토의 다른 쟁점·세부를 묻기)과 '후속'(검토 뒤 할 일을 묻기) 두 종류를 섞어 만든다. 제안은 매 답변 뒤 갱신하고 개수는 4개를 넘기지 않는다.
   - 이유: 기업 어시스턴트 연구에서 다음 질문의 30% 가 확장, 11% 가 후속이었다. 두 범주로 만든 제안이 발견성 평가에서 33.4% 대 23.2% 로 앞섰다. 다른 연구(N=32)에서 제안은 탐색을 늘리고 작업 부하는 늘리지 않았다.
   - 근거: [arxiv.org](https://arxiv.org/html/2412.10933v1), [arxiv.org](https://arxiv.org/html/2601.15575v1)
9. **(가이드라인)** 대화 첫 화면(검토 결과 위나 입력창 위)에 이 채팅이 할 수 있는 일과 못 하는 일을 한 줄로 쓴다. 예: '이 검토 결과에 대해 질문할 수 있습니다. 새 자료를 반영하려면 검토를 다시 돌려야 합니다.'
   - 이유: HAX 1A 는 소개 문구로 할 수 있는 일을 밝히라고 한다. PAIR 는 첫 상호작용에서 할 수 있는 것과 없는 것을 앞에 밝히고, 긴 기능 목록 대신 맥락에서 짧게 알리라고 한다.
   - 근거: [microsoft.com](https://www.microsoft.com/en-us/haxtoolkit/guideline/make-clear-what-the-system-can-do/), [pair.withgoogle.com](https://pair.withgoogle.com/chapter/mental-models/)
10. **(가이드라인)** 단축키 안내 한 줄은 플레이스홀더가 아니라 입력창 밖 아래에 작게 둔다. 사용자가 처음 몇 번 보낸 뒤에는 숨기고, 버튼 툴팁과 '?' 또는 Ctrl+/ 로 여는 단축키 목록에서 계속 찾을 수 있게 한다. 선택지 숫자 키 안내는 선택지가 떠 있을 때만 보인다.
   - 이유: 플레이스홀더는 입력을 시작하면 사라지고 대비가 낮다. NN/g 는 단축키를 '쉽게 찾되 무시하기 쉽게' 두고, 툴팁과 맥락 힌트로 점진적으로 알리라고 한다.
   - 근거: [nngroup.com](https://www.nngroup.com/articles/form-design-placeholders/), [nngroup.com](https://www.nngroup.com/articles/ui-accelerators/)
11. **(가이드라인)** 글자 수 표시는 평소 숨기고 서버 한도의 75% 를 넘을 때만 보인다. 한도를 넘어도 입력을 막지 않고 보내기에서 '질문은 N자 이하여야 합니다' 라고 알린다. 카운트는 aria-live=polite 로, 입력을 멈췄을 때 읽히게 한다.
   - 이유: GOV.UK 는 카운트 없이 먼저 시험하고, threshold 로 한도 근처에서만 보이며, 입력을 막지 말라고 한다. 17명 사용성 시험을 거친 컴포넌트다.
   - 근거: [design-system.service.gov.uk](https://design-system.service.gov.uk/components/character-count)
12. **(관행)** 맥락 사용량은 상시 숫자로 보이지 않는다. 대화가 맥락 한도의 약 75% 에 닿으면 입력창 위에 한 줄로 '대화가 길어져 앞부분이 요약될 수 있습니다' 와 '새 대화로 이어가기' 버튼을 보인다. 90% 에서는 한 번 더 강하게 알린다.
   - 이유: Claude Code 는 한도 근처에서 자동 압축하고, 사용자들은 조용한 압축이 앞선 결정을 잃게 한다며 50·75·90% 단계 경고를 요청했다. 업무 사용자에게 토큰 숫자 자체가 필요하다는 근거는 찾지 못했다.
   - 근거: [code.claude.com](https://code.claude.com/docs/en/context-window), [github.com](https://github.com/anthropics/claude-code/issues/28962)
13. **(가이드라인)** 답이 오기 전 '생각하는 중' 동안 입력창 영역에 '결과 없음'이나 빈 화면을 잠깐 보였다 바꾸지 않는다. 진행 표시를 유지하고, 대화 목록에서 새 대화를 열었을 때 검토 결과를 불러오는 중이면 그 상태를 그대로 표시한다.
   - 이유: NN/g 는 로딩 중에 '없음'을 보였다가 몇 초 뒤 바꾸면 신뢰를 잃는다고 한다.
   - 근거: [nngroup.com](https://www.nngroup.com/articles/empty-state-interface-design/)
14. **(가이드라인)** 제안 알약을 운영하며 클릭률을 볼 때는 알약 순서를 무작위로 섞어 위치 효과를 걸러낸다. 자동 생성 제안은 출시 전 사람이 검토 유형별로 골라 다듬는다.
   - 이유: NN/g 는 위치만으로 클릭이 달라진다고 하고, 자동 선택보다 사람이 고른 예시를 권한다.
   - 근거: [nngroup.com](https://www.nngroup.com/articles/designing-use-case-prompt-suggestions/)

## 출처

### 1. IME-safe enter-to-submit

- 발행처: Chrome for Developers (Google) (가이드라인)
- 주소: <https://developer.chrome.com/docs/modern-web-guidance/guides/forms/ime-safe-enter-submit>
- Enter 로 보내기 전에 KeyboardEvent 의 isComposing 을 확인하라고 권한다. Enter 에서는 preventDefault 를 불러 textarea 줄바꿈이나 form 암묵 제출이 함께 일어나지 않게 한다.
- 조합 중 keydown 은 key 가 'Enter' 여도 keyCode 가 13 이 아니라 229 로 온다. 권장 조건은 event.isComposing || event.keyCode === 229 이면 제출을 막는 것이다.
- Safari 는 WebKit 버그 165004 때문에 compositionend 가 확정용 Enter keydown 보다 먼저 와서 isComposing 이 이미 false 다. keyCode 229 검사가 이 경우를 막는다.
- 대안으로 compositionend 의 event.timeStamp 를 기록하고 50ms 안에 온 Enter 를 무시하는 방법을 제시한다. Date.now() 대신 event.timeStamp 를 쓰라고 한다.
- textarea 에서는 Shift+Enter 를 줄바꿈으로 남긴다. Cmd+Enter·Ctrl+Enter 는 IME 확정과 충돌하지 않는다고 적었다.
- 키보드 단축키는 보조이고 <button type="submit"> 을 항상 두라고 한다. 검색창, 이름 바꾸기, 모달, 명령 팔레트 등 모든 커스텀 Enter 처리에 같은 검사를 넣으라고 한다.

### 2. Why 1.6 Billion East Asians Are Quietly Raging at Your Enter Key Handler

- 발행처: DEV Community (글)
- 주소: <https://dev.to/yukimi-inu/why-16-billion-east-asians-are-quietly-raging-at-your-enter-key-handler-1po0>
- IME 사용자를 16억 명으로 잡는다. 일본어 변환은 1~3단어마다, 타이핑 1분에 여러 번 일어난다고 적었다.
- 저자는 Claude Code 9월 30일 업데이트와 ChatGPT macOS 앱에서 같은 계열 버그가 있었다고 주장한다. ChatGPT 쪽은 상위 리렌더로 입력 요소가 다시 만들어져 변환 중 글자가 사라지거나 되돌아갔다고 한다.
- 조합 중에는 Enter, Esc, 위·아래 화살표를 가로채지 말라고 권한다.
- 디바운스 타이머는 조합 검사 전에 정리하라고 하고, QA 에 다바이트 IME 입력을 넣으라고 한다.
- 한국어 고유 동작은 따로 다루지 않는다. 한글 조합 사용자도 영향을 받는다고만 적었다.

### 3. Korean KeyboardEvent Error in React

- 발행처: Junhyunny's Devlogs (글)
- 주소: <https://junhyunny.github.io/react/typescript/korean-keyboard-event-error>
- 한글을 입력하고 Enter 를 누르면 값이 저장된 뒤 마지막 글자(예: '요')가 한 번 더 저장되는 증상을 보고한다.
- 원인을 한글 조합 과정에서 운영체제와 브라우저가 keydown 을 중복 처리하는 것으로 설명한다.
- React 합성 이벤트에는 isComposing 이 없어 event.nativeEvent.isComposing 으로 확인해야 한다고 한다.
- onKeyPress 로 바꾸면 증상은 사라지지만 onKeyPress 는 권장되지 않는 API 라고 적었다.

### 4. Critical i18n: IME Enter key triggers unintended submission in Chat and AskQuestion

- 발행처: Cursor Community Forum (사례)
- 주소: <https://forum.cursor.com/t/critical-i18n-ime-enter-key-triggers-unintended-submission-in-chat-and-askquestion-completely-breaks-cjk-input-for-1-5-billion-users/154276>
- macOS 일본어 입력에서 AskQuestion 도구의 자유 입력칸에 변환 확정 Enter 를 누르면 여러 질문 폼 전체가 제출되고 되돌릴 수 없다고 보고한다.
- 메인 Chat 입력은 IME 를 제대로 처리하는데 보조 입력칸만 처리하지 않았다.
- 직원이 버그로 인정하고 팀에 올렸다고 답했지만 일정은 밝히지 않았다.

### 5. ChatGPT Atlas: Configurable Enter key behavior for IME users

- 발행처: OpenAI Developer Community (사례)
- 주소: <https://community.openai.com/t/chatgpt-atlas-configurable-enter-key-behavior-for-ime-users/1380064>
- IME 사용자가 Enter 를 변환 확정에 쓰므로 Enter 보내기 고정이 실수 전송을 만든다며 설정을 요청한다. 원문은 'Enter is part of text composition before it is a send command.' 이다.
- 제안은 Enter 줄바꿈, macOS Cmd+Enter 보내기, Windows·Linux Ctrl+Enter 보내기다.
- OpenAI 지원 측은 제품팀에 전달하겠다고만 답했다. 비슷한 요청 글 5건이 연결돼 있다.

### 6. IME Composition Issue Causing Duplicate Input – Reported in April, Still Unresolved

- 발행처: Intercom Community (사례)
- 주소: <https://community.intercom.com/proactive-support-11/ime-composition-issue-causing-duplicate-input-reported-in-april-still-unresolved-8596>
- 한국어·일본어·중국어 IME 조합 중 CTRL + ENTER 로 보내면 마지막 글자가 복제되어 함께 전송된다고 보고한다.
- Intercom 엔지니어가 버그로 확인했고, 2026년 6월 30일 해결됐다고 답했다. 보고자가 확인했는지는 글에 없다.
- 원글은 일본어 IME 에서 Enter 로 미완성 글이 전송되던 별도 문제가 이전에 해결됐다고 적었다.

### 7. Two Pitfalls in React During IME Composition — Enter to Submit and Debounce Auto-Search

- 발행처: Classmethod DevelopersIO (글)
- 주소: <https://dev.classmethod.jp/en/articles/react-ime-composition-pitfalls/>
- e.key === 'Enter' && !e.shiftKey && !e.nativeEvent.isComposing 일 때만 제출하라고 한다. input 에도 같은 수정이 필요하다.
- onChange 는 확정 전 밑줄 글자마다 발생해 디바운스 작업이 변환 확정 전에 돈다. compositionstart/end 로 플래그를 두거나 onInput 에서 isComposing 을 확인하라고 한다.
- Safari 16 이하에서는 compositionend 직후 input 이벤트의 isComposing 이 true 로 남을 수 있다고 적었다.

### 8. Set your Enter key preference

- 발행처: Slack (제품 문서)
- 주소: <https://slack.com/help/articles/115005523006>
- 'When writing a message, press Enter to' 설정에 두 선택지가 있다.
- 'Send the message' 를 고르면 Enter 보내기, Shift+Enter 줄바꿈이다.
- 'Start a new line' 을 고르면 Enter 줄바꿈, Mac ⌘+Enter·Windows/Linux Ctrl+Enter 보내기다.
- 설정 위치는 프로필 사진, Preferences, Advanced 다.

### 9. UI Accelerators

- 발행처: Nielsen Norman Group (가이드라인)
- 주소: <https://www.nngroup.com/articles/ui-accelerators/>
- 단축키는 보조 수단이라 '발견이 인터페이스 학습과 사용에 필수가 되어서는 안 된다'고 한다. 모든 작업은 다른 방법으로도 가능해야 한다.
- 단축키는 '쉽게 찾을 수 있지만 무시하기도 쉬워야' 한다. 초보자에게는 점진적으로 드러낸다.
- 컨트롤에 마우스를 올리면 단축키를 툴팁으로 보여 주는 방법을 권한다. 다만 키보드 전용·터치 사용자는 hover 를 못 본다.
- 사용자가 일반 방법으로 한 번 행동한 뒤 짧은 힌트로 단축키를 알려 주라고 한다. 전체 목록(치트시트)은 최후 수단이다.

### 10. Placeholders in Form Fields Are Harmful

- 발행처: Nielsen Norman Group (사용성 연구)
- 주소: <https://www.nngroup.com/articles/form-design-placeholders/>
- 플레이스홀더는 입력을 시작하면 사라져 사용자가 힌트를 다시 보려면 입력을 지워야 한다.
- 기본 연회색 플레이스홀더는 대비가 낮고, 모든 스크린리더가 읽지는 않는다.
- 꼭 필요한 힌트는 입력칸 밖에 항상 보이게 두고, 플레이스홀더는 보조 예시에만 쓰라고 한다.

### 11. Designing Empty States in Complex Applications: 3 Guidelines

- 발행처: Nielsen Norman Group (가이드라인)
- 주소: <https://www.nngroup.com/articles/empty-state-interface-design/>
- 빈 상태로 시스템 상태를 알리라고 한다. 로딩 중에 '결과 없음'을 보였다가 몇 초 뒤 바꾸면 신뢰를 잃는다.
- 빈 영역에서 기능이 하는 일과 내용이 채워지는 방법을 알려 주라고 한다.
- 핵심 작업으로 바로 가는 버튼·링크를 두고, 진입점을 하나 이상 주라고 한다.

### 12. Guideline 1: Make clear what the system can do

- 발행처: Microsoft HAX Toolkit (가이드라인)
- 주소: <https://www.microsoft.com/en-us/haxtoolkit/guideline/make-clear-what-the-system-can-do/>
- 'Help the user understand what the AI system is capable of doing.' 기대가 불명확하면 실망·이탈·피해가 생긴다고 한다.
- 패턴 다섯 가지를 제시한다. 1A 소개 문구, 1B 설명, 1C 시스템 컨트롤 노출, 1D 가능한 입력 예시, 1E 출력 예시다.
- Copilot in PowerPoint 가 1A·1C·1D, Microsoft 365 Chat 이 1D 예시로 실려 있다.

### 13. Mental Models (People + AI Guidebook)

- 발행처: Google PAIR (가이드라인)
- 주소: <https://pair.withgoogle.com/chapter/mental-models/>
- 사용자가 처음 상호작용할 때 제품이 할 수 있는 것과 할 수 없는 것을 앞에 밝히라고 한다.
- 'AI 마법' 식 홍보를 피하고 기술이 아니라 사용자 이득으로 설명하라고 한다.
- 온보딩은 짧게, 작업 맥락에서 관련 있을 때 기능을 소개하라고 한다. 첫 화면에 기능 목록을 길게 늘어놓지 말라고 한다.
- 작업을 못 할 때 막다른 길 대신 수동 대안을 제시하라고 한다.

### 14. Character count

- 발행처: GOV.UK Design System (가이드라인)
- 주소: <https://design-system.service.gov.uk/components/character-count>
- 'Always test your service without a character count first.' 근거(사용자가 필요 이상 입력한다는 증거, 법적·기술적 제한)가 있을 때만 쓰라고 한다.
- data-threshold 로 비율을 정한다. 예를 들어 75 면 한도의 75% 에 도달했을 때만 카운트를 보인다.
- 입력을 막지 않는다. 사용자가 한도를 넘겨 붙여 넣고 줄일 수 있게 한다.
- 넘으면 '[항목]은 [숫자]자 이하여야 합니다' 처럼 구체적인 오류를 보인다.
- 2017년 저숙련·장애 사용자 포함 17명과 테스트했다. 스크린리더 사용자는 입력을 멈췄을 때 카운트를 듣는다.

### 15. PromptHelper: A Prompt Recommender System for Encouraging Creativity in AI Chatbot Interactions

- 발행처: arXiv (논문)
- 주소: <https://arxiv.org/html/2601.15575v1>
- N=32, 피험자 내 2×2 설계(과제 창작·학술 × PromptHelper 켜짐·꺼짐), 과제당 10분.
- 탐색(Exploration)에 유의한 주효과가 있었다(p=.001, ηp²=.293). 학술 dz=0.60, 창작 dz=0.45.
- 표현력(Expressiveness)은 학술 글쓰기에서만 유의했다(dz=0.57).
- 작업 부하(NASA-TLX)와 사용성은 켜짐·꺼짐 사이에 유의한 차이가 없었다(p>.05).

### 16. Enhancing Discoverability in Enterprise Conversational Systems with Proactive Question Suggestions

- 발행처: arXiv (Adobe, CMU) (논문)
- 주소: <https://arxiv.org/html/2412.10933v1>
- 기업용 AI 어시스턴트 로그에서 다음 질문의 36% 가 세션과 무관, 30% 가 확장 질문, 11% 가 후속 질문이었다.
- 질문 범주를 '확장'과 '후속' 두 가지로 나눠 제안을 만들었다.
- 평가자 10명이 실제 상호작용 250건을 비교했다. 발견성에서 개선안 33.4% 대 기준안 23.2% 로 차이가 가장 컸다. 유용성은 35.4% 대 27.8% 였다.
- 실제 클릭률이나 기능 채택 같은 운영 지표는 향후 과제로 남겼다.

### 17. Message Queue

- 발행처: Open WebUI (제품 문서)
- 주소: <https://docs.openwebui.com/features/chat-conversations/chat-features/message-queue>
- 기본값은 큐 모드다. 답을 생성하는 동안에도 후속 메시지를 보낼 수 있다.
- 대기 중인 메시지는 입력창 위 작은 띠에 쌓이고 입력창은 계속 비어 있어 더 쓸 수 있다.
- 항목마다 지금 보내기(현재 생성을 멈추고 즉시 전송), 수정(입력창으로 되돌림), 삭제가 있다.
- 설정에서 큐를 끄면 새 메시지를 보내는 순간 현재 생성을 멈추고 바로 보낸다.

### 18. Feature Request: Add Message Queue to Chat Mode

- 발행처: OpenAI Developer Community (사례)
- 주소: <https://community.openai.com/t/feature-request-add-message-queue-to-chat-mode/1392884>
- 사용자가 'Work and Codex already support queuing messages while a response or task is still running, but regular Chat does not.' 라며 일반 Chat 에도 큐를 요청한다.
- 대기 메시지를 순서대로 처리하고 처리 전에 수정·삭제할 수 있기를 원한다.
- OpenAI 는 2026년 9월 8일 데스크톱의 'wait-for-next-run' 설정을 안내하고 요청을 전달하겠다고 답했다.

### 19. Frustrating Design Patterns: Disabled Buttons

- 발행처: Smashing Magazine (글)
- 주소: <https://www.smashingmagazine.com/2021/08/frustrating-design-patterns-disabled-buttons/>
- 비활성 버튼은 무엇이 잘못됐는지 설명하지 않는다. 넓은 영역이 비활성이면 사용자는 시스템이 바쁜 줄 알고 기다리다 연타한다.
- disabled 대신 aria-disabled 를 써서 포커스를 잃지 않게 하고, 막힌 이유를 툴팁·힌트로 알리라고 한다.
- 중복 제출 방지는 정당한 용도로 본다. 첫 클릭 뒤 비활성화하고 진행 표시를 보이라고 한다.

### 20. Patterns for accessible webchats

- 발행처: GOV.UK Accessibility blog (사례)
- 주소: <https://accessibility.blog.gov.uk/2016/12/09/patterns-for-accessible-webchats/>
- 메시지 입력칸에 보이는 라벨이 없으면 숨김 라벨을 넣으라고 한다.
- 새 메시지, 상대가 입력 중, 대기 순번 변화 등을 aria-live 로 알리되 알림을 너무 많이 보내지 말라고 한다.
- VoiceOver(Safari)는 현재 낭독을 끊고, NVDA(Firefox)는 줄을 세운다. 여러 보조기술로 시험하라고 한다.
- 입력이 끝난 뒤 메시지 입력칸으로 바로 가는 skiplink 를 권한다.

### 21. CSS field-sizing

- 발행처: Chrome for Developers (Google) (가이드라인)
- 주소: <https://developer.chrome.com/docs/css-ui/css-field-sizing>
- field-sizing: content 를 주면 textarea 가 내용에 맞춰 늘어나고 줄이 넘치면 세로로 자란다.
- 최소 높이를 주지 않으면 줄어들므로 min-block-size: 3.5rlh 같은 시작값을 제시한다.
- 지원 버전 표시는 Chrome·Edge 123, Firefox 152, Safari 26.2 다.

### 22. Prompt Input (AI Elements)

- 발행처: Vercel AI SDK (제품 문서)
- 주소: <https://elements.ai-sdk.dev/components/prompt-input>
- textarea 가 내용에 맞춰 자동으로 높이를 바꾸고 최소·최대 높이를 정할 수 있다.
- Enter 보내기, Shift+Enter 줄바꿈을 기본 단축키로 둔다.
- 보내기 버튼이 status(submitted, streaming, error)에 따라 아이콘을 바꾼다.
- 페이지에 IME 처리에 관한 설명은 없다.

### 23. Chat composer

- 발행처: University of Georgia Online Design System (가이드라인)
- 주소: <https://design.online.uga.edu/components/chat/composer/>
- textarea 는 CSS max-height 까지 내용에 맞춰 자란다.
- Enter 는 제출, Shift+Enter 는 줄바꿈이며 플레이스홀더에 이를 적는다('Enter to send, Shift+Enter for new line').
- 아이콘만 있는 버튼에는 aria-label 을, 입력칸에는 접근 가능한 이름을 주고 :focus-visible 포커스 링을 유지하라고 한다.
- 비활성 상태와 IME 조합은 다루지 않는다.

### 24. Configure suggested prompts for Teams and Copilot

- 발행처: Microsoft Learn (Copilot Studio) (제품 문서)
- 주소: <https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-starter-prompts>
- 새 채팅을 시작하기 전 에이전트 환영 페이지에 최대 10개의 제안 프롬프트를 둘 수 있다.
- 에이전트 설명과 지침을 바탕으로 제안 프롬프트를 자동 생성할 수 있다.
- 대화 중에도 Prompt Gallery 에서 제안을 다시 열 수 있다.

### 25. Conversation starters (Build your first declarative agent)

- 발행처: Microsoft Learn (제품 문서)
- 주소: <https://learn.microsoft.com/en-us/training/modules/copilot-declarative-agents-build-your-first/6-conversation-starters>
- 대화 시작 예시는 사용자가 어떤 질문을 할 수 있는지 빨리 알게 하는 샘플 프롬프트라고 정의한다.
- 제목과 본문으로 정의하고, 선택하면 본문이 메시지 상자에 들어간다(바로 전송하지 않음).
- 최대 6개까지 정의할 수 있다.

### 26. Customizing the starter prompts

- 발행처: IBM watsonx Orchestrate (제품 문서)
- 주소: <https://www.ibm.com/docs/en/SSAVQO/chat/starter_prompt.html>
- 시작 프롬프트는 제목, 선택적 부제, 메시지로 구성한다.
- 사용자가 카드를 누르면 메시지가 자동으로 전송된다.
- 보통 짧고 열린 질문이나 문장이며, 제목은 프롬프트가 하는 일을 분명히 말하라고 한다.

### 27. Interface HomeScreenConfig (Carbon AI Chat)

- 발행처: IBM Carbon AI Chat (제품 문서)
- 주소: <https://web-chat.global.assistant.watson.cloud.ibm.com/carbon-tsdocs/interfaces/HomeScreenConfig.html>
- 홈 화면 설정에 greeting(대화 시작을 권하는 문구)과 starters(버튼으로 보이는 대화 시작 문장)가 있다.
- allow_return 기본값은 true 로, 메시지를 보낸 뒤에도 홈 화면으로 돌아갈 수 있다. false 면 첫 메시지 뒤 홈 화면이 영구히 사라진다.

### 28. Explore the context window

- 발행처: Anthropic (Claude Code Docs) (제품 문서)
- 주소: <https://code.claude.com/docs/en/context-window>
- 맥락 창이 차면 자동 압축(auto-compact)이 돌아 긴 대화가 세션을 끝내지 않게 한다.
- /context 로 범주별 사용량과 최적화 제안을 볼 수 있다.
- 주제가 바뀌면 /clear 로 비우라고 권한다. 오래된 대화가 다음에 필요한 내용을 밀어내고 메시지마다 토큰을 쓰기 때문이다.

### 29. Feature Request: Context window usage indicator with threshold alerts (#28962)

- 발행처: GitHub (anthropics/claude-code) (사례)
- 주소: <https://github.com/anthropics/claude-code/issues/28962>
- 'Context: 47% (94K/200K)' 처럼 항상 보이는 사용량 표시를 제안한다.
- 50% 은약하게, 75% 는 중간, 90% 는 강하게 알리는 3단계 경고와 각 메시지 문구를 제안한다.
- 근거로 조용한 자동 압축이 파일 내용과 앞선 결정을 잃게 만든다는 점을 든다.
- 선례로 Codex 실시간 토큰 수, ChatGPT 메모리 가득 참 표시, Cursor 상태바 토큰 사용량을 든다. 중복 이슈로 닫혔다.

## 찾지 못한 것

근거를 찾지 못한 질문은 다섯 가지입니다. (1) 답을 받는 동안 입력을 막을 때와 열어 둘 때를 비교한 실험이나 측정은 찾지 못했습니다. 제품 관행과 사용자 요청만 있습니다. (2) 자동 높이 입력창의 적정 최대 줄 수에 대한 실험 근거는 찾지 못했습니다. (3) 제안 프롬프트의 최적 개수를 잰 연구는 찾지 못했습니다. Microsoft 는 6개·10개 상한만 두고, NN/g 예시는 4~5개입니다. (4) 한국어 사용자가 Enter 보내기와 Ctrl+Enter 보내기 중 무엇을 선호하는지 잰 자료는 찾지 못했습니다. 한글 IME 고유 동작을 다룬 공식 문서도 찾지 못했습니다. (5) Anthropic·Google 이 채팅 입력의 Enter 동작이나 단축키를 공식 도움말에 적은 페이지는 찾지 못했습니다. 맥락 사용량 표시가 일반 업무 사용자에게 효과가 있는지에 대한 연구도 찾지 못했습니다. 그리고 Chrome 가이드는 Ctrl+Enter 에는 IME 검사가 필요 없다고 하지만 Intercom 은 Ctrl+Enter 에서 마지막 글자 복제 버그를 인정해, 두 출처가 엇갈립니다. 열기에 실패해 sources 에서 뺀 곳은 SAP Fiori AI Prompt Input·AI Onboarding(403), Carbon chatbot usage(404), ACM 'Why Johnny Can't Prompt'(403), Material 3 텍스트 필드(본문 없음)입니다.
