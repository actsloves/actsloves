<div align="center">

# 박신명 · Shinmyung Park

**Hybrid Infrastructure Engineer &nbsp;×&nbsp; Data Engineering**

온프레미스 IDC와 퍼블릭 클라우드를 하나로 잇는 **하이브리드 인프라**를 직접 짓고 운영하며,<br>
그 위에서 대용량 데이터를 모으고 쌓는 **분산 데이터 파이프라인**을 만듭니다.

![On-Premise](https://img.shields.io/badge/On--Premise_IDC-1C1B19?style=for-the-badge&logo=serverfault&logoColor=white)
![Hybrid Cloud](https://img.shields.io/badge/Hybrid_Cloud-0F5048?style=for-the-badge&logo=icloud&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![IaC](https://img.shields.io/badge/IaC-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
<br>
![Data Pipeline](https://img.shields.io/badge/Data_Pipeline-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![Distributed Storage](https://img.shields.io/badge/Distributed_Storage-C72E49?style=for-the-badge&logo=minio&logoColor=white)
![OLAP](https://img.shields.io/badge/ClickHouse-FFCC01?style=for-the-badge&logo=clickhouse&logoColor=black)

[![Email](https://img.shields.io/badge/actsloves@gmail.com-1C1B19?style=flat-square&logo=gmail&logoColor=white)](mailto:actsloves@gmail.com)
![English](https://img.shields.io/badge/English-%ED%98%91%EC%97%85_%EA%B0%80%EB%8A%A5-0F5048?style=flat-square)

</div>

<br>

> 10년 넘게 서비스를 만들고, 서버를 들이고, 새벽에 장애를 막아 왔습니다.<br>
> 이제는 오래 남을 시스템 하나에 **남은 열정을 다 쏟고 싶습니다.**<br>
> 그 일을 같이 할 팀과 프로젝트를 찾고 있습니다.

## 🔭 관심 있는 것

- **경계 없는 인프라** — 온프레미스와 클라우드를 나누지 않고, 비용과 통제권을 둘 다 잡는 하이브리드 구조
- **쌓일수록 단단해지는 데이터** — 데이터가 늘어도 느려지지 않는 적재 · 저장 구조, 레이크하우스와 분산 처리
- **AI와 함께 운영하는 시스템** — 장애를 사람이 읽기 전에 AI가 먼저 읽고 정리해 주는 운영

## 🧭 하는 일

<table>
<tr>
<td width="50%" valign="top">

#### 🏗 하이브리드 인프라
- 물리 서버 → **Proxmox** 가상화 → **kubeadm Kubernetes**까지 직접 구축
- 자체 IDC와 GCP · 카카오클라우드 · Akamai를 **Tailscale**로 한 네트워크처럼 연결
- **Terraform · Ansible**로 설치를 코드화, **Helm · Argo CD** GitOps 배포
- **Zabbix · Grafana**로 서버 · 앱 · DB 통합 감시, LLM으로 장애 로그 요약

</td>
<td width="50%" valign="top">

#### 🌊 데이터 적재 · 분산 환경
- 블록체인 노드 · 거래소 17곳에서 **실시간 수집** (Go · Kafka · NATS)
- 수집 → 정제 → 적재 **Go ETL**, 실패 구간 자동 재처리, 백프레셔
- **ClickHouse(hot) / MinIO(cold)** 데이터레이크로 구조 개편
- 관심을 두고 공부 중: Iceberg · Spark / Flink on Kubernetes

</td>
</tr>
</table>

## 🛠 기술

<p align="center">
  <img src="https://skillicons.dev/icons?i=kubernetes,terraform,ansible,docker,linux,aws,gcp,grafana,go,kafka,postgres,rust,python,ts,nextjs,nestjs&perline=8" alt="Kubernetes, Terraform, Ansible, Docker, Linux, AWS, GCP, Grafana, Go, Kafka, PostgreSQL, Rust, Python, TypeScript, Next.js, NestJS" />
</p>

<p align="center">
  <sub>그 밖에 Proxmox · Helm · Argo CD · Tailscale · Zabbix · ClickHouse · MinIO · Spark · NATS · n8n · Claude API</sub>
</p>

## 💼 한 일

<details open>
<summary><b>블록체인 익스플로러 데이터 ETL</b> · 더쓰리룰스 · 2023–2026</summary>

- Go로 블록 · 트랜잭션 · 토큰 · NFT 수집 ETL 설계 · 개발, 작업 50여 개를 K8s에 나눠 운영
- 구조 두 차례 개편: Kafka + Spark → Go ETL(PostgreSQL) → ClickHouse(hot) / MinIO(cold) 데이터레이크
- 동기 기록 병목(초당 995 → 18블록)을 비동기 플러셔 · 백프레셔로 해소
- 거래소 17곳 실시간 시세 수집기 운영, 집계 테이블 12개(24.5억 행) 무중단 교체

</details>

<details open>
<summary><b>자체 IDC 하이브리드 인프라</b> · 2024–2026</summary>

- 물리 서버 8대 → Proxmox 12노드 · VM 63대, kubeadm 클러스터 3개 단독 구축
- Terraform(스택 15개) · Ansible로 설치 코드화, 배포 빌드 235초 → 81초
- Zabbix · Grafana 통합 감시, n8n + LLM으로 장애 로그 요약 → Slack 알림

</details>

<details>
<summary><b>NFT 마켓플레이스 · 오라클 · 익스플로러</b> · 2022–2023</summary>

- Terraform으로 AWS EKS 구성, Helm · Argo CD GitOps 배포 체계 구축
- NestJS 백엔드 7개 앱 설계 · 개발, Kafka → Spark → MySQL · Elasticsearch 파이프라인 운영

</details>

<details>
<summary><b>그 전</b> · 2015–2022</summary>

- 회원 33만 · 입점 3,300곳 오픈마켓 전면 재구축 (대표 · 개발팀장)
- 알림톡 발송 API · 모바일 웹 플랫폼 개발

</details>

## 🧪 AI Lab — 진행 중인 개인 실험

본업과 별개로, AI 코딩 에이전트와 함께 아이디어를 빠르게 만들어 보는 개인 실험실입니다.
대표작이라기보다 **AI로 어디까지, 얼마나 빨리 만들 수 있는지** 시험하는 기록이고, 대부분 지금도 고쳐 나가는 중입니다.

<table>
<tr>
<td width="50%" valign="top">

#### 🧮 [세금계산서 관리 프로그램](https://github.com/actsloves/tax-invoice-manager)
<sub>🟢 실사용 중</sub>

<a href="https://github.com/actsloves/tax-invoice-manager"><img src="https://raw.githubusercontent.com/actsloves/tax-invoice-manager/main/docs/screenshots/02-unmatched.jpg" alt="세금계산서 관리 프로그램 화면" /></a>

통장 입금내역을 거래처와 자동 매칭해 홈택스 일괄발급 엑셀로. **매월 400~500건 실사용**, 오픈소스(MIT).

`Python` `Streamlit` `SQLite`

</td>
<td width="50%" valign="top">

#### 🔎 Gilpost · [gilpost.com](https://gilpost.com)
<sub>🟢 운영 중</sub>

<a href="https://gilpost.com"><img src="images/gilpost.jpg" alt="Gilpost 첫 화면" /></a>

한국 블로그 글을 끝까지 읽고 광고 글을 걸러 내, 무엇을 말했는지 세어서 외국인에게 내놓습니다. 하루 네 번 자동 발행.

> AI는 읽고 판단하고, 프로그램은 센다.

`Python` `PHP` `SQL` `LLM agents` `Docker`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🌌 [푸른 별](https://github.com/actsloves/starlit-blue) · [starlit.blue](https://starlit.blue)
<sub>⚪ 실험</sub>

<a href="https://starlit.blue"><img src="images/starlit-blue.jpg" alt="푸른 별 첫 화면" /></a>

떠난 반려동물을 위한 조용한 온라인 추모 공간. 안치 의식, 사진 갤러리, 방명록.

`Next.js 16` `Prisma` `Auth.js` `Vercel`

</td>
<td width="50%" valign="top">

#### 🧾 [SemuLog](https://github.com/actsloves/semulog)
<sub>⚪ 실험 (사용자 없음)</sub>

<a href="https://github.com/actsloves/semulog"><img src="images/semulog.png" alt="SemuLog 통장정리 검토 화면 (예시 데이터)" /></a>

세무 사무소와 거래처가 기장 자료 · 신고 기한 · 요청을 한곳에서 주고받는 업무 도구.

`Next.js` `TypeScript` `PostgreSQL` `Drizzle`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🌱 [내 식물정원](https://github.com/actsloves/plant-care)
<sub>🟡 개발 중</sub>

<p align="center"><a href="https://github.com/actsloves/plant-care"><img src="images/plant-care.jpg" width="210" alt="내 식물정원 정원 화면 (시험용 데이터)" /></a></p>

사진 한 장으로 등록하고, 날씨와 화분에 맞춰 '흙을 볼 날'과 사진 일기를 챙겨 주는 앱.

`Expo` `React Native` `Python` `PostgreSQL`

</td>
<td width="50%" valign="top">

#### 🎙️ 렘 — 음성 AI 비서
<sub>🟡 개인용으로 쓰며 실험 중</sub>

<p align="center"><img src="images/rem.jpg" width="210" alt="렘 대화 화면" /></p>

누르고 말하면 듣고, 메시지 · 알림 · 메일 · 일정을 찾아 목소리로 답합니다. 대화 원문 대신 스스로 고른 기억만 남기고, 3D 캐릭터가 감정 · 시선 · 동작으로 반응합니다.

`Python` `Claude API` `STT/TTS` `three.js`

</td>
</tr>
</table>

<br>

<div align="center">
<sub>🌏 인도 6년 반 · 미국 2년 반 거주 · 외국인 CTO · 동료와 영어로 협업</sub>
</div>
