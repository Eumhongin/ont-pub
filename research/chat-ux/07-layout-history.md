# 07. 대화 배치와 긴 답변

AI 채팅 UX 조사의 한 주제다. 조사한 에이전트가 직접 열어 읽었다고 보고한 출처 25건과, 거기서 뽑은 설계 규칙 15개를 적는다.

- 내용은 에이전트가 요약한 것이다. 사람이 원문과 다시 대조하지 않았다.
- 규칙의 근거 수준은 측정(실험이나 측정), 가이드라인(공식 권고), 관행(제품 관행이나 전문가 의견) 셋으로 나눈다.

## 설계 규칙

1. **(가이드라인)** 답변이 시작되면 사용자 질문 띠를 화면 위쪽(이전 내용 약 64px만 보이게)에 고정하고, 답은 그 아래로 흘러 들어오게 한다. 답이 화면을 다 채운 뒤에도 바닥으로 끌어내리지 않는다
   - 이유: NN/g 가이드라인 7은 답 끝으로 자동 스크롤하지 말고 새 메시지 시작을 화면에 두라고 한다. 스트리밍일 때 특히 방해가 된다. ChatGPT·Cursor 사용자 요청과 shadcn 앵커 방식이 같은 방향이다
   - 근거: [nngroup.com](https://www.nngroup.com/articles/ai-chatbots-design-guidelines/), [ui.shadcn.com](https://ui.shadcn.com/docs/components/message-scroller), [community.openai.com](https://community.openai.com/t/feature-request-smarter-auto-scrolling-for-long-chatgpt-responses/1389613), [forum.cursor.com](https://forum.cursor.com/t/top-anchored-reading-for-chat-responses-or-opt-out-of-auto-scroll-to-bottom/162811)
2. **(가이드라인)** 사용자가 바닥에서 60~150px 이상 위로 올리면 자동 따라가기를 즉시 끄고 위치를 유지한다. 새 질문을 보낼 때 이 상태를 초기화한다
   - 이유: MUI 기본 버퍼 150px, Smashing 60px 기준. 플래그를 초기화하지 않으면 이전 스크롤이 다음 답의 자동 스크롤을 조용히 끈다. Cloudscape도 읽거나 복사 중인 사용자를 끌고 가지 말라고 한다
   - 근거: [mui.com](https://mui.com/x/react-chat/behavior/scrolling/), [smashingmagazine.com](https://smashingmagazine.com/2026/05/designing-stable-interfaces-streaming-content/), [cloudscape.design](https://cloudscape.design/patterns/genai/generative-AI-chat/), [github.com](https://github.com/anthropics/claude-code/issues/34673)
3. **(관행)** 위로 올라간 상태에서 답이 계속 들어오면 입력창 바로 위 가운데에 '맨 아래로' 원형 버튼을 띄우고, 받는 중이면 '새 답변 이어지는 중' 같은 상태를 함께 보인다. 바닥에 닿으면 숨긴다
   - 이유: MUI·Vercel AI Elements·Telerik 모두 바닥이 아닐 때만 버튼을 보이고, MUI는 떠난 뒤 추가 메시지 수를 배지와 aria-label에 넣는다
   - 근거: [mui.com](https://mui.com/x/react-chat/behavior/scrolling/), [elements.ai-sdk.dev](https://elements.ai-sdk.dev/components/conversation), [telerik.com](https://www.telerik.com/aspnet-core-ui/documentation/html-helpers/conversational-ui/chat/autoscroll-threshold)
4. **(가이드라인)** 답변 본문 폭을 약 40~45 한글 글자(대략 680~720px, 16px 기준)로 제한하고, 행간 1.5 이상, 문단 간격을 행간보다 넓게 준다. 넓은 화면에서도 본문을 늘리지 않는다
   - 이유: WCAG 1.4.8은 CJK 40자 이하, 행간 1.5배, 문단 간격 1.5배를 제시한다. Baymard는 100자 이상 줄에서 피로를 관찰했다. Cloudscape는 큰 화면에서 폭을 제한하라고 한다
   - 근거: [w3.org](https://www.w3.org/WAI/WCAG22/Understanding/visual-presentation.html), [baymard.com](https://baymard.com/blog/line-length-readability), [cloudscape.design](https://cloudscape.design/patterns/genai/generative-AI-chat/)
5. **(가이드라인)** 현재 배치(사용자는 연한 띠, 답변은 말풍선 없는 본문)를 유지하되 사용자 띠는 오른쪽 정렬이나 고정 라벨로 작성자를 분명히 한다. 좁은 화면에서는 전체 폭을 쓴다
   - 이유: Cloudscape는 전용 대화 화면에서 사용자 끝쪽·AI 시작쪽 정렬, 좁은 패널에서는 한쪽 정렬 후 이름으로 구분하라고 한다. Anvil도 사용자만 말풍선, 에이전트는 유동 레이아웃이다
   - 근거: [cloudscape.design](https://cloudscape.design/patterns/genai/generative-AI-chat/), [anvil.servicetitan.com](https://anvil.servicetitan.com/docs/kits/ai-kit/patterns/chat-layout), [mui.com](https://mui.com/x/react-chat/basics/variants-and-density/)
6. **(측정)** 긴 답은 첫 문단에 결론 한두 문장, 이어서 소제목·목록으로 나누고 문단은 2~3문장 이하로 한다. 근거 상세는 '근거 보기'처럼 내용을 알리는 라벨로 같은 자리에서 펼치게 하고 접기는 2단계까지만 쓴다
   - 이유: NN/g는 서식 없는 긴 스트리밍 답이 과부하를 키웠고 불릿으로 나눈 긴 답은 거부감이 없었다고 보고한다. 첫 화면에 시청 시간 57%가 몰린다. 점진적 공개는 2단계가 한계다
   - 근거: [nngroup.com](https://nngroup.com/articles/less-chat-more-answer), [nngroup.com](https://www.nngroup.com/articles/scrolling-and-attention/), [nngroup.com](https://www.nngroup.com/articles/progressive-disclosure/), [nngroup.com](https://www.nngroup.com/articles/ai-chatbots-design-guidelines/)
7. **(측정)** 서식을 늘리는 것으로 품질을 대신하지 않는다. 답 길이를 먼저 줄이고, 목록·굵게는 훑기에 필요한 곳에만 쓴다
   - 이유: LMSYS 분석에서 길이(0.249)가 사람 선호를 가장 크게 움직였고 서식은 그보다 작았다. 길이와 서식이 실제 질과 무관하게 선호를 올릴 수 있다
   - 근거: [lmsys.org](https://lmsys.org/blog/2024-08-28-style-control/)
8. **(관행)** 첫 메시지인 '검토 결과'를 대화 위쪽 요약 카드로 두고, 아래로 스크롤하면 한 줄짜리 고정 바(결론 한 줄 + '펼치기')로 접는다. 고정 요소 합계는 화면 높이의 10% 이하로 하고 위로 스크롤하면 다시 보이게 한다
   - 이유: 긴 대화에서 원래 요청·맥락이 화면 밖으로 밀려 위아래 스크롤이 생긴다(Wroblewski, arXiv 2605.15848). 고정 내비게이션은 22% 빨랐고, 경험칙은 고정 요소 10% 이하다
   - 근거: [goodreads.com](https://www.goodreads.com/author_blog_posts/26179329-an-alternative-chat-ui-layout?tab=book), [arxiv.org](https://arxiv.org/html/2605.15848), [uxtigers.com](https://www.uxtigers.com/post/ux-roundup-20260907)
9. **(가이드라인)** 답변의 '검토 결과에서 답함' 근거 줄을 클릭하면 요약 카드의 해당 항목으로 이동·강조한다. 검토 결과 항목에 번호를 붙여 사용자가 '3번 항목'처럼 가리킬 수 있게 한다
   - 이유: NN/g는 이전 결과를 찾느라 모든 참가자가 스크롤 마찰을 겪었고 단계·문단 번호를 임시 해법으로 권한다. Siemens iX는 출처를 내용 가까이 보이라고 한다. HAX 12는 이전 맥락을 효율적으로 참조하게 하라고 한다
   - 근거: [nngroup.com](https://www.nngroup.com/articles/accordion-editing-apple-picking/), [ix.siemens.io](https://ix.siemens.io/docs/components/ai-message/guide), [microsoft.com](https://www.microsoft.com/en-us/haxtoolkit/guideline/remember-recent-interactions/)
10. **(측정)** 대화가 길어지면 오른쪽 가장자리에 질문별 점 타임라인(hover 시 질문 첫 줄)을 두어 이전 질문으로 바로 이동하게 한다
   - 이유: arXiv 2605.15848에서 참가자는 타임라인 점 hover로 이전 부분을 찾았고(클릭 132회) 96%가 재방문이 쉬웠다고 답했다. CHI '26 연구는 개요 보기와 점프 수요를 보였다
   - 근거: [arxiv.org](https://arxiv.org/html/2605.15848), [arxiv.org](https://arxiv.org/html/2603.00485)
11. **(가이드라인)** 왼쪽 대화 목록은 첫 질문이나 검토 대상 요약을 제목으로 쓰고 오늘·어제·지난 7일·월 단위로 묶는다. 위에 검색(Ctrl/Cmd+K)을 두고 제목과 본문을 모두 찾게 한다
   - 이유: Cloudscape는 의미 있는 제목과 상대 날짜 그룹을 권한다. ChatGPT는 Cmd/Ctrl+K로 제목·메시지를 검색한다
   - 근거: [cloudscape.design](https://cloudscape.design/patterns/genai/history), [help.openai.com](https://help.openai.com/en/articles/10056348-how-do-i-search-my-chat-history-in-chatgpt)
12. **(가이드라인)** 답변 아래 액션(복사, 다시 답하기 등)은 답이 끝난 뒤에만 보이고 4개 이하로, hover 없이도 보이게 한다
   - 이유: Anvil은 툴바를 완료 후에만 보인다. Siemens iX는 최대 4개, Cloudscape는 약 5개 이하이며 hover에 의존하지 말라고 한다
   - 근거: [anvil.servicetitan.com](https://anvil.servicetitan.com/docs/kits/ai-kit/patterns/chat-layout), [ix.siemens.io](https://ix.siemens.io/docs/components/ai-message/guide), [cloudscape.design](https://cloudscape.design/patterns/genai/generative-AI-chat/)
13. **(가이드라인)** 멈추기(Esc) 시 커서를 지우고 '응답 중지됨' 표시와 '다시 시도' 버튼으로 바꾸며 포커스를 그 버튼으로 옮긴다. prefers-reduced-motion이면 글자 애니메이션과 커서 깜빡임을 끈다
   - 이유: Smashing Magazine의 스트리밍 안정화 권고. Apple HIG는 결과 가까이에 다시 시도·실행 취소를 두라고 한다
   - 근거: [smashingmagazine.com](https://smashingmagazine.com/2026/05/designing-stable-interfaces-streaming-content/), [developer.apple.com](https://developer.apple.com/design/human-interface-guidelines/generative-ai)
14. **(가이드라인)** 입력창은 화면 아래에 고정하고 메시지 영역만 스크롤한다. 스트리밍 시작·완료는 화면에 안 보이는 role=status 영역으로 알린다
   - 이유: Cloudscape는 입력창 고정과 숨긴 live region을, MUI는 스트리밍 시작·완료 알림을 둔다
   - 근거: [cloudscape.design](https://cloudscape.design/patterns/genai/generative-AI-chat/), [mui.com](https://mui.com/x/react-chat/behavior/scrolling/)
15. **(관행)** 이전 대화를 위에서 불러올 때 보던 메시지 위치를 고정해 화면이 튀지 않게 한다
   - 이유: MUI와 shadcn 모두 앞에 기록을 붙일 때 스크롤 위치를 유지한다
   - 근거: [mui.com](https://mui.com/x/react-chat/behavior/scrolling/), [ui.shadcn.com](https://ui.shadcn.com/docs/components/message-scroller)

## 출처

### 1. Less Chat, More Answer (Nielsen Norman Group)

- 발행처: Nielsen Norman Group (사용성 연구)
- 주소: <https://nngroup.com/articles/less-chat-more-answer>
- Ask MISSI의 답변이 채팅 뷰포트 전체를 채웠고 서식이 없어 참가자가 더 대화하지 않으려 했다
- 스트리밍으로 긴 답을 보여주면 과부하감이 커진다. 특히 이미 빽빽한 답일 때 그렇다
- 채팅 창은 웹 페이지보다 훨씬 작아 짧은 문단도 텍스트 벽처럼 보인다
- 문단은 2~3문장 이하. 긴 답이 필요하면 목록, 굵게, 제목, 여백을 쓰라. Williams Sonoma의 긴 답은 불릿 덕분에 거부감이 없었다

### 2. Accordion Editing and Apple Picking (Nielsen Norman Group)

- 발행처: Nielsen Norman Group (사용성 연구)
- 주소: <https://www.nngroup.com/articles/accordion-editing-apple-picking/>
- 반복 작업 시 채팅 창에 텍스트가 쌓여 사용자가 '끝없이 스크롤'하며 이전 결과를 찾는다. 모든 참가자에게서 관찰된 큰 마찰 지점이다
- 한 참가자는 재사용할 문구 하나를 찾으려 두 번 위로 스크롤했다
- 권고: 답변을 구획화해 부분별로 편집·펼치기 가능하게, 단계와 문단에 번호를 붙여 참조하기 쉽게

### 3. Scrolling and Attention (Nielsen Norman Group)

- 발행처: Nielsen Norman Group (사용성 연구)
- 주소: <https://www.nngroup.com/articles/scrolling-and-attention/>
- 2018년 시선 추적, 참가자 120명, 고정점 13만 개 이상, 1920x1080 화면
- 첫 화면에 시청 시간의 57%, 두 번째 화면 17%, 첫 두 화면 합계 74%
- 2010년에는 첫 화면이 80%였다

### 4. Progressive Disclosure (Nielsen Norman Group)

- 발행처: Nielsen Norman Group (가이드라인)
- 주소: <https://www.nngroup.com/articles/progressive-disclosure/>
- 처음에는 자주 필요한 것만 보이고 나머지는 요청 시 보인다
- 단계는 2단계가 실질적 한계. 그 이상이면 사용자가 길을 잃는다
- 펼치기 버튼 라벨은 다음에 무엇이 나올지 알 수 있게 정보 냄새를 강하게 준다

### 5. Line Length Readability (Baymard Institute)

- 발행처: Baymard Institute (사용성 연구)
- 주소: <https://baymard.com/blog/line-length-readability>
- 본문 한 줄은 공백 포함 50~75자 권장
- WCAG 1.4.8 기준 80자 이하, 한중일(CJK) 문자는 40자 이하
- 100자 이상 줄에서 사용자가 피로해졌다. 긴 텍스트 블록을 보고 바로 페이지를 떠난 사용자도 있었다
- CSS로 max-width 약 70ch 또는 34em 사용, 폰트에 맞게 조정. 행간 1.5em, 문단 간격 2em

### 6. Understanding Success Criterion 1.4.8: Visual Presentation

- 발행처: W3C WAI (가이드라인)
- 주소: <https://www.w3.org/WAI/WCAG22/Understanding/visual-presentation.html>
- 너비는 80자 이하, CJK는 40자 이하
- 문단 안 행간은 최소 1.5배, 문단 간격은 행간의 1.5배 이상
- 200% 확대 시 한 줄을 읽으려 가로 스크롤이 필요하면 안 된다

### 7. Generative AI conversational history (Cloudscape Design System)

- 발행처: AWS Cloudscape (가이드라인)
- 주소: <https://cloudscape.design/patterns/genai/history>
- 대화 제목은 일반 라벨이 아니라 첫 사용자 메시지나 AI 요약 같은 의미 있는 식별자로
- 최근 항목은 오늘·어제·지난 7일 같은 상대 라벨로 묶고, 오래된 항목은 절대 날짜로
- 전체 타임스탬프는 툴팁으로, 처음 생성된 현지 시각을 표시
- 항목별 삭제·공유 제공, 동의 없는 자동 삭제 금지

### 8. Scrolling (MUI X Chat)

- 발행처: MUI (제품 문서)
- 주소: <https://mui.com/x/react-chat/behavior/scrolling/>
- 자동 스크롤 버퍼 기본값 150px. 바닥에서 그 이상 멀어지면 자동 스크롤을 멈추고 다시 들어오면 재개
- 사용자가 메시지를 보낼 때는 항상 바닥으로 스크롤
- 바닥에서 벗어나면 맨 아래로 버튼이 나타나고, 떠난 뒤 추가된 메시지 수를 배지로 표시하며 aria-label에도 넣는다
- 위쪽 끝에서 이전 기록을 불러올 때 위치를 유지해 화면이 튀지 않게 한다
- 스트리밍 시작과 완료를 role=status 숨김 영역으로 알린다

### 9. Variants and density (MUI X Chat)

- 발행처: MUI (제품 문서)
- 주소: <https://mui.com/x/react-chat/basics/variants-and-density/>
- 기본(말풍선) 변형은 AI 어시스턴트, 고객지원, 에이전트 작업에 권장
- 말풍선 없는 compact 변형은 팀 메신저, 다자 채팅에 권장
- 간격 밀도는 compact, standard, comfortable 세 단계로 변형과 독립적으로 조절

### 10. Message Scroller (shadcn/ui)

- 발행처: shadcn/ui (제품 문서)
- 주소: <https://ui.shadcn.com/docs/components/message-scroller>
- 사용자 메시지를 앵커로 지정하면 새 턴이 화면 위쪽 근처로 올라가고 이전 항목이 64px(예시값) 정도 살짝 보인다
- 답변은 그 아래로 흘러 들어오며 화면은 고정된다. 답이 화면을 다 채우면 그때부터 바닥 따라가기로 넘어간다
- 휠·터치·키보드·스크롤바로 벗어나면 따라가기를 해제한다
- 이전 기록을 앞에 붙일 때 보던 행을 유지한다(preserveScrollOnPrepend 기본 켜짐)

### 11. Conversation (AI Elements)

- 발행처: Vercel (제품 문서)
- 주소: <https://elements.ai-sdk.dev/components/conversation>
- 새 메시지가 추가되면 바닥으로 자동 스크롤(StickToBottom)
- 바닥에 있지 않을 때만 스크롤 버튼이 나타난다
- 대화를 Markdown으로 내려받는 ConversationDownload 제공

### 12. AutoScroll Threshold (Telerik UI for ASP.NET Core Chat)

- 발행처: Progress Telerik (제품 문서)
- 주소: <https://www.telerik.com/aspnet-core-ui/documentation/html-helpers/conversational-ui/chat/autoscroll-threshold>
- 사용자가 바닥 영역 안에 있으면 새 메시지를 따라가고, 벗어나면 읽던 위치를 유지하며 맨 아래로 버튼을 보인다
- 임계값은 픽셀(120px) 또는 뷰포트 비율(50%)로 지정

### 13. Feature Request: Smarter Auto-Scrolling for Long ChatGPT Responses

- 발행처: OpenAI Community (사례)
- 주소: <https://community.openai.com/t/feature-request-smarter-auto-scrolling-for-long-chatgpt-responses/1389613>
- 긴 답 생성 중 화면이 계속 따라 내려가 질문과 답의 경계를 놓치고, 끝난 뒤 몇 화면을 올라가야 답의 시작에 닿는다
- 제안: 질문과 답 시작이 보일 때까지만 스크롤하고 멈춤, 나머지는 아래에서 생성, 벗어나면 작은 'Jump to latest' 버튼

### 14. Top-anchored reading for chat responses (or opt-out of auto-scroll to bottom)

- 발행처: Cursor Community Forum (사례)
- 주소: <https://forum.cursor.com/t/top-anchored-reading-for-chat-responses-or-opt-out-of-auto-scroll-to-bottom/162811>
- 긴 답이 바닥으로 따라가 매번 위로 올려 읽어야 한다. 답 시작으로 돌아가는 데 5~10초, 하루에 여러 번
- 선호안: 새 답이 시작되면 그 답의 맨 위에 화면을 고정
- 차선: 바닥에 있을 때만 자동 스크롤, 아니면 '아래에 새 내용' 표시. 답 시작으로 이동하는 버튼·단축키 요청

### 15. Auto-scroll jumps while reviewing earlier messages (anthropics/claude-code #34673)

- 발행처: GitHub (사례)
- 주소: <https://github.com/anthropics/claude-code/issues/34673>
- 위로 올려 이전 메시지를 보는 중 새 메시지가 오면 화면이 튀었다
- 기대 동작: 사용자가 바닥에서 벗어나 있으면 위치 유지, 바닥 근처일 때만 자동 스크롤

### 16. Conversations in Space: Non-Linear LLM Interaction in Everyday Use

- 발행처: arXiv (논문)
- 주소: <https://arxiv.org/html/2605.15848>
- 5일 현장 연구, 참가자 24명, 대화 165개·메시지 1,225개
- 참가자는 대개 하나의 긴 스레드를 썼고 길어질수록 관리가 어려워졌다. '이전 답을 찾기 어렵다'(P8), 형성 연구에서 '시간의 절반을 위로 스크롤'(F3)
- 대화 지도·개요 요구. 타임라인 점에 hover해 이전 부분으로 돌아감, 타임라인 클릭 132회
- 96%가 이전 부분 재방문이 쉽다고 답했지만 채팅은 여전히 주 화면이었고 캔버스는 보완 역할

### 17. "I Need to Find That One Chart": How Data Workers Navigate, Make Sense of, and Communicate Analytical Conversations

- 발행처: arXiv (CHI '26) (논문)
- 주소: <https://arxiv.org/html/2603.00485>
- 참가자 10명. 세션 평균 약 29.5턴으로 긴 답 위주라 스크롤 비용이 컸다
- 10명 모두 시간순으로 훑었고, 6명은 개요 패널, 8명은 중간 수준 탐색기, 7명은 원문 스크롤을 썼다
- 아이콘·태그·차트를 기억 단서로 썼다. 대화 흐름 유지와 관련 구간으로 바로 점프 사이의 긴장이 핵심

### 18. An Alternative Chat UI Layout

- 발행처: Luke Wroblewski (Goodreads 미러) (글)
- 주소: <https://www.goodreads.com/author_blog_posts/26179329-an-alternative-chat-ui-layout?tab=book>
- 좁은 패널에서는 과정이 공간을 채워 작업이 끝날 무렵 원래 요청이 화면 밖으로 나가고, 사용자가 위아래로 스크롤하며 맥락을 되찾는다
- 제안: 지시·추론·도구 호출은 한 칸에 두고 끝나면 요약으로 접고, 결과는 별도 칸에 계속 보이게

### 19. UX Roundup 2026-09-07 (UX Tigers)

- 발행처: UX Tigers (Jakob Nielsen) (글)
- 주소: <https://www.uxtigers.com/post/ux-roundup-20260907>
- 2012년 통제 실험(40명)에서 고정 내비게이션이 22% 빨랐고 40명 중 34명이 선호
- 저자 경험칙: 고정 요소 합계는 뷰포트의 10% 이하. 아래로 스크롤 시 숨고 위로 스크롤 시 돌아오는 부분 고정 헤더
- HistoryPalette 연구: 12명 중 7명이 시간순 보기를 쓰지 않고 위치·주제 정리를 선호. 기록은 의미·공간·필터 기반이어야 한다는 결론

### 20. Does style matter? Disentangling style and substance in Chatbot Arena

- 발행처: LMSYS (사용성 연구)
- 주소: <https://lmsys.org/blog/2024-08-28-style-control/>
- 길이가 지배적 스타일 요인(계수 0.249), 목록 0.031, 제목 0.024, 굵게 0.019(둘 다 통제 시)
- 스타일을 통제하면 순위가 크게 바뀐다(grok-2-mini 6위에서 18위). 관찰 연구라 교란 가능성 있음

### 21. Generative AI (Apple Human Interface Guidelines)

- 발행처: Apple (가이드라인)
- 주소: <https://developer.apple.com/design/human-interface-guidelines/generative-ai>
- 생성 결과 가까이에 편집·실행 취소·다시 시도·조정 컨트롤을 두라
- 생성 중에는 'Processing…' 대신 실제로 하는 일을 구체적으로 알려라
- 문제가 생기면 쉬운 말로 설명하고 다음 행동을 제시하라

### 22. How do I search my chat history in ChatGPT?

- 발행처: OpenAI (제품 문서)
- 주소: <https://help.openai.com/en/articles/10056348-how-do-i-search-my-chat-history-in-chatgpt>
- 사이드바에서 검색, 웹은 Ctrl+K / Cmd+K
- 제목과 메시지 본문의 단어를 찾고 보관된 대화도 검색되지만 삭제된 대화는 안 된다
- 사이드바에 없는 대화도 검색으로 다시 연다. 필터: 전체·채팅·이미지·문서·프로젝트

### 23. AI message (Siemens iX)

- 발행처: Siemens (가이드라인)
- 주소: <https://ix.siemens.io/docs/components/ai-message/guide>
- AI 메시지는 뷰포트 폭에 따라 컨테이너 폭의 45~80%를 쓴다
- 메시지별 액션은 동일하게, 최대 4개(복사, 피드백, 재생성), 은은한 3차 아이콘 버튼
- 파일·내부 데이터에 근거한 답이면 출처를 내용 가까이에 보인다

### 24. Chat layout (ServiceTitan Anvil AI Kit)

- 발행처: ServiceTitan (가이드라인)
- 주소: <https://anvil.servicetitan.com/docs/kits/ai-kit/patterns/chat-layout>
- 사용자 메시지는 말풍선, 에이전트 메시지는 내용에 따라 유동적인 레이아웃
- 예시 컨테이너 폭 48rem(768px)
- 에이전트 툴바는 메시지가 끝난 뒤에만 아래에 나타나고, 이전 메시지 툴바는 비터치 기기에서 hover로 드러난다
- 생각 중 표시는 대화에 하나만. 스트리밍 중에는 들어오는 글 아래에 라벨 없이

### 25. Guideline 12: Remember recent interactions (Microsoft HAX Toolkit)

- 발행처: Microsoft (가이드라인)
- 주소: <https://www.microsoft.com/en-us/haxtoolkit/guideline/remember-recent-interactions/>
- 단기 기억을 유지하고 사용자가 그것을 효율적으로 참조하게 하라
- 이전 교환의 맥락을 이어 경험을 연속적으로 만들라. 입력마다 따로 처리하면 사용자가 좌절한다

## 찾지 못한 것

찾지 못한 것: (1) 한글 본문의 최적 줄 길이를 잰 실험. 2003년 국내 논문(대한산업공학회지, 50자 권고로 검색 결과에 요약됨)은 PDF 본문을 읽지 못해 출처에서 뺐다. 그래서 한글 기준은 WCAG의 CJK 40자 상한만 근거로 남았다. (2) 고정된 첫 메시지나 요약 카드를 실험한 연구. 원래 요청이 화면 밖으로 밀리는 문제 제기와 고정 내비게이션 일반 연구만 찾았다. (3) 모바일 폭에서의 AI 채팅 배치. 키보드가 올라올 때의 동작, 대화 목록을 서랍으로 접는 방식, 말풍선 폭 같은 실험이나 공식 기준을 찾지 못했다. Cloudscape의 '작은 화면은 전체 폭'만 확인했다. (4) 질문을 위에 고정하는 방식과 바닥을 따라가는 방식을 직접 비교한 측정 연구. NN/g 권고와 사용자 요청은 있었지만 수치는 없었다. (5) Google PAIR, Material Design, IBM Carbon 채팅 페이지에서 배치·스크롤 규칙. Carbon 사용법 페이지는 404였고 v10 페이지에는 해당 내용이 없었다.
