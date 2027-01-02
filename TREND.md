# Nightly chaos trend

Every night CI breaks a real Kubernetes workload on kind in 5 ways and measures, from outside RELAY,
how long detection and healing took. Last 30 run(s) of 48 recorded; latest 2027-01-02T02:09Z.

| Failure | Expected action | Runs | Healed | Median detect | Median outage | Median healed after |
|---|---|---|---|---|---|---|
| All pods stuck | RESTART_CONTAINER | 30 | 30 of 30 | 2.8 s | 9.3 s | 12.4 s |
| Bad image rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 4.9 s | not measured | 7.0 s |
| Crashing rollout | ROLLOUT_UNDO | 30 | 30 of 30 | 0.9 s | not measured | 9.4 s |
| One bad pod of three | DELETE_POD | 30 | 30 of 30 | 9.8 s | 1.2 s | 12.1 s |
| Scaled to zero | SCALE_WORKLOAD | 30 | 30 of 30 | 2.9 s | 10.6 s | 13.2 s |

## Runs that did not heal

None in this window.

## Latest run

| Failure | Detect | Outage | Healed after | Result |
|---|---|---|---|---|
| All pods stuck | 2.0 s | 8.2 s | 11.0 s | healed |
| Bad image rollout | 1.8 s | none | 3.9 s | healed |
| Crashing rollout | 0.8 s | none | 9.5 s | healed |
| One bad pod of three | 13.4 s | 1.1 s | 14.5 s | healed |
| Scaled to zero | 4.7 s | 11.5 s | 14.5 s | healed |
