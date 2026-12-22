<div align="center">

# prometheus-speedtest-exporter

**Prometheus exporter for the Ookla Speedtest CLI, as a Docker image.**<br>
Track your internet download, upload, latency and packet loss in Grafana.

[![CI](https://github.com/BlackDark/prometheus-speedtest-exporter/actions/workflows/ci.yml/badge.svg)](https://github.com/BlackDark/prometheus-speedtest-exporter/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/BlackDark/prometheus-speedtest-exporter)](LICENSE)
[![Docker Pulls](https://img.shields.io/docker/pulls/blackdark93/prometheus-speedtest-exporter)](https://hub.docker.com/r/blackdark93/prometheus-speedtest-exporter)

[Configuration](docs/configuration.md) · [Contributing](CONTRIBUTING.md)

<img src="https://i.imgur.com/iIzWUre.png" alt="Grafana dashboard with speedtest download, upload and latency graphs" width="900">

</div>

## Why

A speed test run by hand shows one moment, not how your connection behaves over weeks.

- **Official CLI**: measurements come from Ookla's own Speedtest CLI.
- **You set the pace**: a test runs only when Prometheus scrapes.
- **Fixed server option**: compare results against the same server.
- **Dashboard included**: an example Grafana dashboard is in the repository.

## Install

```bash
docker run -d --rm -p 9469:9469 blackdark93/prometheus-speedtest-exporter:main
sleep 2
curl "http://localhost:9469/probe?script=speedtest"
```

Images are built for amd64 and arm64. A result takes about 15 to 30 seconds. Running the image accepts Ookla's license and GDPR terms. Then add it to Prometheus: [docs/configuration.md](docs/configuration.md#prometheus).

## Features

### Metrics

- **Bandwidth** for download and upload.
- **Latency and jitter**, idle and under load.
- **Packet loss** and test duration.

## More

- [Contributing](CONTRIBUTING.md): `mise run check`. Issues and PRs are welcome.

## Acknowledgments

This project is inspired by:

- [prometheus-speedtest-exporter](https://github.com/billimek/prometheus-speedtest-exporter/tree/master)
- [prometheus-speedtest-exporter](https://github.com/h2xtreme/prometheus-speedtest-exporter)
- [script_exporter](https://github.com/ricoberger/script_exporter)
- [docker-ookla-speedtest-cli](https://github.com/pschmitt/docker-ookla-speedtest-cli)

---

<p align="center">
<a href="https://github.com/BlackDark/prometheus-speedtest-exporter/issues/new">Report a bug</a> · License: <a href="LICENSE">Apache-2.0</a><br>
<sub>This project is not affiliated with Ookla.</sub>
</p>
