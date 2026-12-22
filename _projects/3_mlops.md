---
layout: page
title: End-to-End MLOps Pipeline
description: From data to a live model on AWS EC2
importance: 3
category: machine-learning
github: https://github.com/AREEB-08/3-ml-ops-mini-project
---

**2026** · Python, DVC, MLflow, DagsHub, GitHub Actions, Docker, AWS EC2 · [GitHub](https://github.com/AREEB-08/3-ml-ops-mini-project) · [DagsHub](https://dagshub.com/AREEB-08/3-ml-ops-mini-project) · [Docker Hub](https://hub.docker.com/repository/docker/areeb08/basic_ed/general)

Built to learn how a model really reaches production, so I kept the data small and focused on the workflow, not accuracy.

- A **DVC** pipeline runs ingestion, preprocessing, feature engineering, training, evaluation and model registration.
- **MLflow** logs every run, and **DagsHub** versions the data and models.
- **GitHub Actions** runs the pipeline on every change, packs the app into a Docker image and deploys it on **AWS EC2**.
