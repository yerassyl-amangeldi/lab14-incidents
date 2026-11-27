# lab14-incidents — ShopLab observability lab (Variant A)

Variant A: "Search is slow" (Task 1–5). See [REPORT.md](REPORT.md) for results and [POSTMORTEM.md](POSTMORTEM.md) for the incident review.

## Start

```bash
mkdir -p dashboards runbooks   # already present
docker compose up -d --build
docker compose ps              # 9 services, all Up
```

- Prometheus: http://localhost:9090
- Alertmanager: http://localhost:9093
- Grafana: http://localhost:3000 (dashboard "ShopLab — RED", folder `lab14`; no login, local lab only)
- Loki API: http://localhost:3100
- Webhook output (notifications): `docker compose logs -f webhook`

## Deploy and roll back payments

```bash
PAYMENTS_VERSION=1.1.0 docker compose up -d payments   # deploy
docker compose up -d payments                          # roll back to 1.0.0
```

## Notes

- `monitoring/rules.yml` and `monitoring/alertmanager.yml` are bind-mounted as single files. After editing them, restart the service: `docker compose restart prometheus alertmanager`.
- Alloy discovers containers at start and every 10 s (`refresh_interval` in `monitoring/config.alloy`).

## Stop

```bash
docker compose down
docker image rm shoplab-app:1
```
