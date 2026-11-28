# 엔티티

## 고객 (customer)
- **뜻**: 통신 서비스에 한 번이라도 가입한 사람. 해지해도 행이 남는다
- **표**: `customers` (한 줄 = 고객 1명, 50,000행)
- **키**: `customer_id` (중복 없음)
- **상태 판정**: 말일 기준 `signup_date <= 말일 AND (churn_date IS NULL OR churn_date > 말일)`
  - `is_churned` 는 지금 시점의 상태다. `is_churned = TRUE` 인데 `churn_date` 가 빈 고객, 그 반대는 0명(2026-11-26 확인)
- **관계**
  - `usage_monthly` 1:N (`customer_id`), 고아 행 0
  - `support_tickets` 1:N (`customer_id`), 문의가 있는 고객 23,398명
  - `csat_survey` 1:N (`customer_id`). 설문의 `customer_id` 는 이어진 문의의 `customer_id` 와 항상 같다

## 방문자 (visitor)
- **뜻**: 웹 · 앱 방문자. 가입 전이라 고객이 아니다
- **표**: `sessions`, `funnel_events`, `experiment_assignments` 의 `visitor_id` (세션 방문자 180,000명)
- **고객과 연결**: `customers.visitor_id` 로만. 고객 50,000명 중 6,485명만 값이 있고 43,515명은 비어 있다
  - 그래서 «방문 → 가입» 전환을 고객 전체에 대해 셀 수 없다

## 문의 (ticket)
- **표**: `support_tickets` (한 줄 = 문의 1건, 32,789행), 키 `ticket_id`
- `agent_id` 는 모두 `agents` 에 있다. 상담원 120명 모두 문의가 1건 이상

## 설문 (survey)
- **표**: `csat_survey` (한 줄 = 설문 1건, 9,687행), 키 `survey_id`
- 문의 1건에 설문은 0 또는 1건(`ticket_id` 중복 없음, 고아 없음)

## 상담원 (agent)
- **표**: `agents` (한 줄 = 상담원 1명, 120행), 키 `agent_id`
- `is_resigned` 는 지금 시점의 상태(퇴사 13명). 퇴사일 컬럼이 없어 «그 달에 재직했는가»는 알 수 없다
