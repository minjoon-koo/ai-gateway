# LiteLLM Proxy vs Mosaic AI Gateway 비교 분석

두 LLM Gateway 제품의 기능, 보안 프레임워크 대응, 장단점을 비교한다.

## 제품 개요

| 항목 | LiteLLM Proxy | Mosaic AI Gateway |
|------|--------------|-------------------|
| **개발사** | BerriAI (오픈소스 커뮤니티) | Databricks |
| **라이선스** | MIT (오픈소스) | 상용 (Databricks 플랫폼) |
| **배포 방식** | Self-hosted (Docker, pip) | Databricks 플랫폼 내 관리형 서비스 |
| **가격** | 무료 (인프라 비용만) | Databricks 요금 + 유료 기능별 과금 |
| **최초 출시** | 2023 | 2023 |
| **GitHub Stars** | 18k+ | - (비공개) |

---

## 기능 비교

### 1. 모델 접근 및 통합

| 기능 | LiteLLM | Mosaic AI GW | 비고 |
|------|:-------:|:------------:|------|
| OpenAI API 호환 | O | O | 둘 다 OpenAI 포맷 지원 |
| 멀티 프로바이더 (OpenAI, Anthropic 등) | O (100+) | O (주요 프로바이더) | LiteLLM이 지원 범위 넓음 |
| 자체 호스팅 모델 | O (Ollama, vLLM 등) | O (Foundation Model APIs) | 접근 방식 다름 |
| SQL 인터페이스 | X | O | Databricks SQL 통합 |
| SDK 제공 | OpenAI SDK 호환 | Databricks SDK | - |

### 2. 가드레일 (보안 필터)

| 가드레일 | LiteLLM | Mosaic AI GW | 비고 |
|----------|:-------:|:------------:|------|
| **Safety Filtering** (유해 콘텐츠) | O (LLM Guard, Llama Guard, Google Moderation) | O (Llama Guard 2-8B) | LiteLLM이 선택지 다양 |
| **PII Detection** (개인정보 탐지) | O (Presidio) | O (Presidio) | 동일 기술 기반 |
| **Prompt Injection 탐지** | O (Lakera, Aporia) | X (직접 지원 없음) | **LiteLLM 강점** |
| **Secret Detection** (비밀키 숨김) | O (hide_secrets) | X | LiteLLM만 지원 |
| **Valid Topics** (허용 주제 제한) | X (커스텀으로 구현 가능) | O (최대 50개) | **Mosaic 강점** |
| **Invalid Keywords** (금지 키워드) | X (커스텀으로 구현 가능) | O (최대 50개) | **Mosaic 강점** |
| **Custom Guardrail** | O (Python 클래스 확장) | O (Custom Guardrail 지원) | 둘 다 가능 |
| 가드레일 On/Off (요청별) | O (metadata로 제어) | O (엔드포인트/요청 레벨) | - |
| 가드레일 On/Off (API Key별) | O (permissions 설정) | X | LiteLLM만 지원 |
| 가드레일 실행 시점 | pre_call / post_call / during_call | 요청 전후 | LiteLLM이 세밀한 제어 |

### 3. 모니터링 및 거버넌스

| 기능 | LiteLLM | Mosaic AI GW | 비고 |
|------|:-------:|:------------:|------|
| 요청/응답 로깅 | O (Callback 기반) | O (Inference Table) | Mosaic이 체계적 |
| 사용량 추적 | O (기본) | O (Usage System Table) | **Mosaic 강점** |
| 비용 추적 | O (Budget 설정) | O (Unity Catalog 연계) | **Mosaic 강점** |
| 대시보드 | O (관리자 UI) | O (Lakehouse Dashboard) | Mosaic이 분석 기능 우수 |
| 감사 추적 (Audit) | 기본 | O (Unity Catalog) | **Mosaic 강점** |

### 4. 트래픽 관리

| 기능 | LiteLLM | Mosaic AI GW | 비고 |
|------|:-------:|:------------:|------|
| Rate Limiting | O | O | - |
| Load Balancing | O (라우터 기반) | O (Traffic Splitting) | - |
| Fallback (장애 대체) | O | O (External Model만) | - |
| A/B Testing | O (가중치 기반) | O (Traffic Splitting) | - |
| Retry / Timeout | O | 기본 | LiteLLM이 세밀한 설정 |

### 5. 운영 및 배포

| 기능 | LiteLLM | Mosaic AI GW | 비고 |
|------|:-------:|:------------:|------|
| Self-hosted | O | X (Databricks 전용) | **LiteLLM 강점** |
| Docker 지원 | O | X | - |
| 클라우드 독립성 | O (어디서든 실행) | X (Databricks 종속) | **LiteLLM 강점** |
| 관리 부담 | 높음 (직접 운영) | 낮음 (관리형 서비스) | **Mosaic 강점** |
| 확장성 | 직접 스케일링 | 자동 스케일링 | **Mosaic 강점** |

---

## 보안 프레임워크 대응 비교 (OWASP Top 10 for LLM 2025)

### OWASP 항목별 Gateway 레벨 대응 가능 여부

| OWASP 항목 | 위험 설명 | LiteLLM | Mosaic AI GW | 판정 |
|-----------|----------|:-------:|:------------:|:----:|
| **LLM01** Prompt Injection | 악의적 프롬프트로 LLM 조작 | **O** (Lakera, Aporia) | **△** (Safety로 부분 대응) | **LiteLLM 우위** |
| **LLM02** Sensitive Info Disclosure | 민감정보 노출 | **O** (Presidio + hide_secrets) | **O** (Presidio PII) | **LiteLLM 우위** (Secret 포함) |
| **LLM05** Improper Output Handling | 출력 검증 부재 | **O** (Content Moderation) | **O** (Safety Filter) | 동등 |
| **LLM06** Excessive Agency | 과도한 권한 부여 | **O** (API Key Permission) | **O** (Valid Topics, Keywords) | 동등 (접근법 다름) |
| **LLM07** System Prompt Leakage | 시스템 프롬프트 유출 | **O** (Custom Guardrail) | **△** (직접 지원 없음) | **LiteLLM 우위** |
| **LLM10** Unbounded Consumption | 과도한 리소스 소비 | **O** (Budget, Rate Limit) | **O** (Rate Limit, Usage Tracking) | **Mosaic 우위** (추적 우수) |

### NIST AI 600-1 대응 비교

| NIST 위험 | Gateway 대응 가능 여부 | LiteLLM | Mosaic AI GW | 비고 |
|-----------|:-------------------:|:-------:|:------------:|------|
| Data Privacy | O | **O** (PII, Secrets) | **O** (PII) | LiteLLM이 범위 넓음 |
| Information Security | O | **O** (Prompt Injection 탐지) | **△** | LiteLLM 우위 |
| Obscene Content | O | **O** (Moderation) | **O** (Safety) | 동등 |
| Information Integrity | 부분적 | △ | △ | 둘 다 제한적 |
| Value Alignment | 부분적 | △ (Custom) | **O** (Topics/Keywords) | Mosaic 우위 |

---

## 종합 장단점

### LiteLLM Proxy

#### 장점
1. **오픈소스 & 무료** - 라이선스 비용 없음, 자유로운 커스터마이징
2. **가드레일 종류 풍부** - Prompt Injection 전용 탐지(Lakera, Aporia), Secret Detection 등
3. **프로바이더 지원 100+** - 가장 넓은 LLM 프로바이더 호환성
4. **클라우드 독립** - 어떤 환경에서든 실행 가능 (온프레미스, AWS, Azure, GCP)
5. **세밀한 제어** - 가드레일 실행 시점(pre/post/during), API Key별 권한 등
6. **OWASP LLM01(Prompt Injection) 직접 대응** 가능

#### 단점
1. **직접 운영 부담** - 인프라, DB, 모니터링을 직접 관리해야 함
2. **엔터프라이즈 거버넌스 약함** - 감사 추적, 사용량 분석이 기본적
3. **UI/대시보드 기본 수준** - 분석 기능이 Databricks 대비 제한적
4. **스케일링 직접 해야 함** - 트래픽 증가 시 수동 대응 필요

### Mosaic AI Gateway

#### 장점
1. **관리형 서비스** - 인프라 관리 불필요, 자동 스케일링
2. **엔터프라이즈 거버넌스 최강** - Unity Catalog, Inference Table, Usage Tracking
3. **데이터 분석 통합** - Lakehouse Monitoring, Delta Table, SQL 분석
4. **UI 기반 설정** - 코드 없이 클릭만으로 가드레일 설정
5. **트래픽 관리** - Traffic Splitting, Fallback 기본 내장
6. **감사/컴플라이언스** - 모든 데이터가 Unity Catalog에 체계적 저장

#### 단점
1. **Databricks 종속** - Databricks 플랫폼 없이 사용 불가
2. **가드레일 종류 제한적** - Safety, PII, Topics, Keywords 4가지
3. **Prompt Injection 전용 탐지 없음** - OWASP LLM01 직접 대응 어려움
4. **Secret Detection 없음** - API Key/비밀번호 숨김 기능 없음
5. **비용 발생** - Databricks 플랫폼 비용 + 기능별 과금
6. **리전 제한** - 가드레일이 특정 리전에서만 동작
7. **Custom Model에 가드레일 미지원**

---

## 선택 가이드

| 상황 | 추천 제품 | 이유 |
|------|----------|------|
| 보안 가드레일 다양성이 중요 | **LiteLLM** | Prompt Injection, Secret Detection 등 풍부 |
| 이미 Databricks를 사용 중 | **Mosaic AI GW** | 플랫폼 통합 시너지 극대화 |
| 온프레미스/멀티 클라우드 환경 | **LiteLLM** | 클라우드 독립적 배포 |
| 엔터프라이즈 감사/컴플라이언스 중요 | **Mosaic AI GW** | Unity Catalog 기반 체계적 거버넌스 |
| 비용 최소화 | **LiteLLM** | 오픈소스 무료 |
| 운영 부담 최소화 | **Mosaic AI GW** | 관리형 서비스 |
| OWASP Top 10 전체 대응 필요 | **LiteLLM** | Gateway 레벨에서 더 많은 항목 대응 가능 |
| PoC / 빠른 테스트 | **LiteLLM** | 로컬에서 즉시 실행 가능 |

---

## 결론

- **보안 프레임워크 대응 관점**에서는 **LiteLLM이 우위**이다. OWASP Top 10 중 Gateway 레벨에서 대응 가능한 6개 항목 중 5개에 직접 대응할 수 있으며, 특히 Prompt Injection(LLM01) 전용 탐지는 LiteLLM만의 강점이다.

- **엔터프라이즈 거버넌스/운영 관점**에서는 **Mosaic AI Gateway가 우위**이다. 사용량 추적, 감사 로그, 데이터 분석이 Databricks 플랫폼과 완전히 통합되어 있어 대규모 조직에서의 관리 편의성이 뛰어나다.

- **이상적인 구성**은 두 제품의 장점을 조합하는 것이다. 예를 들어, Databricks 환경에서는 Mosaic AI GW를 기본으로 사용하되, Prompt Injection 탐지 등 부족한 가드레일은 LiteLLM이나 별도 보안 도구로 보완하는 방식이 가능하다.
