# Berka Banking Data Pipeline (Databricks)

A metadata-driven Bronze-Silver-Gold data pipeline on the Berka banking dataset (a real Czech bank, 1993-1998: 8 tables, about 1 million transactions), built with Databricks, Delta Lake and PySpark.

> Learning project. The architecture is inspired by the Databeli end-to-end Databricks tutorial. The dataset, data analysis, metadata design and load strategy are my own.

## Status
| Area | Status |
|---|---|
| Dataset analysis, ER diagram, data dictionary | Done |
| Metadata tables (registry, parameters, watermarks, run log) | Done |
| Notebooks to read the table list and table parameters | Done |
| Source to Bronze (Auto Loader) | In progress |
| Silver (cleaning, Czech to English mapping, MERGE on loan) | Planned |
| Gold (customer_360, district_performance, loan_risk_summary) | Planned |
| Data quality checks, Databricks Job and schedule | Planned |

## Architecture
Source files -> **Bronze** (raw, append-only) -> **Silver** (cleaned, typed, deduplicated) -> **Gold** (business summaries). A set of metadata tables tells the pipeline what to load and how, so adding a table means inserting rows, not changing code.

## Dataset and data issues found
- Dates stored as YYMMDD integers: a default 2-digit-year parse turns 1993 into 2093, so a century prefix is added before parsing.
- Czech coded values (for example POPLATEK MESICNE) translated through a mapping table instead of hardcoded.
- birth_number packs birth date and gender (50 added to the month for women).
- Blanks and '?' values that need different handling.

## Load strategy
| Table | Load type | Why |
|---|---|---|
| district, account, client, disp, card, orders | FULL | Static snapshots |
| loan | MERGE | Loan status really changes over time |
| trans | APPEND (watermark on date) | Transactions never change once recorded |

## Design decisions
- Bronze is append-only with run id, load time and source file on each row. Silver keeps the latest row per key.
- Business dates are not modification timestamps, so no fake updated_at is created.
- Free Edition cannot reach a local SQL Server, so SQL Server extracts land as files in a Unity Catalog Volume. SQL Server is used to simulate historical and incremental batches.

## Repo structure
- `docs/`: ER diagram, data dictionary, metadata design, value mapping
- `sql/`: SQL Server source setup
- `notebooks/`: Databricks notebooks (metadata setup and ingestion)

## Tools
Databricks (Free Edition), PySpark, Delta Lake, Unity Catalog Volumes, SQL Server, Auto Loader.

## Dataset
Berka dataset (PKDD'99 Discovery Challenge). Data files are not included in this repository.

## Next steps
Silver layer, loan MERGE demo, Gold tables, data quality checks, scheduled Job.
