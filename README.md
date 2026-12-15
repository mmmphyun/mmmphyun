# 한승윤 (@mmmphyun)

컴퓨터공학을 전공하며 백엔드 및 클라우드 인프라 엔지니어를 준비하고 있습니다.  
지연 시간과 보안 제약 속에서 시스템 병목을 계측하고, 자동화와 방어적 설계를 통해 운영 안정성을 확보합니다.

- 웹 포트폴리오: https://mmmphyun.github.io/security-agent-toolkit/portfolio/
- 기술 블로그: https://mmmphyun.github.io/security-agent-toolkit/blog/
- 연락처: gksdmqdbs@gmail.com

---

## 핵심 프로젝트 요약

| 프로젝트 | 역할 / 기여 | 핵심 제약 및 해결 메커니즘 | 실측 성과 | 링크 |
| :--- | :--- | :--- | :--- | :--- |
| **CloudShield** | SKT ALEPH 1기 캡스톤 4인 팀장 (기여도 50%)<br>L4/L7 차단 코어, 오케스트레이터 및 CI 하네스 구현 | 176ms SSH 공격 세션 비동기 수집 지연 한계 인정<br>DynamoDB 3-버킷 슬라이딩 로그 및 L4/L7 계층 분리 | 실제 AWS L4 격리 5.48초 / L7 WAF 전파 18.20초(첫 공격 21.29초)<br>15스레드 P50 121.03ms, 8/8 시나리오 판별, 1,907 테스트 및 137 PR 무충돌 | [저장소](https://github.com/mmmphyun/aleph-project) · [블로그](https://mmmphyun.github.io/security-agent-toolkit/blog/?category=%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%2Fcloudshield+%EC%84%9C%EB%B2%84%EB%A6%AC%EC%8A%A4+%EB%B3%B4%EC%95%88+%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98) |
| **RPG Sync System** | 1인 단독 설계<br>백엔드 API 및 인프라 운영 | 미국-한국 간 200ms 물리 지연과 1GB RAM 호스트<br>커널 TCP Keepalive, 소켓 자가 치유, Redis 분산 락 | 로컬 도커 재현: 응답 405.66ms → 243.41ms (캐시 16.18ms), 6/6건 479ms 이내 복구<br>20건 동시 승인 시 1건 승인 및 19건 중복 차단 (재기동 20건 23.58ms 복구) | [저장소](https://github.com/mmmphyun/rpg_sync_project) · [블로그](https://github.com/mmmphyun.github.io/security-agent-toolkit/blog/?category=%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%2F%EC%8B%A4%EC%8B%9C%EA%B0%84+rpg+%EB%8F%99%EA%B8%B0%ED%99%94+%EC%97%94%EC%A7%84) |
| **PrfVault** | ALEPH 1기 승인 과제 · 1인 연구<br>암호화 코어 및 네이티브 호스트 개발 | 윈도우 11 WebAuthn PRF 플랫폼 차단 한계 실증<br>Windows CNG API(`ncrypt.dll`) FFI 및 Rust Wasm `zeroize` 소거 | 테스트 17/17건 통과 및 Wasm 선형 메모리 평문 잔류 0 Byte<br>국내 50대 웹 스캔(금융권 가상 키패드 6.7% 차단, 16자 제한 사이트 엔트로피 20.0% 손실 · 전체 평균 0.8%) | [저장소](https://github.com/mmmphyun/PrfVault) · [블로그](https://mmmphyun.github.io/security-agent-toolkit/blog/?category=%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%2Fprfvault+%EC%A0%9C%EB%A1%9C+%EC%84%9C%EB%B2%84+%ED%8C%A8%EC%8A%A4%EC%9B%8C%EB%93%9C%EB%A6%AC%EC%8A%A4+%EA%B8%88%EA%B3%A0) |
| **ru-beacon** | 1인 단독 설계<br>API, 워커, 클러스터 구축 및 k6 실측 | OCI 무료 2노드 K3s 환경에서 스파이크 시 DB 풀 고갈 방어<br>Redis Lua 1차 선차단 및 Redis Streams 비동기 워커 격리 | OCI 공용망 1,000 RPS 버스트 38,716건 중 38,702건(99.96%) 선차단<br>정원 10건 정합성 및 DB 연결 7개 유지 | [저장소](https://github.com/mmmphyun/ru-beacon) · [블로그](https://mmmphyun.github.io/security-agent-toolkit/blog/?category=%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%2F%EB%A7%88%EC%9D%B8%ED%81%AC%EB%9E%98%ED%94%84%ED%8A%B8+%EB%B6%84%EC%82%B0+%EC%97%B0%EB%8F%99+%ED%94%8C%EB%9E%AB%ED%8F%BC) |

---

## 기술 스택

- **Core**: Python (FastAPI, asyncio, Boto3, Pydantic v2, pytest), Linux, Git, GitHub Actions
- **Infra & DB**: AWS (EC2, WAFv2, DynamoDB, Lambda), Terraform, Docker, K3s/KEDA, PostgreSQL, Redis, Java/Spring Boot
- **Research**: WebAuthn Level 3 PRF, TPM 2.0 / Windows CNG, Rust (Wasm, zeroize)

---

## 교육 및 수상

- **SKT K-뉴딜 아카데미 ALEPH 1기 수료 (2026.08 - 2026.11)**: 최고 등급 수료, Class Top(최우수 수료), AI보안 전문가 SUPEX, AI Agent 개발 전문가(ZTNA·XDR), 전 과제 13건 통과

---

## 협업 및 엔지니어링 거버넌스

- **캡스톤 팀 협업 하네스 (aleph-project)**: 4인 팀 병렬 개발 시 Pydantic v2 불변 계약과 CI 작업 영역 검사기를 구축하여 **137건 PR 머지 무충돌 유지**, 모의 데이터 단절 결함 식별 후 Pytest 1,907개 자동화 검증 구축
- **기술 문서 검수 파이프라인 (security-agent-toolkit)**: 실습 자산과 Frontmatter 스키마 검증, 결정론적 린터 및 엔지니어 최종 검수를 결합하여 **47편 기술 포스트 배포**
