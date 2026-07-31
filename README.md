# truemiles-rates

Quarterly IFTA diesel tax-rate table for the TrueMiles app. Non-sensitive public data sourced from the official IFTA, Inc. matrix (iftach.org).

## Files

| File | Purpose |
| --- | --- |
| `ifta-rates.json` | Diesel tax rate per U.S. jurisdiction for the effective quarter, plus surcharge rates (IN, KY, VA). |
| `remote-control.json` | Remote control for the app: maintenance switch, announcement message, version gates, rates pointer, feature flags. |

Editing a file on `main` is all it takes to push a change to every install — no app-store release needed.

## How the app consumes this repo

1. On launch (and at most once per `rates.refreshIntervalHours`), fetch
   `https://raw.githubusercontent.com/cacaito33-cpu/truemiles-rates/main/remote-control.json`.
2. Honor `status.mode`:
   - `operational` — normal operation.
   - `readonly` — allow viewing trips and rates but block new entries; show `status.message` if set.
   - `maintenance` — block use and show `status.message`.
3. If the installed version is older than `appVersion.minSupported`, require an update via `appVersion.updateUrl`; if it is only older than `appVersion.latest`, offer the update without forcing it.
4. Fetch the rate table from `rates.url`, cache it locally, and fall back to the cached copy when offline. `rates.effectiveQuarter` tells the app which filing quarter the table covers.
5. Toggle optional behavior from `features.*` (e.g. `surcharges` for the IN/KY/VA surcharge columns; `canadianProvinces` stays `false` until provinces are added to the table).

If `remote-control.json` is unreachable, the app keeps its last cached copy and defaults to normal operation.
