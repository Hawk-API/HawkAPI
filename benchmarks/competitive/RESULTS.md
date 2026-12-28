# Competitive Benchmark Results

**Generated:** 2026-12-28T15:37:26+00:00  
**Config:** 10s × 64 connections × 4 wrk threads  
**Server:** Granian (1 worker, ASGI)  
**Tool:** wrk

## Summary — Throughput (Requests/sec, higher is better)

| Scenario | blacksheep | fastapi | hawkapi | litestar | sanic | starlette |
|---|---|---|---|---|---|---|
| body_validation | 13,179 | 8,283 | 19,339 🏆 | 9,980 | 10,991 | 14,957 |
| json | 37,902 | 14,898 | 41,259 🏆 | 17,647 | 15,714 | 29,411 |
| path_param | 34,159 | 11,783 | 36,844 🏆 | 16,313 | 15,707 | 26,562 |
| plaintext | 55,859 | 15,035 | 68,738 🏆 | 18,657 | 17,267 | 35,818 |
| query_params | 22,478 | 10,151 | 23,965 🏆 | 15,328 | 14,415 | 20,844 |
| routing_stress | 36,825 | 8,096 | 41,206 🏆 | 18,025 | 14,126 | 12,717 |

## p99 Latency (ms, lower is better)

| Scenario | blacksheep | fastapi | hawkapi | litestar | sanic | starlette |
|---|---|---|---|---|---|---|
| body_validation | 6.49 | 10.97 | 4.34 🏆 | 8.19 | 13.66 | 5.84 |
| json | 2.17 | 5.45 | 2.15 🏆 | 4.66 | 5.27 | 2.67 |
| path_param | 2.39 | 6.59 | 2.20 🏆 | 5.21 | 5.36 | 3.07 |
| plaintext | 1.54 | 5.54 | 1.35 🏆 | 4.43 | 4.82 | 2.26 |
| query_params | 3.54 | 7.58 | 3.26 🏆 | 5.29 | 5.99 | 4.01 |
| routing_stress | 2.23 | 9.13 | 2.02 🏆 | 4.63 | 12.59 | 6.19 |

## Detailed Results

### body_validation

| Framework | RPS | avg ms | p50 ms | p95 ms | p99 ms | errors |
|---|---:|---:|---:|---:|---:|---:|
| hawkapi | 19,339 | 3.28 | 3.27 | 3.78 | 4.34 | 0 |
| starlette | 14,957 | 4.29 | 4.15 | 5.09 | 5.84 | 0 |
| blacksheep | 13,179 | 4.85 | 4.72 | 5.94 | 6.49 | 0 |
| sanic | 10,991 | 5.89 | 5.54 | 6.89 | 13.66 | 0 |
| litestar | 9,980 | 6.41 | 6.26 | 7.61 | 8.19 | 0 |
| fastapi | 8,283 | 7.77 | 7.49 | 9.33 | 10.97 | 0 |

### json

| Framework | RPS | avg ms | p50 ms | p95 ms | p99 ms | errors |
|---|---:|---:|---:|---:|---:|---:|
| hawkapi | 41,259 | 1.55 | 1.54 | 1.79 | 2.15 | 0 |
| blacksheep | 37,902 | 1.69 | 1.69 | 1.94 | 2.17 | 0 |
| starlette | 29,411 | 2.16 | 2.17 | 2.43 | 2.67 | 0 |
| litestar | 17,647 | 3.60 | 3.62 | 4.39 | 4.66 | 0 |
| sanic | 15,714 | 4.08 | 4.09 | 4.94 | 5.27 | 0 |
| fastapi | 14,898 | 4.29 | 4.29 | 5.21 | 5.45 | 0 |

### path_param

| Framework | RPS | avg ms | p50 ms | p95 ms | p99 ms | errors |
|---|---:|---:|---:|---:|---:|---:|
| hawkapi | 36,844 | 1.73 | 1.74 | 1.98 | 2.20 | 0 |
| blacksheep | 34,159 | 1.86 | 1.87 | 2.13 | 2.39 | 0 |
| starlette | 26,562 | 2.39 | 2.42 | 2.71 | 3.07 | 0 |
| litestar | 16,313 | 3.92 | 3.90 | 4.91 | 5.21 | 0 |
| sanic | 15,707 | 4.08 | 4.07 | 4.94 | 5.36 | 0 |
| fastapi | 11,783 | 5.39 | 5.53 | 6.37 | 6.59 | 0 |

### plaintext

| Framework | RPS | avg ms | p50 ms | p95 ms | p99 ms | errors |
|---|---:|---:|---:|---:|---:|---:|
| hawkapi | 68,738 | 0.93 | 0.92 | 1.10 | 1.35 | 0 |
| blacksheep | 55,859 | 1.14 | 1.14 | 1.33 | 1.54 | 0 |
| starlette | 35,818 | 1.78 | 1.78 | 2.02 | 2.26 | 0 |
| litestar | 18,657 | 3.40 | 3.41 | 4.13 | 4.43 | 0 |
| sanic | 17,267 | 3.72 | 3.70 | 4.46 | 4.82 | 0 |
| fastapi | 15,035 | 4.25 | 4.24 | 5.30 | 5.54 | 0 |

### query_params

| Framework | RPS | avg ms | p50 ms | p95 ms | p99 ms | errors |
|---|---:|---:|---:|---:|---:|---:|
| hawkapi | 23,965 | 2.65 | 2.67 | 3.00 | 3.26 | 0 |
| blacksheep | 22,478 | 2.82 | 2.82 | 3.28 | 3.54 | 0 |
| starlette | 20,844 | 3.07 | 3.01 | 3.66 | 4.01 | 0 |
| litestar | 15,328 | 4.14 | 4.22 | 5.07 | 5.29 | 0 |
| sanic | 14,415 | 4.42 | 4.37 | 5.49 | 5.99 | 0 |
| fastapi | 10,151 | 6.30 | 6.25 | 7.32 | 7.58 | 0 |

### routing_stress

| Framework | RPS | avg ms | p50 ms | p95 ms | p99 ms | errors |
|---|---:|---:|---:|---:|---:|---:|
| hawkapi | 41,206 | 1.55 | 1.55 | 1.78 | 2.02 | 0 |
| blacksheep | 36,825 | 1.74 | 1.74 | 2.00 | 2.23 | 0 |
| litestar | 18,025 | 3.55 | 3.58 | 4.30 | 4.63 | 0 |
| sanic | 14,126 | 4.56 | 4.36 | 5.36 | 12.59 | 0 |
| starlette | 12,717 | 5.03 | 5.29 | 5.99 | 6.19 | 0 |
| fastapi | 8,096 | 7.90 | 8.01 | 8.64 | 9.13 | 0 |


## How HawkAPI Ranks

HawkAPI placement per scenario:

- body_validation: #1
- json: #1
- path_param: #1
- plaintext: #1
- query_params: #1
- routing_stress: #1
