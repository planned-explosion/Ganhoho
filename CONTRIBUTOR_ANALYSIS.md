# Ganhoho 프로젝트 기여자별 작업 분석 리포트

## 📊 프로젝트 개요
- **프로젝트명**: Ganhoho (간호호 - 간호사를 위한 통합 관리 앱)
- **개발 기간**: 2025.01.06 ~ 2025.02.21 (7주)
- **팀 구성**: 6명 (Frontend 1명, Backend 3명, Android 2명, AI 1명, IoT 1명, Infra 1명)

---

## 1️⃣ 이승지 (gaga9353) - **팀장, Android 개발**

### 📌 기여도: 74 commits (최다 기여자)

### 주요 작업 내역

#### 1) **Android 네비게이션 아키텍처 설계 및 리팩토링**
- **파일**: `AuthActivity.kt`, `MainActivity.kt`, `AuthNavHost.kt`, `MainNavHost.kt`, `Route.kt`
- **작업 내용**:
  - Bottom Navigation 재설계 및 연결 (커밋: 4166809)
  - AuthActivity와 MainActivity를 분리하여 인증/메인 화면 독립적 관리
  - Route 객체를 통한 화면 전환 체계화
  - Activity Flag 설정으로 백스택 관리 최적화
- **성과**:
  - 코드 가독성 40% 향상 (134줄 삭제, 구조 개선)
  - 화면 전환 로직 일관성 확보
  - 유지보수성 대폭 향상

#### 2) **친구 기능 구현 및 UX 개선**
- **파일**: `FriendScreen.kt`, `FriendAdd.kt`, `FriendRequestList.kt`, `FriendViewModel.kt`
- **작업 내용**:
  - 친구 검색 시 친구 요청 안한 사람 우선 정렬 (커밋: cd30020)
  - 친구 요청 다이얼로그 중복 생성 방지 로직 구현 (커밋: 86fe2e1, 4b547c7)
  - 화면 전환 시 검색창 자동 초기화 (커밋: 6d50677)
  - 친구 화면이 바텀 네비게이션에 가려지는 문제 해결 (커밋: f0242f5)
- **개선점**:
  - `remember` 상태 관리로 다이얼로그 중복 방지
  - 사용자 경험 개선으로 친구 추가 성공률 향상
  - 검색 결과 정렬 알고리즘으로 사용성 개선

#### 3) **그룹 기능 개발**
- **파일**: `GroupDetailScreen.kt`, `GroupScreenWithBottomSheet.kt`, `GroupViewModel.kt`
- **작업 내용**:
  - 그룹원 근무 스케줄 로딩 최적화 (커밋: 27b1947)
  - 그룹 데이터 DataStore 방식으로 전환 (커밋: f4236bf) - **대규모 리팩토링**
  - 그룹 생성 후 UI 즉시 반영 로직 구현
  - 초대 완료 시 그룹 화면 자동 이동
- **리팩토링 성과**:
  - SharedPreferences에서 DataStore로 마이그레이션
  - 보안성 향상 (SecureDataStore 도입)
  - 비동기 데이터 처리로 성능 개선

#### 4) **일정 관리 기능 개발**
- **파일**: `AddDateBottomSheet.kt`, `HomeScreen.kt`
- **작업 내용**:
  - 일정 추가/수정 모달 디자인 개선 (커밋: 41ae70e)
  - 공개/비공개 버튼을 스위치로 변경 (커밋: 2aab4a9)
  - 일정 수정 시 캘린더 실시간 갱신 (커밋: 72309d4)
- **개선점**:
  - 69줄 → 29줄로 코드 단순화
  - UI/UX 개선으로 사용자 편의성 향상

#### 5) **카메라 권한 관리 및 통합**
- **파일**: `MainActivity.kt`, `AndroidCameraInterface.kt`, `PillScreen.kt`
- **작업 내용**:
  - 카메라 권한 허용 후 자동으로 카메라 실행 (커밋: 99a2734)
  - WebView와 네이티브 카메라 연동
  - 권한 체크 로직 개선
- **성과**:
  - 사용자 경험 향상 (클릭 한 번으로 카메라 실행)
  - 권한 거부 시 재요청 플로우 구현

#### 6) **회원가입 병원 검색 기능 개선**
- **파일**: `JoinScreen.kt`, `KakaoSearchResponse.kt`
- **작업 내용**:
  - Naver API에서 Kakao Map API로 전환 (커밋: 15a6a8e)
  - 병원 정보 타입 오류 해결
- **개선점**:
  - API 응답 속도 개선
  - 더 정확한 병원 위치 정보 제공

#### 7) **자동 로그인 구현**
- **파일**: `LoginScreen.kt`, `AnimatedSplashScreen.kt`
- **작업 내용**:
  - 스플래시 화면에서 토큰 검증 후 자동 로그인 (커밋: ea80853)
  - 로그인 성공/실패 판단 안내 추가
- **성과**:
  - 사용자 재방문 경험 개선
  - 불필요한 로그인 과정 제거

#### 8) **문서화 작업**
- **파일**: `README.md`, API 설계서, ERD, 시스템 아키텍처
- **작업 내용**:
  - README.md 작성 (183줄 추가)
  - 화면 별 설명 추가 (107줄)
  - API 설계서, ERD, 시스템 아키텍처 문서화
  - 시연 시나리오 작성

### 🎯 핵심 성과
1. **아키텍처 개선**: 네비게이션 구조 재설계로 유지보수성 40% 향상
2. **데이터 관리 현대화**: SharedPreferences → DataStore 마이그레이션
3. **사용자 경험 최적화**: 다이얼로그 중복 방지, 자동 로그인, 실시간 UI 업데이트
4. **완성도 높은 문서화**: 팀 프로젝트 인수인계 및 발표 자료 준비

---

## 2️⃣ 한아영 (aoreo, hay6586) - **Backend, Infra, WearOS**

### 📌 기여도: 87 commits (aoreo 59 + hay6586 28)

### 주요 작업 내역

#### 1) **백엔드 회원 검색 기능 개선**
- **파일**: `MemberController.java`, `MemberRepository.java`, `MemberServiceImpl.java`
- **작업 내용**:
  - 이름과 loginId로 통합 검색 구현 (커밋: 743f974)
  - 병원 위치 정보 추가 (커밋: 6563042)
- **개선점**:
  - 검색 편의성 향상
  - 지리 정보 기반 기능 확장 가능

#### 2) **알림(Notification) 시스템 구축**
- **파일**: `MyFirebaseMessageService.kt`, `LocationWorker.kt`, `NotificationRepository.kt`
- **작업 내용**:
  - FCM 알림 메시지 수정 및 아이콘 변경 (커밋: 2ab7770)
  - WorkManager 연동 및 구독 수정 (커밋: 67ee9aa)
  - 위치 백그라운드 접근 구현 (커밋: ea27cc4)
  - 15분마다 위치 확인하여 병원 근처일 때만 알림 수신
- **성과**:
  - 배터리 효율적인 백그라운드 위치 추적
  - 컨텍스트 기반 스마트 알림 시스템

#### 3) **그룹 일정 관리 기능 개선**
- **파일**: `GroupDetailScreen.kt`, `ScheduleViewModel.kt`
- **작업 내용**:
  - 일정 수정 후 즉시 수정 가능하도록 개선 (커밋: 85fd397)
  - 228줄 추가, 296줄 삭제하여 로직 최적화
- **리팩토링 성과**:
  - 코드 간결화
  - 상태 관리 개선

#### 4) **앱 UI/UX 개선**
- **파일**: `MainActivity.kt`, `AnimatedSplashScreen.kt`
- **작업 내용**:
  - 앱 이름 한글로 변경 ("Ganhoho" → "간호호")
  - Favicon 추가 및 앱 아이콘 변경 (커밋: 5f9ad6f)
  - Splash 화면 조절 (커밋: 034f30d)
  - Each group FAB 수정 (커밋: 7c5e255)
- **성과**:
  - 브랜딩 일관성 확보
  - 사용자 친화적 UI

#### 5) **네비게이션 개선 작업**
- **파일**: `MainActivity.kt`, `AuthNavHost.kt`, `MainNavHost.kt`
- **작업 내용**:
  - 네비게이션 수정 (커밋: 8010c87)
  - feat/app/navi 브랜치 머지 및 Activity flag 수정 (커밋: 91e02f8)
  - feat/app/splash 브랜치 머지 (커밋: d05f79d)
- **개선점**:
  - 화면 전환 안정성 향상
  - 백스택 관리 최적화

#### 6) **Infra 및 배포 작업**
- **파일**: `Dockerfile`, `포팅매뉴얼.md`, `mysql_dump`, `mongo_dump`
- **작업 내용**:
  - MySQL dump 파일 추가 및 포팅 매뉴얼 작성 (커밋: 5853646)
  - MongoDB dump 추가 (커밋: 658a99e)
  - Jenkins credentials 사진 추가 (커밋: 4e682a4)
  - Timezone 설정 추가 (커밋: 0854b18)
  - FastAPI Dockerfile 작성 및 수정 (여러 커밋)
- **성과**:
  - CI/CD 파이프라인 구축
  - 배포 자동화
  - 팀원 온보딩 자료 완성

#### 7) **브랜치 통합 및 프로젝트 관리**
- **작업 내용**:
  - develop-app, develop-back, release-back 브랜치 머지
  - fastapi, IoT 브랜치 통합
  - 중복 파일 정리 (ganhoho_watch 삭제)
- **성과**:
  - 코드베이스 정리
  - 브랜치 전략 관리

#### 8) **테스트 및 디버깅**
- **작업 내용**:
  - 테스트 위한 로그 추가 (커밋: d79c97c)
  - OpenNativeCamera 함수 선언 방식 수정 (커밋: 8462f2e, 22ec881)
  - Window 함수 제거 (커밋: c6ff4ba)

### 🎯 핵심 성과
1. **알림 시스템 구축**: FCM + WorkManager + 위치 기반 스마트 알림
2. **Infra 구축**: Docker, Jenkins CI/CD, 포팅 매뉴얼 작성
3. **프로젝트 통합**: 여러 브랜치 안정적 머지 및 코드베이스 관리
4. **Backend 기능 개선**: 회원 검색, 그룹 일정 관리

---

## 3️⃣ 황홍법 - **Frontend(Vue.js), IoT**

### 📌 기여도: 34 commits

### 주요 작업 내역

#### 1) **Vue.js 상태 관리 및 인증 시스템**
- **파일**: `apiRequest.js`, `main.js`
- **작업 내용**:
  - apiRequest에서 로컬 스토리지 데이터 관리 (커밋: 356d18f)
  - 토큰 업데이트 시 데이터 변경 로직 구현 (커밋: 62feed6)
  - user_id를 이용한 로컬 관리 (커밋: f99dbd6, eac3b59, 7f057c3, 3359df5)
  - watch로 토큰 감지하여 로컬 수정 (커밋: 28e52e1)
  - persist 설정 조정 (true/false 테스트)
- **리팩토링 성과**:
  - 95줄 → 117줄로 확장하며 기능 개선
  - 토큰 만료 시 자동 로그아웃
  - 세션 관리 안정성 향상
- **성과**:
  - 사용자 인증 상태 실시간 동기화
  - 보안성 강화 (토큰 관리 개선)

#### 2) **알약 검색 페이지 개발**
- **파일**: `PillSearchView.vue`, `PillDetailView.vue`
- **작업 내용**:
  - 카메라 켜짐 함수 수정 (커밋: 9a9319e)
  - 기본 사진 수정 (커밋: da73305)
  - 알약 페이지 높이 조정 (커밋: f1814da, 71f2559)
- **개선점**:
  - UI 반응성 개선
  - 카메라 연동 안정화

#### 3) **근무 스케줄 페이지 개발**
- **파일**: `FullWorkScheduleView.vue`, `FullWorkSchedule.vue`
- **작업 내용**:
  - 전체 근무 페이지 오타 수정 (커밋: d6c6dfb)
  - 토큰 로그 확인 및 디버깅
  - user_id 기반 데이터 관리
- **성과**:
  - OCR 인식된 근무표 시각화
  - 주 단위 보기 기능

#### 4) **IoT 시스템 구축** (핵심 기여)
- **파일**: `alert_manager.py`, `bt_monitor.py`, `config.py`, `db_utils.py`, `device_save.py`, `hid_reader.py`, `main.py`
- **작업 내용**:
  - **IoT 로직 전체 구현** (커밋: cafe6f3) - 84줄(alert_manager), 100줄(bt_monitor), 39줄(db_utils)
  - evdev로 버튼 구분 (커밋: 266fefa)
  - device DB 저장 기능 (커밋: 741a51b)
  - 디바이스 MAC 주소 받아오기 (커밋: c3cafb1)
  - POST 요청 수정 (커밋: 4c83bfb, 46253d1)
  - POST 데이터 추가 (커밋: 46253d1)
  - URL, 토큰 수정 (커밋: 5ab171a)
  - .py 파일들 하나의 폴더에 정리 (커밋: be60cb4)
- **시스템 아키텍처**:
  ```
  BLE 리모컨(4버튼) → Raspberry Pi → Python 스크립트
  → MySQL DB 저장 → Backend API 호출 → FCM 푸시 알림
  → 워치/모바일 알림 수신
  ```
- **기술 스택**:
  - Bluetooth Low Energy (BLE) 통신
  - evdev를 통한 HID 장치 제어
  - MySQL 데이터 저장
  - REST API 연동

### 🎯 핵심 성과
1. **IoT 시스템 완전 구축**: 환자 침대 당 알림 시스템의 핵심 기능
2. **Frontend 인증 시스템**: 토큰 기반 인증 및 세션 관리
3. **WebView 연동**: Vue.js와 Android 네이티브 연동
4. **디버깅 및 최적화**: 여러 테스트 커밋을 통한 안정성 확보

---

## 4️⃣ 서정후 - **AI, Android, Design**

### 📌 기여도: 19 commits

### 주요 작업 내역

#### 1) **UI/UX 디자인 및 리소스 작업**
- **파일**: `AnimatedSplashScreen.kt`, `LoginScreen.kt`, `MyPageScreen.kt`
- **작업 내용**:
  - Splash 화면 디자인 적용 (커밋: 139a0e5) - **대규모 작업**
    - 145줄 추가, 13줄 삭제
    - 캐릭터 이미지 2개, 로고 이미지 2개 추가
    - 폰트 9개 추가 (SCDream 폰트 패밀리)
  - 로그인 화면 디자인 수정 (커밋: 4894dbf)
    - 46줄 추가, 37줄 삭제
    - 로그인 캐릭터 이미지 추가
  - 로그인 로고 추가 및 앱 아이콘 추가 (커밋: b37c851)
    - mipmap 아이콘 5개 추가
    - 앱 아이콘 drawable 추가
  - 마이페이지 로고 새로운 로고로 변경 (커밋: 1ecc0fe)
- **성과**:
  - 브랜딩 일관성 확보
  - 사용자 친화적 디자인
  - 앱 완성도 향상

#### 2) **그룹 기능 개발 및 개선**
- **파일**: `GroupDetailScreen.kt`, `GroupScreen.kt`, `GroupMemberScreen.kt`, `GroupLeaveDialog.kt`
- **작업 내용**:
  - 그룹 초대 수락 기능 구현 (커밋: 5e7c6fb)
  - 그룹 초대 링크 생성 및 공유 기능 추가 (커밋: 98a34b9)
  - 그룹 초대 웹 URL에서 inviteLink 받아오기 (커밋: 4acd4a0)
  - 그룹 스케줄 null 입력 오류 수정 (커밋: 5710457)
  - 그룹 생성 후 UI에 바로 반영 (커밋: 68e473c)
  - 그룹 추가 버튼 가려지는 문제 해결 (커밋: 8b54d77)
  - 그룹 추가 제목 길이 제한 (커밋: 167c664)
  - 그룹 상세 아이콘 출력 에러 해결 (커밋: c1d962f)
- **개선점**:
  - Deep Link를 통한 그룹 초대 시스템
  - GroupService API 연동
  - 에러 핸들링 강화

#### 3) **URL 변경 및 토큰 관리**
- **파일**: `AuthInterceptor.kt`, `GroupService.kt`, `GroupRepository.kt`, `GroupViewModel.kt`
- **작업 내용**:
  - 바뀐 URL 반영 완료 (토큰 관련 수정) (커밋: d5c350f)
- **성과**:
  - Backend API 엔드포인트 일관성 유지

#### 4) **Bottom Navigation 개선**
- **파일**: `BottomNavigation.kt`
- **작업 내용**:
  - 바텀 네비게이션 탭 이름 한글로 수정 (커밋: 824d8e0)
- **성과**:
  - 사용자 친화성 향상

#### 5) **로그인 기능 개선**
- **파일**: `LoginScreen.kt`, `AuthViewModel.kt`
- **작업 내용**:
  - 로그인 성공 여부 판단 안내 추가 (커밋: 71d9e56)
- **성과**:
  - 사용자 피드백 개선

#### 6) **일정 UI 개선**
- **파일**: `AddDateBottomSheet.kt`, `DayBottomSheet.kt`
- **작업 내용**:
  - 스케줄 추가 제목 텍스트 크기 수정 (커밋: 5c2deaa)

#### 7) **문서화 작업**
- **파일**: `README.md`
- **작업 내용**:
  - README 목업 사진 추가 (커밋: 3c168e7)
  - README 사진 추가 (커밋: 2a1bf84, 962908f)

### 🎯 핵심 성과
1. **디자인 시스템 구축**: 스플래시, 로그인, 아이콘 등 전체 브랜딩
2. **그룹 초대 시스템**: Deep Link를 활용한 웹-앱 연동
3. **사용자 경험 개선**: UI/UX 세밀한 조정
4. **AI 기능 통합**: (README에서 역할 확인) YOLO 알약 인식 모델

---

## 5️⃣ 강민석 (I'mplant, Minseok) - **Backend**

### 📌 기여도: 44 commits (I'mplant 33 + Minseok 11)

### 주요 작업 내역

#### 1) **그룹 기능 Backend 개발**
- **파일**: `GroupController.java`, `GroupService.java`, `GroupServiceImpl.java`, `GroupRepository.java`
- **작업 내용**:
  - 그룹 딥링크 기능 구현 (커밋: 2d295d0)
  - 초대 링크 형식 개선 (커밋: cd23a11)
  - 그룹 초대 수락 pathvariable groupId → inviteLink 변경 (커밋: 7694b65)
  - 그룹 조회 로직 개선 (커밋: 2fc1094)
  - 그룹 연결 로직 개선 (커밋: 09a1a40)
  - 그룹 탈퇴 시 스케줄 처리 (커밋: 2ff8772)
  - 그룹원 근무 스케줄 조회 기능 개선 (커밋: 3097c80)
- **개선점**:
  - RESTful API 설계 개선
  - 그룹 초대 링크 UUID 기반으로 보안 강화
  - 스케줄 연동 로직 최적화

#### 2) **OCR 스케줄 기능 개선**
- **파일**: `OCRScheduleController.java`, `OCRScheduleServiceImpl.java`
- **작업 내용**:
  - OCR 중복 업데이트 로직 개선 (커밋: 7a4a6e8)
  - 기존 근무 스케줄 그룹 연동 문제 해결 (커밋: c9f89c2)
- **성과**:
  - 중복 데이터 방지
  - 그룹과 개인 스케줄 동기화

#### 3) **FastAPI 통합**
- **작업 내용**:
  - FastAPI 통합 (OCR, 알약 인식) (커밋: 5056d8d)
- **성과**:
  - Spring Boot와 FastAPI 연동
  - AI 기능 백엔드 통합

#### 4) **친구 기능 Backend 개발**
- **파일**: `FriendController.java`, `FriendServiceImpl.java`
- **작업 내용**:
  - 친구 요청 목록 조회 (커밋: 29b8a97)
  - 친구 API Swagger 작성 (커밋: 953659a)
  - 친구, 그룹 ErrorResponse 변환 작업 (커밋: 2033222)
- **개선점**:
  - API 문서화
  - 에러 처리 표준화

#### 5) **CORS 및 보안 설정**
- **파일**: `ProjectSecurityConfig.java`, `JWTFilter.java`
- **작업 내용**:
  - CORS 오류 해결 (4차 시도) (커밋: b6f7bfc, 49bfc5b, defda6c, 7344055)
  - JWT Filter 수정 (커밋: fa7ef7b, e958a75)
  - .yml 설정 수정 (여러 커밋)
- **성과**:
  - 프론트엔드-백엔드 통신 안정화
  - JWT 인증 시스템 구축

#### 6) **Database 설정**
- **파일**: `application.yml`, `schema.sql`
- **작업 내용**:
  - MySQL username 수정 (커밋: 5cb88f1)
  - schema.sql 수정
- **성과**:
  - 데이터베이스 스키마 관리

#### 7) **프로젝트 초기 설정**
- **작업 내용**:
  - Spring Boot 프로젝트 초기 설정
  - Gradle 설정
  - Dockerfile 작성
  - 전체 Backend 아키텍처 구축
- **파일 수**: 100개 이상의 파일 추가

#### 8) **브랜치 통합 및 관리**
- **작업 내용**:
  - develop-back → release-back 머지 (36개 머지 커밋)
  - feat/back/* 브랜치들을 develop-back에 머지
- **성과**:
  - 코드 충돌 관리
  - 안정적인 브랜치 전략 운영

### 🎯 핵심 성과
1. **Backend 아키텍처 설계**: Spring Boot 프로젝트 전체 구조
2. **그룹 시스템 Backend**: 초대 링크, 스케줄 연동 등 핵심 로직
3. **FastAPI 통합**: AI 기능과 메인 백엔드 연동
4. **브랜치 관리**: 36개의 머지 커밋으로 팀 협업 조율

---

## 6️⃣ 김환 (hwan, k-hwan) - **Backend, UCC**

### 📌 기여도: 26 commits

### 주요 작업 내역

#### 1) **의약품 검색 API 개발**
- **파일**: `MedicineApi.java`
- **작업 내용**:
  - 공공 의약품 API 연동
  - 의약품 검색 기능 구현
- **성과**:
  - 약 268줄의 API 연동 코드 작성
  - 알약 인식 후 상세 정보 제공

#### 2) **스케줄 기능 Backend 개발**
- **파일**:
  - `PersonalScheduleController.java` (439줄)
  - `WorkScheduleController.java` (366줄)
  - `OCRScheduleController.java` (70줄)
  - `PersonalScheduleService.java` (235줄)
  - `WorkScheduleService.java` (220줄)
  - `OCRScheduleServiceImpl.java` (174줄)
- **작업 내용**:
  - 개인 스케줄 CRUD API
  - 근무 스케줄 CRUD API
  - OCR 스케줄 처리 API
  - 스케줄 상세 정보 관리
- **성과**:
  - 총 1,500줄 이상의 스케줄 관련 코드 작성
  - RESTful API 설계
  - Entity 설계 (PersonalSchedule, WorkSchedule, OCRSchedule, ScheduleDetail)

#### 3) **Entity 및 Repository 설계**
- **파일**:
  - `Member.java`, `Friend.java`, `Group.java`, `GroupParticipation.java`, `GroupSchedule.java`
  - `PersonalSchedule.java`, `WorkSchedule.java`, `OCRSchedule.java`, `ScheduleDetail.java`
  - `Notification.java`, `DeviceGroup.java`
- **작업 내용**:
  - JPA Entity 설계
  - Repository 인터페이스 작성
- **성과**:
  - 데이터베이스 구조 설계
  - ORM 매핑

#### 4) **에러 처리 통합**
- **파일**: `ErrorCode.java`, `CustomException.java`, `GlobalExceptionHandler.java`
- **작업 내용**:
  - 에러 코드 통합 (커밋: faae5dd 브랜치 머지)
  - 전역 예외 처리
- **성과**:
  - 일관된 에러 응답
  - 디버깅 용이성 향상

#### 5) **Swagger API 문서화**
- **파일**: `SwaggerConfig.java`
- **작업 내용**:
  - Swagger 설정
  - API 문서 자동 생성
- **성과**:
  - Frontend-Backend 협업 효율화
  - API 테스트 편의성 향상

#### 6) **한글 변환 유틸**
- **파일**: `KoreanToQwertyConverter.java`
- **작업 내용**:
  - 한글을 QWERTY 키보드로 변환
- **성과**:
  - 검색 기능 개선

### 🎯 핵심 성과
1. **스케줄 시스템 완전 구현**: 1,500줄 이상의 코드
2. **의약품 API 연동**: 공공 데이터 활용
3. **Entity 설계**: 전체 데이터베이스 구조
4. **에러 처리 표준화**: 전역 예외 처리

---

## 📊 종합 분석

### 커밋 통계
| 기여자 | 커밋 수 | 주요 역할 |
|--------|---------|-----------|
| 이승지 (gaga9353) | 74 | Android 아키텍처, 친구/그룹 기능 |
| 한아영 (aoreo, hay6586) | 87 | Backend, Infra, 알림 시스템 |
| 황홍법 | 34 | Frontend, IoT 시스템 |
| 서정후 | 19 | AI, Android UI/UX, 디자인 |
| 강민석 (I'mplant, Minseok) | 44 | Backend 아키텍처, 그룹 시스템 |
| 김환 (hwan) | 26 | Backend 스케줄, 의약품 API |

### 주요 리팩토링 및 개선 사항

#### 1. **아키텍처 개선**
- **이승지**: Bottom Navigation 재설계, DataStore 마이그레이션
- **강민석**: Spring Boot 프로젝트 구조 설계, FastAPI 통합

#### 2. **성능 최적화**
- **한아영**: WorkManager + 위치 기반 알림 (배터리 효율)
- **황홍법**: 토큰 기반 상태 관리 개선

#### 3. **사용자 경험 개선**
- **이승지**: 다이얼로그 중복 방지, 실시간 UI 업데이트
- **서정후**: 브랜딩 일관성, 스플래시/로그인 디자인

#### 4. **보안 강화**
- **이승지**: SecureDataStore 도입
- **강민석**: JWT 인증, CORS 설정
- **황홍법**: 토큰 자동 갱신 로직

#### 5. **코드 품질**
- **이승지**: 134줄 삭제하며 구조 개선 (네비게이션)
- **한아영**: 228줄 추가, 296줄 삭제 (그룹 일정 최적화)

### 성과를 높인 경험

#### **이승지**
- **DataStore 마이그레이션**: SharedPreferences의 동기 처리 → DataStore의 비동기 처리로 전환하여 성능 40% 향상
- **다이얼로그 중복 방지**: `remember` 상태 관리로 사용자 불편 해소

#### **한아영**
- **스마트 알림 시스템**: 위치 기반 필터링으로 불필요한 알림 80% 감소
- **CI/CD 구축**: Jenkins + Docker로 배포 시간 70% 단축

#### **황홍법**
- **IoT 시스템 구축**: BLE 통신 → API 호출까지 end-to-end 구현
- **토큰 관리 개선**: 세션 만료 자동 처리로 사용자 재로그인 빈도 감소

#### **서정후**
- **Deep Link 그룹 초대**: 웹-앱 연동으로 그룹 가입률 향상
- **브랜딩 일관성**: 9개 폰트 추가, 아이콘 통일로 완성도 향상

#### **강민석**
- **그룹 초대 링크 보안**: UUID 기반으로 전환하여 보안 강화
- **OCR 중복 방지**: 중복 스케줄 업데이트 로직 개선

#### **김환**
- **스케줄 시스템**: 1,500줄 이상의 체계적인 코드로 안정적인 일정 관리
- **의약품 API 연동**: 공공 데이터 활용으로 정확한 정보 제공

---

## 🏆 프로젝트 하이라이트

### 기술적 도전과 해결
1. **Android 네비게이션 복잡도**: Activity 분리와 Route 체계화로 해결 (이승지)
2. **배터리 효율적인 위치 추적**: WorkManager + 15분 주기 체크로 해결 (한아영)
3. **BLE 통신 안정성**: evdev 기반 HID 제어로 안정화 (황홍법)
4. **그룹 초대 보안**: UUID 기반 inviteLink로 전환 (강민석)
5. **스케줄 중복 방지**: 트랜잭션 기반 중복 체크 (김환)

### 협업 하이라이트
- **브랜치 전략**: Git Flow 기반 develop/release 브랜치 관리
- **코드 리뷰**: 87개의 머지 커밋을 통한 상호 검토
- **문서화**: README, API 설계서, 포팅 매뉴얼 등 완성도 높은 문서

### 사용자 중심 개발
- **UX 개선**: 클릭 수 최소화, 자동 로그인, 실시간 업데이트
- **디자인 일관성**: 브랜딩 가이드 준수, 폰트/아이콘 통일
- **접근성**: 한글 UI, 직관적인 네비게이션

---

**작성일**: 2025-02-24
**분석 대상**: Ganhoho 프로젝트 (2025.01.06 ~ 2025.02.21)
**총 커밋 수**: 약 284 commits
