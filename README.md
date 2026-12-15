Plain HTML + CSS, no manifest, no Dockerfile, no code (Harbour has no stack to detect here).
No data store and no env vars.
There is no `/healthz` or `/smoke` endpoint: static files cannot answer them, so only `GET /` (index.html) exists.
