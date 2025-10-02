# Iris Flower Classification API

A machine learning API for classifying iris flower species based on their measurements, built with FastAPI and scikit-learn.

## 📋 Project Overview

This project provides a RESTful API that predicts iris flower species (Setosa, Versicolor, Virginica) using a trained Logistic Regression model. The API accepts flower measurements as input and returns the predicted species along with confidence scores.

## 🚀 Features

- **Single Prediction**: Classify individual iris flowers
- **Batch Prediction**: Process multiple predictions in one request
- **Model Information**: Get details about the trained model and dataset
- **Data Validation**: Input validation with meaningful error messages
- **Health Checks**: API status monitoring
- **Interactive Documentation**: Auto-generated API docs with Swagger UI

## 🛠️ Installation & Setup

### Prerequisites

- Python 3.8+
- pip (Python package manager)

### 1. Clone or Download the Project

```bash
# If using git
git clone <repository-url>
cd iris-classification-api
```

### 2. Install Dependencies

```bash
pip install fastapi uvicorn scikit-learn pandas numpy joblib pydantic
```

### 3. Prepare the Dataset

Ensure you have the `Iris.csv` file in your project directory. The dataset should contain the following columns:
- `SepalLengthCm`
- `SepalWidthCm` 
- `PetalLengthCm`
- `PetalWidthCm`
- `Species`

### 4. Train the Model

Run the Jupyter notebook to train and save the model:

```bash
jupyter notebook iris_flower.ipynb
```

Or execute the training script if available. This will generate:
- `iris_model.pkl` (trained model)
- `label_encoder.pkl` (label encoder for species names)

### 5. Start the API Server

```bash
python main.py
```

The API will be available at: `http://localhost:8000`

## 📊 API Endpoints

### 🔍 Health Check
- **GET** `/`
- Returns API status and model loading information

### 🔮 Single Prediction
- **POST** `/predict`
- Predict species for a single iris flower
- **Request Body**:
```json
{
  "sepal_length": 5.1,
  "sepal_width": 3.5,
  "petal_length": 1.4,
  "petal_width": 0.2
}
```

### 📦 Batch Prediction
- **POST** `/predict-batch`
- Predict species for multiple iris flowers
- **Request Body**:
```json
{
  "samples": [
    {
      "sepal_length": 5.1,
      "sepal_width": 3.5,
      "petal_length": 1.4,
      "petal_width": 0.2
    },
    {
      "sepal_length": 6.0,
      "sepal_width": 2.7,
      "petal_length": 5.1,
      "petal_width": 1.6
    }
  ]
}
```

### ℹ️ Model Information
- **GET** `/model-info`
- Returns model details, features, and class mappings

### 📈 Dataset Information
- **GET** `/dataset-info`
- Returns dataset statistics and feature distributions

### 💡 Examples
- **GET** `/examples`
- Provides example measurements for testing

## 🎯 Usage Examples

### Using curl for Single Prediction

```bash
curl -X POST "http://localhost:8000/predict" \
     -H "Content-Type: application/json" \
     -d '{
       "sepal_length": 5.1,
       "sepal_width": 3.5,
       "petal_length": 1.4,
       "petal_width": 0.2
     }'
```

### Using Python Requests

```python
import requests

# Single prediction
data = {
    "sepal_length": 5.1,
    "sepal_width": 3.5,
    "petal_length": 1.4,
    "petal_width": 0.2
}

response = requests.post("http://localhost:8000/predict", json=data)
print(response.json())
```

### Expected Response

```json
{
  "predicted_species": "Iris-setosa",
  "confidence": 0.98,
  "species_code": 0
}
```

## 📁 Project Structure

```
iris-classification-api/
│
├── main.py                 # FastAPI application
├── iris_flower.ipynb       # Jupyter notebook for model training
├── iris_model.pkl          # Trained model (generated)
├── label_encoder.pkl       # Label encoder (generated)
├── Iris.csv               # Dataset file
└── README.md              # This file
```

## 🔧 Model Details

- **Algorithm**: Logistic Regression
- **Features**: Sepal length, Sepal width, Petal length, Petal width
- **Classes**: 
  - 0: Iris-setosa
  - 1: Iris-versicolor
  - 2: Iris-virginica
- **Accuracy**: 100% (on test split)

## 📏 Input Validation

The API validates input ranges based on the Iris dataset:
- **Sepal Length**: 4.0 - 8.0 cm
- **Sepal Width**: 2.0 - 4.5 cm  
- **Petal Length**: 1.0 - 7.0 cm
- **Petal Width**: 0.1 - 2.5 cm

## 🌐 API Documentation

Once the server is running, access the interactive documentation:
- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`

## 🚨 Error Handling

The API provides meaningful error messages for:
- Invalid input ranges
- Missing required fields
- Model loading failures
- Internal server errors

## 🔄 Retraining the Model

To retrain the model with new data:
1. Update the `Iris.csv` file
2. Run the training notebook: `iris_flower.ipynb`
3. Restart the API server

## 📝 License

This project is for educational purposes. The Iris dataset is publicly available and commonly used for machine learning demonstrations.



## 📞 Support

For issues or questions, please check the API documentation or review the model training notebook for technical details.
