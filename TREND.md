# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 15 run(s) of 15 recorded; latest 2026-11-29T02:31Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 15 | 15 of 15 | 3.4 s | 10.1 s | 13.4 s |
| Bad image rollout | ROLLOUT_UNDO | 15 | 15 of 15 | 4.2 s | not measured | 6.0 s |
| Crashing rollout | ROLLOUT_UNDO | 15 | 15 of 15 | 0.8 s | not measured | 9.3 s |
| One bad pod of three | DELETE_POD | 15 | 15 of 15 | 5.0 s | 1.2 s | 11.7 s |
| Scaled to zero | SCALE_WORKLOAD | 15 | 15 of 15 | 2.9 s | 10.4 s | 12.8 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 3.0 s | 9.5 s | 13.7 s | healed |
| Bad image rollout | 2.6 s | none | 5.3 s | healed |
| Crashing rollout | 2.3 s | none | 8.8 s | healed |
| One bad pod of three | 12.4 s | 2.4 s | 14.6 s | healed |
| Scaled to zero | 3.5 s | 11.9 s | 14.8 s | healed |
