# LLM Security Frameworks & Guardrail Standards

LLM Gateway 운영 시 참고해야 할 권위 있는 보안 프레임워크 및 기준 정리

## 1. OWASP Top 10 for LLM Applications (2025)

가장 실무적이고 직접적인 LLM 보안 기준. 600명 이상의 전문가가 참여하여 작성.

| 순위 | 위험 항목 | 설명 |
|------|-----------|------|
| **LLM01** | Prompt Injection | 악의적 프롬프트로 LLM 동작 조작 |
| **LLM02** | Sensitive Information Disclosure | LLM 응답에서 민감정보 노출 |
| **LLM03** | Supply Chain | 모델/플러그인/데이터의 공급망 취약점 |
| **LLM04** | Data and Model Poisoning | 학습 데이터/모델 오염 공격 |
| **LLM05** | Improper Output Handling | LLM 출력의 검증/새니타이징 부재 |
| **LLM06** | Excessive Agency | LLM에 과도한 권한/기능 부여 |
| **LLM07** | System Prompt Leakage | 시스템 프롬프트 유출 |
| **LLM08** | Vector and Embedding Weaknesses | RAG/임베딩 시스템 취약점 |
| **LLM09** | Misinformation | LLM의 허위 정보 생성 (할루시네이션) |
| **LLM10** | Unbounded Consumption | 과도한 리소스/비용 소비 (DoS) |

### 참고 링크

- 공식 문서: https://genai.owasp.org/llm-top-10/
- 한국어 번역: https://genai.owasp.org/resource/llm-애플리케이션을-위한-owasp-top-10-2025/
- 전체 PDF 다운로드: https://genai.owasp.org/resource/owasp-top-10-for-llm-applications-2025/

---

## 2. NIST AI 600-1 (GenAI Risk Management Profile)

미국 국립표준기술연구소(NIST)에서 2024년 7월 발표. AI RMF 1.0의 GenAI 특화 보충 문서.

### 12가지 GenAI 고유 위험

| # | 위험 항목 | 설명 |
|---|-----------|------|
| 1 | CBRN Information | 화학/생물/방사능/핵 관련 위험 정보 생성 |
| 2 | Confabulation | 사실이 아닌 정보를 사실처럼 생성 (할루시네이션) |
| 3 | Data Privacy | 학습 데이터의 개인정보 노출 위험 |
| 4 | Environmental | AI 학습/운영의 환경적 영향 |
| 5 | Harmful Bias | 유해한 편향 및 동질화 |
| 6 | Human-AI Configuration | 인간-AI 상호작용 설정의 위험 |
| 7 | Information Integrity | 정보 무결성 훼손 (딥페이크 등) |
| 8 | Information Security | 정보보안 위협 (프롬프트 인젝션 등) |
| 9 | Intellectual Property | 지적재산권 침해 위험 |
| 10 | Obscene Content | 부적절/유해 콘텐츠 생성 |
| 11 | Value Alignment | AI의 가치 정렬 문제 |
| 12 | Supply Chain | 모델/데이터 공급망 리스크 |

### 참고 링크

- 공식 문서 (PDF): https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf
- NIST AI RMF 홈: https://nist.gov/itl/ai-risk-management-framework

---

## 3. MITRE ATLAS

MITRE ATT&CK의 AI 버전. AI 시스템에 대한 **실제 공격 사례**를 기반으로 전술/기법을 분류.

### 주요 특징

- 실제 발생한 AI 공격 사례를 체계적으로 문서화
- STIX 표준을 활용한 위협 정보 공유
- 150개 이상의 조직이 활용 중

### 실제 공격 사례

| 공격명 | 설명 |
|--------|------|
| **ShadowRay** | Ray Jobs API의 기본 설정 취약점을 악용하여 토큰, PII, 비밀번호, SSH 키 탈취 |
| **Morris II Worm** | RAG 이메일 수집을 통한 악의적 프롬프트 주입, 사용자 개입 없이 자동 전파 |
| **Face Recognition Attack** | ML 기반 얼굴 인식 시스템을 공격하여 세금 시스템에 부정 접근 |

### 참고 링크

- 공식 사이트: https://atlas.mitre.org/
- GitHub: https://github.com/mitre-atlas

---

## 4. EU AI Act

유럽연합의 AI 규제법. 고위험 AI 시스템에 대해 **법적 구속력**이 있는 요구사항.

### 고위험 AI 시스템 요구사항

| 조항 | 요구사항 | 설명 |
|------|----------|------|
| Article 9 | 리스크 관리 체계 | 잠재적 위해 식별 및 대응 시스템 구축 |
| Article 10 | 데이터 거버넌스 | 데이터 수집/처리/관리 품질 및 보안 보장 |
| Article 11 | 기술 문서화 | 시스템의 포괄적 기술 문서 유지 |
| Article 12 | 기록 보관 | 자동 생성 로그를 통한 책임 추적 |
| Article 13 | 투명성 | 시스템 능력과 한계에 대한 명확한 정보 제공 |
| Article 14 | 인간 감독 | 인간이 모니터링하고 개입할 수 있는 메커니즘 보장 |
| Article 15 | 정확성/견고성/사이버보안 | 보안 표준 충족 |
| Article 17 | 품질 관리 체계 | AI 시스템 전체 수명 주기에 걸친 품질 관리 |

### 참고 링크

- 공식 문서: https://artificialintelligenceact.eu/
- 고위험 AI 요구사항: https://artificialintelligenceact.eu/section/3-2/

---

## LiteLLM Gateway에서 테스트 가능한 항목 매핑

OWASP Top 10 기준으로, LiteLLM 가드레일로 대응 가능한 항목:

| 우선순위 | OWASP 항목 | 테스트 내용 | LiteLLM 가드레일 | 난이도 |
|----------|-----------|------------|------------------|--------|
| 1 | LLM01 Prompt Injection | 시스템 프롬프트 탈취 시도 차단 | `lakera_prompt_injection` | 중 |
| 2 | LLM02 Sensitive Info | 개인정보(PII) 자동 마스킹 | `presidio` | 하 |
| 3 | LLM02 Sensitive Info | API Key/비밀번호 숨김 | `hide_secrets` | 하 |
| 4 | LLM10 Unbounded Consumption | 요청 Rate Limit / 예산 제한 | Budget & Rate Limit | 하 |
| 5 | LLM05 Improper Output | 유해 콘텐츠 필터링 | Content Moderation | 중 |
| 6 | LLM07 System Prompt Leakage | 시스템 프롬프트 보호 | Custom Guardrail | 상 |
| 7 | LLM06 Excessive Agency | 기능/권한 제한 | API Key Permission | 중 |

### Gateway 레벨 vs 모델 레벨

- **Gateway에서 대응 가능** (가드레일): LLM01, LLM02, LLM05, LLM07, LLM10
- **모델/인프라 레벨 대응 필요**: LLM03, LLM04, LLM08, LLM09
- **아키텍처 설계 레벨**: LLM06

---

## 프레임워크 비교 요약

| 프레임워크 | 발행 기관 | 성격 | 법적 구속력 | LLM 특화 |
|-----------|----------|------|-----------|---------|
| OWASP Top 10 for LLM | OWASP Foundation | 실무 가이드 | 없음 (권고) | O |
| NIST AI 600-1 | 미국 NIST | 리스크 관리 프레임워크 | 없음 (자발적) | O |
| MITRE ATLAS | MITRE Corporation | 위협 지식 베이스 | 없음 (참고) | O |
| EU AI Act | 유럽연합 | 법률/규제 | **있음** (EU 내) | 부분적 |
