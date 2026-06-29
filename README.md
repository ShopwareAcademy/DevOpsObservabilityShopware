# DevOpsObservabilityShopware

This project is part of the **DevOps** learning path of the Shopware Academy.

It shows the reference project state after the practical lab **Running a Local Observability Stack for Shopware**.

It demonstrates how to:

- Run a local Shopware training container with Docker Compose.
- Add Grafana, Prometheus, Loki, Tempo, Promtail, and the OpenTelemetry Collector.
- Provision Grafana data sources for Prometheus, Loki, and Tempo.
- Forward Docker container logs from the Shopware container to Loki with Promtail.
- Expose OpenTelemetry Collector metrics for Prometheus scraping.
- Send demo traces through the OpenTelemetry Collector to Tempo.
- Verify metrics, logs, and traces in Grafana Explore.

Tested for **Shopware 6.7**.

## Reference Project

This repository is an educational reference state for the Academy practical lab. It is meant for comparing your local result with a known working project state.

You do not need to run this project to use it as a reference. The most important files to compare are:

- `compose.yaml`
- `prometheus.yaml`
- `otel-collector.yaml`
- `tempo.yaml`
- `promtail.yaml`
- `grafana-datasources.yaml`

These files show the expected local observability wiring at the end of the lab.

It is not a production template. The images, open ports, anonymous Grafana access, local storage, and demo trace generation are intentionally simple for local learning.

## Optional: Run the Project Locally

If you want to run this reference project locally, you need Docker Desktop or another local Docker runtime with Docker Compose support.

Start the stack:

```bash
docker compose up -d
```

Open the Shopware administration:

```text
http://localhost:8080/admin
```

Adapt the storefront sales channel domain to:

```text
http://localhost:8080
```

Then open the storefront:

```text
http://localhost:8080
```

Open Grafana:

```text
http://localhost:3000
```

In Grafana, use **Explore** to verify the configured data sources:

- `Prometheus` with the query `up`.
- `Loki` with the query `{compose_service="shopware"}`.
- `Tempo` after sending demo traces with `telemetrygen`.

Generate demo traces:

```bash
docker compose run --rm telemetrygen
```

Stop the setup:

```bash
docker compose down
```

If you also want to remove anonymous volumes, run:

```bash
docker compose down -v
```

## Troubleshooting

If Shopware cannot start because port `80` is already in use, check that the Compose file maps Shopware to port `8080` on the host:

```yaml
ports:
  - "8080:80"
```

With this mapping, Shopware is available at `http://localhost:8080`.

If Prometheus shows `0` for OpenTelemetry Collector targets in the `up` query, inspect the collector logs:

```bash
docker compose logs otel-collector
```

If you changed `otel-collector.yaml`, restart the collector and Prometheus:

```bash
docker compose restart otel-collector prometheus
```

## License

MIT License.

You may use this project in commercial and professional projects.
It is provided as an educational example and comes without a warranty and without support.

## Contributing

This project is part of the Shopware Academy curriculum.
