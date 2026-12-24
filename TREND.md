# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 30 run(s) of 39 recorded; latest 2026-12-24T01:44Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 30 | 30 of 30 | 2.9 s | 9.5 s | 12.7 s |
| Bad image rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 5.3 s | not measured | 7.4 s |
| Crashing rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 1.0 s | not measured | 9.5 s |
| One bad pod of three | DELETE_POD | 30 | 30 of 30 | 9.7 s | 1.2 s | 12.1 s |
| Scaled to zero | SCALE_WORKLOAD | 30 | 30 of 30 | 2.8 s | 10.6 s | 13.1 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 5.0 s | 11.8 s | 13.3 s | healed |
| Bad image rollout | 5.6 s | none | 7.6 s | healed |
| Crashing rollout | 0.6 s | none | 10.0 s | healed |
| One bad pod of three | 12.0 s | none | 15.0 s | healed |
| Scaled to zero | 2.9 s | 10.8 s | 13.6 s | healed |
