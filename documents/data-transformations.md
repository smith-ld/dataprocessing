# Data Transformations

This document covers the data transformation pipeline and how features are preprocessed before model training.

## Transformation Pipeline

The transformation process happens in this order:

1. LLM analyzes features and recommends transformations
2. Recommendations are saved to the database
3. User reviews and selects which to apply
4. Transformations execute in sequence
5. Model is trained
5. Transformed data is fed into the ML model

All transformation logic is in `src/core/transformations.py`.

## Numeric Transformations

### Standard Scaling

Centers the feature to mean=0 and scales to variance=1. Implemented as scikit-learns `StandardScaler`
```python
scaled = (value - mean) / std_dev
```


## Categorical Transformations

### One-Hot Encoding

Creates binary columns for each category. Implemented as scikit-learns `OneHotEncoder`

Example:
```
color: ['red', 'blue']
color_red: [1, 0]
color_blue: [0, 1]
```


### Label Encoding

Assigns integers to categories.

Used when categories have an inherent order or for tree-based models that handle label encoding well.

Example:
```
size: ['small', 'medium', 'large']
→ [0, 1, 2]
```

### Imputation
Imputes identifiers. Uses scikit-learns `SimpleImputer` class.

## Datetime Transformations

### Extract Components

Breaks datetime into separate numeric features.

Components: year, month, day, hour, minute, day_of_week

## Implementation Details

### Transformation Classes

Each transformation type has a class in `src/core/transformations.py` implementing:
- `fit(data)`: Learn parameters from training data
- `transform(data)`: Apply transformation to new data
- `fit_transform(data)`: Combined fit and transform

This follows the scikit-learn transformer interface.

### Saving Fitted Transformers

After fitting transformers on training data, they're serialized and saved with the model. This ensures the same transformation parameters apply to new data during prediction.

Without saving, you'd recompute means/ranges on test data, leading to data leakage.
