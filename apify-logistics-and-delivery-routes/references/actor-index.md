# Actor index: logistics and delivery routes

The primary Actor for this skill, plus the mapping Actors worth chaining when a logistics task needs more than a lane. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|-------|
| Google Maps | Distance, ETA, per-mode travel time, and steps for one lane | `johnvc/google-maps-directions-api` | community | Pay per lane lookup plus a per-run setup fee. Key inputs for logistics: endpoints as address, coordinates, or place ID; `travel_mode`; `distance_unit`; `avoid_tolls` / `avoid_highways` / `avoid_ferries`; `time_type` plus `time_value` for depart-at or arrive-by; `transit_prefer` and `transit_routing`; `gl` and `hl`. One row per lane. |

## Chain with other mapping Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| Build the stop list before routing to it | `johnvc/google-maps-places-api` | Find and geocode depots, stores, or customers. Returns place IDs and coordinates that become canonical stop IDs. |
| Find candidate businesses in a metro, then measure drive time | `johnvc/google-local-api` | Local Pack and business search. Feed the addresses into lane lookups. |
| Reviewer history behind a location | `johnvc/google-maps-contributor-reviews-api` | Reviewer-side data, not routing. |
| Where a Google Maps reviewer is active | `johnvc/google-maps-reviewer-geo-profile-api` | Geographic profile of a local guide. |

Routing rule: this Actor measures a lane between two known points. Anything phrased as "find the nearest", "list the stores", or "which locations exist" resolves the points first with the places or local Actor, then measures them here.

## Typical pipelines

1. Nearest-depot assignment: places Actor for depot coordinates, then one lane per depot to the customer, then sort by numeric `duration`.
2. Service-area check: one lane from the hub to each candidate address, then filter on a duration threshold.
3. Dispatch window: the same lane run twice, `depart_at` and `arrive_by`, then compare returned durations.
4. Daily corridor watch: one saved task per lane, one schedule firing them together, rows aged out on `fetched_at`.

## How to extend

1. Search candidates: `apify actors search "route planning" --json --limit 20 --user-agent apify-awesome-skills/apify-logistics-and-delivery-routes 2>/dev/null`
2. Fetch the input schema: `apify actors info "johnvc/google-maps-directions-api" --input --json --user-agent apify-awesome-skills/apify-logistics-and-delivery-routes 2>/dev/null`
3. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
