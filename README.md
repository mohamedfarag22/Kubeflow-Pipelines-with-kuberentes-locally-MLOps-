# Kubeflow Pipelines with Kubernetes (Local MLOps)

End-to-end Machine Learning pipeline orchestration built with **Kubeflow Pipelines (KFP)** running locally on **Kubernetes**. The pipeline automates data ingestion, train/test splitting, preprocessing, multi-output model training, and evaluation on the [UCI Energy Efficiency dataset](https://archive.ics.uci.edu/ml/datasets/Energy+efficiency) (predicting building **Heating Load** and **Cooling Load**).

---

## Architecture & Pipeline Flow

```mermaid
flowchart LR
    A[download_data] --> B[split_data]
    B --> C[preprocess_data]
    C --> D[train_model]
    D --> E[eval_model]
```

| Component | File | Responsibility |
| :--- | :--- | :--- |
| **Download Data** | [`pipelines/components/download_data_component.yaml`](pipelines/components/download_data_component.yaml) | Downloads and shuffles the UCI Energy Efficiency Excel dataset (`ENB2012_data.xlsx`) and exports it as a CSV artifact. |
| **Split Data** | [`pipelines/components/split_data_component.yaml`](pipelines/components/split_data_component.yaml) | Splits the dataset into 80% training and 20% testing datasets using `scikit-learn`. |
| **Preprocess Data** | Defined in [`notebooks/kubeflow_pipelines_local.ipynb`](notebooks/kubeflow_pipelines_local.ipynb) | Extracts feature matrices and separates the two target variables (Heating & Cooling Load). |
| **Train Model** | [`pipelines/components/train_model_component.yaml`](pipelines/components/train_model_component.yaml) | Trains the multi-output regression model and outputs the serialized model artifact. |
| **Evaluate Model** | [`pipelines/components/eval_model_component.yaml`](pipelines/components/eval_model_component.yaml) | Evaluates the trained model on the test set and logs metrics and visualizations to Kubeflow. |

---

## Project Structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── assets/
│   ├── artifacts.png
│   ├── complete_pipeline.png
│   ├── docker_image.png
│   └── execution.png
├── notebooks/
│   └── kubeflow_pipelines_local.ipynb
└── pipelines/
    ├── pipeline.yaml
    └── components/
        ├── download_data_component.yaml
        ├── split_data_component.yaml
        ├── train_model_component.yaml
        └── eval_model_component.yaml
```

---

## Prerequisites

- **Docker** (recommended allocation: at least 4 CPU cores, 8+ GB RAM, 50 GB storage)
- **Kubernetes** (local cluster via Docker Desktop, Minikube, or Kind)
- **kubectl** CLI
- **Python 3.8+**

---

## Quick Start

### 1. Install Python Dependencies

```bash
pip install -r requirements.txt
```

### 2. Deploy Kubeflow Pipelines Locally

```bash
export PIPELINE_VERSION=1.8.5
kubectl apply -k "github.com/kubeflow/pipelines/manifests/kustomize/cluster-scoped-resources?ref=$PIPELINE_VERSION"
kubectl wait --for condition=established --timeout=60s crd/applications.app.k8s.io
kubectl apply -k "github.com/kubeflow/pipelines/manifests/kustomize/env/platform-agnostic-pns?ref=$PIPELINE_VERSION"
```

Forward the Kubeflow UI port locally:

```bash
kubectl port-forward -n kubeflow svc/ml-pipeline-ui 8080:80
```

Open `http://localhost:8080` in your browser.

### 3. Compile & Run the Pipeline

- Open [`notebooks/kubeflow_pipelines_local.ipynb`](notebooks/kubeflow_pipelines_local.ipynb) to inspect or recompile the component definitions and [`pipelines/pipeline.yaml`](pipelines/pipeline.yaml).
- In the Kubeflow Pipelines UI, click **Upload Pipeline**, select `pipelines/pipeline.yaml`, and start a run with the dataset URL:
  `https://archive.ics.uci.edu/ml/machine-learning-databases/00242/ENB2012_data.xlsx`

---

## Pipeline Screenshots

### Complete Pipeline Graph
![Complete Pipeline](assets/complete_pipeline.png)

### Execution & Artifacts
| Pipeline Execution | Generated Artifacts |
| :---: | :---: |
| ![Pipeline Execution](assets/execution.png) | ![Artifacts](assets/artifacts.png) |

---

## Tear Down

To remove Kubeflow Pipelines and free local cluster resources:

```bash
export PIPELINE_VERSION=1.8.5
kubectl delete -k "github.com/kubeflow/pipelines/manifests/kustomize/env/platform-agnostic-pns?ref=$PIPELINE_VERSION"
kubectl delete -k "github.com/kubeflow/pipelines/manifests/kustomize/cluster-scoped-resources?ref=$PIPELINE_VERSION"
```
