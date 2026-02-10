# AI Gateway

LiteLLM 기반의 LLM Gateway 구축 및 테스트 프로젝트

## 목적

- [LiteLLM](https://github.com/BerriAI/litellm) 오픈소스를 활용하여 LLM Gateway(Proxy)를 구성한다
- 다양한 LLM API(OpenAI, Azure, Anthropic 등)를 통합된 인터페이스로 관리하고 테스트한다

## 사전 요구 사항

| 항목 | 버전 | 비고 |
|------|------|------|
| Python | 3.12+ | `python --version` 으로 확인 |
| PostgreSQL | 16+ | `psql --version` 으로 확인 |
| pip | 최신 | Python 설치 시 포함 |

### Windows 설치 (winget)

```powershell
winget install --id Python.Python.3.12 -e
winget install --id PostgreSQL.PostgreSQL.16 -e
```

## 빠른 시작 (Quick Start)

### 1. 레포지토리 클론

```powershell
git clone https://github.com/minjoon-koo/ai-gateway.git
cd ai-gateway
```

### 2. Python 패키지 설치

```powershell
pip install "litellm[proxy]" prisma
```

### 3. 환경 변수 설정

`.env.example` 파일을 복사하여 `.env` 파일을 만들고 값을 수정합니다.

```powershell
copy .env.example .env
```

`.env` 파일을 열어 아래 값을 수정하세요:

```
LITELLM_MASTER_KEY=sk-your-master-key        # 관리자 UI 로그인 비밀번호
OPENAI_API_KEY=sk-your-openai-api-key         # OpenAI API Key
POSTGRES_PASSWORD=your-db-password            # PostgreSQL 설치 시 설정한 비밀번호
```

### 4. PostgreSQL 데이터베이스 생성

```powershell
# PostgreSQL 설치 시 설정한 비밀번호를 사용합니다
$env:PGPASSWORD = "your-db-password"
& "C:\Program Files\PostgreSQL\16\bin\psql.exe" -U postgres -c "CREATE DATABASE litellm;"
```

### 5. Prisma 클라이언트 생성

```powershell
# LiteLLM 내장 Prisma 스키마 경로를 찾아서 generate 실행
$schemaPath = python -c "import litellm, os; print(os.path.join(os.path.dirname(litellm.__file__), 'proxy', 'schema.prisma'))"
$env:DATABASE_URL = "postgresql://postgres:your-db-password@localhost:5432/litellm"
prisma generate --schema=$schemaPath
```

### 6. LiteLLM Proxy 서버 실행

```powershell
$env:PYTHONIOENCODING = "utf-8"
$env:LITELLM_MASTER_KEY = "sk-your-master-key"
$env:DATABASE_URL = "postgresql://postgres:your-db-password@localhost:5432/litellm"
chcp 65001
litellm --config ./litellm/config.yaml --port 4000
```

### 7. 관리자 UI 접속

브라우저에서 아래 주소로 접속합니다:

- **URL**: http://localhost:4000/ui
- **Username**: `admin`
- **Password**: `LITELLM_MASTER_KEY` 에 설정한 값

## 프로젝트 구조

```
ai-gateway/
├── docs/
│   ├── llm-security-frameworks.md    # LLM 보안 프레임워크 정리 (OWASP, NIST, MITRE, EU AI Act)
│   ├── mosaic-ai-gateway.md          # Mosaic AI Gateway(Databricks) 제품 분석
│   └── litellm-vs-mosaic-comparison.md  # LiteLLM vs Mosaic 비교 분석
├── litellm/
│   └── config.yaml          # LiteLLM 모델 설정 (모델 목록, API Key 매핑)
├── docker-compose.yml        # Docker 환경용 (가상화 지원 PC에서 사용)
├── .env.example              # 환경 변수 템플릿
├── .env                      # 실제 환경 변수 (git 제외)
├── .gitignore
└── README.md
```

## 설정 파일 설명

### `litellm/config.yaml`

LiteLLM Proxy에서 사용할 모델 목록을 정의합니다.

```yaml
model_list:
  - model_name: gpt-4o           # 호출 시 사용할 모델 이름
    litellm_params:
      model: openai/gpt-4o       # 실제 프로바이더/모델
      api_key: os.environ/OPENAI_API_KEY
```

새 모델을 추가하려면 `model_list`에 항목을 추가하면 됩니다.

## 트러블슈팅

### Windows 인코딩 오류 (`cp949`, `UnicodeEncodeError`)

LiteLLM 배너에 유니코드 특수문자가 포함되어 있어 Windows 기본 인코딩(cp949)에서 에러 발생:

```powershell
# 해결: UTF-8 인코딩 설정 후 실행
$env:PYTHONIOENCODING = "utf-8"
chcp 65001
```

### `Not connected to DB` 에러

관리자 UI 로그인 시 발생. PostgreSQL 연결이 필요합니다:

1. PostgreSQL이 실행 중인지 확인
2. `DATABASE_URL` 환경 변수가 올바른지 확인
3. `prisma generate`를 실행했는지 확인

### Docker `Virtualization support not detected`

PC에서 가상화를 지원하지 않거나 BIOS에서 비활성화된 경우:
- **해결 1**: BIOS에서 Intel VT-x / AMD-V 활성화
- **해결 2**: Docker 대신 pip으로 직접 설치 (이 문서의 Quick Start 참고)

## 재시작 가이드 (이어서 작업하기)

이미 한 번 환경 구성을 완료한 PC에서 다시 시작할 때는 아래 단계만 실행하면 됩니다.

### 1. PostgreSQL 실행 확인

PostgreSQL은 Windows 서비스로 자동 실행됩니다. 확인:

```powershell
$env:PGPASSWORD = "postgres"
& "C:\Program Files\PostgreSQL\16\bin\psql.exe" -U postgres -c "SELECT 1;"
```

### 2. LiteLLM Proxy 서버 실행

```powershell
cd c:\git\ai-gateway
$env:PYTHONIOENCODING = "utf-8"
$env:LITELLM_MASTER_KEY = "sk-litellm-master-key-1234"
$env:DATABASE_URL = "postgresql://postgres:postgres@localhost:5432/litellm"
chcp 65001
litellm --config ./litellm/config.yaml --port 4000
```

### 3. 관리자 UI 접속

- **URL**: http://localhost:4000/ui
- **Username**: `admin`
- **Password**: `sk-litellm-master-key-1234`

### 서버 종료

```powershell
# LiteLLM 실행 중인 터미널에서 Ctrl+C
# 또는 프로세스 강제 종료
Get-Process -Name "python*" | Stop-Process -Force
```

---

## 진행 상황

### Phase 1. 로컬 환경 구성 및 관리자 화면 확인

- [x] LiteLLM Proxy 로컬 환경 구성 (pip + PostgreSQL)
- [x] 기본 설정 파일(`config.yaml`) 작성
- [x] LiteLLM Proxy 서버 실행
- [x] 관리자 UI 대시보드 접속 확인
- [ ] LLM 모델 연동 테스트 (API 호출)

### Phase 2. 가드레일 테스트 (OWASP Top 10 기준)

> `docs/llm-security-frameworks.md` 참고

- [ ] LLM01 Prompt Injection 탐지 테스트 (`lakera_prompt_injection`)
- [ ] LLM02 PII 마스킹 테스트 (`presidio`)
- [ ] LLM02 Secret Detection 테스트 (`hide_secrets`)
- [ ] LLM10 Rate Limit / Budget 설정 테스트
- [ ] LLM05 Content Moderation 테스트

### Phase 3. (예정)

> Phase 2 완료 후 확장 계획 수립

## 문서 목록

| 문서 | 내용 |
|------|------|
| [LLM 보안 프레임워크](docs/llm-security-frameworks.md) | OWASP Top 10, NIST AI 600-1, MITRE ATLAS, EU AI Act 정리 |
| [Mosaic AI Gateway](docs/mosaic-ai-gateway.md) | Databricks Mosaic AI Gateway 제품 분석 |
| [LiteLLM vs Mosaic 비교](docs/litellm-vs-mosaic-comparison.md) | 두 제품의 기능/보안/장단점 비교 분석 |

## 기술 스택

| 구성 요소 | 기술 |
|-----------|------|
| LLM Gateway | [LiteLLM Proxy](https://docs.litellm.ai/) v1.81+ |
| Database | PostgreSQL 16 |
| Runtime | Python 3.12 |
| ORM | Prisma Client Python |
| 지원 LLM | OpenAI, Azure OpenAI, Anthropic 등 |

## 참고 자료

- [LiteLLM 공식 문서](https://docs.litellm.ai/)
- [LiteLLM GitHub](https://github.com/BerriAI/litellm)
- [LiteLLM Proxy 설정 가이드](https://docs.litellm.ai/docs/proxy/configs)
