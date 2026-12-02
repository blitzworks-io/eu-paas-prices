# PaaS and VPS prices, checked 2 December 2026

What it costs to host a side project at 11 providers, EU and US side by side: the smallest always-on instance, a small database, and the free tier where there is one. `prices.csv` and `prices.json` hold the same 49 rows.

This table is published by BlitzWorks, which runs blitz.cloud, one of the providers listed. Every row links to the page it came from, so you can check us.

Prices change. Check the source URL before you rely on a row.

## Columns

| Column | Meaning |
|---|---|
| `provider`, `product`, `plan` | Whose price, and the name the provider uses |
| `kind` | `plan` (a fee for an account or workspace), `compute`, `database`, `server` or `usage` (a rate) |
| `memory_mb` | Memory of the instance, empty where the page does not give one |
| `price_monthly` | Price per month in `currency`, as the provider prints it |
| `vat` | `incl`, `excl`, or `unstated` when the page does not say |
| `source_url`, `fetched` | The page the number was read from, and the day |
| `age_days`, `stale` | Days since `fetched` on the day of writing; `stale` is true after 14 days. Recompute them when you reuse the data |
| `note` | Limits and conditions printed next to the price |

## Method

On 2 December 2026 each pricing page was downloaded and every number in the table was found in the page's own text. Where a page renders its table with a billing toggle, the row says which billing period the number belongs to. Numbers that only appear in a cost estimator or a worked example were left out, with one exception noted in the Fly.io row. Nothing is estimated and no currency is converted.

The blitz.cloud rows come from its pricing page and its own plan list.

## Gaps

- Hetzner's cloud page shows "from" prices only, without memory sizes.
- Railway bills by use. The table gives the rates, not a monthly bill.
- Fly.io machine prices are for its lowest-priced regions; other regions cost more.
- Heroku also lists newer Fir dynos; the table has the Cedar dynos the pricing page leads with.
- Vercel, Northflank's database prices and DigitalOcean's managed databases are not in the table.

## Licence

The data is under [CC BY 4.0](LICENSE): use it for anything, credit "eu-paas-prices by BlitzWorks" with a link to this repository.

Heroku, Render, Railway, Fly.io, DigitalOcean, Koyeb, Northflank, Sliplane, Coolify and Hetzner are names of their owners, used here only to say whose price a row shows.
