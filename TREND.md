# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 30 run(s) of 33 recorded; latest 2026-12-18T00:56Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 30 | 30 of 30 | 3.0 s | 9.3 s | 12.4 s |
| Bad image rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 4.3 s | not measured | 6.5 s |
| Crashing rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 1.6 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 30 | 30 of 30 | 9.2 s | 1.2 s | 12.0 s |
| Scaled to zero | SCALE_WORKLOAD | 30 | 30 of 30 | 2.9 s | 10.4 s | 12.9 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 3.9 s | 10.3 s | 12.8 s | healed |
| Bad image rollout | 1.6 s | none | 3.7 s | healed |
| Crashing rollout | 5.7 s | none | 9.3 s | healed |
| One bad pod of three | 9.9 s | 1.1 s | 11.8 s | healed |
| Scaled to zero | 2.9 s | 10.2 s | 12.8 s | healed |
