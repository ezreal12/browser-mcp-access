# 브라우저 MCP 설치·연결·오류 대처

자동화 브라우저 MCP는 보통 **(1) MCP 서버**와 **(2) 브라우저 확장(익스텐션)** 두 부분으로 구성된다.
이 둘이 모두 있고 "탭에 연결(Connect)"돼 있어야 도구가 동작한다.

---

## 1. 설치 안 됨 — 공식 문서 참고하여 설치 안내

세션에 브라우저 MCP 도구 자체가 없으면(도구 목록에 `browser_navigate`/`browser_snapshot`/
chrome-devtools 도구 등이 안 보이면) 설치가 필요하다. **반드시 공식 문서를 참고**해 사용자에게 안내한다.

| MCP | 공식 문서/설치 출처 | 익스텐션 |
|-----|-------------------|---------|
| **Browser MCP** (`browsermcp`) | 공식 사이트 `browsermcp.io` (문서·설치 가이드) / GitHub `BrowserMCP/mcp` | Chrome 웹스토어에서 "Browser MCP" 확장 설치 (`browsermcp.io`에 스토어 링크 게시) |
| **Chrome DevTools MCP** (`chrome-devtools`) | GitHub `ChromeDevTools/chrome-devtools-mcp` README | 별도 확장 불필요(헤드리스/CDP 기반)할 수 있음 — 문서 확인 |

> 버전·URL은 변할 수 있으므로 **추측하지 말고** 위 공식 출처를 그 자리에서 확인해 최신 설치법·정확한
> 익스텐션 URL을 사용자에게 전달한다. MCP 서버 등록은 보통 클라이언트의 MCP 설정(예: `.mcp.json`,
> `claude mcp add ...`)으로 한다 — 사용 중인 클라이언트 문서에 맞춰 안내한다.

설치를 사용자가 직접 해야 하는 명령(로그인·확장 설치 등)은 사용자에게 실행을 요청한다.

---

## 2. 설치됐으나 연결 안 됨 — 익스텐션 URL과 함께 연결 요청

도구는 있는데 호출이 실패하거나 아래 오류가 나오면 **연결(attach)** 문제다.

| 증상 | 의미 | 대응 |
|------|------|------|
| `No selected tab ID` | 확장이 어떤 탭에도 붙어 있지 않음 | 사용자에게 "**대상 탭에서 BrowserMCP 확장 아이콘 → Connect**"를 요청 |
| 도구 호출이 즉시 에러/무응답 | 확장 미연결 또는 서버 다운 | 확장 설치 여부 확인 → 미설치면 1번으로, 설치됐으면 Connect 요청 |
| `WebSocket response timeout` | 연결은 됐으나 페이지가 안 끝남 | 무거운 SPA일 수 있음 — 로딩 완료 대기 후 재시도, 또는 우회 |

**연결 요청 표준 문구(예):**
> "브라우저 MCP가 아직 탭에 연결되지 않았습니다. (1) BrowserMCP 확장이 설치돼 있는지 확인해 주세요
> (없으면 설치 URL: 공식 `browsermcp.io`의 확장 링크). (2) 데이터를 가져올 페이지를 직접 연 뒤,
> 확장 아이콘을 눌러 **Connect** 해주세요. 연결되면 알려 주시면 바로 추출하겠습니다."

연결이 확인되기 전에는 추출을 강행하지 않는다.

---

## 3. 연결 확인용 가벼운 probe

연결 여부가 의심되면 가벼운 페이지로 1회 확인한다(예: `example.com`로 navigate → snapshot 성공 시 정상).
실패하면 위 2번 절차로 넘어간다.

---

## 4. chrome-devtools MCP 등 다른 브라우저 MCP가 끊긴 경우

한 브라우저 MCP(예: `chrome-devtools`)가 세션 도중 **연결 해제**될 수 있다. 이때는 남아 있는 다른
브라우저 MCP(예: `browsermcp`)로 전환해 진행하고, 둘 다 없으면 1번(설치)·2번(연결)으로 처리한다.
"한 브라우저 MCP가 죽음 = 모든 브라우저 접근 불가"로 단정하지 말 것.

---

## 5. `browser_screenshot`만 타임아웃 (★창 포커스 문제 — 사이트 탓 단정 금지)

`snapshot`/`navigate`는 되는데 **`browser_screenshot`만 `WebSocket response timeout`** 이 나면, 그 페이지(예: 차트 사이트) 탓으로 단정하지 말 것. **2026-06-15 실측으로 근본원인 규명됨.**

- **근본원인:** `browser_screenshot`(브라우저mcp는 보통 `chrome.tabs.captureVisibleTab` 사용)은 **연결된 탭이 *포커스된 Chrome 창의 활성 탭*일 때만** 동작한다. Chrome 창이 **백그라운드/최소화**면 콜백이 안 와 30초 타임아웃 → *모든 페이지에서* 실패(빈 페이지 `example.com` 포함).
- **착시 주의:** screenshot을 무거운 SPA(예: Google Trends)에서만 시도하면 "그 사이트 탓"으로 오진단하기 쉽다. 실제론 도구가 *어디서도* 안 됐던 것(창이 뒤에 있어서).
- **분별 테스트(1분):** ① 빈 페이지로 navigate(`example.com`) → ② `screenshot`. 여기서도 타임아웃이면 **사이트 무관** → ③ 사용자에게 **"Chrome 창을 맨 앞으로(포그라운드) 띄워 달라"** 요청 → ④ 재시도하면 대개 정상 캡처.
- **`snapshot`과의 차이:** `snapshot`(접근성 트리, 텍스트)은 포커스 불필요 → 항상 OK. `screenshot`(래스터 캡처)은 포커스 필요. **"snapshot은 되는데 screenshot만 죽음" = 이 문제의 전형 시그니처**(외부 동일 사례: OpenClaw 이슈 #54148).
- **언제 굳이 screenshot이 필요한가:** 차트·캔버스처럼 **값이 접근성 트리에 안 잡히는 시각 데이터**. 이때 창 포그라운드로 캡처하면 읽을 수 있다(2026-06-15 Google Trends "MCP server vs AI agent" 12개월 추세 차트 실제 확보).
