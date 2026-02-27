# API 설계

## 1. 개요
- Base URL: http://<node-ip>:<port>/

- 인증 방식: JWT 토큰 또는 세션 기반 권한 관리 (관리자 전용 API 보호).

## 2. User Service API (게시판 서비스)

- 일반 사용자가 접근하는 커뮤니티 기능 중심의 API 그룹.

기능 | 메서드 | 경로 | 설명
-- | -- | -- | --
글 목록 조회 | GET | /api/board/posts | 전체 게시글 리스트 반환
글 상세 조회 | GET | /api/board/posts/{id} | 특정 ID의 게시글 내용 및 댓글 조회
글 작성 | POST | /api/board/posts | 신규 게시글 등록 (사용자 인증 필요)
글 수정/삭제 | PUT/DELETE | /api/board/posts/{id} | 본인 작성 글에 대한 권한 제어 및 처리

## 3. Security Admin API (보안 관제 서비스)

- 관리자 전용 대시보드에서 사용하는 보안 데이터 전용 API 그룹.

기능 | 메서드 | 경로 | 설명
-- | -- | -- | --
보안 현황 요약 | GET | /api/security/summary | 전체 취약점 개수 및 실시간 보안 점수 반환
취약점 리스트 | GET | /api/security/vulns | Trivy 스캔 기반의 발견된 CVE 상세 목록 조회
AI 조치 가이드 | GET | /api/security/ai-guide/{cve_id} | Gemini AI가 생성한 맞춤형 패치 코드 조회
시스템 로그 | GET | /api/security/logs | 인프라 접근 로그 및 Network Policy 차단 이력 조회

## 4. Infrastructure & Automation API (인터널 전용)

- 파이프라인이나 시스템 관리 용도로 사용되는 API.

기능 | 메서드 | 경로 | 설명
-- | -- | -- | --
헬스 체크 | GET | /health | K3s Liveness/Readiness Probe 응답용
스캔 데이터 수신 | POST | /api/internal/scan-report | 파이프라인의 Trivy JSON 결과 DB 업데이트

```mermaid
sequenceDiagram
    autonumber
    actor User as 사용자 (Client)
    participant App as FastAPI (Backend)
    participant Secret as K8s Secret (Security)
    participant DB as PostgreSQL (Database)

    Note over User, DB: 게시글 생성 (Create Post) 흐름
    
    User->>App: POST /posts (JWT + Payload)
    activate App
    App->>Secret: DB 접속 정보 요청
    Secret-->>App: Credentials (Username/Password)
    
    App->>DB: INSERT INTO posts (Validation)
    activate DB
    DB-->>App: 201 Created (Success)
    deactivate DB
    
    App-->>User: Response JSON (Status: Success)
    deactivate App 
```
 - 데이터 무결성 강조: 사용자의 요청 데이터는 FastAPI의 Pydantic 모델을 통해 1차 검증되며, DB의 제약 조건(Constraints)을 통해 2차로 보호.

 - 보안 통신: 모든 API 요청은 K8s 내부망(ClusterIP)을 통해 전달되므로 외부 노출 위험 최소화.

 - 에러 핸들링: DB 연결 실패나 권한 오류 발생 시, 사용자에게 민감한 시스템 정보를 노출하지 않도록 커스텀 에러 핸들러 적용.
