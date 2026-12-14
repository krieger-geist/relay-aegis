# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 29 run(s) of 29 recorded; latest 2026-12-14T09:39Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 29 | 29 of 29 | 3.2 s | 9.4 s | 12.4 s |
| Bad image rollout | ROLLOUT_UNDO | 29 | 29 of 29 | 4.5 s | not measured | 7.0 s |
| Crashing rollout | ROLLOUT_UNDO | 29 | 29 of 29 | 1.0 s | not measured | 9.5 s |
| One bad pod of three | DELETE_POD | 29 | 29 of 29 | 9.2 s | 1.2 s | 12.1 s |
| Scaled to zero | SCALE_WORKLOAD | 29 | 29 of 29 | 2.9 s | 10.4 s | 12.8 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 4.1 s | 10.1 s | 13.1 s | healed |
| Bad image rollout | 2.0 s | none | 3.6 s | healed |
| Crashing rollout | 6.2 s | none | 10.4 s | healed |
| One bad pod of three | 4.9 s | none | 11.6 s | healed |
| Scaled to zero | 4.4 s | 10.5 s | 13.8 s | healed |
