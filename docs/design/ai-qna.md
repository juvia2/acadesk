# 학생 AI 질의응답 설계 (초안)

작성 2026-11-20 · 기준 브랜치 `dev` (`fb05f2d`) · 상태: **설계 초안, 코드 미반영**

기획 근거는 `docs/planning/기획안_v2.md` 7장, 결정 기록은 `HANDOFF.md`의 "2026-11-20 결정"이다. 이 문서는 기존 `질의응답(questions)` 모듈을 확장하는 방식으로 사용자 흐름, 응답 정책, 상태 전이, DB 변경, API 계약 추가안을 정리한다. 아래 내용은 팀 검토 전 제안이며, 확정되지 않은 항목은 9장에 모았다.

## 1. 범위

| 구분 | 내용 |
|---|---|
| 포함 | 학생이 쓴 학습 질문(`category=study`)에 AI가 먼저 답변, 교사 이관, AI 표시, 사용량 상한, AI 실행 기록 |
| 제외 (확장) | 서비스 안 과제 풀이, 출판 교재 원문·문항, 개념별 학습 상태, 학부모 질문에 대한 AI 답변, 상담·일정 질문에 대한 AI 답변 |

- **24시간의 뜻:** AI에 언제든 질문할 수 있다는 뜻이다. 교사의 즉시 답변을 약속하지 않는다.
- **답변 근거:** 학습 콘텐츠가 없으므로 AI는 일반 교과 지식, 강의 정보(강의명·과목·학년), 같은 스레드의 대화만 쓴다. 교재 본문이나 다른 학생의 기록은 쓰지 않는다.
- **단계 배치:** MVP 후반 제안이며 팀 확정 전이다. MVP의 학생–교사 질의응답이 동작한 뒤 붙이고, 처음에는 모의 AI 어댑터로 흐름을 검증한다.

## 2. 사용자 흐름

1. 학생이 질문 작성 화면에서 강의를 고르고 질문을 쓴다. 학습 질문은 "AI에게 먼저 물어보기"가 기본으로 켜져 있고, 학생이 끄면 바로 교사에게 간다.
2. AI가 같은 스레드에 답한다. 첫 답은 힌트와 개념 설명이다. 답변에는 AI 표시와 "AI 답변은 틀릴 수 있어요" 안내가 붙는다.
3. 학생은 이어서 묻거나, **해결됐어요**를 누르거나, **선생님께 물어보기**를 누른다.
4. 교사에게 넘기면 담당 교사에게 앱 푸시가 가고, 학생 화면에는 확인 예정 시점이 보인다. 교사는 그때까지의 AI 대화를 맥락으로 본다.
5. 이관된 뒤에는 그 스레드에서 AI가 더 답하지 않는다. 답변 주체가 섞여 혼란을 주지 않기 위해서다.

AI가 스스로 이관을 권하는 경우: 근거가 부족하거나 확신이 낮을 때, 같은 질문에서 힌트 단계를 다 썼는데도 해결되지 않을 때, 사진 등 첨부가 있어 내용을 읽을 수 없을 때, 학습 범위를 벗어난 질문일 때. 권유는 제안이고, 이관 여부는 학생이 누른다. 사용량 상한 초과와 AI 오류는 학생에게 알리고 이관 버튼을 보여준다.

## 3. 응답 정책 (초안)

| 원칙 | 내용 |
|---|---|
| 힌트 먼저 | 1단계 방향 힌트 → 2단계 개념 설명 → 3단계 풀이 과정. 최종 답은 학생이 자기 풀이를 보여줬을 때 맞는지 확인해 주는 방식을 기본으로 한다 |
| 추측 금지 | 근거가 없거나 확신이 낮으면 답을 만들지 않고 교사 이관을 권한다 |
| AI 표시 | 모든 AI 메시지에 AI 배지와 틀릴 수 있다는 안내를 붙인다. 교사 답변과 시각적으로 구분한다 |
| 학부모 비공개 | 학생이 쓴 스레드는 AI 대화를 포함해 학부모에게 보이지 않는다. 리포트·알림에도 넣지 않는다 |
| 범위 밖 질문 | 학습과 무관하거나 부적절한 요청은 정중히 거절하고 답하지 않는다 |
| 개인정보 | 프롬프트에 학생 이름·연락처를 넣지 않는다. 강의명·과목·학년과 대화 본문만 보낸다 |

정답 공개 수준을 교사·학원이 조절할 수 있게 할지는 미결정이다(9장).

## 4. 상태 전이

`QuestionStatus`에 `ai_active`를 추가한다. 기존 `open`(교사 답변 대기), `answered`, `closed`의 의미는 그대로 둔다.

| 현재 | 사건 | 다음 | 부수 효과 |
|---|---|---|---|
| (없음) | 학생이 학습 질문 작성, `ai_first=true` | `ai_active` | AI 실행 시작. 교사 푸시 없음 |
| (없음) | 그 외 질문 (학부모, 상담·일정, `ai_first=false`) | `open` | 기존과 같음. 담당자에게 푸시 |
| `ai_active` | 학생이 추가 질문 | `ai_active` | AI 실행 시작 |
| `ai_active` | 학생이 "해결됐어요" | `closed` | `resolved_by=ai` |
| `ai_active` | 학생이 "선생님께 물어보기" | `open` | `handoff_reason=student_request`, 교사 푸시, 확인 예정 시점 계산 |
| `ai_active` | 상한 초과·AI 오류 뒤 학생이 이관 | `open` | `handoff_reason=limit_reached` 또는 `ai_error` |
| `ai_active` | 7일 동안 활동 없음 (제안) | `closed` | `resolved_by=null` |
| `open` | 교사 답변 | `answered` | 기존과 같음. 학생 푸시 |
| `answered` | 학생이 다시 씀 | `open` | 기존과 같음. AI는 답하지 않음 |
| `open`·`answered` | 종료 | `closed` | `resolved_by=teacher` |

- `ai_active` 스레드는 관리자 대시보드의 `unanswered_questions`에 세지 않는다. 교사 답변을 기다리는 것이 아니기 때문이다.
- AI가 이관을 권한 것만으로는 상태가 바뀌지 않는다. 메시지의 `handoff_suggested`로 표시하고 학생이 결정한다.

## 5. DB 변경안

현재 스키마(`modules/questions/models.py`, `ai/models.py`) 기준이다. 마이그레이션은 새 리비전 1개로 추가한다.

**`questions`**

| 열 | 형식 | 설명 |
|---|---|---|
| `status` | enum에 `ai_active` 추가 | CHECK 제약 갱신 |
| `ai_assisted` | bool, 기본 false | AI가 한 번이라도 답한 스레드 |
| `handoff_reason` | enum, null 허용 | `student_request`, `limit_reached`, `ai_error` |
| `handed_off_at` | timestamptz, null 허용 | 교사 이관 시각 |
| `expected_reply_by` | timestamptz, null 허용 | 학생에게 보여줄 확인 예정 시점 |
| `resolved_by` | enum, null 허용 | `ai`, `teacher` |

**`question_messages`**

| 열 | 형식 | 설명 |
|---|---|---|
| `author_kind` | enum, 기본 `user` | `user`, `ai`. 사람 메시지의 학생·교사·학부모 구분은 기존처럼 작성자 계정의 역할로 한다 |
| `author_id` | null 허용으로 변경 | AI 메시지는 null |
| `ai_run_id` | FK `ai_runs.id`, null 허용 | AI 메시지를 만든 실행 기록 |
| `hint_level` | smallint, null 허용 | 1~3. AI 메시지만 |
| `handoff_suggested` | bool, 기본 false | AI가 교사 이관을 권했는지 |

- CHECK: `author_kind='ai'`이면 `author_id IS NULL`이고 `ai_run_id IS NOT NULL`, `author_kind='user'`이면 `author_id IS NOT NULL`.

**`ai_runs` (기존 테이블 재사용)**

| 항목 | 값 |
|---|---|
| `task` | `AiTask`에 `student_qa` 추가 |
| `target_type` / `target_id` | `question` / 질문 ID |
| `created_by` | 질문한 학생 계정 |
| `input` | 사용한 메시지 ID 목록, 강의 ID. 본문 사본은 넣지 않는다 |
| `output` | 답변 메시지 ID, `hint_level`, `confidence`, `handoff_suggested`, 거절 사유 |
| `prompt_id`·`prompt_version`·`model`·토큰 수 | 기존 열 그대로 |
| `feedback_accepted` | 학생의 도움됨·안 됨 |

**`ai_usage_daily` (신규)**

| 열 | 설명 |
|---|---|
| `academy_id`, `user_id`, `usage_date`, `task` | 유니크 키. 날짜는 Asia/Seoul 기준 |
| `request_count`, `input_tokens`, `output_tokens` | 하루 누적 |

**학원 설정 (`academies`에 열 추가)**

| 열 | 설명 |
|---|---|
| `ai_qna_enabled` | 학원별 켜기·끄기. 기본값은 미결정 |
| `ai_qna_daily_limit_per_student` | 학생 1인 하루 질문 수 상한. 값은 미결정 |
| `ai_qna_monthly_token_budget` | 학원 월 토큰 상한. 넘으면 그 달은 교사 이관만 가능 |

상한 검사는 AI 실행을 만들기 전에 `ai_usage_daily`를 잠그고 확인한다. 학원 간 격리는 기존 `scoped()`를 그대로 쓴다.

## 6. API 계약 추가안

기존 7개 엔드포인트의 경로는 바꾸지 않는다. 필드는 모두 추가이고 기본값이 있어 기존 클라이언트가 깨지지 않는다. 예외는 `QuestionMessageOut.author_role`이 null 허용으로 바뀌는 것 하나다.

**스키마 변경 (`modules/questions/schemas.py`)**

| 스키마 | 변경 |
|---|---|
| `QuestionStatus` | `AI_ACTIVE = "ai_active"` 추가 |
| `QuestionCreate` | `ai_first: bool = True`. 학생의 `category=study`에서만 의미가 있고, 그 외에는 무시 |
| `QuestionOut` | `ai_assisted: bool`, `handoff_reason`, `handed_off_at`, `expected_reply_by`, `resolved_by` 추가 |
| `QuestionMessageOut` | `author_kind: "user" \| "ai"`, `author_role` null 허용, `hint_level`, `handoff_suggested`, `my_feedback: bool \| None` 추가. AI 메시지의 `author_name`은 "AI 도우미" |
| `QuestionDetail` | `ai_reply_pending: bool` 추가 (AI가 답을 쓰는 중) |
| `POST …/messages` 응답 | `ai_reply: "pending" \| "limit_reached" \| "unavailable" \| None` 추가. 학생이 `ai_active` 스레드에 쓴 경우만 값이 있음 |

**새 엔드포인트**

| 메서드·경로 | 역할 | 설명 |
|---|---|---|
| `POST /questions/{question_id}/handoff` | 학생 | 교사에게 넘김. 본문 `{note?}`. `ai_active`가 아니면 409 |
| `GET /questions/{question_id}/messages?after={message_id}` | 구성원 | 새 메시지만 조회. AI 답변을 기다리는 화면의 폴링용 |
| `POST /questions/{question_id}/messages/{message_id}/feedback` | 학생 | 본문 `{helpful: bool}`. AI 메시지에만 가능 |
| `GET /me/ai-usage` | 학생 | `{enabled, used_today, daily_limit, resets_at}` |

**기존 엔드포인트의 동작 추가**

| 엔드포인트 | 추가 동작 |
|---|---|
| `POST /questions` | AI 대상이면 `ai_active`로 만들고 AI 실행을 큐에 넣는다. 응답의 `ai_reply_pending=true` |
| `POST /questions/{id}/messages` | `ai_active`에서 학생이 쓰면 AI 실행을 큐에 넣는다. 상한 초과면 학생 메시지는 저장하되 AI는 실행하지 않고, 응답의 `ai_reply`에 사유를 담는다 |
| `PATCH /questions/{id}` | 학생이 `ai_active` → `closed`로 바꾸면 `resolved_by=ai` |
| `GET /questions` | 교사 목록은 기본으로 `ai_active`를 빼고, 이관된 스레드부터 보여준다. 학부모에게는 학생 작성 스레드를 계속 숨긴다 |
| `GET /academy`, `PATCH /academy` | AI 설정 3개 필드 추가 (원장만 수정) |
| `GET /dashboard/today` | `ai_handoffs_today: int \| None` 추가 (AI 기능을 켠 학원만) |

- AI 답변은 비동기로 만든다. MVP에서는 폴링으로 받고, 글자 단위 스트리밍(SSE)은 확장으로 둔다.
- 관리자용 `/ai/runs`는 지금처럼 3단계에 두되, 학생 AI 질의응답을 MVP 후반으로 확정하면 `student_qa` 기록 조회만 같은 단계로 당긴다.
- 출시 단계 표기: 현재 `api/deps.py`의 단계는 `MVP`·`2단계`·`3단계` 세 가지다. "MVP 후반"을 별도 값으로 둘지, `MVP`로 표기하고 학원 설정으로 끌지는 단계 확정 때 정한다.

## 7. 권한과 공개 범위

| 누가 | 볼 수 있는 것 |
|---|---|
| 학생 | 자기 스레드 전체 |
| 담당 교사 | 이관된 스레드 전체 (AI 대화 포함). 이관 전 `ai_active` 스레드 열람 여부는 미결정 |
| 학원 관리자 | 이관된 스레드, AI 사용량·이관 건수 통계 |
| 학부모 | 볼 수 없음. 자녀가 AI를 쓰는지 여부도 리포트에 넣지 않음 |

- 학부모 승인 대기(`pending_guardian_consent`) 학생은 AI 질의응답을 쓸 수 없다. 현재 가입 연령 가정(만 14세 미만은 학부모 승인)을 따른다.
- AI 실행 기록에는 `academy_id`가 붙고 다른 학원에서 조회할 수 없다.

## 8. 구현 순서와 검증

1. 학생–교사 질의응답 7개 엔드포인트를 먼저 실제 DB로 구현한다 (현재 501).
2. 마이그레이션과 스키마 필드를 추가하고, 정해진 문장을 돌려주는 모의 AI 어댑터로 상태 전이를 검증한다.
3. 실제 모델을 연결하고 프롬프트를 버전으로 관리한다.
4. 평가 항목: 첫 답에서 정답을 바로 준 비율, 근거 없는 답변 비율, 교사 이관률, 질문당 비용, 응답 시간.
5. 테스트: 학부모가 학생 스레드·AI 메시지를 조회하면 404, 다른 학원 접근 차단, 상한 초과 시 AI 미실행, 이관 뒤 AI 무응답, 승인 대기 학생 차단, AI 메시지와 `ai_runs` 1:1 연결.

## 9. 결정이 필요한 항목

| 항목 | 현재 가정 |
|---|---|
| 단계 배치 | MVP 후반 (제안, 팀 확정 전) |
| 모델 제공자와 비용 상한 값 | 미정. 모의 어댑터로 시작 |
| 정답 공개 수준을 누가 설정하는지 | 서비스 기본값 하나로 시작, 교사·학원 설정은 미정 |
| 이관 전 AI 대화를 교사가 볼 수 있는지 | 이관된 스레드만 열람 |
| 확인 예정 시점 계산 방식 | 담당 교사의 다음 강의 회차 시작 시각 (제안) |
| 미성년자 사용 정책과 위험 신호(자해 등) 대응 | 미정. 정책 확정 전에는 실제 모델을 학생에게 열지 않는다 |
| 사진 첨부 질문 | AI는 글만 읽고, 첨부가 있으면 교사 이관을 권함 |
| 학원 기본값 | 켜짐·꺼짐 미정 |
| AI 대화 보관 기간 | 미정. 개인정보 처리방침과 같이 정함 |
