# 작업 내용

## 개발 환경 설정
- **Docker Compose**를 활용하여 데이터베이스(MySQL)와 FastAPI 서버를 컨테이너화하여 손쉬운 개발 및 배포 환경 구축
  - `docker-compose.yml` 파일을 통해 서비스 정의
  - `initdb.d` 폴더 내 SQL 스크립트를 사용하여 초기 데이터베이스 설정 및 테이블 생성

## 데이터베이스 설계
- **ERD(엔터티 관계도)** 작성 및 테이블 구조 설계
  - `project_management_erd.png` 파일에 ERD 다이어그램 포함
  - 테이블 생성 쿼리는 `테이블 생성 쿼리` 문서에서 확인 가능

## 권한 및 역할 관리
- **권한(Permission)**: 엔드포인트별 접근 권한 설정
  - `permission_type`에 따라 접근 제어
    - `public`: 인증 없이 접근 가능
    - `authenticated`: 로그인한 사용자만 접근 가능
    - `restricted`: 특정 대상만 접근 가능
- **역할(Role)**: 권한의 그룹화
  - `role_type`에 따라 역할 부여
    - `admin`: 관리자
    - `project_owner`: 프로젝트 소유자
    - `editor`: 편집자
    - `viewer`: 조회자

## 미들웨어를 통한 권한 검증
- **미들웨어**를 활용하여 엔드포인트 접근 시 권한 검증 로직 구현
  - `JWTAuthMiddleware`와 `PermissionMiddleware`를 사용하여 토큰 검증 및 권한 체크
