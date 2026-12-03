# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 19 run(s) of 19 recorded; latest 2026-12-03T21:08Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 19 | 19 of 19 | 3.2 s | 9.5 s | 12.9 s |
| Bad image rollout | ROLLOUT_UNDO | 19 | 19 of 19 | 2.9 s | not measured | 5.3 s |
| Crashing rollout | ROLLOUT_UNDO | 19 | 19 of 19 | 2.3 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 19 | 19 of 19 | 9.2 s | 1.2 s | 11.9 s |
| Scaled to zero | SCALE_WORKLOAD | 19 | 19 of 19 | 2.9 s | 10.3 s | 12.8 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 2.8 s | 9.0 s | 11.6 s | healed |
| Bad image rollout | 4.5 s | none | 7.0 s | healed |
| Crashing rollout | 2.8 s | none | 9.4 s | healed |
| One bad pod of three | 9.2 s | 1.1 s | 12.1 s | healed |
| Scaled to zero | 3.1 s | 10.1 s | 12.7 s | healed |
