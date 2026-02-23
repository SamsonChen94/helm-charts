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

# TODO
* Add README.md
* Add code of conduct to this document
* Survey/implement free tier CICD for this project
* Survey/implement free tier registry for storing the chart
* Survey/implement free tier security testing
* Survey/implement badges for this repository
* Add unit testing, [ref](https://github.com/helm-unittest/helm-unittest)
* Add helm documentation, [ref](https://github.com/norwoodj/helm-docs)
* Support `kind: Deployment`
* Support `kind: StatefulSet`
* Support `kind: DaemonSet`
* Support `kind: Job`
* Support `kind: CronJob`
* Support `kind: Service`
* Support `kind: Gateway`
* Support `kind: HTTPRoute`
* Support `kind: HorizontalPodAutoscaler`
* Support `kind: VerticalPodAutoscaler`
* Support `kind: PodDisruptionBudget`
* Support `kind: PriorityClass`
* Support `kind: ConfigMap`
* Support `kind: Secret`
* Support `kind: StorageClass`
* Support `kind: PersistentVolumeClaim`
* Support `kind: PersistentVolume`
* Support `kind: ServiceAccount`
* Support `kind: Role`, [ref](https://kubernetes.io/docs/reference/kubernetes-api/authorization-resources/role-v1/)
* Support `kind: RoleBinding`, [ref](https://kubernetes.io/docs/reference/kubernetes-api/authorization-resources/role-binding-v1/)
* Support `kind: ClusterRole`, [ref](https://kubernetes.io/docs/reference/kubernetes-api/authorization-resources/cluster-role-v1/)
* Support `kind: ClusterRoleBinding`, [ref](https://kubernetes.io/docs/reference/kubernetes-api/authorization-resources/cluster-role-binding-v1/)
* Support `kind: VolumeAttachment`, [ref](https://kubernetes.io/docs/reference/kubernetes-api/config-and-storage-resources/volume-attachment-v1/)
* Support `kind: VolumeAtrributesClass`, [ref](https://kubernetes.io/docs/reference/kubernetes-api/config-and-storage-resources/volume-attributes-class-v1/)
* Support `kind: ResourceQuota`, [ref](https://kubernetes.io/docs/reference/kubernetes-api/policy-resources/resource-quota-v1/)
* Support `kind: NetworkPolicy`, [ref](https://kubernetes.io/docs/reference/kubernetes-api/policy-resources/network-policy-v1/)
* Support `kind: GCPBackendPolicy`, [ref](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/configure-gateway-resources#configure-backend-selection)
* Support `kind: GCPGatewayPolicy`, [ref](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/configure-gateway-resources#configure_global_access)
* Support `kind: BackendTLSPolicy`, [ref](https://gateway-api.sigs.k8s.io/reference/1.4/spec/#backendtlspolicy)
* Support `kind: GRPCRoute`, [ref](https://gateway-api.sigs.k8s.io/reference/1.4/spec/#grpcroute), [GKE have not implemented it yet](https://issuetracker.google.com/issues/318546837)
* Support `kind: GatewayClass`, [ref](https://gateway-api.sigs.k8s.io/reference/1.4/spec/#gatewayclass)
