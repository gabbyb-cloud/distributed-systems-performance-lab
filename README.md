# Distributed Systems Performance Lab

A local backend lab comparing database connection pooling, caching and dependency failure to understand API performance.

[Engineering reference and benchmark methodology](ENGINEERING_REFERENCE.md)

## What it demonstrates

- PostgreSQL connection pooling, Redis caching and database fallback.
- Performance measurement using throughput, average latency and tail latency.
- Deterministic tests for cache and data-access behavior.

<a name="results"></a>

## Engineering evidence

| Documented local experiment | Throughput |
| --- | ---: |
| PostgreSQL baseline | 223.45 req/s |
| PostgreSQL with pooling | 640.24 req/s |
| Redis cache hits | 652.08 req/s |
| Redis unavailable (database fallback) | 395.10 req/s |

Pooling improved measured throughput by approximately **187%** for this workload. Each experiment measured 200 requests at concurrency 10; repeated runs recorded zero measured errors. Eight tests use controlled substitutes for dependency operations.

**Stack:** Python · FastAPI · PostgreSQL · Redis · Docker · pytest.

## Run locally

Requirements: Python 3.14, Docker Compose and a shell. Follow [setup and benchmarking instructions](ENGINEERING_REFERENCE.md#quick-start).

## Scope

Historical, hardware-dependent local measurements; not production capacity. Mocked dependency tests do not verify real database/cache availability end to end. The current code differs from the historical baseline configuration. Preserve existing repository license terms and consult [full technical evidence](ENGINEERING_REFERENCE.md).
