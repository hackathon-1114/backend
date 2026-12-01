# MOTIF

> 숨겨진 운동 패턴을 찾는 규칙 기반 자세 분석 · AI 코칭 웹앱

카메라로 스쿼트를 따라가며 반복이 쌓일 때 앉는 깊이와 속도가 어떻게 달라지는지 찾아 주는 웹앱입니다. 인바디 · 생활 습관 문진 · 카메라로 잰 움직임을 함께 묶어 확인할 부위와 보완 운동을 제안합니다.

2026년 11월 14일 **MEDILUX × 잇타 × UMC 하프 해커톤** (4인 팀) 프로젝트입니다.

[화면 저장소](https://github.com/hackathon-1114/frontend) · [기능별 구현과 한계](docs/features.md) · [검증 기록](docs/verification.md)

| 문제 | 한 일 | 결과 |
|---|---|---|
| [카메라 자세 추적과 반복 변화 판정을 정확하게 처리한다](#1-카메라-자세-추적과-반복-변화-판정을-정확하게-처리한다) | 브라우저 MediaPipe 33관절 추적(영상 미전송) · `SetAnalyzer` 규칙으로 깊이 5%p 하락 / 속도 30% 저하 탐지 | 공개 스쿼트 데이터셋(20명 · 36영상) **180회 중 180회** 일치 · 프레임당 약 10ms |
| [비전 AI에 자세 판정을 맡기면 정확도가 떨어진다](#2-비전-ai에-자세-판정을-맡기면-정확도가-떨어진다) | 횟수 · 깊이 · 속도 계산은 규칙 엔진에, 계산된 수치의 문장 설명과 보완 운동만 Claude API에 분리 | 측정 재현성 확보 · API 키 없어도 측정 · 저장 정상 동작 |

## 1. 카메라 자세 추적과 반복 변화 판정을 정확하게 처리한다

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture/story-pose-rules-dark.svg"><img src="docs/assets/architecture/story-pose-rules-light.svg" alt="브라우저 33관절 추적과 규칙 기반 스쿼트 반복 · 변화 시점 분석 흐름" width="880"/></picture>

**문제**

- 단순 스쿼트 횟수만 세면 피로가 쌓여 자세가 무너지는 시점을 잡기 어렵고, 영상을 서버로 보내 분석하면 지연과 프라이버시 부담이 생깁니다.

**해결**

- 폰 브라우저에서 MediaPipe Pose Landmarker가 관절 33개를 추적(M4 Mac · Chrome 기준 프레임당 약 10ms)하고, 영상은 서버로 보내지 않고 반복별 수치만 전송합니다.
- 엉덩이 높이 비율로 반복을 세고 반복마다 깊이 · 걸린 시간 · 상체 기울기 · 무릎 간격을 기록합니다. 서버의 `SetAnalyzer`가 초반 2회 대비 깊이가 5%p 넘게 얕아지거나 속도가 30% 넘게 느려진 첫 회차를 찾습니다.

**결과**

- 공개 스쿼트 데이터셋(20명 · 영상 36개) 관절 좌표에 같은 규칙을 돌려 **180회 중 180회**를 맞게 셌습니다(`tools/verify`).
- 해커톤 현장에서 찍은 영상 2개(측면 4회 · 정면 3회)를 배포 사이트에 넣어 저장과 결과 반영까지 확인했습니다.

## 2. 비전 AI에 자세 판정을 맡기면 정확도가 떨어진다

<picture><source media="(prefers-color-scheme: dark)" srcset="docs/assets/architecture/story-ai-separation-dark.svg"><img src="docs/assets/architecture/story-ai-separation-light.svg" alt="스쿼트 측정은 규칙 엔진이 맡고 AI는 계산된 수치 설명과 보완 운동만 맡도록 분리한 구조" width="880"/></picture>

**문제**

- 비전 모델에 운동 영상을 직접 주고 자세를 판정하게 하면 정확도가 낮고(근거: [`docs/verification.md`](docs/verification.md)), 같은 영상에서도 횟수나 변화 시점이 흔들립니다.

**해결**

- **측정(규칙)**과 **설명(AI)**의 역할을 분리했습니다. 수치 계산은 결정적인 규칙 엔진(`SetAnalyzer`)이 담당하고, Claude API는 계산이 끝난 통계 수치를 받아 코칭 문장과 보완 운동만 제안합니다.
- 서버는 Spring Boot 3.5 · Java 21 · H2 인메모리 DB로 단순하게 구성하고, 로그인 없이 `X-User-Id` 헤더로 사용자를 구분했습니다.

**결과**

- 자세 횟수 · 변화 시점은 100% 재현 가능하게 유지하면서, `ANTHROPIC_API_KEY`가 없어도 서버 기동 · 세트 측정 · 통계 저장이 독립적으로 동작합니다.

## 사용 흐름

| 단계 | 화면 | 하는 일 |
|---|---|---|
| 1 | 인바디 | 결과지 사진을 올리거나 가상 데이터를 넣어 근육량과 좌우 차이를 봅니다 |
| 2 | 문진 | 앉아 있는 시간 · 불편한 부위 · 생활 습관을 고릅니다 |
| 3 | 확인 영역 | 인바디와 문진을 묶어 카메라로 확인할 부위를 몸 그림에 표시합니다 |
| 4 | 카메라 | 스쿼트 횟수를 세고 깊이를 재며 음성으로 안내합니다 |
| 5 | 결과 | 몇 회째부터 달라졌는지, 보완 운동, 이전 세트와의 비교를 보여 줍니다 |

## API

응답은 모두 `{ "success", "code", "message", "data" }` 형식이며, 상세 스키마는 서버 실행 후 `/swagger-ui.html`에서 확인할 수 있습니다.

| 경로 | 내용 |
|---|---|
| `POST /api/inbody`, `GET /api/inbody` | 인바디(가상 데이터 · 직접 입력 · 결과지 사진 읽기) 및 좌우 근육량 차이 계산 |
| `POST /api/surveys`, `GET /api/surveys/latest` | 생활 습관 문진 |
| `POST /api/body-alerts/analyze`, `GET /api/body-alerts/latest` | 인바디와 문진 기반 확인 영역 분석 (약 10초) |
| `POST /api/sets`, `GET /api/sets` | 카메라 측정 세트 저장 및 통계 즉시 반환 |
| `POST /api/sets/{id}/feedback` | 세트 수치를 AI가 설명 (약 15초) |
| `POST /api/insights/analyze`, `GET /api/insights` | 누적 기록 패턴 분석 (약 12초) |
| `GET /api/overview` | 화면 요약 데이터 일괄 조회 |

## 실행 방법

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
cp .env.example .env    # ANTHROPIC_API_KEY 설정 (미설정 시 측정 · 저장은 동작, AI 호출만 503)
./gradlew bootRun       # http://localhost:8080 (Swagger: /swagger-ui.html)
./gradlew test
```

## 한계

- 배포 서버(Railway 싱가포르 리전)는 해커톤 종료 후 내렸으며, DB는 H2 인메모리라 재시작 시 예시 사용자(유저 1) 데이터로 초기화됩니다.
- 무릎이 안쪽으로 모이는 경우와 좌우 쏠림은 공개 데이터셋에 해당 사례가 없어 검증하지 못했습니다.
- 인바디 수치와 예시 사용자의 이전 세트는 가상 데이터이며, 근전도 값은 센서가 없어 시뮬레이션 표시용으로만 두고 판단에 쓰지 않습니다.

## 사용 기술

Java 21 · Spring Boot 3.5 · H2 · MediaPipe Pose Landmarker · Claude API

## 폴더 및 문서

- `src/main/resources/static`: 빌드 도구 없는 정적 화면 (`index.html`, `pose-test.html`, `app.js`, `app.css`)
- `src/main/java/com/hackathon/domain`: 기능별 API (`exerciseset`, `inbody`, `survey`, `bodyalert`, `insight`)
- `tools/verify`: 공개 데이터셋 규칙 검증 스크립트
- [기능별 구현과 한계](docs/features.md) · [검증 기록](docs/verification.md) · [화면 저장소](https://github.com/hackathon-1114/frontend)
