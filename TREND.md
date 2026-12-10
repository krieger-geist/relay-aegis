# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 26 run(s) of 26 recorded; latest 2026-12-10T09:54Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 26 | 26 of 26 | 3.1 s | 9.4 s | 12.4 s |
| Bad image rollout | ROLLOUT_UNDO | 26 | 26 of 26 | 4.3 s | not measured | 6.5 s |
| Crashing rollout | ROLLOUT_UNDO | 26 | 26 of 26 | 0.9 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 26 | 26 of 26 | 9.2 s | 1.2 s | 12.1 s |
| Scaled to zero | SCALE_WORKLOAD | 26 | 26 of 26 | 2.9 s | 10.4 s | 13.2 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 3.2 s | 9.3 s | 12.3 s | healed |
| Bad image rollout | 6.2 s | none | 8.6 s | healed |
| Crashing rollout | 0.2 s | none | 8.8 s | healed |
| One bad pod of three | 8.7 s | 1.2 s | 11.2 s | healed |
| Scaled to zero | 2.1 s | 9.4 s | 12.3 s | healed |
