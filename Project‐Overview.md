# 프로젝트 소개

## 프로젝트 개요
**프로젝트 관리 API**는 FastAPI와 MySQL을 기반으로 개발된 시스템으로, 프로젝트와 작업을 효율적으로 관리할 수 있도록 설계되었습니다.

## 주요 기능
- **프로젝트 관리**: 프로젝트 생성, 수정, 삭제 및 조회 기능 제공
- **작업 관리**: 프로젝트 내 작업(Task)의 생성, 상태 변경, 담당자 지정 기능 지원
- **권한 및 역할 관리**: 권한(Permission)과 역할(Role)을 기반으로 한 접근 제어
  - **권한 타입**: public, authenticated, restricted
  - **역할 타입**: admin, project_owner, editor, viewer
- **Swagger/Redoc**: 엔드포인트 확인 및 테스트 가능

## 기술 스택
- **백엔드**: FastAPI
- **데이터베이스**: MySQL
- **인증 및 권한 관리**: JWT, OAuth2
- **컨테이너화**: Docker, Docker Compose

