# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 30 run(s) of 32 recorded; latest 2026-12-17T01:53Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 30 | 30 of 30 | 3.0 s | 9.3 s | 12.4 s |
| Bad image rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 4.3 s | not measured | 6.5 s |
| Crashing rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 1.0 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 30 | 30 of 30 | 9.2 s | 1.2 s | 12.0 s |
| Scaled to zero | SCALE_WORKLOAD | 30 | 30 of 30 | 2.9 s | 10.4 s | 12.9 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 1.9 s | 8.0 s | 11.9 s | healed |
| Bad image rollout | 6.7 s | none | 8.0 s | healed |
| Crashing rollout | 1.0 s | none | 9.1 s | healed |
| One bad pod of three | 0.7 s | none | 7.4 s | healed |
| Scaled to zero | 3.3 s | 10.4 s | 13.1 s | healed |
