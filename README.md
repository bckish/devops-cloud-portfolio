# Kishore Billu — DevOps, Platform Engineering & MLOps Portfolio

Independent, reproducible engineering projects focused on Kubernetes, infrastructure as code, GitOps, observability, reliability and ML operations. Built to demonstrate implementation and operational judgment, including what was tested and what remains unverified.

[GitHub profile](https://github.com/bckish) · [Portfolio website](https://bckish.github.io/devops-cloud-portfolio/) · [LinkedIn](https://www.linkedin.com/in/kishorebillu/) · [Contact](mailto:bckishore21@gmail.com)

## FinTech capstone reconstruction

After completing the Wezva bootcamp, I rebuilt the checkout flow in the [FinTech capstone lab](https://github.com/bckish/fintech-capstone-lab). Five services passed a synthetic checkout test in GitHub Actions. Four environment plans passed with a mock AWS provider. [Explore all 14 areas](docs/capstones.md) · [Fraud model and tests](https://github.com/bckish/Fundamentals-of-MLOps/tree/main/labs/synthetic-fraud)

## Start here: six flagship projects

| Project | Engineering focus | Verified evidence |
| --- | --- | --- |
| [FinTech DevSecOps platform](https://github.com/bckish/devsecops-eks-jenkins-argocd) | Jenkins, Compose, Helm, Argo CD, Kafka, telemetry | Five-service checkout, durable payment/outbox overlay, local CI recovery, Prometheus/Grafana and Jaeger traces. |
| [Kubernetes progressive delivery](https://github.com/bckish/kubernetes-blue-green-delivery) | Argo CD, Flux, Argo Rollouts, registry, release gates | Twelve Applications reconciled; signed ordered promotions, rollback across Node/Go/Spring, registry authentication, drift repair and Litmus recovery. |
| [Terraform EKS platform](https://github.com/bckish/terraform-eks-platform) | Private infrastructure, environment isolation, scaling | Nine Terraform mock checks; actual Kind v1.34.3 → v1.35.0 state-transfer rehearsal; capacity forecast scaled five to six Ready pods. |
| [MLOps model lifecycle](https://github.com/bckish/Fundamentals-of-MLOps/tree/main/labs/synthetic-fraud) | DVC, MLflow, KServe, model GitOps, telemetry | Artifact lineage and registry gates, local inference promotion/rollback, three drift-monitoring windows and tracking continuity. |
| [AIOps Kubernetes triage](https://github.com/bckish/k8sgpt-ollama-cluster-triage) | Read-only diagnostics, K8sGPT, Ollama, evaluation | Actual local inference; labeled controls exposed model errors on synthetic cases, motivating required human review. |
| [Observability & defensive runtime monitoring](https://github.com/bckish/elk-log-aggregation-pipeline) | Alloy, Loki, Grafana, Fluentd, OpenSearch, Falco | Real log ingestion and queries, three-node OpenSearch recovery and a synthetic audit alert forwarded through Falcosidekick. |

## Additional projects by role

| Area | Projects |
| --- | --- |
| Cloud infrastructure | [AWS three-tier IaC](https://github.com/bckish/terraform-aws-three-tier), [Azure AKS GitOps](https://github.com/bckish/azure-aks-gitops-platform), [AWS EKS three-tier](https://github.com/bckish/aws-eks-three-tier-platform) |
| DevSecOps & governance | [Least-privilege Kubernetes](https://github.com/bckish/eks-rbac-least-privilege), [Terraform policy as code](https://github.com/bckish/terraform-policy-as-code), [Container security scanning](https://github.com/bckish/container-security-scanning-pipeline) |
| SRE & FinOps | [FinOps and Kubecost](https://github.com/bckish/aws-finops-automation), [Backup and disaster recovery](https://github.com/bckish/aws-disaster-recovery-backup-automation), [EKS GitOps Observability](https://github.com/bckish/eks-gitops-observability) |
| Data platforms | [Kafka KRaft and event continuity](https://github.com/bckish/kafka-cluster-infrastructure), [Database migrations and upgrades](https://github.com/bckish/database-migration-cicd) |
| Service delivery & automation | [Go + Helm](https://github.com/bckish/go-eks-github-actions-helm), [Java CI/CD](https://github.com/bckish/java-cicd-kubernetes), [Helm chart publishing](https://github.com/bckish/helm-chart-publishing), [Ansible](https://github.com/bckish/ansible-infrastructure-automation) |

## Bootcamp coverage and evidence

As of 1 December 2026, all **65 numbered exercises** have runnable local-equivalent implementations or explicitly mocked module validation across the bootcamp portfolio. The final five PRs merged, and the final exercise tests were rerun on main. The 19 bootcamp repository main branches matched GitHub at verification time.

- [Complete numbered evidence tracker](docs/bootcamp-coverage.md) — individual exercises, links and limitations: 65 Local, 0 Partial, 0 Open.
- [Implementation roadmap](docs/bootcamp-roadmap.md) — seven overlapping capstones, decisions and historical progress.

The projects distinguish real local Docker/Kubernetes/controller tests, offline tests and mock provider plans. Test results are not production SLAs, actual cloud billing savings, real customer-data outcomes or official course certification. No paid cloud deployment was performed for this portfolio work.

## Local preview

Open `index.html` directly or run `python3 -m http.server 8000 --bind 127.0.0.1` in this repository, then visit `http://127.0.0.1:8000`. The existing static site needs no dependencies or cloud resources.
