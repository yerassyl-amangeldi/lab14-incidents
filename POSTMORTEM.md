# Postmortem — payments 1.1.0: checkout failures for unionpay cards

*Blameless: this document describes how the system allowed the failure, not who made the change.*

## Summary

After payments was deployed as 1.1.0 at 15:26 UTC, every checkout paid with a `unionpay` card failed: payments returned 500 with "currency KZT not supported by the new unionpay client", and shop turned that into 502 for the customer. The first alert that paged was the checkout burn-rate alert at 16:14, after the error budget had been burning for about 48 minutes; the deploy was rolled back at 16:21. A planned 2-minute outage of payments (16:21–16:23) was run afterwards as a drill and showed the page for `TargetDown`.

## Impact

- **Failed checkouts:** about **470** checkouts returned 502 in the hour to 16:25 (`sum(increase(http_requests_total{job="shop",route="/api/checkout",status=~"5.."}[1h]))` = 472; total checkouts in the same hour 3 959). Of these, about 150 are from the 2-minute payments outage drill (16:22–16:24, per-minute increase 22 + 75 + 55), so about 320 are from the 1.1.0 window.
- **Duration:** 15:26 to 16:21, 55 minutes (rollback), and 16:21 to 16:25 for recovery from the drill.
- **Error budget (30 days, 99.5 %):** the budget is 0.5 % of checkouts. At the lab's traffic (about 65 checkouts per minute, about 2.8 M per 30 days), the budget is about 14 000 failed checkouts; about 470 failures is about **3 %** of the 30-day budget. This uses synthetic traffic, so treat the percentage as an estimate of the scale.
- **Data exposure:** payments 1.1.0 logged the full `card_number` in every request (about 3 620 log lines with a 16-digit number in the last hour). This is a separate, serious finding; see action items.

## Timeline (UTC, 2026-11-27)

| Time | Event | Evidence |
|---|---|---|
| 15:26:07 | Deploy: `PAYMENTS_VERSION=1.1.0 docker compose up -d payments` | Command log; `process_start_time_seconds` restart at this time |
| 15:26:32 | First checkout 502 notification | Webhook: `/everyone [FIRING] ErrorsDetected … route /api/checkout, status 502` |
| 15:26:37 | First payments 500 notification | Webhook: `/everyone [FIRING] ErrorsDetected … /api/pay, status 500` |
| 15:26 (approx.) | First error reason in logs: the same "currency KZT not supported" message as the 500s | Loki: `{service="payments"} \| json \| level="ERROR" \| msg != "request"`; I queried this after the fact and did not isolate the exact first line |
| 15:33–15:36 | `CheckoutBurnRateSlow` pending, then active at 15:36:46 (ticket) | `ALERTS{alertname="CheckoutBurnRateSlow"}` |
| 15:41 | Starter alert replaced; new Alertmanager routing applied | Config files, `amtool check-config` |
| 16:13–16:14 | `CheckoutBurnRateFast` pending, then **page** at 16:14:51: `5xx ratio 7.362 %` | Webhook `/pager`; `ALERTS{alertname="CheckoutBurnRateFast"}` |
| 16:21:11 | Rollback: `docker compose up -d payments` (1.0.0) | Command log; `changes(process_start_time_seconds{job="payments"}[1h])` = 2 |
| 16:21:39 | Drill: `docker compose stop payments` | Drill log |
| 16:22:47 | `TargetDown` on `/pager`: "payments is down" | Webhook `/pager [FIRING] TargetDown` |
| 16:23:43 | Drill: payments started | Drill log |
| ~16:29 | Checkout 5xx ratio back to 0 (5 m window) | `shop:checkout_error_ratio:rate5m` (see final check below) |

## Detection

- **Which alert told us first?** The slow burn-rate alert (ticket, 15:36), and the starter `ErrorsDetected` (page, 15:26). The starter alert was the first to notify, but it said only "errors!!!" with no route count, no ratio and no runbook.
- **Which were noise?** In the 1.1.0 window (15:26–15:41), 44 notifications were sent for one incident, most of them repeated every minute. About 11 were `/api/search` 500s, which are normal at the designed 0.5 % rate. The 1.0.0 window produced 12 notifications for single search 500s.
- **Which detected it best?** `CheckoutBurnRateFast` paged on the correct condition: sustained checkout failures with the burn rate above 14.4×. It fired 48 minutes after the deploy, because its 1 h window needs about 45 minutes at a 10 % error rate.

## Root cause

- The 1.1.0 payments client does not support the unionpay currency path. Every request with `card=unionpay` fails with HTTP 500. Logs: 328 payments 500s in the last hour, all with `card=unionpay` (`sum by (card) (count_over_time({service="payments"} | json | status >= 500 [1h]))`).
- The error is in the app code of payments 1.1.0 (`pay()`: `if VERSION == "1.1.0" and p.get("card") == "unionpay": ... return 500`). The lab's deploy had no test for this card type.
- Shop turns the upstream 500 into 502 (`checkout()`: `except urllib.error.HTTPError` → 502). From the customer's view, shop owns the error; from the code's view, payments causes it. The metrics show both: `sum by (job, route, status)` puts the 5xx on `job="payments"` (500) and `job="shop"` (502).
- The rollback took 55 minutes because nobody was paged until 16:14 and the rollback was then done after the page. The fast alert needs a 1 h window, so detection of a bad deploy with a 10 % error rate takes about 45 minutes by design.
- Card numbers in logs (secondary): payments 1.1.0 writes `card_number` on every request (`pay()`: `g.extra["card_number"] = p.get("card_number")`). `{service="payments"} |~ "[0-9]{16}"` returns about 3 620 lines in the last hour, all in 1.1.0.

## What went well

- The starter alert and the burn-rate alert both fired, so the problem was visible.
- The request_id was passed from shop to payments, so one LogQL query showed the whole path of one failed checkout.
- Rollback was followed by a return to 0 % errors (verified in the final check below).
- The drill showed `TargetDown` paging about 70 seconds after the stop (stopped 16:21:39, notified 16:22:47).

## What went badly

- The starter alert was noisy (one notification per minute per route), and it did not show the impact (no ratio, no count).
- The first real page came 48 minutes after the deploy. There was no canary and no deploy-time check.
- Card numbers were logged in production-like logs and stayed there for at least an hour; retention in `loki.yml` is 168 h, so they would stay for a week.

## Action items

| # | Action | Owner | Type |
|---|---|---|---|
| 1 | Add a test for each supported card type (including unionpay) to the payments test suite; block a release if any card type returns 5xx | Payments team (lab author) | prevent |
| 2 | Redact card data in logs: log only the last 4 digits, and add a CI check that rejects `card_number` in logging calls | Payments team | prevent |
| 3 | Canary the next payments release on 5 % of traffic; roll back automatically when the canary's 5xx ratio exceeds 5 % for 5 minutes | Platform team | prevent / mitigate |
| 4 | Replace `ErrorsDetected` with the `ServiceErrorRatioHigh` alert (done) and keep the burn-rate alerts as the only pages for checkout | Lab author (done) | detect |
| 5 | Add a short-window page on payments 5xx ratio (for example 20 % over 5 minutes) so a bad deploy pages in minutes, not 48 minutes | Lab author | detect |
| 6 | Reduce log retention for payments logs that may contain card data to 24 h, and rotate the existing lines | Security + payments | mitigate |
| 7 | Add the deploy time and version as an annotation on the Grafana dashboard so the correlation is visible without a query | Lab author | detect |

Action items 1 and 2 are the root cause fixes; 3 and 5 reduce the time to detect and mitigate; 4, 6 and 7 are covered by the changes made in this lab.

## Final check (in lab)

- At 16:31 UTC: `shop:checkout_error_ratio:rate5m` = **0.0**, and `rate(http_requests_total{job="shop",route="/api/checkout",status=~"5.."}[3m])` = **0.0**. The error ratio has returned to zero after the rollback and the drill.
- `CheckoutBurnRateSlow` is still firing at 16:31, because its 6 h window still contains the 1.1.0 period. It clears when the 6 h ratio drops below 3 % (about 16:50 at the current rate). This is expected; the runbook says the ticket closes only when the 6 h ratio is below 3 %.
- The fast-burn page was resolved by 16:31 (`CheckoutBurnRateFast` is no longer firing).
