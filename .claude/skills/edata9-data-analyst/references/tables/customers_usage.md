# 고객 · 사용 · 청구

## 요약

고객 한 명의 가입 · 해지는 `customers`, 달마다의 사용량과 청구는 `usage_monthly` 에 있다. 보고서의 «고객»은 대부분 월말 유지 고객이다.

**표준 조건 (고객 수를 셀 때)**
```sql
WHERE c.signup_date <= DATE '{말일}'
  AND (c.churn_date IS NULL OR c.churn_date > DATE '{말일}')
```

---

## customers
**위치**: `data/customers.parquet` → `customers`
**한 줄**: 고객 1명 (50,000행) · **키**: `customer_id`

| 컬럼 | 형식 | 뜻 | 주의 |
|---|---|---|---|
| **customer_id** | VARCHAR | 고객 ID | |
| **visitor_id** | VARCHAR | 웹 방문자 ID | 43,515명 비어 있음 |
| **signup_date** | DATE | 가입일 | 2018-12-25 ~ 2025-12-31 |
| **churn_date** | DATE | 해지일 | 2025년 안의 값만 있음. 비면 유지 중 |
| **is_churned** | BOOLEAN | 지금 해지 상태인가 | 지난 달 계산에 쓰지 않는다 |
| plan_type | VARCHAR | 요금제 | 5G스탠다드 · 5G프리미엄 · LTE기본 · LTE무제한 · 알뜰 |
| monthly_fee | INTEGER | 요금제 월정액 | 실제 청구와 다르다 → `billing_amount` |
| acquisition_channel | VARCHAR | 유입 채널 | 검색 · 디스플레이 · 오프라인 · 제휴 · 추천 |

**관계**: `usage_monthly`, `support_tickets`, `csat_survey`, `voc` 와 `customer_id` 로 1:N

---

## usage_monthly
**위치**: `data/usage_monthly.parquet` → `usage_monthly`
**한 줄**: 고객 × 월 (523,825행) · **키**: (`customer_id`, `year_month`), 중복 없음

| 컬럼 | 형식 | 뜻 | 주의 |
|---|---|---|---|
| **year_month** | VARCHAR | `'2025-01'` 형식 | 2025-01 ~ 2025-12만 있음 |
| **billing_amount** | INTEGER | 그 달 청구액(원) | 수납 아님 |
| **app_login_count** | INTEGER | 그 달 앱 로그인 수 | 활성 고객 정의의 기준(8회 이상) |
| **is_active** | BOOLEAN | 원천 시스템의 활성 표시 | 활성 고객 정의와 다르다 |
| data_gb · voice_min · sms_count | | 사용량 | |

**주의**: 해지한 달에도 행이 있다(7,016행). 해지 다음 달부터는 행이 없다.

---

## 쿼리 예

### 월 청구 합계 (정의서 `monthly_billing_total`)
```sql
SELECT SUM(u.billing_amount) AS numerator
FROM usage_monthly u
JOIN customers c ON c.customer_id = u.customer_id
WHERE u.year_month = '2025-12'
  AND c.signup_date <= DATE '2025-12-31'
  AND (c.churn_date IS NULL OR c.churn_date > DATE '2025-12-31')
```

### 월별 해지 고객 수
```sql
SELECT strftime(churn_date, '%Y-%m') AS ym, COUNT(*) AS churned
FROM customers
WHERE churn_date IS NOT NULL
GROUP BY 1 ORDER BY 1
```

### 요금제별 월말 유지 고객
```sql
SELECT plan_type, COUNT(*) AS customers
FROM customers
WHERE signup_date <= DATE '2025-12-31'
  AND (churn_date IS NULL OR churn_date > DATE '2025-12-31')
GROUP BY 1 ORDER BY 2 DESC
```

---

## 자주 하는 실수

1. **`is_churned` 로 지난 달 유지 고객 세기**
   - 틀림: `WHERE is_churned = FALSE AND signup_date <= DATE '2025-01-31'`
   - 맞음: `WHERE signup_date <= DATE '2025-01-31' AND (churn_date IS NULL OR churn_date > DATE '2025-01-31')`
2. **해지 고객 청구까지 더하기**: `usage_monthly` 만으로 `SUM` 하면 그 달 해지 고객 청구가 들어간다
3. **2024년 월을 0으로 채우기**: 데이터가 없는 것이지 0이 아니다
