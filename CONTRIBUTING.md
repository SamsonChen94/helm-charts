# Contributing
Welcome to the rabbit hole of managing Helm charts!

# Getting Started
## Prerequisites
* [Helm v4+](https://github.com/helm/helm)
* [Helm Secrets Plugin](https://github.com/jkroepke/helm-secrets)
* [Helm Unit Testing](https://github.com/helm-unittest/helm-unittest)
* [Helm Docs](https://github.com/norwoodj/helm-docs)

## Building Your Own Charts
```bash
## building package with version based version in Chart.yaml
helm package .

## building package with specific version
helm package --version "v0.1.2-abcdef0123" .
```

## Pushing Your Built Chart to Google Artifact Repository
```bash
helm push <GENERATED_TGZ_FILE> oci://asia-docker.pkg.dev/<GCP_PROJECT_NAME>/ideku-registry
```

## Commit types
* feat: features, including additions/modifications/deletion to any existing/new functionaility
* chore: tooling related changes, no feature changes
* docs: documentation changes, no feature or tooling changes
* style: stylistic changes such as spacing or typos, no feature, docs, or tooling changes
* test: related to unit testing or lint testing, no feature, docs, tooling, or stylistic changes
* refactor: large changes reserved only for widescale changes that fundamentally change the code base

# Milestones
## Phase 1 (project initiation)
- [x] .gitignore and .helmignore initiation
- [x] CONTRIBUTING.md initiation
- [ ] Initialize minimalistic deployment
- [ ] Set up GHCR for OCI registry
- [ ] Set up CICD with GitHub Action
- [ ] Initialize README.md (without values table)
## Phase 2 (tooling automation)
- [ ] Set up Helm unittest for unit testing
- [ ] Set up Trivy in CICD for security checks
- [ ] Set up OpenSSF Scorecard for repo checks
- [ ] Set up Changesets for automated CHANGELOG.md
- [ ] Set up helm-docs for automated values table in README.md
- [ ] Add code of conduct (CODE_OF_CONDUCT.md) document
## Phase 3 (container spec fine tuning)
- [ ] Support `command` and `args`
- [ ] Support `env` and `envFrom`
- [ ] Support `resources`
- [ ] Support `securityContext`
- [ ] Support `volumeMounts`
- [ ] Support 3 different probes
- [ ] Support `terminationMessagePolicy` and `terminationMessagePath`
- [ ] Support `lifecycle` and `resizePolicy`
## Phase 4 (pod spec fine tuning)
- [ ] Support `topologySpreadContraints`, `nodeSelector`, three different affinities and `tolerations`
- [ ] Support `initContainer` and secondary containers (aka sidecars)
- [ ] Support `volumes` for `hostPath` and `emptyDir`
- [ ] Support `activeDeadlineSeconds`, `restartPolicy`, and `terminationGracePeriodSeconds`
- [ ] Support `imagePullSecrets`
## Phase 5 (config map configuration)
- [ ] Support `kind: ConfigMap`
- [ ] Support entire files to be inserted into container
- [ ] Support string data to be inserted into container as enviornment variable
- [ ] Support pod and node level labels injected into container as environment vairables
## Phase 6 (secrets and encryption)
- [ ] Support `kind: Secret`
- [ ] Support entire files to be inserted into container as secrets
- [ ] Support string data to be inserted into container as environment variable
- [ ] Support helm-secrets plugin
- [ ] Support GCP KMS, AWS KMS, and Vault (documentation only)
## Phase 7 (Kubernetes networking)
- [ ] Support ClusterIP service type
- [ ] Support NodePort service type (for ingress legacy support)
- [ ] Support LoadBalancer service type
- [ ] Support Ingress (GKE and EKS support)
## Phase 8 (Kubernetes Gateway API)
- [ ] Support `kind: Gateway`
- [ ] Support `kind: HTTPRoute`
- [ ] Support `kind: NetworkPolicy` (GKE only)
- [ ] Support `kind: GCPBackendPolicy` (GKE only)
- [ ] Support `kind: GCPGatewayPolicy` (GKE only)
- [ ] Support `kind: BackendTLSPolicy` (GKE only)
- [ ] Support `kind: GatewayClass`
- [ ] Support `kind: GRPCRoute`
## Phase 9 (persistent volumes)
- [ ] Support `kind: StorageClass`
- [ ] Support `kind: PersistentVolumeClaim`
- [ ] Support `kind: PersistentVolume`
## Phase 10 (stateful set)
- [ ] Support `kind: StatefulSet`
## Phase 11 (daemon set)
- [ ] Support `kind: DaemonSet`
## Phase 12 (jobs and cron jobs)
- [ ] Support `kind: Job`
- [ ] Support `kind: CronJob`
## Phase 13 (autoscalers)
- [ ] Support `kind: HorizontalPodAutoscaler`
- [ ] Support `kind: VerticalPodAutoscaler`
## Phase 14 (advanced pod scheduling)
- [ ] Support `kind: PodDisruptionBudget`
- [ ] Support `kind: PriorityClass`
- [ ] Support `kind: ResourceQuota`
## Phase 15 (RBAC support)
- [ ] Support `kind: ServiceAccount`
- [ ] Support `kind: Role`
- [ ] Support `kind: RoleBinding`
- [ ] Support `kind: ClusterRole`
- [ ] Support `kind: ClusterRoleBinding`
