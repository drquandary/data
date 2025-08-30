# Data Directory

Shared data resources and databases for BSC AI Applications.

## Purpose

This directory contains shared data resources, normative databases, and reference datasets used across multiple BSC AI applications.

## Contents

- `normative_data.db`: Normative data database for age-related metrics and thresholds
- `tms_planner.db`: Database for TMS target planning and stimulation protocols
- Database support files (.db-shm, .db-wal): SQLite support files

## Database Schema

### Normative Data Database
Contains age-normalized reference data for:
- MRI quality metrics (MRIQC normative thresholds)
- Age-specific quality control parameters
- Population normative values for imaging metrics

### TMS Planner Database  
Contains reference data for:
- Brain target coordinates
- Stimulation protocols
- Safety parameters
- Anatomical reference data

## Usage

These databases are accessed by various BSC AI applications:

```python
from common_utils.database import get_db_connection

# Access normative data
db = get_db_connection("data/normative_data.db")

# Access TMS planning data
tms_db = get_db_connection("data/tms_planner.db")
```

## Applications Using This Data

- `age_normed_mriqc_dashboard`: Uses normative_data.db for age-specific QC thresholds
- `tms_target_planner_lite`: Uses tms_planner.db for target planning and protocols
- Other applications may reference these databases for quality control and normative comparisons

## Maintenance

Database files are maintained by the respective applications. Updates should be coordinated across applications to ensure data consistency.

## Security Note

Ensure no PHI (Protected Health Information) or personally identifiable information is stored in these databases. All data should be de-identified and aggregated.