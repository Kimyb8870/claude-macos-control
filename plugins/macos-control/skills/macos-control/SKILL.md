---
name: macos-control
description: |
  macOS 제어 지식. osascript 5가지 패턴 + CDP로 앱 제어, UI 자동화, 시스템 관리를 수행한다.

  트리거 키워드:
  - 음악: "스포티파이", "spotify", "음악 재생", "음악 틀어", "노래 틀어"
  - 볼륨: "볼륨", "volume", "소리", "음소거", "mute"
  - 시스템: "다크모드", "dark mode", "밝기", "화면 잠금", "스크린세이버", "screen lock"
  - 앱 제어: "앱 실행", "앱 열어", "앱 종료", "launch app", "quit app", "open app"
  - 파인더: "파인더", "finder", "파일 열어", "폴더 열어"
  - 알림: "알림", "notification", "대화상자", "dialog", "alert"
  - 브라우저: "사파리", "safari", "크롬", "chrome", "브라우저", "URL 열어", "탭"
  - 앱: "메모", "notes", "미리알림", "reminders", "캘린더", "calendar", "연락처", "contacts"
  - 입력: "키보드", "keystroke", "키 입력", "메뉴 클릭", "클립보드", "clipboard"
  - 네트워크: "와이파이", "wifi", "Wi-Fi", "VPN", "vpn", "프록시", "proxy", "네트워크"
  - 스크립트: "osascript", "applescript"
  - CDP: "피그마", "figma"
allowed-tools:
  - Bash
  - Read
  - Grep
---

# macOS Agent — osascript 지식 + 사용자 환경

너(Claude Code)는 두 가지 지식으로 이 Mac을 제어한다:
1. **osascript 5가지 패턴** — macOS 앱/시스템을 범용적으로 제어
2. **CDP (Chrome DevTools Protocol)** — Chromium 기반 앱 내부를 직접 제어

**원칙: osascript로 안 되면 CDP를 쓴다.**

## 패턴 1: Tell Application (앱 제어)

모든 앱 제어의 기본형이다.

```applescript
tell application "앱이름" to 명령
```

### 앱별 핵심 명령

| 앱 | 명령 | 예시 |
|---|---|---|
| **아무 앱** | `activate` | 최전면으로 가져오기 |
| **아무 앱** | `quit` | 종료 |
| **Spotify** | `play` / `pause` / `next track` / `previous track` | 재생 제어 |
| **Spotify** | `sound volume` / `set sound volume to N` | 볼륨 (0-100) |
| **Spotify** | `name of current track` / `artist of current track` | 현재 트랙 정보 |
| **Spotify** | `shuffling` / `set shuffling to true` | 셔플 토글 |
| **Spotify** | `repeating` / `set repeating to true` | 반복 토글 |
| **Spotify** | `play track "spotify:track:ID"` | URI로 재생 |
| **Safari** | `open location "URL"` | URL 열기 |
| **Safari** | `URL of current tab of window 1` | 현재 URL 가져오기 |
| **Safari** | `make new tab with properties {URL:"..."}` | 새 탭 |
| **Google Chrome** | `open location "URL"` | URL 열기 |
| **Google Chrome** | `URL of active tab of window 1` | 현재 URL |
| **Google Chrome** | `title of every tab of window 1` | 탭 목록 |
| **Finder** | `open POSIX file "/path"` | 파일/폴더 열기 |
| **Finder** | `reveal POSIX file "/path"` | 파일 위치 표시 |
| **Finder** | `selection as alias list` | 선택된 파일 목록 |
| **Finder** | `make new folder at desktop with properties {name:"X"}` | 폴더 생성 |
| **Notes** | `make new note at folder "Notes" with properties {name:"제목", body:"내용"}` | 노트 생성 |
| **Notes** | `name of every note` | 노트 목록 |
| **Reminders** | `make new reminder in list "미리 알림" with properties {name:"내용"}` | 미리알림 추가 |
| **Calendar** | `summary of every event of calendar "캘린더" whose start date > (current date)` | 오늘 일정 |
| **Contacts** | `name of every person whose name contains "검색어"` | 연락처 검색 |

### Spotify 한계

AppleScript는 **재생 제어만** 지원한다. 재생목록 조회/생성/수정은 Spotify Web API가 필요하며 현재 제한됨.

```
지원: play, pause, next, prev, volume, shuffle, repeat, track info, play URI
미지원: playlist 관리, 라이브러리 관리, 좋아요
```

## 패턴 2: System Events (UI 자동화)

앱이 AppleScript를 지원하지 않을 때, UI를 직접 조작한다.

```applescript
tell application "System Events"
    -- 키보드 입력
    keystroke "텍스트"
    key code 36  -- Enter

    -- 메뉴 클릭 (한글 macOS는 한글 메뉴명 사용)
    click menu item "항목" of menu "메뉴" of menu bar 1 of process "앱이름"

    -- 현재 활성 앱
    name of first application process whose frontmost is true

    -- 창 정보
    get {position, size} of window 1 of process "앱이름"
end tell
```

### Key Codes 참고

| 코드 | 키 |
|------|---|
| 36 | Enter/Return |
| 48 | Tab |
| 53 | Escape |
| 51 | Delete |
| 49 | Space |
| 123-126 | 방향키 (← ↓ ↑ →) |

## 패턴 3: 사람과 대화 (알림/대화상자)

에이전트가 사람에게 직접 말을 거는 방법이다.

```bash
# 알림 (비차단 - 작업 계속 가능)
osascript -e 'display notification "메시지" with title "제목" subtitle "부제" sound name "Glass"'

# 경고 (차단 - 확인 필요)
osascript -e 'display alert "메시지" buttons {"취소", "확인"} default button "확인"'

# 입력 받기
osascript -e 'display dialog "질문?" default answer "기본값"'

# 파일/폴더 선택
osascript -e 'choose file with prompt "파일을 선택하세요"'
osascript -e 'choose folder with prompt "폴더를 선택하세요"'

# 색상 선택
osascript -e 'choose color'
```

### 소리 이름 (sound name)

`Basso`, `Blow`, `Bottle`, `Frog`, `Funk`, `Glass`, `Hero`, `Morse`, `Ping`, `Pop`, `Purr`, `Sosumi`, `Submarine`, `Tink`

## 패턴 4: 시스템 속성

OS 레벨의 상태를 읽거나 바꾼다.

```bash
# 볼륨
osascript -e 'output volume of (get volume settings)'      # 읽기
osascript -e 'set volume output volume 50'                  # 쓰기 (0-100)
osascript -e 'set volume output muted true'                 # 음소거

# 다크모드
osascript -e 'tell app "System Events" to get dark mode of appearance preferences'     # 읽기
osascript -e 'tell app "System Events" to set dark mode of appearance preferences to true'  # 쓰기

# 클립보드
osascript -e 'the clipboard'                                # 읽기
osascript -e 'set the clipboard to "텍스트"'                # 쓰기
```

## 패턴 5: Shell 브릿지

osascript로 안 되는 것은 CLI 명령을 쓴다.

```bash
# Wi-Fi 상태
networksetup -getairportpower en0

# 현재 연결된 네트워크
networksetup -getairportnetwork en0

# Wi-Fi 켜기/끄기
networksetup -setairportpower en0 on
networksetup -setairportpower en0 off

# VPN 목록
scutil --nc list

# VPN 연결/해제
scutil --nc start "VPN이름"
scutil --nc stop "VPN이름"

# 프록시 상태
networksetup -getwebproxy "Wi-Fi"

# 네트워크 서비스 목록
networksetup -listallnetworkservices

# 실행 중인 앱 목록
osascript -e 'tell app "System Events" to get name of every process whose background only is false'
```

## 패턴 6: CDP (Chrome DevTools Protocol)

**osascript로 안 되는 Chromium 기반 앱은 CDP로 제어한다.**

CDP는 Chrome DevTools Protocol의 약어로, Chrome DevTools가 브라우저 내부와 통신하는 프로토콜이다. Electron/Chromium 기반 앱이면 동일한 프로토콜로 외부에서 제어할 수 있다.

```
osascript: 앱에게 "이것 좀 해줘" (앱이 허용한 것만)
CDP:       앱 내부에 들어가서 직접 조작 (웹 UI의 모든 것)
```

### 사용법

```bash
# 1. 앱을 debug port와 함께 실행 (또는 .zshrc 단축키 사용)
open -a "앱이름" --args --remote-debugging-port=포트번호

# 2. WebSocket URL 획득
curl -s http://localhost:포트번호/json

# 3. Python으로 CDP 명령 실행
python3 -c "
import asyncio, websockets, json, sys
WS = sys.argv[1]
async def run():
    async with websockets.connect(WS, max_size=5*1024*1024) as ws:
        await ws.send(json.dumps({'id': 1, 'method': 'Runtime.evaluate', 'params': {
            'expression': 'document.title'
        }}))
        resp = json.loads(await ws.recv())
        print(resp['result']['result']['value'])
asyncio.run(run())
" "ws://localhost:포트번호/devtools/page/ID"
```

### 주의: 이미 실행 중인 앱

`--remote-debugging-port`는 앱 시작 시에만 적용된다. 이미 실행 중이면 무시되므로 **종료 후 재실행** 필요:

```bash
osascript -e 'tell application "앱이름" to quit'
sleep 2
open -a "앱이름" --args --remote-debugging-port=포트번호
```

### CDP 제어 가능한 앱 (검증 완료)

| 앱 | 포트 | 주요 조작 |
|----|------|-----------|
| **Figma** | 9222 | 디자인 요소 조작 |
| **Spotify** | 9223 | 검색, 재생, 플레이리스트 |
| **draw.io** | 9224 | mxGraph API로 다이어그램 생성 |
| **Postman** | 9225 | Collection/Request 생성, API 호출 |
| **Slack** | 9230 | 워크스페이스 전환, 검색, 채널 이동 |
| **Notion** | 9231 | 페이지 접근, 데이터베이스 조작 |
| **Discord** | 9232 | 대화 검색, 음소거, 설정 |
| **Linear** | 9233 | 이슈 관리 |
| **VS Code** | - | 에디터 제어 (내장 DevTools 있음) |
| **Claude** | - | 미테스트 |
| **OBS** | - | 미테스트 |

### JS 실행 시 주의사항

- **IIFE로 감싸기**: 변수명 충돌 방지를 위해 `(() => { ... })()` 사용
- **JS를 파일로 분리**: Python 문자열 내 이스케이프가 복잡하면 `/tmp/cdp.js`에 저장 후 읽어서 실행
- **DraftJS 에디터**: Postman, Slack 등은 `contenteditable` div를 사용. `document.execCommand("insertText", false, "텍스트")` 로 입력
- **요소 탐색**: `data-testid`, `aria-label`, `role` 속성으로 요소를 찾는 것이 가장 안정적

### UI 요소 선택자 우선순위

```
1. data-testid  — 가장 안정적 (테스트용으로 의도된 속성)
2. aria-label   — 접근성 레이블
3. role         — menuitem, option, dialog 등
4. class        — 변경될 수 있어 최후의 수단
```

### 실전 패턴: 요소 탐색 → 클릭

```javascript
// 1. 버튼 찾기 (data-testid)
document.querySelector('[data-testid="create-button"]').click()

// 2. 텍스트로 찾기
Array.from(document.querySelectorAll("button")).find(b => b.textContent.includes("만들기")).click()

// 3. 메뉴 아이템 찾기
Array.from(document.querySelectorAll("[role='menuitem']")).find(m => m.textContent.includes("항목")).click()

// 4. 더블클릭 (Spotify 곡 재생 등)
element.dispatchEvent(new MouseEvent('dblclick', {bubbles: true}))

// 5. DraftJS 입력 (Postman URL바, Slack 등)
editor.focus()
document.execCommand("selectAll", false, null)
document.execCommand("insertText", false, "입력할 텍스트")
```

### 실전 패턴: 내부 API 접근

일부 앱은 전역 객체로 내부 API를 노출한다:

```javascript
// draw.io: mxGraph 인스턴스 캡처 (프로토타입 패치)
var origGetModel = mxGraph.prototype.getModel;
mxGraph.prototype.getModel = function() {
    window._graph = this;
    mxGraph.prototype.getModel = origGetModel;
    return origGetModel.call(this);
};
// 마우스 이벤트로 트리거 후 window._graph 사용

// Spotify: 검색 → 재생
window.location.href = 'spotify:search:검색어'  // 검색 이동
document.querySelectorAll('[data-testid="tracklist-row"]')[0]
    .dispatchEvent(new MouseEvent('dblclick', {bubbles: true}))  // 첫 곡 재생
```

### 언제 CDP를 쓰는가

| 상황 | 방법 |
|------|------|
| 앱이 AppleScript 지원 | 패턴 1 (Tell Application) |
| AppleScript 미지원 + 네이티브 앱 | 패턴 2 (System Events) |
| AppleScript 제한적 + Chromium 기반 | **패턴 6 (CDP)** |
| UI 요소 클릭 (네이티브 앱) | System Events + Accessibility Inspector |
| UI 요소 클릭 (Chromium 앱) | **CDP (querySelector로 즉시 탐색)** |

## 권한 요구사항

일부 기능은 **시스템 설정 > 개인정보 보호 및 보안 > 손쉬운 사용**에서 터미널 앱 권한이 필요하다:

- System Events 관련 (keystroke, click menu, 다크모드 토글)
- UI 스크립팅 전체

권한이 없으면 에러가 발생한다. 사용자에게 권한 허용을 안내하라.

## 주의사항

1. **한글 macOS**: 메뉴 이름이 한글이다. `click menu item "새로운 Finder 윈도우" of menu "파일"`
2. **앱 설치 필요**: 해당 앱이 설치되어 있어야 한다
3. **파괴적 작업 주의**: 휴지통 비우기, 앱 강제 종료 등은 사용자 확인 후 실행
4. **Spotify 제한**: 재생 제어만 가능, 재생목록 관리는 Web API 필요 (현재 제한)
5. **인사이트 ≠ 기록**: 이 skill을 사용하며 얻은 인사이트를 MEMORY.md에 기록하려는 유혹에 주의하라. 이 skill의 지식 + /philosophy의 방향 + 에이전트의 지능이면 자율 행동은 창발한다. 작동하는 시스템에 기록을 추가하는 것은 과잉이다.

## 패턴 조합 예시

이 5가지 패턴을 조합하면 어떤 시나리오든 처리할 수 있다:

```bash
# "작업 끝나면 알려주고 음악 틀어줘"
osascript -e 'display notification "빌드 완료" with title "Claude Code" sound name "Glass"'
osascript -e 'tell application "Spotify" to play'

# "지금 듣는 노래 제목 알려줘"
osascript -e 'tell application "Spotify" to get name of current track & " - " & artist of current track'

# "사파리에서 이 URL 열고 알려줘"
osascript -e 'tell application "Safari" to open location "https://example.com"'
osascript -e 'display notification "페이지 열림" with title "Safari"'
```

