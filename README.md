# 📅 GraphUp

<div align="center">

### All-in-One Business Calendar

> 팀 협업에서 분산된 일정·할일·파일·위치 정보를 **하나의 캘린더**로 통합하고,
> **통계 데이터 시각화**로 개인와 팀의 생산성을 극대화하는 비즈니스 캘린더 플랫폼입니다.

<br>

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=for-the-badge&logo=axios&logoColor=white)

</div>

---
 
## 📌 프로젝트 소개
 
GraphUp은 기존 캘린더(구글·네이버)의 한계를 극복한 **팀 협업 특화 올인원 캘린더**입니다.
 
| 구분 | 기존 캘린더 서비스 | GraphUp |
|---|---|---|
| 일정 관리 | 일정 기록 중심 | 일정 + 할일 통합 관리 |
| 협업 | 단순 공유 (보기 수준) | 팀 단위 협업 관리 (권한 분기) |
| 정보 관리 | 일정·파일·위치 분산 | 모든 정보 하나로 통합 |
| 통계 / 분석 | ❌ | 달성률·활동 데이터 시각화 |
 
| 항목 | 내용 |
|---|---|
| 서비스 유형 | 팀 협업 비즈니스 캘린더 |
| 대상 사용자 | 팀 단위 협업이 필요한 직장인, 스터디 그룹, 동아리 |
| 핵심 가치 | 일정·할일·협업 데이터 통합으로 효율적인 팀워크와 생산성 극대화 |
 
---
 
## 📅 개발 기간
 
```
2026.03.26 (목) ~ 2026.04.09 (목) — 총 10일
```

---
 
## 🛠️ 기술 스택
 
### Backend
| 기술 | 버전 | 용도 |
|---|---|---|
| Node.js | 18+ | 서버 런타임 |
| Express | 4.x | 웹 프레임워크 |
| MySQL | 8.0 | 관계형 데이터베이스 |
| JWT | - | Stateless 인증 (Access + Refresh Token) |
| Bcrypt | - | 비밀번호 암호화 |
| Multer | - | 파일 업로드 처리 |
 
### Frontend
| 기술 | 버전 | 용도 |
|---|---|---|
| React | 18.x | UI 컴포넌트 프레임워크 |
| Vite | 5.x | 개발 서버 및 번들러 |
| Axios | - | HTTP 통신, interceptor 토큰 처리 |
 
### 협업 툴
| 도구 | 용도 |
|---|---|
| GitHub | 코드 버전 관리, 브랜치 전략 |
| Notion | API 명세서, ERD, 일정 관리 |
 
---

## ✨ 주요 기능
 
<details>
<summary><b>🔐 1. 인증 (JWT)</b></summary>
<br>
- 회원가입 / 로그인 / 로그아웃
- Access Token (Authorization Header) + Refresh Token (DB 저장) 이중 구조
- 토큰 만료 시 자동 갱신, 인증 만료 시 로그인 페이지 리다이렉트
- Axios Interceptor로 모든 요청에 토큰 자동 포함
- 비밀번호 변경 / 재설정 (이메일 인증 토큰)
</details>
<details>
<summary><b>📅 2. 일정 관리</b></summary>
<br>
- 개인·팀 공유 일정 통합 관리 (일간/주간/월간)
- 일정 생성 시 장소 정보(이름·주소·위도·경도) 자동 연동
- Soft Delete 방식 삭제 (데이터 보존)
- 구글 공휴일 API 통합 로드
</details>
<details>
<summary><b>✅ 3. 할일 (Todo) 관리</b></summary>
<br>
- 개인·팀 할일 CRUD (카테고리·마감일·배정자 처리)
- 반복 할일 생성 (일간/주간/월간, 종료일까지 일괄 생성)
- 미완료 할일 다음 날 자동 이월 (Carry-over)
- 월간 달력 조회 (날짜별 그룹화)
- 팀원별 할일 현황 요약
</details>
<details>
<summary><b>👥 4. 팀 그룹 관리</b></summary>
<br>
- 팀 생성 / 조회 / 수정 / 삭제
- 이름·이메일로 유저 검색 후 초대 발송
- 초대 수락 / 거절 처리
- OWNER / EDITOR / VIEWER 3단계 권한 관리
</details>
<details>
<summary><b>📊 5. 통계 대시보드</b></summary>
<br>
- 할일 완료율 및 카테고리별 분석
- 개인·팀·전체 필터 기반 데이터 조회
- 기간 지정 조회 (startDate ~ endDate)
- 차트 시각화 (달성률, 진행 현황)
</details>

---

## 🙋 내 역할 — 팀장 · 할일 · UI · 통계 (`배재욱`)
 
> **담당 범위:** 팀 기획·총괄, 할일(Todo) BE+FE 풀스택, 생성 모달 & 전체 UI 설계, 통계 대시보드, 최종 발표
 
### 구현 기능 상세
 
| 기능 | 구현 내용 |
|---|---|
| 할일(Todo) CRUD API | 개인·팀 할일 생성·조회·수정·삭제 REST API (Node.js/Express), 카테고리·마감일·배정자 처리 |
| 자동 이월 (Carry-over) | 어제 미완료 할일 오늘로 자동 이월 `POST /api/todos/carry-over/run` |
| 생성 모달 UI | 할일 생성 모달 컴포넌트 설계, 카테고리·날짜·반복 설정 UI 구현 |
| 전체 UI 전반 | 서비스 전체 레이아웃·스타일 가이드, 공통 컴포넌트 설계, 디자인 일관성 관리 |
| 통계 대시보드 | 완료율·카테고리별 분석 API `GET /api/stats`, 개인/팀 필터, 차트 시각화 화면 연동 |
| 팀장 · 발표 | 7인 팀 기획·일정·코드 통합 총괄, API 명세서·ERD·시스템 아키텍처 기반 최종 발표 진행 |

---

## 🐛 트러블슈팅
 
### FE-BE 변수명 불일치로 DB NULL 저장
 
| 구분 | 내용 |
|---|---|
| **문제** | 프론트에서 전달한 값이 DB에 `NULL` 또는 기본값으로 저장되는 현상 반복 발생 |
| **원인** | 브랜치 합병 과정에서 프론트(카멜케이스: `dueDate`)와 백엔드(스네이크케이스: `due_date`) 간 변수명 불일치 → 데이터 파싱 실패 |
| **해결** | Network 탭 페이로드 분석으로 불일치 지점 특정 → 변수명 통일 + 양쪽을 지원하는 fallback 처리 추가, 단일/배열 반환 구조 점검 |
| **결과** | 프론트-백엔드 간 데이터 연동 안정화 |
 
> 💡 **배운 점:** 팀 간 네이밍 컨벤션(카멜케이스/스네이크케이스)을 개발 초기에 명확히 합의해야 합니다.  
> Network 탭 페이로드 디버깅으로 데이터 흐름을 단계별 추적하는 습관을 형성했습니다.
 
---
 
## 🚀 시작하기
 
### 사전 요구사항
 
- Node.js 18 이상
- MySQL 8.0 이상
### Backend 실행
 
```bash
# 1. 레포지토리 클론
git clone https://github.com/JA3WOOK/GraphUp.git
cd GraphUp/backend
 
# 2. 패키지 설치
npm install
 
# 3. 환경변수 설정 (.env 파일 생성)
DB_HOST=localhost
DB_PORT=3306
DB_USER=YOUR_USERNAME
DB_PASSWORD=YOUR_PASSWORD
DB_NAME=graphup
 
JWT_ACCESS_SECRET=YOUR_ACCESS_SECRET
JWT_REFRESH_SECRET=YOUR_REFRESH_SECRET
JWT_ACCESS_EXPIRES=1h
JWT_REFRESH_EXPIRES=7d
 
# 4. MySQL 데이터베이스 생성
CREATE DATABASE graphup DEFAULT CHARACTER SET utf8mb4;
 
# 5. 서버 실행
npm run dev
```
 
### Frontend 실행
 
```bash
cd GraphUp/frontend
npm install
npm run dev
```
 
### 접속 URL
 
```
Frontend : http://localhost:5173
Backend  : http://localhost:3000
```
 
---
