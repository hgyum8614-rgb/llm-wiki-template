---
name: tag
description: Use when user wants to add or organize tags on raw source files in 원본/ — typical phrases include "태그 붙여줘", "태그 정리", "원본 파일 분류해줘", "tag 해줘", "쌓인 자료들 정리해줘", "위키 승격해줘", or when many unclassified clippings have piled up under 원본/.
---

# Tag — 원본 파일 태그 부여 (위키 승격)

## 개요
원본 폴더(`원본/`)에 쌓인 웹 클리핑·복사붙여넣기 파일들에 frontmatter `tags`를 부여한다. **"위키 승격"의 의미:** 원본을 위키 페이지로 옮기는 것이 아니라, 태그를 통해 원본이 옵시디언 #태그 사이드바·Dataview·검색의 탐색 그래프에 통합되는 것. ingest와 **독립적인 경량 작업**.

> 권위 있는 출처: 볼트 루트의 `Claude.md`. 충돌 시 `Claude.md`를 따른다.

## 절대 가드레일

1. **원본 파일 시스템 절대 불변**
   - 본문 텍스트 수정 금지
   - 파일 **이동·이름변경·삭제 금지** (분류가 잘못된 자리에 있어 보여도 그대로 둠 — 사용자가 직접 옮긴다)
   - frontmatter의 ingest 필드(`ingested`, `ingested_at`, `ingest_summary`)는 건드리지 않음
   - 유일하게 허용된 변경: frontmatter의 `tags` 필드 추가·확장
2. **기존 `tags` 필드 보존** — Edit으로 **추가만**. `replace_all` 또는 전체 덮어쓰기 금지. Web Clipper가 넣은 `#clippings`도 보존.
3. **기존 태그 우선 재사용** — 새 태그를 만들기 전 반드시 볼트 활성 태그 카탈로그를 수집(절차 1번). 의미가 비슷한 태그가 있으면 그것을 사용 (예: `#influencer` 있으면 `#인플루언서` 새로 만들지 말 것).
4. **신규 태그 자율 도입 허용** — Claude는 카탈로그에 없는 새 태그를 사용자 사전 확인 없이 도입할 수 있다. 단 다음 책임은 유지:
   - 가드레일 #3 우선 적용 — 카탈로그를 먼저 확인하고 **의미가 비슷한 태그가 있으면 반드시 그것을 재사용** (예: 카탈로그에 `#influencer-marketing`이 있으면 `#influencer`·`#marketing-influencer` 같은 변형을 새로 만들지 말 것)
   - 형식 규칙 준수 (kebab-case 영문 기본, 한국 고유명사만 한국어)
   - 작업 완료 보고에 **신규 도입한 태그 목록을 반드시 명시** (투명성 — 사용자가 사후에 카탈로그 변화를 한눈에 확인 가능)
5. **본문 읽기 필수** — 파일명만으로 태그 결정 금지. 최소 frontmatter + 본문 앞 50줄 + 헤더 구조를 읽고 판단.
6. **한 파일당 3~7개 권장, 10개 초과 금지** — 노이즈 방지.

## 태그 형식 규칙 (이 볼트)

- **kebab-case 영문** 기본 (현재 카탈로그가 그렇게 정착됨: `knowledge-management`, `my-brand`, `wiki-pattern` 등)
- **한국어 태그는 다음 경우에만:** 한국 고유명사 (예: `#내브랜드`, `#샤오홍슈`는 한자/한글이 자연스러움) 또는 사용자가 명시적으로 한국어를 원할 때
- 공백 금지, 단일 단어 또는 kebab-case (예: `#influencer-marketing` ✅ / `#influencer marketing` ❌)
- 영문/한글 의미 중복 태그 만들기 금지 (`#marketing` + `#마케팅` ❌)

## 절차

### A. 단일 파일 태깅
1. **카탈로그 수집** — 볼트의 활성 태그 목록을 grep:
   ```bash
   python3 -c "
   import re, glob
   tags = {}
   for f in glob.glob('**/*.md', recursive=True):
       if '.obsidian' in f: continue
       try: txt = open(f, encoding='utf-8').read()
       except: continue
       m = re.match(r'---\n(.*?)\n---', txt, re.S)
       if not m: continue
       tm = re.search(r'^tags:\s*\[([^\]]*)\]|^tags:\s*\n((?:\s*-\s*.*\n?)+)', m.group(1), re.M)
       if tm:
           raw = tm.group(1) or tm.group(2) or ''
           for t in re.findall(r'[\w\-가-힣]+', raw):
               tags[t] = tags.get(t, 0) + 1
   for t, c in sorted(tags.items(), key=lambda x: -x[1]): print(f'{c:3d}× {t}')
   "
   ```
2. **파일 읽기 + 언어 감지** — 대상 파일 frontmatter + 본문 앞 50~100줄. 본문 첫 200자에서 한글 비율 30% 미만이면 **외국어 자료 → translate 절차를 먼저 수행해 번역본 확보** (원본 frontmatter `translation` 마크 확인 후 없으면 생성). 정확한 주제 파악·태깅을 위해 번역본 참조.
3. **태그 결정·부여** — 3~7개. 카탈로그에 있는 것 ✅, 신규는 🆕로 표시. **신규는 사용자 사전 동의 없이 자율 도입 가능** (가드레일 #4 — 의미 중복 회피 책임).
4. **frontmatter Edit** — 기존 `tags` 필드 보존하면서 새 태그 추가. 필드가 아예 없으면 신설.
5. **결과 보고** — 부여한 태그 목록과 그중 신규 태그(🆕)를 사용자에게 명시.

### B. 배치 태깅 (여러 파일)
1. **카탈로그 1회 수집** (A1과 동일).
2. **대상 파일 목록 확정.** 사용자가 폴더 지정(예: "원본/아티클/ 전체") 또는 미태깅 파일 자동 식별:
   ```bash
   for f in $(find 원본 -name "*.md" -not -name "README.md"); do
     if ! grep -q "^tags:" "$f"; then echo "  • $f"; fi
   done
   ```
3. **파일이 10개 초과면 5개씩 끊어 진행률 보고** — 한 번에 30개를 무중단으로 일괄 처리 금지 (오작동 시 복구 범위 제한). 5개 처리 후 진행률·신규 태그 보고 → 다음 5개 진행. 사용자가 중간에 멈춰달라고 하면 즉시 중단.
4. **각 파일에 대해 A2~A5 반복.** 카탈로그 확인은 1회만. 신규 태그는 자율 도입 가능하며 한 번 도입한 신규 태그는 같은 batch의 후속 파일에서 "기존 태그"로 즉시 재사용 (의미 중복 방지).
5. **진행률·신규 태그 보고** — 예: "12/12 완료. 신규 태그 3건 도입(`#xxx`, `#yyy`, `#zzz`)." 사용자가 신규를 사후에 한눈에 검토 가능.

## 태그 카테고리 가이드 (이 볼트 도메인)

| 카테고리 | 예시 태그 | 비고 |
|---|---|---|
| 주제 영역 | `#work`, `#ai`, `#vibecoding`, `#knowledge-management`, `#content-marketing` | 상위 도메인 |
| 회사·브랜드 | `#내브랜드`, `#my-brand` | 둘 중 카탈로그에 정착된 것 선택 |
| 권역·국가 | `#china`, `#japan`, `#taiwan`, `#hongkong` | 아시아권 인플루언서 마케팅 |
| 플랫폼 | `#xiaohongshu` (`#샤오홍슈`), `#weibo`, `#douyin`, `#instagram`, `#youtube` | 채널별 |
| 자료 형식 | `#clippings`(Web Clipper 기본), `#video`, `#social`, `#meeting`, `#paper` | 자료 출처 형식 |
| 콘텐츠 의도 | `#reference`, `#inspiration`, `#case-study`, `#tutorial` | 무엇 때문에 저장했나 |
| 상태 | frontmatter `ingested` 활용 | 별도 상태 태그 불필요 |

## 자주 발생하는 실수 (예측)

| 실수 | 결과 | 대응 |
|---|---|---|
| 카탈로그 미확인 후 임의 태그 신설 | 의미 중복 (예: `#influencer` vs `#influencer-marketing`) | 절차 1번 반드시 실행 |
| 본문 안 읽고 파일명만 보고 태그 추정 | 잘못된 분류 | 본문 최소 50줄 + 헤더 읽기 |
| 기존 `tags` 필드 덮어쓰기 (Write로) | Web Clipper `#clippings` 손실 | Edit으로 추가만, Write 금지 |
| 분류 욕심으로 파일을 다른 폴더로 mv | 가드레일 1번 위반 | 파일 시스템 절대 불변 |
| 한 파일당 10개+ 태그 | 노이즈, 발견성 저하 | 3~7개 권장 |
| 영문/한글 혼재 (`#marketing` + `#마케팅`) | 카탈로그 분열 | 형식 규칙 — kebab-case 영문 기본 |
| `원본/` README.md에 태그 부여 시도 | 시스템 파일 오염 | 절차 B2의 find에 README 제외 |

## Red Flags — 진행 중단 신호

- 원본 파일에 Edit로 **본문 라인** 수정 시도 → 즉시 중단 (frontmatter만 허용)
- 원본 파일 `mv`/rename 시도 → 즉시 중단
- 카탈로그 수집 없이 태그 부여 시작 → 절차 1번으로 복귀
- 한 파일에 10개 이상 태그 부여 시도 → 우선순위 재검토
- 카탈로그의 기존 태그와 의미가 겹치는 신규 태그 도입 시도 → 기존 태그 재사용으로 변경 (자율 도입이라도 의미 중복은 금지)
- frontmatter의 `ingested`/`ingested_at`/`ingest_summary` 필드를 건드리려 함 → 중단 (tag는 ingest와 독립)

## 검증 체크리스트

- [ ] 원본 파일의 **본문**이 변경되지 않았는가? (`git diff`로 확인 가능)
- [ ] 파일이 이동·삭제·rename되지 않았는가?
- [ ] 기존 `tags` 필드가 보존되고 추가만 되었는가?
- [ ] 신규 태그가 작업 보고에 명시되었는가? (사후 검토 가능하도록)
- [ ] 카탈로그와 비교해 의미 중복 태그가 없는가?
- [ ] 한 파일당 태그 수가 3~7개 범위인가?
- [ ] frontmatter `ingested` 관련 필드는 그대로인가?

## ingest와의 관계

- **tag는 ingest의 전처리 또는 무관한 병렬 작업.** 둘 다 frontmatter만 건드리지만 건드리는 필드가 다름.
- ingest는 **체크박스가 마크된 파일(`ingested: true`)을 대상에서 제외.** tag는 ingest 여부와 무관하게 모든 원본을 대상으로 함.
- 추천 워크플로우: `원본/`에 자료가 쌓이면 → **tag로 일괄 분류** → 가치 높은 자료를 골라 **ingest로 깊이 흡수**.
