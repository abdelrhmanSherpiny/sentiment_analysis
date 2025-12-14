# Sentiment Analysis API

A robust Sentiment Analysis Service built with **FastAPI** and **Scikit-Learn**. This application provides a RESTful API to train custom sentiment analysis models using Logistic Regression and TF-IDF vectorization, and to serve real-time predictions.

## 🚀 Features

- **Custom Model Training**: Train a new model with your own dataset via API.
- **Real-time Predictions**: Get sentiment predictions for single or batch texts.
- **Asynchronous Training**: Training runs in the background to prevent blocking the API.
- **Model Persistence**: Automatically saves trained models and evaluation metrics.
- **Authentication**: Secure endpoints with API Key authentication.
- **Health & Status Monitoring**: Check system health and current model performance metrics.

## 🛠️ Tech Stack

- **Framework**: [FastAPI](https://fastapi.tiangolo.com/)
- **Machine Learning**: [Scikit-Learn](https://scikit-learn.org/) (Logistic Regression + TF-IDF)
- **Server**: [Uvicorn](https://www.uvicorn.org/)

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd sentiment_analysis
   ```

2. **Install Dependencies**
   It is recommended to use a virtual environment.
   ```bash
   pip install -r requirements.txt
   ```

3. **Configuration**
   Create a `.env` file in the root directory. You can use `.env.exmaple` as a template.
   ```bash
   cp .env.exmaple .env
   ```
   Open `.env` and set your configuration (including `SECRET_KEY_TOKEN`).

## 🏃 Usage

### Running the Server
Start the development server using Uvicorn:
```bash
uvicorn main:app --reload
```
The API will be available at `http://127.0.0.1:8000`.

### API Documentation
Interactive API documentation (Swagger UI) is automatically generated and available at:
`http://127.0.0.1:8000/docs`

## 🔑 Authentication
All endpoints (except health check) require an API Key.
Pass the key in the header:
`X-API-Key: YOUR_SECRET_KEY`

## 📡 Endpoints

### System
- `GET /`: Health check. Returns app name and version.
- `GET /status`: Get the status of the current model, including evaluation metrics (Precision, Recall, F1-Score).

### Training
- `POST /train`: Submit a dataset to train a new model.
  - Body: JSON object with `texts` (list of strings) and `labels` (list of labels).

### Prediction
- `POST /predict`: Predict sentiment for a single text.
- `POST /predict-batch`: Predict sentiment for a batch of texts.

## 🐳 Docker Support
A `Dockerfile` is included for containerization.
```bash
docker build -t sentiment-analysis .
docker run -p 8000:8000 sentiment-analysis
```
