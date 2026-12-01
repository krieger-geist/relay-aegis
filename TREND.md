# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 17 run(s) of 17 recorded; latest 2026-12-01T10:08Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 17 | 17 of 17 | 3.2 s | 9.5 s | 12.9 s |
| Bad image rollout | ROLLOUT_UNDO | 17 | 17 of 17 | 2.7 s | not measured | 5.3 s |
| Crashing rollout | ROLLOUT_UNDO | 17 | 17 of 17 | 0.9 s | not measured | 9.3 s |
| One bad pod of three | DELETE_POD | 17 | 17 of 17 | 8.9 s | 1.2 s | 11.8 s |
| Scaled to zero | SCALE_WORKLOAD | 17 | 17 of 17 | 2.9 s | 10.4 s | 12.8 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 0.5 s | 7.1 s | 10.1 s | healed |
| Bad image rollout | 1.3 s | none | 3.5 s | healed |
| Crashing rollout | 6.5 s | none | 8.8 s | healed |
| One bad pod of three | 11.0 s | 1.1 s | 13.7 s | healed |
| Scaled to zero | 2.6 s | 10.3 s | 12.5 s | healed |
