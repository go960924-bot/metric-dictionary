# 지표

**기준은 `metrics/` 의 정의서다.** 이 파일은 찾기 쉽게 요약한 것이고, 정의서와 다르면 정의서를 따른다. 세기 전에 정의서 JSON을 다시 읽는다.

| 지표 | id | 공식 | 표 | 주의 |
|---|---|---|---|---|
| 신규 가입 고객 수 | `new_customers` | 가입일이 그 달 1일~말일인 고객 수 | `customers` | «첫 사용 월» 기준은 버렸다: 2025-01에 기존 고객 전원이 잡힌다 |
| 월말 유지 고객 수 | `month_end_customers` | 말일 기준 가입 상태 고객 수 | `customers` | `is_churned` 기준은 버렸다 |
| 활성 고객 비율 | `active_customer_rate` | 월말 유지 고객 중 `app_login_count >= 8` ÷ 월말 유지 고객 | `customers`, `usage_monthly` | 최소 표본 1,000 |
| 월 청구 합계 | `monthly_billing_total` | 월말 유지 고객의 그 달 `billing_amount` 합 | `customers`, `usage_monthly` | 수납 아님 |
| 고객당 매출 | `revenue_per_customer` | `monthly_billing_total` ÷ `month_end_customers` | (파생) | 2025-12: 1,436,855,200 ÷ 42,744 = 33,615원 |
| 상담 만족도 | `csat_satisfied_rate` | 그 달 접수 문의 중 설문 응답 문의에서 `csat >= 4` 비율 | `support_tickets`, `csat_survey` | 최소 표본 300. 문의 단위로 센다(고객 단위 아님). 2025-12: 594 ÷ 859 = 69.2% |

## 알려진 정의서 상태 (2026-11-26)

- `csat_satisfied_rate` 의 문장(분모 · 제외)과 `sql` 이 어긋나 있다. 숫자를 낼 때 어느 쪽을 따랐는지 밝힌다. 점검은 `/정의점검`.

## 정의서가 없는 지표

재문의율 · 해지율 · ARPU · 전환율 등은 정의서가 없다. 세지 말고 분자 · 분모 · 기간 · 거르기 · 제외를 먼저 묻는다.
