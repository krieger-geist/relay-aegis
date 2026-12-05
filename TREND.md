# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 21 run(s) of 21 recorded; latest 2026-12-05T03:00Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 21 | 21 of 21 | 3.0 s | 9.4 s | 12.4 s |
| Bad image rollout | ROLLOUT_UNDO | 21 | 21 of 21 | 4.2 s | not measured | 6.0 s |
| Crashing rollout | ROLLOUT_UNDO | 21 | 21 of 21 | 2.3 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 21 | 21 of 21 | 9.2 s | 1.2 s | 11.9 s |
| Scaled to zero | SCALE_WORKLOAD | 21 | 21 of 21 | 2.9 s | 10.4 s | 13.6 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 0.4 s | 6.7 s | 10.5 s | healed |
| Bad image rollout | 5.2 s | none | 7.0 s | healed |
| Crashing rollout | 1.0 s | none | 9.9 s | healed |
| One bad pod of three | 10.1 s | none | 12.9 s | healed |
| Scaled to zero | 3.6 s | 11.3 s | 14.9 s | healed |
