# 사이트 유형별 접근 패턴 + 실측 사례

> 접근성은 **(1) 도구마다 다르고 (2) 시간에 따라 변한다.** 아래 사례는 **2026-06-15 browsermcp 실측 스냅샷**이며
> **영구 진실이 아니다.** ✅/❌라도 쓰기 직전 1회 직접 시도(probe)로 재확인한다.
> (관련 메모리: `.serena/memories/browser-mcp-site-accessibility-probe-2026-06-15.md`, `tavily-site-accessibility-probe-2026-06`)

---

## 유형별 대응 원칙

| 유형 | 판별 신호 | 1차 대응 | 2차(사용자 협조) |
|------|----------|---------|-----------------|
| **공개·일반/SPA** | 그냥 열림 | 메인이 `navigate`→`snapshot` | — |
| **봇 감지/자동화 차단** | "이 페이지는 자동화할 수 없습니다" | 자동 진입 포기 | **사용자가 탭 열고 확장 Connect** → 메인 snapshot |
| **캡챠/Cloudflare** | "Humans only", Ray ID | 대기 무의미 | 사용자가 그 탭에서 캡챠 통과 후 알림 |
| **로그인/회원가입 벽** | authwall, 로그인 리다이렉트 | 포기 | 사용자가 그 사이트 로그인 후 알림 |
| **페이월/계정 필요** | "Become a Client", "광고 계정 없음" | 본문 숫자 포기 | 계정 생성/로그인 또는 보도자료·대체 사이트로 우회 |
| **페이지 로딩 타임아웃** | navigate WebSocket timeout | 1회 재시도 | 사용자가 로딩 완료 후 Connect, 또는 우회 |
| **스크린샷 타임아웃** | `screenshot`만 timeout(snapshot은 OK) — ★사이트 탓 아님 | **Chrome 창 포그라운드** 후 재시도(captureVisibleTab은 포커스 필요) + 빈 페이지 대조 | 그래도 안 되면 규칙0: 사용자가 값 읽기/제3자 인용 우회 결정 |
| **클릭·입력 타임아웃(SPA 조작불가)** | `click`/`type` WebSocket timeout(Google Ads류) | 자동 조작 포기 | ★분업: **사용자가 클릭·입력 → 메인이 `snapshot`으로 읽기**(보류 아님) |
| **로그인/계정 필요** | authwall, "계정 없음", 로그인 리다이렉트 | ★**"미시도" 금지** — 새 탭 띄움 | **사용자에게 로그인/계정 생성 요청** 후 분업(혼자 스킵 금지) |
| **404·이전됨** | "Not Found", "moved to", 리포 이름변경/호스트 이전 | **새 위치 추적해 이어감(규칙 5)** | 추적 실패 시에만 사용자 보고 (404="없음" 단정 금지) |

핵심1: **자동 `navigate` 차단 ≠ 영구 불가.** 쓰기 직전 probe로 재확인(예: G2·Glassdoor·Capterra는 2026-06-15엔 직접 뚫림).
핵심2: **읽기(`snapshot`)는 되는데 조작(`click`/`type`/`screenshot`)만 막히는 경우가 흔하다** → "사용자 조작 + 메인 읽기" 분업으로 진행. *조용히 보류하지 말 것*(규칙0).

---

## 실측 사례 (2026-06-15, browsermcp)

### ✅ 메인이 직접 navigate로 추출 성공 (2026-06-15 실측)
- **Apify Store** (`apify.com/store?sortBy=popularity`) — "39,909 actors", 상위 actor 사용자수·평점·리뷰수.
- **Gumroad** (`gumroad.com/discover?query=...`) — 제품명·평점(리뷰수)·가격. ※쿼리는 `/discover?query=` 형식, 홈 리다이렉트 주의.
- **Capterra** (`capterra.com/artificial-intelligence-software/`) — 카테고리별 제품·리뷰수(과거 ❌ → 직접 뚫림).
- **G2** (`g2.com/categories/ai-agents`) — ★**메모리엔 "사용자탭 필요"였으나 2026-06-15엔 자동 navigate 직접 성공**(카테고리 listing 수·리더 리뷰수). probe가 정답.
- **Glassdoor** (`glassdoor.com/Salaries/...`) — ★**메모리 "Cloudflare 차단"과 달리 직접 성공**(직군 연봉 중앙값·범위).
- **LinkedIn 채용** — **로그인된 세션이면** authwall 없이 직접 검색 성공(공고 목록·키워드). 단 "3,000+"는 상한 캡, 결과에 오탐 多.
- **사람인** (`saramin.co.kr/.../search`) — "총 N건" 공고수 정량.
- **Jobplanet** — 공고수·요구스킬·기업 리뷰수(연봉/지원만 로그인).
- **levels.fyi** — SPA + **공식 `/t/{직군}.md`·`llms.txt`** → 스크래핑보다 `.md` 우선.

### ⛔ 조작 타임아웃 — ★원인별 처리: click/type=분업 / screenshot=창 포커스(별개 원인) (규칙0·1)
- **Google Ads Keyword Planner** (`ads.google.com/aw/keywordplanner`) — navigate·`snapshot`(읽기)는 OK이나 **`click`/`type`이 100% WebSocket 타임아웃**(무거운 SPA). ★**Chrome 창 포그라운드로도 안 풀림**(screenshot의 포커스 문제와 *다른* 원인) → **분업이 유일 해법.** 막히는 건 *초기 폼 상호작용*뿐이므로 **최소 임계경로만 사용자에게 위임**한다:
    - (사용자) ① "검색량 및 예상 실적 조회하기" 카드 클릭 → ② 키워드 입력란에 키워드 붙여넣기 → ③ 위치 설정 후 **시작/검색** 클릭.
    - (메인) ④ 결과 표 렌더 후 `snapshot`으로 **검색량·경쟁·입찰가 판독·추출·분석**. 추가 *클릭* 조작(정렬·필터·페이지네이션)이 필요하면 그것도 사용자에게 위임하되 **읽기/분석은 항상 메인**.
    - 2026-06-15 실증: 6키워드(ai agent·mcp server 등) 월검색량·경쟁도 판독 성공. 선행: Google Ads 계정 필요. 신규·무캠페인 계정은 정확값 대신 **버킷 범위**("10만~100만"·"1천~1만")만 노출.
- **Google Trends** (`trends.google.com/trends/explore`) — 차트값이 JS라 접근성 트리엔 미노출 → `screenshot` 필요. ⚠️**1차의 "screenshot 2회 타임아웃"은 Trends 탓이 아니라 "Chrome 창 비포커스" 탓이었음**(2026-06-15 규명, `setup-and-troubleshooting.md §5`). → **Chrome 창을 포그라운드로 두면 `screenshot`으로 차트 정상 캡처됨**(MCP server vs AI agent 12개월 추세 실제 확보). 창 포커스로도 안 되면 규칙0대로 사용자에게 값 읽기/우회 요청.

### ⚠️ 부분/제약
- **Gartner / IDC** — 기사·트렌드·보도자료 ✅, 유료 리포트 원수치는 페이월(구독 없으면 우회).
- **404·호스트 이전 (추적 성공 사례 — 규칙 5)** — ai4privacy GitHub `pii-masking-200k`가 404였으나 **Hugging Face로 이전**된 것을 추적해 자산(Piiranha 라이선스·언어 커버리지) 회수. `Azure/PyRIT`도 archived → `microsoft/PyRIT` 정본 추적. → **404에서 멈추지 말 것.**
- **프로그래머스 채용** (`career.programmers.co.kr/job`) — navigate 2회 타임아웃(무거운 SPA). 로딩 완료 후 재시도, 또는 사람인·Jobplanet로 대체.

### 🔴 계정 생성이 선행돼야 함

> ★**(2026-06-15 반성) 계정/로그인 필요 = "미시도" 사유 아님.** 아래 항목들은 **반드시 새 탭을 띄우고 사용자에게 로그인/계정 생성을 요청**한 뒤 분업으로 진행한다. "무거우니 미시도"·"depth 판단으로 생략"으로 *혼자 닫은 것*은 규칙 0 위반이었다(SKILL.md 규칙 0 ★재발 방지). 비용을 들일지는 **사용자가 결정**한다.

- **Google Keyword Planner** — Google 로그인됐어도 **"Google Ads 계정 없음"**이면 검색량 못 봄. Ads 계정 생성 선행(생성 후엔 위 ⛔ 분업으로 입력).
- **네이버 키워드도구**(`searchad.naver.com`) — 네이버 로그인 + 검색광고 계정 생성 선행. (Keyword Planner를 한국 타겟으로 돌리면 한국 검색량을 대체로 얻을 수 있어 우회 가능)

---

## 대용량 snapshot 다루기 + ★깊이 수집 (규칙 4)

`navigate`/`snapshot` 결과가 수만 자(6만~10만 자)에 달해 파일로 저장될 수 있다(2026-06: Apify 67K·사람인 103K·Capterra 66K자). 이때:

- **grep은 "분류(triage)"용으로만.** Page Title/URL, 차단신호(`humans only|cloudflare|ray id|authwall|로봇`), 헤드라인 수치("총 N건"·상위 리뷰수)만 빠르게 확인.
- **★grep 헤드라인으로 "깊이"를 대체하지 말 것.** 분포·순위·꼬리·전체 목록(리더 집중도, 상위 vs 롱테일, 전체 가격·평점)이 결론에 필요하면 → **저장 파일을 서브에이전트(Agent 도구)에게 청크 단위로 100%까지 읽혀** 요약·인용을 회수한다. (시스템이 큰 출력 저장 시 권하는 바로 그 방법.)
- **2026-06 실패 교훈:** G2를 144페이지 중 1페이지만, Gumroad를 단일 쿼리만, 사람인을 1페이지 키워드만 보고 끝냈다 → 분포를 못 봄. *헤드라인 확인 ≠ 분포 특성화.*

### 사이트당 깊이 하한선 (미리 숫자로 정하고 todo에 박기)
- **목록형(장터·리뷰·레지스트리):** 상위 N개 + **꼬리 표본**까지. 첫 페이지로 끝내지 말고 **페이지네이션/정렬 변경**으로 분포 확인(클릭이 막히면 규칙0대로 사용자에게 페이지 넘김 요청).
- **검색형(채용·장터 검색):** 키워드 1개로 끝내지 말고 **3종 이상 교차**(예: "mcp server" + "ai agent" + "claude skill").
- **제품 단위 수치(가격·MRR·다운로드)가 중요하면:** 목록에서 멈추지 말고 **제품 상세 페이지까지** 연다.
- **수렴했다고 2차(특성화)를 건너뛰지 않는다** — "가설 확인됐으니 패스"는 satisficing, 깊이 실패의 주범.
