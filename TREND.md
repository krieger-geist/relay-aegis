# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 25 run(s) of 25 recorded; latest 2026-12-09T06:02Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 25 | 25 of 25 | 3.0 s | 9.4 s | 12.4 s |
| Bad image rollout | ROLLOUT_UNDO | 25 | 25 of 25 | 4.2 s | not measured | 6.0 s |
| Crashing rollout | ROLLOUT_UNDO | 25 | 25 of 25 | 1.0 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 25 | 25 of 25 | 9.2 s | 1.2 s | 12.1 s |
| Scaled to zero | SCALE_WORKLOAD | 25 | 25 of 25 | 2.9 s | 10.5 s | 13.6 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 2.5 s | 9.3 s | 12.4 s | healed |
| Bad image rollout | 1.3 s | none | 4.0 s | healed |
| Crashing rollout | 8.2 s | none | 10.0 s | healed |
| One bad pod of three | 12.2 s | 2.4 s | 14.7 s | healed |
| Scaled to zero | 2.3 s | 11.4 s | 12.3 s | healed |
