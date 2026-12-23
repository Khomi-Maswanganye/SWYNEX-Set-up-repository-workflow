# Assumptions

The data synthetic practice data.

- One row: The task her represents the delivery pipeline. Each row represents one run of a process.
- Columns: There are 5 volumes columns, which are run_id, stage, status, duration and version.
- Unit: The column with a unit is the duration, which is int seconds.
- Status values: The status has 3 values: pending, open and cloesd.
- Missing values: If a value is missing, I will not replace the values or invent new values. Instead, I will leave it blank, flag the row as invalid and record why.
- Rule: duration_seconds must be equal or greater than 0.
