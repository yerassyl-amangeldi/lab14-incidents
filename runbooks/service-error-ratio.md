# Runbook: ServiceErrorRatioHigh

**Fires when:** for 5 minutes, more than 5 % of a service's requests return 5xx, and the service handles more than 0.5 req/s (so a handful of errors at low traffic does not fire it).
**Severity:** ticket. It is not a page: the page comes from the checkout burn-rate alerts.

## 1. Confirm

- Ratio per service and route:
  `sum by (job, route, status) (rate(http_requests_total{status=~"5.."}[5m]))`
- Check whether the errors are continuing or were a short spike: look at the 5xx graph for the last 30 minutes.

## 2. Find the cause

- Which service causes the errors: payments returns 500, shop turns it into 502 for the customer.
  `{service="payments"} | json | level="ERROR" | msg != "request"`
- Did a deploy happen just before the errors? Check the deploy log and `changes(process_start_time_seconds{job="payments"}[1h])`.

## 3. Mitigate

- After a deploy: roll back with `docker compose up -d payments`.
- For a single bad route with no deploy: open an issue for the owning team, link the LogQL query.

## 4. Close

- The alert resolves on its own when the ratio is below 5 % for 5 minutes.
