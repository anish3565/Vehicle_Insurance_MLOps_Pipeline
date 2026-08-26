# Vehicle Insurance Customer Response Prediction — Production MLOps System

> An end-to-end, production-grade Machine Learning Engineering system that predicts whether past vehicle insurance customers are likely to respond to a new automobile policy offer. Built with modular code architecture, automated validation, continuous integration/continuous deployment (CI/CD) pipelines, cloud storage registries, and containerized deployment on AWS.

---

## 📌 Problem Statement & Business Impact

Vehicle insurance providers face significant operational overhead and low conversion rates when marketing new policies across broad customer bases without predictive segmentation.

* **Objective:** Predict prospective policy adoption (`Response: 0 or 1`) using demographic attributes, vehicle characteristics, and prior policy histories.
* **Impact:** Maximizes marketing outreach ROI by targeting high-propensity leads while streamlining training and deployment workflows.

---

## 🏗️ Architecture & Pipeline Flow

The system decouples data ingestion, preprocessing, validation, model training, evaluation, registry tracking, and containerized inference into independent components:

```text
[ MongoDB Atlas ] ──> Data Ingestion ──> Data Validation (Schema/Drift Check)
                                                │
                                                ▼
[ AWS S3 Registry ] <── Model Evaluation <── Model Trainer <── Data Transformation
       │                       │
       ▼ (Passes Threshold)    ▼
  Model Pusher ────────> [ Production S3 Bucket ]
                               │
                               ▼
  [ FastAPI App on AWS EC2 ] <── Docker Image (Pulled from AWS ECR via GitHub Actions CI/CD)

```

---

## 🚀 Key Engineering Highlights

* **Modular Package Architecture:** Production-ready Python packaging configured via `setup.py` and `pyproject.toml`.
* **Centralized MongoDB Ingestion:** Automated NoSQL schema extraction transforming key-value documents into analytical DataFrames.
* **Schema Validation & Drift Prevention:** Automated data type, missing value, and column structure assertions via strict YAML definitions (`config/schema.yaml`).
* **Artifact Versioning & Evaluation Gate:** Automated model evaluation comparing newly trained models against the active S3 production model (`MODEL_EVALUATION_CHANGED_THRESHOLD_SCORE = 0.02`).
* **Immutable S3 Model Registry:** Dual-direction AWS S3 integration utilizing `boto3` wrappers for seamless artifact pull/push workflows.
* **Automated CI/CD Workflow:** Multi-stage GitHub Actions runner configuring Docker builds, ECR container tagging, and continuous deployment to a self-hosted AWS EC2 instance.

---

## 📂 Project Directory Structure

```text
Project_MLOps/
├── .github/workflows/
│   └── aws.yaml                     # Automated CI/CD deployment workflow
├── assets/                          # Architecture diagrams and UI screenshots
├── config/
│   └── schema.yaml                  # Input data validation schema
├── notebook/
│   ├── mongoDB_demo.ipynb           # DB push and exploration notebook
│   └── EDA_and_Feature_Engg.ipynb   # Data analysis and experimentation
├── src/
│   ├── aws_storage/                 # S3 bucket read/write utilities
│   ├── components/
│   │   ├── data_ingestion.py        # MongoDB extraction & artifact generation
│   │   ├── data_validation.py       # Data integrity & schema checks
│   │   ├── data_transformation.py   # Encoding, scaling & preprocessor pipelines
│   │   ├── model_trainer.py         # Estimator fit & artifact serialization
│   │   ├── model_evaluation.py      # Production vs. candidate performance check
│   │   └── model_pusher.py          # S3 production registry upload
│   ├── configuration/
│   │   ├── aws_connection.py        # Boto3 S3 client session manager
│   │   └── mongo_db_connections.py  # PyMongo client session manager
│   ├── constants/                   # Static application, DB, and AWS constants
│   ├── data_access/                 # DB retrieval & DataFrame transformation
│   ├── entity/                      # Config & Artifact dataclass definitions
│   ├── exception/                   # Custom exception handling & stack traces
│   ├── logger/                      # Timestamped rotating log management
│   ├── pipline/
│   │   ├── training_pipeline.py     # End-to-end training orchestrator
│   │   └── prediction_pipeline.py   # Real-time single record inference engine
│   └── utils/                       # Common file I/O & YAML helpers
├── static/css/                      # Stylesheets for FastAPI UI
├── templates/
│   └── vehicledata.html             # Main prediction dashboard UI
├── app.py                           # FastAPI application entry point
├── Dockerfile                       # Container definition file
├── .dockerignore                    # Build optimization ignore rules
├── requirements.txt                 # Project dependencies
├── setup.py                         # Package build script
└── pyproject.toml                   # Build system metadata

```

---

## ⚙️ Tech Stack & Tooling

| Domain | Technology |
| --- | --- |
| **Language & Environment** | Python 3.10, Conda, Virtualenv |
| **Data & Storage** | MongoDB Atlas, AWS S3, Pandas, NumPy |
| **Modeling & Pipeline** | Scikit-Learn, XGBoost, Joblib |
| **API & Web Interface** | FastAPI, Uvicorn, Jinja2, HTML5/CSS3 |
| **Containerization** | Docker |
| **Cloud Infrastructure** | AWS EC2 (Ubuntu 24.04), AWS ECR, AWS IAM |
| **DevOps & Automation** | GitHub Actions (Self-Hosted Runner, CI/CD) |

---

## 🛠️ Local Installation & Development

### 1. Clone Repository & Setup Environment

```bash
git clone https://github.com/anish3565/Project_MLOps.git
cd Project_MLOps

conda create -n vehicle python=3.10 -y
conda activate vehicle

pip install -r requirements.txt
pip list

```

### 2. Configure Environment Variables

**macOS / Linux (Bash):**

```bash
export MONGODB_URL="mongodb+srv://<username>:<password>@cluster0.mongodb.net/?retryWrites=true&w=majority"
export AWS_ACCESS_KEY_ID="YOUR_AWS_ACCESS_KEY"
export AWS_SECRET_ACCESS_KEY="YOUR_AWS_SECRET_KEY"
export AWS_DEFAULT_REGION="us-east-1"

```

**Windows (PowerShell):**

```powershell
$env:MONGODB_URL="mongodb+srv://<username>:<password>@cluster0.mongodb.net/?retryWrites=true&w=majority"
$env:AWS_ACCESS_KEY_ID="YOUR_AWS_ACCESS_KEY"
$env:AWS_SECRET_ACCESS_KEY="YOUR_AWS_SECRET_KEY"
$env:AWS_DEFAULT_REGION="us-east-1"

```

### 3. Run FastAPI Application Locally

```bash
python app.py

```

Access the application locally at `[http://127.0.0.1:5000](http://127.0.0.1:5000)` or `http://localhost:5000`.

---

## 🔄 CI/CD & Deployment Architecture

```text
git push origin main
       │
       ▼
[ GitHub Actions Runner (ubuntu-latest) ]
       │ ──> Checkout Code
       │ ──> Authenticate with AWS ECR
       │ ──> Build Docker Image
       │ ──> Push Image: <ECR_REGISTRY>/vehicleproj:latest
       │
       ▼
[ Self-Hosted Runner on AWS EC2 (Ubuntu 24.04) ]
       │ ──> Authenticate with AWS ECR
       │ ──> Pull Latest Docker Image
       │ ──> Run Container: docker run -d -p 5000:5000 <IMAGE_URI>
       │
       ▼
[ Live Application at http://<EC2_PUBLIC_IP>:5000 ]

```

### Required GitHub Repository Secrets

Configure the following secrets in **Settings $\rightarrow$ Secrets and variables $\rightarrow$ Actions**:

* `AWS_ACCESS_KEY_ID`: IAM user access key for AWS CLI authentication.
* `AWS_SECRET_ACCESS_KEY`: IAM user secret access key.
* `AWS_DEFAULT_REGION`: `us-east-1`
* `ECR_REPO`: Name of the Amazon Elastic Container Registry (e.g., `vehicleproj`).
* `MONGODB_URL`: Full connection string for MongoDB Atlas.

---

## 📊 Endpoints & API Reference

* `GET /` — Serves the interactive HTML prediction interface.
* `POST /` — Accepts input form parameters, evaluates features through `prediction_pipeline.py`, and returns `Response-Yes` or `Response-No`.
* `GET /train` — Triggers the end-to-end `TrainPipeline()` from data ingestion to S3 model pushing.

---

## 👤 Author & Contributions

**Anish Tripathi**

* **GitHub:** [@anish3565](https://www.google.com/search?q=https://github.com/anish3565)
* **Project Repository:** [Project_MLOps](https://github.com/anish3565/Project_MLOps)