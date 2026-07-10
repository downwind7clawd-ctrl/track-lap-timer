# 스펙 문서 — 운동장 5바퀴 타이머

이 문서는 타이머의 기능 명세와 내부 아키텍처를 정리한 것으로, 다음 업그레이드 시
코드 어디를 고쳐야 할지 빠르게 찾기 위한 레퍼런스입니다.

---

## 1. 개요

- 목적: 운동장 5바퀴 주행 시, 설정한 목표 시간 대비 실제 기록을 측정하는 웹 타이머
- 형태: 단일 `index.html` (빌드 없음, 정적 호스팅)
- 대상 환경: 데스크톱/모바일 크롬 (안드로이드 포함)

---

## 2. 기능 명세

| 기능 | 동작 |
|------|------|
| 랩 설정 | 5개 랩의 목표 시간을 `분:초`로 편집, 기본값 존재 |
| 시작 | 설정 화면 → 실행 화면 전환, Lap 1부터 카운트다운 |
| 카운트다운 | 각 랩 목표 시간부터 0까지 감소, 진행바 + pip 표시 |
| 음성 안내 | 남은 시간 10초~0초 구간에서 `10,9,…,0` TTS 음성 + 비프 |
| 컴플리트 | 하단 버튼 클릭 시 현재 랩 기록 후 다음 랩 이동 |
| 오버타임 | 0 도달 후에도 계속 카운트, `+M:SS` 빨강 표시, 기록에 초과분 반영 |
| 일시정지/재개 | 타이머 멈춤/이어하기 |
| 결과 | 랩별 목표/기록/차이(단축·초과) + 합계 테이블 |
| 복사하기 | 결과 텍스트를 클립보드에 복사 |
| 다시 | 설정 화면으로 복귀 |

---

## 3. 데이터 모델

### 기본 랩 설정 — `DEFAULT_LAPS`

```js
const DEFAULT_LAPS = [
  { name: "Lap 1", target: 80 },
  { name: "Lap 2", target: 80 },
  { name: "Lap 3", target: 80 },
  { name: "Lap 4", target: 120 },
  { name: "Lap 5", target: 70 },
];
```

- `target`: 초(second) 단위 정수
- 랩 수를 바꾸려면 이 배열만 수정하면 됨 (UI·로직이 `laps.length`에 따라 동작)

### 런타임 상태

| 변수 | 의미 |
|------|------|
| `laps` | 편집된 랩 배열 (복사본) |
| `current` | 현재 랩 인덱스 |
| `endTime` | 카운트다운 종료 시각(epoch ms) — 타임스탬프 기준 |
| `remaining` | 남은 시간(초), 음수면 오버타임 |
| `running` / `paused` | 실행/일시정지 플래그 |
| `spokenSecond` | 중복 TTS 방지용 마지막 발화 초 |
| `results` | `{name, target, actual}` 배열 (actual: 실제 경과 초) |

### 기록 계산

```
actual = round(target - remaining)
diff   = actual - target   // 음수=단축(빨라짐), 양수=초과(느림)
```

---

## 4. 타이머 동작 로직

- **타임스탬프 기반**: `remaining = (endTime - Date.now()) / 1000`
  - setInterval(100ms)는 표시 갱신용일 뿐, 정확한 시간은 항상 `Date.now()`에서 파생
  - 메인 스레드가 쓰로틀링돼도 오차 없음
- **오버타임**: `remaining < 0` 이면 `+MM:SS` 형태로 표시, 기록에 초과분 그대로 반영
- **자동 완료 없음**: 0 도달 시 자동 기록하지 않고, 사용자가 컴플리트를 눌러야 기록
  - 0 도달 시 TTS "0" 1회 + "목표 초과" 안내, 이후 빨강 오버타임 표시
- **일시정지**: `remaining`을 저장하고 인터벌 정지, 재개 시 `endTime` 재계산

### 주요 함수

| 함수 | 역할 |
|------|------|
| `startLap(i)` | i번 랩 시작 (endTime 세팅, 비프 예약, 웨이크락) |
| `tick()` | 100ms마다 remaining 갱신, 10~0 TTS 발화 |
| `updateTimer()` | 타이머 표시/진행바 갱신 (오버타임 분기 포함) |
| `completeLap()` | 현재 랩 기록 후 다음 랩 또는 finish() |
| `finish()` | 결과 테이블 렌더 |
| `buildCopyText()` | 클립보드용 텍스트 생성 |

---

## 5. 사운드 / 백그라운드 아키텍처

### 레이어

1. **Screen Wake Lock** (`requestWake()`)
   - 실행 중 화면 꺼짐 방지. `visibilitychange` 시 재획득.
2. **무음 오디오 루프 + MediaSession** (`startSilentLoop()`, `setupMediaSession()`)
   - 0.2초 무음 WAV를 `loop` 재생 → 브라우저가 "미디어 재생 중"으로 취급
   - 최소화 상태에서도 오디오 스택 생존, 잠금 화면 미디어 컨트롤 노출
3. **Web Audio 절대시간 비프 예약** (`scheduleCountdownBeeps()`, `beepAt(when)`)
   - 10~0 비프를 `audioCtx.currentTime + offset` 으로 절대 시각 예약
   - 메인 스레드 쓰로틀링과 무관하게 정확한 시각에 울림
   - 일시정지 시 `clearScheduledBeeps()` 로 취소, 재개 시 재예약
4. **TTS 음성** (`speak()`)
   - 포그라운드에서만 안정적. 백그라운드/잠금 시 생략 가능

### 오디오 컨텍스트

- `audioCtx` 는 지연 생성, `suspended` 상태면 `resume()`
- `ensureAudio()` 로 시작/재개/visibilitychange 지점에서 항상 활성 보장

---

## 6. 브랜치 / 배포 전략

- `lap-timer`: 개발 브랜치 (소스)
- `gh-pages`: GitHub Pages 배포 브랜치
- 배포: `lap-timer` 커밋 후 `git push origin lap-timer:gh-pages`
- Pages URL: `https://downwind7clawd-ctrl.github.io/track-lap-timer/`

> 주의: `git push origin gh-pages` (로컬 gh-pages 브랜치 기준) 가 아니라,
> `lap-timer:gh-pages` (refspec) 로 푸시해야 최신 소스가 배포됩니다.

---

## 7. 알려진 한계

- 안드로이드 크롬 **강제 화면 잠금** 시 웹 오디오/TTS 정지 (웨이크락이 막지 못함)
- 백그라운드에서 TTS 숫자 안내 생략 가능 (비프는 울림)
- 완전한 잠금 상태 음성은 PWA + 포그라운드 서비스 필요

---

## 8. 향후 업그레이드 체크리스트

- [ ] **랩 수 동적 추가/삭제**: `DEFAULT_LAPS` 배열 + 설정 UI(`renderSetup`) 수정
- [ ] **랩 이름 커스텀**: `laps[i].name` 입력란 추가
- [ ] **진동 알림**: `navigator.vibrate()` 를 `beepAt` 시점에 호출
- [ ] **오디오 파일 사운드**: `beepAt` 대신 `<audio>` 샘플 재생
- [ ] **기록 영속화**: `localStorage` 에 `results` 저장/이력 보기
- [ ] **PWA化**: `manifest.json` + Service Worker 추가 → 잠금 상태 오디오 강화
- [ ] **테마 변경**: CSS `:root` 변수(`--cream/--coral/--navy`)만 교체
- [ ] **다국어**: `speak()` lang, UI 문자열 분리
