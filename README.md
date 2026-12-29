# Apple MLX and MacMon Metrics

See how hard your Macs work when they serve AI models. This Cribl Stream Pack turns raw samples from
Apple MLX model servers and [MacMon][macmon] into clean metrics for Splunk or any other metrics Destination.

## About this Pack

- **One format:** MLX and MacMon samples arrive in different shapes and leave as native Cribl metrics.
- **Whole Mac:** load, memory, swap, CPU, and disk use for each host.
- **Apple silicon:** power, temperature, fan speed, and GPU use from MacMon, with every label kept as a dimension.
- **Model servers:** memory, threads, and CPU use, added up for each group of processes every 10 seconds.
- **Clean data:** samples without a real number are dropped.

The Pack has no Sources or Destinations. You connect it to your own.

## Deployment

You need Cribl Stream 4.16 or later.

### Installation

1. Download [the latest release][latest], `cc-stream-apple-mlx-metrics.crbl`.
2. In your Worker Group, go to **Processing** > **Packs**. Select **Add Pack** > **Import from File**, and choose the file.
3. Open the Pack and go to **Knowledge** > **Variables**. Set `splunk_metrics_index` to your Splunk metrics index.
   The default is `llm_metrics`.

### Usage

1. Go to **Routing** > **Data Routes** and add a Route with this filter:

   ```js
   sourcetype=='mlx:metrics' || job=='macmon' || _metric=='judge_process_start_time_seconds'
   ```

2. Select the Pack as the Route's Pipeline and your metrics Destination as its Destination.
3. Commit and deploy.
4. Look for `node_load5` or `macmon_cpu_power_watts` in your metrics index.

**Keep the filter narrow.** The Pack drops every event it does not recognize, so a filter of `true` would lose your other data.

## What goes in, what comes out

**Mac health:** events with `sourcetype=mlx:metrics` and any of these fields. Each field becomes a metric with `host` as its dimension.

- Load: `node_load1`, `node_load5`, `node_load15`
- Memory: `node_memory_used_bytes`, `node_memory_used_percent`, `node_memory_swap_used_bytes`
- CPU: `node_cpu_percent_active_all`
- Disk: `node_filesystem_size_bytes_all`, `node_filesystem_used_percent_all`

**MLX samples:** events with `sourcetype=mlx:metrics`, `_metric`, and `_value`. The metric takes its name from `_metric`.
All other fields become dimensions, except those whose name starts with `_`. Process samples keep only the fields that identify
the process, such as `model` and `process_pid`.

**MacMon samples:** events with `job=macmon` from a Prometheus scrape. The metric takes its name from `__name__`, and all labels
become dimensions. If `host` is missing, it comes from `instance`. For example, this sample:

```json
{"__name__": "macmon_fan_speed_rpm", "_value": "1200", "fan": "fan0", "instance": "mac.example.com:9090", "job": "macmon"}
```

becomes the metric `macmon_fan_speed_rpm` with the value `1200` and the dimensions `host=mac.example.com` and `fan=fan0`.

**Process groups:** events with `_metric=judge_process_start_time_seconds`. The Pack adds them up by `host` and `process_set` into
`process_resident_memory_bytes`, `process_num_threads`, and `process_cpu_usage`.
Once a minute, each process also reports `process_write_bytes_total` and `process_read_bytes_total` with its `process_pid`.
Both count from the start of the process. To see what a group writes, add up the increases:

```promql
sum by (host, process_set) (increase(process_write_bytes_total[1h]))
```

## Upgrades

Import the new release over the old one. If you changed the Pack, Cribl Stream blocks the overwrite. Import the new release
under another name, copy your changes over, and then point your Route to it.

## Release Notes

Every version is listed in the [changelog][changelog].

## Contributing to the Pack

Open a pull request. You need Node.js 20 or later, pnpm, and Docker.

```sh
make install     # test tools
make docker-up   # local Cribl for the tests
make test
make lint
make build       # the .crbl file
```

The [development guide][development] has the details.

## License

[Apache License 2.0][license]

[changelog]: https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/blob/main/CHANGELOG.md
[development]: https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/blob/main/docs/development.md
[latest]: https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/releases/latest/download/cc-stream-apple-mlx-metrics.crbl
[license]: https://github.com/jpe-cribl/cc-stream-apple-mlx-metrics/blob/main/LICENSE
[macmon]: https://github.com/vladkens/macmon
