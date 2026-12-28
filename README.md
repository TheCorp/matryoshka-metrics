# 🪆 Matryoshka Metrics

A dashboard for understanding the Russian economy and how the war, energy, and trade affect its fiscal, debt, and deficit situation. Every doll you open is another deficit.

**Live dashboard:** serve this repo with any static host (or GitHub Pages) and open `index.html`. Structure: `index.html` (markup), `style.css`, and `app.js` (data, charts, live Sheet fetch).

## What it tracks

Monthly series from January 2025, updated as new data publishes:

- **NWF (National Wealth Fund)** — total and liquid balances, gold vs. yuan composition
- **Fiscal rule** — monthly purchases/sales for the NWF, Urals price vs. the cutoff ($60 in 2025, $59 in 2026, $50 from 2027), plus a 2027 scenario table and interactive hypothetical chart
- **Federal budget** — deficit (monthly, YTD, % of GDP), oil & gas revenues, expenditures
- **OFZ debt** — issuance split between fixed-rate and floating-rate bonds
- **CBR liquidity** — repo operations, banks' liabilities to the central bank, structural liquidity deficit
- **Reserves & gold** — total international reserves, monetary gold stock and sales
- **Rates & inflation** — key rate, 10-year OFZ yield, headline/core/SAAR inflation
- **Damper & buffers** — fuel damper payments vs gross oil & gas revenue, Treasury cash (months of spending), net deposit flow ex-interest, cash in circulation (M0), systemically important banks' share of OFZ placements
- **Fuel** — refining throughput, refined-product imports by type (with barrels/day equivalents), and a gasoline balance chart (output + imports vs. seasonal demand, missing chunk = stocks & rationing)

## How the data works

The site has no build step and no dependencies — just `index.html` + `style.css` + `app.js` + `data.json`. On load it fetches `data.json` (58 monthly metrics, exported from the maintainer's private working dataset) and merges it over an embedded snapshot; if the fetch fails it falls back to the snapshot and says so.


Conventions: blank = not published / not found, never zero (except entered zeros, e.g. suspended operations). Derived series are labelled. Every value carries its source URL in the explorer/CSV. CBR gold sales are shown positive = sold.

## Caveats

Russian official data is increasingly classified or delayed (refined-product imports, gasoline output, vostro balances have no official monthly series); those rows are tracker/industry estimates and are flagged as such in the dashboard's methodology section.
