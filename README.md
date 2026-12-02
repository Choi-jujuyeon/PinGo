# PinGo

![PinGo — 외국인 관광객을 위한 지하철 역사 실내 길찾기 서비스](docs/images/cover.png)

> 지하철역 안에서는 GPS가 닿지 않는다.
> PinGo는 **카메라로 비춘 한 장면**으로 현재 위치를 찾고, 역 주변 목적지와 이어지는 출구까지 실내 길을 안내한다.
> 자동 안내로 풀리지 않으면 **역무원과 영상 상담**으로 이어진다.

- **수상** · SSAFY 15기 공통 프로젝트 우수상
- **기간** · 2026.07 ~ 2026.08
- **팀** · SSAFY 15기 A206 · 6명
- **대상 역** · 서울 지하철 2호선 역삼역 (B1·B2·B3)

> 이 저장소는 SSAFY GitLab에서 옮겨 온 사본이다. 배포 서버, Jenkins, AI 위치추정 서버는 프로젝트 환경에 묶여 있어 이 저장소만으로는 운영 배포를 재현할 수 없다. 로컬 실행 방법은 [9. 시작하기](#9-시작하기)에 있다.

---

## 목차

1. [한눈에 보기](#1-한눈에-보기)
2. [주요 기능](#2-주요-기능)
3. [설계 원칙 — 자동 안내가 실패해도 길은 끊기지 않는다](#3-설계-원칙--자동-안내가-실패해도-길은-끊기지-않는다)
4. [기술적 도전](#4-기술적-도전)
5. [품질과 검증](#5-품질과-검증)
6. [데이터 — 역삼역 공간 모델](#6-데이터--역삼역-공간-모델)
7. [아키텍처](#7-아키텍처)
8. [기술 스택](#8-기술-스택)
9. [시작하기](#9-시작하기)
10. [프로젝트 구조](#10-프로젝트-구조)
11. [일하는 방식](#11-일하는-방식)
12. [한계와 다음 단계](#12-한계와-다음-단계)
13. [문서 지도](#13-문서-지도)
14. [팀](#14-팀)

---

## 1. 한눈에 보기

기존 지도 앱은 역 밖 길찾기에는 강하지만, 역 안의 층·통로·개찰구·승강장·출구까지는 세밀하게 안내하지 못한다. 외국인 관광객은 역 안에서 세 가지 장벽을 만난다.

| 장벽 | 현실 | PinGo의 답 |
|---|---|---|
| **위치 인식 불가** | 지하 역사에서는 위성 신호를 받지 못해 지도 앱의 내 위치가 맞지 않는다 | 카메라로 비춘 장면을 미리 만든 3D 맵과 대조해 층·위치·방향을 찾는다(VPS). 이후 걸음은 WebXR로 따라간다 |
| **맞춤 경로 부재** | 출구 번호를 모르면 검색이 어렵다. 큰 짐·휠체어·유모차 이용자는 계단 없는 길이 필요하다 | 장소 이름만 입력하면 가까운 출구를 골라 준다. **빠른 경로**와 **엘리베이터 이용 경로**를 따로 낸다 |
| **언어 장벽** | 한국어 위주 안내판, 복잡한 환승 동선, 개찰구 안팎 구분 | 한국어·영어 화면. 막히면 역무원과 영상 상담을 하고, 대화는 번역 자막으로 양쪽에 보인다 |

```text
웹앱 접속 → 언어 선택 → 권한 요청 → 현재 역과 목적지 선택
→ 카메라 촬영으로 현재 위치 인식 → 빠른 경로 / 엘리베이터 이용 경로 선택
→ 카메라 + 지도 화면으로 실내 안내 → 출구 또는 역 안 목적지 도착

문제가 생기면
→ 상담 요청 → 상담자 수락 → WebRTC 영상 상담 · 양방향 자막 · 화면 위 그리기
→ 상담 종료 · AI 요약 · 만족도 평가
```

| 사용자 | 하는 일 |
|---|---|
| **관광객** | 로그인 없이 접속해 위치 인식, 목적지 검색, 출구 추천, 실내 경로 안내, 상담을 이용한다 |
| **상담자 · 역무원** | 로그인 후 담당 역의 상담 요청을 받아 영상·음성 상담과 화면 동기화로 사용자를 돕는다 |
| **관리자** | 역, 층별 지도, 시설, 경로 노드·간선, 주변 장소, 추천 출구, 상담자 계정을 관리한다 |

---

## 2. 주요 기능

사용 순서대로 정리했다. 각 항목의 **내부**는 그 화면 뒤에서 서버가 하는 일이다.

### 2-1. 현재 역과 목적지 고르기

- 위치 권한을 주면 주변 역 후보를 보여 주고, 직접 고를 수도 있다.
- 목적지는 두 종류다. **역 안 시설**(출구, 개찰구, 승강장, 화장실, 엘리베이터 등)과 **역 주변 장소**(호텔, 음식점, 관광지, 쇼핑몰 등)다.
- 역 주변 장소를 고르면 출구 번호를 몰라도 된다. 서비스가 그 장소에 맞는 출구를 실내 목적지로 정한다.
- 경로 옵션 카드에는 출구까지의 실내 경로와 함께 **출구에서 목적지까지의 도보 거리·예상 시간**이 나온다.

> **내부** — 외부 목적지는 등록 장소와 카카오 장소 검색 결과를 함께 보여 준다. 출구는 역삼역 출구 9곳의 지상 위치 가운데 목적지와 가장 가까운 곳을 고른다. 엘리베이터 이용 경로라면 엘리베이터로 닿는 출구만 후보로 남긴다([`NearestExitService`](backend/src/main/java/com/pingo/backend/destination/service/NearestExitService.java)).
> 카카오 도보 경로 조회가 실패하면 출구와 목적지의 직선거리를 대신 보여 주고 예상 시간은 생략한다. 안내는 출구에서 끝나고, 도착 화면에서 새 여정을 시작할 수 있다.

### 2-2. 카메라로 현재 위치 찾기 (VPS)

- 휴대폰 카메라로 주변을 비추면 위치 인식이 시작된다. 한 프레임이 실패하면 1.2초 뒤 다음 프레임을 보내고, 15초 안에 찾지 못하면 재촬영과 상담 요청을 안내한다.
- 성공하면 층, 지도 좌표, 바라보는 방향, 그리고 **가장 가까운 경로 시작 노드**를 받는다.
- 확신이 낮은 결과도 바로 버리지 않는다. 최근 8개 결과 가운데 **같은 층 5m 안에 2개 이상, 신뢰도 합 1.2 이상**이 모이면 그중 가장 강한 후보를 현재 위치로 쓴다([`weightedLocalizationVote.ts`](frontend/src/features/location-weighted-vote/model/weightedLocalizationVote.ts)).

> **내부** — 브라우저는 긴 변 768px JPEG를 Spring에 보낸다. Spring이 내부 토큰을 붙여 AI 서버를 부르고, AI 서버는 맵 버전·층·6DoF 자세·기하 품질 지표를 돌려준다. Spring은 이 COLMAP 좌표를 층별 미터 좌표로 바꾸고 시작 노드를 찾는다. 3D 맵이 없는 B1은 `map_not_ready`로 답한다. → [4-1](#4-1-사진-한-장으로-위치-찾기--vps-파이프라인), [4-2](#4-2-두-개의-3d-맵을-하나의-평면도에--좌표-앵커링)

### 2-3. 실내 경로 안내

<p align="center"><img src="docs/images/route-options.png" alt="최단거리 경로와 엘리베이터 우선 경로 비교" width="760"></p>

| 화면 표시 | 내부 `routeType` | 기준 |
|---|---|---|
| 빠른 경로 | `fastest` | 엘리베이터 간선을 뺀다. 일반 통로·계단·에스컬레이터·개찰구를 쓴다 |
| 엘리베이터 이용 경로 | `elevator_only` | 계단·에스컬레이터 간선을 뺀다. 일반 통로·엘리베이터·개찰구를 쓴다 |

- 안내 화면은 **위쪽 카메라 + 방향 화살표, 아래쪽 층별 2D 지도**다. 지도에는 현재 위치, 목적지, 시설, 출구, 경로가 좌표 기반으로 얹힌다.
- 걷는 동안 위치는 WebXR이 따라간다. 지도 위 시설을 눌러 경유지를 추가할 수 있다.
- 목적지 출구 10m 안에 들어오면 도착으로 판정한다.
- WebXR을 쓸 수 없는 환경(데스크톱, 권한 거부)에서는 "지도만 보고 이동하기"로 지도 안내를 이어 간다.

> **내부** — 경로 탐색은 백엔드가 Dijkstra로 한다. 두 경로 유형은 층을 오르내리는 수단이 겹치지 않게 나눴다. → [4-4](#4-4-이동-수단별-경로--간선-필터와-dijkstra)

### 2-4. 역무원 영상 상담

<p align="center"><img src="docs/images/consult-counselor.png" alt="상담자 콘솔 — 사용자 카메라와 지도를 함께 보는 화면" width="760"></p>

- 사용자는 주요 화면에서 상담을 요청한다. 문제 유형(현재 위치, 출구, 경로 안내 등)을 고르면 **현재 역·위치·목적지가 상담자에게 함께 전달**된다.
- 상담자는 담당 역의 요청 목록에서 수락하고, WebRTC 영상·음성으로 연결된다. 상담자 화면에는 사용자 카메라와 사용자가 보는 지도가 함께 나온다.
- 상담자가 할 수 있는 일:

| 이벤트 | 사용자 화면에 일어나는 일 |
|---|---|
| `DRAW_STROKE_START` · `DRAW_STROKE_MOVE` · `DRAW_STROKE_END` | 공유 화면 위에 선을 그린다 |
| `DRAW_CLEAR` | 그린 선을 지운다 |
| `MAP_SYNC` | 상담자와 사용자 지도의 층·시점을 맞춘다 |
| `DESTINATION_CHANGE_REQUESTED` | 상담자가 고른 시설로 목적지를 바꾼다 |
| `CURRENT_LOCATION_CORRECTED` | 상담자가 짚은 곳으로 사용자 위치를 바로잡는다 |

- **양방향 자막** — 상담자 발화는 브라우저 음성 인식, 사용자 발화는 서버 Whisper 전사로 받아 번역하고 양쪽 화면에 자막으로 띄운다.
- 상담이 끝나면 AI가 상담 내용을 요약하고, 사용자는 만족도를 평가한다.

> **내부** — 대기 중인 사용자는 SSE로 수락 알림을 받는다. 시그널링은 WebSocket(`/ws/signaling`)이다. DataChannel이 열리지 않으면 같은 이벤트를 REST로 올리고 SSE로 내려보낸다. → [4-5](#4-5-연결이-흔들려도-상담은-이어진다--webrtc)

### 2-5. 관리자 콘솔

역, 층, 지도 파일, 시설, 경로 노드·간선, 주변 장소, 추천 출구, 상담자 계정을 관리한다. 노드나 간선을 고치면 **다음 경로 요청부터 바로 반영**된다. 경로 그래프를 캐시하지 않고 요청마다 새로 만들기 때문이다.

---

## 3. 설계 원칙 — 자동 안내가 실패해도 길은 끊기지 않는다

실내 위치 인식은 조명, 인파, 카메라 각도, 네트워크에 따라 실패한다. 그래서 **실패마다 다음 단계를 미리 정해 두고**, 서버는 실패를 HTTP 오류가 아니라 대체 선택지를 담은 정상 응답으로 돌려준다.

| 실패 | 사용자에게 일어나는 일 |
|---|---|
| 위치 인식 신뢰도가 낮다 · 맞는 장면이 없다 | 다음 프레임으로 재시도하고, 약한 결과를 모아 가중 투표한다. 15초 뒤 재촬영·상담 안내 |
| AI 서버 시간 초과 · 과부하 · 연결 불가 | Spring이 6초에서 끊고 `TIMEOUT` · `OVERLOADED` · `AI_SERVER_UNAVAILABLE` 상태와 대체 선택지를 돌려준다 |
| 3D 맵이 없는 층(B1) | `map_not_ready` — 지도 안내와 상담으로 넘어간다 |
| WebXR 미지원 · 권한 거부 | "지도만 보고 이동하기"로 지도 안내를 이어 간다 |
| 엘리베이터 · 에스컬레이터 구간 | 이동 추적을 믿지 않고, 통과 후 위치를 다시 인식한다 |
| DataChannel이 열리지 않는다 | 같은 이벤트를 REST + SSE로 중계한다 |
| 카카오 도보 경로 실패 | 직선거리만 보여 주고 예상 시간은 생략한다 |
| 카카오 · GMS 키가 없다 | 앱은 뜬다. 검색·도보 경로 또는 요약·번역·전사만 실패한다 |

이 원칙에서 나온 규칙:

- **위치 계산의 책임을 나눈다.** AI 서버는 COLMAP 좌표계의 자세와 품질 지표만 돌려준다. 지도 좌표, 층, 경로 노드는 Spring이 정한다. 브라우저는 AI 서버를 직접 부르지 않는다.
- **좌표는 픽셀이 아니라 미터로 저장한다.** 평면도가 바뀌면 픽셀 좌표는 전부 무효가 되고, 층 높이(z)와 간선 거리(가중치)는 미터라 단위가 섞인다. 출구 도착 판정도 미터 임계값이다.
- **촬영 이미지를 파일로 남기지 않는다.** 백엔드와 AI 서버 모두 업로드 이미지를 메모리에서 처리하고 디스크에 쓰지 않는다. 상담 영상도 저장하지 않는다.
- **실기기에서 확인하지 않은 것은 성공으로 적지 않는다.** WebXR 검증 기록은 확인하지 못한 항목을 `미검증`·`부분 확인`으로 남긴다([`WebXR_검증_결과.md`](docs/WebXR_검증_결과.md)).

---

## 4. 기술적 도전

### 4-1. 사진 한 장으로 위치 찾기 — VPS 파이프라인

<p align="center"><img src="docs/images/vps-map-build.png" alt="이미지 촬영, 특징점 매칭, Sparse 3D 재구성" width="760"></p>

**맵 만들기(오프라인)** · 역 안을 촬영한 영상에서 프레임을 뽑고(2fps), 사람처럼 움직이는 객체를 가린 뒤 COLMAP으로 3D 맵(sparse model)을 만들었다. 특징점은 **ALIKED N16Rot**(최대 4,096점), 매칭은 **LightGlue**다.

- 검증 보고서가 남아 있는 맵은 등록 이미지 **766장**, 3D 포인트 **203,384개**, 관측 **1,505,366건**이다. 이 관측을 DB의 키포인트와 전수 대조해 불일치 0건을 확인했고, 그래서 **재삼각화 없이** 서빙에 썼다([`verification_report.json`](ai/pipeline_output/verification_report.json)).
- 서빙용 맵은 버전별 불변 디렉터리로 묶는다. Manifest의 크기와 SHA-256이 모두 맞아야 로딩된다.

**위치 찾기(온라인)**

```mermaid
sequenceDiagram
  participant B as 브라우저
  participant S as Spring
  participant A as AI 서버 (FastAPI)
  B->>S: POST /api/vps/localize (JPEG, 긴 변 768px)
  S->>A: POST /internal/v1/maps/{맵 버전}/localize (X-Internal-Token)
  Note over A: NetVLAD 검색 → ALIKED 특징 → LightGlue 매칭<br/>→ 2D–3D 대응 → PnP RANSAC + refine (B2·B3 모두)
  A-->>S: 층 · COLMAP 자세 · inlier 수 · 재투영 오차
  Note over S: 층별 변환 → 미터 좌표 → 가장 가까운 경로 노드
  S-->>B: 위치 · 시작 노드 · 신뢰도 · 대체 선택지
```

- **판정 기준을 숫자로 고정했다.** inlier **25개 이상, 비율 20% 이상**이면 `LOCALIZED`다. 그보다 약해도 12개·10% 이상이면 후보로 돌려주고, 브라우저가 가중 투표에 쓴다([`localizer.py`](ai/app/engine/localizer.py)).
- **질의 특징을 맵과 같은 설정으로 고정했다.** 원본 해상도 ALIKED로 뽑은 질의 특징과 기준 특징의 1px 이내 대응점 descriptor cosine 중앙값이 **0.956**이었다(기준 0.90). 다른 특징 추출기나 크기를 바꾼 질의는 이 맵과 섞지 않는다([`query_compatibility_report.json`](ai/pipeline_output/query_compatibility_report.json)).
- **층을 몰라도 된다.** 질의 특징은 한 번만 뽑고 B2·B3 맵에서 각각 기하 검증을 해 더 나은 쪽을 고른다.
- **비싼 것은 매칭이다.** 로컬 GPU에서 잰 값으로 요청 한 건이 1,520ms일 때 PnP RANSAC + refine 한 번은 1.8ms였다([설계서 6장](docs/HLOC_COLMAP_SPRING_파이프라인_설계서.md)).
- **GPU 하나에 추론 하나.** 동시 추론 1, 대기열 2를 넘으면 429 `OVERLOADED`로 바로 답한다. 사용자는 기다리지 않고 대체 선택지를 받는다.

### 4-2. 두 개의 3D 맵을 하나의 평면도에 — 좌표 앵커링

B2와 B3는 서로 다른 COLMAP 재구성이라 축척과 좌표계가 제각각이다. COLMAP의 축척은 재구성마다 임의로 정해지므로 **층마다 따로 변환식을 맞췄다.**

- 평면도의 기준점(B2 8개, B3 6개)으로, 기준점 평면의 법선을 바닥에 맞춘 뒤 수평면 2D similarity를 구했다. 백엔드는 이를 2×3 변환으로 접어 설정에 둔다([`application.yaml`](backend/src/main/resources/application.yaml) `vps.anchoring`).
- **오차는 낙관적인 값을 쓰지 않는다.** 기준점 위에서 잰 잔차(B2 0.42m, B3 0.59m)는 그 점으로 맞춘 값이라 작게 나온다. 화면의 정확도 원에는 **leave-one-out 평균**인 B2 0.50m, B3 1.10m를 쓴다([`colmap_align_result.json`](ai/tools/colmap_align_result.json)).
- 평면도 좌표계의 원점은 **B2↔B3 엘리베이터**다. 여러 층에 같은 평면 위치로 있는 구조물이라 층끼리 맞추는 기준이 되고, 사진에서도 식별할 수 있다.
- 출구 도착 판정 거리 10m는 위치 오차보다 크고, 가장 가까운 출구 쌍(7·8번, 18.3m)의 절반보다 작게 잡았다.

### 4-3. VPS는 절대 위치, WebXR은 상대 이동

<p align="center"><img src="docs/images/vps-webxr-roles.png" alt="VPS로 절대 위치 확인, WebXR로 상대 이동 추적" width="760"></p>

VPS만으로 계속 위치를 갱신하면 매번 서버를 거쳐 반영이 늦고, 이동이 끊겨 보이며, GPU 서버에 요청이 몰린다. 그래서 **VPS로 기준 위치를 잡고, 이후 걸음은 브라우저의 WebXR(ARCore) 자세 추적으로 따라간다.** 별도 앱 없이 Android Chrome에서 동작한다.

Android 실기기에서 세 차례 검증한 결과(2026-07-30, Chrome 150):

| 항목 | 결과 |
|---|---|
| 세션 | `immersive-ar`, reference space `local`, 29.6fps로 66초 추적 유지. 자세 없는 프레임 1.1% |
| 드리프트 | 약 57m 왕복 후 출발점과 0.76m 차이(**1.3%**) |
| 축 방향 | 전방 `-Z`, 우회전 후 `Δx` 양수 — 지도 좌표로 옮길 때 거울 보정이 필요 없음을 확인 |
| 엘리베이터 | 자세 결손 19.5%, 최장 7초 연속 결손, 상승량을 실제의 절반 이하로 추정 |

검증 결과로 바꾼 결정:

- **회전은 위치 갱신 조건에서 뺐다.** 초안은 "2m 이동 또는 15° 회전"이었는데, 손에 든 휴대폰은 늘 흔들려 회전 중앙값이 23.5°였다. 갱신 38회 중 30회가 회전 때문에 일어나 규칙이 "1초마다 갱신"이 됐다. 지금은 **0.25m 이동**마다 위치를 확정하고(최소 간격 100ms, 멈춰 있으면 5초마다), 방향은 **5°·120ms** 기준의 별도 채널로 갱신한다. 0.25m는 초속 1.2m 보행에서 약 5Hz다.
- **카메라 미리보기와 XR 세션은 같이 쓸 수 없다.** `getUserMedia` 트랙이 살아 있으면 세션은 열리지만 자세가 전부 `null`이고 **오류도 나지 않는다.** 세션을 열기 전에 카메라 트랙을 모두 멈추고, 카메라 화면은 XR 세션이 그리며, 지도와 안내 UI는 `dom-overlay`로 얹는다. 이 규칙은 [`frontend/AGENTS.md`](frontend/AGENTS.md)에 남겼다.
- **엘리베이터·에스컬레이터에서는 추적을 믿지 않는다.** 통과한 뒤 위치를 다시 인식한다.
- **권한을 한 번 거부하면 앱에서 되돌릴 수 없다.** 거부도 `NotSupportedError`로 나타나 오류 이름으로는 원인을 가릴 수 없었다. 그래서 실패 원인은 지원 여부 조회와 실패까지 걸린 시간으로 가리고, 권한 요청 시점과 대체 흐름을 바꿨다.

### 4-4. 이동 수단별 경로 — 간선 필터와 Dijkstra

<p align="center"><img src="docs/images/route-dijkstra-flow.png" alt="경로 옵션 선택, 이동 수단별 간선 필터링, Dijkstra 탐색, 경로 반환" width="760"></p>

역은 **노드와 간선**의 그래프다. 간선마다 이동 수단(`walkway` · `stair` · `escalator` · `elevator` · `gate`)과 3D 거리(m)가 있다. 경로 유형은 **제외할 이동 수단**으로 정의하고, 걸러진 그래프에서 거리 기준 Dijkstra를 돈다([`RouteFinder`](backend/src/main/java/com/pingo/backend/route/service/RouteFinder.java), [`RouteType`](backend/src/main/java/com/pingo/backend/route/domain/RouteType.java)).

- **두 옵션이 같은 길이 되지 않게 했다.** 처음에는 `fastest`가 모든 간선을 허용했는데, 엘리베이터가 최단이면 두 옵션이 같은 엘리베이터를 타서 카드 두 장이 사실상 같아졌다(역삼역 B3 엘리베이터 앞에서 실제로 그랬다). 지금 `fastest`는 엘리베이터를 쓰지 않는다. 그 대가로 이름과 달리 최단이 아닐 수 있다는 점도 코드에 적어 두었다.
- **출발 노드는 목적지를 알고 나서 다시 고른다.** 위치 인식 시점에는 목적지를 모르니 가장 가까운 노드를 잡는데, 그 노드가 목적지 반대편이면 유턴 안내가 나왔다. 그래서 목적지에서 **역방향 그래프로 Dijkstra를 한 번** 돌려 모든 노드의 남은 거리를 얻고, `내 위치→노드 직선거리 + 남은 거리`가 가장 작은 노드를 출발점으로 쓴다. 고른 노드의 경로도 이 결과에 들어 있어 다시 탐색하지 않는다.
- **직선 구간에는 상한 15m를 뒀다.** 상한이 없으면 직선으로 지름길을 치는 노드가 뽑힌다(B3에서 중앙 31.0m, 최대 196.5m). B3 통로 위 위치 1,377개 × 출구 9곳 = 12,393건을 표본으로 재 보니 가장 가까운 유효 후보까지 최대 14.1m였고, 10m로 두면 4.6%가 후보 없이 비었다.
- **엘리베이터 이용 경로는 도착점도 바꾼다.** 3·4번 출구는 출구 노드에 닿는 길이 에스컬레이터뿐이라, 이 유형에서는 출구 옆 엘리베이터를 종점으로 쓴다.
- **그래프는 요청마다 새로 만든다.** 관리자가 노드·간선을 런타임에 고치므로 역 단위로 캐시하면 낡은 경로가 나간다. 대신 한 요청 안에서는 (경로 유형 × 방향)별 인접 목록을 한 번만 만든다.

### 4-5. 연결이 흔들려도 상담은 이어진다 — WebRTC

| 문제 | 선택 |
|---|---|
| 기본 WebSocket 텍스트 버퍼(8KB)에서 SDP offer가 잘려 연결이 1009로 끊겼다 | 버퍼를 1MB로 올렸다 |
| 상담 중 프록시가 WebSocket을 끊는다 | Nginx `/ws/`의 읽기 시간 제한을 3600초로 둔다 |
| 대칭형 NAT에서는 STUN만으로 연결되지 않는다 | Google STUN에 자체 coturn(TURN)을 더한다. TURN 자격 증명은 상담 수락 때 발급되는 시그널링 토큰으로 `/api/webrtc/ice-servers`에서 받는다 |
| 네트워크에 따라 DataChannel이 열리지 않는다 | 같은 이벤트를 REST로 올리고 SSE로 내려보낸다. 선 그리기 조각은 도착 순서가 곧 그림이라, 순서가 뒤바뀔 수 있는 비동기 스레드풀을 쓰지 않고 요청 스레드에서 바로 전달한다 |
| Android에서 브라우저 음성 인식이 `getUserMedia`와 마이크를 다투다 멈춘다 | 사용자 쪽은 화면이 직접 녹음해 서버 Whisper로 전사한다. 늦게 온 번역은 이미 지나간 말이라, 번역 호출은 요약과 따로 6초 제한을 둔다 |
| 영상 연결이 실패한다 | 영상 실패 → 음성 → 채팅 전환 상태를 서버에 알리는 API를 둔다 |

---

## 5. 품질과 검증

### 규모 (`master` 기준)

| 항목 | 수량 |
|---|---|
| 백엔드 Java 파일 (프로덕션 / 테스트) | 286 / 90 |
| Flyway 마이그레이션 | 29 (`V1`~`V29`) |
| 테스트 케이스 — 백엔드 JUnit / 프론트 Vitest / E2E Playwright / AI pytest | 658 / 821 / 10 / 46 |
| WebXR 실기기 체크리스트 | 25항목 (확인 22, 부분 확인 3) |

> 테스트 케이스 수는 소스에서 `@Test`·`@ParameterizedTest`·`it(`·`test(`·`def test_`를 센 값이다. 파라미터 전개는 포함하지 않았다.

- **CI가 실제 DB로 테스트한다.** Jenkins가 빌드마다 MySQL 8.4 컨테이너를 띄우고, Flyway 마이그레이션을 적용한 상태에서 JUnit 테스트를 돌린다. 프론트는 빌드·lint·Vitest를 돌리고, 번들에 운영 WebSocket 주소가 실제로 들어갔는지 확인한다.
- **프론트 구조 규칙은 린트가 막는다.** `npm run check`가 타입 검사, ESLint, Steiger(FSD 의존 방향 `app → pages → widgets → features → entities → shared`), Prettier, Vitest, 빌드를 차례로 돌린다.
- **경로 엔진은 DB 없이 테스트한다.** `RouteFinder`는 Spring·DB와 무관한 순수 로직이라 더미 그래프로 단위 테스트한다.
- **3D 맵은 보고서와 함께 커밋한다.** 맵 무결성 검증 보고서와 질의 특징 호환성 보고서를 남기고, 같은 명령으로 다시 돌릴 수 있다([`ai/README.md`](ai/README.md)).
- **비기능 목표** · 첫 화면은 일반 모바일 네트워크에서 3초(시연 환경 2초) 이내, 위치 인식 결과 5초 이내(8초 넘게 늦으면 대체 흐름), 경로 탐색 2초 이내를 목표로 잡았다. 위치정보·카메라·마이크·WebRTC는 HTTPS에서만 쓴다. 이 목표를 부하 시험으로 확인하지는 않았다([비기능 요구사항](docs/비기능_요구사항_명세서.md)).
- **실기기 검증은 별도 페이지로 한다.** 앱 번들과 무관한 `webxr-probe.html`을 배포된 HTTPS 주소에 올려 휴대폰에서 바로 측정하고, 결과를 [`WebXR_검증_결과.md`](docs/WebXR_검증_결과.md)에 기록했다.

---

## 6. 데이터 — 역삼역 공간 모델

<p align="center"><img src="docs/images/vps-3d-map.png" alt="역삼역 B2·B3 3D 맵" width="760"></p>

| 데이터 | 내용 |
|---|---|
| 층 · 평면도 | B1 · B2 · B3. 평면도 이미지 위에 미터 좌표를 얹는다. 축척 0.19 m/px(잠정), z는 B1 5m · B2 0m · B3 −5m(명목값) |
| 경로 그래프 | 노드 **145개**, 간선 **190개** (`V29` 기준). 노드는 통로 중앙에 두고, 간선마다 이동 수단과 거리를 둔다 |
| 시설 | 73개. 출구, 개찰구, 승강장, 화장실, 엘리베이터 등 |
| 출구 | 9곳. GPS 좌표와 지상 위치를 함께 둔다 |
| 3D 맵 | B2 · B3. B1은 3D 맵이 없다 |
| 다국어 | 주요 응답에 `nameKo` · `nameEn`을 함께 내려 주고, 화면이 선택 언어에 맞춰 고른다 |

- 시드 데이터는 모두 Flyway 마이그레이션이다. **이미 적용한 마이그레이션은 고치지 않는다.** 되돌릴 때는 역연산 마이그레이션을 새로 얹는다(`V23`→`V24`, `V25`~`V27`→`V28`→`V29`). → [Flyway 롤백 정책](docs/Flyway_Migration_Rollback_정책.md)
- 그 밖의 데이터 영역: 비로그인 사용자 임시 세션, 상담 요청·세션·이벤트·자막·요약, 상담자·관리자 계정, VPS 맵·기준 이미지·위치 인식 로그 스키마, 다국어 번역 스키마.
- `localization_log`, `location_share`, `translation`, `admin_audit_log` 등 일부 확장 테이블은 스키마만 있거나 제품 연동이 제한적이다.

---

## 7. 아키텍처

<p align="center"><img src="docs/images/architecture.png" alt="PinGo 아키텍처" width="900"></p>

### 7-1. 서비스 구성

- **요청 경로** · 브라우저 → AWS EC2의 Nginx(Let's Encrypt TLS) → `/api/`·`/ws/`는 Spring(`:8080`, systemd), `/`는 빌드된 React 정적 파일. 컨테이너로 띄우는 것은 MySQL이다. TURN 서버(coturn) 설정도 `docker-compose.yml`에 있지만, 운영에서 띄웠는지는 저장소로 확인할 수 없어 그림에서 뺐다.
- **위치 인식의 진입점은 Spring 하나다.** 브라우저는 AI 서버를 모른다. Spring이 세션·입력 검증, 내부 토큰, 시간 제한, 상태 판정, 좌표 변환, 대체 선택지를 맡는다. PyTorch·GPU 의존성은 웹 서버와 다른 프로세스로 떼어 둔다.
- **AI 서버는 팀원 노트북의 GPU(RTX 4050 Laptop)에서 돌렸다.** Docker 컨테이너 하나, Uvicorn worker 하나다. EC2와는 **Tailscale 사설망**으로 연결해 FastAPI를 공용 인터넷에 열지 않았다. GPU 없는 EC2용 배포 설정도 함께 있다([`ai/deploy/`](ai/deploy/ec2-cpu/README.md)).
- **실시간 통신은 세 갈래다.** WebSocket은 시그널링, SSE는 상담 대기·우회 이벤트, WebRTC P2P는 영상·음성·DataChannel이다.
- **외부 API는 Spring만 부른다.** 카카오 로컬 API(장소 검색, 도보 경로)와 SSAFY GMS 프록시(Gemini 요약·번역, Whisper 전사)다. 키가 없어도 앱은 뜬다.

### 7-2. 배포 파이프라인

- **GitLab push → Webhook → Jenkins.** Jenkins는 같은 EC2에서 돌고, 이벤트가 어느 브랜치에서 오든 `develop`을 checkout해 배포한다.
- **CI** · Backend는 임시 MySQL 컨테이너로 `compileJava`·`test`, Frontend는 `npm ci`·빌드·lint·Vitest. 결과는 GitLab MR에 커밋 상태로 표시된다.
- **CD** · Backend는 이전 jar를 백업하고 새 jar로 바꾼 뒤 systemd를 재시작하고, `/api/health`를 2초 간격 최대 30회 확인한다. Frontend는 이전 릴리스 디렉터리를 백업하고 새 `dist`를 복사한 뒤 HTTPS 응답을 확인한다. 롤백은 백업한 jar와 디렉터리로 한다([절차](docs/Backend_배포_Rollback_절차.md)).
- **시크릿은 저장소에 없다.** DB 계정과 AI 서버 주소는 Jenkins Credentials로, 나머지 운영 키는 서버의 권한 600 env 파일로 주입한다.
- **AI 서버, MySQL, coturn은 수동으로 띄운다.** Jenkins는 백엔드와 프론트만 배포한다.

### 7-3. API와 인증

모든 REST API는 `/api` 아래에 있다. 상세 계약은 [API 명세서](docs/API_명세서.md)를 따른다.

| 영역 | 주요 경로 |
|---|---|
| 상태 · 인증 | `GET /api/health` · `POST /api/auth/login` · `POST /api/auth/signup` · `GET /api/auth/check-login-id` |
| 사용자 세션 | `POST` · `GET` · `PATCH` · `DELETE /api/user-sessions` |
| 역 · 지도 · 시설 | `/api/stations` · `/api/facilities` |
| 목적지 · 출구 추천 | `/api/destinations` · `/api/places/{placeId}/recommended-exits` |
| 위치 인식 | `POST /api/vps/localize` |
| 경로 | `POST /api/routes/indoor/options` · `POST /api/routes/indoor` |
| 외부 도보 정보 | `POST /api/external-maps/directions` |
| 상담 | `/api/consultations` — 생성·조회·취소·수락·거절·종료·평가·자막·요약, `waiting-events`(SSE), `data-channel-events`·`fallback-events` |
| 상담자 | `/api/counselors/consultations` · `/api/counselors/me` |
| WebRTC | `GET /api/webrtc/ice-servers` · `WS /ws/signaling` |
| 관리자 | `/api/admin` 아래 역·층·지도·시설·경로·장소·상담자 관리 |

- 관광객은 로그인하지 않고 `userSessionId` 임시 세션으로 이용한다. 세션은 생성 후 6시간에 만료되고 활동으로 연장되지 않는다.
- 상담자와 관리자는 JWT Access Token(6시간)으로 로그인한다. Refresh Token은 MVP에서 생략했다.
- 시그널링 WebSocket은 상담 수락 때 발급되는 별도 토큰(10분)으로 연결하고, 30분 지난 방은 정리한다.

---

## 8. 기술 스택

| 영역 | 기술 | 선택 이유 |
|---|---|---|
| Frontend | **React 19 · TypeScript 6 · Vite 8 · React Router 7** | 카메라·위치 권한·WebRTC·지도 오버레이를 모바일 웹앱 하나로 빠르게 만든다. 관광객·상담자·관리자 화면이 한 SPA다 |
| FE 상태 · 폼 | **TanStack Query · Zustand · React Hook Form · Zod · axios** | 서버 상태와 클라이언트 상태를 나눈다. MediaStream·WebRTC·XR 객체는 Zustand에 넣지 않는다 |
| FE 구조 | **FSD · Steiger** | 계층 의존 방향을 린트로 지킨다 |
| 지도 | 평면도 이미지 + SVG 좌표 오버레이 · CSS Modules | 정교한 지도 에디터보다 제작 부담이 낮고, 시설·경로 좌표를 얹기 쉽다 |
| 이동 추적 | **WebXR Device API** (`immersive-ar`) | 앱 설치 없이 ARCore 자세 추적을 쓴다. 속도는 자세 차분으로 구해 추가 센서 권한이 필요 없다 |
| 다국어 | **i18next** (한국어 · 영어) | API는 `nameKo`·`nameEn`을 함께 주고 화면이 고른다 |
| Backend | **Java 17 · Spring Boot 4.1 · Spring Data JPA · Flyway** | REST·관리자 API·인증·DB 연동을 한 서버에서. 스키마는 Flyway만 바꾼다(`ddl-auto: validate`) |
| DB | **MySQL 8.4** | |
| 인증 | **Spring Security · JWT**(6시간, Refresh Token 없음) · 관광객은 비로그인 세션(생성 후 6시간) | 시연 중 재로그인 부담을 줄이고, 로그인 사용자가 상담자·관리자뿐이라 단순하게 간다 |
| 실시간 | **Spring WebSocket · SSE · WebRTC · DataChannel · coturn** | |
| 위치추정 AI | **Python 3.12 · FastAPI · PyTorch 2.4 · hloc · LightGlue · pycolmap 3.13 · COLMAP** · NetVLAD · ALIKED | 맵 구축과 같은 특징 설정으로 질의를 처리한다 |
| 외부 연동 | **카카오 로컬 API** · **SSAFY GMS**(Gemini 2.5 Flash-Lite, Whisper) · Google STUN | |
| 테스트 | **JUnit · Vitest · React Testing Library · MSW · Playwright · pytest** | |
| 배포 | **AWS EC2 · Nginx · systemd · Jenkins · Docker · Let's Encrypt · Tailscale** | |
| 협업 | **GitLab · Jira** | 이슈 단위 브랜치, 커밋 훅이 이슈 키를 붙인다 |

---

## 9. 시작하기

필요한 것: JDK 17, Node 24.18.0(`frontend/.nvmrc`), Docker. 포트 `3306`·`8080`·`5173`이 비어 있어야 한다.

```bash
# 1) DB — .env에 MYSQL_USER, MYSQL_PASSWORD, MYSQL_ROOT_PASSWORD를 채운다
cp .env.example .env
docker compose up -d mysql

# 2) 백엔드 (http://localhost:8080) — 첫 기동에 Flyway가 V1~V29를 적용한다
cd backend
DB_USERNAME=<MYSQL_USER> DB_PASSWORD=<MYSQL_PASSWORD> SPRING_PROFILES_ACTIVE=local ./gradlew bootRun

# 3) 프론트 (http://localhost:5173)
cd frontend
nvm use
npm ci
cp .env.example .env    # VITE_API_BASE_URL= (빈 값), VITE_DEV_API_TARGET=http://localhost:8080
npm run dev
```

> `VITE_API_BASE_URL` 줄은 지우지 말고 **빈 값**으로 둔다. 줄을 지우면 스키마 기본값(배포 주소)이 쓰여 로컬 백엔드가 아니라 배포 서버를 부른다.

| 대상 | 주소 |
|---|---|
| 관광객 화면 | http://localhost:5173/user/splash |
| 상담자 콘솔 | http://localhost:5173/counselor |
| 관리자 콘솔 | http://localhost:5173/admin |
| API 문서 (Swagger) | http://localhost:8080/swagger-ui/index.html |

- 상담자 계정은 `POST /api/auth/signup`으로 만든다. 관리자 시드 계정과 나머지 설정은 [`exec/포팅_매뉴얼.md`](exec/포팅_매뉴얼.md)에 있다.
- **카메라 위치 인식은 이 저장소만으로 재현되지 않는다.** 서빙용 3D 맵은 Git에 없고, AI 서버는 별도로 띄워야 한다([`ai/deploy/laptop-gpu`](ai/deploy/laptop-gpu/README.md) · [`ai/deploy/ec2-cpu`](ai/deploy/ec2-cpu/README.md)). 데스크톱 브라우저에서는 "지도만 보고 이동하기"로 실내 지도·경로 안내·상담을 확인할 수 있다.

| 환경 변수 | 용도 |
|---|---|
| `KAKAO_REST_API_KEY` | 역·목적지 검색, 도보 경로. 없으면 이 기능만 실패한다 |
| `GMS_KEY` | 상담 요약·자막 번역·음성 전사. 없으면 이 기능만 실패한다 |
| `AI_LOCALIZATION_BASE_URL` · `AI_LOCALIZATION_INTERNAL_TOKEN` | AI 위치추정 서버 주소와 내부 토큰(AI 서버 `AI_INTERNAL_TOKEN`과 같은 값) |
| `WEBRTC_TURN_URLS` · `WEBRTC_TURN_USERNAME` · `WEBRTC_TURN_CREDENTIAL` | TURN 서버. coturn은 `docker compose --profile webrtc up -d coturn` |
| `JWT_SECRET` | JWT 서명 키. 운영에서는 반드시 새로 만든다 |

```bash
cd backend  && ./gradlew test
cd frontend && npm run check     # typecheck + lint + FSD + prettier + test + build
cd ai       && pip install -e ".[test]" && pytest   # PyTorch 등 AI 의존성 필요
```

외부 서비스 발급 방법은 [`exec/외부_서비스_정보.md`](exec/외부_서비스_정보.md)에 있다.

---

## 10. 프로젝트 구조

```text
.
├── frontend/                 # React · Vite — 관광객 /user · 상담자 /counselor · 관리자 /admin
│   └── src/                  # FSD: app → pages → widgets → features → entities → shared
│       ├── features/xr-tracking/            # WebXR 상대 이동 추적
│       ├── features/location-weighted-vote/ # 약한 위치 인식 결과 가중 투표
│       └── features/consult-signaling/      # WebRTC 시그널링 · 자막
├── backend/                  # Spring Boot — 기능 단위 패키지
│   └── src/main/java/com/pingo/backend/
│       ├── route/            # 경로 그래프 · Dijkstra
│       ├── localization/     # AI 서버 클라이언트 · 좌표 앵커링
│       ├── consultation/     # 상담 상태 · SSE · DataChannel 우회
│       ├── signaling/        # WebSocket 시그널링
│       └── ...               # auth · station · facility · place · destination · externalmap · ...
├── ai/                       # FastAPI 6DoF 위치추정 서버
│   ├── app/                  # API · 엔진(검색 · 특징 · 매칭 · PnP) · 맵 로더
│   ├── tools/                # 맵 검증 · 패키징 · 좌표 정합 도구
│   ├── pipeline_output/      # 맵 검증 보고서 (원본 이미지·DB는 Git 밖)
│   └── deploy/               # 노트북 GPU · CPU EC2 배포
├── infra/                    # Nginx · coturn 설정 템플릿
├── docs/                     # 기획 · 명세 · 설계 · 검증 기록
├── exec/                     # 포팅 매뉴얼 · 외부 서비스 · DB 덤프 · 시연 시나리오
├── docker-compose.yml        # MySQL · coturn
└── Jenkinsfile
```

---

## 11. 일하는 방식

- **기능마다 최종 책임자는 한 명이다.** 기능 요구사항 32개에 책임자를 한 명씩 두고, 도메인·코드·테스트·문서 소유권을 함께 배정했다. 화면이나 API만 된 상태는 완료로 치지 않고, 실패·복구 흐름까지 책임진다([역할 분배](docs/PinGo_역할분배_최종기획안_v4.md)).
- **Jira 이슈 하나에 브랜치 하나.** `.githooks/prepare-commit-msg`가 브랜치 이름의 이슈 키를 커밋 메시지에 붙인다. 이력에 남은 이슈 키는 160개, 병합된 GitLab MR은 211건이다.
- **`develop`에 모으고 `master`는 배포·제출 때만 병합한다.** 두 브랜치에는 직접 push하지 않는다([Git 컨벤션](docs/Git_Coding_Convention.md)).
- **결정은 문서로, 바뀐 결정은 이유와 함께.** 실측으로 뒤집힌 결정(회전 트리거 제거, 경로 유형 분리, 축척 원복)을 [기술 의사결정 정리](docs/기술_의사결정_정리.md)와 코드 주석에 근거 수치와 함께 남겼다.

---

## 12. 한계와 다음 단계

| 한계 | 다음 단계 |
|---|---|
| 대상 역은 역삼역 하나이고, 3D 맵은 B2·B3만 있다. B1은 위치 인식이 되지 않는다 | B1 맵을 만들고 다른 역으로 넓힌다. 출발 노드 직선 상한 15m 같은 값은 역마다 다시 잰다 |
| 브라우저가 카메라 초점거리를 보내지 않아 AI 서버가 "긴 변 × 1.2"로 가정한다. 초광각(0.5x)으로 찍으면 가정값이 3배 넘게 커서 실패할 수 있다 | XR 세션의 projection matrix에서 초점거리를 계산해 보내고, 서버는 후보 초점거리 여러 개로 PnP를 돌려 고른다 |
| 위치 정확도와 응답 시간을 정답 평가셋·부하 시험으로 재지 않았다 | 맵에 쓰지 않은 평가 이미지로 오차 median/p95와 응답 p95(목표 5초)를 잰다 |
| AI 서버가 팀원 노트북 GPU 하나, worker 하나다 | 서버 GPU로 옮기고 맵·모델 배포를 자동화한다 |
| AI 서버 호출에는 시간 제한만 있고 circuit breaker가 없다 | 연속 실패 시 호출을 잠시 끊는다 |
| 에스컬레이터 구간 추적, 회전 정확도, 역삼역 실제 층고는 실측하지 않았다 | 실기기로 측정해 추적 신뢰 구간을 조정한다 |
| 위치 공유와 교통카드 추천은 구현하지 못했다. 번역 테이블·관리자 감사 로그는 스키마만 있다 | 제품 API와 연결한다 |
| 카카오 지도 앱·웹 링크는 백엔드가 만들지만 화면에 노출하지 않는다. 안내는 출구에서 끝난다 | 출구 도착 후 외부 길찾기로 이어 준다 |
| 촬영 이미지를 즉시 폐기한다는 것을 운영 로그로 보여 줄 장치가 없다 | 처리·폐기 시점을 로그로 남긴다 |
| 운영 환경의 HTTPS·WSS·TURN smoke test, 카카오 운영 키·도보 API 권한 검증, Android Chrome 대표 동선 회귀를 끝내지 못했다 | 배포 체크리스트로 만든다 |

---

## 13. 문서 지도

| 문서 | 내용 |
|---|---|
| [서비스 기획서](docs/서비스_기획서.md) | 문제 정의, 서비스 목표, MVP 범위, 차별점, 성공 기준 |
| [사용자 시나리오](docs/사용자_시나리오.md) | 관광객, 상담자, 관리자, 동행 사용자 흐름 |
| [기능 요구사항 명세서](docs/기능_요구사항_명세서.md) · [비기능 요구사항 명세서](docs/비기능_요구사항_명세서.md) | 기능 32개, 성능·보안·개인정보·장애 대응 기준 |
| [화면 정의서](docs/화면_정의서.md) · [화면 흐름도](docs/화면_흐름도.md) | 사용자·상담자·관리자 화면과 흐름 |
| [API 명세서](docs/API_명세서.md) | REST API, WebSocket 시그널링, 공통 응답, 인증 정책 |
| [WebRTC Signaling](docs/WebRTC_Signaling_이벤트_명세서.md) · [DataChannel](docs/WebRTC_DataChannel_이벤트_명세서.md) 이벤트 명세서 | 상담 실시간 메시지 계약 |
| [ERD 최종](docs/erd_최종.md) | 엔티티, 관계, 인덱스 |
| [기술 의사결정 정리](docs/기술_의사결정_정리.md) | 확정 기술, 좌표 기준, WebXR 추적 규칙, 미결 사항 |
| [HLOC·COLMAP·Spring 파이프라인 설계서](docs/HLOC_COLMAP_SPRING_파이프라인_설계서.md) · [Python HLOC 구현 계획](docs/Python_HLOC_구현_계획.md) | 3D 맵 구축, 위치추정 서버, Spring 연동 |
| [역삼역 route node 정의서](docs/역삼역_route_node_naming.md) · [FE 좌표 연동 스펙](docs/역삼역_FE_좌표연동_스펙.md) | 좌표 프레임, 노드 네이밍, 화면 좌표 변환 |
| [WebXR 검증 결과](docs/WebXR_검증_결과.md) | Android 실기기 추적 검증 기록 |
| [Infra 설정](docs/Infra_Reverse_Proxy_WSS_TURN_설정.md) · [Jenkins CI 설정](docs/Jenkins_CI_설정.md) | Nginx, HTTPS/WSS, TURN, CI/CD |
| [배포 Rollback 절차](docs/Backend_배포_Rollback_절차.md) · [Flyway Rollback 정책](docs/Flyway_Migration_Rollback_정책.md) | 배포 복구와 마이그레이션 원칙 |
| [역할 분배](docs/PinGo_역할분배_최종기획안_v4.md) · [Git 컨벤션](docs/Git_Coding_Convention.md) | 책임 범위, 브랜치·커밋·MR 규칙 |
| [포팅 매뉴얼](exec/포팅_매뉴얼.md) · [외부 서비스 정보](exec/외부_서비스_정보.md) | 빌드·배포 환경, 외부 서비스 발급 |

---

## 14. 팀

| 이름 | 역할 | 맡은 일 |
|---|---|---|
| 최주연 | PM · UI/UX · Frontend | 기획, 일정 관리, UX, 사용자 보조 화면, 상담자 일반 화면 |
| 김은지 | Frontend | 카메라·지도·경로 안내, WebXR 이동 추적, 사용자 WebRTC, 상담자 실시간 화면 |
| 강민수 | AI | 3D 맵 구축, 위치추정 모델·서버 |
| 신재령 | Backend | 공간 데이터, 경로 탐색, 출구 추천, AI 결과 좌표 앵커링 |
| 오서현 | Backend | 인증, 상담 상태, WebSocket 시그널링, DataChannel |
| 이정우 | Backend · Infra | 위치추정 AI 연동, 외부 지도 연계, 배포·네트워크(HTTPS·WSS·TURN) |

---

**PinGo** · SSAFY 15기 공통 프로젝트 · A206
