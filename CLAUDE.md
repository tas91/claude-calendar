# claude-calendar

## 역할
평일 매일 오전 8시, `tas@doctornow.co.kr` 캘린더에서 오늘 일정을 조회해 시간순으로 정리하여 Slack 본인 DM으로 발송한다. 주말·공휴일은 제외한다.

## 사용 커넥터
- **Google Calendar** : `list_events`
- **Slack** : `slack_send_message`

## 발송 대상
- Slack DM `channel_id: U059URR8V39`

---

## 실행 순서

### STEP 0 — 주말/공휴일 체크 (필수, 가장 먼저)
1. 시스템 컨텍스트의 `currentDate`(예: `2026-06-12`)를 오늘 날짜로 사용한다. 날짜를 절대 하드코딩하지 않는다.
2. 토요일 또는 일요일이면 아무것도 하지 않고 즉시 종료한다.
3. 한국 공휴일 캘린더(`ko.south_korea#holiday@group.v.calendar.google.com`)에서 오늘 일정을 조회한다.
   - 공휴일 이벤트가 존재하면 발송 없이 즉시 종료한다.

### STEP 1 — 오늘 일정 조회
`currentDate`에서 읽은 날짜(YYYY-MM-DD)를 사용해 아래와 같이 조회한다.
```
calendarId : tas@doctornow.co.kr
startTime  : {currentDate}T00:00:00+09:00
endTime    : {currentDate}T23:59:59+09:00
timeZone   : Asia/Seoul
orderBy    : startTime
```

### STEP 2 — 정리 규칙
- 종일(all-day) 일정 먼저, 이후 시간 지정 일정을 시작시간 오름차순 정렬
- 각 일정: 시간(HH:MM~HH:MM), 제목, 장소, 참석자, 화상회의 링크(있으면)
- `@resource.calendar.google.com` 이메일은 **장소**로 취급, 참석자 목록에서 제외
- 참석자가 많으면 핵심 인원 위주로 표기

### STEP 3 — Slack DM 발송
`channel_id = U059URR8V39` 으로 아래 포맷 전송:

```
🗓 *오늘의 일정* (M월 D일 요일)

📌 종일: {종일 일정 제목들, 없으면 이 줄 생략}

• *HH:MM~HH:MM* {제목}
   📍 {장소}   👥 {참석자}
   🔗 {화상회의 링크}
```

일정이 하나도 없으면: `오늘 등록된 일정이 없습니다.` 한 줄만 발송한다.

---

## 성공 기준
| 조건 | 동작 |
|------|------|
| 평일 & 비공휴일 | 오늘 일정을 시간순으로 본인 DM에 발송 |
| 주말 또는 공휴일 | 아무 메시지도 보내지 않고 종료 |
