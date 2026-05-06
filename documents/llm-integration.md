# LLM Integration

This document explains how the system uses Large Language Models to recommend data transformations.

## Purpose

The LLM analyzes features in uploaded datasets and recommends preprocessing steps. Instead of manually deciding which transformations to apply, the LLM examines feature names, data types, and sample values to suggest appropriate methods.

## Supported Providers

### Anthropic (Default)

Uses Claude via the Anthropic API. This is the recommended option because:
- Reliable JSON output formatting
- Good performance on structured data analysis
- Consistent results

Set up in `src/core/anthropic_llm.py`. Requires an API key from platform.claude.com.

### Ollama (Local Option)

Uses deepseek:8b running locally through Ollama.

Trade-offs:
- No API costs or internet dependency
- Slower than cloud models
- Sometimes returns malformed JSON, causing parsing errors

Set up in `src/core/ollama.py`. Requires Ollama installed and the model downloaded.

## How It Works

When a user uploads a file, the system sends feature information to the LLM with a structured prompt.

### Input Data

The prompt includes:
- Feature names
- Data types (numeric, categorical, datetime)
- Sample values from the dataset
- Number of unique values (for categorical features)
- Null value counts

This gives the LLM context to understand what each feature represents.

### Prompt Structure

Prompts are defined in `src/core/prompt_templates/prompts.py`.

The system asks the LLM to:
1. Analyze each feature
2. Recommend specific transformation methods
3. Return results as JSON with a defined schema



### Response Parsing

The LLM returns JSON like:
```json
{ 
    "recommended_model": "linear_regression",
    "reason": "brief explanation"

}
```

The parser in `src/task_queue/llm_tasks.py` extracts this JSON and creates database entries in the `col_transformations` table.

## Available Transformations

The LLM can recommend from a predefined set of transformations, as requested during prompting:

```json
{
  "column_name": "string",
  "semantic_type": "numeric | categorical | datetime | text | identifier | unknown",
  "transformation_type": "none | drop | numeric_scale | categorical_encode | datetime_parse | text_vectorize | impute",
  "reason": "brief explanation"
}
```

The transformation implementations are in `src/core/transformations.py`.

## Applying Transformations

After the LLM recommends transformations, they're stored but not immediately applied. The user can:
1. Review recommendations
2. Use recommendations to route to hard coded functions, fit and transform features.
3. Trigger model training

When training starts, the task queue worker fits and transforms features before fitting the model.

## Error Handling

### Malformed JSON

If the LLM returns invalid JSON, the program is not designed to catch this error. It will crash. 

### Unsupported Transformations

If the LLM recommends a transformation not in the predefined list, no transformation will happen.

## Customizing Features

To change how the LLM analyzes features, add the hard coded functions, add routing to such function, and edit the prompt templates in `src/core/prompt_templates/prompts.py`.

You can:
- Add more context about the domain
- Request additional metadata in the response
- Change the transformation options presented to the LLM
- Adjust the output format

After modifying prompts, test with the local Ollama setup first to avoid burning through API credits.

## Cost Considerations

Each file upload triggers `N + 1` LLM calls. One call for each feature, and one call to determine the model type. For Anthropic I found that it is around this:
- Typical prompt: ~800 tokens
- Typical response: ~50 tokens
- Cost per call: $0.01-0.03 depending on model and feature count

