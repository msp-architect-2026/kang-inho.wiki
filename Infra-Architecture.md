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
