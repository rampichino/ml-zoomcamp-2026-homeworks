# ml-zoomcamp-2026-homeworks

My homework solutions for the [Machine Learning Zoomcamp](https://github.com/DataTalksClub/machine-learning-zoomcamp) 2026 cohort by DataTalks.Club.

## Structure

Each module has its own folder with `notes/` (lecture notes as PDF) and `solutions/` (the homework: a notebook with its dataset, or for the deployment modules, the code and config files used). There is no module 07: that slot in the course is the midterm project.

| Module | Topic | Notes | Solution |
|--------|-------|-------|----------|
| 01 | Introduction to Machine Learning | [notes](01-intro/notes/ML_Zoomcamp_01_Intro_Notes.pdf) | [homework.ipynb](01-intro/solutions/homework.ipynb) |
| 02 | Machine Learning for Regression | [notes](02-regression/notes/ML_Zoomcamp_02_Regression_Notes.pdf) | [homework.ipynb](02-regression/solutions/homework.ipynb) |
| 03 | Machine Learning for Classification | [notes](03-classification/notes/ML_Zoomcamp_03_Classification_Notes.pdf) | [homework.ipynb](03-classification/solutions/homework.ipynb) |
| 04 | Evaluation Metrics for Classification | [notes](04-evaluation/notes/ML_Zoomcamp_04_Evaluation_Notes.pdf) | [homework.ipynb](04-evaluation/solutions/homework.ipynb) |
| 05 | Deploying Machine Learning Models | [notes](05-deployment/notes/ML_Zoomcamp_05_Deployment_Notes.pdf) | [homework.ipynb](05-deployment/solutions/homework.ipynb) |
| 06 | Decision Trees and Ensemble Learning | [notes](06-trees/notes/ML_Zoomcamp_06_Trees_Notes.pdf) | [homework.ipynb](06-trees/solutions/homework.ipynb) |
| 08 | Neural Networks and Deep Learning | [notes](08-deep-learning/notes/ML_Zoomcamp_08_Deep_Learning_Notes.pdf) | — |
| 09 | Serverless Deep Learning | [notes](09-serverless/notes/ML_Zoomcamp_09_Serverless_Notes.pdf) | — |
| 10 | Kubernetes | [notes](10-kubernetes/notes/ML_Zoomcamp_10_Kubernetes_Notes.pdf) | [homework.md](10-kubernetes/solutions/homework.md) |

## Running the notebooks

Dependencies are managed with [uv](https://docs.astral.sh/uv/) (Python 3.12, pinned in `.python-version`):

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh   # install uv, if needed
uv sync                                           # create .venv from uv.lock
uv run jupyter notebook
```

In VS Code, select `.venv/bin/python` as the notebook kernel.

## Running the Kubernetes homework (module 10)

Module 10 needs [Docker](https://docs.docker.com/get-docker/), [kind](https://kind.sigs.k8s.io/) and [kubectl](https://kubernetes.io/docs/tasks/tools/). The steps, commands and outputs are in [`10-kubernetes/solutions/homework.md`](10-kubernetes/solutions/homework.md). In short:

```bash
kind create cluster --name mlzoomcamp-2026
kind load docker-image zoomcamp-model:2026-hw10 --name mlzoomcamp-2026
kubectl apply -f 10-kubernetes/solutions/
kubectl port-forward service/subscription 9696:80
```

The image `zoomcamp-model:2026-hw10` is built from [`05-deployment/solutions/`](05-deployment/solutions/) with `docker build -t zoomcamp-model:2026-hw10 .`. The autoscaler (`hpa.yaml`) also needs metrics-server; see the homework notes. Delete the cluster with `kind delete cluster --name mlzoomcamp-2026`.
