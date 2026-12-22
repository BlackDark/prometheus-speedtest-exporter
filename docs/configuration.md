# Configuration

## Prometheus

To configure Prometheus, pass the script name as a parameter (`script`). It is recommended to use a long `scrape_interval` to minimize bandwidth usage.

Example configuration:

```yaml
scrape_configs:
  - job_name: 'speedtest'
    metrics_path: /probe
    params:
      script: [speedtest]
    static_configs:
      - targets: ['127.0.0.1:9469']
    scrape_interval: 60m
    scrape_timeout: 90s

  - job_name: 'script_exporter'
    metrics_path: /metrics
    static_configs:
      - targets: ['127.0.0.1:9469']
```

## Choosing a server

By default, Speedtest selects a nearby server automatically. To specify one manually, set the `SERVER_ID` environment variable in Docker Compose:

```yaml
speedtest:
  image: "blackdark93/prometheus-speedtest-exporter:main"
  restart: "on-failure"
  ports:
    - 9469:9469
  environment:
    - SERVER_ID=3855 # Example server ID for DTAC Bangkok
```

The metrics carry the server ID as a label. For a slow server, extend the `scrape_timeout`:

```yaml
- job_name: "speedtest"
  metrics_path: /probe
  params:
    script: [speedtest]
  static_configs:
    - targets: ['127.0.0.1:9469']
  scrape_interval: 60m
  scrape_timeout: 10m
```

Refer to this [searchable list](https://williamyaps.github.io/wlmjavascript/servercli.html) to find server IDs.

## Example output

```txt
# HELP script_success Script exit status (0 = error, 1 = success).
# TYPE script_success gauge
script_success{script="speedtest"} 1

# HELP script_duration_seconds Script execution time in seconds.
# TYPE script_duration_seconds gauge
script_duration_seconds{script="speedtest"} 11.471082

# HELP script_exit_code The exit code of the script.
# TYPE script_exit_code gauge
script_exit_code{script="speedtest"} 0

# HELP speedtester_ping_jitter Jitter in milliseconds.
# TYPE speedtester_ping_jitter gauge
speedtester_ping_jitter{server_id="31448"} 1.150

# HELP speedtester_ping_latency Average latency in milliseconds.
# TYPE speedtester_ping_latency gauge
speedtester_ping_latency{server_id="31448"} 8.346

# HELP speedtester_download_bandwidth Download bandwidth in bits per second.
# TYPE speedtester_download_bandwidth gauge
speedtester_download_bandwidth{server_id="31448"} 13397023

# HELP speedtester_upload_bandwidth Upload bandwidth in bits per second.
# TYPE speedtester_upload_bandwidth gauge
speedtester_upload_bandwidth{server_id="31448"} 4870315

# HELP speedtester_packet_loss Packet loss percentage.
# TYPE speedtester_packet_loss gauge
speedtester_packet_loss{server_id="31448"} 0
```

The exporter also reports latency low, high and interquartile mean, plus bytes and elapsed time per direction.

## Grafana

Import [speedtest-exporter.json](../speedtest-exporter.json). Its panels reference the Prometheus data source UID `QwO9QpDnz`; replace it in the file with the UID of your data source before importing, and delete the unused `st_hosts` variable, which still points to an InfluxDB data source.
