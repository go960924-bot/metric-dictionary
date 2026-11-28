# 상담

## 요약

고객 문의 1건이 `support_tickets` 한 줄이고, 상담 뒤 설문은 문의 1건에 최대 1건(`csat_survey`)이다. 응대한 상담원은 `agents`.

**«고객»이라는 말에 주의**: 상담 지표는 대부분 **문의 단위**로 센다. 한 고객이 여러 번 문의 · 응답하면 여러 번 센다. 고객 단위가 필요하면 `COUNT(DISTINCT customer_id)` 로 따로 센다.

---

## support_tickets
**한 줄**: 문의 1건 (32,789행) · **키**: `ticket_id`

| 컬럼 | 형식 | 뜻 | 주의 |
|---|---|---|---|
| **created_date** | DATE | 접수일 | 상담 지표의 기간 기준 (2025-01-01 ~ 2025-12-31) |
| **agent_id** | VARCHAR | 응대 상담원 | 모두 `agents` 에 있음 |
| contact_channel | VARCHAR | 앱 · 이메일 · 전화 · 챗봇 | |
| ticket_category | VARCHAR | 가입변경 · 기타 · 요금 · 품질 · 해지 | |
| status | VARCHAR | 보류 · 완료 · 진행중 | |
| **is_recontact** | BOOLEAN | 재문의인가 | 재문의율 정의서는 아직 없다 |
| resolution_hours | DOUBLE | 처리 시간 | |

## csat_survey
**한 줄**: 설문 1건 (9,687행) · **키**: `survey_id`

| 컬럼 | 형식 | 뜻 | 주의 |
|---|---|---|---|
| **ticket_id** | VARCHAR | 이어진 문의 | 중복 · 고아 없음 |
| **csat** | INTEGER | 만족도 1~5 | 빈 값 없음. 4 이상이 «만족» |
| survey_date | DATE | 응답일 | 2026-01-03까지 있음. 기간 기준으로 쓰지 않는다 |
| nps | INTEGER | 추천 의향 | 정의서 없음 |

## agents
**한 줄**: 상담원 1명 (120행) · **키**: `agent_id`

| 컬럼 | 뜻 | 주의 |
|---|---|---|
| team | 가입팀 · 요금팀 · 일반 · 품질팀 · 해지방어팀 | |
| **is_resigned** | 지금 퇴사 상태인가(13명) | 퇴사일이 없어 지난 달 재직 여부를 알 수 없다 |

---

## 쿼리 예

### 채널별 상담 만족도 (12월)
```sql
SELECT t.contact_channel,
       COUNT(*) FILTER (WHERE s.csat >= 4) AS satisfied,
       COUNT(*) AS responded
FROM support_tickets t
JOIN csat_survey s ON s.ticket_id = t.ticket_id
WHERE t.created_date BETWEEN DATE '2025-12-01' AND DATE '2025-12-31'
GROUP BY 1 ORDER BY 1
```

### 분류별 재문의 건수 (2025년)
```sql
SELECT ticket_category,
       COUNT(*) AS tickets,
       COUNT(*) FILTER (WHERE is_recontact) AS recontacts
FROM support_tickets
GROUP BY 1 ORDER BY 3 DESC
```

### 팀별 설문 응답 수
```sql
SELECT a.team, COUNT(*) AS responses
FROM csat_survey s
JOIN support_tickets t ON t.ticket_id = s.ticket_id
JOIN agents a ON a.agent_id = t.agent_id
GROUP BY 1 ORDER BY 2 DESC
```

---

## 자주 하는 실수

1. **설문 응답 안 한 문의를 분모에 넣기**: 만족도가 아니라 응답률이 섞인다 → `JOIN csat_survey` (LEFT JOIN 아님)
2. **`survey_date` 로 월 자르기**: 12월 문의가 1월 응답으로 빠진다 → `created_date`
3. **문의 표를 다른 고객 단위 표와 `customer_id` 로만 조인**: 문의 건수만큼 행이 복제된다 → 먼저 집계하고 조인
4. **`is_resigned` 로 «그 달 퇴사 상담원» 판단**: 지금 상태라 지난 달에 맞지 않는다
5. **한 달을 채널별로 나누고 비율 보고하기**: 2025-12 채널별 응답은 102~348건으로 모두 정의서 최소 표본 300 아래거나 근처다 → 분모를 함께 적고, 300 미만은 비율을 보고하지 않는다
