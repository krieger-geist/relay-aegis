# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 20 run(s) of 20 recorded; latest 2026-12-04T10:46Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 20 | 20 of 20 | 3.1 s | 9.4 s | 12.7 s |
| Bad image rollout | ROLLOUT_UNDO | 20 | 20 of 20 | 3.5 s | not measured | 5.7 s |
| Crashing rollout | ROLLOUT_UNDO | 20 | 20 of 20 | 2.5 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 20 | 20 of 20 | 9.1 s | 1.2 s | 11.9 s |
| Scaled to zero | SCALE_WORKLOAD | 20 | 20 of 20 | 2.9 s | 10.4 s | 13.2 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 2.5 s | 9.2 s | 12.2 s | healed |
| Bad image rollout | 4.9 s | none | 8.3 s | healed |
| Crashing rollout | 5.2 s | none | 7.4 s | healed |
| One bad pod of three | 3.3 s | 1.7 s | 11.1 s | healed |
| Scaled to zero | 2.8 s | 10.6 s | 17.3 s | healed |
