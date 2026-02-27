# 아키텍처 계층별 상세 명세

```mermaid
graph TB
    subgraph "External Access"
        User((User/Admin)) -->|NodePort/ClusterIP| Svc[K8s Service]
    end

    subgraph "K3s Cluster Node (Ubuntu VM)"
        subgraph "Namespace: production"
            Svc --> AppPod[FastAPI App Pod]
            AppPod -->|Internal DNS| DBSvc[DB Service]
            
            subgraph "Security Boundary"
                DBSvc --> DBPod[PostgreSQL Pod]
                Secret[(K8s Secret)] -.->|Inject Env| AppPod
            end
        end

        subgraph "Storage Layer"
            DBPod --> PVC[Persistent Volume Claim]
            PVC --> PV[Persistent Volume]
            PV --> HostDisk[(Local Path Provisioner)]
        end
    end

    subgraph "DevSecOps Pipeline"
        Trivy((Trivy Scanner)) -.->|Image Scan| AppPod
        Trivy -.->|Analyze| Gemini((Gemini AI))
    end
```

## 1. Host Layer (Infrastructure)
- 환경: Ubuntu 기반 로컬 서버 환경.

- 역할: 컨테이너 런타임(Docker) 및 K3s 클러스터 구동을 위한 물리적/논리적 컴퓨팅 자원 제공.

## 2. Platform Layer (Orchestration)
- 환경: 경량화된 Kubernetes 엔진인 K3s 활용.

- 격리 전략: 서비스별 독립성 확보 및 보안 정책 적용을 위해 web 및 db 네임스페이스를 분리 관리.

- 서비스 구성:

  - 통합 서비스 웹: 단일 엔드포인트 내 경로(Path) 분리를 통한 게시판 서비스(/board) 및 관리자 보안 대시보드(/security) 통합 제공.
  
  - 접근 제어: 사용자 역할 기반(RBAC) 권한 관리를 통해 일반 사용자(게시판)와 관리자(보안 대시보드) 영역의 접근 권한 차별화.

- 데이터 관리 전략:

  -  데이터 통합 저장: 단일 DB Pod 내에서 게시판 데이터(Post)와 보안 스캔/AI 분석 결과를 논리적으로 분리하여 관리.

  - 데이터 가용성: K3s PVC를 활용하여 Pod 재시작 및 업데이트 시에도 게시판 기록과 보안 이력의 무결성 보장.

- 통신 체계: 네임스페이스 간 통신을 위해 쿠버네티스 내부 DNS(FQDN) 형식을 사용하여 서비스 탐지 구현.

## 3. Security Layer (Multi-layered Defense)
- External Security: Ingress Controller를 통해 외부 트래픽을 단일 진입점으로 수렴하고, 80/443 포트 외 불필요한 접근 원천 차단.

- Internal Security (Micro-segmentation):

  - L4 트래픽 제어: Network Policy를 적용하여 Web-DB 간의 마이크로 세그멘테이션 구현.

  - 접근 제어: PostgreSQL 표준 포트인 5432/TCP만 화이트리스트로 허용하며, 그 외 모든 인바운드/아웃바운드 트래픽은 Deny-all 정책 적용.

  - 동적 방화벽: Web Pod에서 DB Pod 방향의 Egress 및 DB Pod의 Ingress 정책을 상호 검증하여 강화된 내부 보안망 구축.

## 4. AI Intelligence & DevSecOps Layer (Automation)
- 보안 스캐닝: Trivy를 활용하여 컨테이너 이미지 빌드 시점의 OS 패키지 결함 및 애플리케이션 라이브러리(Pip) 취약점(CVE) 탐지.

- 지능형 분석: Python 기반 분석기가 스캔 결과 데이터(JSON)를 정제하고, Gemini AI API를 호출하여 취약점의 위험도와 영향도 분석.

- 자동화 및 제어:

  - Gatekeeper: 보안 스캔 결과 및 AI 분석 내용에 따라 배포 승인/차단 로직 실행.

  - 자동 리포팅: 식별된 취약점에 대해 Gemini AI가 생성한 '조치 가이드(원인, 해결 코드)'를 GitHub Issues에 자동 게시하여 취약점 이력 관리 자동화.
<p align="center">
<img width="937" height="614" alt="image" src="https://github.com/user-attachments/assets/deee38a2-2814-4811-9169-37db55bc7078" />

<img width="547" height="827" alt="image" src="https://github.com/user-attachments/assets/5905a665-5032-4f7f-92c0-81a8e5e758f7" />
</p>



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
│       ├── network-policy.yaml # Namespace 간 L4 포트 제어 (5432 허용)
│       └── secrets.yaml        # DB 인증 정보 (Secret) - 실제로는 Actions에서 주입
└── .gitignore                  # 민감 정보 및 불필요 파일 제외
```
