# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 30 run(s) of 42 recorded; latest 2026-12-27T00:59Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 30 | 30 of 30 | 2.8 s | 9.4 s | 12.5 s |
| Bad image rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 5.2 s | not measured | 7.3 s |
| Crashing rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 1.0 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 30 | 30 of 30 | 9.9 s | 1.5 s | 12.1 s |
| Scaled to zero | SCALE_WORKLOAD | 30 | 30 of 30 | 2.8 s | 10.5 s | 13.2 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 4.2 s | 11.9 s | 15.4 s | healed |
| Bad image rollout | 4.9 s | none | 7.4 s | healed |
| Crashing rollout | 0.1 s | none | 8.7 s | healed |
| One bad pod of three | 7.9 s | 1.5 s | 11.1 s | healed |
| Scaled to zero | 1.7 s | 9.4 s | 13.2 s | healed |
