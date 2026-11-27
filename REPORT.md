# Lab 14 — Observability: incidents, alerts, SLOs and logs (Variant A)

All times are UTC, 2026-11-27. All numbers come from the local stack (Prometheus 3.16, Alertmanager 0.35, Loki 3.6, Alloy 1.22, Grafana 13.3) and are reproducible with the queries below. Traffic is synthetic (`app/traffic.py`, about 3 requests per second).

**Timeline of the lab run**

| Time | Event |
|---|---|
| 15:11 | Stack started, payments 1.0.0 |
| 15:26:07 | `PAYMENTS_VERSION=1.1.0 docker compose up -d payments` (deploy) |
| 15:41 | Starter alerts replaced, Alertmanager routing fixed (Task 3) |
| 16:21:11 | `docker compose up -d payments` (rollback to 1.0.0) |
| 16:21:39–16:23:43 | Outage drill: `docker compose stop payments`, 2 min, then start |

Variant A was chosen. Variant B was not done.

---

## Task 1 — "Search is slow"

**PromQL: p50, p95 and average latency per route (job="shop", 10 m window)**

```promql
histogram_quantile(0.5, sum by (route, le) (rate(http_request_duration_seconds_bucket{job="shop"}[10m])))
histogram_quantile(0.95, sum by (route, le) (rate(http_request_duration_seconds_bucket{job="shop"}[10m])))
sum by (route) (rate(http_request_duration_seconds_sum{job="shop"}[10m])) / sum by (route) (rate(http_request_duration_seconds_count{job="shop"}[10m]))
```

| route | p50 | p95 | average |
|---|---|---|---|
| /api/search | 0.045 s | 1.55 s | 0.139 s |
| /api/checkout | 0.068 s | 0.097 s | 0.065 s |

The average (0.139 s) and the p50 (0.045 s) both look healthy. The p95 (1.55 s) shows that one search in twenty waits more than 1.5 seconds. The average hides it because most searches are fast.

**PromQL: share of /api/search slower than 0.5 s (le="0.5" bucket)**

```promql
1 - (sum(rate(http_request_duration_seconds_bucket{job="shop",route="/api/search",le="0.5"}[10m]))
     / sum(rate(http_request_duration_seconds_count{job="shop",route="/api/search"}[10m])))
```

Result: **0.083 (about 8.3 %)** of searches are slower than 0.5 s.

**LogQL: slow searches with duration and query text**

```logql
{service="shop"} | json | path="/api/search" and duration_ms > 500
{service="shop"} | json | path="/api/search" | line_format "{{.duration_ms}}ms q={{.query}}"
```

Examples of the output:

```
994.8ms  q='tea phone phone lamp book kazakh'
1414.5ms q='kazakh pen book tea phone shoes'
1398.2ms q='shoes chair shoes kazakh bag chair'
1389.3ms q='laptop phone pen pen book shoes'
```

**The pattern:** every slow search has a query longer than 20 characters. The app sleeps 0.9–1.4 s when `len(q) > 20` (`app.py`, `search()`). In the last 15 minutes, 13 of 13 searches slower than 500 ms were long queries.

**Bonus — LogQL metric query that proves the pattern**

```logql
sum(count_over_time({service="shop"} | json | path="/api/search" | duration_ms > 500 [15m]))   # 25
sum(count_over_time({service="shop"} | json | path="/api/search" [15m]))                        # 317
```

25 of 317 searches (7.9 %) were slow in the 15-minute window. The share of long queries has the same order of magnitude (13 of 153 searches in an earlier window, 8.5 %). Splitting the average duration by query length (`| label_format long=...`) was not repeated for the report.

**Explain — why does the average look fine while some users wait more than a second?**
The average is the total time divided by the number of requests. About 92 % of searches are fast, so the average stays near 0.14 s even though 8 % of searches take 1–1.5 s. Percentiles show the distribution; the average does not.

**Explain — why both metrics and logs?**
Metrics show *where* and *how much*: the p95 is high on `/api/search` only. Logs show *what*: each slow line contains the query text, and the pattern is visible only there. Neither alone answers "why" with a fix.

---

## Task 2 — SLO for checkout and burn-rate alerts

**Error budget:** 0.5 % of 30 days = 0.005 × 43 200 min = **216 minutes** of "fully down" per 30 days.

**Recording rules** (`monitoring/rules.yml`, group `checkout_slo`):
`shop:checkout_error_ratio:rate5m`, `rate30m`, `rate1h`, `rate6h` — ratio of `status=~"5.."` to all `/api/checkout` requests.

**Alerts** (`monitoring/rules.yml`):
- `CheckoutBurnRateFast` — `(ratio 1h > 14.4 × 0.005) and (ratio 5m > 14.4 × 0.005)`, severity `page`, `runbook_url: runbooks/checkout-slo.md`.
- `CheckoutBurnRateSlow` — `(ratio 6h > 6 × 0.005) and (ratio 30m > 6 × 0.005)`, severity `ticket`, same runbook.

Validation: `promtool check rules` → SUCCESS, 8 rules.

**Runbook:** `runbooks/checkout-slo.md`.

**What fired**

- `CheckoutBurnRateSlow` (ticket): active from 15:36:46 (`ALERTS{alertname="CheckoutBurnRateSlow"}`), burn rate about 6.1.
- `CheckoutBurnRateFast` (page): notification on `/pager` at **16:14:51** with `Checkout 5xx ratio 7.362 % over 1h and 5m`, i.e. burn rate 7.362 / 0.5 = **14.7**. At 16:21 (just before rollback) the 1 h ratio was 8.44 %, burn rate 16.9.

Deviation: the lab asked for a 30–40 minute window at 1.1.0. I kept 1.1.0 for 55 minutes (15:26–16:21), because the fast-burn alert needs its 1 h window to exceed 7.2 %, which takes about 45 minutes of 10 % errors.

**Explain — why alert on burn rate instead of "error ratio > 0.5 %"?**
A fixed 0.5 % ratio is the budget itself, so it fires after the budget is already spent. A burn rate says how fast the budget is being spent: 14.4× means the whole 30-day budget would be gone in 2 days. The alert is tied to the business target, not to an arbitrary threshold.

**Explain — why two windows per alert?**
The long window (1 h or 6 h) gives certainty that the problem is real and not a blip. The short window (5 m or 30 m) makes the alert stop quickly after the problem is fixed. Without the short window, the alert keeps firing for up to an hour after the rollback.

**Explain — why didn't the fast-burn alert fire soon after the deploy?**
The error ratio jumped at 15:26 (about 10 %), but the fast alert needs the 1 h average above 7.2 %. A 1 h average of 10 % needs about 45 minutes of 1.1.0 traffic to reach the threshold, so it fired at 16:14, about 48 minutes after the deploy. The slow alert, with its 6 h/30 m windows, fired earlier (15:36) because the 30 m window reacts faster. Both windows are required for the page: the long window keeps a short spike from paging, and the short window keeps the alert from firing after the problem is already over.

---

## Task 3 — The noisy alert

**Before: starter config** (`ErrorsDetected`: `rate(http_requests_total{status=~"5.."}[1m]) > 0`, `group_by: ["..."]`, `repeat_interval: 1m`, all to `/everyone`).

Counts from the webhook log (`docker compose logs -t webhook`), grouped by time window:

| Window | Payments | Notifications | FIRING | What they were |
|---|---|---|---|---|
| 15:11–15:26 (1.0.0) | 1.0.0 | 12 | 7 | `ErrorsDetected` on `/api/search` status 500 (the 0.5 % search errors) |
| 15:26–15:41 (1.1.0) | 1.1.0 | 44 | 37 | 13 × `/api/checkout` 502, 13 × `/api/pay` 500, 11 × `/api/search` 500 |

Which needed a human: the search 500s are normal background noise (0.5 % by design, `app.py`). The checkout/pay notifications were one real incident, but sent again every minute, so one incident produced 26 notifications with no number and no link to a runbook.

**The fix**

- `ServiceErrorRatioHigh`: `sum by (job) 5xx / sum by (job) all > 0.05 and on (job) traffic > 0.5 req/s`, `for: 5m`, severity `ticket`, summary with the percentage, `runbook_url: runbooks/service-error-ratio.md`. This alert has a ratio, a minimum traffic floor, a `for:` duration, is per service (by `job`), and has a summary with the number.
- `alertmanager.yml`: `group_by: [alertname, job]`, `group_wait: 30s`, `group_interval: 5m`, `repeat_interval: 4h`, and a `severity="page"` route to `/pager` with `repeat_interval: 30m`; everything else goes to `/tickets`.
- `amtool check-config` → 2 receivers, 0 errors.

**After** (15 minutes at 1.1.0 with the new config, 15:41–15:56):

| Window | Notifications | FIRING | Destination |
|---|---|---|---|
| 15:26–15:41 (before) | 44 | 37 | `/everyone` |
| 15:41–15:56 (after) | 4 | 4 | 2 × `/everyone` (old `ErrorsDetected`, sent before the new rules loaded), 2 × `/tickets` (`ServiceErrorRatioHigh` payments, `CheckoutBurnRateSlow`) |

The 2 old notifications came from the restart of Prometheus and Alertmanager at 15:41, which is when the new configuration was applied. From 15:41 on, none of the new alerts paged, and the only page was the burn-rate page at 16:14, which was a real incident.

Note: the before and after windows are the same length and the same version (1.1.0), but the traffic is synthetic, so the counts are not an exact replay.

**Explain — what is alert fatigue and why is it dangerous?**
When alerts fire often and mostly without need, people stop reading them or mute the channel. The "everybody mutes it" comment in the starter file is exactly that. The danger is that the real alert is muted with the noise.

**Explain — what makes an alert actionable?**
It says what is wrong (a service and a number), how bad it is (a threshold, a burn rate), whom it goes to (a severity route), and what to do (a `runbook_url`). It should fire only when a human has to do something.

**Explain — why does a single 500 on /api/search not deserve a page?**
The search route has a 0.5 % error rate by design. One 500 is one failed user request out of hundreds; it does not hurt the SLO (the SLO for search is latency, not errors). A page wakes someone up for a problem that needs action; a single 500 needs none.

---

## Task 4 — Follow one checkout across two services

**Found a failing checkout in the shop logs (LogQL):**

```logql
{service="shop"} | json | status=502
```

Example: `request_id=ac8a1f3462634bdf`, 15:41:19, card `unionpay`, `upstream_status: 500`.

**Trace by request_id (one LogQL query across both services):**

```logql
{service=~"shop|payments"} |= "ac8a1f3462634bdf"
```

Output (3 lines):

Exact lines (shortened only at the end of each line):

```
payments 15:41:19.347 ERROR version=1.1.0 msg="currency KZT not supported by the new unionpay client" request_id=ac8a1f3462634bdf
payments 15:41:19.348 ERROR version=1.1.0 msg="request" POST /api/pay status=500 duration_ms=43.9 card=unionpay amount=63319 card_number=0235285634251815 ...
shop     15:41:19.350 ERROR version=1.0.0 msg="request" POST /api/checkout status=502 duration_ms=49.1 card=unionpay upstream_status=500 ...
```

Note: the `card_number` field is written into the payments log line in 1.1.0 (see Notes). The `version` field is the version of the service that wrote the line: `shop` is 1.0.0 and `payments` is 1.1.0.

**Own request with a chosen ID:**

```bash
curl -si -X POST localhost:8000/api/checkout -H 'X-Request-ID: lab-student-1' \
  -H 'Content-Type: application/json' \
  -d '{"card":"unionpay","amount":1000,"card_number":"4000000000000000"}'
```

Response: `HTTP/1.1 502`, `X-Request-ID: lab-student-1`. Found with `{service=~"shop|payments"} |= "lab-student-1"` (3 lines, same structure as above).

**Where the ID is passed on** — `app/app.py`, `checkout()`:

```python
req = urllib.request.Request(f"{PAYMENTS_URL}/api/pay", data=json.dumps(order).encode(),
                             headers={"Content-Type": "application/json",
                                      "X-Request-ID": g.request_id})  # pass it on!
```

If this header were missing, payments would generate its own ID in `before_request` (`uuid.uuid4().hex[:16]`). The shop's line and the payments' line would then have different IDs, and the two services would look like two unrelated events.

**Explain — why is `service` a Loki label but `request_id` is not?**
Loki labels define streams. A label must have few distinct values: `service` has 3 values (shop, payments, …). `request_id` is unique per request, so every request would create a new stream; Loki's index and memory would grow without limit. `request_id` stays in the log line and is found with a line filter (`|=`) or parsed with `| json`.

**Explain — how does a request_id turn logs from two services into one story? What would a trace add?**
The same ID appears in both services' lines, so one query gives the whole path of a request. A trace (OpenTelemetry) would add the timing of each hop (how long the shop waited for payments) and the parent–child structure, which a log search cannot show directly.

---

## Task 5 — The dashboard, as code

File: `dashboards/shoplab.json` (uid `shoplab-red`, title "ShopLab — RED"). Grafana loaded it from the folder via `monitoring/grafana/dashboards/provider.yml` (folder `lab14`).

Panels:
1. **Rate by service/route** — `sum by (job, route) (rate(http_requests_total[1m]))`, unit `req/s`, y-axis from 0.
2. **5xx ratio by service** — `percentunit`, y-axis from 0.
3. **p95 latency by route** — `histogram_quantile(0.95, …)`, unit `s`, y-axis from 0.
4. **Checkout error budget: burn rate** — `shop:checkout_error_ratio:rate1h / 0.005` and `rate6h / 0.005`, plus constant series `vector(14.4)` and `vector(6)` as threshold lines.
5. **Errors in logs (Loki)** — `{service=~"shop|payments"} | json | level="ERROR"`.

Note: the threshold lines are constant series (`vector(14.4)`, `vector(6)`), not Grafana threshold markers. This keeps them in the query so they appear in the legend and the export.

Check: after `docker compose down && docker compose up -d`, all 9 services came up and Grafana loaded "ShopLab — RED" with its 5 panels without any manual import.

**Explain — why keep dashboards in git?**
A dashboard is code that people depend on in an incident. In git it has history (who changed the 14.4 line and why), review, and it can be restored after a Grafana reset. Clicking in the Grafana UI leaves no trace.

**Explain — who is each row for?**
- Row 1 (rate, errors, p95): the on-call engineer, first look at "is it broken and where".
- Row 2 (burn rate): the SLO owner and the on-call engineer deciding page vs ticket.
- Row 3 (logs): the engineer debugging, after the metrics have shown where.

---

## Notes

- Variant B was not done (only one variant is required).
- Security observation, not part of the task: payments 1.1.0 writes the full `card_number` into the log line (`pay()` in `app.py`, `g.extra["card_number"]`). My own test request (`lab-student-1`) with a card number is in the logs. This is exactly the kind of leak the Variant B Task 4 is about; the fix there would be to log only the last 4 digits.
- The starter `rules.yml` and `alertmanager.yml` were changed in place. Files bind-mounted into containers need the container restarted after an edit (the editor replaces the file, so the container keeps the old one).

---

## Screenshots and evidence

- `screenshots/grafana-shoplab-red.jpg` — dashboard "ShopLab — RED" (Task 5), taken after the final restart: rate, 5xx ratio, p95, burn-rate threshold lines and the Loki error log panel.
- `screenshots/prometheus-burn-rate-after-recreate.jpg` — Prometheus graph of `shop:checkout_error_ratio:rate1h / 0.005` after the stack was recreated. It shows only zeros because the incident-period data was lost (see below).
- `screenshots/alertmanager-no-active-alerts.jpg` — Alertmanager with no active alerts after the drill and the rollback.
- `evidence/webhook-log-until-1541.txt` and `evidence/webhook-log-until-1556.txt` — `docker compose logs -t webhook` saved before the stack was recreated. These are the source of the Task 3 counts.
- `evidence/drill-notifications.txt` — the two notifications from the drill (`CheckoutBurnRateFast` on `/pager` at 16:14:51, `TargetDown` on `/pager` at 16:22:47).

**Data loss, important:** Prometheus and Loki have no volumes in `compose.yaml`, so `docker compose down && docker compose up -d` (run at 16:27 to test the dashboard) erased their data, including the 15:26–16:21 incident period. This is why the screenshot of the incident graph could not be taken, and why the evidence above is saved as text. A real setup would keep TSDB and Loki data on a volume.

**Rule fix made during the screenshot check:** the recording rules returned no value when there were no 5xx errors (an empty numerator makes the division empty). Each numerator now uses `or vector(0)`, so the ratio is 0 when the service is healthy. Verified: `shop:checkout_error_ratio:rate5m` = 0.0, `rate1h / 0.005` = 0.0, `rate6h` = 0.0.
