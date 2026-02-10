# Mosaic AI Gateway (Databricks)

Databricks에서 제공하는 엔터프라이즈 AI Gateway 서비스 정리

## 개요

Mosaic AI Gateway는 Databricks 플랫폼에서 제공하는 **중앙 집중형 AI 트래픽 관리 서비스**이다.
생성형 AI 모델과 Model Serving 엔드포인트에 대한 거버넌스, 모니터링, 보안을 통합 제공한다.

- 공식 문서: https://docs.databricks.com/en/ai-gateway/index.html

## 핵심 기능

### 1. 모델 접근 통합

| 기능 | 설명 |
|------|------|
| 단일 인터페이스 | API, SDK, SQL을 통한 통합 접근 |
| 멀티 프로바이더 | OpenAI, Anthropic, Cohere, AWS Bedrock, Google Vertex AI 등 |
| External Models | 외부 LLM 모델을 Databricks 엔드포인트로 래핑 |
| Foundation Model APIs | Databricks 자체 호스팅 모델 (Pay-per-token / Provisioned Throughput) |

### 2. AI Guardrails (가드레일)

> **상태**: Public Preview

모델 서빙 엔드포인트 레벨에서 데이터 컴플라이언스를 강제하고 유해 콘텐츠를 차단한다.

| 가드레일 | 설명 | 기술 기반 |
|----------|------|----------|
| **Safety Filtering** | 폭력, 자해, 혐오 발언 등 유해 콘텐츠 차단 | Meta Llama Guard 2-8B |
| **PII Detection** | 신용카드 번호, 이메일, 전화번호, 계좌번호, SSN 탐지 | Microsoft Presidio |
| **Valid Topics** | 허용된 주제만 응답하도록 제한 (최대 50개, 각 100자) | 자체 구현 |
| **Invalid Keywords** | 특정 키워드 포함 시 차단 (최대 50개, 각 100자) | 자체 구현 |

#### 가드레일 제한사항

- 요청 배치 크기가 16을 초과할 수 없음
- Function Calling 사용 시 중간 요청/응답에는 가드레일 미적용 (최종 출력에만 적용)
- Text-to-Image 워크로드 미지원
- Custom Model Serving 엔드포인트에서는 가드레일 미지원
- Foundation Model APIs Pay-per-token 지원 리전에서만 사용 가능

### 3. 모니터링 및 로깅

| 기능 | 설명 | 과금 |
|------|------|------|
| **Usage Tracking** | 모든 요청의 사용자, 사용량, 메타데이터를 시스템 테이블에 로깅 | 유료 |
| **Payload Logging** | 입출력 원본, HTTP 상태 코드, 지연 시간을 Inference Table에 캡처 | 유료 |
| **Lakehouse Monitoring** | 시간 경과에 따른 모델 안전성 추적 분석 | - |

모든 데이터는 **Unity Catalog Delta Table**에 저장되어 검색, 시각화, 분석이 가능하다.

### 4. 트래픽 관리

| 기능 | 설명 | 과금 |
|------|------|------|
| **Permission & Rate Limiting** | 접근 권한 및 요청 속도 제한 | 무료 |
| **Traffic Splitting** | 모델 간 트래픽 분배 (A/B 테스트, 로드 밸런싱) | 무료 |
| **Fallbacks** | 장애 시 대체 모델로 자동 전환 | 무료 |

### 5. 엔드포인트 타입별 기능 지원

| 기능 | External Model | Foundation API (Provisioned) | Foundation API (Pay-per-token) | Mosaic AI Agents | Custom Model |
|------|:-:|:-:|:-:|:-:|:-:|
| Permission & Rate Limiting | O | O | O | X | O |
| Payload Logging | O | O | O | O | O |
| Usage Tracking | O | O | O | X | O |
| AI Guardrails | O | O | O | X | X |
| Fallbacks | O | X | X | X | X |
| Traffic Splitting | O | O | X | X | O |

## 아키텍처

```
[Client App] --> [Mosaic AI Gateway]
                      |
                      ├── AI Guardrails (Safety, PII, Topics, Keywords)
                      ├── Rate Limiting / Permission
                      ├── Traffic Splitting / Fallbacks
                      |
                      ├── [External Models] (OpenAI, Anthropic, ...)
                      ├── [Foundation Model APIs] (Databricks hosted)
                      └── [Custom Models]
                      |
                      ├── Inference Table (Unity Catalog)
                      └── Usage System Table (Unity Catalog)
```

## 과금 체계

- **무료**: Permission, Rate Limiting, Fallbacks, Traffic Splitting
- **유료**: Payload Logging, Usage Tracking
- **신규 기능**: 과금 대상이 될 수 있음

## 장점

1. **Databricks 플랫폼 완전 통합** - Unity Catalog, Delta Table, Lakehouse Monitoring
2. **엔터프라이즈 거버넌스** - 감사 추적, 사용량 분석, 비용 관리
3. **UI 기반 설정** - 코드 없이 클릭만으로 가드레일 설정 가능
4. **트래픽 관리** - A/B 테스트, Fallback, 로드 밸런싱 기본 내장

## 한계

1. **Databricks 플랫폼 종속** - Databricks 워크스페이스 필수
2. **가드레일 종류 제한** - 4가지 (Safety, PII, Topics, Keywords)
3. **Prompt Injection 전용 탐지 없음** - Safety Filter로 부분 대응
4. **리전 제한** - 가드레일이 특정 AWS/Azure 리전에서만 동작
5. **Custom Model에 가드레일 미지원**

## 참고 자료

- [공식 문서](https://docs.databricks.com/en/ai-gateway/index.html)
- [가드레일 설정 가이드](https://docs.databricks.com/en/ai-gateway/configure-ai-gateway-endpoints)
- [블로그: Advanced Security and Governance](https://www.databricks.com/blog/new-updates-mosaic-ai-gateway-bring-security-and-governance-genai-models)
- [AI Gateway Dashboard (JSON)](https://docs.databricks.com/aws/en/assets/files/ai-gateway-dashboard.lvdash-b53c450b490f540340971e4e14960781.json)
