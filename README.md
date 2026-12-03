# MOTIF Backend

> 인바디 · 문진 · 33관절 카메라 스쿼트 데이터를 규칙 엔진으로 측정하고, AI는 수치 해설과 보완 운동만 맡도록 역할을 나눈 운동 코칭 API

[화면 저장소](https://github.com/hackathon-1114/frontend) · [기능별 구현과 한계](docs/features.md) · [검증 기록](docs/verification.md)

| 항목 | 내용 |
|---|---|
| 성과 | **MEDILUX × 잇타 × UMC 하프 해커톤** (1일 · 4인 팀 · 2026.11.14) |
| 담당 | 백엔드 API · 규칙 기반 스쿼트 분석(`SetAnalyzer`) · Claude AI JSON 계약 · 배포 |
| 기술 | Java 21 · Spring Boot 3.5 · H2 · MediaPipe Pose Landmarker · Claude API |

## 서비스 흐름과 API 매핑

카메라로 스쿼트 세트를 따라가며 반복이 쌓일 때 깊이와 속도가 어느 회차부터 무너지는지 찾아내고, 인바디 · 생활 습관 문진과 묶어 확인할 부위와 보완 운동을 제안합니다.

<table>
  <tr>
    <td align="center" width="33%" valign="middle">
      <img src="docs/assets/screens/squat-tracking-demo.gif" alt="MOTIF 33관절 스쿼트 카메라 추적 실시간 카운트와 깊이 측정 시연" width="230" /><br/>
      <sub><b>실시간 33관절 스쿼트 추적</b><br/>관절 오버레이 · 카운트 · 깊이 % · 실시간 그래프</sub>
    </td>
    <td valign="middle" width="67%">
      <b>5단계 서비스 흐름과 연결 API</b> <sub>(공통 응답 <code>{ success, code, message, data }</code>)</sub><br/><br/>
      <ul>
        <li><b>1. 인바디</b>: 결과지 사진 · 직접 입력 · 좌우 근육량 차이 계산 (<code>POST/GET /api/inbody</code>)</li>
        <li><b>2. 문진</b>: 앉아 있는 시간 · 불편 부위 · 생활 습관 입력 (<code>POST /api/surveys</code> · <code>GET /latest</code>)</li>
        <li><b>3. 확인 영역</b>: 인바디 + 문진 결합 확인 부위 분석 (<code>POST /api/body-alerts/analyze</code>)</li>
        <li><b>4. 카메라 측정</b>: 브라우저 33관절 좌표 기반 횟수 · 깊이 · 속도 저장 (<code>POST/GET /api/sets</code>)</li>
        <li><b>5. AI 코칭</b>: 계산된 세트 수치 해설 · 보완 운동 · 누적 패턴 분석 (<code>/api/sets/{id}/feedback</code> · <code>/api/insights/analyze</code> · <code>/api/overview</code>)</li>
      </ul>
    </td>
  </tr>
</table>

## 시스템 구조

영상은 브라우저에서만 처리해 관절 수치만 전송합니다. 서버에서는 <b>측정(결정적 규칙 엔진)</b>과 <b>설명(Claude API)</b>의 책임을 완전히 분리했습니다.

```mermaid
flowchart LR
  Browser["브라우저 MediaPipe<br/>33관절 좌표 추출 · 영상 미전송"] -->|관절 수치 JSON| API["Spring Boot 백엔드<br/>SetAnalyzer 규칙 엔진"]
  API -->|결정적 측정 저장| DB["PostgreSQL<br/>세트 · 반복별 깊이/속도 기록"]
  API -.->|비동기 해설 요청 · 실패 격리| Claude["Claude API<br/>JSON 스키마 코칭 해설"]
```

## 분석 파이프라인과 AI 역할 분리 경계

```mermaid
flowchart LR
  Pose["33관절 프레임<br/>약 10ms/프레임"] --> Metric["반복별 지표 계산<br/>깊이 · 시간 · 상체 기울기 · 무릎 간격"]
  Metric --> Rule["SetAnalyzer 규칙 판정<br/>초반 2회 대비 깊이 -5%p / 속도 -30%<br/>(공개셋 180/180 일치)"]
  Rule -->|확정 수치만 전달| AI["Claude AI 해설<br/>보완 운동 · 누적 패턴 요약"]
```

## 주요 설계 결정과 트레이드오프

### 1. 비전 AI 대신 규칙 엔진(`SetAnalyzer`)에 측정 책임을 고정

- **배경**: 비전 모델에 운동 영상을 직접 주고 횟수나 피로 시점을 판정하게 하면 같은 영상에서도 횟수가 흔들리고 정확도가 떨어집니다([`docs/verification.md`](docs/verification.md)).
- **설계**: 브라우저 MediaPipe 33관절 좌표(M4 Mac · Chrome 기준 프레임당 약 10ms · 영상 미전송)에서 반복별 깊이 · 시간 · 상체 기울기 · 무릎 간격을 추출하고, `SetAnalyzer`가 초반 2회 대비 깊이 5%p 하락 또는 속도 30% 저하 첫 회차를 결정적으로 찾습니다.
- **검증**: 공개 스쿼트 데이터셋(20명 · 36영상)에서 **180회 중 180회 일치**를 확인했고(`tools/verify`), 해커톤 현장 촬영 영상 2개(측면 4회 · 정면 3회)도 배포 서버에서 저장 · 결과 반영까지 확인했습니다.

### 2. AI 실패 격리 & JSON 스키마 계약

- **설계**: Claude API는 계산이 끝난 통계 수치만 받아 코칭 문장과 보완 운동을 구조화된 JSON으로 생성합니다. `ANTHROPIC_API_KEY`가 없거나 외부 호출이 지연돼도 세트 측정 · 통계 저장은 독립적으로 동작합니다.

## 코드 읽기 지도 (Start Here)

| 관심 주제 | 핵심 파일 | 확인할 내용 |
|---|---|---|
| 규칙 기반 스쿼트 분석 | [`SetAnalyzer.java`](src/main/java/com/hackathon/domain/exerciseset/service/SetAnalyzer.java) · [`SetAnalyzerTest.java`](src/test/java/com/hackathon/domain/exerciseset/service/SetAnalyzerTest.java) | 초반 2회 대비 깊이 5%p · 속도 30% 저하 탐지 규칙 |
| Claude AI 분리 · 스키마 | [`AiService.java`](src/main/java/com/hackathon/domain/ai/AiService.java) · [`JsonSchemasTest.java`](src/test/java/com/hackathon/domain/ai/JsonSchemasTest.java) | 계산 제외 해설 전용 호출 및 JSON 스키마 계약 검증 |
| 인바디 · 문진 · 요약 API | [`ExerciseSetController.java`](src/main/java/com/hackathon/domain/exerciseset/controller/ExerciseSetController.java) · [`OverviewController.java`](src/main/java/com/hackathon/domain/overview/OverviewController.java) | 세트 저장 및 화면 일괄 요약 응답 |
| API 스모크 테스트 | [`ApiSmokeTest.java`](src/test/java/com/hackathon/ApiSmokeTest.java) | 전체 엔드포인트 기동 및 응답 계약 확인 |

## 실행 및 검증

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
cp .env.example .env    # ANTHROPIC_API_KEY 미설정 시 측정 · 저장은 정상 동작, AI 호출만 503
./gradlew bootRun       # http://localhost:8080 (Swagger: /swagger-ui.html)
./gradlew test
```

## 한계 및 문서

- 배포 서버(Railway 싱가포르 리전)는 해커톤 종료 후 내렸으며, DB는 H2 인메모리라 재시작 시 예시 사용자(유저 1) 데이터로 초기화됩니다.
- 무릎 내반과 좌우 쏠림은 공개 데이터셋에 해당 사례가 없어 검증하지 못했습니다. 근전도 값은 센서가 없어 시뮬레이션 표시용으로만 두고 판단에 쓰지 않습니다.
- **상세 문서**: [기능별 구현과 한계](docs/features.md) · [검증 기록](docs/verification.md) · [화면 저장소](https://github.com/hackathon-1114/frontend)
