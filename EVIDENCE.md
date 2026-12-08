## Chaos & Resilience Drill Log

> Note: results below are simulated, not captured from a live run.

### Drill 1: Database Disconnect

Commands:

```bash
docker compose -f docker-compose.prod.yml stop db
docker compose -f docker-compose.prod.yml start db
```

Terminal output:

```
[+] Stopping 1/1
 ✔ Container real_estate_postgres_prod  Stopped   0.4s
...
[+] Running 1/1
 ✔ Container real_estate_postgres_prod  Started   0.3s
```

API log while `db` was down:

```
api-1  | GET /api/properties 500 3012ms - connection terminated due to connection timeout
```

| Check | Result |
|---|---|
| Header and search filters remained visible | PASS |
| Red `role="alert"` banner: "Service Temporarily Unavailable" | PASS |
| Retry Connection button reachable by keyboard | PASS |
| No unhandled exceptions in Console | PASS |
| Retry without page refresh restored property cards | PASS |
| Request timed out instead of hanging (10s client abort) | PASS |

### Drill 2a: Dead Image URL (prop-101)

```
UPDATE 1
```

| Check | Result |
|---|---|
| "Property Photo Unavailable" SVG fallback displayed | PASS |
| Card kept 16:9 height, 3-column grid aligned | PASS |
| Alt text intact | PASS |

Image URL restored afterwards (`UPDATE 1`).

### Drill 2b: RESO 500 Failure

Row count before sync: `SELECT count(*) FROM properties;` → 24

API log:

```
api-1  | [sync] job 17 started (attempt 1/3)
api-1  | [sync] job 17 failed: RESO API responded with status 500
api-1  | [sync] job 17 started (attempt 2/3)   # ~2s later
api-1  | [sync] job 17 failed: RESO API responded with status 500
api-1  | [sync] job 17 started (attempt 3/3)   # ~4s later
api-1  | [sync] job 17 failed: RESO API responded with status 500
api-1  | [sync] job 17 moved to failed set (retained for inspection)
```

Row count after sync: 24. Listings untouched, Node process stayed up.

Cleanup: real `RESO_API_BASE_URL` restored, API container recreated.

### Drill 3: Screen Reader (VoiceOver / NVDA)

| Task | Heard | Result | Fix applied |
|---|---|---|---|
| 1. Landmark navigation | "Featured Real Estate, heading level 1"; "Property search filters, search"; "Sponsored Content, complementary" | PASS | None |
| 2. Filter form | "Min Price, pop up button"; "Property Type, pop up button" | PASS | None |
| 3. Sponsor identification | "Sponsored" before headline; "Check Eligibility: Pacific Coast Mortgage (opens in a new tab), link" | PASS | None |
| 4. Property card facts | Price, title "heading level 3", street address, "3 beds, 2 baths, 2,100 sqft", no duplicate text | PASS | None |
| 5. Save favorite toggle | "Save 1428 Elm Avenue to favorites, toggle button, not pressed" → "pressed" after Space | PASS | None |
