# From checkout to incident review

I completed the Wezva bootcamp projects and later reconstructed these examples independently. The public repositories below provide related code and earlier experiments. The [FinTech capstone lab](https://github.com/bckish/fintech-capstone-lab) brings these exercises together. Its results describe synthetic workloads and mock plans.

A checkout request crosses five services. The same fraud model also runs on its own, so the inference tests can distinguish model errors from checkout failures.

```mermaid
flowchart LR
  Client --> Checkout
  Checkout --> Payment
  Checkout --> Ledger
  Checkout --> Fraud
  Checkout --> Notification
  Payment -. optional outbox .-> Kafka
```

## Fourteen areas across modules 1–10

| Module | Area | Reconstruction status | Related public work |
|---|---|---|---|
| 3 | Multi-environment Terraform | Four fictional subnet pairs for dev, QA, UAT and production passed AWS mock plans. | [terraform-eks-platform](https://github.com/bckish/terraform-eks-platform) |
| 2, 6 | FinTech microservices | A local checkout calls payment, ledger, fraud and notification services. The five-service smoke test passed. Duplicate Kafka delivery produced one ledger entry after recovery. | [devsecops-eks-jenkins-argocd](https://github.com/bckish/devsecops-eks-jenkins-argocd) |
| 4 | EKS lifecycle | Private endpoint and worker-pool settings passed provider tests. No live EKS cluster. | [terraform-eks-platform](https://github.com/bckish/terraform-eks-platform) |
| 1, 5 | GitHub Actions and DevSecOps | CI builds containers and runs tests. The new Python review gate flags selected unsafe calls and literal credentials. | [container-security-scanning-pipeline](https://github.com/bckish/container-security-scanning-pipeline) |
| 5, 6 | Argo CD and Rollouts | The reconstruction includes a Helm source and a separate blue/green example. Controller reconciliation requires a cluster. | [kubernetes-blue-green-delivery](https://github.com/bckish/kubernetes-blue-green-delivery) |
| 4, 6 | Vault, Calico and Falco | Falco forwarded a synthetic audit alert through Sidekick. Vault and Calico remain configuration examples in this lab. No production secrets or kernel monitoring. | [eks-rbac-least-privilege](https://github.com/bckish/eks-rbac-least-privilege) |
| 4 | Prometheus, Grafana, Loki and OpenSearch | Grafana verified checkout counters, Loki returned one matching error, and OpenSearch collapsed a duplicate event. | [elk-log-aggregation-pipeline](https://github.com/bckish/elk-log-aggregation-pipeline) |
| 4, 6 | Karpenter, KEDA and Kubecost | Offline tests cover capacity and queue limits. The controller examples need metrics and a cluster. | [aws-finops-automation](https://github.com/bckish/aws-finops-automation) |
| 8 | Kubernetes incident response | A local detector checks error and latency windows and proposes a rollback for a matching payment crash. No automatic changes. | [k8sgpt-ollama-cluster-triage](https://github.com/bckish/k8sgpt-ollama-cluster-triage) |
| 7 | Airflow, DVC and Feast | DVC reproduced a snapshot of 800 synthetic events. Airflow verified the row count and Feast returned a stored feature in separate runs. | [Fundamentals-of-MLOps](https://github.com/bckish/Fundamentals-of-MLOps/tree/main/labs/synthetic-fraud) |
| 7 | MLflow and Kubeflow Pipelines | MLflow retrieved a byte-identical model. Kubeflow compiled the training and recall gate. No hosted pipeline run. | [Fundamentals-of-MLOps](https://github.com/bckish/Fundamentals-of-MLOps/tree/main/labs/synthetic-fraud) |
| 7 | KServe and Istio | Inference API tests passed locally. Mesh authentication and authorization need in-cluster checks. | [Fundamentals-of-MLOps](https://github.com/bckish/Fundamentals-of-MLOps/tree/main/labs/synthetic-fraud) |
| 7 | OpenTelemetry and whylogs | CI generated a whylogs profile and exported a local OpenTelemetry span. Drift tests used synthetic data. No production telemetry. | [Fundamentals-of-MLOps](https://github.com/bckish/Fundamentals-of-MLOps/tree/main/labs/synthetic-fraud) |
| 9, 10 | AI code review and AWS data governance | A small classifier suggests review. An in-memory quarantine test isolated one object version and ignored duplicate events. No AWS changes. | [Review and governance tests](https://github.com/bckish/fintech-capstone-lab/blob/main/test_controls.py) |

## How to read the evidence

The first CI run exercised checkout with local containers. Ten Terraform checks used a mock AWS provider. These checks say nothing about live availability, cost savings or customer outcomes. The code review and privacy exercises use small local examples.
