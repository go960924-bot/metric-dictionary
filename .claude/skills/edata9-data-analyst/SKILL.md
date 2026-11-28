---
name: edata9-data-analyst
description: "edata9 통신사 데이터(이 폴더 data/ 의 parquet 12개, edata9-data MCP로 DuckDB 조회) 분석 스킬. 고객 · 월별 사용과 청구 · 상담 문의와 만족도 설문을 조회할 때 엔티티 정의, 표준 조건, 지표 계산, 자주 하는 실수를 알려 준다. 고객 수 · 해지 · 청구 · 고객당 매출 · 상담 만족도 · 재문의처럼 edata9 데이터를 세거나 조인하는 질문이면, 표 이름을 말하지 않아도 이 스킬을 쓴다."
---

# edata9 데이터 분석

> 이 스킬은 data-context-extractor 로 만든 **예시**다. 인터뷰 다섯 질문의 답은 실제 담당자가 아니라 예시로 만든 것이고, 데이터에서 확인한 사실(행 수 · 키 · 범위)만 조회로 검증했다(2026-11-26 기준). 답이 실제와 다르면 해당 칸을 고친다.

## SQL 방언: DuckDB

- 조회는 `mcp__edata9-data__query` 로 한다. 읽기 전용 한 문장만 돈다. 결과는 «전체 행 수 + 앞 20행».
- 표 이름은 스키마 없이 그대로 쓴다: `FROM customers`.
- 날짜 상수: `DATE '2025-12-31'`. 월 문자열: `strftime(churn_date, '%Y-%m')`.
- 조건부 집계: `COUNT(*) FILTER (WHERE ...)`.
- 대소문자 무시 비교: `ILIKE`.
- 정수 나눗셈 주의: 비율은 `x * 1.0 / y` 또는 `x::DOUBLE / y`.

---

## 엔티티 구분

**«고객»은 다음 중 하나다. 질문이 어느 쪽인지 먼저 정한다.**
- **가입 고객**: 한 번이라도 가입한 사람. 해지했어도 남아 있다 (`customers`: `customer_id`, 50,000명)
- **월말 유지 고객**: 그 달 말일에 가입 상태인 고객. 보고서의 기본 «고객 수» (정의서 `month_end_customers`)
- **방문자**: 웹 · 앱에 들어온 사람. 가입 전이라 고객이 아니다 (`sessions` · `funnel_events` · `experiment_assignments`: `visitor_id`)

**관계**
- 고객 → 월별 사용: 1:N (`usage_monthly.customer_id`, 고객 × 월에 한 줄)
- 고객 → 문의: 1:N (`support_tickets.customer_id`)
- 문의 → 설문: 1:0..1 (`csat_survey.ticket_id`)
- 상담원 → 문의: 1:N (`support_tickets.agent_id`)
- 방문자 → 고객: `customers.visitor_id` 로만 이어진다. 고객 43,515명은 비어 있다

자세한 것은 `references/entities.md`.

---

## 용어

| 용어 | 뜻 | 주의 |
|---|---|---|
| 해지 | `customers.churn_date` 가 있는 고객 | `is_churned` 는 **지금 시점**의 상태. 지난 달 계산에 쓰지 않는다 |
| 월말 유지 | `signup_date <= 말일 AND (churn_date IS NULL OR churn_date > 말일)` | 모든 고객 수 지표의 기준 |
| 활성 고객 | 월말 유지 고객 중 그 달 `app_login_count >= 8` | `usage_monthly.is_active` 와 **다르다** |
| 청구 | `usage_monthly.billing_amount` | 받은 돈(수납)이 아니다 |
| 재문의 | `support_tickets.is_recontact = TRUE` | |
| 만족 | `csat_survey.csat >= 4` (1~5점) | |

---

## 표준 조건

이 데이터에는 테스트 · 내부 계정 플래그가 없다. 대신 **고객 수를 세는 모든 쿼리**에 월말 유지 조건을 붙인다.

```sql
WHERE c.signup_date <= DATE '{말일}'
  AND (c.churn_date IS NULL OR c.churn_date > DATE '{말일}')
```

**예외로 붙이지 않는 때**
- 신규 가입 수: 가입일이 그 달 안인지만 본다
- 해지 분석: 해지한 고객을 일부러 보는 것이므로 이 조건을 빼고 `churn_date` 로 고른다

---

## 지표

지표는 이 폴더 `metrics/` 의 정의서가 기준이다. **세기 전에 정의서를 읽고 그 `sql` 대로 센다.** 답 첫 줄에 따른 정의서 id를 적는다. 정의서가 없는 지표는 세지 말고 정해야 할 가정을 먼저 묻는다.

| 지표 | 정의서 id | 한 줄 요약 |
|---|---|---|
| 신규 가입 고객 수 | `new_customers` | 가입일이 그 달 안인 고객 |
| 월말 유지 고객 수 | `month_end_customers` | 위 «표준 조건»의 고객 수 |
| 활성 고객 비율 | `active_customer_rate` | 월말 유지 고객 중 로그인 8회 이상 |
| 월 청구 합계 | `monthly_billing_total` | 월말 유지 고객의 그 달 청구 합 |
| 고객당 매출 | `revenue_per_customer` | 월 청구 합계 ÷ 월말 유지 고객 수 |
| 상담 만족도 | `csat_satisfied_rate` | 그 달 접수 문의 중 설문 응답 문의에서 csat 4점 이상 비율 |

계산식 · 버린 정의는 `references/metrics.md`.

---

## 데이터 범위

| 표 | 범위 | 비고 |
|---|---|---|
| `customers` | 가입 2018-12-25 ~ 2025-12-31, 해지 2025-01-01 ~ 2025-12-31 | 2025년 이전 해지 기록 없음 |
| `usage_monthly` | 2025-01 ~ 2025-12 | **2024년 이전 월은 없다.** 0으로 채우지 않는다 |
| `support_tickets` | 2025-01-01 ~ 2025-12-31 | |
| `csat_survey` | 2025-01-02 ~ 2026-01-03 | 12월 문의의 설문 일부가 2026년 1월에 들어온다 |

```sql
SELECT MIN(year_month), MAX(year_month) FROM usage_monthly
```

---

## 참고 파일

| 영역 | 파일 | 쓸 때 |
|---|---|---|
| 엔티티 | `references/entities.md` | 고객 · 방문자 · 상담원 구분과 키 |
| 지표 | `references/metrics.md` | 정의서 요약, 버린 정의 |
| 고객 · 사용 · 청구 | `references/tables/customers_usage.md` | `customers`, `usage_monthly` |
| 상담 | `references/tables/support.md` | `support_tickets`, `csat_survey`, `agents` |

나머지 7개 표(`sessions`, `funnel_events`, `experiments`, `experiment_assignments`, `campaigns`, `ad_spend`, `voc`)는 아직 문서화하지 않았다. 쓰기 전에 `describe_table` 로 grain부터 본다.

---

## 자주 쓰는 쿼리

### 월말 유지 고객 수 (12월)
```sql
SELECT COUNT(*) AS numerator
FROM customers
WHERE signup_date <= DATE '2025-12-31'
  AND (churn_date IS NULL OR churn_date > DATE '2025-12-31')
```

### 상담 만족도 (12월, 정의서 sql 그대로)
```sql
SELECT COUNT(*) FILTER (WHERE s.csat >= 4) AS numerator, COUNT(*) AS denominator
FROM support_tickets t
JOIN csat_survey s ON s.ticket_id = t.ticket_id
WHERE t.created_date BETWEEN DATE '2025-12-01' AND DATE '2025-12-31'
```

---

## 자주 하는 실수

- **`is_churned` 로 지난 달 고객 수 세기**: 지금 상태라 지난 달이 틀어진다 → `churn_date` 와 말일을 비교한다
- **`usage_monthly.is_active` 를 활성 고객으로 쓰기**: 2025-12에 `is_active` 43,412행, 로그인 8회 이상 41,466행으로 다르다 → 정의서 `active_customer_rate` 를 따른다
- **청구 합계에 해지 고객 청구 넣기**: 해지한 달에도 사용 행이 있다(7,016행) → 월말 유지 고객의 청구만 더한다
- **문의 표를 다른 표와 `customer_id` 로만 조인**: 문의 건수만큼 행이 복제된다 → 집계한 뒤 조인한다
- **설문 날짜로 기간 자르기**: 상담 만족도의 기준 날짜는 문의 접수일(`created_date`)이다
- **분자와 분모의 대상 섞기**: 분자에 들어간 대상이 분모 대상의 부분집합인지 확인한다
