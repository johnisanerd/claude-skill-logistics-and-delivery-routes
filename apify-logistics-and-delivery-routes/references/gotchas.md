# Gotchas: logistics and delivery routes (johnvc/google-maps-directions-api)

Cost guardrails, error recovery, and planning quirks for lane-by-lane route work. The agent reads this on demand when sizing a batch or when a lane fails.

## Cost guardrails

Pricing model: pay per event. Two events dominate.

| Event | Price at the time of writing | When it fires |
|---|---|---|
| Setup | $0.01 | Once per run, at startup |
| Directions lookup | $0.015 on the free tier, about $0.0149 with volume discounts | Once per origin and destination pair |
| Actor start | $0.00005 | Once per run (per GB, this Actor runs at 128 MB) |
| Result | $0.00001 | Per dataset row |

One lane costs roughly $0.025 all in. Confirm live prices with `apify actors info "johnvc/google-maps-directions-api" --json --user-agent apify-awesome-skills/apify-logistics-and-delivery-routes 2>/dev/null` and read `pricingInfo`.

Because one run covers one lane, the setup fee repeats per lane. Budget by lane count:

| Scope | Lookups | Rough cost |
|---|---|---|
| 10 lanes, one pass | 10 | about $0.25 |
| 100 lanes, one pass | 100 | about $2.50 |
| 5 depots by 20 customers | 100 | about $2.50 |
| 50 lanes, daily for a month | 1,500 | about $37 |
| 200 lanes, weekday mornings for a month | about 4,400 | about $110 |

A full N by N matrix is N times N minus N lookups, so it grows fast. Ten locations is 90 lanes, twenty is 380.

Suggested confirmation thresholds:

- Rough estimate over $5: warn the user.
- Rough estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X", not a guarantee.

Ways to cut the bill:

- Leave `travel_mode` at `best`. One lookup returns the driving, transit, walking, and cycling summary in `durations`, so a mode comparison costs one lane, not four.
- Deduplicate pairs before the loop, including reversed pairs when the operation treats them as symmetric (they are not always, but for a rough plan they often are).
- Cache static lanes. Distance between two fixed depots does not change. Age rows out with `fetched_at` and only re-run what needs a fresh ETA.
- Refresh only the corridors that drive decisions, not the whole matrix.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| `result_type` of `error`, `error_type` `MissingRequiredParameter` | A lane row had a blank origin or destination | Validate the lane list before the loop. |
| `directions_found` false plus a `note` | Points resolved, but that mode has no route | Fall back to `best` and read `durations`. |
| Lane resolved to the wrong branch or city | Ambiguous address, common with store names | Canonicalize once, then reuse `data_id` or coordinates. |
| Gaps in the matrix | Some lanes returned error rows | Filter for `result_type` of `error` and retry those lanes only. |
| Toll route despite `avoid_tolls` | Avoidance is a preference | Expected when no alternative exists. |
| Transit preferences ignored | They apply only in transit mode | Set `travel_mode` to `transit`. |
| Arrive-by result looks the same as leave-now | The time context did not shift the route | Check that `time_type` is set and `time_value` is a valid ISO 8601 datetime. |

## Planning notes

- One lane per run. Building a multi-stop route means sequencing lanes yourself; there is no optimizer in this Actor.
- Use numeric `distance` (meters) and `duration` (seconds) for any arithmetic. The `formatted_` strings are for display and follow `distance_unit`.
- `durations` is the matrix-friendly field: flat, one entry per mode, same trip.
- `best_duration` and `best_distance` mirror the first entry in `directions`, which is the recommended option.
- Canonical stop IDs: run each address once, keep `places_info[].data_id` and `places_info[].gps_coordinates`, then pass them as `start_data_id` / `end_data_id` or `start_coords` / `end_coords` on every later run.
- Bracket dispatch windows by running the same lane twice, once with `depart_at` and once with `arrive_by`, instead of assuming a fixed buffer.
- Transit lanes can carry `cost` and `currency` (fare), `start_time`, `end_time`, named `stops`, and `service_run_by` for the operator. Only claim these when the row has them.
- `elevation_profile` appears on some options and is worth reading for cycling or walking last-mile legs.
- No truck profile: no height, weight, axle, or hazmat routing. Do not present these ETAs as compliant commercial-vehicle routing.
- `google_maps_directions_url` is the fastest way to let a dispatcher verify a suspicious lane by eye.
- For recurring corridors, save one Apify task per lane and attach a schedule. Useful cron strings: `0 7 * * *` (daily 7 AM), `0 8 * * 1-5` (weekday mornings), `0 */6 * * *` (every six hours). One schedule can trigger many tasks in a single pass.
