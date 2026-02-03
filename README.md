# Placement Predictor

Simple Flask app to predict student placement from IQ and CGPA.

## Quick start

1. Create and activate the Python virtual environment (already provided in this repo):
   - `D:\placement_predictor\myenv1\Scripts\activate`

2. Install dependencies:
   - `D:\placement_predictor\myenv1\Scripts\python.exe -m pip install -r requirements.txt`

3. Run locally:
   - `D:\placement_predictor\myenv1\Scripts\python.exe app.py`
   - Open `http://127.0.0.1:5000/` and test the UI.

## API

POST /api/predict

Request JSON: `{ "iq": 110, "cgpa": 8.2 }`

Response JSON: `{ "prediction": "placement ho jayega", "confidence": 0.93 }`

## Tests

Run:

`D:\placement_predictor\myenv1\Scripts\python.exe -m pytest -q`

## Docker

Build & run:

```bash
docker build -t placement-predictor .
docker run -p 5000:5000 placement-predictor
```
# PlacePredict
