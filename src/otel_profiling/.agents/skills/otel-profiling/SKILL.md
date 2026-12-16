---
name: otel-profiling
description: Use the otel-profiling Python library to collect CPU and wall-clock profiles and export them over OTLP, with optional links to OpenTelemetry traces.
---

# otel-profiling

Use this skill when adding or configuring continuous profiling with this library. Check the installed version and its documentation before relying on behavior that may have changed.

## Requirements and setup

- Python 3.15 or newer.
- Linux is required for the default `process` sampling mode. Other platforms use `thread` mode.
- The service must have an OTLP profiles receiver. Configure the normal OpenTelemetry SDK and exporter separately.
- Install the distribution with `pip install otel-profiling`.

The profiler is enabled only when `OTEL_PROFILES_EXPORTER=otlp`. For zero-code instrumentation, use the OpenTelemetry auto-instrumentation entry point:

```bash
export OTEL_PROFILES_EXPORTER=otlp
opentelemetry-instrument python app.py
```

Or explicitly instrument after configuring the tracer provider:

```python
from otel_profiling import ProfilingInstrumentor

ProfilingInstrumentor().instrument()
```

`ProfilingInstrumentor` can be instrumented unconditionally; it does nothing unless the profiles exporter is set to `otlp` and at least one profile type is configured. Call `uninstrument()` to stop it explicitly.

## Configuration

Arguments to `instrument()` override environment variables:

| Argument | Environment variable | Default |
|---|---|---|
| `tracer_provider` | — | Global OpenTelemetry tracer provider |
| `endpoint` | `OTEL_EXPORTER_OTLP_PROFILES_ENDPOINT` | `OTEL_EXPORTER_OTLP_ENDPOINT` with `/v1/profiles` appended, or `http://localhost:4318/v1/profiles` |
| `headers` | `OTEL_EXPORTER_OTLP_PROFILES_HEADERS` | `OTEL_EXPORTER_OTLP_HEADERS` |
| `sample_interval_millis` | `OTEL_PYTHON_PROFILING_SAMPLE_INTERVAL` | `10` |
| `export_interval_millis` | `OTEL_PYTHON_PROFILING_EXPORT_INTERVAL` | `10000` |
| `profile_types` | `OTEL_PYTHON_PROFILING_TYPES` | `("cpu", "wall")` |
| `span_links` | `OTEL_PYTHON_PROFILING_SPAN_LINKS` | `True` |
| `mode` | `OTEL_PYTHON_PROFILING_MODE` | `"process"` |

Use `cpu` to identify time spent executing and `wall` to include waits such as I/O and locks. Both types use the same samples. Values in the two interval settings are milliseconds.

The profile endpoint must accept OTLP HTTP/protobuf profiles; gRPC is not supported. Profile headers use comma-separated `key=value` pairs.

## Sampling modes and span context

- `process` starts a separate sampler interpreter on Linux. It can sample while the application owns the GIL, but requires the child process to read the application's memory. If it cannot start or read memory, the library warns and falls back to `thread`.
- `thread` samples in a background thread in the application. It is portable, but requires the GIL and can miss short CPU bursts or be starved by a busy asyncio loop.
- Span links require a tracer provider that supports `add_span_processor` (normally the OpenTelemetry SDK). Samples link to the active thread or asyncio task span. Thread-pool submissions inherit the submitting span.
- Set `span_links=False` or `OTEL_PYTHON_PROFILING_SPAN_LINKS=false` to disable span tracking and its context propagation patches.

## Troubleshooting

1. Confirm `OTEL_PROFILES_EXPORTER=otlp` is set in the process that runs the application.
2. Check the resolved profiles endpoint and headers, including the `/v1/profiles` path and receiver support for OTLP profiles.
3. Check logs for sampler startup, process-mode fallback, and export errors. If process mode is unavailable, verify the host permits the child to read the process memory or explicitly use `mode="thread"`.
4. If profiles arrive without trace/span IDs, verify the SDK tracer provider is configured before instrumentation and span links have not been disabled.
5. Remember that process mode is Linux-only, and the library relies on CPython's private `_remote_debugging` API. Consult the package README and current source for limitations and supported Python versions.
