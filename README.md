# 🧠 LLM Wiki — 옵시디언 + Claude Code 개인 지식 위키 템플릿

> 📖 **처음이세요?** → [**사용법 가이드**](https://hgyum8614-rgb.github.io/llm-wiki-template/) 부터 보세요.

> 자료를 던지면 LLM이 **읽고·요약하고·연결해서** 살아있는 위키로 키워주는 개인 지식관리 시스템.
> Andrej Karpathy의 [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 아이디어를 옵시디언 + Claude Code로 한국어 인스턴스화한 템플릿입니다.

---

## 한눈에

- **원본/** 에 자료를 넣고 (웹 클리퍼, 회의록, 메모...)
- Claude에게 **"ingest 해줘"** 라고 하면
- **위키/** 에 요약·개념·인물 페이지가 생기고, 서로 `[[위키링크]]`로 연결되며, MOC·색인이 자동 갱신됩니다.
- 나중에 **질문**하면 위키 전체를 종합해 인용과 함께 답합니다.

RAG와 다른 점: 매번 원본을 재검색하는 게 아니라 **지식이 위키에 누적**됩니다. 자료가 쌓일수록 위키가 똑똑해집니다.

## 무엇이 들어있나

```
Claude.md            # 🧠 핵심: 볼트 운영 스키마 (Claude가 따르는 규칙)
README.md            # 이 파일
색인.md / 기록.md     # 카탈로그 + 작업 로그
원본/ 위키/ MOC/      # 3-Layer 구조 (빈 골격)
.claude/skills/      # 7개 작업 skill
```

### 7개 skill

| Skill | 트리거 | 하는 일 |
|---|---|---|
| `ingest` | "ingest 해줘" | 자료 1건 → 요약 + 개념·인물 페이지 + MOC·색인 갱신 |
| `tag` | "태그 정리" | 원본 frontmatter에 태그 자동 부여 |
| `translate` | "번역해줘" | 외국어 자료 → 한국어 번역본 (원문 병기) |
| `lint` | "건강검진" | 깨진 링크·고아 페이지·frontmatter 누락 점검·보수 |
| `ingest-meeting` | "회의록 ingest" | 회의 전사본 → Summary/Issues/Action Items 3섹션 |
| `weekly-review` | "/weekly-review" | 최근 N주 회의 → 반복 주제·이월 액션·신규 키워드 |
| `fetch-meetings` ⚙️ | "회의록 가져와줘" | Gmail 회의록 라벨 → 원본/회의/ 자동 수집 (설정 필요) |

---

## 시작하기 (5분)

### 필요한 것
- [옵시디언](https://obsidian.md/) (무료)
- [Claude Code](https://claude.com/claude-code) (CLI / 데스크톱 / IDE 확장)

### 셋업
1. **이 템플릿을 받기**
   - GitHub에서 `Use this template` → 본인 repo 생성, 또는 그냥 다운로드/clone.
   ```bash
   git clone {이-repo-주소} my-wiki
   ```
2. **옵시디언에서 열기** — `Open folder as vault` → `my-wiki` 폴더 선택.
3. **Claude Code를 이 폴더에서 실행** — `Claude.md`를 자동으로 읽습니다.
4. **Claude에게 "세팅" 이라고 말하기** 🆕 — 질문 몇 개로 프로필·관심 주제(MOC)를 **같이 채워주고**, 첫 자료까지 함께 정리해줍니다. (혼자 하고 싶으면 4·5번을 직접: `Claude.md` §1 프로필 채우기 → 자료를 `원본/아티클/`에 넣고 "ingest 해줘")
5. **끝!** — 이제 자료를 `원본/`에 넣고 "ingest 해줘"만 반복하면 위키가 자랍니다.

### 권장 옵시디언 플러그인
- **Dataview** — frontmatter 기반 동적 쿼리 (미태깅·미완료 task 자동 추적). `Claude.md` §4.1에 쿼리 예시.
- **Tasks** — 회의록 Action Items 통합 관리.
- **Web Clipper** (브라우저 확장) — 웹 글을 마크다운으로 `원본/`에 바로 저장.

---

## 커스터마이즈 포인트

| 항목 | 위치 | 할 일 |
|---|---|---|
| **프로필** | `Claude.md` §1 | 본인 정보로 채우기 (필수) |
| **MOC** | `MOC/` | 본인 관심 주제로 추가·교체 |
| **Gmail 수집** | `.claude/skills/fetch-meetings/SKILL.md` | 쓸 거면 라벨 ID 설정, 안 쓰면 무시 |
| **디렉터리 한글명** | 전체 | 영문을 원하면 구조·skill 경로 일괄 변경 |

---

## 핵심 원칙 (Claude가 지키는 규칙)

- **원본/ 본문은 절대 수정 안 함** — 원본은 불변. Claude는 위키만 씁니다.
- **모든 위키 페이지는 `[[위키링크]]`로 연결** — 그래프 뷰로 지식 지도를 봅니다.
- **자동 삭제 없음** — lint도 삭제는 사용자에게 물어봅니다.
- **추측 금지** — 회의록 담당자·마감일이 불명확하면 `(미정)`.

전체 규칙은 [`Claude.md`](Claude.md) 참고.

---

## 크레딧 & 라이선스
- **만든 사람:** 김환준 ([@hgyum](https://instagram.com/hgyum)) · **홀리몰리 스터디**
- 패턴 원안: [Andrej Karpathy — LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- 이 템플릿: 자유롭게 쓰고 고치세요 (MIT). `원본/`·`위키/`에 본인 데이터를 채우면 그건 당연히 본인 것입니다.

> 💡 **공유 시 주의:** 본인 위키를 다시 공유할 땐 `원본/`·`위키/`·`색인`·`기록`의 **실제 콘텐츠를 반드시 비우세요** (개인·기밀 데이터 포함). 공유 대상은 "시스템(스키마+skill)"이지 "내 데이터"가 아닙니다.
