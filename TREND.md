# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 23 run(s) of 23 recorded; latest 2026-12-07T02:48Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 23 | 23 of 23 | 3.0 s | 9.4 s | 12.4 s |
| Bad image rollout | ROLLOUT_UNDO | 23 | 23 of 23 | 4.5 s | not measured | 7.0 s |
| Crashing rollout | ROLLOUT_UNDO | 23 | 23 of 23 | 1.0 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 23 | 23 of 23 | 9.2 s | 1.2 s | 12.1 s |
| Scaled to zero | SCALE_WORKLOAD | 23 | 23 of 23 | 2.9 s | 10.4 s | 13.6 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 4.5 s | 11.5 s | 14.5 s | healed |
| Bad image rollout | 5.4 s | none | 7.3 s | healed |
| Crashing rollout | 0.9 s | none | 9.7 s | healed |
| One bad pod of three | 9.6 s | 1.1 s | 12.1 s | healed |
| Scaled to zero | 4.7 s | 12.8 s | 15.5 s | healed |
