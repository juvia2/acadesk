# MVP 핵심 화면 와이어프레임

작성 2026-11-20 · 기준 브랜치 `dev` (`fb05f2d`) · 원본: [Claude Design 캔버스](https://claude.ai/artifact/WxVU9u6q3Yieub63Rp4j4J) (작성자 비공개 상태, 팀과 보려면 공유 설정 필요)

기존 API 계약(`docs/api/openapi.json`)에 맞춘 역할별 핵심 화면 9개다. 저해상도 와이어프레임이며 색·글꼴·문구는 확정된 디자인이 아니다. 화면 속 이름과 숫자는 예시다. 휴대전화 화면은 PWA로 시작한다는 작업 가정(팀 확정 전)으로 그렸다.

| 번호 | 화면 | 역할 | 쓰는 API | 비고 |
|---|---|---|---|---|
| 01 | 로그인 | 공통 | `POST /auth/login` → `GET /auth/me`의 `home`으로 이동. 가입은 `GET /auth/invitations/{code}` → `POST /auth/signup` | 역할 전환 메뉴는 계약에 아직 없음 |
| 02 | 학생 첫 화면 | 학생 | `GET /me/schedule`, `GET /me/attendance`, `GET /notices`, `GET /questions`, `GET /notifications` | |
| 03 | 학생 QR 스캔 | 학생 | `POST /attendance/check-in` | 결과 4가지(출석, 지각, 이미 출석, 거부) |
| 04 | 학생 질의응답 (AI 답변) | 학생 | `POST /questions`, `POST /questions/{id}/messages`, `PATCH /questions/{id}` + AI 추가 제안 | 추가 제안 API는 `docs/design/ai-qna.md` 6장. 코드 미반영 |
| 05 | 학생 질의응답 (교사 이관 뒤) | 학생 | `POST /questions/{id}/handoff` (추가 제안) | 확인 예정 시점 계산 방식 미결정 |
| 06 | 학부모 첫 화면 · 자녀 리포트 | 학부모 | `GET /children`, `GET /children/{student_id}/report`, `GET /children/{student_id}/attendance` | 과제·수납은 2단계라 숨김. 자녀 질의응답은 표시하지 않음 |
| 07 | 교사 첫 화면 · 오늘 내 강의 | 교사 | `GET /lecture-sessions`, `GET /questions?assigned_to_me=true` | "AI에서 넘어옴" 표시는 추가 제안 필드 필요 |
| 08 | 교사 QR 출석 | 교사 | `POST /lecture-sessions/{id}/attendance/open`, `GET …/attendance/qr`, `GET …/attendance`, `PUT …/attendance/{student_id}`, `POST …/attendance/close` | 백엔드 구현 완료된 흐름 |
| 09 | 관리자 첫 화면 · 대시보드 | 관리자 | `GET /dashboard/today`, `GET /lecture-sessions`, `GET /attendance/alerts`, `GET /review-items` | 커뮤니티 신고 건수는 2단계라 숨김 |

## 아직 그리지 않은 화면

초대 코드 가입과 학부모 승인 대기 안내, 질문 작성(강의 선택, "AI에게 먼저 물어보기" 선택), 교사 질문 답변, 출결 달력, 공지 작성·상세, 긴급 문자 미리 보기·발송, 초대 코드 발급, 강의·수강생 관리, 운영 설정.
