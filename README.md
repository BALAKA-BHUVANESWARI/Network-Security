# 🔐 Network Security: Phishing Detection with an End-to-End ML Pipeline

A machine learning system that classifies network/URL data as **phishing or legitimate**. It covers the full lifecycle: ingesting data from MongoDB, validating it and checking for drift, training and selecting the best model, tracking experiments in MLflow, and serving predictions through a FastAPI app deployed on AWS with a CI/CD pipeline.

---

## ✨ Highlights

- **Modular training pipeline:** ingestion → validation → transformation → model training, each step producing its own artifact
- **Data validation:** schema check on column count and **data drift detection** with the Kolmogorov–Smirnov test, written to a drift report
- **Preprocessing:** missing values filled with a `KNNImputer` inside a scikit-learn `Pipeline`
- **Model selection:** trains and tunes Random Forest, Decision Tree, Gradient Boosting, Logistic Regression and AdaBoost, then keeps the best one
- **Experiment tracking:** F1, precision and recall logged to **MLflow** (hosted on DagsHub)
- **Serving:** FastAPI app with `/train` and `/predict` endpoints; upload a CSV and get the predictions back as a table
- **CI/CD:** GitHub Actions builds a Docker image, pushes it to **Amazon ECR** and runs it on an **EC2** self-hosted runner

---

## 🏗️ Architecture

```
MongoDB ─▶ Data Ingestion ─▶ Data Validation ─▶ Data Transformation ─▶ Model Trainer ─▶ final_model/
                               (schema + drift)      (KNNImputer)           (5 models + tuning)
                                                                                   │
                                                                                   ▼
                                                                           MLflow (DagsHub)

CSV upload ─▶ FastAPI /predict ─▶ preprocessor + model ─▶ predictions table

GitHub push ─▶ GitHub Actions ─▶ Docker image ─▶ Amazon ECR ─▶ EC2
```

---

## 🛠️ Tech Stack

| Area | Tools |
|---|---|
| Language | Python |
| ML | scikit-learn, pandas, NumPy, SciPy |
| Data store | MongoDB (pymongo) |
| Experiment tracking | MLflow, DagsHub |
| API | FastAPI, Uvicorn, Jinja2 |
| Deployment | Docker, GitHub Actions, Amazon ECR, Amazon EC2 |

---

## 📁 Project Structure

```
networksecurity/
├── components/      # data_ingestion, data_validation, data_transformation, model_trainer
├── pipeline/        # training_pipeline
├── entity/          # config and artifact classes
├── constant/        # pipeline constants
├── utils/           # helpers, metrics, NetworkModel estimator
├── exception/       # custom exception
└── logging/         # logger
data_schema/         # expected schema
final_model/         # saved preprocessor and model
templates/           # HTML table for predictions
app.py               # FastAPI app
main.py              # runs the training pipeline
push_data.py         # loads the dataset into MongoDB
```

---

## 🚀 Getting Started

**1. Clone and install**
```bash
git clone https://github.com/BALAKA-BHUVANESWARI/Network-Security.git
cd Network-Security
pip install -r requirements.txt
```

**2. Configure environment** — create a `.env` file:
```
MONGODB_URL_KEY=<your MongoDB connection string>
```

**3. Load the data and train**
```bash
python push_data.py   # push the dataset to MongoDB
python main.py        # run the full training pipeline
```

**4. Run the API**
```bash
python app.py
```
Open http://localhost:8000/docs, then:
- `GET /train` retrains the model
- `POST /predict` takes a CSV file and returns the predictions

---

## ☁️ Deployment

Every push to `main` runs the GitHub Actions workflow in `.github/workflows/main.yaml`:

1. **Continuous Integration:** checks out the code
2. **Continuous Delivery:** builds the Docker image and pushes it to Amazon ECR
3. **Continuous Deployment:** a self-hosted runner on EC2 pulls the image and runs it on port 8080

The workflow reads these GitHub secrets: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `ECR_REPOSITORY_NAME`.

---

## 👩‍💻 Author

**Balaka Bhuvaneswari**, AI Engineer  
[GitHub](https://github.com/BALAKA-BHUVANESWARI) • [LinkedIn](https://www.linkedin.com/in/balaka-bhuvaneswari/)
