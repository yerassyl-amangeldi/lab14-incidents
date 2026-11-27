# Runbook: Checkout error budget burn (CheckoutBurnRateFast / CheckoutBurnRateSlow)

**SLO:** 99.5 % of `/api/checkout` requests succeed (no 5xx), over 30 days.
**Error budget:** 0.5 % of 30 days = 216 minutes of "fully down" equivalent.
**Burn rate** = current 5xx ratio / 0.005. A burn rate of 1 uses the budget exactly over 30 days.

## Alerts

| Alert | Condition | Severity | Meaning |
|---|---|---|---|
| `CheckoutBurnRateFast` | 5xx ratio > 14.4 × 0.5 % over 1h **and** 5m | page | Budget gone in about 2 days. Act now. |
| `CheckoutBurnRateSlow` | 5xx ratio > 6 × 0.5 % over 6h **and** 30m | ticket | Budget gone in about 5 days. Fix in working hours. |

## 1. Confirm (2 min)

- Ratio now: `shop:checkout_error_ratio:rate5m`, `shop:checkout_error_ratio:rate1h` in Prometheus.
- Which service returns the errors: `sum by (job, route, status) (rate(http_requests_total{status=~"5.."}[5m]))`
- Which service causes them: `{service="payments"} | json | level="ERROR" | msg != "request"` in Loki.

## 2. Find what changed

- Last deploy or rollback time: `docker compose logs --since 2h payments | grep -i version` and the deploy log.
- Restart of payments: `changes(process_start_time_seconds{job="payments"}[1h])`.

## 3. Mitigate

- If the errors started at a deploy of `payments`: roll back.
  `docker compose up -d payments` (defaults to 1.0.0).
- Check the ratio returns to 0 (`shop:checkout_error_ratio:rate5m`) within 5 minutes.

## 4. Close

- Write the timeline in `POSTMORTEM.md`.
- Ticket for `CheckoutBurnRateSlow` is closed only when the 6h ratio is below 3 %.
