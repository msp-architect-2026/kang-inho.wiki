1. **Host Layer**: Ubuntu 기반의 독립된 로컬 서버 환경.
2. **Platform Layer**: K3s를 이용해 web과 db 네임스페이스를 분리하여 운영.
3. **Security Layer**:
    - **External**: 외부 사용자 트래픽 제어.
    - **Internal**: Network Policy를 통해 Web Pod에서 DB Pod로의 특정 포트(3306) 외 통신 차단.
4. **AI Intelligence Layer**: Trivy 스캔 결과를 Gemini AI가 분석하여 깃허브 이슈나 위키에 '보안 조치 가이드' 자동 리포팅.

```mermaid
graph TD
    subgraph "Ubuntu Host OS"
        subgraph "K3s Cluster"
            subgraph "Web Namespace"
                NGINX[Nginx Web Pod]
            end
            subgraph "DB Namespace"
                DB[MySQL DB Pod]
            end
            NetPol(Network Policy) -- "Allow 3306" --> DB
        end
    end

    Trivy[Trivy Scanner] -- "Scan JSON" --> Gemini((Gemini AI API))
    Gemini -- "Fix Guide" --> NGINX
    NGINX -- "Log Data" --> Gemini
