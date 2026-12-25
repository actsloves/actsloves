# 박신명 · Data Platform & Infrastructure Engineer

데이터가 흐르는 길과, 그 길이 도는 인프라를 함께 만들고 운영합니다.
최근 3년 반은 VPE · 테크니컬 리드로 블록체인 익스플로러의 데이터 ETL과, 그것이 도는 자체 IDC · Kubernetes 인프라를 설계부터 장애 대응까지 맡았습니다.

✉️ actsloves@gmail.com

---

## 한 일 (경력 하이라이트)

**블록체인 익스플로러 데이터 ETL** · 더쓰리룰스 · 2023–2026
- Go로 블록 · 트랜잭션 · 토큰 · NFT 수집 ETL 설계 · 개발, 작업 50여 개를 K8s에 나눠 운영
- 구조 두 차례 개편: Kafka + Spark → Go ETL(PostgreSQL) → ClickHouse(hot) / MinIO(cold) 데이터레이크
- 동기 기록 병목(초당 995 → 18블록)을 비동기 플러셔 · 백프레셔로 해소
- 거래소 17곳 실시간 시세 수집기 운영, 집계 테이블 12개(24.5억 행) 무중단 교체

**자체 IDC 하이브리드 인프라** · 2024–2026
- 물리 서버 8대 → Proxmox 12노드 · VM 63대, kubeadm 클러스터 3개 단독 구축
- Terraform(스택 15개) · Ansible로 설치 코드화, 배포 빌드 235초 → 81초
- Zabbix · Grafana로 서버 · 앱 · DB 통합 감시, n8n + LLM으로 장애 로그 요약 → Slack 알림

**NFT 마켓플레이스 · 오라클 · 익스플로러** · 2022–2023
- Terraform으로 AWS EKS 구성, Helm · Argo CD GitOps 배포 체계 구축
- NestJS 백엔드 7개 앱 설계 · 개발, Kafka → Spark → MySQL · Elasticsearch 파이프라인 운영

그 전에는 회원 33만 오픈마켓 재구축(대표 · 개발팀장), 알림톡 발송 API 등 웹 서비스를 만들었습니다.

---

## 직접 만든 것

### 🔎 Gilpost · [gilpost.com](https://gilpost.com)
한국 블로그 글을 끝까지 읽고, 광고 글을 걸러 내고, 무엇을 말했는지 세어서 외국인이 읽을 수 있게 내놓습니다. 하루 네 번 자동으로 발행됩니다.
- **AI는 읽고 판단하고, 프로그램은 센다** — 판정은 LLM 에이전트, 집계는 SQL
- `Python` `PHP` `SQL` `LLM agents` `Docker`

### 🎙️ 렘 — 직접 만든 음성 AI 비서
누르고 말하면 듣고, 메시지 · 알림 기록과 메일 · 일정을 찾아 목소리로 답합니다.
- Claude 도구 호출로 일을 맡기고, 대화 원문 대신 스스로 고른 기억만 남기는 구조
- 3D 캐릭터(VRM)가 감정 · 시선 · 동작으로 반응
- `Python` `Claude API` `STT/TTS` `three.js`

### 🧾 [SemuLog](https://github.com/actsloves/semulog) — 세무 거래처 업무공유
세무 사무소와 거래처가 기장 자료 · 신고 기한 · 요청을 주고받는 업무 도구.
- `Next.js` `TypeScript` `PostgreSQL`

### 🧮 [세금계산서 관리 프로그램](https://github.com/actsloves/tax-invoice-manager) — 입금내역 → 전자세금계산서 일괄발급
통장 입금내역을 거래처와 자동 매칭하고, 홈택스 일괄발급 엑셀로 내보내는 도구. 실제로 매월 400~500건 발행에 쓰고 있고, 누구나 가져다 쓸 수 있게 오픈소스(MIT)로 공개했습니다.
- `Python` `Streamlit` `SQLite`

### 🌱 [내 식물정원](https://github.com/actsloves/plant-care) — 사진 한 장으로 식물 관리
사진을 찍으면 내 정원에 들어가고, 관리 팁 · 물주기 · 사진 일기를 챙겨 주는 앱.
- `React Native(Expo)` `Python` `PostgreSQL`

### 🌌 [푸른 별](https://github.com/actsloves/starlit-blue) — 반려동물 온라인 추모 공간
떠난 반려동물을 위한 조용한 추모 페이지. 온보딩 '안치 의식', 사진 갤러리, 방명록, 구글 로그인.
- `Next.js 16` `Prisma` `PostgreSQL` `Auth.js` `Vercel`

---

## 기술

- **데이터** Go · Kafka · Spark · ClickHouse · MinIO · PostgreSQL · NATS
- **인프라** Kubernetes(kubeadm, EKS, GKE) · Proxmox · Terraform · Ansible · Helm · Argo CD · Tailscale
- **관측** Zabbix · Grafana · n8n
- **개발** TypeScript · Python · PHP · Rust · NestJS · Next.js
- **AI** Claude API · LLM 에이전트 · 운영 자동화

🌏 인도 6년 반 · 미국 2년 반 거주, 영어로 협업합니다.
