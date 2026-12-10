# 01. 기다림과 스트리밍

AI 채팅 UX 조사의 한 주제다. 조사한 에이전트가 직접 열어 읽었다고 보고한 출처 23건과, 거기서 뽑은 설계 규칙 14개를 적는다.

- 내용은 에이전트가 요약한 것이다. 사람이 원문과 다시 대조하지 않았다.
- 규칙의 근거 수준은 측정(실험이나 측정), 가이드라인(공식 권고), 관행(제품 관행이나 전문가 의견) 셋으로 나눈다.

## 설계 규칙

1. **(가이드라인)** '생각하는 중' 표시는 보낸 뒤 약 1초가 지나도 첫 글자가 없을 때만 띄운다. 1초 안에 첫 글자가 오면 바로 스트리밍한다. 보낸 순간에는 사용자 메시지가 대화에 붙는 것으로 접수를 알린다.
   - 이유: 1초 미만 로딩 표시는 깜빡이고 거슬린다. 1초를 넘으면 일하고 있다는 표시가 필요하다.
   - 근거: [cloudscape.design](https://cloudscape.design/patterns/genai/genai-loading-states/), [nngroup.com](https://www.nngroup.com/articles/response-times-3-important-limits/), [nngroup.com](https://www.nngroup.com/articles/skeleton-screens/)
2. **(가이드라인)** 3단계 진행 목록의 단계명은 실제 작업을 '동사+대상'으로 쓴다(예: '검토 결과에서 관련 대목 찾기', '답변 쓰기'). '생각하는 중…'처럼 내용 없는 정적 문구만 두지 않고 말줄임표를 붙이지 않는다.
   - 이유: 정적 'Loading' 문구는 정보가 부족하다. 실제 진행을 보이라는 권고가 여러 곳에 있고, 작업량을 모르면 처리 항목 이름을 보이는 것이 도는 아이콘보다 낫다.
   - 근거: [nngroup.com](https://www.nngroup.com/articles/progress-indicators/), [cloudscape.design](https://cloudscape.design/patterns/genai/genai-loading-states/), [developers.openai.com](https://developers.openai.com/api/docs/guides/latency-optimization), [nngroup.com](https://www.nngroup.com/articles/response-times-3-important-limits/)
3. **(측정)** 생각 단계 문구는 실제로 하는 일과 답의 깊이에 맞춘다. '3라운드 토론 전체를 다시 분석' 같은 과장 문구를 쓰지 않는다.
   - 이유: 생각 표시가 답보다 깊이를 약속하면 기대 위반과 실망이 생겼다. 전문성 중심 생각 표시는 신뢰 점수를 61.72에서 71.62로 올렸고, 생각 표시가 없으면 성의 없다는 평을 받았다.
   - 근거: [arxiv.org](https://arxiv.org/html/2601.16720v1)
4. **(가이드라인)** '생각하는 중 · N초' 경과 시간은 1초 단위로만 갱신하고 10초를 넘으면 '2/3단계' 같은 단계 수를 함께 보인다. 10초 넘는 대기에서는 멈추기 버튼이 보이는지 다시 확인한다.
   - 이유: 2~10초에는 작게 바뀌는 카운터로 충분하되 빠른 변화는 산만하다. 10초는 주의 한계이며 그 이상은 진행 정도와 중단 수단이 필요하다.
   - 근거: [nngroup.com](https://www.nngroup.com/articles/response-times-3-important-limits/), [nngroup.com](https://www.nngroup.com/articles/progress-indicators/)
5. **(가이드라인)** 답변 자리에 스켈레톤(회색 줄 자리 표시)을 쓰지 않는다. 지금처럼 단계 목록과 작은 도는 원을 유지한다.
   - 이유: 스켈레톤은 구조를 아는 페이지 전체 로딩용이다. 채팅 답은 길이와 구조를 미리 모르며, 구조를 못 보여 주는 스켈레톤은 오래 기다리면 고장으로 오해받는다.
   - 근거: [nngroup.com](https://www.nngroup.com/articles/skeleton-screens/)
6. **(측정)** 스트리밍 글자는 일부러 느리게 흘리지 않고 받은 대로 붙이되, 화면 갱신은 약 50ms 단위로 묶어 그린다. 끝에 깜빡이는 커서는 스트리밍이 끝나면 즉시 없앤다.
   - 이유: 읽는 속도보다 빠른 전달은 경험을 더 올리지 않지만, 영어 기준 편안한 속도 99백분위는 어려운 글 11.97 WPS, 쉬운 글 21.20 WPS로 높다. 갱신 빈도는 throttle로 줄일 수 있다. 5초 넘게 깜빡이는 요소는 WCAG 2.2.2 대상이다.
   - 근거: [arxiv.org](https://arxiv.org/html/2504.17999v2), [arxiv.org](https://arxiv.org/abs/2404.16283), [ai-sdk.dev](https://ai-sdk.dev/docs/ai-sdk-ui/chatbot), [w3.org](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html)
7. **(가이드라인)** 스트리밍 중 화면을 답 끝으로 자동 스크롤하지 않는다. 새 답의 시작이 화면 위쪽에 오도록 한 번만 맞추고, 사용자가 스크롤하면 그 위치를 존중한다. 아래에 '최신으로' 버튼을 둔다.
   - 이유: MISSI 챗봇은 끝으로 자동 스크롤해 멈출 때까지 읽을 수 없게 만들었다. 사용자가 이전 메시지를 보는 중이면 자동 스크롤하지 말라는 가이드도 있다.
   - 근거: [nngroup.com](https://www.nngroup.com/articles/ai-chatbots-design-guidelines/), [cloudscape.design](https://cloudscape.design/patterns/genai/generative-AI-chat/)
8. **(가이드라인)** 멈추기는 '생각하는 중' 단계부터 활성화하고 확인창 없이 즉시 멈춘다. 멈춘 답은 지우지 않고 아래에 '답변을 멈췄습니다'를 남기며, 서버 SSE도 abort 신호로 실제로 끊는다.
   - 이유: 멈추기에 마찰을 두지 말라고 한다. Vercel은 submitted와 streaming 둘 다에서 멈추기를 허용하고, Carbon은 멈춘 응답에 'Response stopped'를 표시하며 클릭만으로는 서버 스트림이 멈추지 않는다고 밝힌다.
   - 근거: [cloudscape.design](https://cloudscape.design/patterns/genai/response-regeneration), [ai-sdk.dev](https://ai-sdk.dev/docs/ai-sdk-ui/chatbot), [chat.carbondesignsystem.com](https://chat.carbondesignsystem.com/tag/latest/docs/documents/Server_communication.html), [microsoft.com](https://www.microsoft.com/en-us/haxtoolkit/library/)
9. **(관행)** '다시 생성' 아이콘 버튼은 완료·멈춤·오류 상태의 답 아래 버튼 그룹에만 두고 스트리밍 중에는 숨긴다. 다시 만든 답은 이전 답을 버리지 않고 '1/2' 넘김으로 보존한다.
   - 이유: 다시 생성은 ready 또는 error 상태에서만 활성화하고 멈춘 직후에도 가능하다. 덮어쓰면서 이전 버전을 복구할 수 없게 하는 것은 안티패턴이다.
   - 근거: [cloudscape.design](https://cloudscape.design/patterns/genai/response-regeneration), [shapeof.ai](https://www.shapeof.ai/patterns/regenerate), [ai-sdk.dev](https://ai-sdk.dev/docs/ai-sdk-ui/chatbot)
10. **(관행)** '검토를 다시 돌릴까요' 선택지는 덮어쓰는지 새 검토를 만드는지 버튼 문구에 밝힌다(예: '새 검토 돌리기 · 기존 결과는 남음'). 실행하면 대화를 막지 않는 백그라운드 작업으로 돌리고 끝나면 알린다.
   - 이유: 다시 생성이 덮어쓰는지 숨기면 데이터 손실과 혼란이 생긴다. 나중에 돌아와도 되는 긴 작업은 비동기로 처리하라는 권고가 있다.
   - 근거: [shapeof.ai](https://www.shapeof.ai/patterns/regenerate), [developers.openai.com](https://developers.openai.com/api/docs/guides/latency-optimization), [jakobnielsenphd.substack.com](https://jakobnielsenphd.substack.com/p/the-need-for-speed-in-ai)
11. **(관행)** 오류나 시간 초과는 일반 문구('답변을 받지 못했습니다')와 '다시 시도' 버튼으로 보이고 서버 세부 정보는 숨긴다. 자동 재시도를 했다면 그 사실을 표시한다.
   - 이유: 일반 오류 문구와 Retry 버튼, 복구 동작이 있는 오류 알림을 권하며, 조용한 자동 재시도는 안티패턴이다.
   - 근거: [ai-sdk.dev](https://ai-sdk.dev/docs/ai-sdk-ui/chatbot), [cloudscape.design](https://cloudscape.design/patterns/genai/generative-AI-chat/), [shapeof.ai](https://www.shapeof.ai/patterns/regenerate), [chat.carbondesignsystem.com](https://chat.carbondesignsystem.com/tag/latest/docs/documents/Server_communication.html)
12. **(가이드라인)** '생각하는 중' 시작과 답변 완료는 role=status 로 한 번씩 알리고, 스트리밍 글자를 한 글자씩 낭독시키지 않는다. 완료 뒤 '답변 완료' 같은 보이지 않는 상태 메시지를 낸다.
   - 이유: 상태 메시지는 포커스 이동 없이 보조기술이 읽을 수 있어야 하며, 바쁨 표시가 사라진 것을 스크린 리더 사용자는 모를 수 있다.
   - 근거: [w3.org](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html), [cloudscape.design](https://cloudscape.design/patterns/genai/generative-AI-chat/)
13. **(측정)** 응답을 일부러 늦추지는 않되, 2초 안팎의 빠른 답을 숨기려 하지도 않는다. 대신 근거 줄('검토 결과에서 답함')로 숙고의 근거를 보인다. 첫 글자 목표는 p95 기준 약 4초 안으로 잡는다.
   - 이유: 첫 토큰 2초 조건은 9초보다 덜 사려 깊고 덜 유용하다고 평가됐으나 신뢰와 작업부하에는 차이가 없었고, 아주 긴 대기는 좌절로 바뀌었다. VR 실험에서는 4초를 넘는 지연이 경험을 해쳤다.
   - 근거: [arxiv.org](https://arxiv.org/html/2604.06183), [arxiv.org](https://arxiv.org/html/2507.22352v1), [developers.openai.com](https://developers.openai.com/api/docs/guides/latency-optimization)
14. **(관행)** 답변은 핵심 결론을 첫 문단에 두고 문단을 2~3문장으로 끊는다. 세부는 후속 선택지나 제자리 펼치기로 넘긴다.
   - 이유: 스트리밍은 이미 빽빽한 답의 과부하를 키우며, 사용자는 첫 문장만 읽고 멈추기도 했다.
   - 근거: [nngroup.com](https://www.nngroup.com/articles/less-chat-more-answer/), [nngroup.com](https://www.nngroup.com/articles/ai-chatbots-design-guidelines/)

## 출처

### 1. Response Times: The 3 Important Limits

- 발행처: Nielsen Norman Group (사용성 연구)
- 주소: <https://www.nngroup.com/articles/response-times-3-important-limits/>
- 0.1초 안이면 즉시 반응한다고 느끼므로 결과만 보여 주면 된다.
- 1초는 생각의 흐름이 끊기지 않는 한계다. 1초를 넘으면 컴퓨터가 일하고 있다는 표시를 보여야 한다.
- 10초는 주의를 붙잡아 둘 수 있는 한계다. 더 긴 작업에는 진행률 표시와 명확한 중단 방법이 필요하다.
- 2~10초 작업에는 전체 진행률 표시가 과할 수 있으며, 바쁨 표시와 작게 바뀌는 카운터로 충분하다. 너무 빠르게 바뀌어 산만하게 하지 말라고 한다.
- 전체 작업량을 모르면 처리 중인 항목 이름을 하나씩 보여 주는 식으로 절대량 진행을 보이라고 한다. 도는 아이콘은 최후 수단이다.

### 2. Progress Indicators Make a Slow System Less Insufferable

- 발행처: Nielsen Norman Group (사용성 연구)
- 주소: <https://www.nngroup.com/articles/progress-indicators/>
- 약 1초 넘는 작업에는 어떤 형태든 진행 표시를 보인다.
- 반복 애니메이션(스피너)은 2~10초 작업에만 쓴다. 1초 미만에는 산만하고, 10초 초과에는 사용자가 시스템이 아직 일하는지 알 수 없어 조급해진다.
- 10초 이상 작업에는 진행률 표시를 쓰고, 긴 작업에는 멈출 수 있는 선택지를 준다.
- 'Loading…' 같은 정적 문구는 정보가 부족하므로 바꿔야 한다.
- 네브래스카-링컨 대학 연구에서 반복 진행 막대를 본 사용자는 표시가 없는 사용자보다 만족도가 높았고 약 3배 더 오래 기다렸다.

### 3. Skeleton Screens 101

- 발행처: Nielsen Norman Group (사용성 연구)
- 주소: <https://www.nngroup.com/articles/skeleton-screens/>
- 1초 미만에는 스켈레톤도 스피너도 필요 없다.
- 10초까지는 스피너가 맞고, 스켈레톤도 쓸 수 있지만 10초 미만으로 제한한다. 10초를 넘으면 시간 추정이 있는 진행 막대를 강하게 권한다.
- 스켈레톤은 페이지 전체 로딩에 맞고, 스피너는 영상·카드 같은 모듈 하나에 맞으며, 진행 막대는 다운로드·변환 같은 과정형 작업에 맞다.
- 헤더·푸터만 그린 프레임형 스켈레톤은 구조를 알려 주지 못해 오래 기다리면 고장으로 오해받는다.

### 4. Generative AI loading states

- 발행처: AWS Cloudscape Design System (가이드라인)
- 주소: <https://cloudscape.design/patterns/genai/genai-loading-states/>
- 로딩을 처리(Processing, 출력 없음)와 생성(Generation, 스트리밍 시작) 두 단계로 나눈다.
- 1초 미만에는 로딩 상태를 보이지 않는다. 화면이 깜빡이고 거슬린다고 한다.
- 모델이 빠르게 스트리밍하면 로딩 문구를 건너뛰고 바로 스트리밍한다.
- 생성 중에도 로딩 아바타를 계속 보여 전체 상태를 알린다. 스트리밍이 느려질 때 특히 필요하다.
- 로딩 문구 형식은 '[Generating/Loading] [구체적 대상]'이며 끝 문장부호와 말줄임표를 쓰지 않는다. 새 콘텐츠는 generating, 기존 데이터는 loading/fetching을 쓴다.
- 목록·표·코드 블록이 들어올 자리에는 로딩 막대와 옆 문구를 보인다. 로딩 표시에는 항상 보이는 문구를 짝지운다.

### 5. Response regeneration

- 발행처: AWS Cloudscape Design System (가이드라인)
- 주소: <https://cloudscape.design/patterns/genai/response-regeneration>
- 프롬프트를 보내면 보내기 버튼이 멈추기 버튼으로 바뀐다.
- '멈추기에 추가 마찰을 두지 않는다. 사용자는 생성을 즉시 멈출 수 있어야 한다.' 멈추면 원치 않는 응답에 토큰을 쓰지 않게 된다.
- 다시 생성 버튼은 각 응답 아래 버튼 그룹에 새로고침 아이콘 버튼으로 일관되게 둔다.
- 멈춘 응답과 완료된 응답 모두 다시 생성할 수 있고, 멈춘 직후 바로 다시 생성이 가능하다.
- 다시 생성하면 원래 응답을 대체하고, 그 뒤의 메시지는 대화 일관성을 위해 지운다. 'try again'이라고 타이핑하는 것은 다시 생성이 아니라 새 프롬프트로 본다.

### 6. Generative AI chat

- 발행처: AWS Cloudscape Design System (가이드라인)
- 주소: <https://cloudscape.design/patterns/genai/generative-AI-chat/>
- 입력이 접수되어 처리 중임을 알리는 로딩 상태를 보인다.
- 응답이 실패하면 다시 시도 같은 복구 동작이 있는 오류 알림을 보인다.
- 입력창은 고정하고 메시지 목록만 스크롤시켜 입력창이 항상 닿게 한다.
- 사용자가 이전 메시지를 스크롤·읽기·복사하는 중이면 새 메시지로 자동 스크롤하지 않는다.
- 새 메시지는 시각적으로 숨긴 LiveRegion으로 스크린 리더에 알린다.

### 7. The Impact of Response Latency and Task Type on Human-LLM Interaction and Perception

- 발행처: arXiv (논문)
- 주소: <https://arxiv.org/html/2604.06183>
- 첫 토큰까지 시간을 2초·9초·20초로 나눈 피험자 간 실험이며 최종 분석 인원은 240명(Prolific)이다. 첫 토큰 뒤 초당 25토큰(40ms 간격)으로 흘렸다.
- 사려 깊음 점수는 2초(M=5.76)가 9초(6.09)와 20초(6.11)보다 낮았다(F(2,234)=5.12, p=.007). 유용성은 9초(6.44)가 2초(6.19)보다 높았다.
- 신뢰도와 NASA-TLX 작업부하에는 지연 효과가 없었고, 프롬프트 제출 횟수도 지연의 영향을 받지 않았다.
- 지연을 알아챈 비율은 2초 약 26.6%, 9초 66.3%, 20초 81.5%였다. 사용자는 대체로 지연을 AI의 숙고로 해석했으나 아주 긴 대기는 좌절이나 신뢰성 의심으로 바뀌었다.
- 저자들은 '분석 중' 같은 가벼운 상태 문구로 대기를 정상화하고, 아주 긴 지연은 줄이고, 의도적 지연이면 투명하게 밝히라고 제안한다.

### 8. Streaming, Fast and Slow: Cognitive Load-Aware Streaming for Efficient LLM Serving

- 발행처: arXiv (논문)
- 주소: <https://arxiv.org/html/2504.17999v2>
- 예비 연구 79명, 본 크라우드소싱 200명(Prolific)으로 사람이 편하게 읽는 스트리밍 속도를 '더 빠르게/느리게' 선택 방식으로 측정했다.
- 편안한 읽기 속도의 99백분위는 쉬운 동화 21.20 WPS(초당 단어), 대학 수준 경제 설명 11.97 WPS였다. 어려운 글일수록 편안한 속도가 유의하게 낮았다(t(78)=11.81, p<0.001).
- 사용자 95%를 만족시키는 균일 속도는 13.16 WPS, 90%는 10.62 WPS, 80%는 8.10 WPS였다.
- 내용의 인지 부하에 맞춰 속도를 조절하면 읽기 속도 이상을 유지하면서 계산 자원을 최대 63.14% 줄일 수 있었다. 읽는 속도보다 빠른 전달은 경험을 더 올리지 않는다는 전제다.

### 9. Andes: Defining and Enhancing Quality-of-Experience in LLM-Based Text Streaming Services

- 발행처: arXiv (논문)
- 주소: <https://arxiv.org/abs/2404.16283>
- 사용자 경험 목표를 '첫 토큰은 빨리, 이후 토큰은 매끄럽고 소화 가능한 속도로'로 정의한다.
- 기존 LLM 서빙 시스템이 최적화하는 지표가 사용자 경험과 항상 맞지 않는다고 지적한다.
- 같은 GPU 자원에서 평균 QoE를 최대 4.7배 높이거나, 같은 QoE에서 GPU 자원을 최대 61% 아낄 수 있었다(초록 기준).

### 10. Mitigating Response Delays in Free-Form Conversations with LLM-powered Intelligent Virtual Agents

- 발행처: arXiv (논문)
- 주소: <https://arxiv.org/html/2507.22352v1>
- 54명 피험자 내 VR 실험으로 지연 1.5초·4.0초·6.5초와 채움 방식(없음, 도는 아이콘+효과음, 생각하는 몸짓+말 채움)을 비교했다.
- 지연은 모든 수준 비교에서 체감 응답 시간을 유의하게 나쁘게 했고, 참여·인상·유능함·재사용 의향은 주로 1.5초 대 6.5초에서 떨어졌다.
- 자연스러운 채움은 4초·6.5초 지연에서 체감 응답 시간을 유의하게 개선했으나, 도는 아이콘 같은 인공 채움은 아무 표시 없음과 차이가 없었다.
- 저자들은 4초를 넘는 지연이 경험을 해친다고 보고 4초 미만을 권한다. 참여자 64.81%가 자연스러운 채움을 1순위로 골랐다.

### 11. Watching AI Think: User Perceptions of Visible Thinking in Chatbots

- 발행처: arXiv (논문)
- 주소: <https://arxiv.org/html/2601.16720v1>
- 234명 대상 실험으로 5초간 '생각' 창(애니메이션 후 Done 표시)을 보여 준 조건과 보여 주지 않은 조건을 비교했다. 최종 답은 모든 조건에서 같았다.
- 전문성 중심 생각 표시는 이해·신뢰 점수가 71.62로 생각 표시 없음(61.72)보다 높았다.
- 생각 표시가 없는 조건은 지루하고 성의 없고 비인격적이라는 평을 받았다.
- 생각 표시가 답보다 깊이를 약속하면 기대 위반과 실망이 생긴다. 저자들은 생각 내용을 답과 일치시키고, 대기 시간과 생각 표시의 길이·타이밍을 함께 설계하라고 제안한다.

### 12. Server communication (Carbon AI Chat)

- 발행처: IBM Carbon Design System (제품 문서)
- 주소: <https://chat.carbondesignsystem.com/tag/latest/docs/documents/Server_communication.html>
- 요청이 promise를 반환하면 첫 청크를 기다리는 동안 로딩 표시를 보인다. 첫 청크나 메시지가 messageLoadingIndicatorTimeoutSecs 안에 오지 않으면 기본으로 로딩 표시를 띄운다.
- 스트리밍 중 cancellable: true 로 멈추기 버튼을 보이고, 꼭 끝나야 하는 단계 동안에는 버튼을 보이되 비활성화할 수 있다.
- 취소 사유는 'Stop streaming', 'Conversation restarted', 'Request timeout' 세 가지로 구분한다. 멈추기 클릭만으로 서버 스트림이 멈추지 않으므로 abort 신호를 받아 직접 멈춰야 한다.
- 멈춘 뒤 stream_stopped: true 로 완료 처리하면 응답 아래에 'Response stopped'가 표시된다. 시간 초과는 오류로 표시한다.
- 느린 스트림이나 생각 단계가 많을 때는 로딩 표시를 직접 켜도록 안내한다.

### 13. Chatbot (AI SDK UI)

- 발행처: Vercel (제품 문서)
- 주소: <https://ai-sdk.dev/docs/ai-sdk-ui/chatbot>
- 상태는 submitted(전송 후 스트림 시작 대기), streaming(청크 수신 중), ready(완료), error 네 가지다.
- 멈추기 버튼은 status가 submitted 또는 streaming 일 때만 활성화한다. 즉 첫 글자 전에도 멈출 수 있다.
- 다시 생성은 마지막 응답을 다시 만들어 대체하며, ready 또는 error 일 때만 활성화한다.
- throttle 옵션(예: 50ms)으로 화면 갱신 빈도를 제한할 수 있다. 기본은 청크마다 갱신한다.
- 오류 시 'Something went wrong.' 같은 일반 메시지와 regenerate를 부르는 Retry 버튼을 보이고, 서버 세부 정보는 노출하지 않는다.

### 14. Latency optimization

- 발행처: OpenAI (제품 문서)
- 주소: <https://developers.openai.com/api/docs/guides/latency-optimization>
- 대화형 텍스트는 stream: true 로 스트리밍하고 도착하는 대로 표시하라고 권한다. 사용자는 생성이 끝나기 전에 읽기 시작할 수 있다.
- 추론과 도구 호출이 답 앞에 있으면 첫 글자 표시는 여전히 늦어진다.
- TTFT가 좋은데도 사용자가 빈 화면을 본다면 모델 호출 전 작업과 클라이언트가 첫 글자를 그리는 시점을 재라고 한다. TTFT는 p50과 p95로 비교한다.
- 긴 작업에는 'Looking up your order'처럼 실제 진행을 보여 주라고 한다. 나중에 돌아와도 되는 작업은 Background mode로 비동기 처리하라고 한다.

### 15. The Need for Speed in AI

- 발행처: Jakob Nielsen (UX Tigers) (글)
- 주소: <https://jakobnielsenphd.substack.com/p/the-need-for-speed-in-ai>
- 0.1초·1초·10초 한계가 약 55년 동안 유지됐다고 하며, 10초 초과는 진행률, 2~10초는 가벼운 작업 중 표시를 권한다.
- 2023년 6월 측정 인용치로 Google SGE 4.4초, ChatGPT 3.5 6.1초, Perplexity 7.4초, Bing Chat 13.0초, ChatGPT 4.0 41.3초였고 1초 안에 결과를 낸 AI는 없었다.
- 권고로 기대 시간을 알리는 피드백, 가장 중요한 결과 먼저 전달, 생성 완료 전 예비 결과 표시, 처리 중에도 다음 작업을 할 수 있는 비동기 동작을 든다.

### 16. Regenerate

- 발행처: Shape of AI (글)
- 주소: <https://www.shapeof.ai/patterns/regenerate>
- 다시 생성이 기존 결과를 덮어쓰는지 새 갈래를 만드는지 밝혀야 한다. 숨기면 혼란과 실수로 인한 데이터 손실이 생긴다고 한다.
- 덮어쓴다면 이전 버전을 넘겨 보고 복사할 수 있게 해야 한다.
- 한 번 클릭 재생성과 함께 프롬프트·조건을 바꿔 다시 만드는 방법도 준다.
- 오류나 시간 초과 뒤 조용히 자동 재시도하는 것을 안티패턴으로 본다. 자동 재시도는 보이게 한다.

### 17. Guidelines for Human-AI Interaction (HAX Design Library)

- 발행처: Microsoft (가이드라인)
- 주소: <https://www.microsoft.com/en-us/haxtoolkit/library/>
- G3 'Time services based on context': 사용자의 현재 작업과 환경에 따라 언제 개입할지 정한다.
- G8 'Support efficient dismissal': 원치 않는 AI 서비스를 쉽게 끄거나 무시하게 한다.
- G9 'Support efficient correction': AI가 틀렸을 때 쉽게 고치고, 다듬고, 복구하게 한다.
- G11 'Make clear why the system did what it did': 왜 그렇게 했는지 설명에 접근할 수 있게 한다.

### 18. Feedback + Control (People + AI Guidebook)

- 발행처: Google PAIR (가이드라인)
- 주소: <https://pair.withgoogle.com/chapter/feedback-controls/>
- 제품이 모든 사용자에게 늘 맞지 않으므로 출력을 조정·편집하거나 끌 수 있게 하라고 한다.
- 자동화 없이 일반적인 방법으로 작업을 끝낼 수 있는 수동 경로를 제공하라고 한다.
- 피드백을 받으면 즉시 반영하거나 언제 반영되는지 알리라고 한다.

### 19. Understanding Success Criterion 4.1.3: Status Messages

- 발행처: W3C WAI (가이드라인)
- 주소: <https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html>
- 상태 메시지는 포커스를 옮기지 않고 보조기술이 읽을 수 있도록 role이나 속성으로 식별돼야 한다.
- 예시로 처리 시작 시 바쁨 아이콘과 함께 스크린 리더가 'application busy'를 읽는 경우, 진행 막대가 간헐적으로 진행을 알리는 경우를 든다.
- 바쁨 문구가 사라지면 스크린 리더 사용자는 모를 수 있으므로 '사용 가능' 같은 보이지 않는 상태 메시지를 권한다.
- 기법으로 role=log(ARIA23), role=status(ARIA22), 진행 상태용 live region(ARIA25)을 든다.

### 20. Understanding Success Criterion 2.2.2: Pause, Stop, Hide

- 발행처: W3C WAI (가이드라인)
- 주소: <https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html>
- 자동으로 시작되어 5초 넘게 움직이거나 깜빡이며 다른 콘텐츠와 함께 보이는 요소에는 멈추기·숨기기 수단이 있어야 한다(레벨 A).
- 자동 갱신 콘텐츠에는 5초 예외가 없다. 멈추거나 갱신 빈도를 조절할 수단이 있어야 한다.
- 스트리밍 콘텐츠는 멈춘 동안 생성된 정보를 보존할 필요가 없다고 한다.

### 21. 10 Guidelines for Designing Your Site’s AI Chatbots

- 발행처: Nielsen Norman Group (사용성 연구)
- 주소: <https://www.nngroup.com/articles/ai-chatbots-design-guidelines/>
- Mississippi 정부 챗봇 MISSI는 스트리밍 중 응답 끝으로 자동 스크롤해 멈출 때까지 아무것도 읽을 수 없게 만들었고, 사용자가 다시 위로 올라가야 했다.
- 긴 응답은 새 메시지의 시작 위치에 스크롤을 고정하라고 권한다. 사람은 처음부터 읽어 내려가기를 기대한다.
- 한 참여자는 위로 밀려 올라가는 글을 소리 내어 읽다가 멈추고 다 나올 때까지 기다렸다.
- 추가 세부는 새 메시지를 붙이지 말고 제자리에서 펼치고 접게 하라고 권한다.

### 22. Less Chat, More Answer: Site AI Chatbots Need to Get to the Point

- 발행처: Nielsen Norman Group (사용성 연구)
- 주소: <https://www.nngroup.com/articles/less-chat-more-answer/>
- MISSI의 스트리밍 텍스트에 한 참여자가 '압도당하는 느낌'이라고 했다. 저자들은 스트리밍이 이미 빽빽한 답의 과부하를 키운다고 본다.
- 채팅 창이 작아 짧은 문단도 글 벽처럼 보일 수 있다.
- 인사말·아첨을 빼고, 문단은 2~3문장, 핵심 답을 먼저 주고 세부는 후속 제안으로 넘기라고 권한다.

### 23. Beyond Words: Infusing Conversational Agents with Human-like Typing Behaviors

- 발행처: arXiv (논문)
- 주소: <https://arxiv.org/html/2510.08912v1>
- 11명 분석의 예비 피험자 내 연구로 즉시 표시, 망설임 타이핑, 망설임+자기수정 타이핑을 비교했다.
- 체감 응답 시간은 즉시 표시가 가장 빨랐고(4.55), 인위적 타이핑을 넣으면 느리다고 느꼈다(3.46~3.82).
- 즉시 표시는 '너무 빠르다', '비현실적'이라는 평도 받았으나 자연스러움 차이는 통계적으로 유의하지 않았다. 표본이 작은 예비 연구다.

## 찾지 못한 것

찾지 못했거나 직접 열지 못한 것은 아래와 같습니다. (1) 한국어 스트리밍의 적정 속도(초당 음절·어절) 근거를 찾지 못했습니다. 측정치는 영어 WPS뿐입니다. (2) 스트리밍 끝 깜빡이는 커서의 유무를 비교한 실험을 찾지 못했습니다. (3) '생각하는 중 · N초' 같은 경과 시간 카운터 효과를 직접 잰 연구를 찾지 못했습니다. NN/g의 2~10초 카운터 언급이 전부입니다. (4) LLM 첫 토큰까지 시간의 공식 수용 한계는 없었습니다. 2·9·20초 비교 실험과 VR 4초 권고만 있습니다. (5) Apple HIG Progress indicators, Material 3 Progress indicators, SAP AI busy state·Regenerate 페이지는 본문을 읽지 못해(빈 페이지·403) 넣지 않았습니다. (6) 스켈레톤 대 스피너 실험(Mejtoft 2018, Viget 2017)과 챗봇 응답 지연 연구(Gnewuch, 타이핑 표시기 연구) 원문은 열지 못해 넣지 않았습니다. 검색 요약상 두 스켈레톤 연구는 결과가 서로 반대입니다.
