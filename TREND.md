# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 30 run(s) of 40 recorded; latest 2026-12-25T01:39Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 30 | 30 of 30 | 2.8 s | 9.4 s | 12.5 s |
| Bad image rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 5.2 s | not measured | 7.2 s |
| Crashing rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 1.0 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 30 | 30 of 30 | 9.7 s | 1.2 s | 12.1 s |
| Scaled to zero | SCALE_WORKLOAD | 30 | 30 of 30 | 2.9 s | 10.6 s | 13.1 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 1.3 s | 7.8 s | 11.5 s | healed |
| Bad image rollout | 3.2 s | none | 5.4 s | healed |
| Crashing rollout | 3.0 s | none | 9.1 s | healed |
| One bad pod of three | 11.7 s | 2.4 s | 13.8 s | healed |
| Scaled to zero | 3.4 s | 11.7 s | 13.9 s | healed |
