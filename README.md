# NIBM Data Engineering — Lab 03: Incremental Ingestion and Change Capture

Lecture 04: Incremental ingestion and Change Data Capture (CDC).

This project implements the four lab tasks using Python and PostgreSQL:
- Decision policy for monthly ingestion.
- Atomic monthly data replacement.
- Inclusive monthly range processing.
- Atomic CDC event application with checkpoint management.

Previous Lab 02 dbt models are supplied complete. Use a dedicated `nyc_taxi_lab03` database. The Lab 02 database remains separate and is not modified.

## Bundled Synthetic Classroom Data

These are invented records in a subset of NYC TLC column names, not actual TLC records or authoritative zone IDs.

- January: 4 source rows (3 accepted, fare 60).
- February: 2 source rows (fare 40, missing tip column).
- March: 2 source rows (fare 30, one unknown pickup zone).
- Corrected January: 2 accepted rows (fare 33).

Do not edit these fixtures; copy them to the ignored working cache. No source downloads are used.

All data are bundled in `data/samples/` (three months, a zone lookup, and corrected January). The `setup` command copies missing files into the ignored `data/raw/` cache and loads reference zones. `stage-correction` replaces only the working January file. `restore-samples` restores working files but does not change the database; use a fresh dedicated database for a complete replay.

## Project Setup

From the project root:

1. Copy `.env.example` to `.env`.
2. Configure the PostgreSQL connection credentials.
3. Create the `nyc_taxi_lab03` database.
4. Install dependencies:

   `uv sync --project etl`

   `uv sync --project dbt`

5. Prepare the database and sample data:

   `uv run --project etl python etl/cli.py setup`

## Implemented Tasks

### TODO 1 — Decision Policy

Implemented `choose_action()` in `etl/policy.py`.

- `LOAD`: No previous checksum exists.
- `SKIP`: Incoming checksum matches the previous checksum and force replacement is not requested.
- `REPLACE`: The file has changed or force replacement is requested.

### TODO 2 — Atomic Monthly Replacement

Implemented `apply_month()` in `etl/pipeline.py`.

The function:
- Deletes existing records for the selected month.
- Loads the cleaned records.
- Checks the loaded row count.
- Inserts or updates monthly ingestion metadata.
- Supports simulated failure to verify transaction rollback.

### TODO 3 — Inclusive Monthly Range

Implemented `run_range()` in `etl/pipeline.py` to process every month between the start and end dates, including both endpoints.

### TODO 4 — CDC Application

Implemented `sql/cdc_demo/apply.sql`.

The CDC process:
- Locks and reads the checkpoint.
- Processes only events with IDs greater than the last processed event ID.
- Applies INSERT and UPDATE events using an upsert.
- Applies DELETE events to the target table.
- Updates the checkpoint within the same transaction.

This ensures that target changes and checkpoint updates are committed or rolled back together.

## Testing and Verification

### Automated Tests

Command executed:

`uv run --project etl --python 3.12 --with pytest pytest tests/ -v`

**Result: 9 passed.**

- Policy tests: 7 passed.
- Sample tests: 2 passed.

### Integration Test

Command executed:

`uv run --project etl --python 3.12 python tests/integration.py`

**Result: PASS.**

Verified:
- Initial monthly loads.
- Skipping unchanged files.
- Inclusive monthly range processing.
- Rollback after simulated replacement failure.
- Corrected monthly replacement and retry.

Final expected sample totals after correction: **6 trips and 103.00 in fares**.

### CDC Verification

The CDC demonstration was executed in the main `nyc_taxi_lab03` database.

Verified:
- Initial customer INSERT events.
- Customer UPDATE.
- Customer DELETE.
- New customer INSERT.
- Atomic rollback and successful retry.
- Repeated application without duplicate changes.

Final target table:

| Customer ID | City |
|---|---|
| 101 | Colombo |
| 102 | Matara |
| 104 | Negombo |

Final CDC checkpoint: **6**.

## dbt Instructions

Clear inherited `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, and `DB_PASSWORD` environment variables before running dbt.

Run `dbt debug` with the root `.env` and verify the connection fields before running `dbt build`.

## Repository and Data Notes

- Track bundled synthetic fixtures and code.
- Never commit the working cache, credentials, virtual environments, or LMS materials.
- Dependency installation may require internet; the lab data path does not.
- The separate optional integration script requires a fresh `nyc_taxi_lab03_test` database.
- The CDC demonstration uses the main `nyc_taxi_lab03` database.
- For CDC, run `sql/cdc_demo/setup.sql`, then `reset.sql` before seeding.
- Customer IDs are immutable.
- The CDC demo assumes sequential source transactions and one consumer.
- No real TLC data or full historical archive is required.

## Completed Pipeline Verification

### ETL Monthly Loads

Loaded January, February, and March 2024 using the bundled synthetic data.

| Month | Loaded Trips | Total Fares |
|---|---:|---:|
| January 2024 | 2 | 33.00 |
| February 2024 | 2 | 40.00 |
| March 2024 | 2 | 30.00 |
| **Total** | **6** | **103.00** |

A simulated failure during January replacement raised a RuntimeError. Database verification confirmed that the original January records remained unchanged, demonstrating transaction rollback.

A subsequent corrected January replacement succeeded. Re-running the January–March backfill returned SKIP for all three months, demonstrating idempotent processing.

### dbt Build

Command executed from the `dbt` directory:

`uv run --env-file ../.env dbt build --profiles-dir .`

**Result: PASS=17, WARN=0, ERROR=0, SKIP=0, TOTAL=17.**

- 5 models built successfully.
- 12 tests passed.
- 2 sources configured.
- `dim_locations`: 3 rows.
- `fct_trips`: 6 rows.
- `daily_taxi_report`: 6 rows.

### Data Reconciliation

Verified that the raw data, fact table, and daily report agreed:

| Layer | Trip Count | Total Fares |
|---|---:|---:|
| Raw | 6 | 103.00 |
| Fact | 6 | 103.00 |
| Daily Report | 6 | 103.00 |

### CDC Final Verification

The CDC checkpoint reached event ID **6**. Source and target customer IDs and cities matched after processing.

