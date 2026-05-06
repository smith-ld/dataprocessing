

# Overview

This project utilizes Large Language Models (LLMs) to understand the best preprocessing methods for machine learning models. By having LLMs parse what types of transformations should be made for features, its recommendations are parsed and then transformations are made via a set of pre-existing selections. Machine Learning (ML) models are created and prepared for deployment, and an end-user has availability to explore hypothetical scenarios with data they input. 

For details on specific architectures, see the following documents. Otherwise, continue for a broad project overview and setup guide.

- [Architecture](documents/architecture.md)
- [Data Transformations](documents/data-transformations.md)
- [Database Schema](documents/atabase-schema.md)
- [LLM Integration](documents/llm-integration.md)
- [Setup Guide](documents/setup-guide.md)
- [Workflow](documents/worklow-guide.md)


# Setup
The project is composed of 4 docker containers, encapsulated into a compose file.  

Final setup is required to have the project function. This includes: 
- Environment variables via a .env file.
- Path to an on system file storage folder.
- An Anthropic API key, if not using a local LLM.
- If using a local LLM, downloaded deepseek:8b and is ready for utilization.
- Docker installed. 


## Containers
The 4 containers are as follows:


| Container name | Purpose                                             | Exposed ports                  | Volume (File) Mount                                  |
| -------------- | --------------------------------------------------- | ------------------------------ | ---------------------------------------------------- |
| redis-main     | In memory caching via Redis                         | External: 8008<br>Docker: 6379 | None                                                 |
| tq             | Task queue to parse LLM responses and train models. | None                           | Set via volumes definition. Default is project root. |
| web            | Web server                                          | External:5001<br>Docker:5001   | Set via volumes definition. Default is project root. |
| database       | Postgres database                                   | External:8081<br>Docker:5432   | None                                                 |

To run, inside the compose folder, run 

```
docker compose up -d
```


# Workflow

1. Once Docker is running, there are four containers up. Head to `127.0.0.1:5001` to see the webpage. 
2. Use one of the example files and upload it.
3. See a data preview, refresh the page after a few minutes so that the LLM can parse features. 
4. Enter your response variable.
5. After loading the next page, refresh the page after ~10 seconds so the model can train. 
6. View results, and continue to the next page to conduct exploration. 
7. Explore your results and hypothetical scenarios.



# Infrastructure

1. Ephemeral data is set via Redis. Redis is used to cache some data, like the model type, model object, and chart visuals to help improve performance in the event of page refreshes. 
2. Persistent data is storage in a Postgres database. An ERD is in the /config folder. The database contains the following tables: 
	1. col_transformations: Storing feature transformation data
	2. trained_models: Model definitions and objects
	3. uploaded_data: Descriptors of uploaded_data
	4. runs: Information for each user upload (under which the entire workflow is considered as a "run")
3. Server
	1. A flask server which serves the webpages, and routes to a task queue, Postgres, and Redis for data fetching and saving.
4. Task queue, built to asynchronously conduct analysis on user's uploaded data, model training, and integrate with a LLM to send and receive queries. 


![](documents/automated_ml_erd.png)


# Model Integrations

## Anthropic
- This is the current setup. You can get an API key from platform.claude.com.

## Local
- A local model is optional. Adjustments will have to be made to use this with more reliability, as I found that on occasions an 8B parameter model does not return a proper JSON file, which is needed to parse its response. 
