# Bootcamp exercise coverage — 30 November 2026

This is a conservative numbered portfolio tracker for the 65 exercises in the training brief, not an enrollment/certification or production deployment claim. The source brief also advertises seven capstones; these overlap the numbered exercises and are not counted as seven additional completed tasks.

**Status convention:** `Local` means a runnable, tested local equivalent or mock-validated module for an explicitly module-development exercise. `Partial` means relevant evidence exists but a material requested integration or deployment step is absent. `Open` means no exercise-specific validated implementation has been recorded. Local equivalence does not substitute for actual managed-cloud service validation. All paid deployments remain out of scope.

Baseline after phase sixteen: 58 Local, 6 Partial, 1 Open. Phase seventeen closes the final seven local-equivalent exercises (15, 46, 48–52), leaving **65 Local, 0 Partial, 0 Open; all 65 numbered exercises have local-equivalent portfolio coverage**. Cloud-specific production procedures, controller behavior not exercised locally, and certification still require separate evidence and approval.

| ID | Exercise | Status | Evidence or remaining gap |
| --- | --- | --- | --- |
| 1 | FinTech architecture | Local | [Independent integrated checkout](https://github.com/bckish/devsecops-eks-jenkins-argocd) and architecture roadmap. |
| 2 | AWS network topology | Local | [Private three-tier design](https://github.com/bckish/terraform-aws-three-tier), mocked subnet validation. |
| 3 | QA/prod servers | Local | Private EC2 capacity fixtures in three-tier module. |
| 4 | AWS storage | Local | Encrypted/versioned private S3 plan. |
| 5 | AWS CDN Terraform | Local | Private CloudFront origin and cache plan. |
| 6 | HA compute module | Local | Multi-zone bounded ASG mocked plan, not live HA. |
| 7 | AWS load balancing | Local | Internal HTTPS ALB and targets mocked. |
| 8 | QA/prod networking | Local | Private subnet/route and environment input checks. |
| 9 | QA/prod EKS | Local | [Private control plane and optional managed nodes](https://github.com/bckish/terraform-eks-platform); separate QA/prod capacity, encrypted root, identity and IMDSv2 mocked (phase 15). Real node registration unverified. |
| 10 | QA/prod AWS user accounts | Local | Mocked Identity Center directory users, group/account isolation and bounded sessions (phase 13). |
| 11 | AWS filesystem | Local | EFS module mock plus local POSIX permissions. |
| 12 | MongoDB Atlas Terraform | Local | [Atlas and AWS PrivateLink modules](https://github.com/bckish/database-migration-cicd); mocked interface endpoint association, private inputs, scoped ingress and IAM database user (phase 15). Live connectivity unverified. |
| 13 | Valkey Terraform | Local | Private encrypted IAM-authenticated replication-group mock. |
| 14 | RDS MySQL Terraform | Local | Private encrypted multi-AZ RDS mock. |
| 15 | Registry integrated with K8s | Local | [Actual TLS/authenticated local registry with Kubernetes](https://github.com/bckish/kubernetes-blue-green-delivery); no-secret pull denied, imagePullSecret and digest-pinned images served (phase 17); ECR unverified. |
| 16 | MSK Terraform | Local | Private TLS/IAM two-broker module mock. |
| 17 | Node.js Docker | Local | Containerized notification microservice and checkout smoke. |
| 18 | Spring Boot Docker | Local | [Java ledger](https://github.com/bckish/java-cicd-kubernetes) image and HTTP checks. |
| 19 | Go Docker | Local | [Go API](https://github.com/bckish/go-eks-github-actions-helm) image and tests. |
| 20 | Node GitHub Actions | Local | FinTech notification tests/build in CI. |
| 21 | Spring GitHub Actions | Local | Java Maven/build verification workflow. |
| 22 | Go GitHub Actions | Local | Go tests/build workflow. |
| 23 | QA/stage/prod CD | Local | [Actual Argo CD](https://github.com/bckish/kubernetes-blue-green-delivery): ordered signed promotion of 12 applications, exact SHA, later environments held (phase 14). |
| 24 | Node DevSecOps Argo CD | Local | Independent Node release images, CI, Restricted admission and actual signed local GitOps promotion (phase 14). |
| 25 | Spring DevSecOps Argo CD | Local | Independent Spring Boot release images, CI, Restricted admission and actual signed local GitOps promotion (phase 14). |
| 26 | Go DevSecOps Argo CD | Local | Independent Go release images, CI, Restricted admission and actual signed local GitOps promotion (phase 14). |
| 27 | IaC DevSecOps CI | Local | [OPA plan policy](https://github.com/bckish/terraform-policy-as-code) and mocked validation. |
| 28 | Jenkins backups | Local | Cold backup/restore lab with archived artifact identity. |
| 29 | Docker housekeeping | Local | [Scoped dry-run and apply](https://github.com/bckish/ansible-infrastructure-automation), fixture-only. |
| 30 | Golden image | Local | Packer Docker image and idempotent Ansible. |
| 31 | Node on Kubernetes | Local | Actual notification Deployment in Kind. |
| 32 | Spring on Kubernetes | Local | Actual ledger Deployment in Kind. |
| 33 | Go on Kubernetes | Local | Actual Go service Helm/Kind deployment. |
| 34 | React/TypeScript CDN | Local | [Two actual local edge caches](https://github.com/bckish/devsecops-eks-jenkins-argocd); hashed assets MISS/HIT, bypass and origin-stop continuity (phase 16); CloudFront unverified. |
| 35 | Node Argo Rollouts | Local | Two real Node release images, active/preview promotion and rollback (phase 13). |
| 36 | Spring Argo Rollouts | Local | Two real Spring Boot release images, active/preview promotion and rollback (phase 13). |
| 37 | Go Argo Rollouts | Local | Two real Go release images, active/preview promotion and rollback (phase 13). |
| 38 | Vault secrets management | Local | [Actual local Vault Kubernetes authentication](https://github.com/bckish/eks-rbac-least-privilege), denied identities. |
| 39 | Prometheus/Grafana | Local | [Actual three-target monitoring](https://github.com/bckish/go-eks-github-actions-helm), Linux fixture, PostgreSQL exporter and Go counters via Grafana proxy (phase 14). |
| 40 | Fluentd/OpenSearch logging | Local | [Actual Fluentd input/output](https://github.com/bckish/elk-log-aggregation-pipeline), four deliveries produce three unique documents (phase 14). |
| 41 | Calico and network policy | Local | Actual allowed/denied local traffic. |
| 42 | K8sGPT AIOps | Local | [Actual read-only local K8sGPT/Ollama](https://github.com/bckish/k8sgpt-ollama-cluster-triage) synthetic diagnosis; not production. |
| 43 | Kubernetes Alloy/Loki | Local | Actual namespace-scoped K8s API log collection from synthetic workload stdout, two Loki events and one error (phase 14). |
| 44 | Serverless OpenSearch Terraform | Local | Mocked private encrypted collection/VPC endpoint/role policy (phase 13). |
| 45 | AI prompts for DevOps | Local | [Read-only prompt comparison](https://github.com/bckish/k8sgpt-ollama-cluster-triage); twelve synthetic cases, both local-model variants 3/12, all results require human review (phase 16). No automatic actions. |
| 46 | Predictive Karpenter | Local | [Bounded predictive planner](https://github.com/bckish/terraform-eks-platform); backtest, fictional budget and actual disposable replica scale 5→6 plus Karpenter CRD validation (phase 17); real cloud scheduling unverified. |
| 47 | Kubernetes upgrade | Local | [Kind replacement rehearsal](https://github.com/bckish/terraform-eks-platform), v1.34.3→v1.35.0 API compatibility, persistent state restore and rollback source (phase 15); not in-place upgrade. |
| 48 | Zero-touch K8s platform | Local | [Connected source-to-GitOps local platform](https://github.com/bckish/kubernetes-blue-green-delivery); exact tested source and registry digest, Restricted workloads, quota, actual Argo CD and drift repair (phase 17). |
| 49 | Falco/Falcosidekick | Local | [Actual userspace Falco audit plugin and Falcosidekick](https://github.com/bckish/elk-log-aggregation-pipeline); one benign configuration review alert, two normal controls silent (phase 17); kernel syscall capture not tested. |
| 50 | Kubecost | Local | [Actual Kubecost 2.8.7 allocation API](https://github.com/bckish/aws-finops-automation); two synthetic namespaces with higher requests producing higher CPU/RAM/total cost (phase 17); no billing account. |
| 51 | LitmusChaos | Local | [Actual namespaced Litmus controller](https://github.com/bckish/kubernetes-blue-green-delivery); Pass verdict, synthetic pod replacement and HTTP/replica recovery, no cross-namespace permission (phase 17). |
| 52 | Zero-touch CI/CD | Local | [Connected source hook/build/test/registry/GitOps](https://github.com/bckish/kubernetes-blue-green-delivery); failed build held, exact signed QA promotion, Argo CD reconciliation (phase 17). No production trigger or credentials. |
| 53 | Velero disaster recovery | Local | [Actual local namespace and PV recovery](https://github.com/bckish/aws-disaster-recovery-backup-automation). |
| 54 | HA RDS MySQL | Local | [Two real local GTID servers](https://github.com/bckish/database-migration-cicd); read-only replica, exact data, manual promotion after stopping primary (phase 16). Managed RDS unverified. |
| 55 | HA MongoDB Atlas | Local | [Three keyfile-authenticated local replicas](https://github.com/bckish/database-migration-cicd); majority records and new majority write after automatic election (phase 16). Managed Atlas unverified. |
| 56 | HA Valkey | Local | [Authenticated primary/replica](https://github.com/bckish/database-migration-cicd); replica acknowledgment, write rejection and manual promotion (phase 16). Managed failover unverified. |
| 57 | HA Kafka | Local | [Three actual KRaft brokers](https://github.com/bckish/kafka-cluster-infrastructure); RF=3/min ISR=2, leader stop and exact acknowledged records (phase 16). Managed MSK unverified. |
| 58 | HA OpenSearch | Local | [Three actual OpenSearch nodes](https://github.com/bckish/elk-log-aggregation-pipeline); cluster-manager election and replicated writes on remaining nodes (phase 16). Managed HA unverified. |
| 59 | Kafka upgrade | Local | Real 4.2.1→4.3.2 broker and metadata upgrade, committed offsets and replay (phase 13); one broker only. |
| 60 | RDS MySQL upgrade | Local | MySQL 8.0.46→8.4.13 logical rehearsal and managed change plan (phase 13); no RDS API. |
| 61 | RDS for ML | Local | [Dedicated PostgreSQL ML metadata module](https://github.com/bckish/terraform-aws-three-tier); private encrypted Multi-AZ, TLS and managed credentials mocked (phase 15); live RDS unverified. |
| 62 | HA MLflow | Local | [Two real MLflow replicas](https://github.com/bckish/Fundamentals-of-MLOps) share PostgreSQL and local artifact storage; replica stop/rejoin preserved run and hash (phase 15). Database/storage HA unverified. |
| 63 | Python ML Argo CD | Local | [Actual Argo CD](https://github.com/bckish/Fundamentals-of-MLOps) reconciled two model revisions under Restricted admission and restored original inference on Git revert (phase 15). |
| 64 | Python ML CI/CD | Local | [Connected runner-local CI/CD](https://github.com/bckish/Fundamentals-of-MLOps): build tests, candidate inference gate, exact Git revision promotion and rollback (phase 15). No remote registry. |
| 65 | Live model telemetry | Local | Prometheus drift windows and alert/resolution exercise. |

The next focused batch should address local-only gaps such as #47, #49–51 and #63–64, then assess each cloud-specific requirement individually without provisioning paid services. Recount by exercise ID, not number of pull requests.
