# Mental Health Prediction API

A course project exploring how social media habits relate to student mental health,
with a logistic regression model served through a Flask REST API.
It is not a diagnostic tool.

## Files
- `01_analysis_and_model.ipynb`: data cleaning, charts and model testing
- `02_api_service.ipynb`: trains the model and runs the API
- `03_api_client.ipynb`: calls the API with 10 test cases

## Results
The logistic regression model reached 82% accuracy on a 30% test split.
It predicts whether a student's Mental Health Index is at or above the median.

## Endpoints
- `GET /John_Smela/sample`: example input
- `GET /John_Smela/explain`: description of each field
- `POST /John_Smela/evaluate`: returns 1 (at or above median) or 0

## How to run
1. `pip install -r requirements.txt`
2. Run all cells in `02_api_service.ipynb` and leave it running.
3. Run `03_api_client.ipynb`.