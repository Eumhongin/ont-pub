# 채팅창 시안 만드는 법: 테두리 없는 채팅 화면에서 상태 다섯 가지를 흉내 냅니다

- **결과물:** 직접 눌러 볼 수 있는 채팅창 시안 한 장입니다. HTML 파일 하나이고 외부 라이브러리와 외부 글꼴 파일을 쓰지 않습니다.
- **보여주는 상태:** 대기, 생각하는 중, 답변 받는 중, 끊김, 다시 검토 선택지 다섯 가지입니다.
- **만든 방식:** 색을 변수로 정하고, 화면 뼈대를 짜고, 상태를 바꾸는 스크립트를 붙인 뒤, 브라우저로 열어 확인했습니다.
- **상태 설계:** 상태를 턴의 단계, 진행 중인 일, 끝난 이유 세 층으로 나누고, 필수 아홉 개와 선택 다섯 개를 추천합니다. SSE 이벤트는 여섯 종류로 늘립니다. Claude API 의 구조를 따랐습니다.
- **한계:** 서버에 연결하지 않습니다. 답변과 진행 단계는 타이머로 흉내 낸 예시입니다. 상태 설계는 제안이고 시안 코드에는 아직 넣지 않았습니다.

| 무엇 | 어디 |
| --- | --- |
| 코드 전체 | [`htmls/05-chat-window-mock.html`](htmls/05-chat-window-mock.html) (779줄) |
| 아티팩트 | `https://claude.ai/artifact/GzT79skBd1n8pNXX7xsmDH` (비공개) |

이 문서는 다른 문서를 열지 않아도 읽을 수 있게 썼습니다. 동작 설계, 서버 이벤트 초안, 화면 규칙의 근거를 모두 이 안에 옮겨 적었습니다. 함께 보는 파일은 코드가 든 HTML 파일 하나뿐이고, 문서의 코드 조각은 그 파일에서 옮긴 것입니다.

## 요구는 다섯 가지였습니다

| 요구 | 반영 |
| --- | --- |
| 실제 채팅 앱처럼 | 화면을 가득 채우고, 내 메시지는 오른쪽 말풍선, 답변은 말풍선 없는 본문 |
| 테두리 없이 | 선을 전부 없애고 면의 밝기 차이로만 구분 |
| 밝은 테마, 연한 파란색 | 밝은 테마 한 가지만 그리고 메인 색을 `#5aaaf0` 으로 잡음 |
| 생각하는 중, SSE, 선택지 | 다섯 상태를 버튼 하나로 바꿔 볼 수 있게 함 |
| UX 조사 반영 | 조사에서 나온 설계 규칙 가운데 시안에 맞는 것을 넣음 |

판은 세 번 바뀌었습니다. 처음에는 터미널풍 창이었고, 조사 결과를 반영한 판을 거쳐, 지금의 테두리 없는 판이 됐습니다.

## 만드는 순서는 일곱 단계입니다

1. **색과 글꼴을 변수로 정합니다.** `:root` 에 색 17개와 글꼴 2개를 두고, 나머지 스타일은 이 변수를 씁니다.
2. **화면 뼈대를 짭니다.** 위에 시안 상태 줄, 아래에 대화 목록과 본문입니다.
3. **대화 조각을 만드는 함수를 씁니다.** 검토 결과 카드, 내 메시지, 답변을 각각 함수 하나가 만듭니다.
4. **상태를 바꾸는 함수를 붙입니다.** 생각하는 중, 답변 받는 중, 끊김, 선택지, 멈추기입니다.
5. **스크립트 문법을 검사합니다.** 스크립트만 떼어 `node --check` 로 봅니다.
6. **브라우저로 열어 확인합니다.** 상태를 하나씩 돌리고 화면을 봅니다.
7. **아티팩트로 올리고, 독립 파일로 감싸 저장합니다.**

## 아티팩트 규칙 여섯 가지를 지킵니다

| 규칙 | 이 페이지에서 한 일 |
| --- | --- |
| 뼈대 태그를 쓰지 않음 | 아티팩트 원본에는 `<!doctype>`, `<html>`, `<head>`, `<body>` 가 없습니다. 올릴 때 자동으로 감싸집니다 |
| 제목은 이름으로 | `<title>` 은 "검토 채팅창 시안"입니다. 설명은 올릴 때 따로 적습니다 |
| 외부 스타일시트는 Google Fonts 만 | 아무것도 불러오지 않습니다. Pretendard 는 기기에 설치돼 있을 때만 보입니다 |
| 옆 여백 16px 이상 | 화면 끝에 닿는 칸마다 `max(16px, env(safe-area-inset-left, 0px))` 로 둡니다 |

| 규칙 | 이 페이지에서 한 일 |
| --- | --- |
| 색을 전부 명시 | 밝은 테마 한 가지만 쓰므로 배경과 글자색을 변수로 지정하고 `color-scheme: light` 를 둡니다 |
| 한 화면 앱은 `height: 100%` | `100vh` 를 쓰지 않습니다. 휴대폰의 위아래 안전 영역 안에 들어가야 하기 때문입니다 |

저장소의 HTML 파일은 이 규칙에서 두 군데만 다릅니다. 뼈대 태그를 직접 갖고 있고, Pretendard 를 CDN 에서 불러옵니다.

## 테두리 대신 면 네 단계로 구분합니다

선을 없애면 요소의 경계가 사라집니다. 그 자리를 바탕색의 밝기 차이로 채웁니다.

```css
:root {
  --bg: #ffffff; --side: #f3f5f8; --soft: #f3f6fa; --panel: #ffffff; --demo: #e9edf2;
  --band: #e3eefb; --hover: #d3e7fb;
  --ink: #18202a; --muted: #5b6675; --faint: #c3ccd6;
  --accent: #5aaaf0; --accent-line: #3b8fd9; --accent-ink: #256aa6; --accent-soft: #e8f3fd; --on-accent: #0b2a45;
}
```

| 면 | 색 | 쓰는 곳 |
| --- | --- | --- |
| 바탕 | `--bg` 흰색 | 대화 영역 |
| 옅은 회색 | `--side`, `--soft` | 대화 목록, 검토 결과 카드, 선택지, 후속 질문, 입력창 |
| 옅은 파랑 | `--band`, `--accent-soft` | 내 말풍선, 근거 줄, 상태 표시 |
| 진한 파랑 | `--hover` | 고른 선택지, 마우스를 올린 항목, 강조된 검토 결과 줄 |

- **버튼은 한 줄로 테두리를 없앱니다.** `button { border: 0; }` 을 맨 앞에 두면 버튼마다 따로 지울 필요가 없습니다.
- **입력창은 누르면 떠오릅니다.** 평소에는 회색 면이고, 글을 쓰려고 누르면 흰색으로 바뀌며 옅은 그림자가 생깁니다.
- **키보드 포커스 표시는 남깁니다.** `:focus-visible` 의 표시선은 마우스로 쓸 때는 보이지 않고, 키보드로 이동할 때만 보입니다. 이것까지 없애면 키보드 사용자가 위치를 잃습니다.

파란색은 세 단계로 나눠 씁니다.

| 변수 | 흰 바탕 대비 | 쓰는 곳 |
| --- | --- | --- |
| `--accent` `#5aaaf0` | 약 2.5 대 1 | 넓은 면. 보내기 버튼, 점, 고른 시안 상태 |
| `--accent-line` `#3b8fd9` | 약 3.4 대 1 | 가는 표시. 커서, 깜빡이는 점 |
| `--accent-ink` `#256aa6` | 약 5.7 대 1 | 글자. 근거 줄, 상태 표시, 체크 표시 |

대비 숫자는 제가 계산한 값이고 도구로 재지 않았습니다.

## 화면은 두 층입니다

```
.shell
├─ .demo            시안 상태 줄 (대기 · 생각하는 중 · 답변 받는 중 · 끊김 · 선택지)
└─ .app
   ├─ .side         대화 목록 (폭 760px 이하에서는 숨김)
   └─ .main
      ├─ .top       제목과 상태 표시
      ├─ .pinned    검토 결과가 화면 밖으로 나갔을 때만 뜨는 결론 한 줄
      ├─ .log       대화. 이 칸만 세로로 스크롤
      ├─ .jump      맨 아래로 버튼 (답이 화면 아래로 넘칠 때만)
      ├─ .composer  후속 질문, 입력창, 단축키 안내
      └─ #status    화면에 안 보이는 상태 알림 칸
```

- **시안 상태 줄은 제품 화면이 아닙니다.** 시안을 보는 사람이 상태를 바꿔 보는 도구입니다.
- **대화 칸은 비어 있는 채로 시작합니다.** 내용은 전부 스크립트가 넣습니다. 상태를 바꿀 때마다 처음부터 다시 그리기 쉽습니다.
- **대화 칸에 `position: relative` 를 둡니다.** 요소의 `offsetTop` 이 이 칸을 기준으로 나와야 스크롤 위치를 계산할 수 있습니다.

## 상태는 변수 하나로 관리합니다

`phase` 값은 `idle`, `thinking`, `streaming`, `cut`, `select` 다섯 중 하나입니다. `setPhase()` 가 이 값에 맞춰 화면 여러 곳을 한 번에 바꿉니다.

| 바뀌는 곳 | 대기 | 생각·답변 중 | 선택지 |
| --- | --- | --- | --- |
| 제목 옆 상태 표시 | 숨김 | "생각하는 중", "답변 받는 중" | "선택을 기다리는 중" |
| 버튼 | 보내기 | 멈추기 | 보내기 |
| 후속 질문 | 보임 | 숨김 | 숨김 |
| 단축키 안내 | Enter 보내기 | Esc 멈추기 | ↑ 로 선택지 이동 |

함수는 역할별로 나뉩니다. 줄 번호는 HTML 파일 기준입니다.

| 함수 | 하는 일 | 줄 |
| --- | --- | --- |
| `codCard`, `userMsg`, `botMsg` | 검토 결과 카드, 내 메시지, 답변을 만들어 붙임 | 339 |
| `startThinking` | 진행 단계를 넘기고, 끝나면 접힌 요약을 넘겨줌 | 495 |
| `streamInto`, `finish` | 답변을 붙여 나가고, 끝나면 근거 줄과 동작 버튼을 붙임 | 545 |
| `cut` | 받은 글자를 남기고 이어서 받기 버튼을 붙임 | 568 |

| 함수 | 하는 일 | 줄 |
| --- | --- | --- |
| `stop` | 타이머를 지우고 "답변을 멈췄습니다"를 남김 | 588 |
| `showSelect`, `choose` | 선택지를 띄우고, 고른 항목에 따라 다음 동작을 함 | 615 |
| `actions`, `regenerate` | 복사, 다시 생성, 도움됨, 도움 안 됨을 만들고 처리 | 412 |
| `base`, `scenes`, `send` | 대화를 다시 그리고, 시안 상태별 장면을 만들고, 입력을 처리 | 699 |

타이머는 `later()` 와 `every()` 로만 만들고 배열 하나에 모읍니다. `clearTimers()` 한 번으로 전부 지울 수 있어, 멈추기와 장면 바꾸기가 서로 엉키지 않습니다.

## 생각하는 중은 1초 뒤에 나타납니다

```js
if (opts.instant) show(); else later(show, 1000);
go(0);
```

- **1초 안에 답이 시작되면 진행 표시가 뜨지 않습니다.** 짧게 떴다 사라지는 표시는 화면을 깜빡이게 합니다. 보낸 순간에는 내 메시지가 대화에 붙는 것으로 접수를 알립니다.
- **단계는 `<li>` 의 클래스만 바꿉니다.** 아이콘은 원, 호, 체크 세 조각이 든 SVG 하나이고, `now` 면 호가 돌고 `done` 이면 체크가 보입니다.
- **단계마다 숨김 글자를 붙입니다.** "끝남", "진행 중", "대기"입니다. 색과 모양을 못 보는 사용자도 상태를 압니다.
- **초 숫자는 10초를 넘을 때만 보입니다.** 그때 "시간이 걸리고 있습니다. 멈추려면 Esc 를 누르세요"도 함께 붙습니다.
- **끝나면 한 줄로 접습니다.** 단계 목록을 `<details>` 안으로 옮기고 "3초 동안 생각함"을 요약으로 답니다. 누르면 펼쳐집니다.

단계 이름은 "질문 이해", "검토 결과에서 근거 찾기", "답변 쓰기"처럼 실제 하는 일로 씁니다.

## 답변은 50ms 마다 묶어 그립니다

```js
every(function () {
  i = Math.min(text.length, i + (text.charAt(i) === '\n' ? 1 : 2));
  if (cutAt && i >= cutAt) { clearTimers(); cut(s, text, i); return; }
  renderText(s.text, text.slice(0, i), i < text.length);
  grew();
  if (i >= text.length) { clearTimers(); finish(s, text); if (done) done(); }
}, 50);
```

- **매번 처음부터 다시 그립니다.** `renderText()` 가 지금까지 받은 글자 전체를 문단과 목록으로 다시 만듭니다. 목록 기호가 반만 도착한 순간도 깨지지 않습니다.
- **커서는 마지막 요소 끝에 붙이고, 끝나면 바로 없앱니다.**
- **글자는 `textContent` 로만 넣습니다.** 사용자가 입력한 문자열이 HTML 로 해석되지 않습니다.
- **동작 버튼은 답이 끝난 뒤에 붙습니다.** `finish()` 가 근거 줄과 복사, 다시 생성, 도움됨, 도움 안 됨을 붙입니다.

## 화면을 답 끝으로 끌어내리지 않습니다

답이 올 때마다 화면을 바닥으로 내리면, 읽던 줄이 계속 밀려 올라갑니다. 대신 질문을 화면 위쪽에 두고 답이 그 아래로 흐르게 합니다.

```js
function anchor(node) {
  col.style.minHeight = (node.offsetTop - 64 + log.clientHeight - 48) + 'px';
  scrollTo(node.offsetTop - 64);
  follow = false;
}
```

- **질문을 위에서 64px 아래에 둡니다.** 이전 내용이 조금 보여야 대화가 이어진다는 것을 압니다.
- **대화 칸의 최소 높이를 늘립니다.** 답이 아직 짧을 때는 그만큼 스크롤할 내용이 없습니다. 빈 공간을 만들어야 질문을 위로 올릴 수 있습니다.
- **따라가기는 사용자가 정합니다.** 사용자가 직접 바닥까지 내리면 `follow` 가 참이 되고 그때부터 따라갑니다. 위로 올리면 꺼집니다.
- **스크립트가 움직인 스크롤은 무시합니다.** `scrollTo()` 가 시각을 적어 두고, 스크롤 이벤트는 그 뒤 150ms 동안 따라가기 판단을 하지 않습니다.
- **답이 화면 아래로 넘치면 버튼을 띄웁니다.** 받는 중이면 "답변 이어지는 중", 끝났으면 "맨 아래로"입니다.

## 끊기면 받은 글자를 남깁니다

`streamInto()` 에 끊을 위치를 주면 그 지점에서 `cut()` 을 부릅니다. 시안 상태 "끊김"이 이 경로를 씁니다.

- **받은 글자는 지우지 않고 커서만 없앱니다.**
- **버튼은 둘입니다.** "이어서 받기"는 끊긴 위치부터 다시 붙이고, "처음부터 다시 (지금 답을 바꿈)"은 처음부터 다시 받습니다. 덮어쓰는 동작이라는 것을 버튼에 적었습니다.
- **사용자가 직접 멈춘 경우와 구분합니다.** 직접 멈추면 회색 한 줄만 남고, 끊기면 주황 면에 이유와 버튼이 나옵니다.
- **지나간 실패는 흐리게 합니다.** 다음 질문을 보내면 이전 끊김 표시는 회색으로 바뀌고 버튼이 사라집니다.

## 선택지는 포커스를 가져가지 않습니다

| 입력 | 동작 |
| --- | --- |
| 입력창이 비었을 때 ↑ | 선택지로 이동 |
| ↑ ↓ ← →, Home, End | 항목 사이를 이동. 끝에서 처음으로 돎 |
| Enter, Space | 지금 항목을 고름 |
| 1, 2, 3 | 그 번호를 바로 고름. 선택지에 포커스가 있을 때만 |
| Esc | 입력창으로 돌아감 |

- **Tab 정지는 하나입니다.** 지금 항목만 `tabIndex` 가 0이고 나머지는 -1입니다. Tab 한 번으로 묶음에 들어가고 화살표로 움직입니다.
- **나타날 때 포커스를 옮기지 않습니다.** 사용자가 글을 쓰던 중일 수 있습니다. 대신 상태 알림 칸에 "선택지 3개가 있습니다"를 한 번 알립니다.
- **숫자 키는 선택지 안에서만 듣습니다.** 입력창에서 누른 숫자는 그대로 글자로 들어갑니다.
- **1번은 되돌리기 쉬운 "계속 대화"입니다.** 비용이 큰 다시 검토를 기본 자리에 두지 않았습니다.
- **고르지 않고 입력해도 됩니다.** 선택지를 접고 "선택지를 고르지 않고 계속합니다" 한 줄을 남깁니다.

선택지는 두 경로로 뜹니다. "아니"나 "다시"가 든 메시지를 두 번 연달아 보내거나, "도움 안 됨"을 두 번 누를 때입니다. 둘 다 시연용 규칙입니다.

## 근거 줄을 누르면 검토 결과의 그 줄로 갑니다

검토 결과 카드는 줄마다 `cod-1-1` 같은 id 를 갖습니다. 답변의 근거 줄은 이 id 를 알고 있고, 누르면 `flash()` 가 그 줄로 스크롤해 2.2초 동안 파란 면으로 강조합니다.

- **근거가 있으면 버튼입니다.** "근거: 3라운드 · 법무 의견"처럼 어느 줄인지 적습니다.
- **근거가 없으면 글자입니다.** "검토 결과에 없는 내용"이라고 밝히고, 누를 수 없습니다.
- **검토 결과가 화면 밖으로 나가면 결론 한 줄이 위에 뜹니다.** `IntersectionObserver` 가 카드가 보이는지 지켜봅니다.

## 접근성 처리는 다섯 가지입니다

| 처리 | 방법 |
| --- | --- |
| 상태 알림 | 화면에 안 보이는 `role="status"` 칸 하나에 "생각하는 중", "답변 완료", "답변을 멈췄습니다"를 한 번씩 넣음 |
| 스트리밍 글자 | 대화 칸은 `aria-live="off"` 라 글자가 붙을 때마다 낭독되지 않음 |
| 메시지 구분 | 메시지마다 `<article>` 로 감싸고 "내 질문", "답변"을 숨김 글자로 붙임 |
| 건너뛰기 | 맨 앞에 "입력창으로 건너뛰기" 링크 |
| 움직임 | `prefers-reduced-motion` 이면 회전, 깜빡임, 전환을 모두 끔 |

한글 입력을 위한 처리도 하나 있습니다.

```js
input.addEventListener('keydown', function (e) {
  if (e.isComposing || e.keyCode === 229) return;
  ...
});
```

한글은 글자를 조합하는 중에 Enter 를 누르면 `keydown` 이 두 번 올 수 있습니다. 조합 중인 입력을 걸러내지 않으면 메시지가 두 번 보내지거나 마지막 글자가 잘립니다. 같은 검사를 선택지의 키 처리에도 넣었습니다.

## 브라우저로 열어 확인합니다

올리기 전에 독립 파일을 이 컴퓨터 안에서만 열리는 주소로 띄우고 Chrome 으로 열었습니다. 페이지 안에서 스크립트를 돌려 버튼을 누르고 결과를 읽었습니다.

| 확인한 것 | 결과 |
| --- | --- |
| 다섯 상태 전환과 상태 표시 | 통과 |
| 다시 생성 뒤 "2/2" 표시, 이어서 받기, 멈추기 | 통과 |
| 선택지의 화살표 이동과 숫자 키 선택, 다시 검토 뒤 카드 2개 | 통과 |
| 직접 입력: 1초 전에는 진행 표시 없음, 끝난 뒤 "3초 동안 생각함" | 통과 |

| 확인한 것 | 결과 |
| --- | --- |
| 화면에 보이는 요소 가운데 테두리가 있는 것 | 0개 (네 상태에서 확인) |
| 스크립트 오류 | 없음 |
| 화면 모습 | 대기, 답변 받는 중, 끊김, 선택지를 눈으로 확인 |

이 과정에서 찾아 고친 것은 네 가지입니다.

- **SVG 아이콘 전환:** `hidden` 속성은 SVG 요소에 동작하지 않습니다. 버튼의 클래스로 바꿨습니다.
- **숨긴 요소가 보이는 문제:** `display: flex` 를 준 요소는 `hidden` 속성을 달아도 보입니다. `[hidden] { display: none !important; }` 를 넣었습니다. 이전 판에서는 대기 상태에도 빈 상태 표시가 보였습니다.
- **스크롤 기준:** `offsetTop` 이 대화 칸이 아니라 바깥 칸을 기준으로 나와 위치가 어긋났습니다. 대화 칸에 `position: relative` 를 줬습니다.
- **선택지 아래가 잘림:** 결론 한 줄이 뒤늦게 뜨면서 대화 칸이 줄어 선택지 끝이 가려졌습니다. 결론 줄이 뜨거나 사라질 때 다시 바닥에 맞춥니다.

## 실제 서비스에 붙일 때 바꿀 곳

| 지금 | 바꿀 것 |
| --- | --- |
| `streamInto()` 의 타이머 | `fetch` 로 받은 응답 본문을 조각 단위로 읽음. 브라우저의 `EventSource` 는 GET 전용이라 맞지 않음 |
| `STEPS` 의 고정 문구와 타이머 | 서버가 보내는 진행 이벤트. 타이머로 넘기는 가짜 진행은 쓰지 않음 |
| "아니", "다시" 두 번 | 서버가 선택지 이벤트를 보낼 때 `showSelect()` 를 부름 |
| `stop()` | 요청을 취소해 서버 쪽 호출까지 닫음 |
| `cut()` 의 고정 위치 | 실제 연결 오류와 시간 초과 |

이 표는 제안입니다. 이벤트 이름과 형식은 아래 초안과 백엔드 합의를 따라야 합니다.

## 서버가 보낼 이벤트 초안은 세 종류입니다

SSE 설계에서 정한 초안입니다. FastAPI 가 내보내는 형식이고, 자바 쪽과 합의한 것은 아닙니다.

| 이벤트 | `data` | 보내는 때 | 시안에서 받는 곳 |
| --- | --- | --- | --- |
| `delta` | `{"text": "..."}` | 답변 조각이 올 때마다 | `streamInto()` 의 글자 붙이기 |
| `done` | `{}` 또는 토큰 사용량 | 정상 종료 직전에 한 번 | `finish()` |
| `error` | `{"code": "...", "message": "..."}` | 스트림 도중 실패했을 때 한 번 | `cut()` |

- **종료 구분:** `done` 을 받으면 정상 종료입니다. `done` 없이 연결이 닫히면 비정상 종료이고, 시안에서는 `cut()` 으로 갑니다.
- **연결 유지:** 이벤트가 아니라 주석 줄(`: ping`)로 보냅니다. 화면에는 아무것도 그리지 않습니다.
- **시작 전의 오류:** 입력 검증이나 인증 실패는 스트림을 열기 전에 상태 코드로 옵니다. 이 경우는 받은 글자가 없으므로 오류 한 줄과 다시 시도만 보여주면 됩니다.

초안에 없어서 더해야 하는 이벤트가 둘 있습니다.

| 필요한 이벤트 | 쓰는 곳 | 담을 것 |
| --- | --- | --- |
| 진행 단계 | 생각하는 중의 단계 목록 | 단계 이름과 상태(시작, 끝) |
| 선택지 | 다시 검토 선택지 | 질문 문구와 항목 목록 |

초안은 이벤트를 종류로 나눠 두었습니다. 종류를 더해도 받는 쪽의 기존 처리는 깨지지 않습니다. 아래 네 절이 그 확장안입니다.

## 상태는 세 층으로 나눕니다

"생각하는 중" 같은 상태를 한 줄로 늘어놓으면 금방 엉킵니다. 답이 끝난 것과 왜 끝났는지, 지금 무엇을 하는 중인지는 서로 다른 질문이기 때문입니다. Claude 의 API 가 이것을 세 층으로 나누고 있어 그 구조를 따릅니다.

| 층 | 답하는 질문 | Claude API 에서 | 이 서비스에서 |
| --- | --- | --- | --- |
| 턴의 단계 | 지금 답이 오는 중인가 | 메시지의 시작과 끝 (`message_start`, `message_stop`) | 대기, 접수됨, 진행 중, 끝남 |
| 진행 중인 일 | 지금 무엇을 하고 있는가 | 내용 블록의 종류 (`thinking`, `tool_use`, `text`) | 생각하는 중, 작업 중, 답변 쓰는 중 |
| 끝난 이유 | 왜 멈췄는가 | `stop_reason` | 완료, 선택 대기, 멈춤, 오류 등 |

- **턴의 단계는 넷뿐입니다.** 화면의 큰 틀(보내기 버튼이냐 멈추기 버튼이냐)은 이 값만 봅니다.
- **진행 중인 일은 순서대로 쌓입니다.** 한 턴 안에서 생각, 검색, 답변 쓰기가 차례로 일어납니다. Claude 는 이것을 번호가 붙은 블록으로 보냅니다.
- **끝난 이유는 끝날 때 한 번 정해집니다.** 같은 "끝남"이라도 이유에 따라 답 아래에 붙는 것이 다릅니다.

Claude API 의 값은 이렇습니다.

| 종류 | 값 | 뜻 |
| --- | --- | --- |
| 스트림 이벤트 | `message_start`, `content_block_start`, `content_block_delta`, `content_block_stop`, `message_delta`, `message_stop` | 메시지가 시작되고, 블록이 열리고, 조각이 오고, 블록이 닫히고, 끝난 이유가 오고, 메시지가 끝남 |
| 블록 종류 | `thinking`, `text`, `tool_use` | 생각, 답변 글, 도구 호출. 웹 검색 같은 서버 도구는 결과 블록이 따로 옴 |
| 조각 종류 | `thinking_delta`, `text_delta`, `input_json_delta` | 생각 조각, 글 조각, 도구 입력 조각 |
| 끝난 이유 | `end_turn`, `max_tokens`, `stop_sequence`, `tool_use`, `pause_turn`, `refusal` | 자연스럽게 끝남, 길이 한도, 정지 문자열, 도구 실행 필요, 잠시 멈춤(이어갈 수 있음), 안전상 거절 |

Claude 가 생각을 보여주는 방식도 참고가 됩니다. 모델의 생각 원문은 어느 설정에서도 돌려주지 않습니다. 돌려주는 것은 요약이거나, 도구 호출 사이의 짧은 진행 메모이거나, 아무것도 없는 것 셋 중 하나입니다. 이 서비스도 생각 원문을 화면에 내지 않고 단계 이름만 보여주는 쪽이 맞습니다.

## 추천하는 상태는 필수 아홉 개와 선택 다섯 개입니다

**필수 아홉 개**

| 상태 | 층 | 화면 | Claude 의 대응 |
| --- | --- | --- | --- |
| 대기 | 턴 | 입력창과 후속 질문 | 요청 전 |
| 접수됨 | 턴 | 내 메시지가 붙음. 1초까지는 다른 표시 없음 | 요청을 보내고 `message_start` 를 받기 전 |
| 생각하는 중 | 진행 | "생각하는 중"과 단계 목록. 10초 뒤 경과 시간 | `thinking` 블록 |
| 작업 중 | 진행 | "과거 검토 사례 찾는 중"처럼 하는 일의 이름. 끝나면 "3건 찾음" | `tool_use` 블록과 그 결과 |
| 답변 쓰는 중 | 진행 | 글자가 붙고 끝에 커서 | `text` 블록의 `text_delta` |

| 상태 | 층 | 화면 | Claude 의 대응 |
| --- | --- | --- | --- |
| 완료 | 끝난 이유 | 근거 줄과 동작 버튼 | `end_turn` |
| 선택 대기 | 끝난 이유 | 선택지. 입력창은 열어 둠 | `tool_use` (클라이언트가 답해야 이어짐) |
| 멈춤 | 끝난 이유 | 받은 데까지 남기고 "답변을 멈췄습니다" | 클라이언트가 연결을 끊음 |
| 오류 | 끝난 이유 | 받은 데까지 남기고 이유와 다시 시도 | 스트림 중 오류, 또는 끝 이벤트 없이 연결이 닫힘 |

"생각하는 중"과 "작업 중"을 나눈 것이 지금 시안과 다른 점입니다. 시안은 둘을 한 목록에 섞었습니다. 나누면 검색 결과 개수 같은 결과를 단계에 붙일 수 있고, 어느 작업이 오래 걸리는지 로그로 가를 수 있습니다.

**선택 다섯 개**

| 상태 | 언제 필요한가 | 화면 | Claude 의 대응 |
| --- | --- | --- | --- |
| 길이로 끊김 | 답이 출력 한도에 닿을 수 있을 때 | "답이 길어 여기서 끊겼습니다"와 이어서 쓰기 | `max_tokens` |
| 답할 수 없음 | 안전 필터가 있을 때 | 이유 한 줄. 다시 시도 버튼 없음 | `refusal` |
| 혼잡 | 요청 한도에 걸릴 수 있을 때 | "요청이 많아 잠시 기다립니다 · 다시 시도 2/3" | 429 `rate_limit_error`, 529 `overloaded_error` |
| 오래 걸리는 작업 | 다시 검토처럼 몇 분 걸릴 때 | 라운드 진행 표시. 대화는 막지 않고, 끝나면 알림 | `pause_turn` 과 비슷한 자리 |
| 맥락 정리 | 대화가 한도의 75%를 넘을 때 | "대화가 길어 앞부분을 요약합니다" 한 줄 | 대화 압축 |

- **먼저 넣을 것:** 필수 아홉 개입니다. 지금 시안의 다섯 상태에 접수됨, 작업 중, 완료, 멈춤을 이름 붙여 나눈 것이라 화면은 거의 그대로입니다.
- **그다음:** 길이로 끊김과 혼잡입니다. 실제 서비스에서 자주 만나는데 화면이 없으면 "오류"로 뭉개집니다.
- **뒤로 미룰 것:** 맥락 정리입니다. 대화가 아주 길어질 때만 필요합니다.
- **이어서 쓰기는 결정이 먼저입니다.** 길이로 끊긴 답을 이어 쓰는 것은 끊긴 답을 이어받는 것과 같은 방식입니다. 아래 "정해야 할 것"의 두 번째 항목이 정해져야 넣을 수 있습니다.

Claude Code 의 화면에서 가져올 만한 것도 셋 있습니다.

| Claude Code 의 화면 | 이 서비스에 옮기면 |
| --- | --- |
| 진행 표시 옆의 경과 시간과 "esc 로 중단" 안내 | 생각하는 중의 경과 시간과 Esc 안내 |
| 도구를 부를 때마다 한 줄씩 남는 호출 기록과 결과 요약 | 작업 중 단계의 "3건 찾음" |
| 선택지를 물을 때 항목 2~4개와 "직접 입력"을 항상 함께 둠 | 선택지 아래 열린 입력창 |

## SSE 이벤트는 여섯 종류로 늘립니다

초안의 세 종류(`delta`, `done`, `error`)에 `start`, `step`, `ask` 를 더합니다.

| 이벤트 | `data` | 보내는 때 | 화면 상태 |
| --- | --- | --- | --- |
| `start` | `{"turn_id"}` | 스트림을 연 직후 한 번 | 접수됨 |
| `step` | `{"id", "kind", "label", "state", "detail"}` | 단계가 시작할 때와 끝날 때 | 생각하는 중, 작업 중 |
| `delta` | `{"text"}` | 답변 조각이 올 때마다 | 답변 쓰는 중 |
| `ask` | `{"id", "question", "options", "allow_text"}` | 선택이 필요할 때 한 번 | 선택 대기 |
| `done` | `{"stop_reason", "usage"}` | 정상 종료 직전에 한 번 | 끝난 이유에 따라 |
| `error` | `{"code", "message", "retryable"}` | 스트림 도중 실패했을 때 한 번 | 오류, 혼잡 |

칸의 값은 이렇게 정합니다.

| 칸 | 값 | 뜻 |
| --- | --- | --- |
| `step.kind` | `think`, `search`, `read`, `review` | 생각, 과거 사례 검색, 검토 결과 읽기, 다시 검토 |
| `step.state` | `start`, `end`, `fail` | 시작, 끝, 실패 |
| `step.detail` | 문장 또는 없음 | 끝났을 때의 결과. "3건 찾음" 같은 것 |
| `done.stop_reason` | `end`, `ask`, `max_tokens`, `refusal` | 완료, 선택 대기, 길이로 끊김, 답할 수 없음 |

- **`step` 은 같은 `id` 로 두 번 옵니다.** 시작할 때 한 번, 끝날 때 한 번입니다. 화면은 `id` 로 같은 줄을 찾아 상태만 바꿉니다.
- **`label` 은 서버가 정합니다.** "과거 검토 사례 찾기"처럼 실제 하는 일을 적습니다. 화면은 받은 글자를 그대로 보여줍니다.
- **`ask` 뒤에는 `done` 이 옵니다.** 끝난 이유는 `ask` 입니다. 사용자가 고르면 그 선택은 새 요청으로 갑니다. 한 스트림을 열어 둔 채 기다리지 않습니다.
- **`retryable` 로 버튼을 정합니다.** 참이면 다시 시도 버튼을 보이고, 거짓이면 이유만 보입니다.
- **멈춤에는 이벤트가 없습니다.** 사용자가 멈추면 화면이 연결을 끊습니다. 서버는 끊긴 것을 알아채고 LLM 호출까지 닫습니다.
- **연결 유지는 주석 줄입니다.** `: ping` 을 15~30초마다 보냅니다. 이벤트가 아니라 화면 상태를 바꾸지 않습니다.

Claude 처럼 블록을 열고 닫는 이벤트(`content_block_start`, `content_block_stop`)로 만들 수도 있습니다. 그 방식은 답변 글 사이에 도구 호출이 끼어드는 경우까지 표현합니다. 이 서비스는 "준비 단계가 끝난 뒤 답을 쓴다"는 순서가 정해져 있어, 종류가 적은 위 방식으로 충분하다고 봤습니다. 글과 작업이 번갈아 나와야 하는 날이 오면 `step` 과 `delta` 에 순서 번호를 붙이면 됩니다.

과거 사례를 찾아 답하는 한 턴은 이렇게 흐릅니다.

```
event: start
data: {"turn_id":"t_0142"}

event: step
data: {"id":"s1","kind":"think","label":"질문 이해","state":"start"}

event: step
data: {"id":"s1","kind":"think","label":"질문 이해","state":"end"}

event: step
data: {"id":"s2","kind":"search","label":"과거 검토 사례 찾기","state":"start"}

: ping

event: step
data: {"id":"s2","kind":"search","label":"과거 검토 사례 찾기","state":"end","detail":"3건 찾음"}

event: delta
data: {"text":"비슷한 유형의 과거 계약 3건에서는 "}

event: delta
data: {"text":"위약금을 계약 금액의 10~20%로 정했습니다."}

event: done
data: {"stop_reason":"end","usage":{"input_tokens":5310,"output_tokens":212}}
```

선택지를 묻는 턴은 답변 글 없이 끝납니다.

```
event: start
data: {"turn_id":"t_0147"}

event: ask
data: {"id":"a1","question":"위약금 금액을 세 번 물으셨는데 답이 맞지 않았습니다. 이 부분을 다시 검토할까요?","options":[{"id":"continue","label":"계속 대화","description":"지금 검토 결과로 질문을 이어갑니다"},{"id":"fix","label":"무엇이 틀렸는지 적고 다시 검토","description":"적어 주신 내용을 반영합니다. 기존 결과는 남습니다"},{"id":"rerun","label":"그대로 다시 검토","description":"페르소나 3명이 3라운드를 다시 돕니다. 기존 결과는 남습니다"}],"allow_text":true}

event: done
data: {"stop_reason":"ask"}
```

두 예시의 턴 번호와 토큰 수는 지어낸 값입니다.

## 이벤트가 오면 상태가 이렇게 바뀝니다

| 일어난 일 | 바뀌는 상태 | 화면이 하는 일 |
| --- | --- | --- |
| 사용자가 보냄 | 대기 → 접수됨 | 내 메시지를 붙이고, 보내기를 멈추기로 바꿈. 1초 타이머 시작 |
| 1초 동안 `step` 도 `delta` 도 없음 | 접수됨 → 생각하는 중 | "생각하는 중"을 띄움 |
| `step` 시작 (`think`) | → 생각하는 중 | 단계 줄을 더하고 도는 원을 붙임 |
| `step` 시작 (그 밖) | → 작업 중 | 단계 줄을 더하고 도는 원을 붙임 |

| 일어난 일 | 바뀌는 상태 | 화면이 하는 일 |
| --- | --- | --- |
| `step` 끝 | 그대로 | 그 줄을 체크로 바꾸고 `detail` 을 붙임 |
| 첫 `delta` | → 답변 쓰는 중 | 단계 목록을 "3초 동안 생각함" 한 줄로 접고 글자를 붙이기 시작 |
| `ask` | 그대로 | 선택지 내용을 받아 둠 |
| `done` (`end`) | → 완료 | 커서를 없애고 근거 줄과 동작 버튼을 붙임 |

| 일어난 일 | 바뀌는 상태 | 화면이 하는 일 |
| --- | --- | --- |
| `done` (`ask`) | → 선택 대기 | 받아 둔 선택지를 띄움. 포커스는 옮기지 않음 |
| `done` (`max_tokens`) | → 길이로 끊김 | 받은 글을 남기고 이어서 쓰기 버튼을 붙임 |
| `error`, 또는 `done` 없이 닫힘 | → 오류 | 받은 글을 남기고 이유를 보임. `retryable` 이면 다시 시도 버튼 |
| 사용자가 멈춤 | → 멈춤 | 연결을 끊고 "답변을 멈췄습니다"를 남김 |

시간 기준은 조사에서 가져온 셋입니다.

| 기준 | 하는 일 |
| --- | --- |
| 1초 | 이 안에 답이 시작되면 진행 표시를 띄우지 않음 |
| 10초 | 경과 시간을 보이고 "멈추려면 Esc"를 덧붙임 |
| 30초 동안 아무 이벤트도 없음 | "멈추고 다시 시도" 버튼을 띄움. 30초는 출발값이고 근거를 찾지 못함 |

지금 시안의 코드에 옮기면 이렇게 됩니다.

| 지금 | 바꿀 것 |
| --- | --- |
| `phase` 값 다섯 개 | 턴의 단계 넷과 끝난 이유를 두 변수로 나눔 |
| `startThinking()` 이 타이머로 단계를 넘김 | `step` 이벤트를 받는 함수 하나가 `id` 로 줄을 찾아 상태를 바꿈 |
| `streamInto()` 가 타이머로 글자를 붙임 | `delta` 를 받을 때마다 버퍼에 더하고 50ms 마다 한 번 그림 |
| `showSelect()` 에 고정된 항목 | `ask` 의 `options` 로 항목을 만듦 |

## 선택지가 뜨는 조건은 동작 설계를 따릅니다

시안의 "아니"나 "다시" 두 번은 시연용입니다. 실제로는 채팅 맥락과 경로 판단 설계가 정한 규칙을 따릅니다. 그 설계의 요점을 옮깁니다.

- **신호는 LLM 이, 결정은 코드가 합니다.** 의도 판단 호출이 턴마다 반복의 종류, 불만 정도(0~3), 진행 여부를 냅니다. 코드가 최근 몇 턴의 값을 세어 행동 하나를 고릅니다.
- **행동은 넷 중 하나이고, 위에서부터 먼저 해당하는 것을 고릅니다.**

| 순서 | 조건 (출발값) | 행동 | 시안의 화면 |
| --- | --- | --- | --- |
| 1 | "아까 답 다시 보여줘" 같은 명시적 재요청 | 저장된 답을 다시 보여줌 | 없음 |
| 2 | 최근 3턴 중 2턴 이상에서 불만이 뚜렷함 | 다시 검토 선택지 | 선택지 |
| 3 | 최근 5턴에 비슷한 질문이 3개 이상이고 진행이 멈춤 | 정리하고 되물음 | 없음 |
| 4 | 해당 없음 | 일반 LLM 또는 RAG 로 답함 | 생각하는 중, 답변 받는 중 |

- **한 번 거절하면 5턴 동안 다시 띄우지 않습니다.**
- **문구에 감정을 언급하지 않습니다.** "화가 나신 것 같아"가 아니라 "이 부분을 다시 검토할까요"로 묻습니다.
- **그 설계의 선택지 순서:** "무엇이 틀렸는지 적고 다시 검토", "그대로 다시 검토", "계속 대화"입니다.

## 정해야 할 것은 둘입니다

| 질문 | 설계 문서 | 이 시안 | 시안이 그렇게 한 이유 |
| --- | --- | --- | --- |
| 선택지 1번이 무엇인가 | 무엇이 틀렸는지 적고 다시 검토 | 계속 대화 | 비용이 큰 동작을 기본 자리에 두지 말라는 조사 근거 |
| 끊긴 답을 이어서 받을 수 있는가 | 받을 수 없음 | "이어서 받기" 버튼이 있음 | 받은 글자를 살리라는 조사 근거 |

두 번째는 설계와 정면으로 부딪힙니다. SSE 설계는 이렇게 정했습니다. LLM 답변은 중간부터 다시 받을 수 없고, 끊긴 뒤 다시 요청하면 처음부터 새로 생성하며, 이어받기는 범위에 넣지 않습니다. 이 설계대로라면 "이어서 받기"는 만들 수 없습니다. 선택지는 둘입니다.

- **버튼을 "처음부터 다시" 하나로 줄입니다.** 받은 글자는 화면에 남기고, 새 답이 오면 바꿉니다. 지금 설계로 바로 됩니다.
- **서버가 이어받기를 지원합니다.** 받은 데까지를 프롬프트에 넣어 뒷부분을 이어 쓰게 하는 방식입니다. 설계를 바꿔야 하고, 이어 붙인 자리의 문장이 매끄러운지는 확인하지 못했습니다.

## 화면 규칙의 근거는 조사에서 가져왔습니다

AI 채팅 화면을 어떻게 설계해야 하는지 조사했습니다(2026-12-10). 에이전트 8개가 주제를 하나씩 맡아 원문을 열어 읽었고, 아홉 번째 에이전트가 표본을 다시 확인했습니다.

| 항목 | 값 |
| --- | --- |
| 출처 | 183건, 사이트 64곳 |
| 종류 | 가이드라인 48, 논문 43, 제품 문서 40, 글 22, 사용성 연구 18, 사례 12 |
| 설계 규칙 | 119개 (측정 25, 가이드라인 61, 관행 33) |
| 표본 확인 | 16건을 다시 열어 봄. 16건 모두 원문과 맞음 |

- **주제 8개:** 기다림과 스트리밍, 생각 과정과 진행 표시, 선택지와 되묻기, 오류·끊김·대화 복구, 신뢰·출처·피드백, 입력창과 시작 화면, 대화 배치와 긴 답변, 접근성과 공식 가이드라인.
- **근거 수준:** 측정은 실험이나 측정이 있는 것, 가이드라인은 공식 권고, 관행은 제품들의 관행이나 전문가 의견입니다.
- **한계:** 건수와 내용은 조사한 에이전트가 보고한 값입니다. 표본 16건 밖의 167건은 사람이 다시 확인하지 않았습니다.

### 숫자로 남은 근거는 다섯 가지입니다

| 근거 | 내용 |
| --- | --- |
| 응답 시간 한계 | 0.1초는 즉시, 1초는 생각이 끊기지 않는 한계, 10초는 주의를 붙잡는 한계 |
| 진행 표시 | 표시를 본 사용자가 없는 사용자보다 약 3배 오래 기다림 |
| 첫 글자까지의 시간 | 2초·9초·20초 비교(240명). 신뢰도에는 차이가 없었고, 20초에서는 81.5%가 지연을 알아챔 |
| 읽는 속도 | 사용자 95%가 편한 속도는 초당 13.16단어(영어, 200명). 읽는 속도보다 빠르게 보내도 경험은 더 좋아지지 않음 |
| 생각 표시 | 생각 표시가 있을 때 이해·신뢰 점수가 71.62, 없을 때 61.72(234명) |

한국어 기준의 측정값은 찾지 못했습니다. 읽는 속도, 줄 길이, 선택지 글자 수 모두 영어 자료입니다.

### 시안에 넣은 규칙 24개와 그 출처

규칙마다 근거 수준과 원문 링크를 적습니다. 링크는 규칙마다 4건까지만 적었고, 넘는 50건은 뺐습니다.

1. **1초 안에 답이 시작되면 진행 표시를 띄우지 않는다** (가이드라인)
   - [Generative AI loading states](https://cloudscape.design/patterns/genai/genai-loading-states/), AWS Cloudscape Design System
   - [Response Times: The 3 Important Limits](https://www.nngroup.com/articles/response-times-3-important-limits/), Nielsen Norman Group
   - [Skeleton Screens 101](https://www.nngroup.com/articles/skeleton-screens/), Nielsen Norman Group
   - [Progress Indicators Make a Slow System Less Insufferable](https://www.nngroup.com/articles/progress-indicators/), Nielsen Norman Group
2. **단계 이름을 실제 하는 일로 쓴다** (측정, 가이드라인, 관행)
   - [Progress Indicators Make a Slow System Less Insufferable](https://www.nngroup.com/articles/progress-indicators/), Nielsen Norman Group
   - [Generative AI loading states](https://cloudscape.design/patterns/genai/genai-loading-states/), AWS Cloudscape Design System
   - [Latency optimization](https://developers.openai.com/api/docs/guides/latency-optimization), OpenAI
   - [Response Times: The 3 Important Limits](https://www.nngroup.com/articles/response-times-3-important-limits/), Nielsen Norman Group
3. **초 숫자는 10초를 넘을 때만 보이고, 끝나면 한 줄로 접는다** (가이드라인)
   - [Thinking (Generative AI patterns)](https://cloudscape.design/patterns/genai/thinking/), AWS Cloudscape Design System
   - [Response Times: The 3 Important Limits](https://www.nngroup.com/articles/response-times-3-important-limits/), Nielsen Norman Group
   - [Reasoning and tool calls (Stream Chat React)](https://getstream.io/chat/docs/sdk/react/ai-components/reasoning-and-tool-calls/), Stream
   - [Reasoning (MUI X Chat)](https://mui.com/x/react-chat/ai-and-agents/reasoning/), MUI
4. **멈추기는 생각하는 중부터 바로 되고, 멈춘 답은 남긴다** (가이드라인)
   - [Response regeneration](https://cloudscape.design/patterns/genai/response-regeneration), AWS Cloudscape Design System
   - [Chatbot (AI SDK UI)](https://ai-sdk.dev/docs/ai-sdk-ui/chatbot), Vercel
   - [Server communication (Carbon AI Chat)](https://chat.carbondesignsystem.com/tag/latest/docs/documents/Server_communication.html), IBM Carbon Design System
   - [Guidelines for Human-AI Interaction (HAX Design Library)](https://www.microsoft.com/en-us/haxtoolkit/library/), Microsoft
5. **화면을 답 끝으로 끌어내리지 않고, 넘치면 버튼을 띄운다** (가이드라인, 관행)
   - [10 Guidelines for Designing Your Site’s AI Chatbots](https://www.nngroup.com/articles/ai-chatbots-design-guidelines/), Nielsen Norman Group
   - [Generative AI chat](https://cloudscape.design/patterns/genai/generative-AI-chat/), AWS Cloudscape Design System
   - [Message Scroller (shadcn/ui)](https://ui.shadcn.com/docs/components/message-scroller), shadcn/ui
   - [Feature Request: Smarter Auto-Scrolling for Long ChatGPT Responses](https://community.openai.com/t/feature-request-smarter-auto-scrolling-for-long-chatgpt-responses/1389613), OpenAI Community
6. **받은 글자를 50ms 단위로 묶어 그리고, 끝나면 커서를 없앤다** (측정)
   - [Streaming, Fast and Slow: Cognitive Load-Aware Streaming for Efficient LLM Serving](https://arxiv.org/html/2504.17999v2), arXiv
   - [Andes: Defining and Enhancing Quality-of-Experience in LLM-Based Text Streaming Services](https://arxiv.org/abs/2404.16283), arXiv
   - [Chatbot (AI SDK UI)](https://ai-sdk.dev/docs/ai-sdk-ui/chatbot), Vercel
   - [Understanding Success Criterion 2.2.2: Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html), W3C WAI
7. **동작 버튼은 답이 끝난 뒤에 보이고, 다시 생성은 이전 답을 남긴다** (가이드라인, 관행)
   - [Response regeneration](https://cloudscape.design/patterns/genai/response-regeneration), AWS Cloudscape Design System
   - [Regenerate](https://www.shapeof.ai/patterns/regenerate), Shape of AI
   - [Chatbot (AI SDK UI)](https://ai-sdk.dev/docs/ai-sdk-ui/chatbot), Vercel
   - [Chat layout (ServiceTitan Anvil AI Kit)](https://anvil.servicetitan.com/docs/kits/ai-kit/patterns/chat-layout), ServiceTitan
8. **끊기면 받은 글자를 남기고, 직접 멈춘 경우와 구분한다** (측정, 가이드라인, 관행)
   - [Completions streaming failures (best practices)](https://docs.gloo.com/best-practices/completions-streaming-failures.md), Gloo
   - [Server communication (Carbon AI Chat)](https://chat.carbondesignsystem.com/tag/latest/docs/documents/Server_communication.html), IBM Carbon Design System
   - [Designing Stable Interfaces For Streaming Content](https://smashingmagazine.com/2026/05/designing-stable-interfaces-streaming-content/), Smashing Magazine
   - [Error-Message Guidelines](https://www.nngroup.com/articles/error-message-guidelines/), Nielsen Norman Group
9. **선택지는 3개이고, 비용이 큰 동작을 1번에 두지 않는다** (측정)
   - [Clarifying the Path to User Satisfaction: An Investigation into Clarification Usefulness](https://ar5iv.labs.arxiv.org/html/2402.01934), Rahmani 외, EACL Findings 2024
   - [Analyzing and Learning from User Interactions for Search Clarification](https://ar5iv.arxiv.org/html/2006.00166), Microsoft Research (Zamani 외), SIGIR 2020
   - [Handle approvals and user input (AskUserQuestion)](https://code.claude.com/docs/en/agent-sdk/user-input), Anthropic
   - [Quick Reply Buttons](https://help.gladly.com/docs/quick-reply-buttons), Gladly
10. **선택지 질문에 무엇이 막혔는지 적는다** (측정)
   - [Analyzing and Learning from User Interactions for Search Clarification](https://ar5iv.arxiv.org/html/2006.00166), Microsoft Research (Zamani 외), SIGIR 2020
   - [Clarifying the Path to User Satisfaction: An Investigation into Clarification Usefulness](https://ar5iv.labs.arxiv.org/html/2402.01934), Rahmani 외, EACL Findings 2024
   - [Errors + Graceful Failure](https://pair.withgoogle.com/chapter/errors-failing/), Google PAIR
11. **선택지는 Tab 정지 하나이고, 숫자 키는 선택지 안에서만 듣고, 포커스를 가져가지 않는다** (가이드라인)
   - [Character Key Shortcuts (Understanding SC 2.1.4)](https://www.w3.org/WAI/WCAG21/Understanding/character-key-shortcuts.html), W3C WAI
   - [Toolbar Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/toolbar/), W3C WAI-ARIA APG
   - [Developing a Keyboard Interface](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/), W3C WAI-ARIA APG
   - [Radio Group Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/radio/), W3C WAI-ARIA APG
12. **고른 항목을 대화에 남기고, 고르지 않아도 선택지를 접는다** (가이드라인)
   - [Quick Replies (Messenger Platform)](https://developers.facebook.com/docs/messenger-platform/send-messages/quick-replies), Meta
   - [Use button for input (Suggested actions)](https://learn.microsoft.com/en-us/azure/bot-service/bot-builder-howto-add-suggested-actions), Microsoft
13. **근거 줄을 구체적으로 쓰고, 근거가 없으면 없다고 밝힌다** (측정, 가이드라인)
   - [Explainable AI in Chat Interfaces](https://www.nngroup.com/articles/explainable-ai/), Nielsen Norman Group
   - [AI Chatbots Discourage Error Checking](https://www.nngroup.com/articles/ai-chatbots-discourage-error-checking/), Nielsen Norman Group
   - [Citations](https://shapeof.ai/patterns/citations), Shape of AI
   - [Citations and Trust in LLM Generated Responses](https://arxiv.org/abs/2501.01303), AAAI 2025 (Ding et al.)
14. **도움 안 됨에 이유를 묻고, 이어지면 다시 검토로 잇는다** (가이드라인)
   - [Feedback + Control (People + AI Guidebook)](https://pair.withgoogle.com/chapter/feedback-controls/), Google PAIR
   - [Constraining Participation: Affordances of Feedback Features in Interfaces to Large Language Models](https://arxiv.org/html/2408.15066v1), arXiv
   - [Guidelines for Human-AI Interaction (HAX Design Library)](https://www.microsoft.com/en-us/haxtoolkit/library/), Microsoft
   - [Errors + Graceful Failure](https://pair.withgoogle.com/chapter/errors-failing/), Google PAIR
15. **일반 면책 문구 대신 행동 문구를 둔다** (가이드라인)
   - [Explainable AI in Chat Interfaces](https://www.nngroup.com/articles/explainable-ai/), Nielsen Norman Group
   - [AI Hallucinations: What Designers Need to Know](https://www.nngroup.com/articles/ai-hallucinations/), Nielsen Norman Group
   - [Generative AI](https://developer.apple.com/design/human-interface-guidelines/generative-ai.md), Apple Human Interface Guidelines
16. **입력창은 자라고, 답을 기다리는 동안에도 막지 않는다** (가이드라인, 관행)
   - [CSS field-sizing](https://developer.chrome.com/docs/css-ui/css-field-sizing), Chrome for Developers (Google)
   - [Prompt Input (AI Elements)](https://elements.ai-sdk.dev/components/prompt-input), Vercel AI SDK
   - [Chat composer](https://design.online.uga.edu/components/chat/composer/), University of Georgia Online Design System
   - [Message Queue](https://docs.openwebui.com/features/chat-conversations/chat-features/message-queue), Open WebUI
17. **후속 질문은 누르면 입력창에 채운다** (가이드라인, 관행)
   - [Prompt Suggestions](https://www.nngroup.com/articles/prompt-suggestions/), Nielsen Norman Group
   - [Designing Use-Case Prompt Suggestions](https://www.nngroup.com/articles/designing-use-case-prompt-suggestions/), Nielsen Norman Group
   - [Conversation starters (Build your first declarative agent)](https://learn.microsoft.com/en-us/training/modules/copilot-declarative-agents-build-your-first/6-conversation-starters), Microsoft Learn
   - [10 Guidelines for Designing Your Site’s AI Chatbots](https://www.nngroup.com/articles/ai-chatbots-design-guidelines/), Nielsen Norman Group
18. **할 수 있는 일과 못 하는 일을 한 줄로 쓴다** (가이드라인)
   - [Guideline 1: Make clear what the system can do](https://www.microsoft.com/en-us/haxtoolkit/guideline/make-clear-what-the-system-can-do/), Microsoft HAX Toolkit
   - [Mental Models (People + AI Guidebook)](https://pair.withgoogle.com/chapter/mental-models/), Google PAIR
19. **본문 폭을 제한하고, 내 메시지와 답변을 배치로 구분한다** (가이드라인)
   - [Understanding Success Criterion 1.4.8: Visual Presentation](https://www.w3.org/WAI/WCAG22/Understanding/visual-presentation.html), W3C WAI
   - [Line Length Readability (Baymard Institute)](https://baymard.com/blog/line-length-readability), Baymard Institute
   - [Generative AI chat](https://cloudscape.design/patterns/genai/generative-AI-chat/), AWS Cloudscape Design System
   - [Chat layout (ServiceTitan Anvil AI Kit)](https://anvil.servicetitan.com/docs/kits/ai-kit/patterns/chat-layout), ServiceTitan
20. **검토 결과의 결론을 위에 고정한다** (관행)
   - [An Alternative Chat UI Layout](https://www.goodreads.com/author_blog_posts/26179329-an-alternative-chat-ui-layout?tab=book), Luke Wroblewski (Goodreads 미러)
   - [Conversations in Space: Non-Linear LLM Interaction in Everyday Use](https://arxiv.org/html/2605.15848), arXiv
   - [UX Roundup 2026-09-07 (UX Tigers)](https://www.uxtigers.com/post/ux-roundup-20260907), UX Tigers (Jakob Nielsen)
21. **맥락 사용량을 항상 숫자로 보이지 않는다** (관행)
   - [Explore the context window](https://code.claude.com/docs/en/context-window), Anthropic (Claude Code Docs)
   - [Feature Request: Context window usage indicator with threshold alerts (#28962)](https://github.com/anthropics/claude-code/issues/28962), GitHub (anthropics/claude-code)
22. **상태는 숨긴 알림 칸으로 한 번씩 알리고, 색만으로 구분하지 않는다** (가이드라인, 관행)
   - [Understanding Success Criterion 4.1.3: Status Messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html), W3C WAI
   - [Accessible Streaming Chat UI](https://azukiazusa.dev/en/blog/accessible-streaming-chat-ui), azukiazusa.dev
   - [ARIA live regions](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Guides/Live_regions), MDN
   - [Screen Reader Experience Analysis on Claude.ai](https://dev.to/wiscer/screen-reader-experience-analysis-on-claudeai-433a), DEV Community
23. **글자와 선의 색 대비를 지킨다** (가이드라인)
   - [Understanding SC 1.4.3: Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html), W3C WAI
   - [Understanding SC 1.4.11: Non-text Contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html), W3C WAI
24. **한글 조합 중에는 키를 가로채지 않는다** (가이드라인, 관행)
   - [IME-safe enter-to-submit](https://developer.chrome.com/docs/modern-web-guidance/guides/forms/ime-safe-enter-submit), Chrome for Developers (Google)
   - [Korean KeyboardEvent Error in React](https://junhyunny.github.io/react/typescript/korean-keyboard-event-error), Junhyunny's Devlogs
   - [Two Pitfalls in React During IME Composition — Enter to Submit and Debounce Auto-Search](https://dev.classmethod.jp/en/articles/react-ime-composition-pitfalls/), Classmethod DevelopersIO
   - [Critical i18n: IME Enter key triggers unintended submission in Chat and AskQuestion](https://forum.cursor.com/t/critical-i18n-ime-enter-key-triggers-unintended-submission-in-chat-and-askquestion-completely-breaks-cjk-input-for-1-5-billion-users/154276), Cursor Community Forum

### 넣지 않은 규칙은 여덟 가지입니다

| 규칙 | 넣지 않은 이유 |
| --- | --- |
| 문단 끝 인용 번호와 미리보기 | 검토 결과가 짧아 근거 줄 하나로 충분하다고 봤습니다 |
| 다시 검토 전에 계획을 보여주고 확인받기 | 선택지 자체가 확인이라 두 번 묻게 됩니다 |
| 보낸 메시지 수정 | 시안이 다루는 상태 밖입니다 |
| 담당자에게 넘기기 | 넘길 체계가 있는지 모릅니다 |

| 규칙 | 넣지 않은 이유 |
| --- | --- |
| 답을 기다리는 동안 보낸 글을 쌓아 두기 | 지금은 Enter 를 무시하고 적어 둔 글을 그대로 둡니다 |
| Ctrl+Enter 로 보내기 설정 | 설정 화면이 없습니다 |
| 오른쪽 질문 타임라인, 대화 검색 | 대화가 길어졌을 때의 기능이라 뒤로 미뤘습니다 |
| 의견이 갈린 곳을 답에 드러내기 | 화면이 아니라 답변 내용의 문제입니다 |

### 근거가 엇갈리거나 없는 곳이 있습니다

- **경과 시간 표시:** 실시간 초 숫자를 보일지는 가이드와 제품 관행이 서로 다릅니다. 비교 실험은 찾지 못했습니다. 시안은 10초를 넘을 때만 보이는 쪽을 골랐습니다.
- **멈춘 뒤의 포커스:** 다시 시도 버튼으로 옮기라는 권고와 입력창에 두라는 권고가 함께 있습니다. 시안은 입력창에 둡니다.
- **반복 횟수:** 같은 질문이 몇 번 반복되면 다시 검토를 제안할지에 대한 수치는 찾지 못했습니다.
- **한국어:** 한국어 사용자를 대상으로 한 측정은 어느 주제에서도 찾지 못했습니다.

## 확인하지 못한 것

- **휴대폰 폭:** 좁은 화면에서는 열어 보지 않았습니다.
- **스크린 리더:** 실제로 어떻게 낭독되는지 들어 보지 않았습니다.
- **한글 입력기:** 실제 입력기로 조합 중 Enter 를 눌러 보지 않았습니다. 스크립트로 보낸 이벤트로만 확인했습니다.
- **다른 브라우저:** Chrome 에서만 열었습니다.
- **아티팩트 화면:** 확인한 것은 독립 파일입니다. 아티팩트로 올린 뒤의 화면은 보지 않았습니다.
- **상태 확장안:** 필수 아홉 개와 이벤트 여섯 종류는 제안입니다. 시안 코드에는 아직 넣지 않았고, 백엔드와 합의하지 않았습니다.
- **Claude API 의 값:** 스트림 이벤트, 블록 종류, 끝난 이유는 Claude API 참고 문서에서 확인했습니다. 스트림 도중의 오류 이벤트와 연결 유지 이벤트가 어떤 이름으로 오는지는 그 문서에서 찾지 못해 적지 않았습니다.
- **Claude Code 의 화면:** 가져올 만한 것 셋 가운데 선택지 규칙만 도구 설명에서 확인했습니다. 나머지 둘은 제가 아는 범위로 적었습니다.
- **GPT 쪽 대응:** 이 서비스는 OpenAI 형식 API 를 씁니다. 길이로 끊김과 답할 수 없음을 서버가 어떤 값으로 알 수 있는지는 확인하지 않았습니다.
- **대화 내용:** 계약서, 위약금, 과거 사례 숫자는 모두 지어낸 예시입니다.
- **화면 구성:** 대화 목록과 후속 질문 문구는 제가 넣었습니다. 실제 서비스에 있는지 모릅니다.
