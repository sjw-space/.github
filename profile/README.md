# sjw-space

실제로 운영 중인 농장의 업무 시스템과, 그 시스템을 돌리는 농장 내 홈 클러스터를 만듭니다.

- 목표는 완전 자동화가 아니라 **현장에서 꾸준히 쓸 수 있는 관리 시스템**입니다. 큰 버튼, 확인창, A5 출력처럼 현장의 기존 방식을 유지합니다.
- 비식별화한 데이터로 [데모 사이트](https://green-house-demo.sjw-project.site/)를 공개합니다.

## 운영 현황

2026년 7월 베타 배포 이후 농장에서 매일 사용하고 있습니다. (2026-12 기준)

| 항목 | 규모 |
|---|---|
| 판매 전표 | 267건, 품목 1,706건 (2024년 11월 이후 기록 이관 포함) |
| 경매 출하 | 82회 출하, lot 673개, 경매 시도 863회 추적 |
| 관리 대상 | 작물 묶음 261개, 품종 94종, 거래처 29곳 |
| 자동화 | 사진 기반 AI 전표 입력 54장(2026-11 도입), 팩스 경매 결과 OCR 28건(2026-12 도입) |

## 저장소

| 저장소 | 공개 | 내용 |
|---|---|---|
| [green-house](https://github.com/sjw-space/green-house) | 공개 | 농장 관리 시스템 본체. 농장맵, 작물 묶음, 작업 이력, 판매·경매·정산, AI 전표 입력, 배포 매니페스트 |
| [slip-image-processor](https://github.com/sjw-space/slip-image-processor) | 공개 | 전표 사진 보정(외곽·회전·원근, 표 검출, 빈 행 제거) OpenCV 코어의 개발·검증 저장소. 최신 코드는 green-house `backend/modules`에서 관리 |
| fax-backup | 비공개 | 수신 팩스 원본 백업과 경매 결과 팩스 OCR |
| home-infra | 비공개 | 미니 PC 2대로 구성한 k3s 클러스터, NFS 스토리지, 모니터링, Argo CD |

## 시스템 구성

```mermaid
flowchart LR
    users["현장 작업자·관리자<br/>PC · 태블릿"]

    subgraph cluster["농장 내 k3s 클러스터 (미니 PC 2대)"]
        ingress["Traefik"]
        subgraph app["green-house"]
            fe["Frontend<br/>Next.js"]
            be["Backend<br/>Spring Boot"]
            ai["AI Runtime<br/>Node.js · Codex"]
        end
        demo["green-house-demo<br/>비식별화 데모"]
        subgraph ingestion["green-house-ingestion"]
            fax["팩스 원본 백업<br/>CronJob"]
            ocr["팩스 OCR<br/>CronJob"]
        end
        nfs[("NFS<br/>전표 사진 · 팩스 원본")]
    end

    pg[("PostgreSQL<br/>운영 · 데모 DB")]
    faxsvc["팩스 수신 서비스"]
    auction["경매 실적 공개 데이터"]
    drive[("Google Drive<br/>DB · 사진 백업")]
    mon["Prometheus · Loki · Grafana"]

    users --> ingress
    ingress --> fe & demo
    fe --> be
    be <--> ai
    be --> pg
    be --> nfs
    be --> auction
    faxsvc --> fax --> nfs
    nfs --> ocr --> pg
    pg -. 매일 백업 .-> drive
    cluster -. 지표 · 로그 .-> mon
```

```mermaid
flowchart LR
    dev["develop → main PR"] --> verify["Verify CI<br/>테스트 · lint · API 계약 · PostgreSQL E2E"]
    verify --> tag["release tag<br/>vYYYY.MM.DD"]
    tag --> ghcr["GHCR 이미지 발행"]
    ghcr --> pr["배포 PR 자동 생성<br/>migration · 매니페스트 확인 항목"]
    pr -- 머지 = 배포 승인 --> argo["Argo CD<br/>수동 Sync"]
    argo --> cluster["k3s 운영"]
```

## 설계에서 신경 쓴 것

- **이력 보존**: 작업·이동·판매·정산 이력은 지우지 않고 취소·보정 기록으로 남깁니다. 주요 변경은 감사 이벤트로 수집합니다.
- **수량과 금액의 정합성**: 판매 전표는 수량을 예약만 하고 출고·출하 완료에서만 차감합니다. 동시 변경은 잠금 순서, `@Version`, DB 제약으로 막고 실제 PostgreSQL 테스트로 검증합니다.
- **과거 사실의 스냅샷**: 출하, 전표, 작업 효과는 변경 시점의 스냅샷을 같은 트랜잭션에 저장합니다.
- **안전한 데모**: 운영 DB를 격리 환경에서 비식별화하고 검증한 뒤 blue/green으로 교체하며, 실패하면 자동으로 되돌립니다.
- **배포**: CI 통과 후 release tag에서 이미지를 만들고, git의 매니페스트를 기준으로 Argo CD가 배포합니다.

## 기술 스택

| 영역 | 사용 기술 |
|---|---|
| Backend | Java 21, Spring Boot 4, JPA, QueryDSL, Flyway, PostgreSQL, ArchUnit, Testcontainers |
| Frontend | Next.js 16, React 19, TypeScript, TanStack Query, Tailwind CSS, Radix UI |
| AI | Node.js, Codex SDK (전표 사진 자동 입력) |
| 이미지 처리 | Java OpenCV |
| 인프라 | k3s, Traefik, NFS CSI, Argo CD, GitHub Actions, GHCR |
| 관측 | Prometheus, Loki, Grafana, Alertmanager, Grafana Alloy |
