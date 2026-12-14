# log-helper — Pens log shipping & aggregation

**Chosen by compare:** `log-helper-datadog-vs-oss` (agentic-moment compare lab,
fixture `../site/compare/fixtures/log-helper-datadog-vs-oss.json` in the pen
tree — sibling repo `toxicwind/site` after extraction; rendered page:
`site/compare/log-helper-datadog-vs-oss.html`).

Extracted 2026-12-14 from the `agentic-moment` pen into its own private repo
(`toxicwind/log-helper`), boundary-only `git init` in place — paths unchanged.

Datadog is a proprietary isolate (semantic 0.000 vs every OSS candidate);
the OSS cluster (otel-collector / vector / signoz) shares a real semantic core
(0.13–0.16 semantic ratio). CanonicalGuess → **OpenTelemetry Collector** is the
base for this product.

## Doctrine

- **Dedupe-friendly**: every event carries a stable `dedupe_key`
  (`agent` + `event_id` or content-hash when unset); consumers upsert, never
  append blindly.
- **Data-framed**: JSON-lines only, schema-stable fields (see
  `schema/event-schema.json`); table/parquet-ready downstream.
- **Reactive**: Pens-ANOMALY-* / errors / warnings / dep drift are events
  with their own event_type — shipped, not swallowed.

## Layout

```
collector.yaml            # OTel collector config: OTLP/filelog -> argos/ES
schema/event-schema.json  # the Pens event frame (dedupe key, stable fields)
BUILD.bazel / MODULE.bazel / .bazelrc / .bazelversion
                          # fleet scaffold (filegroup glob over **)
LICENSE                   # MIT
```

## Quickstart

```bash
otelcol --config collector.yaml   # tail /var/log + agent JSON-lines -> argos :9200
```

Downstream: `argos` (ES-compatible :9200, bge-m3 lane) indexes the events.