# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 30 run(s) of 31 recorded; latest 2026-12-16T09:35Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 30 | 30 of 30 | 3.0 s | 9.3 s | 12.4 s |
| Bad image rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 4.3 s | not measured | 6.5 s |
| Crashing rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 1.0 s | not measured | 9.5 s |
| One bad pod of three | DELETE_POD | 30 | 30 of 30 | 9.2 s | 1.2 s | 12.0 s |
| Scaled to zero | SCALE_WORKLOAD | 30 | 30 of 30 | 2.8 s | 10.4 s | 12.8 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 1.8 s | 8.0 s | 10.9 s | healed |
| Bad image rollout | 5.8 s | none | 8.5 s | healed |
| Crashing rollout | 0.1 s | none | 8.5 s | healed |
| One bad pod of three | 12.3 s | none | 14.3 s | healed |
| Scaled to zero | 0.2 s | 8.1 s | 10.8 s | healed |
