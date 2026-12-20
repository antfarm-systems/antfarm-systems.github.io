---
name: miata-value
description: Refresh the Miata's market value on /miata/ from live auction results (Bring a Trailer + Cars & Bids), so "Net cost if sold today" stays honest. Use when asked to update the Miata's value or net cost, for the quarterly refresh, or after a big change to the car (mileage jump, major repair, paintwork).
---

# Refresh the Miata's market value

The dashboard's "Net cost if sold today" is total spent minus `_data/miata/value.yml`'s
`median`. That median comes from completed auctions of cars like this one. This SOP
re-pulls those auctions and recomputes the number. **It writes files and never commits** —
Luis reviews, then commits (see README, Agent Guidelines).

The car: 2006 MX-5 Grand Touring (NC1), six-speed, soft top, Suspension Package (LSD,
Bilsteins). Spec in `_data/miata/car.yml`.

## Where the tools live

The scraping tools are in the notes repo, not here:
`~/Documents/notestoself/MiataIsAlwaysTheAnswer/tools/` (Python, run via `uv`, shebangs
already set). Both sites block plain HTTP clients behind Cloudflare, so the fetcher drives a
real Chrome window over the DevTools protocol — expect a Chrome window to open. If that
directory isn't readable in this session, ask Luis to `/add-dir` it.

## Steps

1. **Check the odometer is current.** The value band is centred on the car's latest
   reading (`bin/miata status` shows it). If the newest ledger/drive odometer is months
   old, ask Luis for a reading before going further — a stale odometer skews the band.

2. **Back up, then refresh the comps** (finished auctions are merged, never dropped):
   ```sh
   T=~/Documents/notestoself/MiataIsAlwaysTheAnswer
   cp $T/comps/nc_comps.json /tmp/nc_comps.prev.json
   cd $T/tools && ./auction_comps.py --years 2006-2008 --detail-years 2006-2008 \
       --since $(date -v-24m +%Y-%m-%d) --refresh -o ../comps/nc_comps.json
   ```
   Takes a few minutes (BaT over its JSON API, C&B by scrolling each year's search and
   opening recent auctions for exact mileage). Run it in the background.

3. **See what's new since last time:**
   ```sh
   ./recent_comps.py ../comps/nc_comps.json --days 120 --prev /tmp/nc_comps.prev.json
   ./live_auctions.py      # context only: what's bidding right now; never goes into the value
   ```

4. **Recompute the value** (from this repo's root):
   ```sh
   bin/miata value --comps ~/Documents/notestoself/MiataIsAlwaysTheAnswer/comps/nc_comps.json
   ```
   Band: same generation (2006–08), soft top, same gearbox, unmodified, sold in the last
   24 months, mileage within ±30k of the current odometer. It widens to ±45k, then to any
   manual gearbox, if fewer than 6 sales match, and says so in `band:`. It prints the old →
   new median.

5. **Sanity-check before reporting.** Read the `closest:` list in the new `value.yml`:
   - Any PRHT, RF, limited edition, Mazdaspeed or obviously modified car slipped in? The
     classifier lives in the notes repo's `auction_comps.py` (`modified_of`) and the
     exclusion pattern in `bin/miata` (`EXCLUDE`). **Fix the classifier, not the generated
     file**, and re-run.
   - A move of more than ~15% in one quarter usually means a bad comp, not a market move.
     Say which sale drove it.
   - Prices must be USD. The fetcher drops BaT's UK/EU auctions; if a suspiciously low
     price appears, check it isn't a pounds/euros sale that got through.
   - Fewer than 6 sales after widening = thin. Report it as a rough number.

6. **Build and look:** `bundle exec jekyll build`, then check `/miata/` — the "Net cost if
   sold today" tile and the market-value line under "Where the money went".

7. **Report to Luis:** old → new median, the band used, number of sales, the 2–3 sales that
   matter most, and the new net cost. Remind him the change is uncommitted. Files touched:
   `_data/miata/value.yml` only (plus the comps JSON in the notes repo).

## What the number means (say this when it matters)

- **Auction hammer prices**, no buyer's fee. A private sale lands near these; a Colorado
  dealer has been asking ~$1.5–2.5k more. Luis paid $9,500 private.
- The **Grand Touring median** line (when there are ≥3 GT sales) is the closer comparison
  for this car; the headline median is all trims so the sample isn't tiny.
- The Suspension Package (LSD, Bilsteins) and one-family history are worth something the
  band can't see. Don't adjust the number for them — note them.

## Cadence

Quarterly (March, June, September, December), or on request. Don't refresh more often than
monthly: a single auction moves a small band, and the dashboard shouldn't jitter.
