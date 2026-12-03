# FastAPI Sliding-Window Rate Limiter

A FastAPI exercise implementing per-client-IP request throttling on a ping endpoint.

## Requirements

Python 3, fastapi, uvicorn; pytest and httpx for tests.

## Getting started

```bash
git clone https://github.com/MisaghMomeniB/fnc-task-ps.git
cd fnc-task-ps
pip install fastapi uvicorn pytest httpx
uvicorn task.main:app --reload
```

## Features and usage

GET /ping returns {"message":"pong"}. Up to five requests per IP are permitted in a rolling ten-second window; further requests return HTTP 429 with detail Rate limit exceeded. Try curl http://127.0.0.1:8000/ping repeatedly. Run python -m pytest task/tests for the included tests.

## Project structure

task/main.py — application; task/core/config.py — limit and window; task/middlewares/rate_limiter.py — middleware; task/services/rate_limit_service.py — locked deque storage; task/routes/ping.py — endpoint.

## Limitations and development notes

State is local to one process and disappears on restart. Multiple workers do not share limits. Behind a proxy, client IP handling must be configured securely. Idle IP entries are not globally evicted; consider a shared store and bounded retention for production.

## Contributing

Report issues with reproducible steps and submit focused pull requests describing the change and validation performed. Respect existing project licenses and attribution.
