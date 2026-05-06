# Setup Guide

This guide covers the complete setup process for the automated data processing system.

## Prerequisites

You need the following installed before starting:
- Docker and Docker Compose
- Python 3.9+ (for local development)
- An Anthropic API key from platform.claude.com, or Ollama with deepseek:8b downloaded

## Environment Configuration

Create a `.env` file in the `/config` folder with the following variables:

```
# Database
POSTGRES_USER='backend_user'
POSTGRES_HOST='database'
POSTGRES_PORT=5432
DATABASE_NAME='automated_ml'
POSTGRES_PASSWORD=4576
UPLOAD_DIR='../../uploaded_files'
REDIS_PORT=6379

# ---- LLMs ---
# default is anthropic
LLM_PROVIDER=anthropic
ANTHROPIC_API_KEY=<KEY HERE>

# Use Ollama
#LLM_PROVIDER=ollama
#OLLAMA_HOST='localhost'
#OLLAMA_PORT=11434


```

## File Storage Setup

The system needs a directory on your host machine to store uploaded files and trained models. I did this to see that files are actually being uploaded.

1. Create a directory somewhere on your system:
   ```
   mkdir -p ~/uploaded_files
   ```

## Running the System

Navigate to the compose folder and start all containers:

```bash
cd compose
docker compose up -d
```

This spins up all four containers:
- Postgres database on port 8081
- Redis on port 8008
- Flask web server on port 5001
- Task queue worker (no external ports)

## Verifying the Setup

Check that all containers are running:

```bash
docker compose ps
```

All four containers should show as "Up". If any are down, check logs:

```bash
docker compose logs [container_name]
```

Access the web interface at `http://127.0.0.1:5001`. If the page loads, the setup is complete.

## Local LLM Setup (Optional)

If you want to use a local model instead of Anthropic:

1. Install Ollama from ollama.com
2. Pull the deepseek model:
   ```
   ollama pull deepseek:8b
   ```
3. Set `LLM_PROVIDER=ollama` in your .env file
4. Make sure Ollama is running before starting the containers

Note: The 8B model sometimes fails to return proper JSON. Anthropic is more reliable for production use.

## Troubleshooting

### Database Connection Issues
If the web container can't connect to the database, wait 10-15 seconds after starting containers. Postgres needs time to initialize.

### Redis Connection Errors
Check that the Redis container is running and the REDIS_HOST in .env matches the container name.

### File Upload Failures
Verify that the volume mount path exists on your host machine and has write permissions.

### LLM API Errors
Double-check your Anthropic API key. Make sure it's active and has available credits.