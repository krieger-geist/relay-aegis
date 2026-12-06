# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 22 run(s) of 22 recorded; latest 2026-12-06T02:38Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 22 | 22 of 22 | 3.0 s | 9.3 s | 12.3 s |
| Bad image rollout | ROLLOUT_UNDO | 22 | 22 of 22 | 4.3 s | not measured | 6.5 s |
| Crashing rollout | ROLLOUT_UNDO | 22 | 22 of 22 | 1.6 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 22 | 22 of 22 | 9.2 s | 1.2 s | 12.0 s |
| Scaled to zero | SCALE_WORKLOAD | 22 | 22 of 22 | 2.9 s | 10.4 s | 13.2 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 0.4 s | 6.8 s | 10.6 s | healed |
| Bad image rollout | 6.3 s | none | 8.1 s | healed |
| Crashing rollout | 0.9 s | none | 9.4 s | healed |
| One bad pod of three | 9.5 s | 4.2 s | 12.8 s | healed |
| Scaled to zero | 2.5 s | 10.2 s | 12.8 s | healed |
