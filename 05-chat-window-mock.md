# 채팅창 시안 제작 기록: 상태 세 가지를 페이지 한 장에서 흉내 냅니다

- **결과물:** 직접 눌러 볼 수 있는 채팅창 시안 한 장입니다. HTML 파일 하나이고 외부 라이브러리를 쓰지 않습니다.
- **보여주는 상태:** 생각하는 중, 답변 받는 중(SSE), 다시 검토 선택지 세 가지입니다.
- **만든 방식:** 색과 글꼴을 변수로 먼저 정하고, 화면 뼈대를 짠 뒤, 상태를 바꾸는 스크립트를 붙였습니다.
- **한계:** 서버에 연결하지 않습니다. 답변과 진행 단계는 타이머로 흉내 낸 예시입니다.

| 무엇 | 어디 |
| --- | --- |
| 독립 HTML 파일 | [`htmls/05-chat-window-mock.html`](htmls/05-chat-window-mock.html) (475줄) |
| 아티팩트 | `https://claude.ai/artifact/GzT79skBd1n8pNXX7xsmDH` (비공개) |
| 근거가 된 설계 | [`04-chat-context-routing.md`](04-chat-context-routing.md), [`03-sse-fastapi.md`](03-sse-fastapi.md) |

전체 코드는 이 문서 끝의 부록에 있습니다. 부록은 HTML 파일을 그대로 붙인 것이고, 둘이 다르면 HTML 파일이 맞습니다.

## 요구는 네 가지였습니다

| 요구 | 반영 |
| --- | --- |
| 터미널풍 대화창 | 사용자 메시지는 `>` 로 시작하는 띠, 답변은 점으로 시작하는 본문, 진행 줄은 고정폭 글꼴 |
| 상태 세 가지 | 생각하는 중, 답변 받는 중, 선택지를 버튼 하나로 바꿔 볼 수 있게 함 |
| 밝은 테마 | 어두운 테마를 만들지 않고 밝은 테마 한 가지로만 그림 |
| 연한 파란색 | 메인 색을 `#5aaaf0` 으로 잡음 |

처음에는 화면 여러 장을 늘어놓는 디자인 캔버스로 만들었습니다. 원한 것은 링크 하나로 열리는 페이지였기 때문에 일반 아티팩트로 다시 만들었습니다.

## 만든 순서는 여섯 단계입니다

1. **색과 글꼴을 변수로 정했습니다.** `:root` 에 색 12개와 글꼴 2개를 두고, 나머지 스타일은 이 변수만 씁니다.
2. **화면 뼈대를 짰습니다.** 위에 시안 상태 줄, 아래에 채팅 창입니다. 채팅 창은 대화 목록과 본문으로 나뉩니다.
3. **대화 조각을 만드는 함수를 썼습니다.** 검토 결과 카드, 사용자 메시지, 답변을 각각 함수 하나가 만듭니다.
4. **상태를 바꾸는 함수를 붙였습니다.** 생각하는 중, 답변 받는 중, 선택지, 멈추기입니다.
5. **스크립트 문법을 한 번 검사했습니다.** 스크립트만 떼어 `node --check` 로 확인했습니다.
6. **아티팩트로 올리고, 독립 파일로 감싸 저장했습니다.**

## 아티팩트 규칙 여섯 가지를 지켰습니다

| 규칙 | 이 페이지에서 한 일 |
| --- | --- |
| 뼈대 태그를 쓰지 않음 | 아티팩트 원본에는 `<!doctype>`, `<html>`, `<head>`, `<body>` 가 없습니다. 올릴 때 자동으로 감싸집니다 |
| 제목은 이름으로 | `<title>` 은 "검토 채팅창 시안"입니다. 설명은 게시할 때 따로 적습니다 |
| 외부 스타일시트는 Google Fonts 만 | 고정폭 글꼴(JetBrains Mono)만 불러옵니다. Pretendard 는 불러오지 못합니다 |
| 옆 여백 16px 이상 | 바깥 틀 한 곳에 `max(16px, env(safe-area-inset-left, 0px))` 로 둡니다 |

| 규칙 | 이 페이지에서 한 일 |
| --- | --- |
| 색을 전부 명시 | 밝은 테마 한 가지만 쓰므로 배경과 글자색을 모두 변수로 지정하고 `color-scheme: light` 를 둡니다 |
| 한 화면 앱은 `height: 100%` | `100vh` 를 쓰지 않습니다. 휴대폰의 위아래 안전 영역 안에 들어가야 하기 때문입니다 |

독립 HTML 파일은 이 규칙에서 두 군데만 다릅니다. 뼈대 태그를 직접 갖고 있고, Pretendard 를 CDN 에서 불러옵니다.

## 색은 변수 12개로 정했습니다

```css
:root {
  --bg: #f6f8fb; --side: #eef2f7; --panel: #ffffff; --band: #e9f0f7;
  --line: #d9e0e8; --line-strong: #c3ccd6;
  --ink: #18202a; --muted: #5b6675;
  --accent: #5aaaf0; --accent-ink: #256aa6; --accent-soft: #e8f3fd; --on-accent: #0b2a45;
}
```

| 변수 | 쓰는 곳 |
| --- | --- |
| `--accent` | 버튼 바탕, 점, 테두리, 진행 막대, 커서 |
| `--accent-ink` | 파란색 글자. `>` 표시, "결론", 상태 표시, 선택된 번호 |
| `--accent-soft` | 선택된 항목과 상태 표시의 바탕 |
| `--on-accent` | 메인 색 바탕 위의 아이콘 |

메인 색(`#5aaaf0`)은 글자에 쓰지 않습니다. 흰 바탕에서 명도 차이가 약 2.5 대 1이라 작은 글자가 잘 읽히지 않습니다. 글자에는 한 단계 진한 `--accent-ink` 를 씁니다. 이 색은 흰 바탕에서 약 5.7 대 1입니다(제가 계산한 값입니다).

## 화면은 두 층입니다

```
.shell
├─ .demo            시안 상태 줄 (대기 · 생각하는 중 · 답변 받는 중 · 선택지)
└─ .app             채팅 창
   ├─ .side         대화 목록 (폭 760px 이하에서는 숨김)
   └─ .main
      ├─ .top       제목, 상태 표시, 맥락 사용량
      ├─ .log       대화. 이 칸만 세로로 스크롤
      └─ .composer  입력창, 보내기 또는 멈추기 버튼, 단축키 안내
```

- **시안 상태 줄은 제품 화면이 아닙니다.** 시안을 보는 사람이 상태를 바꿔 보는 도구입니다.
- **스크롤은 대화 칸 하나뿐입니다.** 입력창이 항상 아래에 붙어 있어야 하기 때문입니다.
- **대화 칸은 비어 있는 채로 시작합니다.** 내용은 전부 스크립트가 넣습니다. 상태를 바꿀 때마다 처음부터 다시 그리기 쉽습니다.

## 상태는 변수 하나로 관리합니다

`phase` 값은 `idle`, `thinking`, `streaming`, `select` 넷 중 하나입니다. `setPhase()` 가 이 값에 맞춰 화면 여러 곳을 한 번에 바꿉니다.

| 바뀌는 곳 | 대기 | 생각·답변 중 | 선택지 |
| --- | --- | --- | --- |
| 제목 옆 상태 표시 | 숨김 | "생각하는 중" 또는 "답변 받는 중" | "선택을 기다리는 중" |
| 버튼 | 보내기 | 멈추기 | 보내기 |
| 입력창 안내 문구 | 물어보세요 | 다음 질문을 적어 둘 수 있습니다 | 고르거나 바로 입력 |

함수는 역할별로 나뉩니다.

| 함수 | 하는 일 |
| --- | --- |
| `codCard`, `userMsg`, `botMsg` | 검토 결과 카드, 사용자 메시지, 답변을 만들어 대화 칸에 붙임 |
| `startThinking` | 진행 단계를 하나씩 넘기고, 끝나면 다음 함수를 부름 |
| `startStream` | 답변을 한두 글자씩 붙임 |
| `stop` | 타이머를 지우고 "멈췄습니다" 한 줄을 남김 |

| 함수 | 하는 일 |
| --- | --- |
| `showSelect`, `choose` | 선택지를 띄우고, 고른 항목에 따라 다음 동작을 함 |
| `base`, `scenes` | 대화를 처음부터 다시 그리고, 시안 상태 버튼마다 장면을 만듦 |
| `send` | 입력창의 메시지를 보내고 생각, 답변 순서를 재생 |

타이머는 `later()` 와 `every()` 로만 만들고 배열 하나에 모읍니다. `clearTimers()` 한 번으로 전부 지울 수 있어, 멈추기와 장면 바꾸기가 서로 엉키지 않습니다.

## 생각하는 중은 클래스 두 개로 그립니다

단계마다 `<li>` 하나이고, 아이콘은 원, 호, 체크 세 조각이 든 SVG 하나입니다. 스크립트는 `<li>` 의 클래스만 바꿉니다.

```css
.steps .arc, .steps .tick { display: none; }
.steps li.now .arc { display: block; stroke: var(--accent); }
.steps li.now svg { animation: spin .9s linear infinite; }
.steps li.done .ring, .steps li.done .tick { display: block; stroke: var(--accent-ink); }
```

| 클래스 | 보이는 모습 |
| --- | --- |
| 없음 | 빈 원. 아직 하지 않은 단계 |
| `now` | 도는 호. 지금 하는 단계 |
| `done` | 체크가 든 원. 끝난 단계 |

경과 시간은 1초마다 숫자를 올립니다. 시안 상태 버튼으로 열면 두 번째 단계에서 멈춰 두어 오래 볼 수 있습니다.

## 답변 받는 중은 45ms 마다 두 글자씩 붙입니다

```js
every(function () {
  i = Math.min(text.length, i + (text.charAt(i) === '\n' ? 1 : 2));
  renderText(s.body, text.slice(0, i), i < text.length);
  scroll();
  if (i >= text.length) { clearTimers(); status.remove(); live = null; setPhase('idle'); if (done) done(); }
}, 45);
```

- **매번 처음부터 다시 그립니다.** `renderText()` 가 지금까지 받은 글자 전체를 문단과 목록으로 다시 만듭니다. 받은 조각을 이어 붙이는 것보다 느리지만, 목록 기호가 반만 도착한 순간도 깨지지 않습니다.
- **커서는 마지막 요소 끝에 붙입니다.** 문단이든 목록 항목이든 지금 쓰이는 줄을 따라갑니다.
- **위아래 고정 줄은 남깁니다.** "과거 검토 사례 3건 참고"와 "답변 받는 중" 줄에 `data-keep` 표시를 달아, 다시 그릴 때 지우지 않습니다.
- **글자는 `textContent` 로만 넣습니다.** 사용자가 입력한 문자열이 HTML 로 해석되지 않습니다.

## 선택지는 키보드로도 고릅니다

| 입력 | 동작 |
| --- | --- |
| ↑ ↓ | 항목 사이를 이동 |
| Enter | 지금 항목을 고름 |
| 1, 2, 3 | 그 번호를 바로 고름 |
| Esc | "계속 대화"로 닫음 |

- **항목은 진짜 `<button>` 입니다.** Tab 으로 닿고 Enter 가 그대로 동작합니다.
- **선택된 모양은 포커스를 따라갑니다.** 포커스나 마우스가 올라간 항목에 `is-active` 클래스를 붙입니다.
- **고른 뒤의 동작이 항목마다 다릅니다.** 1번은 무엇이 틀렸는지 적도록 입력창으로 보내고, 2번은 3라운드 진행 화면 뒤에 새 검토 결과를 보여주고, 3번은 한 줄만 남기고 닫습니다.

입력창에 "아니"나 "다시"가 든 메시지를 두 번 연달아 보내면 선택지가 뜹니다. 이것은 시연용 규칙입니다. 설계 문서의 규칙(신호를 세는 방식)을 구현한 것이 아닙니다.

## 한글 입력 때문에 넣은 처리가 하나 있습니다

```js
input.addEventListener('keydown', function (e) {
  if (e.isComposing || e.keyCode === 229) return;
  if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); if (phase !== 'thinking' && phase !== 'streaming') send(); }
  else if (e.key === 'Escape') { stop(); }
});
```

한글은 글자를 조합하는 중에 Enter 를 누르면 `keydown` 이 두 번 올 수 있습니다. 조합 중인 입력을 걸러내지 않으면 메시지가 두 번 보내지거나 마지막 글자가 잘립니다.

## 올리기 전에 고친 것이 하나 있습니다

보내기 아이콘과 멈추기 아이콘을 `hidden` 속성으로 바꾸려 했습니다. SVG 요소에는 `hidden` 속성이 동작하지 않아, 두 아이콘이 함께 보였을 것입니다. 버튼의 클래스로 바꾸도록 고쳤습니다.

```css
.send #ico-stop, .send.stop #ico-send { display: none; }
.send.stop #ico-stop { display: block; }
```

## 실제 서비스에 붙일 때 바꿀 곳

| 지금 | 바꿀 것 |
| --- | --- |
| `startStream()` 의 타이머 | `fetch` 로 받은 응답 본문을 조각 단위로 읽음. 브라우저의 `EventSource` 는 GET 전용이라 맞지 않음 |
| `STEPS` 의 고정 문구 | 서버가 보내는 진행 이벤트의 문구 |
| "아니", "다시" 두 번 | 서버가 선택지 이벤트를 보낼 때 `showSelect()` 를 부름 |
| `stop()` | 요청을 취소해 서버 쪽 호출까지 닫음 |

이 표는 제안입니다. 이벤트 이름과 형식은 [`03-sse-fastapi.md`](03-sse-fastapi.md) 의 이벤트 초안과 백엔드 합의를 따라야 합니다.

## 확인하지 못한 것

- **화면:** 렌더링된 모습을 직접 보지 않았습니다.
- **동작:** 버튼을 눌러 보지 않았습니다. 확인한 것은 스크립트 문법 검사 한 번입니다.
- **움직임:** 회전, 깜빡임이 실제로 도는지 보지 못했습니다.
- **명도 차이:** 숫자는 제가 계산한 값이고 도구로 재지 않았습니다.
- **대화 내용:** 계약서, 위약금, 과거 사례 숫자는 모두 지어낸 예시입니다.
- **화면 구성:** 대화 목록과 맥락 사용량 표시는 제가 넣었습니다. 실제 서비스에 있는지 모릅니다.

## 부록: 전체 코드

`htmls/05-chat-window-mock.html` 의 전체입니다. 아티팩트로 올린 원본은 여기서 뼈대 태그(`<!doctype>`, `<html>`, `<head>`, `<body>`)와 Pretendard 링크를 뺀 것입니다.

```html
<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>검토 채팅창 시안</title>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/pretendard@1.3.9/dist/web/variable/pretendardvariable.min.css">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500&amp;display=swap">
<style>
/* 배치: 화면 위에 시안 상태를 바꾸는 줄 하나, 그 아래 채팅 창 하나. 밝은 테마 한 가지로만 그립니다. */
:root {
  --bg: #f6f8fb; --side: #eef2f7; --panel: #ffffff; --band: #e9f0f7;
  --line: #d9e0e8; --line-strong: #c3ccd6;
  --ink: #18202a; --muted: #5b6675;
  --accent: #5aaaf0; --accent-ink: #256aa6; --accent-soft: #e8f3fd; --on-accent: #0b2a45;
  --font-body: "Pretendard Variable", Pretendard, -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Malgun Gothic", system-ui, sans-serif;
  --font-mono: "JetBrains Mono", "Pretendard Variable", Pretendard, ui-monospace, Menlo, monospace;
  color-scheme: light;
}
* { box-sizing: border-box; }
html, body { height: 100%; }
body { margin: 0; background: var(--bg); color: var(--ink); font-family: var(--font-body); font-size: 15px; line-height: 1.65; word-break: keep-all; overflow-wrap: break-word; }
button, textarea { font: inherit; color: inherit; }
button { cursor: pointer; }
:focus-visible { outline: 2px solid var(--accent-ink); outline-offset: 2px; }
.mono { font-family: var(--font-mono); font-size: 12.5px; color: var(--muted); }

.shell { height: 100%; display: flex; flex-direction: column; gap: 12px; padding-block: 14px 16px; padding-left: max(16px, env(safe-area-inset-left, 0px)); padding-right: max(16px, env(safe-area-inset-right, 0px)); max-width: 1320px; margin: 0 auto; }

/* 시안 상태 줄 */
.demo { display: flex; align-items: center; gap: 8px; flex-wrap: wrap; }
.demo-label { font-size: 12px; letter-spacing: .04em; color: var(--muted); margin-right: 4px; }
.demo button { min-height: 36px; padding: 0 14px; border: 1px solid var(--line-strong); border-radius: 999px; background: var(--panel); font-size: 14px; }
.demo button[aria-pressed="true"] { background: var(--accent-soft); border-color: var(--accent); color: var(--accent-ink); font-weight: 600; }
.demo-note { font-size: 13px; color: var(--muted); margin-left: 4px; }

/* 채팅 창 */
.app { flex: 1; min-height: 0; display: flex; border: 1px solid var(--line); border-radius: 14px; background: var(--bg); overflow: hidden; }
.side { flex: none; width: 240px; background: var(--side); border-right: 1px solid var(--line); padding: 16px 12px; display: flex; flex-direction: column; gap: 16px; overflow-y: auto; }
.brand { display: flex; align-items: center; gap: 8px; padding: 0 10px; font-family: var(--font-mono); font-size: 13px; color: var(--muted); }
.brand b { color: var(--accent-ink); font-weight: 500; }
.new { display: flex; align-items: center; gap: 10px; min-height: 44px; padding: 0 12px; border: 1px solid var(--line-strong); border-radius: 8px; background: var(--panel); }
.side-list { display: flex; flex-direction: column; gap: 2px; }
.side-list p { margin: 0; padding: 0 10px 6px; font-size: 12px; letter-spacing: .04em; color: var(--muted); }
.side-list button { display: flex; align-items: center; gap: 10px; min-height: 44px; padding: 0 10px; border: 0; border-radius: 8px; background: transparent; color: var(--muted); text-align: left; }
.side-list button:hover { color: var(--ink); }
.side-list button[aria-current="page"] { background: var(--panel); box-shadow: inset 0 0 0 1px var(--line); color: var(--ink); }
.side-list i { flex: none; width: 7px; height: 7px; border-radius: 50%; background: #b6c0cc; }
.side-list button[aria-current="page"] i { background: var(--accent); }

.main { flex: 1; min-width: 0; display: flex; flex-direction: column; }
.top { flex: none; min-height: 56px; display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap; padding: 10px 24px; border-bottom: 1px solid var(--line); background: var(--panel); }
.top-left { display: flex; align-items: center; gap: 12px; flex-wrap: wrap; }
h1 { margin: 0; font-size: 17px; font-weight: 600; }
.pill { display: inline-flex; align-items: center; gap: 6px; padding: 3px 10px; border-radius: 999px; background: var(--accent-soft); color: var(--accent-ink); font-size: 12.5px; font-weight: 600; }
.pill i { width: 6px; height: 6px; border-radius: 50%; background: var(--accent); animation: pulse 1.2s ease-in-out infinite; }
.ctx { display: flex; align-items: center; gap: 10px; }
.ctx span.bar { display: block; width: 72px; height: 4px; border-radius: 2px; background: var(--line); }
.ctx span.bar b { display: block; width: 12%; height: 4px; border-radius: 2px; background: var(--accent); }

.log { flex: 1; min-height: 0; overflow-y: auto; padding: 24px; }
.col { max-width: 820px; margin: 0 auto; display: flex; flex-direction: column; gap: 20px; }

.cod { border: 1px solid var(--line); border-radius: 10px; background: var(--panel); overflow: hidden; }
.cod-head { display: flex; align-items: center; justify-content: space-between; gap: 12px; flex-wrap: wrap; padding: 10px 16px; border-bottom: 1px solid var(--line); font-family: var(--font-mono); font-size: 13px; color: var(--muted); }
.cod-head span:first-child { display: flex; align-items: center; gap: 8px; color: var(--ink); }
.cod-head i { width: 8px; height: 8px; border-radius: 50%; background: var(--accent); }
.cod-body { padding: 14px 16px; display: flex; flex-direction: column; gap: 10px; font-size: 14.5px; }
.cod-row { display: flex; gap: 12px; }
.cod-row .who { flex: none; width: 44px; font-family: var(--font-mono); font-size: 13px; color: var(--muted); }
.cod-row.end { border-top: 1px solid var(--line); padding-top: 10px; font-size: 15px; font-weight: 600; }
.cod-row.end .who { color: var(--accent-ink); font-weight: 500; }

.user { display: flex; gap: 10px; padding: 12px 16px; background: var(--band); border-radius: 8px; }
.user::before { content: ">"; flex: none; font-family: var(--font-mono); color: var(--accent-ink); }
.user p { margin: 0; min-width: 0; white-space: pre-wrap; }

.bot { display: flex; gap: 10px; padding: 0 16px; }
.bot > i { flex: none; width: 8px; height: 8px; margin-top: 9px; border-radius: 50%; background: var(--ink); }
.bot.live > i { background: var(--accent); animation: pulse 1.2s ease-in-out infinite; }
.bot-body { min-width: 0; display: flex; flex-direction: column; gap: 8px; }
.bot-body p { margin: 0; }
.bot-body ul { margin: 0; padding-left: 20px; display: flex; flex-direction: column; gap: 2px; }
.cursor { display: inline-block; width: 8px; height: 17px; margin-left: 2px; vertical-align: -3px; background: var(--accent); animation: blink 1s steps(1) infinite; }
.live-line { display: flex; align-items: center; gap: 8px; }
.live-line i { flex: none; width: 6px; height: 6px; border-radius: 50%; background: var(--accent); animation: pulse 1.2s ease-in-out infinite; }

.think-head { display: flex; align-items: baseline; gap: 10px; }
.think-head b { font-weight: 600; }
.steps { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; gap: 6px; font-size: 14px; }
.steps li { display: flex; align-items: center; gap: 8px; color: var(--muted); }
.steps li.now { color: var(--ink); }
.steps svg { flex: none; }
.steps .ring { stroke: var(--line-strong); }
.steps .arc, .steps .tick { display: none; }
.steps li.now .arc { display: block; stroke: var(--accent); }
.steps li.now svg { animation: spin .9s linear infinite; }
.steps li.done .ring, .steps li.done .tick { display: block; stroke: var(--accent-ink); }

.select { display: flex; flex-direction: column; gap: 12px; padding: 16px; border: 1.5px solid var(--accent); border-radius: 10px; background: var(--panel); }
.select h2 { margin: 0; font-size: 16px; font-weight: 600; }
.select .sub { margin: 0; font-size: 14px; color: var(--muted); }
.opts { display: flex; flex-direction: column; gap: 8px; }
.opt { display: flex; align-items: center; gap: 14px; min-height: 52px; padding: 8px 14px; border: 1.5px solid var(--line); border-radius: 8px; background: var(--panel); text-align: left; }
.opt .n { flex: none; font-family: var(--font-mono); font-size: 13px; color: var(--muted); }
.opt .t { flex: 1; min-width: 0; }
.opt .t b { display: block; font-weight: 600; }
.opt .t small { display: block; font-size: 13.5px; color: var(--muted); }
.opt kbd { display: none; flex: none; padding: 2px 8px; border: 1px solid var(--line-strong); border-radius: 6px; background: var(--panel); font-family: var(--font-mono); font-size: 12px; color: var(--muted); }
.opt.is-active { border-color: var(--accent); background: var(--accent-soft); }
.opt.is-active .n { color: var(--accent-ink); font-weight: 500; }
.opt.is-active kbd { display: block; }

.composer { flex: none; padding: 0 24px 18px; }
.composer-in { max-width: 820px; margin: 0 auto; display: flex; flex-direction: column; gap: 8px; }
.box { display: flex; align-items: flex-start; gap: 10px; border: 1px solid var(--line-strong); border-radius: 10px; background: var(--panel); padding: 12px 12px 12px 16px; }
.box:focus-within { border-color: var(--accent); box-shadow: 0 0 0 3px var(--accent-soft); }
.box label { flex: none; padding-top: 10px; font-family: var(--font-mono); color: var(--accent-ink); }
.sr { position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap; }
.box textarea { flex: 1; min-width: 0; padding: 10px 0; border: 0; background: transparent; resize: none; outline: none; }
.box textarea::placeholder { color: var(--muted); }
.send { flex: none; width: 44px; height: 44px; display: flex; align-items: center; justify-content: center; border: 0; border-radius: 8px; background: var(--accent); color: var(--on-accent); }
.send.stop { border: 1px solid var(--line-strong); background: var(--panel); color: var(--ink); }
.send #ico-stop, .send.stop #ico-send { display: none; }
.send.stop #ico-stop { display: block; }
.hints { display: flex; justify-content: space-between; gap: 8px; flex-wrap: wrap; padding: 0 4px; }

@keyframes spin { to { transform: rotate(360deg); } }
@keyframes blink { 50% { opacity: 0; } }
@keyframes pulse { 50% { opacity: .35; } }
@media (prefers-reduced-motion: reduce) { * { animation: none !important; } }
@media (max-width: 760px) {
  .side { display: none; }
  .top { padding: 10px 16px; }
  .log { padding: 16px; }
  .composer { padding: 0 16px 14px; }
  .ctx { display: none; }
  .demo-note { display: none; }
}
</style>
</head>
<body>
<div class="shell">
  <div class="demo" role="group" aria-label="시안 상태 바꾸기">
    <span class="demo-label">시안 상태</span>
    <button type="button" id="demo-idle" data-demo="idle" aria-pressed="true">대기</button>
    <button type="button" id="demo-thinking" data-demo="thinking" aria-pressed="false">생각하는 중</button>
    <button type="button" id="demo-stream" data-demo="stream" aria-pressed="false">답변 받는 중</button>
    <button type="button" id="demo-select" data-demo="select" aria-pressed="false">선택지</button>
    <span class="demo-note">입력창에 직접 보내면 생각, 답변 순서로 재생됩니다. 대화 내용은 예시입니다.</span>
  </div>

  <div class="app">
    <nav class="side" aria-label="대화 목록">
      <div class="brand"><b aria-hidden="true">&gt;_</b><span>검토 채팅</span></div>
      <button type="button" class="new" id="new-chat">
        <svg aria-hidden="true" width="16" height="16" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><path d="M8 3v10M3 8h10"></path></svg>
        <span>새 대화</span>
      </button>
      <div class="side-list">
        <p>최근 대화</p>
        <button type="button" id="side-1" aria-current="page"><i aria-hidden="true"></i><span>공급 계약서 검토</span></button>
        <button type="button" id="side-2"><i aria-hidden="true"></i><span>위탁 운영 계약 갱신</span></button>
        <button type="button" id="side-3"><i aria-hidden="true"></i><span>라이선스 조건 비교</span></button>
        <button type="button" id="side-4"><i aria-hidden="true"></i><span>납품 지연 대응안</span></button>
      </div>
    </nav>

    <main class="main">
      <header class="top">
        <div class="top-left">
          <h1>공급 계약서 검토</h1>
          <span class="pill" id="pill" role="status" hidden><i aria-hidden="true"></i><span id="pill-text"></span></span>
        </div>
        <div class="ctx mono"><span>맥락 12%</span><span class="bar" aria-hidden="true"><b></b></span></div>
      </header>

      <div class="log" id="log" role="log" aria-label="대화" tabindex="0">
        <div class="col" id="col"></div>
      </div>

      <form class="composer" id="composer" autocomplete="off">
        <div class="composer-in">
          <div class="box">
            <label for="msg"><span aria-hidden="true">&gt;</span><span class="sr">메시지 입력</span></label>
            <textarea id="msg" rows="2" placeholder="검토 결과에 대해 물어보세요"></textarea>
            <button type="submit" class="send" id="send" aria-label="보내기">
              <svg id="ico-send" aria-hidden="true" width="18" height="18" viewBox="0 0 18 18" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"><path d="M9 14V4M4.5 8.5L9 4l4.5 4.5"></path></svg>
              <svg id="ico-stop" aria-hidden="true" width="18" height="18" viewBox="0 0 18 18"><rect x="5" y="5" width="8" height="8" rx="1.5" fill="currentColor"></rect></svg>
            </button>
          </div>
          <div class="hints mono"><span>Enter 보내기 · Shift+Enter 줄바꿈</span><span id="hint">Esc 답변 멈추기</span></div>
        </div>
      </form>
    </main>
  </div>
</div>

<script>
(function () {
  var $ = function (id) { return document.getElementById(id); };
  var col = $('col'), log = $('log'), pill = $('pill'), pillText = $('pill-text');
  var input = $('msg'), sendBtn = $('send'), icoSend = $('ico-send'), icoStop = $('ico-stop'), hint = $('hint');

  var Q2 = '비슷한 계약에서는 보통 몇 퍼센트로 정했는지도 찾아줘';
  var ANSWER = '비슷한 유형의 과거 계약 3건에서는 위약금을 계약 금액의 10~20%로 정했습니다.\n- 장비 공급 계약: 15%\n- 유지보수 위탁 계약: 10%\n- 물류 위탁 계약: 20%\n이번 계약의 30%는 이 범위보다 높습니다.';
  var GENERIC = '예시 답변입니다. 실제 서비스에서는 이 자리에 답변이 한 글자씩 도착합니다.\n- 생각하는 동안에는 진행 단계를 보여줍니다\n- 답변이 오는 동안에는 커서가 깜빡입니다\n멈추려면 Esc 를 누르거나 멈추기 버튼을 누릅니다.';
  var STEPS = ['질문을 이해했습니다', '과거 검토 사례를 찾고 있습니다', '답변 작성'];
  var ROUNDS = ['1라운드: 페르소나별 의견', '2라운드: 서로 반박', '3라운드: 결론 정리'];
  var OPTIONS = [
    { title: '무엇이 틀렸는지 적고 다시 검토', sub: '적어 주신 내용을 반영해 3라운드를 다시 돕니다' },
    { title: '그대로 다시 검토', sub: '같은 조건으로 한 번 더 돕니다' },
    { title: '계속 대화', sub: '다시 검토하지 않고 질문을 이어갑니다' }
  ];

  var timers = [], phase = 'idle', live = null, misses = 0;

  function later(fn, ms) { var t = setTimeout(fn, ms); timers.push(t); return t; }
  function every(fn, ms) { var t = setInterval(fn, ms); timers.push(t); return t; }
  function clearTimers() { timers.forEach(function (t) { clearTimeout(t); clearInterval(t); }); timers = []; }
  function el(tag, cls, text) { var n = document.createElement(tag); if (cls) n.className = cls; if (text != null) n.textContent = text; return n; }
  function add(node) { col.appendChild(node); log.scrollTop = log.scrollHeight; return node; }
  function scroll() { log.scrollTop = log.scrollHeight; }

  function setPhase(p, demo) {
    phase = p;
    var busy = p === 'thinking' || p === 'streaming';
    var label = { thinking: '생각하는 중', streaming: '답변 받는 중', select: '선택을 기다리는 중' }[p];
    pill.hidden = !label;
    pillText.textContent = label || '';
    sendBtn.classList.toggle('stop', busy);
    sendBtn.setAttribute('aria-label', busy ? '답변 멈추기' : '보내기');
    hint.textContent = p === 'select' ? '선택지가 열려 있습니다' : 'Esc 답변 멈추기';
    input.placeholder = busy ? '기다리는 동안 다음 질문을 적어 둘 수 있습니다'
      : p === 'select' ? '위에서 고르거나, 여기에 바로 입력해도 됩니다' : '검토 결과에 대해 물어보세요';
    if (demo !== undefined) {
      ['idle', 'thinking', 'stream', 'select'].forEach(function (k) {
        $('demo-' + k).setAttribute('aria-pressed', String(k === demo));
      });
    }
  }

  function codCard(title, meta, rows, conclusion) {
    var card = el('article', 'cod');
    card.setAttribute('aria-label', title);
    var head = el('div', 'cod-head');
    var left = el('span'); left.appendChild(el('i')); left.appendChild(el('span', null, title));
    head.appendChild(left); head.appendChild(el('span', null, meta));
    var body = el('div', 'cod-body');
    rows.forEach(function (r) {
      var row = el('div', 'cod-row'); row.appendChild(el('span', 'who', r[0])); row.appendChild(el('span', null, r[1])); body.appendChild(row);
    });
    var end = el('div', 'cod-row end'); end.appendChild(el('span', 'who', '결론')); end.appendChild(el('span', null, conclusion)); body.appendChild(end);
    card.appendChild(head); card.appendChild(body);
    return card;
  }
  function userMsg(text) { var n = el('div', 'user'); n.appendChild(el('p', null, text)); return add(n); }
  function botShell() { var n = el('div', 'bot'); n.appendChild(el('i')); var b = el('div', 'bot-body'); n.appendChild(b); add(n); return { node: n, body: b }; }
  function botMsg(text, note) {
    var s = botShell();
    renderText(s.body, text, false);
    if (note) s.body.appendChild(el('div', 'mono', '└ ' + note));
    return s;
  }

  function renderText(body, text, withCursor) {
    var keep = Array.prototype.filter.call(body.children, function (c) { return c.hasAttribute('data-keep'); });
    body.textContent = '';
    keep.filter(function (c) { return c.getAttribute('data-keep') === 'top'; }).forEach(function (c) { body.appendChild(c); });
    var list = null, last = null;
    text.split('\n').forEach(function (line) {
      if (line.indexOf('- ') === 0) {
        if (!list) { list = el('ul'); body.appendChild(list); }
        last = el('li', null, line.slice(2)); list.appendChild(last);
      } else {
        list = null;
        if (line === '-' || line === '') return;
        last = el('p', null, line); body.appendChild(last);
      }
    });
    if (withCursor) { var c = el('span', 'cursor'); c.setAttribute('aria-hidden', 'true'); (last || body).appendChild(c); }
    keep.filter(function (c) { return c.getAttribute('data-keep') === 'bottom'; }).forEach(function (c) { body.appendChild(c); });
  }

  function stepIcon() {
    var ns = 'http://www.w3.org/2000/svg';
    var svg = document.createElementNS(ns, 'svg');
    svg.setAttribute('width', '16'); svg.setAttribute('height', '16'); svg.setAttribute('viewBox', '0 0 16 16');
    svg.setAttribute('fill', 'none'); svg.setAttribute('stroke-width', '1.6'); svg.setAttribute('stroke-linecap', 'round'); svg.setAttribute('stroke-linejoin', 'round');
    svg.setAttribute('aria-hidden', 'true');
    var ring = document.createElementNS(ns, 'circle'); ring.setAttribute('cx', '8'); ring.setAttribute('cy', '8'); ring.setAttribute('r', '6.2'); ring.setAttribute('class', 'ring');
    var arc = document.createElementNS(ns, 'path'); arc.setAttribute('d', 'M8 1.8a6.2 6.2 0 0 1 6.2 6.2'); arc.setAttribute('class', 'arc');
    var tick = document.createElementNS(ns, 'path'); tick.setAttribute('d', 'M5.3 8.2l1.9 1.9 3.5-3.9'); tick.setAttribute('class', 'tick');
    svg.appendChild(ring); svg.appendChild(arc); svg.appendChild(tick);
    return svg;
  }

  // 생각하는 중: 단계를 하나씩 넘깁니다. hold 가 참이면 두 번째 단계에서 멈춰 둡니다.
  function startThinking(title, steps, hold, done) {
    setPhase('thinking');
    var s = botShell(); s.node.classList.add('live'); s.body.setAttribute('role', 'status');
    var head = el('div', 'think-head'); head.appendChild(el('b', null, title));
    var clock = el('span', 'mono', '0초'); head.appendChild(clock);
    var ol = el('ol', 'steps');
    var items = steps.map(function (t) { var li = el('li'); li.appendChild(stepIcon()); li.appendChild(el('span', null, t)); ol.appendChild(li); return li; });
    s.body.appendChild(head); s.body.appendChild(ol);
    var sec = 0; every(function () { sec += 1; clock.textContent = sec + '초'; }, 1000);
    function go(i) {
      items.forEach(function (li, k) { li.className = k < i ? 'done' : k === i ? 'now' : ''; });
      scroll();
      if (hold && i === 1) return;
      if (i >= items.length) { later(function () { clearTimers(); s.node.remove(); done(); }, 350); return; }
      later(function () { go(i + 1); }, i === items.length - 1 ? 900 : 1300);
    }
    live = { kind: 'thinking', shell: s };
    go(0);
  }

  // 답변 받는 중: SSE 로 조각이 오는 것처럼 한두 글자씩 붙입니다.
  function startStream(text, note, done) {
    setPhase('streaming');
    var s = botShell();
    var top = el('div', 'mono', '└ ' + note); top.setAttribute('data-keep', 'top'); s.body.appendChild(top);
    var status = el('div', 'mono live-line'); status.setAttribute('data-keep', 'bottom'); status.setAttribute('role', 'status');
    status.appendChild(el('i')); status.appendChild(el('span', null, '답변 받는 중 · Esc 로 멈추기')); s.body.appendChild(status);
    var i = 0;
    live = { kind: 'streaming', shell: s, status: status, text: function () { return text.slice(0, i); } };
    every(function () {
      i = Math.min(text.length, i + (text.charAt(i) === '\n' ? 1 : 2));
      renderText(s.body, text.slice(0, i), i < text.length);
      scroll();
      if (i >= text.length) { clearTimers(); status.remove(); live = null; setPhase('idle'); if (done) done(); }
    }, 45);
  }

  function stop() {
    if (!live) return;
    clearTimers();
    if (live.kind === 'thinking') {
      live.shell.node.classList.remove('live');
      live.shell.body.textContent = '';
      live.shell.body.appendChild(el('div', 'mono', '└ 멈췄습니다'));
    } else {
      live.status.remove();
      renderText(live.shell.body, live.text(), false);
      live.shell.body.appendChild(el('div', 'mono', '└ 여기서 멈췄습니다'));
    }
    live = null; setPhase('idle'); scroll();
  }

  function closeSelect() { var s = col.querySelector('.select'); if (s) s.remove(); }

  function showSelect(focus) {
    setPhase('select');
    var box = el('div', 'select'); box.setAttribute('role', 'group'); box.setAttribute('aria-labelledby', 'select-title');
    var h = el('h2', null, '검토 결과를 다시 살펴볼까요?'); h.id = 'select-title';
    box.appendChild(h); box.appendChild(el('p', 'sub', '같은 질문이 이어져서 여쭤봅니다.'));
    var opts = el('div', 'opts'), buttons = [];
    function activate(i) { buttons.forEach(function (b, k) { b.classList.toggle('is-active', k === i); }); }
    OPTIONS.forEach(function (o, i) {
      var b = el('button', 'opt'); b.type = 'button'; b.id = 'opt-' + (i + 1);
      var n = el('span', 'n', String(i + 1)); n.setAttribute('aria-hidden', 'true');
      var t = el('span', 't'); t.appendChild(el('b', null, o.title)); t.appendChild(el('small', null, o.sub));
      var k = el('kbd', null, 'Enter'); k.setAttribute('aria-hidden', 'true');
      b.appendChild(n); b.appendChild(t); b.appendChild(k);
      b.addEventListener('focus', function () { activate(i); });
      b.addEventListener('mouseenter', function () { activate(i); });
      b.addEventListener('click', function () { choose(i); });
      buttons.push(b); opts.appendChild(b);
    });
    box.appendChild(opts);
    box.appendChild(el('div', 'mono', '↑↓ 이동 · Enter 선택 · 1~3 바로 선택 · Esc 닫기'));
    box.addEventListener('keydown', function (e) {
      var at = buttons.indexOf(document.activeElement);
      if (e.key === 'ArrowDown' || e.key === 'ArrowUp') {
        e.preventDefault();
        var next = (at + (e.key === 'ArrowDown' ? 1 : buttons.length - 1)) % buttons.length;
        buttons[next < 0 ? 0 : next].focus();
      } else if (e.key === '1' || e.key === '2' || e.key === '3') { e.preventDefault(); choose(Number(e.key) - 1); }
      else if (e.key === 'Escape') { e.preventDefault(); choose(2); }
    });
    add(box); activate(0);
    if (focus) buttons[0].focus({ preventScroll: true });
    scroll();
  }

  function choose(i) {
    closeSelect();
    userMsg((i + 1) + '. ' + OPTIONS[i].title);
    if (i === 0) {
      setPhase('idle');
      botMsg('무엇이 틀렸는지 적어 주세요. 적어 주신 내용을 반영해 다시 검토합니다.');
      input.placeholder = '예: 위약금 금액을 물었는데 조항 위치만 알려줬어요';
      input.focus();
    } else if (i === 1) {
      startThinking('다시 검토하는 중', ROUNDS, false, function () {
        live = null; setPhase('idle');
        add(codCard('검토 결과 (다시 검토)', '페르소나 3명 · 3라운드', [
          ['법무', '7조 2항의 위약금은 계약 금액의 30%입니다. 과도합니다.'],
          ['재무', '30%가 적용되면 분기 현금 흐름에 부담이 됩니다.'],
          ['영업', '20%까지는 상대가 받아들일 것으로 봅니다.']
        ], '위약금은 계약 금액의 30%로 적혀 있습니다. 20%로 낮추는 수정안을 권고합니다.'));
      });
    } else {
      setPhase('idle');
      var s = botShell(); s.body.appendChild(el('div', 'mono', '└ 계속 대화합니다'));
      input.focus();
    }
  }

  function base(firstTurn) {
    clearTimers(); live = null; misses = 0; col.textContent = '';
    add(codCard('검토 결과', '페르소나 3명 · 3라운드', [
      ['법무', '7조 위약금 30%는 과도합니다. 감액 분쟁 위험이 있습니다.'],
      ['재무', '현금 흐름에 주는 영향은 크지 않습니다.'],
      ['영업', '납기 조항을 유지하면 조건 변경을 받아들일 수 있습니다.']
    ], '위약금을 20%로 낮추는 수정안을 권고합니다. 납기 조항은 그대로 둡니다.'));
    if (firstTurn) {
      userMsg('3라운드에서 법무 쪽이 왜 반대했는지 알려줘');
      botMsg('법무 페르소나는 계약서 7조의 위약금 조항이 과도하다는 이유로 반대했습니다. 위약금이 계약 금액의 30%로 적혀 있어, 분쟁이 생기면 법원이 감액할 수 있다고 봤습니다.', '검토 결과에서 답함');
    }
  }

  var scenes = {
    idle: function () { base(true); setPhase('idle', 'idle'); log.scrollTop = 0; },
    thinking: function () { base(true); userMsg(Q2); startThinking('생각하는 중', STEPS, true); setPhase('thinking', 'thinking'); },
    stream: function () {
      base(true); userMsg(Q2);
      startStream(ANSWER, '과거 검토 사례 3건 참고', function () { setPhase('idle', 'idle'); });
      setPhase('streaming', 'stream');
    },
    select: function () {
      base(false);
      userMsg('7조 위약금이 얼마로 적혀 있는지 알려줘');
      botMsg('위약금은 7조 2항에 적혀 있습니다. 법무 페르소나는 이 조항이 과도하다고 봤습니다.', '검토 결과에서 답함');
      userMsg('아니 그게 아니라 금액이 얼마냐고');
      botMsg('계약서 7조는 위약금 조항입니다. 위약금의 지급 기한은 30일입니다.', '검토 결과에서 답함');
      userMsg('그래서 정확히 얼마인지를 묻는 거야');
      showSelect(true); setPhase('select', 'select');
    }
  };

  Array.prototype.forEach.call(document.querySelectorAll('[data-demo]'), function (b) {
    b.addEventListener('click', function () { scenes[b.getAttribute('data-demo')](); });
  });
  $('new-chat').addEventListener('click', function () { scenes.idle(); input.focus(); });

  function send() {
    if (phase === 'thinking' || phase === 'streaming') { stop(); return; }
    var text = input.value.trim();
    if (!text) return;
    if (phase === 'select') closeSelect();
    input.value = '';
    userMsg(text);
    misses = /아니|다시|그게 아니라/.test(text) ? misses + 1 : 0;
    if (misses >= 2) { misses = 0; showSelect(false); setPhase('select', 'select'); return; }
    startThinking('생각하는 중', STEPS, false, function () {
      startStream(GENERIC, '검토 결과에서 답함', function () { setPhase('idle', 'idle'); });
    });
    setPhase('thinking', 'idle');
    ['thinking', 'stream', 'select', 'idle'].forEach(function (k) { $('demo-' + k).setAttribute('aria-pressed', 'false'); });
  }

  $('composer').addEventListener('submit', function (e) { e.preventDefault(); send(); });
  input.addEventListener('keydown', function (e) {
    if (e.isComposing || e.keyCode === 229) return;
    if (e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); if (phase !== 'thinking' && phase !== 'streaming') send(); }
    else if (e.key === 'Escape') { stop(); }
  });

  scenes.idle();
})();
</script>
</body>
</html>
```
