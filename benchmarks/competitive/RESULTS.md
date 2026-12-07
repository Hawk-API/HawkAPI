# Competitive Benchmark Results

**Generated:** 2026-12-07T18:29:14+00:00  
**Config:** 10s × 64 connections × 4 wrk threads  
**Server:** Granian (1 worker, ASGI)  
**Tool:** wrk

## Summary — Throughput (Requests/sec, higher is better)

| Scenario | blacksheep | fastapi | hawkapi | litestar | sanic | starlette |
|---|---|---|---|---|---|---|
| body_validation | 20,194 | 10,826 | 28,907 🏆 | 15,066 | 15,972 | 22,790 |
| json | 52,514 | 22,100 | 53,634 🏆 | 22,874 | 20,549 | 47,151 |
| path_param | 49,628 | 21,257 | 51,636 🏆 | 23,105 | 20,507 | 42,394 |
| plaintext | 66,610 | 21,822 | 77,436 🏆 | 24,566 | 23,295 | 51,623 |
| query_params | 32,534 | 16,854 | 35,929 🏆 | 22,645 | 18,655 | 29,009 |
| routing_stress | 51,131 | 11,832 | 53,796 🏆 | 23,212 | 20,414 | 18,389 |

## p99 Latency (ms, lower is better)

| Scenario | blacksheep | fastapi | hawkapi | litestar | sanic | starlette |
|---|---|---|---|---|---|---|
| body_validation | 3.95 | 13.53 | 2.84 🏆 | 5.58 | 15.86 | 5.27 |
| json | 1.47 🏆 | 3.62 | 1.74 | 3.20 | 3.81 | 1.60 |
| path_param | 1.54 | 4.80 | 1.53 🏆 | 3.39 | 3.74 | 1.88 |
| plaintext | 1.36 | 3.70 | 1.34 🏆 | 2.95 | 3.28 | 1.52 |
| query_params | 2.29 | 5.69 | 2.09 🏆 | 3.65 | 4.61 | 2.59 |
| routing_stress | 1.53 | 7.06 | 1.46 🏆 | 3.11 | 13.26 | 4.70 |

## Detailed Results

### body_validation

| Framework | RPS | avg ms | p50 ms | p95 ms | p99 ms | errors |
|---|---:|---:|---:|---:|---:|---:|
| hawkapi | 28,907 | 2.20 | 2.22 | 2.45 | 2.84 | 0 |
| starlette | 22,790 | 2.81 | 2.77 | 3.15 | 5.27 | 0 |
| blacksheep | 20,194 | 3.17 | 3.02 | 3.72 | 3.95 | 0 |
| sanic | 15,972 | 4.20 | 3.69 | 5.28 | 15.86 | 0 |
| litestar | 15,066 | 4.26 | 4.00 | 5.23 | 5.58 | 0 |
| fastapi | 10,826 | 6.00 | 5.67 | 7.01 | 13.53 | 0 |

### json

| Framework | RPS | avg ms | p50 ms | p95 ms | p99 ms | errors |
|---|---:|---:|---:|---:|---:|---:|
| hawkapi | 53,634 | 1.18 | 1.19 | 1.33 | 1.74 | 0 |
| blacksheep | 52,514 | 1.21 | 1.23 | 1.35 | 1.47 | 0 |
| starlette | 47,151 | 1.35 | 1.36 | 1.48 | 1.60 | 0 |
| litestar | 22,874 | 2.79 | 2.94 | 3.06 | 3.20 | 0 |
| fastapi | 22,100 | 2.89 | 2.77 | 3.49 | 3.62 | 0 |
| sanic | 20,549 | 3.10 | 3.18 | 3.47 | 3.81 | 0 |

### path_param

| Framework | RPS | avg ms | p50 ms | p95 ms | p99 ms | errors |
|---|---:|---:|---:|---:|---:|---:|
| hawkapi | 51,636 | 1.23 | 1.24 | 1.37 | 1.53 | 0 |
| blacksheep | 49,628 | 1.28 | 1.30 | 1.42 | 1.54 | 0 |
| starlette | 42,394 | 1.50 | 1.51 | 1.65 | 1.88 | 0 |
| litestar | 23,105 | 2.75 | 2.68 | 3.28 | 3.39 | 0 |
| fastapi | 21,257 | 2.99 | 2.67 | 4.59 | 4.80 | 0 |
| sanic | 20,507 | 3.12 | 3.17 | 3.51 | 3.74 | 0 |

### plaintext

| Framework | RPS | avg ms | p50 ms | p95 ms | p99 ms | errors |
|---|---:|---:|---:|---:|---:|---:|
| hawkapi | 77,436 | 0.82 | 0.81 | 0.95 | 1.34 | 0 |
| blacksheep | 66,610 | 0.96 | 0.96 | 1.10 | 1.36 | 0 |
| starlette | 51,623 | 1.23 | 1.25 | 1.37 | 1.52 | 0 |
| litestar | 24,566 | 2.60 | 2.72 | 2.84 | 2.95 | 0 |
| sanic | 23,295 | 2.75 | 2.76 | 3.10 | 3.28 | 0 |
| fastapi | 21,822 | 2.91 | 2.84 | 3.57 | 3.70 | 0 |

### query_params

| Framework | RPS | avg ms | p50 ms | p95 ms | p99 ms | errors |
|---|---:|---:|---:|---:|---:|---:|
| hawkapi | 35,929 | 1.77 | 1.80 | 1.96 | 2.09 | 0 |
| blacksheep | 32,534 | 1.96 | 2.03 | 2.18 | 2.29 | 0 |
| starlette | 29,009 | 2.19 | 2.32 | 2.48 | 2.59 | 0 |
| litestar | 22,645 | 2.82 | 2.67 | 3.51 | 3.65 | 0 |
| sanic | 18,655 | 3.44 | 3.26 | 4.26 | 4.61 | 0 |
| fastapi | 16,854 | 3.79 | 3.18 | 5.51 | 5.69 | 0 |

### routing_stress

| Framework | RPS | avg ms | p50 ms | p95 ms | p99 ms | errors |
|---|---:|---:|---:|---:|---:|---:|
| hawkapi | 53,796 | 1.19 | 1.20 | 1.32 | 1.46 | 0 |
| blacksheep | 51,131 | 1.25 | 1.26 | 1.39 | 1.53 | 0 |
| litestar | 23,212 | 2.75 | 2.89 | 3.00 | 3.11 | 0 |
| sanic | 20,414 | 3.27 | 2.95 | 3.74 | 13.26 | 0 |
| starlette | 18,389 | 3.48 | 3.17 | 4.57 | 4.70 | 0 |
| fastapi | 11,832 | 5.40 | 4.89 | 6.91 | 7.06 | 0 |


## How HawkAPI Ranks

HawkAPI placement per scenario:

- body_validation: #1
- json: #1
- path_param: #1
- plaintext: #1
- query_params: #1
- routing_stress: #1
