# Workflow Guide

This document walks through the complete user workflow from file upload to predictions, explaining what happens at each step.

## Step 1: File Upload

Navigate to `http://127.0.0.1:5001` and upload a CSV file.

**What happens**:
1. Flask receives the file and validates it's a CSV or XLSX
2. File is saved to disk in the configured upload folder
3. A new run ID is generated (integer)
4. Entries are created in `runs` and `uploaded_data` tables
5. An LLM task is queued to analyze features
6. User is redirected to the data preview page

**Expected wait time**: Immediate redirect, but LLM analysis takes 5-30 seconds.

## Step 2: Data Preview

The data preview page shows the first 5 rows of the uploaded data.


**What happens**:
1. Flask loads the CSV from disk and displays a sample
2. In the background, the queued LLM task is processing
3. The LLM analyzes feature names, types, and sample values
4. Transformation recommendations are saved to `col_transformations`


## Step 3: Select Target Variable

Once transformations load, the user selects which column to predict (the target variable).

**What happens**:
1. User selects target from dropdown
2. Flask validates that the target exists in the dataset
3. Target variable is stored (either in session or passed via URL)
4. User is redirected to the transformation review page


## Step 4: Review Transformations

The transformation review page shows:
- Each feature and its data type
- LLM's recommended transformation
- LLM's reasoning for the recommendation
- Option to accept/reject each transformation

**What happens**:
1. Flask loads transformation recommendations from `col_transformations`
2. User reviews the recommendations and their reasoning
3. User selects the response variable and goes to the next page to train the model
4. A model training task is queued
5. User is redirected to the results page

## Step 5: Model Training (Background)

While the user waits on the results page, the task queue is training a model.

**What happens**:
1. Task queue loads the uploaded CSV
2. Data is split into train/test sets
3. The model is trained based on LLM recommendation
4. Model object is saved to `trained_models` table
5. Model object is also cached in Redis for fast access
6. Performance charts are generated and cached in Redis

**Expected wait time**: 10-60 seconds depending on dataset size and model complexity.

## Step 6: View Results

Once training completes, the results page displays:
- Model type selected
- Performance metrics (accuracy, precision, recall, F1, etc.)
- Confusion matrix or residual plots
- Feature importance rankings

**What happens**:
1. Flask checks Redis cache for charts and metrics
2. If not in cache, loads from `trained_models` table
3. Charts are displayed directly from cached base64 images
4. User can review model performance before moving to predictions

## Step 7: Explore Predictions

The exploration page allows users to input hypothetical values and see predictions.

**What happens**:
1. User enters values for each feature
2. Flask loads the trained model from Redis (or Postgres if not cached)
3. Input values are transformed using the same transformations from training
4. Model makes a prediction
5. Prediction result is displayed to the user
6. User can adjust inputs and get new predictions instantly

**Expected wait time**: Predictions are near-instant (<1 second) since the model is cached.

## Navigation Flow

```
Upload File
    v
Data Preview (refresh to load transformations)
    v
Select Target Variable
    v
Review Transformations
    v
Click "Train Model"
    v
Results Page (refresh to see results)
    v
Explore Predictions
```

## Refresh Requirements

The UI requires manual refreshes at two points:
1. After upload, to see transformation recommendations and your ability to input the response variable.
2. After clicking "Train Model", to see results

This is because tasks run asynchronously. The web server doesn't block waiting for completion.

Future improvements could add:
- WebSocket connections for real-time updates
- AJAX polling to check task status
- TypeScript/React frontend for dynamic page refreshes
- Progress bars showing task completion percentage

## Error States

### LLM Analysis Fails
- **Cause**: API key invalid, rate limit hit, or malformed response
- **Resolution**: Check API key, wait for rate limit reset, or retry

### Model Training Fails
- **Cause**: Invalid target variable, insufficient data, or transformation error
- **Resolution**: Check logs, ensure target has valid values, verify transformations

### Prediction Fails
- **Cause**: Model not found or input values out of expected range
- **Resolution**: Retrain model or adjust input values

## Data Persistence

Data persists across browser sessions:
- Uploaded files remain on disk
- Run data stays in Postgres
- Cached models stay in Redis until container restarts

To restart a workflow:
1. Clear Redis cache: `docker exec redis-main redis-cli FLUSHALL`
2. Delete run from Postgres: `DELETE FROM runs WHERE id = ?`
3. Upload a new file

## Multiple Users

The current setup supports multiple concurrent users. Each upload creates a unique run ID, keeping workflows isolated.

However:
- Redis cache is shared.
- File storage is shared. Filenames are not unique to runs, so would be overwritten if two files have the same name.
- There is no authentication (anyone with access can view any run's data if they know the run ID)

