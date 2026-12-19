<p align="center"><img src="./assets/banner.png" alt="PIC:ON 사진가–고객 매칭 플랫폼" width="100%"></p>

<h1 align="center">PIC:ON · 취향이 의뢰가 되는 순간</h1>
<p align="center">AI 의뢰서로 시작하는 사진 촬영·보정 전문가 매칭 플랫폼</p>

<p align="center">
  <a href="https://picon.cloud">서비스 바로가기</a> ·
  <a href="https://github.com/picon-sw/picon-backend">Backend</a> ·
  <a href="https://github.com/picon-sw/picon-frontend">Frontend</a>
</p>

---

## 프로젝트 소개

**사진 한 번 맡기는데, 왜 이렇게 번거로울까?**

사진 전문가를 찾는 과정에서 사용자는 수많은 포트폴리오를 비교하고, 원하는 사진의 분위기를 글로 설명하고, 전문가마다 같은 요청을 반복해야 합니다. 전문가 역시 자신의 작업물을 알리고 고객의 추상적인 요구를 파악하는 데 어려움을 겪습니다.

PIC:ON은 사진에 특화된 포트폴리오 탐색, 참고 이미지 기반 AI 의뢰서 작성, 조건에 맞는 전문가 추천을 하나의 사용자 흐름으로 연결합니다. 사용자는 자신의 취향에 맞는 작품을 발견하고, 원하는 사진에 대한 요청을 구체화한 뒤, 직접 선택한 전문가들에게 한 번에 의뢰할 수 있습니다.

- **프로젝트:** 2026학년도 2학기 산학프로젝트
- **팀:** 3팀 외유내강 (6명)
- **개발 범위:** 전문가 탐색부터 의뢰 등록 및 내역 확인까지의 사용자 중심 MVP

## 핵심 기능

화면을 선택하면 원본 크기로 볼 수 있습니다. 홈의 콘테스트 홍보 문구는 고정 예시이며 실제 회차는 콘테스트 화면에서 조회합니다. 캡처의 견적·제안 관련 안내는 시연 문구이며 실제 제안 수나 거래 성사를 보장하지 않습니다.

### 01. 작품으로 찾는 전문가 탐색

작가의 이름을 모르더라도 마음에 드는 작품을 먼저 발견하고 전문가를 선택할 수 있습니다.

- 촬영·보정 분야별 포트폴리오 피드
- 키워드, 사진 스타일, 활동 지역, 가격, 경력 기반 전문가 검색 및 정렬
- 전문가 상세 정보, 작업물, 리뷰 확인 및 찜·직접 의뢰

<p align="center">
  <a href="./assets/home.png"><img src="./assets/home.png" alt="홈" width="220"></a>
  <a href="./assets/explore.png"><img src="./assets/explore.png" alt="작품 탐색" width="220"></a>
  <a href="./assets/expert-profile.png"><img src="./assets/expert-profile.png" alt="전문가 상세" width="220"></a>
</p>
<p align="center">홈 · 작품 탐색 · 전문가 상세</p>

### 02. 사진 한 장으로 시작하는 AI 의뢰서

색감이나 분위기를 전문적인 용어로 설명하기 어려운 사용자도 참고 사진으로 의뢰를 시작할 수 있습니다.

- Claude API를 활용해 참고 이미지를 분석하고 의뢰서 초안 생성
- 촬영 요청은 사진 스타일, 분위기, 요청 사항을 제안하고 보정 요청은 요청 문구를 지원
- AI가 제안한 결과는 사용자가 확인하고 직접 수정한 후 등록

참고 사진은 최종 의뢰 등록의 필수 조건이 아닙니다. AI 초안 생성 기능을 이용할 때는 참고 이미지가 필요합니다.

<p align="center">
  <a href="./assets/ai-request.png"><img src="./assets/ai-request.png" alt="참고 사진 첨부" width="220"></a>
  <a href="./assets/request-draft.png"><img src="./assets/request-draft.png" alt="AI 분석 후 자동 작성" width="220"></a>
</p>
<p align="center">참고 사진 첨부 · AI 분석 후 자동 작성</p>

### 03. 원하는 전문가에게 한 번에 의뢰

동일한 요청을 전문가마다 반복 작성하는 대신 하나의 의뢰서를 작성하고, 원하는 전문가를 직접 선택해 전달할 수 있습니다.

- 촬영: 사진 스타일과 활동 지역의 일치도에 따른 전문가 추천
- 보정: 요청한 보정 항목의 일치 개수를 중심으로 전문가 추천
- 평점, 리뷰 수, 최소 가격, 대표 포트폴리오를 비교하여 전문가 선택
- 전문가 1~5명을 선택해 의뢰를 등록하고 의뢰 탭과 마이페이지에서 내역 확인

<p align="center">
  <a href="./assets/recommendation.png"><img src="./assets/recommendation.png" alt="추천 전문가 선택" width="220"></a>
  <a href="./assets/my-requests.png"><img src="./assets/my-requests.png" alt="나의 의뢰 내역" width="220"></a>
</p>
<p align="center">추천 전문가 선택 · 나의 의뢰 내역</p>

### 사용자 흐름

```mermaid
flowchart LR
    A["작품 탐색"] --> B["의뢰서 작성<br/>AI 초안은 선택 사항"]
    B --> C["전문가 추천·선택"]
    B -->|"프로필에서 직접 의뢰"| D["의뢰 등록"]
    C --> D
    D --> E["나의 의뢰 확인"]
```

## 함께 제공하는 기능

| 기능 | 설명 |
| --- | --- |
| 홈 맞춤 추천 | 온보딩에서 선택한 촬영·보정 관심 분야를 기준으로 전문가를 필터링하고 평점순으로 추천 |
| AI 리뷰 요약 | 요약 기능 활성화 시 입력 조건을 충족한 리뷰 3건 이상을 바탕으로 요약을 생성하고, 저장된 요약이 있는 경우 상세 화면에 표시 |
| 월간 콘테스트 | 촬영·보정 부문 출품작 조회, 투표·취소 및 본인의 투표 내역 확인 |
| 찜 및 마이페이지 | 관심 전문가 관리, 본인의 의뢰·리뷰 조회, 사진 취향 수정 |
| 회원 및 온보딩 | 카카오 로그인, 관심 분야와 분위기 등록, 온보딩 프로필 이미지 업로드 |

<p align="center">
  <a href="./assets/review-summary.png"><img src="./assets/review-summary.png" alt="AI 리뷰 요약" width="220"></a>
  <a href="./assets/contest.png"><img src="./assets/contest.png" alt="콘테스트 투표" width="220"></a>
  <a href="./assets/mypage.png"><img src="./assets/mypage.png" alt="사진 취향 및 활동 조회" width="220"></a>
</p>
<p align="center">AI 리뷰 요약 · 콘테스트 투표 · 사진 취향 및 활동 조회</p>

> **MVP 범위:** 현재 제공하는 핵심 흐름은 의뢰 등록 및 내역 확인까지입니다. 전문가용 관리 화면, 실제 견적·예약·결제·정산의 전체 연동, 콘테스트 직접 출품 및 출품작 상세 조회, 마이페이지의 일반 프로필 정보 수정은 포함하지 않습니다.

## 시스템 아키텍처

<p align="center"><img src="./assets/architecture.png" alt="PIC:ON AWS 시스템 아키텍처" width="100%"></p>

[구성도 크게 보기](./assets/architecture.png)

최종발표 당시 구성도에서 ALB와 Nginx는 같은 도메인으로 화면과 API를 제공합니다. Nginx는 정적 파일을 제공하고 /api 요청을 Spring Boot에 전달합니다.

- **보안:** ALB를 통한 HTTPS 접속, Private Subnet 기반 서버·DB 구성, IAM Role 및 Parameter Store를 활용한 비밀값 관리
- **이미지 처리:** S3 Presigned URL을 이용하여 브라우저와 객체 저장소 간 이미지 업로드 및 조회를 분리
- **배포 자동화:** GitHub Actions → AWS OIDC → ECR → Systems Manager(SSM) 기반 배포

아키텍처는 최종발표 시점 기준이며, 그림에는 EC2와 RDS가 각각 한 대씩 표시되어 있습니다. 실제 운영 설정은 변경될 수 있습니다.

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Frontend | React, TypeScript, Vite, TanStack Query, Axios, React Router, CSS Modules |
| Backend | Java 21, Spring Boot, Spring Security, Spring Data JPA, Gradle, Springdoc OpenAPI |
| Database / Cache | MySQL, Redis |
| AI | Anthropic Claude API, 이미지 분석·요약 프롬프트 설계 |
| Authentication | Kakao OAuth, JWT |
| Infrastructure | AWS VPC, ALB, EC2, RDS, S3, ECR, SSM, Docker, Nginx |
| CI/CD & 협업 | GitHub Actions, GitHub Issues / PR, Notion, Figma |
| Testing | JUnit, H2, MySQL 통합 테스트, 프론트엔드 정적 검사 및 배포 환경 QA |

## 주요 기술적 고민과 해결

### AI와 규칙 기반 추천의 역할 분리
생성형 AI는 참고 사진 분석, 의뢰서 초안 및 리뷰 요약에 활용했습니다. 홈 추천은 관심 분야와 평점, 의뢰 추천은 촬영·보정별 조건을 사용합니다. 선호 분위기는 추천 점수에 반영하지 않습니다. 탐색의 스타일 필터는 전문가가 등록한 분류를 사용해 같은 전문가의 다른 스타일 작품도 표시될 수 있습니다.

### 투표 데이터의 정합성과 동시성
동시 투표와 중복 요청을 고려하여 데이터베이스 잠금과 유일 제약을 적용했습니다. KST 기준의 운영 기간 검증과 회차 자동 상태 전환을 통해 투표 가능 상태를 일관되게 판단합니다.

### 인증 및 AI 결과 갱신의 경쟁 조건
동시에 발생하는 토큰 갱신 요청은 프론트엔드의 재발급 요청 공유와 Redis의 원자적 토큰 소비로 처리합니다. 리뷰 요약은 비동기 생성 이후 입력 스냅샷을 다시 확인하여 오래된 결과가 저장되는 위험을 줄였습니다.

### 이미지 처리와 사용자 경험
의뢰 이미지의 S3 존재 확인을 Java 가상 스레드로 병렬화하고, 탐색 화면에서는 페이지 크기 조정과 스켈레톤 UI를 적용했습니다. 정량적인 속도 개선율은 측정하지 않았습니다.

> 구현과 실행 방법은 [Backend README](https://github.com/picon-sw/picon-backend/pull/130)와 [Frontend README](https://github.com/picon-sw/picon-frontend/pull/208)에서 확인할 수 있습니다.

## 테스트 및 품질 검증

최종보고서에 기록된 프로젝트 마무리 단계의 검증 결과입니다.

| 항목 | 결과 |
| --- | --- |
| 백엔드 기본 자동 테스트 | 956회 성공 (H2 827회 + 기타 129회) |
| MySQL 통합 테스트 | 504회 성공 (17개 클래스 실행) |
| 백엔드 전체 자동 테스트 | **1,460회 실행, 실패·오류 0건** |
| 프론트엔드 정적 검사 및 빌드 | TypeScript, ESLint, Prettier, 프로덕션 빌드 통과 |
| 배포 환경 QA | 실제 사용자 흐름과 API 응답을 비교하고 발견 사항 수정 및 재검증 |

자동 테스트 실행 횟수에는 H2와 MySQL에서 동일 시나리오를 반복 검증한 건수가 포함됩니다. 프론트엔드 검증은 전체 자동 사용자 회귀 테스트를 의미하지 않습니다. 위 수치는 최종보고서에 수록된 검증 시점의 결과로, 이후 커밋 전체의 재실행 결과는 아닙니다.

## 향후 개선 방향

아래는 팀에서 검토할 후속 과제입니다.

- **거래 흐름:** 견적 비교, 예약, 결제·정산, 결과물 전달 연동
- **전문가 서비스:** 의뢰 수신·제안, 일정 및 포트폴리오 관리, 콘테스트 출품
- **추천 고도화:** 이미지 스타일 유사도 활용 및 추천 이유 제공
- **인프라:** CloudFront + OAC 기반 이미지 전달 구조, 서버와 데이터베이스 가용성 확대
- **품질:** 프론트엔드 자동 회귀 테스트 도입, 부하 테스트 및 성능 개선 효과 정량화

## Team 외유내강

> 피드백을 수용하는 유연함과 어려움 속에서도 끝까지 해내는 단단함을 바탕으로, 여섯 명이 함께 개발하고 성장한 프로젝트입니다.

| 팀원 | 역할 | 주요 기여 |
| --- | --- | --- |
| 손홍락 | 팀장 · PM · Backend | 일정 및 협업 관리, 백엔드 기능 개발, API 계약 조율, 통합 QA 및 기능명세 정리 |
| 조성하 | Backend · Infrastructure | 백엔드 설계, AWS 인프라 구성 및 배포 자동화 |
| 심현솔 | Frontend · Design | 서비스 UX/UI 디자인, 디자인 시스템 및 프론트엔드 화면 구현 |
| 정태준 | Frontend 파트장 · 공통 설계 | 프론트엔드 구조와 의뢰 흐름 구현, API 연동 표준화, 코드 리뷰 |
| 최유림 | Frontend API 연동 | 프론트엔드 기능 구현, API 연동 및 최종 안정화 |
| 고다은 | AI | 이미지 분석·리뷰 요약 프롬프트 설계 및 AI 품질 검증 |

## Repositories

| Repository | 설명 |
| --- | --- |
| [picon-backend](https://github.com/picon-sw/picon-backend) | REST API, 인증, DB 모델, AI·추천 정책, 테스트 및 배포 |
| [picon-frontend](https://github.com/picon-sw/picon-frontend) | 사용자 화면, API 연동, 상태 관리 및 프론트엔드 빌드 |
