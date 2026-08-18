# Slide Master — SKILL.md

> **프로젝트 개요**: AI 코딩 에이전트 (Claude Code, Codex 등) 안에서 동작하는 PPT 생성 워크플로우 스킬 패키지입니다. 문서나 주제 한 줄을 입력하면 PowerPoint 에서 요소 하나하나 클릭해서 고칠 수 있는 네이티브 `.pptx` 를 출력합니다.

---

## 🎯 핵심 철학

**"PowerPoint 에서 열어서 고칠 수 없으면 PPT 가 아니다"**

- **네이티브 편집형 결과물**: 도형·텍스트·차트가 이미지가 아니라 진짜 PowerPoint 개체 (DrawingML) 로 생성됩니다.
- **로컬 처리**: AI 모델과의 통신을 빼면 전 과정이 내 컴퓨터에서 실행됩니다.
- **투명한 비용**: 도구 자체는 무료이며, 드는 건 연결한 AI 모델 사용료뿐입니다.

---

## 📦 주요 스킬 (Skills)

### 1. `ppt-master` (메인 SVG 파이프라인)
- **위치**: `.claude/skills/ppt-master/SKILL.md`
- **용도**: 새 덱 생성, PPTX 재구조화, SVG 기반 슬라이드 제작
- **파이프라인**: 
  ```
  원본 문서 → 프로젝트 생성 → [템플릿] → Strategist 전략 확인 → [이미지 생성] 
  → Executor SVG 작성 + 라이브 프리뷰 → 품질 검사 → 후처리 → PPTX 내보내기
  ```
- **특징**: 
  - Pretendard 폰트 고정 (한글 지원)
  - 브라우저 라이브 프리뷰로 실시간 확인 가능
  - 자동 품질 게이트 (겹침·넘침·줄바꿈 검출)

### 2. `ppt-template-fill` (템플릿 채우기)
- **위치**: `.claude/skills/ppt-template-fill/SKILL.md`
- **용도**: 기존 PPTX 템플릿에 새 내용 채우기
- **특징**: 
  - 원본 디자인 그대로 유지
  - SVG 변환 없이 직접 OOXML 패치
  - OfficeCLI 검증 루프 내장

### 3. `native-enhance-pptx` (PPTX 네이티브 강화)
- **위치**: `.claude/skills/native-enhance-pptx/SKILL.md`
- **용도**: 완성된 PPTX 에 발표자 노트·음성 나레이션·타이밍·전환 효과 추가
- **특징**: 
  - visible content/layout 안정성 유지
  - 직접 OOXML 수정

### 4. `codex-image` (AI 이미지 생성)
- **위치**: `.claude/skills/codex-image/SKILL.md`
- **용도**: Codex CLI 의 내장 image_gen 도구로 이미지 생성
- **특징**: 
  - OAuth 인증 (API 키 불필요)
  - gpt-image-2 모델 사용

### 5. `diagram-design` (다이어그램 설계)
- **위치**: `.claude/skills/diagram-design/SKILL.md`
- **용도**: 14 가지 다이어그램 유형 (아키텍처, 플로우차트, 시퀀스 등) 설계 참조
- **특징**: 
  - ppt-master Executor 가 SVG 페이지 작성 시 참조
  - 4px 그리드, 복잡도 예산 등 디자인 규칙 포함

---

## 🔄 워크플로우 라우팅

사용자 요청에 따라 자동으로 적절한 스킬이 선택됩니다:

| 사용자 의도 | 선택되는 스킬/워크플로우 |
|---|---|
| 자료로 새 덱 만들기 | `ppt-master` 메인 파이프라인 |
| 주제만 있고 자료가 없음 | `topic-research` → 메인 파이프라인 |
| 기존 PPTX 템플릿에 내용 채우기 | `ppt-template-fill` |
| 기존 PPT 를 페이지 그대로 예쁘게 | `beautify-pptx` |
| 완성 덱에 노트·나레이션·전환 추가 | `native-enhance-pptx` |
| PPTX/디자인을 재사용 템플릿으로 | `create-template` |
| 내보낸 PPTX 품질 점검 | `verify-pptx-export` |

라우팅 규칙: `.claude/skills/ppt-master/workflows/routing.md`

---

## 🛠️ 기술 스택

| 구성 요소 | 설명 |
|---|---|
| **Python 3.10+** | 변환·검사·후처리 스크립트 전부 |
| **자체 SVG → DrawingML 변환기** | 래스터화 없이 네이티브 PPTX 생성 |
| **Pretendard** | 전 덱 고정 폰트 (SIL OFL), 저장소에 번들 |
| **Playwright + Chromium** | 지오메트리 게이트의 픽셀 확인·시각 검토용 렌더링 (선택) |
| **OfficeCLI 1.0.135** | 수출 PPTX 스키마 검증·넘침 검출·렌더 확인 (선택) |
| **Tabler / Phosphor / Simple Icons** | 내장 아이콘 라이브러리 |

---

## 📁 폴더 구조

```
/workspace
├── .claude/skills/          # AI 스킬 디렉토리
│   ├── ppt-master/          # 메인 PPT 생성 스킬
│   │   ├── SKILL.md         # 메인 워크플로우 규칙
│   │   ├── workflows/       # 독립 워크플로우들
│   │   ├── references/      # 역할 정의 및 기술 명세
│   │   ├── scripts/         # 변환·검사 도구 스크립트
│   │   └── templates/       # 레이아웃·브랜드·아이콘
│   ├── ppt-template-fill/   # 템플릿 채우기 스킬
│   ├── native-enhance-pptx/ # PPTX 강화 스킬
│   ├── codex-image/         # 이미지 생성 스킬
│   └── diagram-design/      # 다이어그램 설계 스킬
├── .codex/skills/           # Codex 용 스킵 (자동 생성)
├── docs/                    # 사용자 문서
│   ├── getting-started.md   # 시작 가이드
│   ├── faq.md               # 자주 묻는 질문
│   ├── technical-design.md  # 기술 설계
│   └── templates-guide.md   # 템플릿 가이드
├── projects/                # 사용자 작업 공간
├── CLAUDE.md                # Claude Code 진입점
├── AGENTS.md                # Codex 용 실행 규칙
├── README.md                # 프로젝트 소개
└── requirements.txt         # Python 의존성
```

---

## 🚀 빠른 시작

### 1. 설치

```bash
# Python 3.10+ 설치 (Add to PATH 체크)
# 저장소 클론
git clone https://github.com/byungjunjang/slide-master.git
cd slide-master

# 의존성 설치
pip install -r requirements.txt

# (선택) AI 이미지 생성용 Codex CLI
npm install -g @openai/codex
codex login

# (선택) PPTX 검증용 OfficeCLI
npm install -g @officecli/officecli@1.0.135
```

### 2. 사용 예시

Claude Code 또는 Codex 에서 다음처럼 요청:

```
"projects/에 넣어둔 3 분기 보고서 PDF 로 임원 보고용 PPT 만들어줘"
```

↓ (방향/디자인 확인 후 자동 진행)

```
projects/<프로젝트>/exports/<제목>_ver1.pptx    ← PowerPoint 에서 바로 열어 편집
projects/<프로젝트>/svg_final/                  ← 브라우저로 보는 페이지별 미리보기
```

---

## ⚙️ 실행 규칙 (Global Execution Discipline)

1. **직렬 실행**: 단계는 순서대로 실행되며, 각 단계의 출력이 다음 단계의 입력
2. **BLOCKING = 완전 정지**: ⛔ BLOCKING 단계는 사용자의 명시적 응답 필요
3. **단계 간 번들링 금지**: 단계를 건너뛰거나 합치지 않음
4. **게이트 확인**: 각 단계 시작 전 필수 조건 (🚧 GATE) 검증
5. **추측 실행 금지**: 다음 단계를 미리 준비하지 않음
6. **SVG 는 손으로 작성**: 스크립트 일괄 생성 금지, 메인 에이전트가 직접 작성
7. **순차 페이지 생성**: SVG 페이지는 한 장씩 순차적으로 작성
8. **spec_lock.md 재읽기**: 4 페이지 블록마다 설정 파일 재확인

---

## 📝 라이선스

- **MIT License** (LICENSE)
- 이 저장소는 [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) 의 포크입니다.
- 폰트 (Pretendard): SIL OFL
- 아이콘: 각 라이브러리 라이선스 준수

---

## 🔗 관련 문서

| 문서 | 내용 |
|---|---|
| [Getting Started](docs/getting-started.md) | 첫 덱 만들기 3 단계, 템플릿·프리뷰·애니메이션·나레이션 사용법 |
| [FAQ](docs/faq.md) | 모델 선택, 비용, 레이아웃 문제 해결 |
| [Technical Design](docs/technical-design.md) | 아키텍처, 왜 SVG 를 거치는가 |
| [Templates Guide](docs/templates-guide.md) | 브랜드/레이아웃/덱 템플릿 만들고 쓰기 |
| [Audio Narration](docs/audio-narration.md) | 음성 나레이션·자동 넘김 덱 만들기 |
| [SKILL.md](.claude/skills/ppt-master/SKILL.md) | 핵심 워크플로우 규칙 (AI 가 따르는 절차 원문) |

---

## 💡 주요 사용 패턴

### A. 보고서 PDF → 임원 보고 덱
```
projects/q3/sources/실적보고.pdf 로 10 페이지 내외 임원 보고 PPT 만들어줘.
핵심 KPI 강조하고, 톤은 절제된 컨설팅 스타일로.
```

### B. 주제 한 줄 → 리서치 + 강의 덱
```
"RAG 가 뭔지 비개발자에게 설명하는 PPT" 만들어줘. 자료는 네가 조사해서.
```

### C. 회사 표준 템플릿 + 새 내용
```
sources/회사표준템플릿.pptx 디자인 그대로 쓰고,
아래 붙여넣는 기획안 내용으로 채워줘. 안 맞는 페이지는 빼도 돼.
```

### D. 만든 덱 다듬기 → 재수출 → 검증
```
(라이브 프리뷰에서 3 페이지에 "간격 넓혀줘" 주석 남긴 뒤)
주석 반영해서 다시 내보내고, 수출본 검증까지 돌려줘.
```

---

**마지막 업데이트**: 2025 년
**버전**: Slide Master (장피엠 커스터마이즈 워크스페이스)
