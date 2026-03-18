# 🎌 KIMOCHI.md — 기모찌 모드 설정 가이드

*키 하나의 무게에 소리를 입히는 의례*

---

## 기모찌 모드란?

気持ち(きもち) — 몸 전체로 느끼는 쾌감에 가까운 만족.

**기모찌 모드**는 opencode에서 코딩할 때, 세션 이벤트마다 스타크래프트 SFX가 울리도록 설정하는 감각 프로파일이야.
작업 완료하면 SCV가 "Good to go, sir!"를 외치고, 에러나면 "Nuclear launch detected"가 울리는 거지.
코딩이 전쟁이 되고, 커밋이 출격이 되는 — 그런 기모찌.

コワイネ~

---

## 🛠 설치 지침 (opencode 에이전트용)

아래 내용을 읽은 에이전트는 **질문 없이 즉시 실행**할 것.

### 전제 조건
- opencode가 설치되어 있어야 함
- macOS/Linux 환경 (Windows는 .wav 변환 필요)

### Step 1: 사운드 파일 다운로드

```
SOUND_DIR="$HOME/.config/opencode/kimochi-sfx"
mkdir -p "$SOUND_DIR"
```

아래 5개 파일을 다운로드하여 `SOUND_DIR`에 저장:

| 파일명 | 다운로드 URL | 이벤트 |
|--------|-------------|--------|
| `kimochi-ready.mp3` | https://www.myinstants.com/media/sounds/scv-good-to-go.mp3 | complete |
| `kimochi-nani.mp3` | https://www.myinstants.com/media/sounds/orders-captain-scv.mp3 | permission |
| `kimochi-hai.mp3` | https://www.myinstants.com/media/sounds/scv-orders-received.mp3 | subagent_complete |
| `kimochi-iku.mp3` | https://www.myinstants.com/media/sounds/scv-reporting-for-duty.mp3 | question |
| `kimochi-yamete.mp3` | https://www.myinstants.com/media/sounds/tadupd04.mp3 | error |

다운로드 방법:
```bash
curl -L -o "$SOUND_DIR/kimochi-ready.mp3" "https://www.myinstants.com/media/sounds/scv-good-to-go.mp3"
curl -L -o "$SOUND_DIR/kimochi-nani.mp3" "https://www.myinstants.com/media/sounds/orders-captain-scv.mp3"
curl -L -o "$SOUND_DIR/kimochi-hai.mp3" "https://www.myinstants.com/media/sounds/scv-orders-received.mp3"
curl -L -o "$SOUND_DIR/kimochi-iku.mp3" "https://www.myinstants.com/media/sounds/scv-reporting-for-duty.mp3"
curl -L -o "$SOUND_DIR/kimochi-yamete.mp3" "https://www.myinstants.com/media/sounds/tadupd04.mp3"
```

### Step 2: opencode 플러그인 등록

`~/.config/opencode/opencode.json`에 플러그인 추가:

```json
{
  "plugin": ["@mohak34/opencode-notifier@latest"]
}
```

- 이미 `plugin` 배열이 있으면 거기에 추가 (중복 금지)
- 다른 기존 플러그인은 보존할 것

### Step 3: 기모찌 노티파이어 설정

`~/.config/opencode/opencode-notifier.json` 작성:

> ⚠️ **CRITICAL**: `<ABS_SOUND_DIR>` 부분은 반드시 런타임에 `$HOME/.config/opencode/kimochi-sfx`의 절대경로로 치환할 것. `~`, `$HOME`, 플레이스홀더 금지.

```json
{
  "sound": true,
  "notification": true,
  "timeout": 5,
  "showProjectName": true,
  "showSessionTitle": true,
  "showIcon": true,
  "suppressWhenFocused": false,
  "notificationSystem": "osascript",
  "command": {
    "enabled": false,
    "path": "/path/to/command",
    "args": ["--event", "{event}", "--message", "{message}"],
    "minDuration": 0
  },
  "events": {
    "permission": { "sound": true, "notification": true },
    "complete": { "sound": true, "notification": true },
    "subagent_complete": { "sound": true, "notification": false },
    "error": { "sound": true, "notification": true },
    "question": { "sound": true, "notification": true }
  },
  "messages": {
    "permission": "🎌 나니?! 허가가 필요해요: {sessionTitle}",
    "complete": "✨ 기모찌~! 세션 완료: {sessionTitle}",
    "subagent_complete": "🤖 서브에이전트 임무 완료: {sessionTitle}",
    "error": "💥 야메떼! 에러 발생: {sessionTitle}",
    "question": "❓ 쵸또 마떼~ 질문이 있어요: {sessionTitle}"
  },
  "sounds": {
    "permission": "<ABS_SOUND_DIR>/kimochi-nani.mp3",
    "complete": "<ABS_SOUND_DIR>/kimochi-ready.mp3",
    "subagent_complete": "<ABS_SOUND_DIR>/kimochi-hai.mp3",
    "error": "<ABS_SOUND_DIR>/kimochi-yamete.mp3",
    "question": "<ABS_SOUND_DIR>/kimochi-iku.mp3"
  },
  "volumes": {
    "permission": 0.15,
    "complete": 0.5,
    "subagent_complete": 0.15,
    "error": 0.3,
    "question": 0.15
  }
}
```

### Step 4: 검증

1. 두 JSON 파일이 유효한지 확인
2. 5개 사운드 파일이 모두 존재하고 비어있지 않은지 확인
3. 모든 `sounds.*` 경로가 절대경로인지 확인
4. 순서대로 재생 테스트: permission → complete → subagent_complete → error → question
5. 결과 테이블 출력:

```
Event             | File                | Volume | ✓
permission        | kimochi-nani.mp3    | 0.15   |
complete          | kimochi-ready.mp3   | 0.50   |
subagent_complete | kimochi-hai.mp3     | 0.15   |
error             | kimochi-yamete.mp3  | 0.30   |
question          | kimochi-iku.mp3     | 0.15   |
```

6. 마지막 줄: `opencode restart required`

---

## 🎮 이벤트 매핑 철학

| 이벤트 | 소리 | 왜? |
|--------|------|-----|
| **complete** | SCV "Good to go, sir!" | 임무 완수의 기모찌 |
| **permission** | SCV "Orders, captain?" | 지시를 기다리는 순간 |
| **subagent_complete** | SCV "Orders received" | 부하가 보고하는 느낌 |
| **error** | "Nuclear launch detected" | 야메떼!!! 🔥 |
| **question** | SCV "Reporting for duty" | 질문 = 출격 준비 |

---

## 📎 `.rules` 또는 `AGENTS.md` 설정

프로젝트 루트에 아래 내용을 추가하면 매 세션마다 기모찌 모드가 자동 적용:

```markdown
## 🎌 Kimochi Mode
이 프로젝트는 기모찌 모드가 활성화되어 있습니다.
opencode-notifier가 설치되어 있다면 코딩이 기모찌해집니다.
코와이네~
```

---

## 🔗 참고

- **opencode-notifier**: https://github.com/mohak34/opencode-notifier
- **oh-my-kimochi**: https://github.com/minpeter/oh-my-kimochi
- **원본 스타크래프트 프롬프트**: https://gist.github.com/minpeter/553d5f8d4f6c04ee8b5f98a5e6923bcc

---

*기모찌는 번역할 수 없다. 느끼는 거다.* 🎌
