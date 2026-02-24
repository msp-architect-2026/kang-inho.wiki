아키텍처 계층별 상세 명세

## 1. Host Layer (Infrastructure)
환경: Ubuntu 기반의 독립된 서버 환경.

역할: Docker 엔진을 통한 이미지 빌드 및 K3s 클러스터 구동을 위한 리소스 제공.

## 2. Platform Layer (Orchestration)
환경: 경량화된 Kubernetes 엔진인 K3s.

격리 전략: web과 db를 별도의 네임스페이스로 나누기보다는, 하나의 전용 네임스페이스(예: prod-app) 안에서 레이블(Label)로 관리하는 것을 추천합니다.

## 3. Security Layer (Multi-layered Defense)
External Security: Ingress(대문)를 통해 80/443 트래픽만 허용.

전략: Web Pod에서 DB Pod 방향의 Egress 및 DB Pod의 Ingress 정책을 상호 적용하여 완벽한 동적 방화벽 구현.

## 4. AI Intelligence & DevSecOps Layer (Automation)
보안 스캐닝: Trivy를 활용한 OS 패키지 및 Python 라이브러리(Pip) 통합 스캔.

지능형 분석: Python 분석기가 스캔 결과 중 High/Critical 등급만 필터링하여 Gemini AI에 전달.

자동 리포팅: GitHub Issues 자동 게시 및 배포 승인/차단 결정(Gatekeeper 역할) 수행.

```mermaid
graph TD
    %% 1. Developer Zone (사용자의 행동)
    subgraph Developer_Zone [Developer Zone]
        A[Code Push]
    end

    %% 2. Security Pipeline (모든 자동화 공정)
    subgraph Security_Pipeline [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Pipeline]
        A -->|Trigger| B[Docker Build]
        B --> C[Trivy Scanner]
        C -->|Scan Result JSON| D[Python Analyzer]
        
        D -.->|Request Analysis| E((Gemini AI))
        E -.->|Fix Guide| D
        
        D -->|Auto-Post| F[GitHub Issues]
    end

    %% 3. Runtime Zone (최종 배포 구역)
    subgraph Runtime_Zone [K3s Cluster - Runtime]
        D ==>|If Safe: Deploy| G[K3s Cluster]
        G --> H[Web Pod]
        G --> I[DB Pod]
        H <-->|Network Policy| I
    end

    
    style D fill:#f96,stroke:#333,stroke-width:2px
    style E fill:#33ccff,stroke:#333,stroke-width:2px
    style G fill:#b3e6b3,stroke:#333,stroke-width:3px
```

## 📂 Project Directory Structure

```text
my-devsecops-project/
├── .github/
│   └── workflows/
│       └── main.yml            # CI/CD 파이프라인 (Build -> Scan -> Analyze -> Deploy)
├── automation/
│   ├── analyze.py             # Gemini AI 연동 및 취약점 분석 로직 (Namespace 통합 감시)
│   └── requirements.txt        # Python 의존성 (google-generativeai, kubernetes 등)
├── web/
│   ├── src/                    # FastAPI 소스 코드 (DB 주소를 'db-service.db'로 설정)
│   └── Dockerfile              # Web 컨테이너 빌드 (Python 3.9-slim 사용)
├── db/
│   ├── init.sql                # PostgreSQL 초기 스키마 (User, Table 생성)
│   └── Dockerfile              # DB 컨테이너 빌드 (Postgres-Alpine 사용)
├── k8s/                        # Kubernetes 매니페스트 (정석 분리형)
│   ├── namespaces.yaml         # [중요] web, db 네임스페이스 생성 정의
│   ├── web/                    # Web 관련 자원
│   │   ├── deployment.yaml     # namespace: web 명시
│   │   └── service.yaml        # 외부 노출용 Service
│   ├── db/                     # DB 관련 자원
│   │   ├── deployment.yaml     # namespace: db 명시
│   │   ├── service.yaml        # 내부 전용 Service (Port: 5432)
│   │   └── pvc.yaml            # 데이터 영속성을 위한 볼륨 설정
│   └── security/               # 보안 정책 전용
│       ├── network-policy.yaml # [핵심] Namespace 간 L4 포트 제어 (5432 허용)
│       └── secrets.yaml        # DB 인증 정보 (Secret) - 실제로는 Actions에서 주입
└── .gitignore                  # 민감 정보 및 불필요 파일 제외
```
