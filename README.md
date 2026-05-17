# Sentiment Analysis API

FastAPI-based Sentiment Analysis API using Hugging Face Transformers for emotion prediction and text analysis.

## Features

* Emotion and sentiment prediction
* REST API endpoints using FastAPI
* Hugging Face Transformers integration
* JSON response output
* Easy deployment on Render

## Tech Stack

* Python
* FastAPI
* Hugging Face Transformers
* Uvicorn
* Render

## Installation

```bash
git clone https://github.com/rihan-rtx/Sentiment-Analysis-API.git
cd Sentiment-Analysis-API
pip install -r requirements.txt
```

## Run Locally

```bash
uvicorn app:app --reload
```

## Example Request

```json
{
  "text": "I am very excited about this project!"
}
```

## Example Response

```json
{
  "emotion": "joy",
  "confidence": 0.98
}
```

## Future Improvements

* Multi-language sentiment analysis
* Authentication and rate limiting
* Docker support
* Frontend dashboard

## Author

Rihan Baig
