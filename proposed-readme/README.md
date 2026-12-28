# HolmesGPT Incident Response

A Kubernetes incident investigation setup that routes Prometheus alerts through HolmesGPT and delivers analysis to Slack.

## Overview

Terraform defines Google Kubernetes Engine infrastructure and deploys monitoring and investigation components. A Flask adapter receives Alertmanager webhooks, requests analysis from HolmesGPT and forwards results to Slack.

## Technology stack

- Terraform and Google Cloud GKE
- Kubernetes and Helm
- Prometheus, Alertmanager and Grafana
- HolmesGPT
- Python, Flask and Requests

## How it works

1. Prometheus evaluates monitoring rules.
2. Alertmanager sends alerts to the adapter.
3. The adapter submits investigation requests to HolmesGPT.
4. The adapter sends the resulting analysis to Slack.

The repository includes test workloads for several failure scenarios.

## Project structure

```text
terraform/                 Cloud and Kubernetes provisioning
kubernetes/namespaces/     Monitoring, HolmesGPT and test workload manifests
scripts/adapter.py         Flask webhook adapter
scripts/Dockerfile         Adapter container build
scripts/requirements.txt   Python dependencies
```

## Setup

### Prerequisites

- A Google Cloud project with billing and the permissions required to provision GKE and networking
- Terraform and Google Cloud authentication
- Access to the model provider used by HolmesGPT and a Slack webhook for notifications

### Review infrastructure

Review the variables in `terraform/variables.tf` and provider configuration in `terraform/providers.tf`. Supply project, region and authentication settings for your environment. Keep secrets outside version control.

From the Terraform directory, initialize providers and review the plan before applying:

```bash
cd terraform
terraform init
terraform validate
terraform plan
```

Applying the plan creates cloud resources that can incur charges. Review the plan and configure the required credentials before running `terraform apply`.

### Adapter development

From the repository root, install the adapter dependencies in a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r scripts/requirements.txt
```

The adapter listens on port 8080 when run directly with `python scripts/adapter.py`. Its configuration includes the HolmesGPT URL and Slack webhook. Review the adapter configuration before running it.

## Validation

- `GET /health` returns the adapter health status and cache size.
- `POST /alert` accepts an Alertmanager webhook payload and triggers investigation.

Check the deployed services and adapter logs in Kubernetes when validating the alert flow. The manifests include test workloads under `kubernetes/namespaces/test-apps/`.

## Resource cleanup

If you provision the infrastructure, review the Terraform state and a destruction plan before using `terraform destroy`. Confirm that the resources belong to this deployment and check your cloud account for remaining resources.
