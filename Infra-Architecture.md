아키텍처 계층별 상세 명세

## 1. Host Layer (Infrastructure)
- 환경: Ubuntu 기반의 독립된 베어메탈/로컬 서버 환경.

- 역할: 컨테이너 런타임 및 K3s 클러스터가 구동되는 물리적/논리적 기반 제공.

## 2. Platform Layer (Orchestration)
- 환경: 경량화된 Kubernetes 엔진인 K3s 활용.

- 격리 전략: web과 db 네임스페이스(Namespace)를 물리적으로 분리하여 관리 효율성 및 보안성 극대화.

## 3. Security Layer (Multi-layered Defense)
- External Security: Ingress 및 Service 설정을 통한 외부 사용자 트래픽 제어.

- Internal Security (Micro-segmentation):

- Network Policy를 적용하여 동적 방화벽 구축.

- Web Pod에서 DB Pod로의 통신은 **MySQL 표준 포트(3306)**만 화이트리스트로 허용하고 나머지 모든 트래픽은 원천 차단(Deny-all).

## 4. AI Intelligence & DevSecOps Layer (Automation)
- 보안 스캐닝: Trivy를 통해 이미지 빌드 시점의 취약점(CVE) 및 OS 결함 탐지.

- 지능형 분석: Python 분석기가 Trivy의 JSON 데이터를 정제하여 Gemini AI에 전달.

- 자동 리포팅: Gemini AI가 생성한 '보안 조치 가이드(원인, 문제점, 해결 코드)'를 GitHub Issues에 자동으로 게시하여 취약점 이력 관리 및 조치 자동화 구현.

```mermaid
graph TD
    subgraph "Developer Zone"
        Dev[Developer] -- "Git Push (Dockerfile)" --> GH[GitHub Repository]
    end

    subgraph "Security Pipeline (Automation)"
        GH -- "Trigger" --> Build[Docker Build]
        Build --> Trivy[Trivy Scanner]
        Trivy -- "Scan Result (JSON)" --> Python[Python Analyzer]
        Python -- "Request Analysis" --> Gemini((Gemini AI API))
        Gemini -- "Fix Guide" --> Python
        Python -- "Auto-Post Issue" --> GHI[GitHub Issues]
    end

    subgraph "K3s Cluster (Runtime)"
        Trivy -- "If Safe: Deploy" --> K3s[K3s Cluster]
        K3s --> WebNS[Web Namespace]
        K3s --> DBNS[DB Namespace]
        WebNS -- "Allow 3306" --> NP[Network Policy]
        NP --> DBNS
    end

    style Python fill:#f96,stroke:#333,stroke-width:2px
    style Gemini fill:#6cf,stroke:#333,stroke-width:2px
    style Trivy fill:#bbf,stroke:#333,stroke-width:2px
```

## 📂 Project Directory Structure

```text
my-devsecops-project/
├── .github/                # GitHub Actions 자동화 워크플로우
│   └── workflows/
│       └── main.yml        # CI/CD 파이프라인 설정 (Build, Scan, Deploy)
├── automation/             # 보안 분석 및 AI 연동 로직
│   ├── analyze.py          # Gemini AI 기반 보안 리포트 생성 스크립트
│   └── requirements.txt    # Python 의존성 관리
├── web/                    # 프론트엔드/백엔드 웹 서비스
│   ├── Dockerfile          # Web 컨테이너 빌드 설정
│   └── src/                # 웹 소스 코드
├── db/                     # 데이터베이스 레이어
│   ├── Dockerfile          # DB 컨테이너 빌드 설정
│   └── init.sql            # 초기 스키마 및 데이터
└── k8s/                    # Kubernetes 오케스트레이션
    ├── deployment.yaml     # Pod 및 ReplicaSet 정의
    ├── service.yaml        # 내부/외부 네트워킹 설정
    └── network-policy.yaml # L4 보안 정책 (Web-DB 3306 포트 제어)
```
