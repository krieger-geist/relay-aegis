# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 24 run(s) of 24 recorded; latest 2026-12-08T07:14Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 24 | 24 of 24 | 3.1 s | 9.4 s | 12.7 s |
| Bad image rollout | ROLLOUT_UNDO | 24 | 24 of 24 | 4.3 s | not measured | 6.5 s |
| Crashing rollout | ROLLOUT_UNDO | 24 | 24 of 24 | 0.9 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 24 | 24 of 24 | 9.2 s | 1.2 s | 12.1 s |
| Scaled to zero | SCALE_WORKLOAD | 24 | 24 of 24 | 3.0 s | 10.4 s | 13.6 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 4.3 s | 11.2 s | 13.4 s | healed |
| Bad image rollout | 1.3 s | none | 3.9 s | healed |
| Crashing rollout | 0.0 s | none | 8.6 s | healed |
| One bad pod of three | 10.1 s | 0.6 s | 12.2 s | healed |
| Scaled to zero | 4.4 s | 11.6 s | 14.4 s | healed |
