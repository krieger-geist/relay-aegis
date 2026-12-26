# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 30 run(s) of 41 recorded; latest 2026-12-26T01:32Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 30 | 30 of 30 | 2.8 s | 9.4 s | 12.5 s |
| Bad image rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 5.2 s | not measured | 7.3 s |
| Crashing rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 1.0 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 30 | 30 of 30 | 9.9 s | 1.2 s | 12.1 s |
| Scaled to zero | SCALE_WORKLOAD | 30 | 30 of 30 | 2.8 s | 10.6 s | 13.3 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 4.7 s | 11.5 s | 15.0 s | healed |
| Bad image rollout | 5.1 s | none | 7.4 s | healed |
| Crashing rollout | 0.4 s | none | 9.6 s | healed |
| One bad pod of three | 10.3 s | 2.3 s | 12.1 s | healed |
| Scaled to zero | 2.1 s | 10.2 s | 13.4 s | healed |
