# Metrics endpoint

`sightglass serve --metrics --port <n>` serves the current figures in the Prometheus text format, so a local Prometheus, Grafana Agent or any scraper can record them. Everything here is true of `main` at b109a19. The code is [`Sources/SightglassCLI/Metrics.swift`](https://github.com/lvlohammadi/sightglass/blob/main/Sources/SightglassCLI/Metrics.swift).

## Starting it

```sh
sightglass serve --metrics --port 9464
```

| Option | Meaning |
|---|---|
| `--metrics` | Required: the only thing `serve` offers |
| `--port <n>` | Required: the port, 1024 to 65535 |
| `--interval <s>` | Seconds between samples (1 to 60, default 5) |

It prints `Serving http://127.0.0.1:<n>/metrics (loopback only). Ctrl-C stops.` and runs until stopped. A missing `--metrics` or `--port`, a port below 1024 or an interval outside 1 to 60 is a usage error (exit 64). A port that cannot be bound exits 1.

## What it listens on

- `127.0.0.1` only. The listener is bound to the IPv4 loopback address and accepts local connections only; another machine cannot reach it.
- Nothing listens unless this command runs. The app never starts it.
- `GET /metrics` answers with `Content-Type: text/plain; version=0.0.4`. Any other request gets `404` and the line "Not found: only GET /metrics is served".
- Each connection is closed after one answer.

## Where the figures come from

The command runs its own sampler (the same engine the app uses), every `--interval` seconds; it does not read the app's sample. A scrape returns the last sample taken. Before the first sample is taken the body is empty. Rates need two samples, so rate figures appear from the second sample on.

## Metrics

Every family is a `gauge`.

| Metric | Labels | Meaning |
|---|---|---|
| `sightglass_cpu_usage_ratio` | | Share of all CPU cores busy, 0 to 1 |
| `sightglass_cpu_user_ratio` | | Share of all CPU cores in user code |
| `sightglass_cpu_system_ratio` | | Share of all CPU cores in the kernel |
| `sightglass_load_average` | `period` = `1m`, `5m`, `15m` | Load average |
| `sightglass_memory_total_bytes` | | Physical memory |
| `sightglass_memory_used_bytes` | | Memory in use, as Activity Monitor counts it |
| `sightglass_memory_compressed_bytes` | | Memory held by the compressor |
| `sightglass_swap_used_bytes` | | Swap in use |
| `sightglass_memory_pressure` | `level` | 1 for the current memory pressure level |
| `sightglass_network_receive_bytes_per_second` | | Bytes received per second on the primary interfaces |
| `sightglass_network_transmit_bytes_per_second` | | Bytes sent per second on the primary interfaces |
| `sightglass_disk_read_bytes_per_second` | | Bytes read from disk per second |
| `sightglass_disk_write_bytes_per_second` | | Bytes written to disk per second |
| `sightglass_gpu_usage_ratio` | | GPU device utilisation, 0 to 1 |
| `sightglass_gpu_power_watts` | | GPU power from its energy counter |
| `sightglass_system_power_watts` | | Whole-machine power |
| `sightglass_battery_charge_ratio` | | Battery charge, 0 to 1 (only on a Mac with a battery) |
| `sightglass_cpu_temperature_celsius` | | Mean CPU core temperature |
| `sightglass_self_cpu_cores` | | CPU use of the `serve` process itself, in cores |
| `sightglass_owner_cpu_cores` | `kind`, `owner` | CPU use per owner (app, agent, runtime), in cores |
| `sightglass_owner_memory_bytes` | `kind`, `owner` | Memory per owner |
| `sightglass_owner_energy_watts` | `kind`, `owner` | CPU energy per owner |

Rules:

- **Unavailable readings are left out**, never written as 0. A scrape that lacks a metric means it could not be read on that sample (for example, temperature on a Mac whose sensors are not read, or a rate before the second sample).
- **Estimates carry `estimated="true"`** as an extra label.
- **Owners:** at most the first 50 owners of the sample. `kind` is the owner kind: `containerRuntime`, `modelServer`, `agentSession`, `app`, `extension`, `process`, `system` or `other` and `owner` is its name. Label values are escaped as the format requires (backslash, double quote, newline).
- Whole numbers are written without a decimal point.

Example (abridged, from the golden test file, whose owner names are anonymised tokens):

```text
# HELP sightglass_cpu_usage_ratio Share of all CPU cores busy, 0 to 1
# TYPE sightglass_cpu_usage_ratio gauge
sightglass_cpu_usage_ratio 1
# HELP sightglass_load_average Load average over 1, 5 and 15 minutes
# TYPE sightglass_load_average gauge
sightglass_load_average{period="1m"} 46.43505859375
sightglass_load_average{period="5m"} 34.486328125
sightglass_load_average{period="15m"} 30.34375
# HELP sightglass_memory_pressure 1 for the current memory pressure level
# TYPE sightglass_memory_pressure gauge
sightglass_memory_pressure{level="warning"} 1
# HELP sightglass_owner_cpu_cores CPU use per owner (app, agent, runtime), in cores
# TYPE sightglass_owner_cpu_cores gauge
sightglass_owner_cpu_cores{kind="app",owner="c31"} 5.429113948089424
sightglass_owner_cpu_cores{kind="system",owner="macOS"} 0.11811512508348508
```

## Known fault at b109a19

In the golden file `Tests/SightglassCLITests/Golden/metrics.txt`, `sightglass_memory_used_bytes`, `sightglass_memory_compressed_bytes` and `sightglass_swap_used_bytes` read values such as `8.0417912617e-314`, while `sightglass vitals` on the same fixture shows 15.2 GB in use and 6.5 GB of swap. The three gauges convert a byte count to a number in a way that yields a meaningless value. Do not rely on them until this is fixed. `sightglass_memory_total_bytes` is correct.

## Scrape configuration

```yaml
scrape_configs:
  - job_name: sightglass
    scrape_interval: 15s
    static_configs:
      - targets: ["127.0.0.1:9464"]
```

The scraper must run on the same Mac.

## Not checked

The endpoint was not scraped by a real Prometheus server for this page. The output format is covered by the golden test (`GoldenOutputTests`) and the listener by unit tests.

See also [[Command-line tool]], [[Privacy and permissions]], [[Capture]].
