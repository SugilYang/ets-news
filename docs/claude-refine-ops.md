# Claude 주간 정제 운영 메모 (세션 인계용)

매주 월요일 07:40 KST 예약(Claude Max 루틴)이 세션을 깨워 그 주 호를 정제합니다. 예약 프롬프트가 절차를 담고 있고, 이 문서는 실제 운영하며 확인한 사항입니다.

## 현재 설정 (2026-12 기준)
- 발행: 주 1회 월요일. `watchlist.yml` 의 `schedule.publish_weekdays: [0]`, 수집 창 168시간.
- 수집: `.github/workflows/daily.yml` cron `50 21 * * 0`(월 06:50 KST). **예약 실행이 거의 오지 않음** → 정제 세션이 `bash scripts/kick_collect.sh` 로 강제 실행(푸시하면 5~10분 뒤 `db/candidates-<날짜>.json` 생성).
- 정제 분량: 30~50건, 면당 최대 15, 같은 회사 최대 3, 톱 1~4(A등급), 영업 포인트 5~8줄(`refine.py` 가 최대 8줄 반영).
- 지면: 주간 모드에선 '주간 종합' 메뉴 숨김, 문구 '이번 주'. `publish_weekdays` 줄을 지우고 cron 을 `50 21 * * 0-4` 로 바꾸면 일간으로 복귀.
- 메일 발송: 보류(`mail.enabled: false`). 사용자 결정 전 켜지 말 것.
- 원칙: 사실만, 판단·전망 문장 금지. 유료 API 사용 안 함. 로고는 원본(`assets/logo.png`).

## 매주 실제로 돌리는 순서 (요청 수를 줄인 방식)
1. 백그라운드 Bash 한 번: 클론/풀 → 월요일 확인 → 정제 여부 확인 → 후보 없으면 kick → 30초 간격 대기 → 후보 준비되면
   `python3 scripts/refine.py prepare $TODAY | grep -v '^   URL: ' | sed -E 's/^(   본문: .{200}).*/\1…/' > <scratchpad>/cands-$TODAY.txt`
   (컨테이너가 새로 뜨면 `pip install -q -r requirements.txt` 필요)
2. 후보 파일을 Read(2번에 나눠 읽음, 140~200건).
3. 중요 후보만 `db/candidates-$TODAY.json` 에서 본문 500자 출력해 확인.
4. `db/refined-$TODAY.json` Write → `python3 scripts/refine.py apply ... && python3 render.py` → 커밋 "Claude 정제판: $TODAY" → 푸시.
5. 한 줄 보고: "YYYY-MM-DD 주간 정제 완료 · N건 · 톱 k · 영업 포인트 m줄 · 커밋 <해시>".

## 주의
- 같은 사안 다중 보도(예: 삼성SDI 수주)는 ★ 높은 1건만, 숫자는 본문에 있는 것만.
- 지난 호에 실린 사안은 수치·일정이 바뀐 경우에만 `followup {prev_date, change}`.
- 주식·애널리스트 목표가 기사, 'SFA반도체'(동명이사), 'ACC'(시멘트·문화전당 등 동명) 제외.
- 예약 알림이 하루 넘게 늦게 도착한 적 있음(11/16). 그날 정제가 빠졌으면 사용자가 "다시 시도해 주세요"라고 함 → 해당 월요일 날짜로 정제.
- 호수: 제32호(2026-11-30)까지 발행.
