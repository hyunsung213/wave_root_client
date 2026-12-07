# 싹키워 (`wave_root_client`)

스마트팜 작물을 온라인으로 분양받고, 내 식물의 실시간 카메라 영상·센서 값·성장 기록·Y-Farm 정량 급수를 모바일 화면에서 관리하는 **소셜 식물 키우기 웹(싹키워)** 프론트엔드(PWA)입니다.

## 한눈에 보기

- **해결하려는 문제:** 원격 스마트팜에 심긴 작물의 생육 상태를 사용자가 직접 확인하기 어렵고, 현장 카메라·장치 네트워크를 브라우저에 그대로 노출할 수 없는 제약을 해결합니다. 백엔드가 발급하는 서명 스트림 티켓과 안전 게이트 기반 급수 API를 통해 모바일 웹앱에서 안전하게 식물을 관찰하고 관리할 수 있게 구성했습니다.
- **핵심 기능:**
  - 사이트(수경재배 · Y-Farm)별 작물 카탈로그 조회 및 계좌이체 분양 주문 · 쿠폰 적용
  - 서명된 MJPEG 스트림 실시간 시청(영역 `crop` / 전체 `full` 전환, 확대·이동·회전) 및 현재 프레임 캡처
  - 수경재배(RDK X5 + ESP32-C3) 30초 주기 실시간 센서 표시 및 Y-Farm(Raspberry Pi) 정량 급수 요청·폴링
  - 식물별 성장 기록 타임라인, 애칭 변경·파양 관리, 알림 읽음 처리, 오프라인 안내 페이지를 포함한 PWA 지원
- **라이브 배포:** [https://wave-root-client.vercel.app](https://wave-root-client.vercel.app)
- **관련 저장소:** [wave_root_backend](https://github.com/hyunsung213/wave_root_backend) (Express + MongoDB API 서버 · 관리자 콘솔 · RDK X5 연동)
- **연동 사이트 구성:**
  - **수경재배 사이트:** RDK X5가 Tapo C110 4대의 RTSP 영상을 영역별로 잘라 스트리밍하고 ESP32-C3 센서 값을 백엔드로 전송합니다.
  - **Y-Farm 사이트:** 라즈베리파이 기반 게이트웨이가 영상 스트리밍과 정량 급수 명령 실행을 담당합니다. Y-Farm 장치 측 코드는 별도 프로젝트 **Office Node**에 정리되어 있습니다.

## 아키텍처 & 디렉터리 구조

### 기술 스택 및 통신 구조

- **프레임워크:** Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4
- **상태·통신:** Zustand(`store/useStore.ts`) · Axios(`lib/api.ts`) · Framer Motion · Lucide React
- **영상 프레임 캡처 프록시:** `app/api/proxy-stream/route.ts`가 백엔드 출처의 서명된 `/api/web/plants/stream/:ticket` 경로만 허용하여 첫 JPEG 프레임(최대 5MB)을 추출하고 성장 기록 첨부 이미지로 전달합니다.
- **보안 헤더 & PWA:** `next.config.ts`에서 모든 응답에 `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `Permissions-Policy: camera=(), microphone=(), geolocation=()` 헤더를 설정하며, `app/manifest.ts`와 `public/sw.js`·`public/offline.html`로 설치형 웹앱과 오프라인 폴백을 제공합니다.

```text
.
├── app/
│   ├── (auth)/
│   │   ├── login/page.tsx              # 이메일 로그인
│   │   └── signup/page.tsx             # 회원가입
│   ├── (main)/
│   │   ├── home/page.tsx               # 홈 정원 요약 · 최근 성장 소식 · 사이트별 필터
│   │   ├── market/page.tsx             # 사이트별 작물 카탈로그 · 카테고리/정렬 · 애칭 입력
│   │   ├── checkout/[plantId]/page.tsx # 계좌이체 분양 주문 · 쿠폰 검증/적용 · 주문 취소
│   │   ├── live/[plantId]/page.tsx     # 실시간 MJPEG 영상 · 센서 조회 · 기록 캡처 · Y-Farm 급수
│   │   ├── record/page.tsx             # 식물별 성장 기록 타임라인 · 상세 바텀 시트
│   │   ├── mypage/page.tsx             # 내 정원 목록 · 식물 애칭 변경/파양 · 문의 정보
│   │   ├── notifications/page.tsx      # 알림 목록 · 읽음 처리 · 페이지네이션
│   │   └── profile/page.tsx            # 프로필 수정 · 비밀번호 변경 · 로그아웃
│   ├── api/proxy-stream/route.ts       # 서명된 백엔드 MJPEG 스트림 검증 및 단일 JPEG 캡처 API
│   ├── layout.tsx                      # 루트 레이아웃 (PhoneFrame + ServiceWorkerRegistration)
│   ├── manifest.ts                     # PWA 웹 앱 매니페스트
│   └── page.tsx                        # 스플래시 및 세션 확인 리다이렉트
├── components/
│   ├── layout/                         # BottomNav, BrandLogo, PhoneFrame, SessionGate
│   ├── live/                           # StreamViewIcons
│   ├── ui/                             # BottomSheet, PullToRefreshStatus, RequestState
│   └── ServiceWorkerRegistration.tsx   # 서비스 워커 등록
├── lib/                                # API 클라이언트(api/get/post/patch/delete), 에러·성장·임시저장 유틸
├── store/                              # Zustand 전역 사용자·식물 스토어
├── public/                             # PWA sw.js, offline.html, 브랜드·작물 이미지
├── next.config.ts                      # 보안 헤더 및 원격 이미지 origin 허용 설정
└── .env.example                        # 프론트엔드 환경변수 예시
```

### 주요 라우트 요약

| 경로 | 역할 | 인증 필요 |
| --- | --- | --- |
| `/` | 토큰 확인 후 `/home` 또는 `/login`으로 이동 | 자동 확인 |
| `/login`, `/signup` | 이메일 로그인 및 회원가입 | 아니오 |
| `/home` | 정원 요약 지표(식물 수·평균 성장률·기록·수확 횟수), 최근 기록, 사이트별 식물 목록 | 예 |
| `/market` | 수경재배·Y-Farm 작물 카탈로그 탐색, 카테고리 필터 및 가격/추천순 정렬 | 예 |
| `/checkout/[plantId]` | 보유 쿠폰 조회·코드 검증, 계좌이체 주문 접수, 입금 대기 안내 및 취소 | 예 |
| `/live/[plantId]` | 실시간 MJPEG 영상 시청(`crop`/`full`), 스와이프 식물 전환, 프레임 캡처, Y-Farm 급수 | 예 |
| `/record` | 식물 캐러셀과 성장 기록 타임라인, 상세 바텀 시트 | 예 |
| `/mypage` | 프로필 요약, 내 식물 관리 시트(성장률·예상 수확일·애칭 수정·파양) | 예 |
| `/notifications`, `/profile` | 알림 목록·읽음 처리 및 회원 정보·비밀번호 변경 | 예 |
| `/api/proxy-stream` | 서명된 백엔드 스트림 URL 검증 후 MJPEG 중계(`GET`) 및 단일 JPEG 캡처(`POST`) | 서명 티켓 검증 |

## 주요 기능 (모듈별)

- **홈 정원 요약 (`app/(main)/home`)** — 보유 식물 수, 평균 성장률, 성장 기록·수확 횟수와 최근 성장 소식을 집계하고 전체·수경재배·Y-Farm 단위로 필터링합니다.
- **분양 마켓 및 주문·쿠폰 (`app/(main)/market`, `checkout/[plantId]`)** — 수경재배와 Y-Farm 상품 카탈로그를 서버 기준으로 조회해 분양 가능·예정 상태를 구분 표시합니다. 체크아웃에서 정률·정액 쿠폰을 검증·적용하고, 계좌이체 주문 접수 및 입금 확인 전 주문 취소를 지원합니다.
- **실시간 영상·센서·캡처 (`app/(main)/live/[plantId]`, `app/api/proxy-stream`)** — 백엔드가 발급한 단기 서명 `streamingUrl`을 `crop`/`full` 모드로 표시하며, 확대 모드에서 두 손가락 핀치 줌(1~4배)·드래그 이동·90도 회전을 지원합니다. 수경재배 식물은 30초 주기로 온도·습도·토양 ADC·조도 센서 값을 갱신하고, 현재 스트림 화면을 캡처해 성장 기록에 바로 첨부할 수 있습니다.
- **Y-Farm 정량 급수 (`app/(main)/live/[plantId]`)** — Y-Farm 식물에서만 급수 시트를 열어 10/20/30/50/100mL 정량 급수를 요청합니다. `Idempotency-Key`를 유지해 불확실한 네트워크 오류 시 중복 급수를 방지하고, `PENDING → DISPATCHED → COMPLETED / FAILED / NEEDS_REVIEW` 상태를 폴링해 안내합니다.
- **성장 기록·내 식물·계정·PWA (`record`, `mypage`, `profile`, `notifications`, `public/sw.js`)** — 작성 중인 기록과 애칭을 탭 임시 저장(`lib/drafts.ts`)으로 보존하며, 당겨서 새로고침(`lib/usePullToRefresh.ts`), 접근성 포커스 트랩이 적용된 `BottomSheet`, 서비스 워커 기반 오프라인 페이지를 제공합니다.

## 환경변수 및 실행 방법

### 1. 환경변수 설정

`.env.example`을 `.env.local`로 복사해 필요한 값을 입력합니다.

```env
# 로컬 개발 시 연결할 백엔드 API 및 이미지 origin
NEXT_PUBLIC_API_BASE_URL=http://localhost:5000
NEXT_PUBLIC_IMAGE_BASE_URL=http://localhost:5000

# 마이페이지 문의 섹션에 표시되는 공개 연락처(선택)
NEXT_PUBLIC_COMPANY_REPRESENTATIVE=
NEXT_PUBLIC_COMPANY_PHONE=
NEXT_PUBLIC_COMPANY_ADDRESS=
```

> **참고:** `lib/apiBaseUrl.ts`는 로컬 개발 환경(`NODE_ENV !== "production"`)에서 `NEXT_PUBLIC_API_BASE_URL`(기본값 `http://localhost:5000`)을 사용하며, 운영 빌드(`NODE_ENV === "production"`)에서는 배포된 Render 백엔드 주소(`https://wave-root-backend.onrender.com`)를 사용하도록 고정되어 있습니다.

### 2. 설치 및 실행

```bash
npm install
npm run dev
```

개발 서버가 실행되면 브라우저에서 `http://localhost:3000`으로 접속합니다.

### 3. 린트 및 프로덕션 빌드

```bash
npm run lint
npm run build
npm start
```
