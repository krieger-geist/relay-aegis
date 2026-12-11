# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 27 run(s) of 27 recorded; latest 2026-12-11T11:04Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 27 | 27 of 27 | 3.2 s | 9.4 s | 12.4 s |
| Bad image rollout | ROLLOUT_UNDO | 27 | 27 of 27 | 4.5 s | not measured | 7.0 s |
| Crashing rollout | ROLLOUT_UNDO | 27 | 27 of 27 | 1.0 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 27 | 27 of 27 | 9.2 s | 1.2 s | 12.1 s |
| Scaled to zero | SCALE_WORKLOAD | 27 | 27 of 27 | 2.9 s | 10.4 s | 12.8 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 4.5 s | 11.9 s | 15.0 s | healed |
| Bad image rollout | 5.3 s | none | 7.0 s | healed |
| Crashing rollout | 1.0 s | none | 10.5 s | healed |
| One bad pod of three | 3.1 s | 1.1 s | 10.5 s | healed |
| Scaled to zero | 1.4 s | 9.0 s | 12.6 s | healed |
