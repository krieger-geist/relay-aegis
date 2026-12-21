# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 30 run(s) of 36 recorded; latest 2026-12-21T00:39Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 30 | 30 of 30 | 2.9 s | 9.4 s | 12.5 s |
| Bad image rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 4.7 s | not measured | 7.0 s |
| Crashing rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 1.6 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 30 | 30 of 30 | 9.2 s | 1.2 s | 11.9 s |
| Scaled to zero | SCALE_WORKLOAD | 30 | 30 of 30 | 2.9 s | 10.4 s | 12.9 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 2.5 s | 8.5 s | 11.2 s | healed |
| Bad image rollout | 5.8 s | none | 7.6 s | healed |
| Crashing rollout | 1.0 s | none | 9.5 s | healed |
| One bad pod of three | 2.3 s | none | 11.2 s | healed |
| Scaled to zero | 3.0 s | 10.6 s | 13.4 s | healed |
