# Production Build Analytics (Power BI)

A Power BI report that tracks vehicles through a multi-stage production build: factory start, dispatch, arrival at the dealer, body shop start and finish, ready for pick-up, and final delivery. It shows how many units are in the pipeline, how long each stage takes against the overall average, and which units are running late.

> **All data in this project is fictional.** It was created for portfolio purposes and does not describe any real company, customer or vehicle.

## Screenshot

![Report](docs/report.png)

## What the report shows

- **Current builds in process** vs. all units, with delivery-status groupings (not yet released, scheduled for pick-up, in transit, delayed, delivered)
- **Average days per stage** (factory build, dispatched, arrived at dealer, released to body shop, body start/finish, ready for pick-up, drive-away, final delivery) compared with the overall average, with arrows and colour cues for faster/slower
- **% change vs. total average** for each stage
- **Body-shop duration distribution** using a normal-distribution curve (mean and +/-3 sigma markers) built from the actual body start-to-finish days
- **Bookmarks** to switch between saved views

## Model

| Table | Type | Purpose |
|---|---|---|
| Master Tracking | Imported (Excel) | One row per unit with all milestone dates and status |
| MT Calculations | Calculated | Per-unit days to complete and days in body shop |
| _Rollup Build | Calculated | Per-unit stage durations used for average and difference measures |
| _Rollup TOTAL AVG Build | Calculated | Overall-average comparison table |
| _Static Rollup Build | Calculated | Static reference rollup |
| Normal Distribution | Calculated | X values and bell-curve measure |
| Calendar_build | Calculated | Date table |

See [docs/dax-measures.md](docs/dax-measures.md) for all measures and calculated columns, and [docs/data-dictionary.md](docs/data-dictionary.md) for the source columns.

## Open it yourself

1. Download or clone this repo.
2. Put `ProductionAnalytics.xlsx` (in `data/`) in a folder, e.g. `C:\Portfolio Data`.
3. Open `Production Build Analytics.pbip` in Power BI Desktop (enable *Power BI Project (.pbip)* under Options > Preview features if needed).
4. If prompted, set the **DataFolder** parameter to your folder (Home > Transform data > Edit parameters), then Refresh.

## Repo layout

```
data/                                          ProductionAnalytics.xlsx (fictional demo data)
docs/                                          report screenshot, DAX measures, data dictionary
Production Build Analytics.pbip                Power BI Project entry file
Production Build Analytics.Report/             report pages and visuals
Production Build Analytics.SemanticModel/      data model (tables, measures, relationships)
```
