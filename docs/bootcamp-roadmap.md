# AI-driven engineering portfolio roadmap

This is an independent portfolio implementation plan inspired by the Wezva Technologies AI-Driven DevOps/MLOps/AIOps Projects BootCamp brief. It is not a claim of enrollment, certification, production employment, or the brochure's advertised performance metrics. Each deliverable must have its own code, reproducible test, and honest verification record.

The implementation follows a generic FinTech architecture: checkout UI, payment, ledger, notification and fraud-scoring services, separate build and deployment concerns, and shared infrastructure. Portfolio work is independently implemented; private course repository code and configurations are not redistributed.

## Seven capstones

| Capstone | Existing repository candidates | Next evidence milestone |
| --- | --- | --- |
| 1. Zero-touch DevSecOps delivery | [Order management](https://github.com/bckish/devsecops-order-management-app), [Jenkins/Argo CD](https://github.com/bckish/devsecops-eks-jenkins-argocd), [blue-green](https://github.com/bckish/kubernetes-blue-green-delivery) | Local CI, promotion gates and tested rollback; production deployment requires approval. |
| 2. Kubernetes microservice orchestration | [Go service](https://github.com/bckish/go-eks-github-actions-helm), [Java service](https://github.com/bckish/java-cicd-kubernetes), [Node three-tier](https://github.com/bckish/aws-eks-three-tier-platform) | Independent builds, readiness probes, scaling and local release verification. |
| 3. Zero-trust Kubernetes platform | [EKS least-privilege](https://github.com/bckish/eks-rbac-least-privilege), [EKS observability](https://github.com/bckish/eks-gitops-observability) | Namespace RBAC, policy enforcement, recovery exercise on a disposable cluster. |
| 4. Kubernetes diagnostic/remediation engine | [K8sGPT/Ollama](https://github.com/bckish/k8sgpt-ollama-cluster-triage) | Read-only diagnostics on synthetic incidents; human approval for remediation. |
| 5. Resource optimization | [AWS FinOps](https://github.com/bckish/aws-finops-automation), [EKS observability](https://github.com/bckish/eks-gitops-observability) | Offline telemetry forecast and bounded recommendations; no autonomous cloud resource edits. |
| 6. Multi-environment AWS IaC | [Terraform EKS](https://github.com/bckish/terraform-eks-platform), [AWS three-tier](https://github.com/bckish/terraform-aws-three-tier), [policy as code](https://github.com/bckish/terraform-policy-as-code) | Reusable modules, environment isolation and mocked Terraform plans without AWS apply. |
| 7. ML GitOps and telemetry | [MLOps foundations](https://github.com/bckish/Fundamentals-of-MLOps) | Reproducible synthetic dataset, model evaluation, local serving, artifact lineage and telemetry. |

## Coverage of numbered exercises

The ranges collectively cover exercises 1–65; candidate repositories are not evidence that each individual exercise is complete.

| Exercise IDs | Workstream | Existing starting points / gaps |
| --- | --- | --- |
| 1–2 | FinTech architecture and AWS network topology | Order-management architecture and Terraform three-tier; design a new synthetic FinTech architecture. |
| 3–11 | QA/prod compute, storage, CDN, HA, load balancing, networks, EKS, identities and filesystems | Terraform EKS, three-tier and RBAC; add independent reusable modules and mocked plans for missing components. |
| 12–16 | MongoDB Atlas, Valkey, RDS MySQL, registries and MSK | Kafka infrastructure and existing app data layers; cloud-specific managed services remain unverified. |
| 17–22 | Docker and CI for Node, Spring Boot and Go | Existing AWS three-tier, Java and Go repositories; strengthen language-specific CI and build evidence. |
| 23–27 | Environment promotion, GitOps and IaC CI | Jenkins/Argo CD, order management, Go/Java and Terraform policy as code; CI validation is distinct from delivery. |
| 28–30 | Jenkins backups, Docker housekeeping and golden images | Disaster recovery and Ansible infrastructure automation; use explicit dry-run and safe scoped cleanup. |
| 31–37 | Kubernetes deployment, frontend CDN, progressive release | Node/Java/Go repos and blue-green; Argo Rollouts and CDN need separate verification. |
| 38–41 | Vault, metrics, centralized logging and network policy | Azure GitOps, EKS observability, ELK pipeline, RBAC; validate tooling without live secrets. |
| 42–45 | K8sGPT, Alloy/Loki, OpenSearch, AI-assisted operations | K8sGPT/Ollama and logging; missing integrations need local examples and evaluation. |
| 46–53 | Scaling, upgrades, zero-touch platform, runtime detection, cost, chaos and backups | FinOps, observability, security scanning, disaster recovery; use only defensive detection and disposable exercises. |
| 54–60 | Managed data services and upgrade runbooks | Kafka and database migration; local substitutes and mocked cloud plans, not live AWS validation. |
| 61–65 | ML database, MLflow, serving, CI and telemetry | MLOps foundations; add lifecycle automation and measure actual model performance locally. |

## Definition of done

- Repository README: problem, architecture diagram, prerequisites, commands, known limitations and attribution.
- Working implementation and deterministic tests, plus reproducible local container or cluster examples where appropriate.
- CI with least privilege and no automatic paid-cloud operations. Cloud infrastructure is validated with mocks before any separately approved deployment.
- Resource budgets, safe local context selection and cleanup instructions.
- Evidence: date, tested revision, actual observations, and remaining gaps. No copied brochure ROI, uptime or MTTR figures.

## Suggested implementation order

1. Go microservice and blue-green delivery foundations.
2. Java microservice and CI/GitOps examples; integrate them with the existing Node and order-management projects.
3. Infrastructure modules and zero-trust controls.
4. AIOps read-only diagnostics and resource recommendation engine.
5. MLOps reproducible training, serving and monitoring.
6. Remaining specialized labs and cross-capstone evidence.

## Implementation progress — 26 November 2026

| Workstream | Local evidence | Still missing |
| --- | --- | --- |
| FinTech integrated delivery | Five-service checkout with Go mock payment, Node notification, Java ledger, Python synthetic fraud and browser UI; Compose, Helm and browser smoke tests passed. Argo CD reconciled two disposable local Git revisions and restored replica drift. | React/TypeScript CDN, durable transactional payment and ledger, event broker, Jenkins and release gates. |
| Zero-trust platform | Namespace RBAC, named scale permissions, Restricted Pod Security, NetworkPolicy admission validated. | Network traffic enforcement on a policy-capable CNI, workload identity, encrypted inter-service traffic, production policy exceptions. |
| AWS environment foundation | Mock-tested private EKS control plane, six private VPC subnets, private versioned S3 and immutable ECR. | AWS-specific CDN, compute, load balancing, managed data services, remote state/account isolation, real deployments. |
| Governance and data migration | Offline OPA policy tests and real disposable PostgreSQL/Flyway V1–V3 migration replay. | Integrated real-plan policy gate, backward compatibility across releases, approved backup/restore. |
| AIOps | Deterministic read-only local event triage and bounded CPU recommendation baseline. | Local Ollama/K8sGPT inference, telemetry ingestion, evaluation and human-reviewed remediation workflow. |
| MLOps | Synthetic model artifact, reproducible held-out evaluation, local inference and telemetry. | DVC, MLflow, KServe, model rollout, drift metrics and proper operational validation. |

The first eight portfolio PRs were merged on 26 November 2026; follow-up implementations are proposed separately for review. This tracker records evidence milestones, not completion of all 65 exercises or production outcomes.

## Implementation progress — 29 November 2026

The next six portfolio PRs were merged and their major local verification checks repeated. Six further implementation changes are proposed for review:

| Project | Verified local result | Remaining boundary |
| --- | --- | --- |
| [FinTech checkout](https://github.com/bckish/devsecops-eks-jenkins-argocd) | React/TypeScript production build, audited dependencies, browser checkout, Compose and five Ready Kubernetes deployments; cache headers verified. | Actual CDN, Jenkins, durable payment and ledger. |
| [Kafka](https://github.com/bckish/kafka-cluster-infrastructure) | KRaft broker produced and consumed two synthetic events; both persisted after restart. | Multi-broker HA, app integration and managed MSK. |
| [Disaster recovery](https://github.com/bckish/aws-disaster-recovery-backup-automation) | AWS provider mock passed; real local PostgreSQL restore matched record count and content digest. | Cloud recovery and approved RTO/RPO measurement. |
| [Helm publishing](https://github.com/bckish/helm-chart-publishing) | Two charts linted, rendered, packaged, retrieved from a temporary local HTTP index and byte-compared. | Public registry or publishing automation. |
| [MLOps](https://github.com/bckish/Fundamentals-of-MLOps) | DVC push/pull and MLflow tracking verified identical synthetic model artifacts. | Registry promotion, serving rollout, drift and real data governance. |
| [Zero trust](https://github.com/bckish/eks-rbac-least-privilege) | Calico allowed expected pod traffic and denied unrelated pod traffic; RBAC and restricted admission repeated. | Workload identity and production networking. |

Next priorities include progressive delivery, secret management, recovery of Kubernetes application state, telemetry integrations and further mocked infrastructure modules. No paid cloud deployment or production performance claim is part of this phase.

## Further implementation progress — 29 November 2026

Seven phase-three PRs were merged successfully. Six further independent improvements have been locally verified for review:

| Project | Verified evidence | Remaining boundary |
| --- | --- | --- |
| [Argo Rollouts](https://github.com/bckish/kubernetes-blue-green-delivery) | Actual controller, active/preview responses, manual promotion and reversal; prior active version retained while preview was paused. | Continuous traffic measurement and automated analysis gates. |
| [Vault](https://github.com/bckish/eks-rbac-least-privilege) | Local synthetic read/write policy checks, rotation and token revocation. | Production storage, TLS and workload identities. |
| [Velero](https://github.com/bckish/aws-disaster-recovery-backup-automation) | Local MinIO backup and isolated namespace restore completed; recreated deployment returned identical HTTP content. | Persistent-volume recovery, cloud snapshots and measured disaster RTO/RPO. |
| [CloudFront module](https://github.com/bckish/terraform-aws-three-tier) | Five AWS mock tests including private origin, signed requests, HTTPS and cache TTLs. | Real CDN delivery and explicit cost approval. |
| [Jenkins](https://github.com/bckish/devsecops-eks-jenkins-argocd) | Actual isolated Jenkins pipeline audited, tested, built and archived the React frontend. | Remote SCM triggers, artifact delivery, Jenkins recovery and agent isolation. |
| [Alloy/Loki](https://github.com/bckish/elk-log-aggregation-pipeline) | Two structured synthetic log events queried; error label filter returned only the intended event. | Grafana dashboards, OpenSearch and real telemetry integration. |

Next: KServe and model promotion, Karpenter and additional cost-safe infrastructure mocks, persistent volume recovery, AIOps evaluation, and integrated observability. These are still open exercises, not production or certification claims.

## Phase five — 29 November 2026

Seven phase-four PRs were merged. Six more repository improvements have been locally verified for review:

| Project | Verified evidence | Remaining boundary |
| --- | --- | --- |
| [MLflow registry](https://github.com/bckish/Fundamentals-of-MLOps) | Quality gate rejected an untrained control, promoted a seeded candidate and restored the original inference response after rollback. | KServe deployment and drift monitoring. |
| [Velero](https://github.com/bckish/aws-disaster-recovery-backup-automation) | File-system backup and restored synthetic file digest matched on a distinct local PV; resource restore repeated. | Live database consistency, cloud snapshots and cross-cluster durability. |
| [Jenkins](https://github.com/bckish/devsecops-eks-jenkins-argocd) | Cold recovery preserved authenticated account, build #1 and identical archived frontend artifact on a distinct Docker volume. | Encrypted off-site backup and production RTO. |
| [Observability](https://github.com/bckish/elk-log-aggregation-pipeline) | Grafana provisioned dashboard and Loki query returned one error; OpenSearch indexed three synthetic events and exact level counts. | Real telemetry and secured production deployment. |
| [FinOps](https://github.com/bckish/aws-finops-automation) | Seven strict tests passed with decimal aggregation across pages, periods, and synthetic credits; live AWS workflow disabled by default. | Live approved billing integration and measured savings. |
| [Karpenter](https://github.com/bckish/terraform-eks-platform) | Official CRD server dry-run admitted bounded private synthetic fixtures and rejected invalid disruption policy; no objects persisted. | Actual controller, capacity scheduling, IAM and EC2 provisioning. |

Remaining high-priority areas include KServe, AIOps inference/evaluation, production-like autoscaling simulation, managed data/IaC variants and integration of the independent labs. This roadmap is an evidence log, not proof that all 65 exercises are complete.

## Phase six — 29 November 2026

Seven phase-five PRs were merged. Six more repository improvements have been verified locally:

| Project | Verified evidence | Remaining boundary |
| --- | --- | --- |
| [KServe and drift](https://github.com/bckish/Fundamentals-of-MLOps) | Actual KServe controller reconciled InferenceService to Ready; V1 batch inference passed; six model and drift tests passed. | Live drift telemetry, model rollout through KServe and production governance. |
| [Managed MySQL IaC](https://github.com/bckish/terraform-aws-three-tier) | Seven mocked tests including optional private encrypted multi-AZ RDS, managed credentials and TLS parameter. | Real AWS plan, service compatibility and failover. |
| [Karpenter capacity](https://github.com/bckish/terraform-eks-platform) | Three offline placement/limit tests; four synthetic workloads on three fictional nodes, one oversized pending. | Actual scheduling and node provisioning. |
| [Kafka event processing](https://github.com/bckish/kafka-cluster-infrastructure) | Real producer/consumer, idempotent SQLite projection, conflict rejection, replay and committed-offset continuation. | Integrated transaction/outbox and production error handling. |
| [MySQL and Valkey](https://github.com/bckish/database-migration-cicd) | Real local SQL migrations, authenticated cache invalidation and expiry, durable database status. | Managed data services, TLS and HA. |
| [K8sGPT and Ollama](https://github.com/bckish/k8sgpt-ollama-cluster-triage) | Actual local CLI detected one synthetic scheduling fault; local model produced an explanation. | Quality evaluation, restricted production identity and real telemetry; no automated remediation. |

Further priorities: integrated FinTech transaction/outbox, managed Valkey and MSK designs, observability against application metrics, HPA/chaos experiments, model serving rollout, and remaining environment/IaC variants. No paid cloud services were provisioned and no claim of all 65 exercises is made.

## Phase seven — 29 November 2026

Seven phase-six PRs were merged. Six further repository improvements were locally verified:

| Project | Verified evidence | Remaining boundary |
| --- | --- | --- |
| [Kafka transaction outbox](https://github.com/bckish/kafka-cluster-infrastructure) | Atomic business/outbox write; simulated acknowledgment-before-mark interruption produced four deliveries and two unique ledger rows. | Actual checkout API integration, multi-relay coordination and dead-letter handling. |
| [Managed Valkey/MSK](https://github.com/bckish/terraform-aws-three-tier) | Ten AWS mock tests including default-off private encrypted IAM/TLS services. | Actual AWS plans, workload IAM and service connectivity. |
| [HPA](https://github.com/bckish/aws-finops-automation) | Real Metrics Server and CPU-driven HPA scaled one to three Ready replicas and back. | Real workload profile and production thresholds. |
| [KServe rollout](https://github.com/bckish/Fundamentals-of-MLOps) | Actual candidate image served a different model score; rollback restored the original HTTP response. | Traffic splitting, registry-linked promotion and production data. |
| [Prometheus](https://github.com/bckish/go-eks-github-actions-helm) | Go race tests, real scrape and synthetic alert fired; raw route paths excluded. | Production SLOs, distributed metrics and alert routing. |
| [Pod resilience](https://github.com/bckish/kubernetes-blue-green-delivery) | Deleted one disposable active pod; replacement became Ready and 45/45 sampled requests stayed blue. | Wider failure cases and continuous availability measurement. |

Remaining priorities include environment-specific compute and load balancing designs, MongoDB Atlas/EFS/managed service variants, cross-project FinTech integration and real telemetry validation. The 65-exercise roadmap records verified milestones, not a claim of full completion or production outcomes.

## Phase eight — 30 November 2026

The seven phase-seven PRs were merged. Six new repository improvements have been locally verified:

| Project | Verified evidence | Remaining boundary |
| --- | --- | --- |
| [Private compute/ALB and EFS](https://github.com/bckish/terraform-aws-three-tier) | Fourteen mocked AWS tests; default-off private compute, QA/prod capacity, HTTPS, encrypted disks and EFS access point. | Real AMI, certificate, IAM, TLS mount and AWS availability. |
| [MongoDB](https://github.com/bckish/database-migration-cicd) | Real local MongoDB authentication, scoped user, schema/index rejection and durable restart. | Atlas, replica sets, TLS and backup. |
| [FinTech outbox integration](https://github.com/bckish/devsecops-eks-jenkins-argocd) | Existing checkout gateway retained a synthetic payment after restart; conflict rejected; two Kafka deliveries yielded one projected ledger row. | Production architecture, base Kubernetes integration and concurrent workers. |
| [Policy gate](https://github.com/bckish/terraform-policy-as-code) | Five OPA tests; actual generated private mock plan accepted and intentionally unsafe mock plan denied for two reasons. | Real multi-module plans, policy exceptions and production governance. |
| [Packer and Ansible](https://github.com/bckish/ansible-infrastructure-automation) | Real Docker image baked locally, second Ansible run zero changes, non-root/read-only runtime and health response checked. | EC2 AMI, registry provenance and production configuration. |
| [Environment-specific EKS](https://github.com/bckish/terraform-eks-platform) | Three independent dev/QA/prod mocked private control-plane plans and six distinct fictional subnet IDs. | Actual account/remote-state isolation and AWS network validation. |

Further priorities include dedicated managed Atlas/IAM designs, application telemetry across the integrated checkout, automated approval/promotion across environments, real infrastructure and broader failure-case exercises only if separately approved. No paid cloud deployment or production performance claim was made.

## Phase nine — 30 November 2026

Seven phase-eight PRs were merged. Six further repository improvements were verified locally:

| Project | Verified evidence | Remaining boundary |
| --- | --- | --- |
| [Atlas design](https://github.com/bckish/database-migration-cicd) | Three provider mock tests: default-off project/replica set, backup, Atlas-side PrivateLink and scoped IAM database user. | Actual AWS endpoint association, TLS and paid Atlas validation. |
| [FinTech telemetry and outages](https://github.com/bckish/devsecops-eks-jenkins-argocd) | Actual notification outage/recovery, exact gateway/fraud Prometheus counts and alert; Kafka outage preserved pending durable event and replay succeeded. | Distributed tracing, production alerting, multi-relay and Kubernetes deployment. |
| [AIOps evaluation](https://github.com/bckish/k8sgpt-ollama-cluster-triage) | Six unit tests; local fixed-case baseline 6/6, small model 3/6, highlighting limitations. | Larger representative evaluation and human-reviewed production operations. |
| [Release promotion](https://github.com/bckish/kubernetes-blue-green-delivery) | Three local Git tests: exact SHA/digest staged across dev/QA/prod; missing approval and stale/failed test evidence refused. | Actual protected GitHub environment and GitOps promotion identity. |
| [MongoDB recovery](https://github.com/bckish/aws-disaster-recovery-backup-automation) | Two documents restored into independent local instance with matching content, archive digest, index and validator. | Live database consistency and off-site storage. |
| [Shared storage](https://github.com/bckish/terraform-aws-three-tier) | Separate non-root writer and reader matched file checksum; unrelated UID denied. | Actual network EFS/RWX and IAM/TLS. |

Further priorities include multi-environment GitOps reconciliation, durable checkout deployment on Kubernetes, application dashboards/traces and production-grade release provenance. The roadmap remains an evidence log, not a claim of completion of all 65 exercises or real infrastructure deployment.

## Phase ten — 30 November 2026

Seven phase-nine PRs were merged. The following independent additions have repeatable local evidence:

| Project | Verified evidence | Remaining boundary |
| --- | --- | --- |
| [Durable checkout Kubernetes](https://github.com/bckish/devsecops-eks-jenkins-argocd) | Kind v1.34.3, three Bound PVCs, idempotent checkout after payment replacement, Kafka outage and one projected ledger row from two deliveries. | Multi-node failure, broker HA, continuous workers and production database. |
| [Application observability](https://github.com/bckish/devsecops-eks-jenkins-argocd) | Real Jaeger v3 API returned six correlated spans; Grafana provisioned three panels and queried one successful checkout through Prometheus. | Full SDK instrumentation, tracing across every service, durable telemetry and SLOs. |
| [Multi-environment GitOps](https://github.com/bckish/kubernetes-blue-green-delivery) | Actual Argo CD and Flux reconciled one candidate Git revision to separate dev/QA/prod fixtures, preserved promotion order and repaired drift. | Signed artifacts, authenticated approvals and actual protected environments. |
| [Supply-chain evidence](https://github.com/bckish/container-security-scanning-pipeline) | ARM64 inventory of 34 packages by pinned Syft, independent digest verification and hardened runtime health; strict Trivy high/critical gate passed with zero findings after minimal-runtime remediation. | Signed provenance, policy verification in deployment and ongoing database-dependent scanning. |

The next unfinished local work is trusted release signing and verification, exercise-specific coverage for remaining operational variants, and expanding representative telemetry and failure drills. Managed AWS/Atlas services, actual account isolation, hosted CDN, real-world performance figures and production deployments remain explicitly unverified. No paid cloud resources were used.

## Phase eleven — 30 November 2026

Four phase-ten PRs were reviewed and merged; local trees were compared with the merged main branches. Four additional implementation exercises were verified locally:

| Project | Verified evidence | Remaining boundary |
| --- | --- | --- |
| [Signed container evidence](https://github.com/bckish/container-security-scanning-pipeline) | Actual local ECDSA signature and image/SBOM checks; wrong key, altered JSON, altered SBOM and substituted archive refused; 34 packages inventoried. | Independently managed production trust anchor, key custody, identity and attestation policy. |
| [Docker housekeeping](https://github.com/bckish/ansible-infrastructure-automation) | Dry-run preserved four fixtures; scoped apply removed exactly one exited container; running, unlabeled and mounted fixtures and volume remained; second apply no-op. | Approved retention policies and wider operational automation. |
| [Model drift telemetry](https://github.com/bckish/Fundamentals-of-MLOps) | Seven unit tests; actual API and Prometheus saw 600 synthetic rows, 24 valid batches, one rejected batch, amount-only advisory drift alert then resolution. | Representative model data, calibration, distributed metrics and production decisions. |
| [Helm OCI publishing](https://github.com/bckish/helm-chart-publishing) | Both inherited charts published to a loopback-only registry, manifest and chart digests checked, pulled by digest, byte-identical and rendered identically; absent digest rejected. | Authenticated registry, production release signing and deployment. |

Remaining local priorities include authenticated workload identity, more representative failure/recovery and upgrade exercises, distributed service instrumentation and evidence-linked release approvals. Actual cloud service deployments, performance claims and course completion are still unverified. No paid cloud resources were deployed.

## Phase twelve — 30 November 2026

All five phase-eleven PRs were reviewed and merged, and the local tested trees matched the merged main branches. Four additional local exercises were verified:

| Project | Verified evidence | Remaining boundary |
| --- | --- | --- |
| [Kubernetes workload identity](https://github.com/bckish/eks-rbac-least-privilege) | Actual Vault TokenReview in Kind: projected audience-bound account read one permitted value, unrelated read/write, service account, namespace and audience denied; policy rotation/revocation repeated. | Real EKS IAM, Vault TLS/HA and persistent audit. |
| [PostgreSQL upgrade](https://github.com/bckish/database-migration-cicd) | Real 16.16→18.7 logical dump/restore of two rows, three Flyway history checksums, index and constraint, sequence and source unchanged. | Live writes, downtime, replication and managed RDS upgrades. |
| [Signed release approval](https://github.com/bckish/kubernetes-blue-green-delivery) | Six local tests; independent ECDSA signatures, SHA/digest and expiry bound to stage; stale, tampered, unrelated and same-key evidence refused. | Real organization identity, protected environments, production signing custody. |
| [Distributed trace outcomes](https://github.com/bckish/devsecops-eks-jenkins-argocd) | Seven success spans across three services; five conflict spans with error status, no notification and no raw order ID; Grafana proxy returned one success/one conflict. | Ledger/fraud server instrumentation, SDKs, sampling and retention. |

Next local priorities are representative operational upgrade/resilience cases, richer telemetry integration and a granular exercise-by-exercise gap audit. Paid managed services, actual cloud network and identity validation, production deployment, and completion of all 65 exercises remain explicitly unverified. No paid cloud resources were deployed.

## Phase thirteen — 30 November 2026

Five phase-twelve PRs were reviewed and merged; all merged trees match the locally tested content. Seven numbered local-equivalent exercises were advanced:

| Exercises | Verified evidence | Remaining boundary |
| --- | --- | --- |
| 10 and 44 | [Terraform modules](https://github.com/bckish/terraform-aws-three-tier): 19 mocked tests, default-off QA/prod Identity Center users/group assignments and private encrypted OpenSearch Serverless endpoint and scoped role. | Actual identity directory/account, workload IAM, AWS connectivity, managed services and cost. |
| 35–37 | [Language rollouts](https://github.com/bckish/kubernetes-blue-green-delivery): real Node/Go/Spring Boot v1→v2→v1 active/preview and controller status verified independently. | Production traffic, actual business endpoints, automated analysis and HA. |
| 59 | [Kafka upgrade](https://github.com/bckish/kafka-cluster-infrastructure): 4.2.1 to 4.3.2, retained old metadata until validated, finalized and verified four records and consumer offset continuity. | Multi-broker rolling upgrade, AWS MSK and production rollback. |
| 60 | [MySQL upgrade](https://github.com/bckish/database-migration-cicd): 8.0.46 to 8.4.13 logical restore with rows, checksums and constraints intact; source unchanged; managed RDS change plan documented. | Actual managed upgrade, prechecks, downtime and post-cutover reconciliation. |

The [numbered exercise coverage tracker](bootcamp-coverage.md) records the conservative status of all 65 items: 37 local/mock, 26 partial, two open, 28 remaining for local-equivalent portfolio completion. This is not a claim of cloud production or course completion. No paid cloud resources were deployed.

## Phase fourteen — 30 November 2026

Five phase-thirteen PRs were reviewed and merged with local tree equality verified. Seven numbered local-equivalent exercises were completed:

| Exercises | Verified local evidence | Remaining production boundary |
| --- | --- | --- |
| 23–26 | [Application GitOps](https://github.com/bckish/kubernetes-blue-green-delivery): six language images, twelve actual Argo CD Applications, ordered QA/stage/prod exact revision and signed local gates, skipped/absent approval denied and drift repaired. | Real protected environments, remote signed registry artifacts and actual business services. |
| 39 | [Integrated metrics](https://github.com/bckish/go-eks-github-actions-helm): Linux fixture CPU/memory, PostgreSQL exporter with non-superuser role and Go counters all returned by Grafana's Prometheus proxy. | Production host/database metrics, access controls and SLOs. |
| 40 | [Fluentd/OpenSearch](https://github.com/bckish/elk-log-aggregation-pipeline): actual HTTP input and output plugin, four deliveries yielded three unique indexed documents. | TLS/authentication, durable buffers and live data. |
| 43 | [Kubernetes Alloy/Loki](https://github.com/bckish/elk-log-aggregation-pipeline): actual pod stdout through namespace-scoped log API; both events and one error, cross-namespace authorization denied. | Multi-node scaling, production retention and secured endpoints. |

The [numbered tracker](bootcamp-coverage.md) now contains 44 local/mock, 19 partial and two open items, 21 remaining for local-equivalent portfolio completion. No paid cloud resources were deployed.

## Phase fifteen — 30 November 2026

All four phase-fourteen PRs were reviewed and merged; main trees matched the locally tested content. Seven numbered local-equivalent exercises were completed:

| Exercises | Verified local evidence | Remaining production boundary |
| --- | --- | --- |
| 9, 47 | [EKS platform](https://github.com/bckish/terraform-eks-platform): six mock plans; optional bounded QA/prod node groups, encrypted root, worker identity and private endpoint; actual Kind 1.34.3→1.35.0 replacement with server API validation, persistent state equality after restart and source retained. | Real AWS nodes, CNI/private networking, in-place upgrade, multi-node drain and live cutover. |
| 12 | [Atlas PrivateLink](https://github.com/bckish/database-migration-cicd): five mock plans, exact AWS interface endpoint association and application security-group scope, missing or insufficient network refused. | Actual AWS/Atlas APIs, service DNS, TLS and credentials. |
| 61 | [ML metadata RDS](https://github.com/bckish/terraform-aws-three-tier): 21 mock plans, opt-in private PostgreSQL 16, encryption, managed credentials, Multi-AZ design and required TLS. | Actual RDS availability, TLS sessions, application role and failover. |
| 62–64 | [MLflow and model GitOps](https://github.com/bckish/Fundamentals-of-MLOps): two real tracking replicas share metadata and artifact checksum across stop/rejoin; actual Argo CD reconciles tested candidate/release Git SHAs, promotes only after inference and reverts to original prediction. | Database and storage HA, production load balancing, remote registry, authentication and release governance. |

The [numbered tracker](bootcamp-coverage.md) now records 51 local/mock, 13 partial and one open exercise, 14 remaining for local-equivalent portfolio completion. No paid cloud resources were deployed.

## Phase sixteen — 30 November 2026

All five phase-fifteen PRs were reviewed and merged; main trees match the locally tested content. Seven more exercises were verified:

| Exercises | Verified local evidence | Remaining production boundary |
| --- | --- | --- |
| 34 | [React edge cache](https://github.com/bckish/devsecops-eks-jenkins-argocd): two real independent NGINX edges, exact cached asset hashes, credential/HTML/API bypass, 404 not cached and warm assets remain available after origin stop. | CloudFront, geographic distribution, certificate and latency validation. |
| 45 | [Prompt review](https://github.com/bckish/k8sgpt-ollama-cluster-triage): ten unit tests, twelve fixed scenarios, actual local model zero-shot and structured variants each classified 3/12, all require review; no automatic actions. | Representative evaluation, model quality and authenticated human governance. |
| 54–56 | [Database replicas](https://github.com/bckish/database-migration-cicd): MySQL GTID exact-set replication/manual promotion; authenticated three-member MongoDB majority-write election; authenticated Valkey acknowledged replication/manual promotion. | Managed RDS, Atlas and ElastiCache, production TLS, fencing and cross-zone failure. |
| 57 | [Kafka HA](https://github.com/bckish/kafka-cluster-infrastructure): three real KRaft nodes, RF=3 / min ISR=2, leader stopped and new leader accepted acknowledged write; exact three records. | Managed MSK, authenticated networking, multi-zone recovery. |
| 58 | [OpenSearch HA](https://github.com/bckish/elk-log-aggregation-pipeline): three real nodes, stopped active cluster manager, new manager with two nodes and exact old/new replicated records. | Managed OpenSearch, authentication, TLS and multi-zone HA. |

The [numbered exercise tracker](bootcamp-coverage.md) records 58 local/mock, six partial, one open; seven exercises remain for local-equivalent portfolio completion. No paid cloud resources were deployed.

## Phase seventeen — 30 November 2026

All six phase-sixteen PRs were reviewed and merged and their main trees matched the locally tested files. The final seven numbered local-equivalent exercises were verified:

| Exercises | Verified local evidence | Remaining production boundary |
| --- | --- | --- |
| 15, 48, 52 | [Connected local platform](https://github.com/bckish/kubernetes-blue-green-delivery): source commit hook, two tested images in a TLS/basic-auth registry, denied no-secret pull, exact digest/source annotations, Restricted admission/quota, actual Argo CD and signed QA promotion, failed-build hold and drift repair. | Actual ECR, scoped short-lived identity, external triggers/protected branches, trusted production provenance and release approvals. |
| 46 | [Predictive capacity](https://github.com/bckish/terraform-eks-platform): six unit tests, median trend 5→6, two holdout points versus naive baseline, fictional budget, actual Karpenter CRD admission and local Deployment reached six Ready pods. | Real Karpenter node provisioning, predictive production model and validated real telemetry. |
| 49 | [Defensive Falco audit monitoring](https://github.com/bckish/elk-log-aggregation-pipeline): real 0.45.2 engine, signed audit plugin 0.18.0, Falcosidekick 2.35.1 and one matched benign event routed; two normal controls silent. | Real audit configuration, syscall/eBPF instrumentation, response policies, production alert coverage. |
| 50 | [Kubecost](https://github.com/bckish/aws-finops-automation): real 2.8.7 chart and Prometheus, two synthetic namespaces, positive CPU/RAM/total allocation with larger requests costing more. | Cloud billing, actual pricing, longitudinal measurements and production savings. |
| 51 | [Litmus](https://github.com/bckish/kubernetes-blue-green-delivery): actual namespaced 3.31.0 operator/runner, Pass ChaosResult, replaced only synthetic workload pod, two replicas Ready and HTTP recovered; unrelated namespace deletion denied by RBAC. | Production approval, multi-node/zone resilience and measured availability. |

The [numbered tracker](bootcamp-coverage.md) now records **65 Local, zero Partial, zero Open**. All numbered exercises have verified local or mock portfolio coverage; this does not assert a bootcamp certificate, real managed-cloud deployment, production performance, or course-provider signoff. No paid cloud resources were deployed.
