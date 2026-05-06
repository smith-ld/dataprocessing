# System Architecture

This document breaks down how the different components interact and why the system is designed.

## High-Level Overview

The system uses a microservices architecture with four containers:
1. Flask web server - handles user requests and renders pages
2. Task queue worker - processes jobs asynchronously
3. Redis - caches ephemeral data and manages the task queue
4. Postgres - stores persistent data

Data flows from the user through the web server, which delegates heavy processing to the task queue. The task queue interacts with the LLM, transforms data, trains models, and saves the model to Postgres.

## Component Details

### Web Server (Flask)

Located in `src/frontend/server.py`.

The Flask server is responsible for:
- Rendering HTML pages and serving static assets
- Accepting file uploads from users
- Reading from Postgres and Redis to display data
- Enqueueing jobs to the task queue
- Managing the user's workflow state

It does NOT handle data processing or model training directly. Those operations are delegated to the task queue to prevent blocking the web server.

### Task Queue

Built on Huey, configured in `src/task_queue/huey_config.py`.

The task queue handles:
- Parsing uploaded CSV files
- Sending feature data to the LLM for transformation recommendations
- Applying transformations based on LLM responses
- Training machine learning models
- Generating prediction results

Tasks run asynchronously. The web server queues a task and immediately returns to the user. The task processes in the background, and results appear when the user refreshes.

### Redis

Used for two purposes:

1. **Task Queue Backend**: Huey uses Redis to store queued tasks and their status.
2. **Ephemeral Caching**: The application caches data that doesn't need to persist long-term:
   - Trained model objects
   - Chart visualizations (base64 encoded images)
   - Model type information

Caching in Redis speeds up page loads. Instead of re-querying Postgres or re-generating charts, the server pulls from Redis.

### Postgres Database

Stores all persistent data across four tables:

1. **runs**: Each file upload creates a new run. Contains the run ID and timestamp.
2. **uploaded_data**: Metadata about uploaded files (filename, run ID, file path).
3. **col_transformations**: Feature transformation recommendations from the LLM and their applied state.
4. **trained_models**: Model configuration, metrics, and serialized model objects.

See `config/ERD.png` for the entity relationship diagram.

## Data Flow

Here's how data moves through the system during a typical workflow:

1. User uploads a CSV file through the web interface
2. Flask saves the file to disk and creates entries in `runs` and `uploaded_data` tables
3. Flask enqueues an LLM task to analyze the features
4. Task queue worker picks up the job, sends feature descriptions to the LLM
5. LLM responds with transformation recommendations (as JSON)
6. Worker parses the JSON and saves recommendations to `col_transformations` table
7. User selects a target variable on the web interface
8. Flask enqueues a model training task
9. Worker applies transformations, trains a model, saves to `trained_models` and caches in Redis
10. User views results from Postgres, with charts loaded from Redis cache

## Container Communication

Containers communicate via Docker's internal network:
- Web server connects to Redis at `redis-main:6379`
- Web server connects to Postgres at `database:5432`
- Task queue connects to both Redis and Postgres using the same addresses

External access is through exposed ports (5001 for web, 8081 for Postgres, 8008 for Redis).
