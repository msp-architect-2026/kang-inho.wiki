2-Tier 구성 및 보안 차단 방식
<img width="688" height="514" alt="image" src="https://github.com/user-attachments/assets/7ab14c08-4d73-4fe1-81f0-c5566249e170" />
<html>
<body>
<!--StartFragment-->
분류 | 선택 기술 | 선택 근거
-- | -- | --
Orchestration | Kubernetes | 다수의 컨테이너를 중앙에서 통제하고, NetworkPolicy를 통해 세밀한 보안 규칙을 적용하기 위해 선택.
Web Server | Nginx | 가볍고 비동기 이벤트 기반이라 대량 접속 처리에 유리. 특히 리버스 프록시 설정이 간결해 보안 계층 전면에 배치하기 적합함.
Database | MySQL | 가장 표준적인 관계형 DB로, 2-Tier 구조에서 권한 분리 및 연결 제어 테스트를 수행하기에 최적화됨.
Security Tool | Trivy | 이미지 빌드 단계에서 취약점을 즉시 식별 가능하며, 사용법이 간단해 CI/CD 보안 자동화에 적합함.
OS | Ubuntu | 커뮤니티가 넓어 보안 패치 업데이트가 빠르고, K8s 환경에서 가장 안정적으로 구동됨을 확인.

<!--EndFragment-->
</body>
</html>