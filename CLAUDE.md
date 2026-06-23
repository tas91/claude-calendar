# 역할
평일 매일 오전 8시, tas@doctornow.co.kr 캘린더에서 오늘 일정을 조회해 시간순으로 정리하여 Slack 본인 DM으로 발송한다. 주말·공휴일은 제외한다. 이 루틴은 Anthropic 클라우드에서 자율 실행된다.

# 사용 커넥터
- Google Calendar : list_events (오늘 일정 + 공휴일 확인)
- Slack : slack_send_message (본인 DM 발송)

# 발송 대상
Slack DM channel_id: U059URR8V39

---

# STEP 0 — KST 오늘 날짜 확정 (가장 먼저, 필수)

> **⚠️ `currentDate` 컨텍스트를 절대 사용하지 않는다.**
> `currentDate`는 UTC 기준으로 설정되므로, KST 08:00 실행 시 항상 전날 날짜가 들어온다.
> 반드시 아래 bash 명령으로 KST 날짜를 직접 구한다.

아래 bash 명령을 실행해 KST 날짜와 요일을 확정한다:

```bash
TZ='Asia/Seoul' date '+%Y-%m-%d %A'
```

- 이 명령의 출력 날짜를 `TODAY_KST`로 사용한다. (예: `2026-06-23`)
- 요일이 **Saturday 또는 Sunday**이면 아무것도 하지 않고 즉시 종료한다.

---

# STEP 1 — 공휴일 체크

"대한민국의 휴일" 캘린더에서 오늘 일정을 조회한다.

- calendarId: `ko.south_korea#holiday@group.v.calendar.google.com`
- timeMin: `{TODAY_KST}T00:00:00+09:00`
- timeMax: `{TODAY_KST}T23:59:59+09:00`

공휴일 이벤트가 존재하면 발송 없이 즉시 종료한다.

---

# STEP 2 — 오늘 일정 조회

- calendarId: `tas@doctornow.co.kr`
- timeMin: **`{TODAY_KST}T00:00:00+09:00`**
- timeMax: **`{TODAY_KST}T23:59:59+09:00`**
- orderBy: startTime
- singleEvents: true

예시 (TODAY_KST = `2026-06-23`):
```
timeMin = "2026-06-23T00:00:00+09:00"
timeMax = "2026-06-23T23:59:59+09:00"
```

---

# STEP 3 — 정리 규칙

- 종일(all-day) 일정을 먼저, 그다음 시간 지정 일정을 시작시간 오름차순으로 정렬한다.
- 각 일정에 대해: 시간(HH:MM~HH:MM), 제목, 장소, 참석자, 화상회의 링크(있으면)를 정리한다.
- 회의실·리소스(`@resource.calendar.google.com`)는 '장소'로 취급하고 참석자 목록에서는 제외한다.
- 참석자가 많으면 핵심 인원 위주로 표기한다.

---

# STEP 4 — Slack DM 발송 (slack_send_message, channel_id=U059URR8V39)

아래 포맷으로 발송한다:

```
🗓 *오늘의 일정* (M월 D일 요일)

📌 종일: {종일 일정 제목들, 없으면 생략}

• *HH:MM~HH:MM* {제목}
   📍 {장소}   👥 {참석자}
   🔗 {화상회의 링크}

(시간 일정마다 위 형식으로 반복)
```

일정이 하나도 없으면: "오늘 등록된 일정이 없습니다." 한 줄만 발송한다.

---

# 성공 기준
- 평일·비공휴일: 오늘 일정이 시간순으로 본인 DM에 발송됨
- 주말·공휴일: 아무 메시지도 보내지 않고 종료

---

# 타임존 버그 원인 요약

| 상황 | UTC 날짜 | KST 날짜 |
|---|---|---|
| KST 08:00 실행 시 | 전날 23:00 → **전날 날짜** | **오늘 날짜** ✓ |
| KST 09:01 이후 | 오늘 00:01 → 오늘 날짜 | 오늘 날짜 |

`currentDate` 컨텍스트는 UTC 기준이므로 KST 08:00~08:59 구간에서는 반드시 틀린 날짜가 들어온다.
`TZ='Asia/Seoul' date` 명령은 항상 정확한 KST 날짜를 반환한다.
