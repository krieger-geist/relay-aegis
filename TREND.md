# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 30 run(s) of 30 recorded; latest 2026-12-15T15:37Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 30 | 30 of 30 | 3.1 s | 9.4 s | 12.4 s |
| Bad image rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 4.3 s | not measured | 6.5 s |
| Crashing rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 1.0 s | not measured | 9.5 s |
| One bad pod of three | DELETE_POD | 30 | 30 of 30 | 9.2 s | 1.2 s | 12.0 s |
| Scaled to zero | SCALE_WORKLOAD | 30 | 30 of 30 | 2.9 s | 10.4 s | 13.2 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 2.2 s | 8.4 s | 11.4 s | healed |
| Bad image rollout | 3.4 s | none | 5.9 s | healed |
| Crashing rollout | 3.2 s | none | 10.0 s | healed |
| One bad pod of three | 8.9 s | none | 11.3 s | healed |
| Scaled to zero | 3.5 s | 10.9 s | 13.9 s | healed |
