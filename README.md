# 한승윤 (@mmmphyun)

장애와 병목을 직접 재현해 고치고 테스트로 검증합니다.

[![Portfolio](https://img.shields.io/badge/Portfolio-Web-1f6feb?style=flat-square&logo=google-chrome&logoColor=white)](https://mmmphyun.github.io/security-agent-toolkit/portfolio/)
[![Tech Blog](https://img.shields.io/badge/Tech%20Blog-51%20Posts-2da44e?style=flat-square&logo=readthedocs&logoColor=white)](https://mmmphyun.github.io/security-agent-toolkit/blog/)
[![Email](https://img.shields.io/badge/Email-gksdmqdbs%40gmail.com-d93025?style=flat-square&logo=gmail&logoColor=white)](mailto:gksdmqdbs@gmail.com)

---

## 핵심 프로젝트

| 프로젝트 | 문제와 해결 | 검증 결과 |
| :--- | :--- | :--- |
| **RPG Sync System**<br>1인 개발, 실운영<br>[저장소](https://github.com/mmmphyun/rpg_sync_project) / [블로그](https://mmmphyun.github.io/security-agent-toolkit/blog/?category=%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%2F%EC%8B%A4%EC%8B%9C%EA%B0%84+rpg+%EB%8F%99%EA%B8%B0%ED%99%94+%EC%97%94%EC%A7%84) | 미국-한국 200ms 지연, 1GB RAM<br>TCP Keepalive, 소켓 재연결, Redis 캐시와 락 | 응답 **405.66 -> 243.41ms** (캐시 **16.18ms**)<br>단절 6/6건 최대 479.26ms 복구, 동시 20건 1건 승인 |
| **CloudShield**<br>4인 팀장, 차단 코어<br>[저장소](https://github.com/mmmphyun/aleph-project) / [블로그](https://mmmphyun.github.io/security-agent-toolkit/blog/?category=%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%2Fcloudshield+%EC%84%9C%EB%B2%84%EB%A6%AC%EC%8A%A4+%EB%B3%B4%EC%95%88+%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98) | 176ms SSH 공격 수집 지연 한계<br>DynamoDB 3-버킷 윈도우, L4/L7 분리 | AWS L4 격리 **5.48초**, L7 WAF **18.20초**<br>15스레드 P50 **121.03ms**, 테스트 **1,939/1,939건** |
| **ru-beacon**<br>1인 개발, K3s<br>[저장소](https://github.com/mmmphyun/ru-beacon) / [블로그](https://mmmphyun.github.io/security-agent-toolkit/blog/?category=%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%2F%EB%A7%88%EC%9D%B8%ED%81%AC%EB%9E%98%ED%94%84%ED%8A%B8+%EB%B6%84%EC%82%B0+%EC%97%B0%EB%8F%99+%ED%94%8C%EB%9E%AB%ED%8F%BC) | OCI 무료 2노드 K3s, DB 풀 고갈<br>Redis Lua 1차 차단, Next.js 14 Nonce CSP 콘솔 | k6 1,000 RPS **38,702/38,716건(99.96%)** 차단<br>정원 10건, 콘솔 Vitest **93건**, 백엔드 **247건** |
| **PrfVault**<br>1인 연구, 로컬 볼트<br>[저장소](https://github.com/mmmphyun/PrfVault) / [블로그](https://mmmphyun.github.io/security-agent-toolkit/blog/?category=%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%2Fprfvault+%EC%A0%9C%EB%A1%9C+%EC%84%9C%EB%B2%84+%ED%8C%A8%EC%8A%A4%EC%9B%8C%EB%93%9C%EB%A6%AC%EC%8A%A4+%EA%B8%88%EA%B3%A0) | Windows 11 WebAuthn PRF 차단<br>Windows CNG TPM 키 유도, Wasm zeroize | 테스트 **17/17건** 통과, 50대 웹 49곳 스캔<br>금융 등 30곳 가상 키패드 **6.7%** 차단 확인 |

## 단기 백엔드 프로젝트

동시성, 쿼리 튜닝, 다기관 격리를 단기간에 구현해 검증한 프로젝트입니다.

| 프로젝트 | 문제와 해결 | 검증 결과 |
| :--- | :--- | :--- |
| **commerce-oms-core**<br>1인, 4일 구현<br>[저장소](https://github.com/mmmphyun/commerce-oms-core) / [ADR](https://github.com/mmmphyun/commerce-oms-core/tree/main/docs/adr) | 다채널 주문, 유통기한 선출고 재고<br>멱등 2단계 결제, 복식 정산 원장 설계 | CI 테스트 **84건**, 벤치마크 **6건** 통과<br>동시 100건 비관적 **100/100** vs 낙관적 **53/100** |
| **CareLedger SaaS**<br>1인, 단기 재설계<br>[저장소](https://github.com/mmmphyun/careledger-saas) / [블로그](https://mmmphyun.github.io/security-agent-toolkit/blog/?category=%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%2Fcareledger+%EB%8B%A4%EA%B8%B0%EA%B4%80+%ED%96%89%EC%A0%95%C2%B7%EA%B0%90%EC%82%AC+%EB%B0%B1%EC%97%94%EB%93%9C) | 단일 지역아동센터 도메인 다기관 전환<br>PostgreSQL FORCE RLS, k3d 배포 검증 | 50만 건 감사 **13.903 -> 0.354ms**<br>k3d 교체 중 HTTP **510/510건** 200 OK |

<details>
<summary>프로젝트별 측정 조건과 한계 보기</summary>

- **RPG Sync System**: 2026년 7월까지 약 40명 규모(최대 동시 접속 20명) 서버를 운영했습니다. 응답 단축과 소켓 복구 수치는 로컬 도커에서 RTT 200ms와 강제 종료 6회를 재현해 잰 값입니다.
- **CloudShield**: L4는 AWS 실계정 5회 실패 기준 5.48초에 막혔습니다. L7 WAF는 `UpdateIPSet` 전파 지연 탓에 N4 실행 18.20초(Lambda 시작 기준, 첫 GET 26.32초), 별도 P5-4 실행 21.29초(첫 GET 기준)가 걸려 10초 목표를 채우지 못했습니다.
- **ru-beacon**: 2026-11-26 OCI 공용망 k6 결과(`dropped_iterations: 533`, 타임아웃 4건)이며 시뮬레이션 미등록 테넌트 조건에서 DB 연결 7개를 유지했습니다. KEDA는 이후 `lagCount: "50"`으로 교정했지만(CI Run `#52579519394`, 커밋 `9c8e90e`) 교정 후 OCI 실제 증설은 아직 재실측하지 않았습니다.
- **PrfVault**: Windows 기본 인증기가 PRF 확장을 거부해 실행 파일 수동 설치가 필요했습니다. 보안 철학을 포기하고 중앙 서버로 되돌리기보다 원인과 웹 50곳 스캔 결과(16자 제한 사이트 엔트로피 손실 `20.0%`)를 남기고 연구를 마쳤습니다.
- **commerce-oms-core**: CI 단일 VM 루프백(약 0.1ms RTT, Warm Cache) 기준입니다. 5만 행 CSV 스트리밍의 `tracemalloc` 피크는 `17.71 MiB`였지만 VPC 지연이나 Cold Disk 환경은 따로 재지 못했습니다.
- **CareLedger SaaS**: 200기관, 504,000건 더미 데이터와 로컬 `k3d` 환경에서 측정했습니다. 상용 클라우드 다중 노드 부하가 아니며 급식 정산 쿼리는 `2.763ms -> 1.136ms`로 줄었습니다.

</details>

---

## 기술 스택

- **주력**: Python (FastAPI, asyncio, Boto3, Pydantic v2, pytest), SQL, Linux, Git, GitHub Actions
- **웹 및 프론트엔드**: React / Next.js 14, TypeScript, Tailwind CSS, Vitest
- **인프라 및 DB**: AWS (EC2, WAFv2, DynamoDB, Lambda), Terraform, Docker, K3s/k3d, PostgreSQL, Redis
- **확장 및 보안 연구**: Java 21 / Spring Boot 3.4, Kotlin, WebAuthn Level 3 PRF, TPM 2.0 / Windows CNG, Rust (Wasm, zeroize)

---

## 팀 협업과 자동 검증

- **aleph-project / 4인 캡스톤**: Pydantic v2 계약 모델과 CI 작업 영역 검사를 도입해 머지 `140 PR`(`main` 156커밋) 중 PR `#112` 이후 `76건` 초과 구간에서 R&R 파일 경계 위반 없이 병합했습니다. 담당 분담률은 30%(팀 30:26:23:21)이며 CI Run `#41995011414` 기준 테스트 `1,939/1,939건`을 전건 통과했습니다.
- **security-agent-toolkit (기술 블로그)**: 실습 코드, 문서 양식 검사, 직접 검수를 묶어 지금까지 포스트 **51편**을 올렸습니다.

---

## 교육 및 수상

- **SKT K-뉴딜 아카데미 ALEPH 1기 수료 (2026.08 - 2026.11)**: 최우수 수료 Class Top, AI보안 전문가 SUPEX, AI Agent 개발 전문가(ZTNA/XDR), 과제 13건 전원 통과

---

<details>
<summary>개인 사이드 프로젝트 (2건: pump, 비우어)</summary>

시스템 실험과 개인 도구 제작 목적으로 별도 구현한 공개 저장소입니다.

| 프로젝트 | 주제와 구현 | 검증 및 배포 |
| :--- | :--- | :--- |
| **pump**<br>Blood `v0.0.23`, `v0.4.0`<br>[저장소](https://github.com/mmmphyun/pump) / [보안 경계](https://github.com/mmmphyun/pump/blob/main/SECURITY.md) | 프리알파 언어 Blood용 제로 할당 하이브리드 백엔드 라이브러리<br>컴파일 시점 `service`/`layer` 조합, `pkg/verify` 상태 검증, Redis Lua | CI 전건 통과(`Run #51904152169`), 140 커밋<br>963K 단일 바이너리(단일 워커 Go 대비 크기 6.3x 축소, RSS 4.5x 절감) |
| **비우어 (biueo)**<br>React 19, TypeScript, PWA<br>[저장소](https://github.com/mmmphyun/biueo) / [라이브](https://biueo.web.app) | 로그인과 서버 저장 없는 Local-First 이완 웹앱(책장, 고양이 상자)<br>`Matter.js` 물리, Web Audio 프로시저럴 폴리, IndexedDB와 JSON v1 백업 | Vitest 19개 파일 89개 단위 테스트 통과<br>Keyless OIDC Firebase Hosting, 8종 WCAG AA 테마 |

</details>
