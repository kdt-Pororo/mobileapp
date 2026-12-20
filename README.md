# 📱 NESTEP 임신·출산 통합 케어 플랫폼 - 산모 모바일 Frontend

**임신·출산 통합 케어 서비스 NESTEP**의 모바일용 프론트엔드입니다.
임신 주차 관리, 증상·검진 기록, AI 조산 위험도 예측, 의료진 연동, 병원 지도, 커뮤니티, 베이비샵, 정부 지원 정책 안내까지 제공합니다.

<br>

## ✨ 주요 기능

### 👩 산모 · 보호자
| 기능 | 설명 |
|---|---|
| **소셜 로그인 · 온보딩** | 카카오 · 네이버 · 구글 로그인 (앱 딥링크로 복귀), 가입 추가 정보 입력 |
| **임신 정보 관리** | 임신 등록 · 수정, 종료된 임신 목록, 출산 예정일 · 주차 표시 |
| **캘린더** | 월별 일정, 날짜별 상세 일정 |
| **산전 검진 기록** | 검진 기록 목록 · 상세, AI 위험도 결과 확인 |
| **증상 기록** | 오늘의 증상 기록, 증상 상세 · 수정 |
| **의료진 · 보호자 연결** | 내 담당 의료진, 보호자 관리, 내 임신 목록 |
| **알림** | FCM 푸시 알림, 알림 목록 |

### 🌐 공통 서비스
| 기능 | 설명 |
|---|---|
| **병원 찾기** | 카카오맵(WebView) 기반 주변 병원 검색, 현재 위치 사용 |
| **임신 가이드 · 지원 정책** | 임신 가이드, 정부 지원 정책 상세 |
| **커뮤니티** | 게시글 목록 · 검색 · 작성 · 수정, 사진 첨부(카메라 · 갤러리) |
| **베이비샵** | 상품 · 카테고리 · 찜 · 장바구니 · 쿠폰 · 주문 · 결제 · 주문 내역 · 리뷰 · 고객센터 |

<br>

## 🧰 기술 스택

| 구분 | 기술 |
|---|---|
| **Language** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| **Framework** | ![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white) ![React Native](https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=black) ![Expo Router](https://img.shields.io/badge/Expo_Router-000020?style=flat-square&logo=expo&logoColor=white) |
| **Styling** | ![NativeWind](https://img.shields.io/badge/NativeWind_(Tailwind)-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) |
| **Server State** | ![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white) |
| **Client State** | ![Zustand](https://img.shields.io/badge/Zustand-443E38?style=flat-square) |
| **Storage** | Expo SecureStore (토큰), AsyncStorage |
| **Push** | ![Firebase](https://img.shields.io/badge/Firebase_Cloud_Messaging-FFCA28?style=flat-square&logo=firebase&logoColor=black) expo-notifications |
| **Device** | expo-camera, expo-image-picker, expo-location, expo-web-browser, react-native-webview |
| **Dev Tools** | EAS Build, ESLint, ngrok |

<br>

## 🏗️ 시스템 구조

```
┌──────────────────────────────┐
│ 스마트폰 (Expo Go / 개발 빌드)│
└──────────────┬───────────────┘
               │  https (ngrok)
               ▼
     ┌───────────────────┐
     │  FastAPI Backend  │──── AI 위험도 예측
     │  (localhost:10000)│
     └─────────┬─────────┘
               │
       ┌───────┴────────┐
       ▼                ▼
  Firebase FCM     Kakao Map (WebView)
  (푸시 알림)         (병원 지도)
```

**레이어 구조**: `src/app(화면)` → `components` → `hooks` → `api`
API 호출은 `src/api/client.ts` 공통 클라이언트를 거치고, 토큰은 `SecureStore`에 보관합니다.

<br>

## 📁 프로젝트 구조

```
mobileapp/
├── src/
│   ├── app/                    # Expo Router 화면 (파일 기반 라우팅)
│   │   ├── (auth)/             #   로그인 · 온보딩
│   │   └── (protected)/        #   로그인이 필요한 화면
│   ├── api/                    # 도메인별 API 호출 (client.ts 공통 클라이언트)
│   ├── components/
│   │   ├── protected/          #   화면별 컴포넌트 · 푸시 알림 처리
│   │   ├── common/ · ui/       #   공통 컴포넌트
│   │   └── auth/ · user/
│   ├── hooks/                  # 커스텀 훅
│   ├── stores/                 # Zustand 전역 상태
│   ├── providers/              # Provider
│   ├── types/ · enums/         # 타입 · 열거형
│   ├── constants/ · lib/       # 상수 · 유틸
│   └── styles/
├── assets/                     # 아이콘 · 스플래시 이미지
├── app.json                    # Expo 설정 (scheme, 권한, 플러그인)
└── eas.json                    # EAS 빌드 설정
```

<br>

## 🔔 푸시 알림

방문 일정 리마인더 등 백엔드에서 보내는 알림을 **Firebase Cloud Messaging**으로 받습니다.

### 동작 흐름
```
앱 실행 → 알림 권한 요청 → FCM 푸시 토큰 발급
        → 백엔드에 기기 토큰 등록
        → 백엔드가 일정 · 보호자 알림 발송 → 앱에서 수신 · 알림 목록 표시
```

### Expo Go와 개발 빌드
| 구분 | Expo Go | 개발 빌드 |
|---|---|---|
| 설치 | 스토어에서 Expo Go 설치 | 팀에서 공유한 APK 설치 |
| 소셜 로그인 복귀 주소 | `exp://PC-IP:8081/--/` | `workspace://` |
| 푸시 알림 | ❌ | ✅ (Android 실기기만) |
| 추천 대상 | 로그인 · 화면 개발 | 푸시까지 테스트 |

> ⚠️ 에뮬레이터에서는 푸시 토큰을 받을 수 없습니다.

<br>

## 🔐 앱 권한

| 권한 | 사용 목적 |
|---|---|
| 카메라 | 게시글 · 프로필 사진 직접 촬영 |
| 사진(갤러리) | 프로필 사진 · 게시글 이미지 첨부 |
| 마이크 | 동영상 촬영 시 녹음 |
| 위치 | 주변 병원 찾기 |
| 알림 | 일정 · 보호자 푸시 알림 |

<br>

## 🗺️ 화면 구성

| 경로 | 설명 |
|---|---|
| `/login`, `/onboarding` | 로그인 · 가입 추가 정보 |
| `/` | 홈 |
| `/pregnancies`, `/pregnancies/new`, `/pregnancies/ended` | 임신 목록 · 등록 · 종료된 임신 |
| `/pregnancies/[pregnancyId]` | 임신 상세 · 수정(`/update`) |
| `/pregnancies/[pregnancyId]/calendar` | 캘린더 · 날짜별 일정(`/[date]`) |
| `/pregnancies/[pregnancyId]/records` | 검진 기록 목록 · 상세 |
| `/pregnancies/[pregnancyId]/symptoms` | 증상 기록 · 오늘의 증상(`/today`) · 수정(`/edit`) |
| `/community/**` | 커뮤니티 (목록 · 검색 · 상세 · 작성 · 수정) |
| `/facilities` | 병원 찾기 |
| `/pregnancy-guide/**` | 임신 가이드 · 지원 정책 |
| `/shop/**` | 베이비샵 (상품 · 카테고리 · 찜 · 장바구니 · 쿠폰 · 주문 · 결제 · 리뷰 · 고객센터) |
| `/my`, `/my/my-pregnancies`, `/my/my-doctors`, `/my/my-guardians` | 마이페이지 · 내 임신 · 담당 의료진 · 보호자 |
| `/notifications` | 알림 |

<br>

## 🚀 시작하기

### 1. 사전 준비
- [Node.js](https://nodejs.org/) 20 이상
- 실행 중인 [backapp](https://github.com/kdt-Pororo/backapp) 서버
- [ngrok](https://ngrok.com/) (폰에서 PC의 백엔드에 접속하기 위해 필요)
- 스마트폰에 Expo Go 또는 개발 빌드 APK 설치

### 2. 저장소 클론
```bash
git clone https://github.com/kdt-Pororo/mobileapp.git
cd mobileapp
```

### 3. 패키지 설치
```bash
npm install
```

### 4. 환경 변수 설정
`.env.example`을 복사해 `.env`를 만들고 값을 채웁니다.
```bash
cp .env.example .env
```

| 구분 | 주요 변수 |
|---|---|
| Backend | `EXPO_PUBLIC_BACKEND_URL` (실기기는 ngrok `https` 주소) |
| Map | `EXPO_PUBLIC_KAKAO_MAP_JS_KEY` |

> 🔒 `.env`, ngrok authtoken, Firebase 서비스 계정 키는 절대 커밋하지 마세요.

### 5. 앱 실행
```bash
# 백엔드를 외부에 노출 (별도 터미널)
ngrok http --domain=<내도메인> 127.0.0.1:10000

# Expo 개발 서버 실행
npx expo start
```

- **Expo Go**: 터미널의 QR 코드를 스캔해 실행
- **Android / iOS**: `npm run android`, `npm run ios`

### 6. (선택) 개발 빌드
푸시 알림을 테스트하려면 EAS로 개발 빌드를 만듭니다.
```bash
eas build --profile development --platform android
npx expo start --dev-client
```

<br>

## 🧪 테스트

```bash
npm run lint
```

ESLint(`eslint-config-expo`)로 코드 규칙을 검사합니다. 화면 동작은 Expo Go 또는 개발 빌드로 실기기에서 확인합니다.

<br>

## 📚 관련 문서

| 문서 | 내용 |
|---|---|
| [TEAM_SETUP_NGROK_FIREBASE.md](https://github.com/kdt-Pororo/backapp/blob/main/TEAM_SETUP_NGROK_FIREBASE.md) | ngrok · 개발 빌드 · Firebase 푸시 세팅 가이드 |
| [backapp README](https://github.com/kdt-Pororo/backapp#readme) | 백엔드 API · AI 위험도 모델 |

<br>

## 🔗 관련 저장소

| 저장소 | 설명 |
|---|---|
| [backapp](https://github.com/kdt-Pororo/backapp) | FastAPI 백엔드 · AI 모델 |
| [frontapp](https://github.com/kdt-Pororo/frontapp) | 산모 · 보호자 웹 |
| [frontapp-doctor](https://github.com/kdt-Pororo/frontapp-doctor) | 의료진 웹 |
| [frontapp-admin](https://github.com/kdt-Pororo/frontapp-admin) | 관리자 웹 |
| [mobileapp](https://github.com/kdt-Pororo/mobileapp) | 산모 · 보호자 모바일 앱 (현재 저장소) |

<br>

## 👥 Team

| 이름 | 역할 | GitHub |
|---|---|---|
| **오승현** | **백엔드** — 회원 · 소셜 로그인(OAuth/JWT), 임신 정보 · 홈 화면, 캘린더, 산전 검진 기록, 임신 종료 처리, 산모 건강 위험도 예측 모델<br>**산모 웹** — 임신 등록 · 상세 화면, 온보딩, 마이페이지, 커뮤니티 화면, 베이비샵 상세 · 주문 화면<br>**의료진 웹** — 산모 관리 종료 처리, 예측 결과 안내 · 산모 메뉴 개선<br>**모바일** — 로그인 · 회원, 마이페이지, 임신 정보, 캘린더, 커뮤니티 화면, 앱 공통 레이아웃  | [@shoh03](https://github.com/shoh03) |
| **오준승** | **백엔드** — 병원 지도, 의료진 가입 · 로그인, 산모 연결 요청, 검진 기록 작성 · 열람 · 수정 이력, 방문 일정 · 알림, 조산 예측 모델, 위험도 예측 연동<br>**산모 웹** — 임신 상세 화면, 병원 찾기(지도), 마이페이지, 의료진 연결 화면<br>**의료진 웹** — 의료진 웹 전반 (온보딩 · 면허 제출, 대시보드, 산모 연결 · 상세, 검진 기록 작성 · 정정, 위험도, 방문 일정, 공유 기록 열람)<br>**관리자 웹** — 관리자 앱 초기 구성, 의료진 신청 검토 화면, 진료기록 접근 감사 화면<br>**모바일** — 병원 찾기(지도), 알림, 마이페이지 | [@jin05103-prog](https://github.com/jin05103-prog) |
| **박지호** | **백엔드** — 커뮤니티(게시글 · 댓글 · 신고), 관리자 페이지 · 계정, 면허증 위조 판별 AI 및 해당 AI 연동<br>**산모 웹** — 커뮤니티 (피드 · 게시글 · 댓글)<br>**관리자 웹** — 관리자 화면 전반 (레이아웃 · 대시보드 · 회원 · 신고 · 병원 · 베이비샵), 의료진 검토 · AI 위조 분석 화면<br>**모바일** — 커뮤니티 (게시글 · 작성 · 수정) | [@Bucheo](https://github.com/Bucheo) |
| **이시우** | **백엔드** — 메인 페이지, 증상 기록<br>**산모 웹** — 메인 페이지, 증상 기록 화면<br>**모바일** — 증상 기록, 하단 내비게이션 | [@2-si-u](https://github.com/2-si-u) |  
| **이예나** | **백엔드** — 베이비샵, 정부 지원 정책 수집<br>**산모 웹** — 베이비샵, 임신 가이드 · 지원 정책 화면<br>**모바일** — 베이비샵, 임신 가이드 · 지원 정책 | [@LEE0202020](https://github.com/LEE0202020) |

---

<p align="center">© 2026 kdt-Pororo. All rights reserved.</p>
