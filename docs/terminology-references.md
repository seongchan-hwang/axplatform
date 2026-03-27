# Terminology & References

플랫폼 아키텍처에서 사용하는 핵심 용어들의 출처와 권위 레퍼런스를 정리한다.

---

## 1. Control Plane / Data Plane

### 기원: 네트워킹 / 통신

Control Plane과 Data Plane의 분리 개념은 공중전화 교환망(PSTN)에서 제어 신호와 음성 데이터 전달을 분리한 것에서 시작되었다. 이후 인터넷 라우터 아키텍처에서 "라우팅 결정(Control)"과 "패킷 전달(Data)"의 분리로 발전하였다.

- 2004년 IETF의 ForCES(Forwarding and Control Element Separation) 표준 제안
- 2008년 Stanford Ethane 프로젝트에서 OpenFlow 탄생
- SDN(Software-Defined Networking)의 핵심 원칙으로 확립

### 클라우드 플랫폼 아키텍처로의 확장

네트워킹 용어가 클라우드 PaaS/SaaS 아키텍처의 표준 용어로 자리잡았다. 클라우드 맥락에서의 정의:

- **Control Plane**: 리소스의 생성, 조회, 수정, 삭제(CRUDL)를 담당하는 관리 API 계층
- **Data Plane**: 실제 데이터 처리와 사용자 워크로드가 실행되는 계층

### 권위 레퍼런스

| 출처 | 문서 | 핵심 내용 |
|------|------|----------|
| **AWS** | [Control planes and data planes](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/control-planes-and-data-planes.html) | AWS Well-Architected 백서. Control Plane과 Data Plane의 장애 격리 경계를 정의 |
| **AWS** | [Reducing Scope of Impact with Cell-Based Architecture](https://docs.aws.amazon.com/wellarchitected/latest/reducing-scope-of-impact-with-cell-based-architecture/control-plane-and-data-plane.html) | Cell 기반 아키텍처에서 Control/Data Plane 분리의 가용성 이점 설명 |
| **Azure** | [Control plane and data plane operations](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/control-plane-and-data-plane) | Azure Resource Manager의 공식 정의. "리소스 관리 = Control Plane, 리소스 사용 = Data Plane" |
| **IBM** | [Control Plane vs. Data Plane](https://www.ibm.com/think/topics/control-plane-vs-data-plane) | 네트워킹 기원부터 클라우드 적용까지의 전체 맥락 정리 |
| **Cloudflare** | [What is the control plane?](https://www.cloudflare.com/learning/network-layer/what-is-the-control-plane/) | 네트워크 계층 관점에서의 개념 설명 |
| **Splunk** | [Control Plane vs. Data Plane](https://www.splunk.com/en_us/blog/learn/control-plane-vs-data-plane.html) | 실무 관점에서의 차이점 비교 |

### 실제 적용 사례: Databricks

Databricks는 이 패턴을 SaaS 아키텍처에 적용한 가장 대표적인 사례이다.

- **Control Plane** (Databricks 계정): 웹 UI, 노트북 관리, 클러스터 관리, 잡 스케줄링
- **Data Plane** (고객 클라우드 계정): 실제 데이터 처리, Spark 클러스터 실행

> 참고: [Databricks High-level architecture (AWS)](https://docs.databricks.com/aws/en/getting-started/high-level-architecture), [Databricks High-level architecture (Azure)](https://learn.microsoft.com/en-us/azure/databricks/getting-started/high-level-architecture)

이 아키텍처 덕분에 고객 데이터는 고객의 클라우드 계정에 머물면서도, 플랫폼 관리는 Databricks가 수행할 수 있다.

### 추가 학습 자료

- [Software-Defined Networks: A Systems Approach](https://sdn.systemsapproach.org/intro.html) — SDN 교과서 (온라인 무료)
- [Software-defined networking - Wikipedia](https://en.wikipedia.org/wiki/Software-defined_networking) — SDN의 역사와 발전 과정
- [Control Planes Are More Than Signalling](https://systemsapproach.substack.com/p/control-planes-are-more-than-signalling) — Systems Approach의 심화 분석

---

## 2. BYOC (Bring Your Own Cloud)

### 정의

BYOC는 소프트웨어 벤더가 고객의 클라우드 인프라(AWS, Azure, GCP 계정) 안에 자사 소프트웨어를 배포하고 관리하는 배포 모델이다. 고객의 데이터와 워크로드는 고객의 클라우드 계정 내에서 실행되며, 벤더는 업데이트, 모니터링, 유지보수를 원격으로 처리한다.

### 역사적 맥락

특정 RFC나 공식 표준이 존재하지 않는다. 1990년대부터 있던 MSP(Managed Service Provider) 개념에서 발전하였다. 조직들이 데이터 주권과 인프라 통제를 요구하면서도 운영 단순성을 원하는 수요가 증가함에 따라, SaaS(통제 포기)와 Self-Managed(운영 부담 전체 수용) 사이의 제3의 옵션으로 등장했다.

### 배포 모델 스펙트럼에서의 위치

```
Full SaaS ←──── BYOC ────→ Self-Managed
(벤더 인프라)    (고객 인프라,   (고객 인프라,
                 벤더 관리)      고객 관리)
```

- **Full SaaS**: 벤더가 모든 것을 소유하고 관리. 고객은 API만 사용.
- **BYOC**: 인프라는 고객 소유, 운영/관리는 벤더가 수행. Control Plane은 벤더 SaaS, Data Plane은 고객 VPC.
- **Self-Managed**: 고객이 모든 것을 소유하고 관리. 벤더는 소프트웨어와 지원만 제공.

### 권위 레퍼런스

| 출처 | 문서 | 핵심 내용 |
|------|------|----------|
| **Confluent** | [What is Bring Your Own Cloud (BYOC)?](https://www.confluent.io/learn/bring-your-own-cloud/) | BYOC를 공식 배포 모델로 정의한 대표 기업. Confluent Cloud에서 실제 제공 |
| **Jack Vanlightly** | [On the future of cloud services and BYOC](https://jack-vanlightly.com/blog/2023/9/25/on-the-future-of-cloud-services-and-byoc) | RabbitMQ 핵심 개발자의 BYOC 등장 배경, 장단점, 미래 분석. 업계에서 가장 많이 인용되는 글 중 하나 |
| **Northflank** | [BYOC: Future of Enterprise SaaS Deployment](https://northflank.com/blog/bring-your-own-cloud-byoc-future-of-enterprise-saas-deployment) | BYOC가 엔터프라이즈 SaaS 배포의 미래인 이유 분석 |
| **The New Stack** | [SaaS Is Broken: Why BYOC Is the Future](https://thenewstack.io/saas-is-broken-why-bring-your-own-cloud-byoc-is-the-future/) | 전통적 SaaS의 한계와 BYOC 전환의 필요성 |
| **Nuon** | [What is BYOC? A New Deployment Model](https://nuon.co/blog/what-is-bring-your-own-cloud/) | BYOC의 기술적 구현 방식 설명 |
| **BentoML** | [Bring Your Own Cloud - LLM Inference Handbook](https://bentoml.com/llm/infrastructure-and-operations/bring-your-own-cloud) | LLM 추론 인프라 맥락에서의 BYOC 설명 |

### 실제 적용 기업

| 기업 | BYOC 제공 방식 |
|------|--------------|
| **Confluent** | Confluent Cloud BYOC — Kafka 클러스터가 고객 VPC에서 실행 |
| **Databricks** | Classic Compute — Data Plane이 고객 클라우드 계정에 위치 |
| **Elastic** | Elastic Cloud BYOC — Elasticsearch가 고객 인프라에서 실행 |
| **Snowflake** | VPS(Virtual Private Snowflake) — 전용 격리 환경 제공 |

---

## 3. 멀티테넌시 격리 수준 (Pool / Silo / Bridge)

### 정의

멀티테넌시 격리 모델은 SaaS 애플리케이션에서 테넌트(고객) 간 리소스와 데이터를 어떻게 분리할 것인지를 정의하는 아키텍처 패턴이다.

### 용어 체계의 출처: AWS SaaS Factory

이 용어 체계는 AWS SaaS Factory 프로그램에서 체계화되었다.

- **Pool Model (공유)**: 모든 테넌트가 동일한 인프라를 공유. 데이터와 리소스는 애플리케이션 로직으로 논리적 분리. 하드웨어 활용률 극대화, 온보딩 단순화. 그러나 Noisy Neighbor 위험과 장애 영향 범위가 넓다.
- **Silo Model (전용)**: 각 테넌트가 전용 인프라 스택을 사용. 강력한 격리와 예측 가능한 성능 보장. 규제 산업(금융, 의료)에 적합. 대신 테넌트 당 비용이 높고 운영 오버헤드가 크다.
- **Bridge Model (혼합)**: Pool과 Silo의 조합. 예를 들어, 애플리케이션 레이어는 공유하면서 데이터베이스는 테넌트별 전용으로 프로비저닝. 표준 티어는 공유 DB, 엔터프라이즈 티어는 전용 DB.

### Kubernetes 맥락으로의 확장 (Red Hat)

Red Hat은 이 격리 모델을 Kubernetes 환경에 맞게 재정의하였다.

| 격리 수준 | 구현 방식 | AWS 용어 대응 |
|-----------|----------|-------------|
| **Application-level** | 애플리케이션 로직으로 격리 (tenant_id 기반) | Pool |
| **Namespace-level** | K8s Namespace + NetworkPolicy + ResourceQuota | Pool/Bridge |
| **Cluster-level** | 테넌트별 전용 K8s 클러스터 | Silo |

### 권위 레퍼런스

| 출처 | 문서 | 핵심 내용 |
|------|------|----------|
| **AWS** | [SaaS Tenant Isolation Strategies (PDF)](https://d1.awsstatic.com/whitepapers/saas-tenant-isolation-strategies.pdf) | Pool, Silo, Bridge 모델의 정의와 전략을 체계화한 공식 백서. 가장 권위있는 1차 자료 |
| **AWS** | [Tenant isolation - SaaS Architecture Fundamentals](https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/tenant-isolation.html) | AWS Well-Architected SaaS Lens의 테넌트 격리 가이드 |
| **Red Hat** | [Approaches to implementing multi-tenancy](https://developers.redhat.com/articles/2022/05/09/approaches-implementing-multi-tenancy-saas-applications) | Kubernetes 환경에서의 Application/Namespace/Cluster 레벨 격리 정의 |
| **Redis** | [Data Isolation in Multi-Tenant SaaS](https://redis.io/blog/data-isolation-multi-tenant-saas/) | 데이터 격리 관점에서의 멀티테넌시 아키텍처 가이드 |
| **Just After Midnight** | [Tenant isolation: pool, silo and bridge models](https://www.justaftermidnight247.com/insights/tenant-isolation-in-saas-pool-silo-and-bridge-models-explained/) | 세 가지 모델의 비교 설명 |
| **Clerk** | [Multi-Tenant vs. Single-Tenant](https://clerk.com/blog/multi-tenant-vs-single-tenant) | 인증/인가 관점에서의 테넌시 비교 |

### 데이터 격리 전략

| 전략 | 설명 | 격리 수준 |
|------|------|----------|
| **Row-level (RLS)** | 같은 DB, tenant_id 컬럼 + Row Level Security | 낮음 |
| **Schema-per-tenant** | 같은 DB 인스턴스, 테넌트별 스키마 | 중간 |
| **DB-per-tenant** | 테넌트별 전용 DB 인스턴스 | 높음 |
| **VPC-per-tenant** | 테넌트별 전용 VPC + 네트워크 격리 | 매우 높음 |
| **Account-per-tenant** | 테넌트별 전용 클라우드 계정 | 최대 |

---

## 4. 배포 모델 세그먼트 (Shared → Dedicated → Hybrid → Self-Hosted)

### 개요

단일 출처에서 정의된 공식 표준은 아니다. 업계 주요 SaaS 기업들이 자사 제품에서 유사한 분류를 채택하면서 사실상 표준(de facto standard)으로 수렴한 것이다.

### 기업별 배포 모델 비교

| 기업 | Tier 1 (공유) | Tier 2 (BYOC/전용) | Tier 3 (자체 관리) |
|------|-------------|-------------------|------------------|
| **Confluent** | Cloud (Shared) | Cloud (BYOC) | Platform (Self-Managed) |
| **Databricks** | Serverless | Classic (Customer VPC) | On-Premises (미제공) |
| **Snowflake** | Standard | Business Critical / VPS | N/A |
| **Elastic** | Cloud (Hosted) | Cloud (BYOC) | Self-Managed |
| **MongoDB** | Atlas (Shared) | Atlas (Dedicated) | Enterprise Server |

### 공통 패턴

대부분의 엔터프라이즈 SaaS는 아래 스펙트럼 위에서 자사 배포 모델을 정의한다:

```
┌──────────────────────────────────────────────────────────┐
│                                                          │
│  Shared SaaS → Dedicated SaaS → BYOC → Self-Hosted      │
│                                                          │
│  • 진입장벽 ↓    • SLA 보장      • 데이터 주권  • 완전 통제 │
│  • 비용 ↓        • 격리 강화      • 컴플라이언스 • 망분리    │
│  • 운영부담 없음  • 전용 리소스    • 벤더 관리    • 고객 관리 │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### 레퍼런스

| 출처 | 문서 | 핵심 내용 |
|------|------|----------|
| **AWS** | [SaaS Architecture Fundamentals](https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/tenant-isolation.html) | Pool(Shared) ↔ Silo(Dedicated) 스펙트럼 정의 |
| **Confluent** | 공식 제품 페이지 | SaaS / BYOC / Self-Managed 3단계 모델의 실제 구현 |
| **Databricks** | [High-level architecture](https://docs.databricks.com/aws/en/getting-started/high-level-architecture) | Serverless / Classic / 배포 옵션별 아키텍처 차이 |
| **ElasticScale** | [Shared vs. Fully Segregated Models](https://elasticscale.com/blog/building-efficient-aws-multi-tenant-saas-architectures/) | AWS 기반 멀티테넌트 SaaS의 공유 vs 격리 모델 비교 |

---

## 필수 읽기 목록

깊이 있는 학습을 위해 아래 순서로 읽는 것을 권장한다.

### 기초 개념

1. [IBM - Control Plane vs. Data Plane](https://www.ibm.com/think/topics/control-plane-vs-data-plane) — 개념의 전체 맥락 이해
2. [AWS - SaaS Architecture Fundamentals: Tenant Isolation](https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/tenant-isolation.html) — 멀티테넌시의 기본
3. [Confluent - What is BYOC?](https://www.confluent.io/learn/bring-your-own-cloud/) — BYOC 개념 입문

### 아키텍처 심화

4. [AWS - SaaS Tenant Isolation Strategies (PDF)](https://d1.awsstatic.com/whitepapers/saas-tenant-isolation-strategies.pdf) — Pool/Silo/Bridge 전략 백서
5. [AWS - Control planes and data planes](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/control-planes-and-data-planes.html) — 장애 격리 맥락에서의 설계
6. [Databricks - High-level architecture](https://docs.databricks.com/aws/en/getting-started/high-level-architecture) — Control/Data Plane 분리의 실제 구현 사례

### 전략적 관점

7. [Jack Vanlightly - On the future of cloud services and BYOC](https://jack-vanlightly.com/blog/2023/9/25/on-the-future-of-cloud-services-and-byoc) — BYOC의 미래와 업계 방향성
8. [The New Stack - SaaS Is Broken: Why BYOC Is the Future](https://thenewstack.io/saas-is-broken-why-bring-your-own-cloud-byoc-is-the-future/) — 전통 SaaS의 한계
9. [Red Hat - Approaches to implementing multi-tenancy](https://developers.redhat.com/articles/2022/05/09/approaches-implementing-multi-tenancy-saas-applications) — Kubernetes 환경에서의 실전 적용

### 네트워킹 기원 (선택)

10. [Software-Defined Networks: A Systems Approach](https://sdn.systemsapproach.org/intro.html) — Control/Data Plane 분리의 원조, SDN 교과서
