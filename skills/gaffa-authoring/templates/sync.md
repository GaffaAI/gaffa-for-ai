# Template: synchronous request

Use only when the developer wants a blocking call and the expected runtime is well under the plan's sync cap.
Set `"async": false` in the request body.
The response comes back on the same call, so there is no id to poll.

```bash
curl -sS -X POST https://api.gaffa.dev/v1/browser/requests \
  -H "X-API-Key: ${GAFFA_API_KEY}" \
  -H "Content-Type: application/json" \
  -H "User-Agent: gaffa-skill/1.0" \
  -d '{
    "url": "https://example.com",
    "proxy_location": "us",
    "async": false,
    "max_cache_age": 0,
    "settings": {
      "time_limit": 60000,
      "actions": [
        { "type": "capture_dom" }
      ]
    }
  }'
```

## Notes

- Synchronous requests return the result, or a 408 `system_timeout` if Gaffa does not answer within about 124 s.
  The sync cap is plan-tiered: 60,000 ms (60s) on Pay As You Go and Starter, 120,000 ms (2 min) on Startup and Growth.
  A higher `time_limit` is rejected with a 400 `time_limit_too_long` before the request runs.
  A request that hits its `time_limit` still answers 200, with `data.error` set to `request_timeout`.
  The async maximums differ: 60,000 ms (60s) on Pay As You Go and Starter, 120,000 ms (2 min) on Startup, 300,000 ms (5 min) on Growth.
  If the job can exceed the sync cap, prefer the async-poll template instead.
- A sync request sent while the plan's concurrency limit is reached is rejected with 429 `concurrency_limit_exceeded`, it is not queued.
  Wait the `Retry-After` seconds and resend, or use the async-poll template.
- Set the HTTP client read timeout above `time_limit` so the client does not abort a request that is still within its allowed runtime.
- Everything else (auth, `time_limit`, `record_request`, `max_cache_age`, `proxy_location`) behaves the same as the async pattern.
