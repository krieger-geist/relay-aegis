# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 16 run(s) of 16 recorded; latest 2026-11-30T02:53Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 16 | 16 of 16 | 3.3 s | 9.8 s | 13.2 s |
| Bad image rollout | ROLLOUT_UNDO | 16 | 16 of 16 | 3.5 s | not measured | 5.7 s |
| Crashing rollout | ROLLOUT_UNDO | 16 | 16 of 16 | 0.9 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 16 | 16 of 16 | 7.0 s | 1.2 s | 11.8 s |
| Scaled to zero | SCALE_WORKLOAD | 16 | 16 of 16 | 2.9 s | 10.4 s | 13.2 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 1.4 s | 8.1 s | 11.0 s | healed |
| Bad image rollout | 2.1 s | none | 4.0 s | healed |
| Crashing rollout | 3.4 s | none | 9.6 s | healed |
| One bad pod of three | 12.2 s | none | 14.4 s | healed |
| Scaled to zero | 2.7 s | 10.5 s | 15.0 s | healed |
