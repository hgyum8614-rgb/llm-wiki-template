---
name: fetch-meetings
description: Use when user wants to fetch meeting transcripts from Gmail into 원본/회의/ — typical phrases include "회의록 가져와줘", "미팅요약 가져와줘", "회의 동기화", "fetch meetings", "이번 주 회의 모아줘", or before reviewing weekly meeting recordings. Targets the Gmail label "업무/회의/미팅요약" ({YOUR_GMAIL_LABEL_ID}) containing Plaud-AutoFlow transcripts.
---

# Fetch Meetings — Gmail 회의록 자동 수집

> ⚙️ **설정 필요 (사용 전 필수):** 이 skill은 **Gmail + Plaud-AutoFlow**(녹음→AI 전사 서비스) 조합에 맞춰져 있습니다. 본인 환경에 맞게 아래를 교체하세요.
> 1. **Gmail 라벨:** 회의록 메일이 자동 분류되는 라벨을 만들고, `list_labels` 도구로 그 ID를 확인 → 이 파일의 `{YOUR_GMAIL_LABEL_ID}`를 모두 교체. 라벨명(`업무/회의/미팅요약`)도 본인 것으로.
> 2. **이메일:** frontmatter 양식의 `your-email@example.com`을 본인 수신 주소로.
> 3. **전사 서비스:** Plaud가 아닌 다른 서비스(Otter, Notion AI, Read.ai 등)를 쓰면 메일 형식(제목·HTML 구조·화자 표기)에 맞춰 변환 규칙을 조정.
> 4. **Gmail MCP 커넥터**가 Claude Code에 연결되어 있어야 합니다 (읽기 권한 필수, 라벨 마킹은 쓰기 권한).
>
> 전사 서비스를 안 쓰면 이 skill은 건너뛰고, 회의록을 직접 `원본/회의/`에 넣은 뒤 `ingest-meeting`을 바로 쓰면 됩니다.

## 개요
Gmail의 회의록 라벨(예: `업무/회의/미팅요약`)에 쌓인 **Plaud-AutoFlow** 회의 전사 메일을 `원본/회의/`로 자동 가져온다. HTML 본문을 마크다운으로 변환, 첨부 `요약.txt`를 통합, frontmatter에 메타데이터 기록. 중복 가져오기는 `gmail_message_id`로 방지.

## 절대 가드레일

1. **원본 본문 정보 손실 절대 금지** — 메일 HTML 본문의 모든 발화·텍스트를 **빠짐없이** 마크다운으로 변환. 다음은 **명백한 위반**:
   - ❌ "(이하 전사 내용 — ... 등 포함)" 같은 **메타 요약 형식**
   - ❌ "..." 또는 "(중략)"으로 본문 일부 생략
   - ❌ 화자 발화를 묶거나 패러프레이즈
   - ❌ 토큰 효율을 위해 자체 판단으로 일부 단락 압축
   - ✅ 트래킹 픽셀 (`awstrack.me` URL 이미지) 제거만 허용
   - ✅ HTML 태그(`<head>`, `<style>`, `<script>`) 제거만 허용
   - **본문이 100KB여도, 화자가 50명이어도, 잡담이 섞여 있어도 모두 그대로** — 요약·축약은 ingest-meeting의 책임이지 fetch의 책임 아님.
   - 검증: 변환 후 파일 크기가 원본 HTML 본문 텍스트와 비슷한 비율(텍스트 부분 기준)이어야 함. 평균 한 회의록 15~30KB가 자연스러움. 5KB 미만이면 압축 의심.
2. **이미 수집된 메일은 재가져오기 금지** — 매번 `원본/회의/*.md`의 `gmail_message_id` 수집해서 중복 체크.
3. **저장한 파일을 덮어쓰지 않음** — 동일 message_id가 이미 있으면 skip. 사용자가 직접 수정했을 수 있으므로 보존.
4. **자동 ingest는 X** — 수집만. ingest는 사용자가 별도 호출.
5. **Gmail 메일 자체는 수정 X** — 단 권한 있을 때만 `위키수집완료` 라벨 추가 (best-effort).
6. **모든 응답·frontmatter 한국어** (코드·필드명·고유명사 제외).

## 데이터 소스 (Plaud-AutoFlow)

| 항목 | 값 |
|---|---|
| Gmail 라벨 | `업무/회의/미팅요약` (ID: `{YOUR_GMAIL_LABEL_ID}`) |
| 발신자 | `no-reply@plaud.ai` (고정) |
| 제목 형식 | `[Plaud-AutoFlow] MM-DD {회의명}: {주제}` |
| 본문 | HTML — `<h1>전사 내용</h1>` + `**[Speaker N]**` 화자별 발화록 + 트래킹 픽셀 |
| 첨부 | `요약.txt` (Plaud 자동 생성 요약본) |

## 절차 (8단계)

1. **라벨 ID 확인** — `list_labels`로 `업무/회의/미팅요약` ID 확보. 별도 라벨(`위키수집완료`) 있으면 ID도 확보 (없으면 best-effort 생성 시도).
2. **이미 수집된 message_id 수집** — `원본/회의/*.md` 스캔해서 frontmatter `gmail_message_id` 모두 수집.
3. **메일 검색** — `search_threads(query="label:{YOUR_GMAIL_LABEL_ID}")`. 사용자가 범위 지정하면 `newer_than:7d` 등 추가.
4. **중복 필터링** — 검색 결과에서 이미 수집된 message_id 제외. 신규 N건 확정.
5. **각 메일에 대해:**
   - `get_thread(threadId, FULL_CONTENT)`로 full content + attachments
   - HTML → 마크다운 변환 (`<br/>` → `\n`, `<h1>` → `#`, `<p>` 단락 보존, `**[Speaker N]**` 그대로, 트래킹 픽셀 제거)
   - 첨부 `요약.txt` 다운로드 후 본문 끝에 `## 📝 자동 요약 (요약.txt)` 섹션으로 통합
   - frontmatter 생성 (아래 양식)
   - 파일 저장: `원본/회의/{YYYY-MM-DD} {정제된 제목}.md`
   - **best-effort:** `label_thread`로 `위키수집완료` 라벨 추가 시도. 권한 없으면 경고만 출력하고 계속.
6. **결과 집계** — 신규 N건, 중복 skip M건, 라벨 추가 성공/실패 K건.
7. **사용자 보고** — 가져온 파일 목록 (제목·날짜·크기) + ingest 후보 추천.
8. **수집 완료 후 다음 단계 안내** — "어느 회의록부터 ingest 할까요?" 또는 "태그 정리할까요?"

## Frontmatter 양식

```yaml
---
title: "[Plaud-AutoFlow] 05-22 미팅: 팀 주간 회의"
source: "Plaud AutoFlow"
gmail_message_id: "1a2b3c4d5e6f7890"
gmail_thread_id: "1a2b3c4d5e6f7890"
meeting_date: 2026-01-15       # 메일 제목의 MM-DD 또는 received_at
received_at: 2026-01-15T09:00:00Z
from: "no-reply@plaud.ai"
to: "your-email@example.com"
tags: [meeting, plaud, transcript, clippings]
created: 2026-01-01            # 수집 일자 (오늘)
ingested: false                # 위키 ingest 여부 (기본 false)
attachments_count: 1
fetched_by: "fetch-meetings skill"
---
```

> **3개 운영 추적 필드** (`ingested`/`ingested_at`/`ingest_summary`)와 **번역 필드** (`translation`)는 ingest/translate skill이 나중에 추가하므로 fetch에서는 `ingested: false`만 기본값으로 설정.

## 파일명 규칙

- 형식: `{YYYY-MM-DD} {제목에서 [Plaud-AutoFlow] 제거하고 정제}.md`
- 예: `2026-01-15 팀 주간 회의.md`
- 슬래시·콜론 등 macOS 금지 문자 제거 (콜론은 공백으로)
- 최대 100자, 초과 시 끝부분 잘림 (말줄임표 X — 옵시디언 클린)

## HTML → 마크다운 변환 규칙

| HTML | Markdown |
|---|---|
| `<h1>` | `#` |
| `<h2>` | `##` |
| `<br />`, `<br>` | 줄바꿈 (`\n`) |
| `<p>...</p>` | 단락 (앞뒤 빈 줄) |
| `<strong>X</strong>`, `<b>X</b>` | `**X**` |
| `<em>`, `<i>` | `*X*` |
| `<ul>` `<li>` | `- ` 리스트 |
| `<ol>` `<li>` | `1. ` 리스트 |
| `<code>` | 백틱 |
| `<blockquote>` | `> ` |
| `<img src="...awstrack.me...">` | **제거** (트래킹 픽셀) |
| `<img src="진짜 이미지">` | `![](URL)` 보존 |
| `<style>`, `<head>` | 제거 |

화자 발화록의 `**[Speaker N]**` 형식은 그대로 유지 (마크다운 문법과 동일).

## 첨부 통합

`요약.txt` (Plaud 자동 요약):
- attachment_id로 다운로드
- 본문 끝에 추가:
  ```markdown
  ---

  ## 📝 자동 요약 (요약.txt 첨부)

  > Plaud-AutoFlow가 생성한 요약본.

  {요약 내용}
  ```

기타 첨부 (음성·이미지)는 `원본/첨부/`에 저장하고 본문에 링크.

## 자주 발생하는 실수 (예측)

| 실수 | 결과 | 대응 |
|---|---|---|
| 중복 체크 없이 매번 전체 가져오기 | 중복 파일 생성, 디스크 낭비 | 절차 2번 (message_id 수집) 반드시 |
| HTML 그대로 저장 | 옵시디언에서 가독성 X | HTML → 마크다운 변환 필수 |
| 트래킹 픽셀 보존 | 본문 정크 + 옵시디언 그래프 오염 | `awstrack.me` 등 추적 URL 패턴 제거 |
| 첨부 무시 | Plaud 자동 요약 손실 (가장 가치 있는 부분) | `요약.txt` 통합 필수 |
| 파일명에 콜론/슬래시 사용 | macOS 파일 시스템 오류 | sanitize 규칙 적용 |
| `Label_xxx` 형식 query 인코딩 이슈 | 검색 결과 빈 응답 | 한글 라벨은 `label:"한글이름"` 형식 시도 |
| 라벨 권한 없는데 에러로 중단 | 수집 전체 실패 | label_thread는 best-effort, 권한 없으면 경고만 |
| 동일 파일 덮어쓰기 | 사용자 수정 손실 | 같은 message_id 있으면 skip |

## Red Flags

- Gmail 메일 자체에 수정/삭제 시도 → **즉시 중단** (읽기 + 라벨만)
- 이미 저장된 회의록을 덮어쓰기 시도 → **즉시 중단**
- 첨부 파일을 본문에서 누락 → 통합 처리로 복귀
- HTML 그대로 저장 시도 → 마크다운 변환으로 복귀
- 화자 발화록을 임의로 요약·축약 → 원본 그대로 보존
- 본문에 "(이하 ... 등 포함)" 또는 "..." 같은 **메타 요약 표현** → **즉시 중단, 빠짐없이 다시 변환**
- 변환 후 파일이 5KB 미만이면서 원본 메일이 짧은 메모가 아닌 경우 → 압축 의심, 재변환
- "토큰 효율"·"길이 제한" 같은 이유로 자체 압축 → 절대 금지. 길어도 그대로.

## 검증 체크리스트

- [ ] 신규 회의록이 `원본/회의/{YYYY-MM-DD} ...md`로 저장되었는가?
- [ ] frontmatter에 `gmail_message_id`, `meeting_date`, `tags`가 모두 있는가?
- [ ] 본문에 화자 발화록이 **빠짐없이** 보존되고 트래킹 픽셀은 제거되었는가?
- [ ] 본문에 "(이하 ...)", "(중략)", "..." 같은 메타 요약 표현이 **0건**인가?
- [ ] 변환 파일 크기가 짧은 메모 외에 모두 5KB 이상인가? (압축 의심 없음)
- [ ] 첨부 `요약.txt`가 본문 끝 `## 📝 자동 요약` 섹션에 통합되었는가?
- [ ] 이미 수집된 message_id는 skip되었는가?
- [ ] (best-effort) Gmail에 `위키수집완료` 라벨이 추가되었는가? (권한 있는 경우)
- [ ] 사용자에게 가져온 파일 목록 + ingest 후보 안내가 갔는가?

## 다른 skill과의 관계

- **파이프라인 위치:** `fetch-meetings` → (선택) `tag` → `ingest` → `query`/`lint`
- 회의록은 외국어가 아니므로 일반적으로 `translate` skip.
- 가져온 회의록은 일반 원본 자료와 동일하게 ingest 가능 — 특별한 정책 없음.
- 회의록은 보통 분량이 크고 화자가 많아 ingest 시 **참여자·논의 주제·결정사항 위주로 요약**하는 것이 유용.

## 권한 안내 (사용자용)

현재 Gmail connector가 **읽기 권한만** 보유 — `label_thread`, `create_label` 호출은 실패한다. 라벨 자동 마킹을 활성화하려면:

1. Claude Code → MCP/Connector 설정
2. Gmail connector → 재연결 (Reconnect)
3. **쓰기 권한 (modify, labels)** 포함하여 인증

권한 추가 후에는 skill 코드 변경 없이 자동으로 라벨 마킹이 작동한다.
