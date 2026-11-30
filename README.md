<!-- portfolio:features:start -->
## Wave-Lab rootWeb (싹키워) — 식물 분양·실시간 영상 스마트팜 앱

> 스마트팜 작물을 분양받아 카메라 영상으로 지켜보고 성장 기록·급수 요청을 하는 모바일 웹 서비스임

사용자가 스마트팜의 작물을 온라인으로 분양받고, 자기 식물이 심긴 카메라 영역의 영상과 센서 값을 모바일 웹앱(싹키워)에서 보는 서비스다. 수경재배 사이트는 RDK X5가 Tapo C110 4대의 RTSP 영상을 6×3 영역으로 잘라 사용자별 스트림으로 내보내고 ESP32-C3 센서 값을 백엔드로 보낸다. 백엔드는 분양 주문·쿠폰·카메라 배정·관리자 콘솔을 맡고, 2026-11에는 라즈베리파이 기반 Y-Farm 사이트를 추가해 영상과 정량 급수 명령을 같은 API로 다룬다. Y-Farm 장치 쪽 코드는 별도 항목 'RasberryPI 스마트팜'에 정리돼 있다.

- **기간:** 2026.07.18 – 2026.11.13
- **형태:** 개인 프로젝트 · 대외활동
- **내 역할:** 백엔드·프론트엔드·RDK X5 장치 서비스 전체 담당, 커밋 83/83
- **진행 상태:** 동작하는 프로토타입
- **저장소:** [wave_root_backend](https://github.com/hyunsung213/wave_root_backend) (백엔드) · [wave_root_client](https://github.com/hyunsung213/wave_root_client) (프론트엔드)
- **배포:** https://wave-root-client.vercel.app
- **이 저장소:** 프론트엔드

### 주요 기능

#### 사용자 앱 (싹키워)

- **홈 정원 요약** — 내 식물 수, 평균 성장률, 성장 기록·수확 횟수와 최근 성장 소식을 보여주고 전체·수경재배·Y-Farm으로 걸러 본다.
- **분양 마켓** — 사이트(수경재배·Y-Farm)별 작물 카탈로그를 분양 가능·예정·중단 상태와 가격, 생장 형태·첫 수확 예상·적정 온도 같은 재배 정보와 함께 보여준다.
- **분양 주문·쿠폰** — 작물과 애칭·입금자명을 입력해 계좌이체 주문을 만들고, 정률·정액 쿠폰을 검증해 적용한다. 가격은 서버 카탈로그 값만 쓰고 쿠폰은 사용자당 한 번만 예약되며 주문 취소 시 반환된다.
- **실시간 영상·성장 기록** — 식물 영역 MJPEG 영상을 축소 시 영역 crop, 확대 시 전체 화면으로 보며 확대·이동할 수 있다. 현재 프레임을 캡처해 사진과 글로 성장 기록을 남기고, 수경재배 식물은 30초마다 센서 값을 갱신한다.
- **내 식물·기록 관리** — 식물별 성장률·입양일·예상 수확일·남은 일수를 보고 애칭 변경·삭제를 하며, 기록 탭에서 식물별 성장 기록을 시간순으로 모아 본다.
- **계정·알림·PWA** — 이메일 가입·로그인(bcrypt, JWT, 비밀번호 변경 시 이전 토큰 무효), 프로필·비밀번호 변경, 알림 목록·읽음 처리를 제공하고 오프라인 안내 페이지를 갖춘 설치형 웹앱(PWA)으로 동작한다.

#### Y-Farm 정량 급수

- **급수 요청·상태 확인** — Y-Farm 식물에만 급수 시트를 열어 1\~100mL를 요청하고, Idempotency-Key로 재전송해도 명령이 하나만 생기게 한다. 접수→급수 중→완료(추정량)·실패·확인 필요 상태를 폴링해 보여준다.
- **장치 명령 큐** — Pi 전용 키·장치 ID로 인증한 장치가 가장 오래된 명령을 claim하며, 고유 인덱스로 장치당 활성 명령을 한 건으로 묶는다. 완료 보고는 commandId로 멱등 처리해 추정 급수 기록을 남긴다.
- **안전 스위치·검토 잠금** — 명령 생성·claim은 PI_IRRIGATION_ENABLED와 ARMED가 모두 켜져야 하고 수경재배 식물은 409로 거부한다. 실행 여부가 불확실한 실패는 NEEDS_REVIEW로 잠그고 관리자가 현장 확인 후에만 해제한다.

#### 영상·센서 연동

- **서명 티켓 영상 프록시** — 식물 상세 조회 때 소유자를 확인하고 짧은 수명의 서명 티켓(RDK용, Pi용 HS256)을 담은 스트림 URL을 발급한다. Render 백엔드가 Tailscale HTTP 프록시로 장치에 붙어 MJPEG를 중계하므로 브라우저는 장치 주소를 모른다.
- **미리보기·프레임 캡처** — 티켓으로 단일 JPEG 미리보기를 받고, Next.js API 라우트가 같은 출처의 스트림에서 첫 JPEG 프레임만 잘라(최대 5MB) 성장 기록 이미지로 넘긴다.
- **센서 현재값·이력** — RDK가 60초마다 보낸 식물별 스냅샷(온도·습도·토양 ADC·조도)을 3분 넘으면 503으로 막아 반환하고 10분 평균 로그를 쌓는다. Y-Farm 식물은 Pi 상태 API를 읽어 같은 형식으로 변환한다.
- **카메라 감시·Discord 알림** — 서버 시작 시 카메라 프레임 수신을 주기적으로 확인해 두 번 연속 실패하면 끊김·복구를 Discord로 알리고, 가입·새 주문 알림도 관리자가 켜고 끌 수 있다.

#### 관리자 콘솔 (/admin)

- **대시보드·사용자** — 단일 HTML 관리자 화면에서 월별 가입자·누적 추이·스트리밍 비율·작물 분포를 Chart.js로 보고, 사용자를 이름·이메일·식물 수로 검색·정렬한다.
- **주문 확정·식물 생성** — 입금 확인 후 주문을 확정하면 주문 ID 기준 upsert로 식물을 한 번만 만들고 사용자에게 '분양 확정' 알림을 보낸다. 확정 화면은 같은 작물이 심긴 빈 카메라 영역을 먼저 추천한다.
- **상품·쿠폰 관리** — 사이트별 상품의 분양 상태·가격·재배 기간을 바꾸고, 쿠폰을 만들어 특정 사용자에게 발급하거나 비활성화한다.
- **카메라 영역 설정** — 카메라별 원본·보정·번호 그리드 영상을 비교하고, 원본에 네 점을 끌어 베드 평면화를, 보정 영상에 두 점을 끌어 식물 영역(카메라당 최대 144개)을 지정해 RDK에 저장한다.
- **배정·재배 배치 관리** — 식물을 카메라 영역(RDK) 또는 Pi 스트림, Pi 사출구·펌프에 배정하고, 4대×18칸 실제 재배 배치를 기록한다. 배치와 실제 배정을 대조해 계획 해시를 확인한 뒤에만 적용하는 재매칭 스크립트가 있다.
- **Y-Farm Pi 점검** — 관리자 화면에서 Pi의 서보·펌프·센서 상태를 읽고, 확인 창을 거쳐 서보를 지정 사출구(1·3\~9번)로 옮긴다.

#### RDK X5 장치 서비스

- **식물 영역별 영상** — C110 4대의 RTSP를 카메라당 한 리더로 받아 렌즈·원근 보정과 베드 자동 정렬 후 6×3(1\~18번) 또는 지정 영역을 잘라 1280×720·15fps MJPEG로, 전체 화면은 1920×1080·10fps로 내보낸다. 시청자가 없으면 30초 뒤 연결을 닫는다.
- **사용자 배정·토큰** — 빈 영역 조회, 영역 배정·이동·해제를 SQLite로 관리하고 배정마다 토큰 nonce를 둬 해제 후 옛 토큰을 막는다. 전체 배정을 기대 상태와 비교해 한 트랜잭션으로 바꾸는 재매칭 API가 있다.
- **센서 수집·전송** — ESP32-C3 펌웨어가 SENSORS 명령에 DHT11 온습도·토양·조도 ADC를 JSON으로 답하고, RDK는 이를 폴링해 활성 식물마다 60초 스냅샷과 10분 평균을 백엔드로 아웃바운드 HTTPS 전송한다.
- **카메라 프라이버시·복구** — pytapo로 C110 프라이버시 모드를 첫 시청 직전에 끄고 마지막 시청 30초 뒤 켜며, 화면이 갑자기 분홍색으로 바뀌는 이상을 감지하면 주간/야간 전환·RTSP 재연결로 복구한다.
- **이전 로터리 급수 구성** — ESP32-C3 서보가 'MOVE:&lt;포트>' 명령으로 1\~9번 포트를 20° 간격으로 고르고, RDK가 백엔드 급수 명령을 폴링해 40핀 GPIO로 펌프를 켜는 이전 구성이 보존돼 있다(현재 서비스와 미통합).

### 구조

- 프론트엔드: Next.js 16(App Router) + React 19 + TypeScript + Tailwind CSS 4 + Zustand — 모바일 웹앱(PWA), MJPEG 프레임 캡처용 API 라우트
- 백엔드: Express 4 + Mongoose — 사용자·분양·쿠폰·식물·기록·알림·급수 API, 단일 HTML 관리자 콘솔, rate limit·보안 헤더
- DB: MongoDB(Atlas) — User·Order·Coupon·Plant·Event·SensorSnapshot·Log·Command·Water·BedLayout 등
- 장치(수경재배): RDK X5 + Python Flask·OpenCV·SQLite — C110 RTSP 영역 스트림, 사용자 배정, ESP32-C3 센서 폴링·백엔드 전송
- 장치(Y-Farm): Raspberry Pi 4 게이트웨이 — 서명 티켓 스트림, 급수 명령 claim(별도 항목)
- 연결: Render 백엔드 → Tailscale HTTP 프록시 → 장치, 장치 → 백엔드 아웃바운드 HTTPS
- 배포: 프론트 Vercel, 백엔드 Render(설정 파일의 주소 기준)

### 기술 스택

`Next.js` · `React` · `TypeScript` · `Tailwind CSS` · `Zustand` · `Express` · `MongoDB` · `Mongoose` · `JWT` · `Flask` · `OpenCV` · `SQLite` · `ESP32-C3` · `RDK X5`

<!-- portfolio:features:end -->

This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
