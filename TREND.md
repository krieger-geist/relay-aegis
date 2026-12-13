# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 28 run(s) of 28 recorded; latest 2026-12-13T09:15Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 28 | 28 of 28 | 3.1 s | 9.4 s | 12.4 s |
| Bad image rollout | ROLLOUT_UNDO | 28 | 28 of 28 | 4.7 s | not measured | 7.0 s |
| Crashing rollout | ROLLOUT_UNDO | 28 | 28 of 28 | 0.9 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 28 | 28 of 28 | 9.2 s | 1.2 s | 12.1 s |
| Scaled to zero | SCALE_WORKLOAD | 28 | 28 of 28 | 2.8 s | 10.4 s | 12.8 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 0.5 s | 6.8 s | 9.7 s | healed |
| Bad image rollout | 6.1 s | none | 8.4 s | healed |
| Crashing rollout | 0.3 s | none | 9.5 s | healed |
| One bad pod of three | 12.5 s | 1.2 s | 13.9 s | healed |
| Scaled to zero | 1.5 s | 9.2 s | 11.9 s | healed |
