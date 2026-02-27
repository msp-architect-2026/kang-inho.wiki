# DB 설계

## 1. 개요
- 데이터베이스: PostgreSQL

- 설계 원칙: 서비스 데이터(게시판)와 보안 데이터(스캔 로그)의 논리적 분리 및 외래키(FK)를 통한 데이터 무결성 확보.

## 2. 테이블 정의 및 상세 명세
### (1) users (사용자 및 권한 관리)
- 시스템 접근 권한을 정의하며, 관리자 전용 대시보드 접근 제어의 핵심 테이블임.

  - user_id (PK): 사용자 고유 식별자.

  - username: 로그인 아이디.

  - password_hash: 암호화된 비밀번호.

  - role: 사용자 권한 (user, admin).

  - created_at: 계정 생성 일시.

### (2) posts (게시판 서비스)
- 일반 사용자가 이용하는 자유게시판의 실체 데이터를 저장함.

  - post_id (PK): 게시글 고유 식별자.

  - user_id (FK): 작성자 식별자 (users 테이블 참조).

  - title: 게시글 제목.

  - content: 게시글 본문 내용.

  - created_at: 작성 일시.

### (3) security_scans (보안 스캔 이력)
- Trivy를 통해 수행된 컨테이너 이미지 스캔의 메타데이터를 관리함.

  - scan_id (PK): 스캔 회차별 고유 식별자.

  - target_image: 스캔 대상 컨테이너 이미지 명칭 및 태그.

  - status: 스캔 상태 (success, failed).

  - scanned_at: 스캔 수행 시간.

### (4) vulnerability_logs (취약점 및 AI 분석 리포트)
- 스캔 결과 발견된 CVE 정보와 Gemini AI가 생성한 조치 가이드를 저장함.

  - vuln_id (PK): 취약점 로그 고유 식별자.

  - scan_id (FK): 해당 취약점이 발견된 스캔 회차 (security_scans 참조).

  - cve_id: 취약점 고유 번호 (예: CVE-2024-xxxx).

  - severity: 위험도 (Critical, High, Medium, Low).

  - description: 취약점 상세 설명.

  - ai_fix_guide: Gemini AI가 생성한 맞춤형 패치 코드 및 조치 가이드.

## 3. 테이블 간 관계 (Relationship)
- users - posts: 1:N 관계 (한 사용자는 여러 게시글 작성 가능).

- security_scans - vulnerability_logs: 1:N 관계 (한 번의 스캔에서 여러 취약점 발견 가능).

```mermaid
erDiagram
    USERS ||--o{ POSTS : writes
    USERS ||--o{ SECURITY_SCANS : executes
    SECURITY_SCANS ||--o{ VULNERABILITY_LOGS : contains

    USERS {
        int id PK
        string username
        string password_hash
        string role
    }

    POSTS {
        int id PK
        int user_id FK
        string title
        text content
        datetime created_at
    }

    SECURITY_SCANS {
        int id PK
        int user_id FK
        string target_type
        string status
        datetime scanned_at
    }

    VULNERABILITY_LOGS {
        int id PK
        int scan_id FK
        string severity
        string cve_id
        text ai_analysis_report
    }
```
 - 정규화 증명: 사용자(Users) 한 명이 여러 개의 게시글(Posts)과 보안 스캔(Scans)을 가질 수 있는 1:N 관계를 포현.

 - 보안 데이터 통합: 스캔 결과가 AI 분석 리포트와 어떻게 연결되는지(Vulnerability Logs) 보여줌으로써, 프로젝트의 지능형 보안 측면을 보여줌.

 - 엔지니어링 전문성: PK(Primary Key), FK(Foreign Key) 표시를 통해 데이터베이스 설계 역량을 시각적으로 입증.