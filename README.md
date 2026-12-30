# signal-ledger

A daily, append-only log of a model's theme detections and its paper-portfolio
trades, published so the dates cannot be changed afterwards.

## What is in here

| Path | Contents |
|---|---|
| `chain/<region>.jsonl` | One line per day: counts, the SHA-256 of that day's detection record, and a chain hash over every earlier day. |
| `picks/<region>/<date>.json` | Every paper trade executed that day and each book's end-of-day holdings. |
| `manifests/<date>.json` | SHA-256 of each file above for that day, chained to the previous manifest. |
| `proofs/<date>.<calendar>.ots` | OpenTimestamps proof of the manifest, anchored in Bitcoin. |

Books: `etf-core`, `single-stocks`, `suppliers`, `long-hold`, `insider-buys`.
All trades are paper trades.

## Verifying

```
node verify.mjs                 # recompute every manifest and the chain links
pip install opentimestamps-client
ots upgrade proofs/<date>.*.ots  # fetch the Bitcoin attestation once it exists (a few hours)
ots verify -d $(sha256sum manifests/<date>.json | cut -d' ' -f1) proofs/<date>.<calendar>.ots
```

A day is published once it has ended. Days before the first commit were published
retroactively; their timestamps prove existence from the first commit onward, not
from the day itself.

## Corrections

**Correction, 2026-12-30**

1. At least 232 sales were left out because they were stored without a share count.
2. The daily theme count was too low. It used the date of each theme's oldest signal, so it counted 59 of 315 US themes and 5 of 107 Canadian themes.
3. Two values for 2026-11-04 were too low because a share split was not applied. `etf-core` was published as 99,480.64 and should be 103,305.36. `long-hold` was published as 92,315.98 and should be 94,019.47.

From the next published day, sales with no share count are listed and marked, and themes are counted from the day they were detected.
