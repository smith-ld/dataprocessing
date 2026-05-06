# Database Schema

This document details the Postgres database structure and how tables relate to each other.

## Schema Overview

The database has four main tables:
- `runs`: Top-level workflow instances
- `uploaded_data`: File metadata
- `col_transformations`: Feature transformation recommendations
- `trained_models`: ML model definitions and results

An ERD is available in `/documents/automated_ml_erd.png` showing the relationships.

## Tables

### runs

Tracks each user workflow. A run is created when a file is uploaded and persists through the entire workflow.

**Columns**:
```sql
    id serial PRIMARY KEY ,
    status varchar(64),
    date_created date default current_date
```

**Relationships**:
- One run has one uploaded_data entry
- One run has many col_transformations entries
- One run has one or more trained_models entries

**Usage**: The run ID is passed through the entire workflow to link all related data. When a user accesses a page, the run ID determines which data to load.

### uploaded_data

Stores metadata about uploaded CSV files.

**Columns**:
```sql
    id UUID default gen_random_uuid() PRIMARY KEY ,
    run_id int references runs(id),
    filename text,
    data_type varchar(512),
    date_created date default current_date
```

**Relationships**:
- Belongs to one run

**Usage**: The filepath is used to load the dataset when training models or generating predictions. Metadata like row/column counts is displayed on the data preview page.

### col_transformations

Stores the LLM's transformation recommendations for each feature.

**Columns**:
```sql
    id UUID default pg_catalog.gen_random_uuid() PRIMARY KEY,
    data_ref_id UUID references uploaded_data(id),
    run_id int references runs(id),
    column_name varchar(512),
    column_data_type varchar(128),
    column_transformation_recommendation varchar(128),
    reason text,
    is_response_variable bool,
    transformation_data bytea,
    transformation_data_type varchar(512)

```
**Relationships**:
- Belongs to one run
- One row per feature


### trained_models

Stores trained model information and serialized model objects.

**Columns**:
```sql
    id UUID default pg_catalog.gen_random_uuid() PRIMARY KEY ,
    run_id int references runs(id),
    model bytea,
    model_type varchar(512)
```

**Relationships**:
- Belongs to one run

**Usage**: After model training completes, the model object and metadata are saved. 
