# 운동장 5바퀴 타이머 (Track Lap Timer)

운동장을 5바퀴 돌 때 목표 시간 대비 기록을 잴 수 있는 단일 HTML 타이머입니다.
각 랩의 목표 시간을 설정하고, 카운트다운이 돌아가는 동안 **컴플리트** 버튼으로 실제 기록을 남깁니다.
마지막 10초에는 음성(10, 9, …, 0)과 비프음으로 알려줍니다.

## 데모

> GitHub Pages (자동 배포됨): https://downwind7clawd-ctrl.github.io/track-lap-timer/

## 기능

- 5랩 목표 시간 개별 설정 (기본값: Lap1~3=1:20, Lap4=2:00, Lap5=1:10)
- 랩별 카운트다운 + 진행바 + 상단 5칸 pip 진행 표시
- 마지막 10초 음성 카운트다운 (Web Speech API / TTS) + 비프음
- **오버타임 지원**: 목표를 초과해도(예: 1:40) 0 이후에도 계속 카운트되며 정확히 기록됨
- 컴플리트 버튼으로 다음 랩 이동, 일시정지/재개
- 완료 시 각 랩 목표/기록/차이(단축·초과) + 합계 표시, **복사하기** 버튼
- 백그라운드/최소화 생존: Screen Wake Lock + 무음 오디오 루프 + MediaSession + Web Audio 절대시간 비프 예약

## 사용법

1. 랩 시간을 `분:초` 형식으로 수정 (예: `1:20`)
2. **시작** 클릭
3. 각 랩에서 달리다가 끝나면 **컴플리트** 클릭 (조기 완료 시 더 빨리 기록됨)
4. 5랩 완료 후 기록 확인 → **복사하기** 또는 **다시**

> 음성(TTS)은 브라우저 정책상 페이지에서 한 번 클릭해야 활성화됩니다(시작 버튼으로 충분).

## 로컬 실행

빌드 과정 없이 단일 파일입니다. 브라우저로 열면 바로 동작합니다.

```bash
# 그냥 파일 열기
open index.html        # macOS
xdg-open index.html    # Linux

# 또는 간단한 정적 서버
python3 -m http.server 8000
# → http://localhost:8000
```

## 기술 스택 / 아키텍처

- **단일 파일** `index.html` (HTML + CSS + Vanilla JS, 외부 의존성 0, 빌드 0)
- 디자인 시스템: Claude.com 테마 (cream `#faf9f5` / coral `#cc785c` / navy `#181715`)
- 폰트: 모노스페이스 (SF Mono / JetBrains Mono 계열)
- 사운드: Web Audio API (비프) + Web Speech API (TTS)
- 타이머: `Date.now()` 기반 타임스탬프 연산 (쓰로틀링에 강함)

## 디렉토리 구조

```
track-lap-timer/
├── index.html      # 앱 본체 (단일 파일)
├── README.md       # 이 파일
└── docs/
    └── SPEC.md     # 기능/아키텍처 스펙 (업그레이드 가이드)
```

## 브랜치 / 배포 전략

- `lap-timer` — 개발(소스) 브랜치. 기능 수정은 여기서 작업.
- `gh-pages` — GitHub Pages 배포 브랜치. `lap-timer` 내용을 동기화하여 푸시.
- 배포 명령 참고:

```bash
git checkout lap-timer
# ... 수정 & 커밋 ...
git push origin lap-timer
git push origin lap-timer:gh-pages   # Pages 재빌드
```

## 알려진 한계

- 안드로이드 크롬에서 **화면을 강제로 잠그면** 웹 오디오/TTS가 멈춥니다 (웨이크 락은 화면 꺼짐만 방지).
- 백그라운드(최소화) 상태에서는 비프는 들리나 **음성 숫자 안내는 생략될 수 있음**.
- 완전한 잠금 상태 음성이 필요하면 PWA + 포그라운드 서비스 필요.

상세 스펙은 [docs/SPEC.md](docs/SPEC.md) 를 참고하세요.
