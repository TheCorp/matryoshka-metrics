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
- **Fuel** — refining throughput, refined-product imports by type (with barrels/day equivalents), and a gasoline balance chart (output + imports vs. seasonal demand, missing chunk = stocks & rationing)

## How the data works

The site has no build step and no dependencies — just `index.html` + `style.css` + `app.js`. On load it fetches live data from a public Google Sheet (51 monthly metrics, anyone-with-link view) and merges it over an embedded snapshot, so new months and metrics appear automatically when the sheet is updated. If the fetch fails, it falls back to the embedded snapshot and says so.

Data sheet: https://docs.google.com/spreadsheets/d/1pgBeE6D-L3XBZvtlhYzdG37uoS1JA3mVX2HH2Vb8o3Y/edit

Conventions: blank = not published / not found, never zero (except entered zeros, e.g. suspended operations). Derived series are labelled. Every value in the sheet's Sources tab carries its source URL. CBR gold sales are shown positive = sold.

## Caveats

Russian official data is increasingly classified or delayed (refined-product imports, gasoline output, vostro balances have no official monthly series); those rows are tracker/industry estimates and are flagged as such in the dashboard's methodology section.
