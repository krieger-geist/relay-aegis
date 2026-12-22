# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 30 run(s) of 37 recorded; latest 2026-12-22T02:50Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 30 | 30 of 30 | 2.9 s | 9.5 s | 12.7 s |
| Bad image rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 5.1 s | not measured | 7.0 s |
| Crashing rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 1.0 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 30 | 30 of 30 | 9.3 s | 1.2 s | 12.0 s |
| Scaled to zero | SCALE_WORKLOAD | 30 | 30 of 30 | 2.8 s | 10.4 s | 12.8 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 4.0 s | 10.9 s | 13.8 s | healed |
| Bad image rollout | 5.9 s | none | 7.8 s | healed |
| Crashing rollout | 0.7 s | none | 10.1 s | healed |
| One bad pod of three | 10.0 s | none | 12.6 s | healed |
| Scaled to zero | 2.1 s | 9.6 s | 12.6 s | healed |
