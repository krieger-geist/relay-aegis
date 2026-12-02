# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 18 run(s) of 18 recorded; latest 2026-12-02T16:58Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 18 | 18 of 18 | 3.3 s | 9.8 s | 13.2 s |
| Bad image rollout | ROLLOUT_UNDO | 18 | 18 of 18 | 2.8 s | not measured | 5.2 s |
| Crashing rollout | ROLLOUT_UNDO | 18 | 18 of 18 | 1.6 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 18 | 18 of 18 | 9.1 s | 1.2 s | 11.9 s |
| Scaled to zero | SCALE_WORKLOAD | 18 | 18 of 18 | 2.9 s | 10.4 s | 13.2 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 4.2 s | 11.5 s | 14.3 s | healed |
| Bad image rollout | 2.9 s | none | 5.0 s | healed |
| Crashing rollout | 3.2 s | none | 10.2 s | healed |
| One bad pod of three | 9.8 s | 4.6 s | 11.9 s | healed |
| Scaled to zero | 3.1 s | 10.3 s | 14.1 s | healed |
