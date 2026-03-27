# AX Platform Architecture

AI Model Serving PaaS 플랫폼의 전체 아키텍처를 정의한다.

---

## 1. 배포 모델 (Deployment Models)

```
┌─────────────────────────────────────────────────────────┐
│                    Deployment Spectrum                    │
│                                                          │
│  On-Demand     Dedicated      Hybrid       Self-Hosted   │
│  (Shared)      (Single-T)    (BYOC)       (Air-gapped)  │
│                                                          │
│  ← 진입장벽 낮음                    진입장벽 높음 →       │
│  ← 운영부담 없음                    운영부담 높음 →       │
│  ← 커스터마이징 제한          커스터마이징 자유 →         │
└─────────────────────────────────────────────────────────┘
```

### 1.1 On-Demand (Shared SaaS)

- **대상**: 스타트업, 개인 개발자, PoC 목적
- **특징**: 회원가입 → API Key 발급 → 즉시 사용
- **인프라**: 공유 GPU 클러스터, 노이지 네이버 방지 필요
- **과금**: 토큰 종량제 (pay-per-use), 무료 크레딧 제공

### 1.2 Dedicated (단일 테넌트 SaaS)

- **대상**: 중견기업, 규제 산업 (금융/의료)
- **특징**: 전용 인프라 할당, SLA 보장
- **인프라**: 전용 네임스페이스 또는 전용 클러스터
- **과금**: 월정액 + 초과 종량제

### 1.3 Hybrid (BYOC — Bring Your Own Cloud)

- **대상**: 데이터 주권이 중요한 엔터프라이즈
- **특징**: 고객 VPC에 추론 엔진 배포, 컨트롤 플레인은 SaaS
- **인프라**: 고객 클라우드 계정에 에이전트 설치
- **과금**: 라이선스 + 지원 계약

### 1.4 Self-Hosted (완전 온프레미스)

- **대상**: 공공기관, 군/방산, 망분리 환경
- **특징**: 에어갭 지원, 전체 스택 고객 인프라에 배포
- **인프라**: Helm Chart / Operator 제공
- **과금**: 연간 라이선스 + 엔터프라이즈 지원

---

## 2. 멀티테넌시 아키텍처

### 2.1 테넌트 계층 구조

```
Organization (조직)
 ├── Workspace (워크스페이스)  ← 환경 분리 (dev/staging/prod)
 │    ├── Project (프로젝트)   ← 모델/리소스 묶음
 │    │    ├── API Keys
 │    │    ├── Model Access (사용 가능 모델 목록)
 │    │    ├── Knowledge Base
 │    │    ├── Fine-tuned Models
 │    │    └── Guardrail Policies
 │    └── Project ...
 ├── Workspace ...
 └── Members & Roles
```

### 2.2 격리 수준별 전략

| 격리 수준 | 방식 | 적용 배포 모델 |
|-----------|------|---------------|
| **Logical** | 같은 클러스터, 네임스페이스/라벨로 분리 | On-Demand |
| **Namespace** | K8s 네임스페이스 + NetworkPolicy + ResourceQuota | On-Demand (상위 티어) |
| **Cluster** | 전용 K8s 클러스터 | Dedicated |
| **Infrastructure** | 전용 VPC/계정 | Hybrid, Self-Hosted |

### 2.3 데이터 격리

```
┌─────────────────────────────────────────┐
│          Data Isolation Layers           │
│                                          │
│  ┌──────────┐  Shared DB, Row-level     │
│  │ On-Demand│→ tenant_id 컬럼 기반      │
│  └──────────┘  격리 + RLS (Row Level    │
│                 Security)                │
│  ┌──────────┐  Schema-per-tenant 또는   │
│  │Dedicated │→ DB-per-tenant            │
│  └──────────┘                            │
│  ┌──────────┐  고객 인프라에 완전 분리   │
│  │Self-Host │→ 데이터가 우리 쪽으로      │
│  └──────────┘  나가지 않음               │
└─────────────────────────────────────────┘
```

---

## 3. 권한 관리 (IAM)

### 3.1 RBAC 모델

```
┌─────────────────────────────────────────────────┐
│              Permission Model                    │
│                                                  │
│  Subject (누가)                                  │
│   ├── User (이메일 기반)                         │
│   ├── Service Account (M2M 통신)                 │
│   └── API Key (프로젝트 스코프)                  │
│                                                  │
│  Role (무슨 역할)                                │
│   ├── org:owner     — 조직 전체 관리             │
│   ├── org:admin     — 멤버/빌링 관리             │
│   ├── ws:manager    — 워크스페이스 설정           │
│   ├── proj:editor   — 모델 사용, KB 관리          │
│   ├── proj:viewer   — 읽기 전용, 로그 조회        │
│   └── proj:invoker  — API 호출만 가능             │
│                                                  │
│  Resource (무엇에 대해)                           │
│   ├── models/*                                   │
│   ├── knowledge-bases/*                          │
│   ├── fine-tuning-jobs/*                         │
│   ├── guardrails/*                               │
│   └── billing/*                                  │
│                                                  │
│  Action (어떤 동작)                               │
│   ├── invoke    — 모델 호출                       │
│   ├── read      — 설정/로그 조회                  │
│   ├── write     — 생성/수정                       │
│   ├── delete    — 삭제                            │
│   └── admin     — 권한 위임                       │
└─────────────────────────────────────────────────┘
```

### 3.2 API Key 설계

```
키 구조: sk-{org}-{project}-{random}

sk-acme-prod-a1b2c3d4e5f6

메타데이터:
 ├── scopes: ["models:invoke", "kb:read"]
 ├── allowed_models: ["gpt-4o", "claude-sonnet"]
 ├── rate_limit: 1000 RPM
 ├── expires_at: 2026-12-31
 ├── ip_whitelist: ["10.0.0.0/8"]
 └── created_by: user@acme.com
```

### 3.3 SSO / Federation

```
┌──────────┐     OIDC/SAML      ┌──────────────┐
│ Corporate│ ──────────────────→ │  Platform     │
│ IdP      │                     │  Auth Service │
│ (Okta,   │  ← SCIM (자동     │              │
│  Azure   │    멤버 동기화)     │  • JWT 발급   │
│  AD)     │                     │  • RBAC 평가  │
└──────────┘                     └──────┬───────┘
                                        │
                              ┌─────────▼─────────┐
                              │ Policy Engine      │
                              │ (OPA / Cedar)      │
                              │                    │
                              │ permit(user, action,│
                              │   resource)        │
                              │   when { ... }     │
                              └────────────────────┘
```

---

## 4. On-Demand 고객 경험 플로우

첫 API 호출까지의 시간(Time-to-First-Call)을 최소화하는 것이 핵심이다.

```
[1] 회원가입 (OAuth / 이메일)
     │
[2] Playground (웹 UI)
     │  ← 가입 즉시 무료 크레딧 $10 지급
     │  ← 브라우저에서 바로 모델 테스트
     │
[3] API Key 발급
     │  ← 원클릭 발급
     │  ← curl 예시 복사 버튼
     │
[4] SDK 설치 & 호출
     │  pip install our-sdk
     │  client = OurClient(api_key="sk-...")
     │  response = client.chat("Hello")
     │
[5] 사용량 증가 → 유료 전환
     │  ← 크레딧 소진 시 카드 등록 유도
     │
[6] 팀 확장 → Organization 생성
     │  ← 멀티 프로젝트, 멤버 초대
     │
[7] 엔터프라이즈 니즈 → Dedicated/Self-Hosted 전환
```

---

## 5. 플랫폼 횡단 관심사

### 5.1 Billing & Metering

```
Request → Token Counter → Metering Queue → Aggregator → Billing DB
              │                                            │
              │  실시간 카운팅                    │  분 단위 집계
              │  (모델별 tokenizer)               │
              ▼                                   ▼
         Usage Dashboard                   Invoice Generation
         (실시간 잔액 표시)                (월말 정산)
```

**과금 모델 매트릭스**:

| 항목 | On-Demand | Dedicated | Self-Hosted |
|------|-----------|-----------|-------------|
| 입력 토큰 | $X / 1M tokens | 포함 | N/A |
| 출력 토큰 | $Y / 1M tokens | 포함 | N/A |
| Fine-tuning | 학습 토큰 기준 | 별도 협의 | 라이선스 포함 |
| Knowledge Base | 스토리지 + 쿼리 | 포함 | N/A |
| 기본료 | 없음 | 월 $X,XXX~ | 연 라이선스 |

### 5.2 Audit & Compliance

```
모든 API 호출 → Audit Log
 ├── who: 사용자/API Key
 ├── what: 모델, 액션
 ├── when: 타임스탬프
 ├── where: IP, region
 ├── input/output hash (내용은 선택적 저장)
 └── policy decision: allow/deny 근거

보관 정책:
 ├── On-Demand: 90일
 ├── Dedicated: 1년 (커스텀 가능)
 └── Self-Hosted: 고객 책임
```

### 5.3 Model Access Control (모델 접근 정책)

```yaml
Organization Policy:
  allowed_models:
    - name: "llama-3.1-70b"
      status: generally_available
    - name: "our-custom-model-v2"
      status: preview
      requires_approval: true
    - name: "gpt-4o"
      status: blocked          # 특정 모델 차단 가능
      reason: "compliance"
```

---

## 6. Self-Hosted 배포 아키텍처

```
고객 인프라 (On-Prem / Private Cloud)
┌─────────────────────────────────────────────┐
│  ┌─────────────┐    ┌──────────────────┐    │
│  │ Control     │    │ Inference        │    │
│  │ Plane       │    │ Plane            │    │
│  │             │    │                  │    │
│  │ • API GW    │    │ • Model Server   │    │
│  │ • Auth      │    │ • GPU Scheduler  │    │
│  │ • Registry  │    │ • Auto Scaler    │    │
│  │ • Dashboard │    │                  │    │
│  └──────┬──────┘    └────────┬─────────┘    │
│         │                    │              │
│  ┌──────▼────────────────────▼─────────┐    │
│  │         Shared Services              │    │
│  │  • PostgreSQL  • Redis  • S3/MinIO  │    │
│  │  • Vector DB   • Kafka  • Prometheus│    │
│  └─────────────────────────────────────┘    │
│                                              │
│  배포: Helm Chart + Operator                 │
│  업데이트: Air-gap Registry 미러링           │
│  라이선스: License Server (오프라인 지원)     │
└─────────────────────────────────────────────┘

  ↕ (선택적) Phone-Home
┌──────────────────┐
│  우리 SaaS       │
│  • License 검증  │
│  • 모델 업데이트 │
│  • 원격 지원     │
└──────────────────┘
```

---

## 7. Data Plane 스토리지 분리 및 부분 BYOC

Data Plane은 하나의 덩어리가 아니라 교체 가능한 스토리지 슬롯들의 조합이다. 고객이 민감도에 따라 일부 스토리지만 자사 인프라에 배치하고, 나머지는 SaaS를 그대로 사용할 수 있다.

### 7.1 Data Plane 내부 스토리지 구성

```
Data Plane
┌─────────────────────────────────────────────────────┐
│                                                      │
│  ┌─────────────────┐   ┌─────────────────┐          │
│  │ Model Weights    │   │ Vector DB       │          │
│  │ (S3/GCS/MinIO)  │   │ (RAG 용)        │          │
│  └─────────────────┘   └─────────────────┘          │
│                                                      │
│  ┌─────────────────┐   ┌─────────────────┐          │
│  │ Training Data    │   │ Prompt/Response  │          │
│  │ (Fine-tune 원본) │   │ Logs (감사용)    │          │
│  └─────────────────┘   └─────────────────┘          │
│                                                      │
│  ┌─────────────────┐   ┌─────────────────┐          │
│  │ Cache            │   │ Metadata DB      │          │
│  │ (KV Cache/Redis) │   │ (PostgreSQL)     │          │
│  └─────────────────┘   └─────────────────┘          │
│                                                      │
│  ┌─────────────────┐                                 │
│  │ Fine-tune        │                                 │
│  │ Artifacts        │                                 │
│  └─────────────────┘                                 │
└─────────────────────────────────────────────────────┘
```

### 7.2 스토리지별 민감도 및 교체 시나리오

고객마다 민감하게 생각하는 데이터가 다르다.

| 스토리지 | 민감도 | 고객이 교체하려는 이유 | 예시 |
|---------|:------:|---------------------|------|
| **Prompt/Response Logs** | 최상 | 대화 내용이 외부로 나가면 안 됨 | 금융사 — 고객 상담 내용 |
| **Training Data** | 최상 | 학습 데이터 자체가 영업비밀 | 제약사 — 임상 데이터 |
| **Vector DB** | 상 | RAG에 쓰이는 사내 문서가 민감 | 법무팀 — 계약서, 판례 |
| **Model Weights** | 중 | Fine-tuned 모델이 자산 | 자체 모델을 만든 기업 |
| **Cache** | 중 | 최근 추론 결과가 메모리에 잔류 | 의료 — 환자 정보 |
| **Metadata DB** | 하 | 사용 패턴 정도만 담김 | 대부분 SaaS 위임 OK |

현실적으로 가장 많은 요구: "프롬프트/응답 로그와 Vector DB만 우리 쪽에 두고, 나머지는 SaaS로 써도 됩니다."

### 7.3 Storage Adapter Layer

각 스토리지에 대해 인터페이스(Contract)를 정의하고, 구현체를 교체 가능하게 만든다.

```
Control Plane (SaaS)
     │
     │  "Vector DB는 고객 Qdrant 쓸 것"
     │  "나머지는 플랫폼 기본값"
     │
     ▼
┌──────────────────────────────────────────┐
│           Storage Adapter Layer           │
│                                          │
│  ┌──────────────────────────────┐        │
│  │  interface ObjectStore {     │        │
│  │    put(key, data)            │        │
│  │    get(key) → data           │        │
│  │    delete(key)               │        │
│  │    list(prefix) → keys       │        │
│  │  }                           │        │
│  │                              │        │
│  │  구현체:                     │        │
│  │   ├── PlatformS3Store   ← 기본│       │
│  │   ├── CustomerS3Store   ← BYOC│       │
│  │   └── CustomerMinIOStore← Self│       │
│  └──────────────────────────────┘        │
│                                          │
│  ┌──────────────────────────────┐        │
│  │  interface VectorStore {     │        │
│  │    upsert(docs)              │        │
│  │    search(query, topK)       │        │
│  │    delete(ids)               │        │
│  │  }                           │        │
│  │                              │        │
│  │  구현체:                     │        │
│  │   ├── PlatformQdrant    ← 기본│       │
│  │   ├── CustomerQdrant    ← BYOC│       │
│  │   ├── CustomerMilvus        │        │
│  │   └── CustomerPgVector      │        │
│  └──────────────────────────────┘        │
│                                          │
│  ┌──────────────────────────────┐        │
│  │  interface AuditStore {      │        │
│  │    write(event)              │        │
│  │    query(filter) → events    │        │
│  │  }                           │        │
│  │                              │        │
│  │  구현체:                     │        │
│  │   ├── PlatformAuditLog  ← 기본│       │
│  │   ├── CustomerS3Export      │        │
│  │   └── CustomerSplunk        │        │
│  └──────────────────────────────┘        │
│                                          │
└──────────────────────────────────────────┘
```

### 7.4 고객별 구성 예시

프로젝트 설정에서 스토리지별로 배치를 선언한다.

```yaml
# 고객 A: 금융사 — 프롬프트/응답만 내부에
tenant: acme-finance
storage:
  model_weights:    { provider: platform }            # SaaS 기본
  vector_db:        { provider: platform }            # SaaS 기본
  prompt_response:  { provider: customer              # 고객 VPC
                      type: s3
                      endpoint: s3.acme-internal.com
                      bucket: ai-audit-logs }
  training_data:    { provider: platform }
  cache:            { provider: platform }
```

```yaml
# 고객 B: 제약사 — RAG와 학습 데이터 모두 내부에
tenant: pharma-corp
storage:
  model_weights:    { provider: platform }
  vector_db:        { provider: customer              # 고객 VPC
                      type: qdrant
                      endpoint: qdrant.pharma.internal:6334 }
  prompt_response:  { provider: customer
                      type: s3
                      endpoint: s3.pharma.internal }
  training_data:    { provider: customer              # 고객 VPC
                      type: s3
                      endpoint: s3.pharma.internal
                      bucket: clinical-training }
  cache:            { provider: platform }
```

```yaml
# 고객 C: 스타트업 — 전부 SaaS
tenant: startup-xyz
storage:
  model_weights:    { provider: platform }
  vector_db:        { provider: platform }
  prompt_response:  { provider: platform }
  training_data:    { provider: platform }
  cache:            { provider: platform }
```

### 7.5 설계 시 주의점

1. **Health Check 필수** — 고객 스토리지에 연결이 안 되면 추론 자체가 막힘. 연결 상태를 Control Plane에서 모니터링하고, 장애 시 빠르게 알림.
2. **성능 편차** — 고객 인프라의 스토리지 성능이 플랫폼 기본보다 느릴 수 있음. SLA를 "플랫폼 구간"과 "고객 구간"으로 분리해서 정의해야 함.
3. **스키마 마이그레이션** — 플랫폼 업데이트 시 고객 DB 스키마도 변경되어야 할 수 있음. 마이그레이션 도구를 제공하거나, 스키마 버전 호환성을 유지해야 함.
4. **암호화 키 관리** — 고객 스토리지라도 암호화가 필요. 고객의 KMS(Key Management Service)를 사용할 수 있는 인터페이스 필요.

---

## 8. 핵심 인프라 구성

### 8.1 고수준 아키텍처

```
Client
  │
  ▼
┌─────────────┐
│  API Gateway │ ← Auth, Rate Limit, Routing
└──────┬──────┘
       │
  ┌────▼────┐
  │ Request  │ ← 큐잉, 우선순위, 로드밸런싱
  │ Router   │
  └────┬────┘
       │
  ┌────▼──────────────────────┐
  │    Model Serving Cluster   │
  │ ┌───────┐ ┌───────┐      │
  │ │Model A│ │Model B│ ...  │ ← GPU 클러스터 (K8s + GPU Operator)
  │ └───────┘ └───────┘      │
  └────────────┬──────────────┘
               │
  ┌────────────▼──────────────┐
  │  Supporting Services       │
  │ • Model Registry           │
  │ • Vector DB (RAG)          │
  │ • Fine-tune Pipeline       │
  │ • Guardrails Engine        │
  │ • Token Metering / Billing │
  │ • Observability Stack      │
  └───────────────────────────┘
```

### 8.2 기술 스택

| 영역 | 선택지 |
|------|--------|
| **Infra/Orchestration** | Kubernetes + NVIDIA GPU Operator |
| **Inference Engine** | vLLM, TensorRT-LLM, Triton Inference Server |
| **API Gateway** | Kong, Envoy, 또는 자체 구현 |
| **Queue/Scheduling** | Kafka + 커스텀 스케줄러 |
| **Vector DB (RAG)** | Milvus, Qdrant, pgvector |
| **Model Registry** | MLflow, 자체 구현 |
| **Observability** | Prometheus + Grafana + OpenTelemetry |
| **Billing/Metering** | 자체 구현 (토큰 카운팅 미들웨어) |

### 8.3 설계 시 핵심 고려사항

1. **GPU 리소스 관리** — MIG(Multi-Instance GPU), 타임셰어링, 스팟 인스턴스 전략 필요
2. **Streaming 응답** — SSE 기반 토큰 스트리밍은 필수, 이에 맞는 프록시/게이트웨이 설계
3. **Cold Start 최소화** — 모델 로딩 시간이 수십 초~분 단위이므로 프리웜(pre-warm) 전략 필수
4. **토큰 과금 정확도** — tokenizer별로 카운트가 다르므로, 모델별 정확한 토큰 측정 로직 필요
5. **멀티 모델 버전 관리** — 같은 모델의 여러 버전을 동시에 서빙하는 blue-green/canary 전략
