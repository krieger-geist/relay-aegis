# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 30 run(s) of 34 recorded; latest 2026-12-19T00:50Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 30 | 30 of 30 | 3.0 s | 9.4 s | 12.5 s |
| Bad image rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 4.2 s | not measured | 6.5 s |
| Crashing rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 1.6 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 30 | 30 of 30 | 9.3 s | 1.2 s | 12.1 s |
| Scaled to zero | SCALE_WORKLOAD | 30 | 30 of 30 | 2.9 s | 10.4 s | 12.9 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 2.4 s | 9.5 s | 12.6 s | healed |
| Bad image rollout | 4.0 s | none | 6.0 s | healed |
| Crashing rollout | 2.6 s | none | 9.2 s | healed |
| One bad pod of three | 12.3 s | 1.8 s | 15.0 s | healed |
| Scaled to zero | 2.7 s | 10.8 s | 12.6 s | healed |
