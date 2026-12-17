# Backline Helm Chart

## Overview
The Backline Helm chart deploys the on-premises Backline AI stack to your Kubernetes cluster.
```mermaid
graph TB
  subgraph BC["Backline Cloud (AWS)"]
      BP["Backline Platform"]
      AWB["AWS Bedrock"]
      BP --> AWB
  end
  subgraph CN["Customer Network"]
      subgraph KC["Kubernetes Cluster"]
          BW["Backline Worker (Deployment)"]
          GP["GitProxy (Deployment)"]
          AJJR["AI Agents Job Runner"]
          SWFS["SeaweedFS (Object Storage)"]
          BW -->|Launch Jobs| AJJR
          BW --> SWFS
      end
      ONPREM_SCM["On-Prem Git Server<br/>(Bitbucket DC)"]
  end

  SCM["Cloud SCM<br/>(GH, GitLab, Bitbucket Cloud)"]
  PM["Package Manager<br/>(npm, goproxy, maven,<br/>pip, etc.)"]

  BW -->|HTTPS| BP
  GP -->|HTTPS| BP
  GP <-->|REST API| ONPREM_SCM
  AJJR --> SCM
  AJJR --> PM
```

**Chart Version:** 1.10.1
**App Version:** 1.1.0

## Table of Contents

- [Backline Helm Chart](#backline-helm-chart)
  - [Overview](#overview)
  - [Table of Contents](#table-of-contents)
  - [Prerequisites](#prerequisites)
  - [Architecture](#architecture)
  - [Installation](#installation)
    - [Quick Start](#quick-start)
    - [Installation with Custom Values File](#installation-with-custom-values-file)
  - [Configuration Parameters](#configuration-parameters)
    - [Global Configuration](#global-configuration)
    - [Proxy Configuration](#proxy-configuration)
    - [External Secrets Configuration](#external-secrets-configuration)
    - [Janitor Configuration](#janitor-configuration)
    - [Worker Configuration](#worker-configuration)
    - [GitProxy Configuration](#gitproxy-configuration)
    - [SeaweedFS Configuration](#seaweedfs-configuration)
      - [Object Retention](#object-retention)
      - [External S3 Storage](#external-s3-storage)
    - [Pod Security](#pod-security)
    - [Pod Annotations](#pod-annotations)
    - [Resource Profiles](#resource-profiles)
  - [High Availability Recommendations](#high-availability-recommendations)
    - [Component Availability Model](#component-availability-model)
    - [Cluster Prerequisites](#cluster-prerequisites)
    - [Worker and GitProxy](#worker-and-gitproxy)
    - [Pod Disruption Budgets](#pod-disruption-budgets)
    - [Janitor](#janitor)
    - [Complete HA Values Example](#complete-ha-values-example)
  - [Network Policy Recommendations (Egress Whitelist)](#network-policy-recommendations-egress-whitelist)
    - [DNS Resolution](#dns-resolution)
    - [Package Registries](#package-registries)
      - [JavaScript/Node.js (npm, yarn)](#javascriptnodejs-npm-yarn)
      - [Python (PyPI, Conda)](#python-pypi-conda)
      - [Java (Maven, Gradle)](#java-maven-gradle)
      - [Go Modules](#go-modules)
      - [Rust (Cargo/crates.io)](#rust-cargocratesio)
      - [PHP (Composer)](#php-composer)
    - [Container Registries](#container-registries)
    - [Source Code Managers](#source-code-managers)
    - [Web Lookups for Research](#web-lookups-for-research)
    - [LLM API Access](#llm-api-access)
    - [AWS Services](#aws-services)
      - [AWS ECR (Elastic Container Registry)](#aws-ecr-elastic-container-registry)
    - [Custom/Private Registries](#customprivate-registries)
      - [JFrog Artifactory](#jfrog-artifactory)
      - [Other Private Registries](#other-private-registries)
    - [Quick Reference: Minimal Egress Whitelist](#quick-reference-minimal-egress-whitelist)
    - [Troubleshooting Network Policy Issues](#troubleshooting-network-policy-issues)
  - [Secret Management](#secret-management)
    - [Static Secrets](#static-secrets)
    - [External Secrets](#external-secrets)
    - [Dynamic Secrets](#dynamic-secrets)
    - [Troubleshooting Secret Issues](#troubleshooting-secret-issues)
  - [Configuration Examples](#configuration-examples)
    - [Minimal Installation](#minimal-installation)
    - [Advanced Configuration](#advanced-configuration)
  - [Upgrading](#upgrading)
    - [Upgrading to 1.7.0](#upgrading-to-170)
    - [Upgrading to 1.6.0](#upgrading-to-160)
    - [Migrating from MinIO to SeaweedFS](#migrating-from-minio-to-seaweedfs)
  - [GitOps Deployments](#gitops-deployments)
    - [Flux](#flux)
    - [Argo CD](#argo-cd)
    - [helm template](#helm-template)
  - [Uninstall](#uninstall)
  - [Troubleshooting](#troubleshooting)
    - [Worker Pod Not Starting](#worker-pod-not-starting)
    - [Janitor Job Failing](#janitor-job-failing)
    - [Image Pull Errors](#image-pull-errors)
  - [Support](#support)

## Prerequisites

- Kubernetes 1.19+
- Helm 3.x
- External network access to:
  - Backline AI SaaS endpoint
  - Source code management systems (GitHub, GitLab, Bitbucket)
  - Package managers (npm, Go modules, Maven, pip, etc.)
  - See more in the Network Policy Recommendations section below
- Optional: [External Secrets Operator](https://external-secrets.io) with a `SecretStore` or `ClusterSecretStore`, if you want the chart's secrets sourced from a secret manager (see [External Secrets](#external-secrets))

## Architecture

The chart deploys the following components:

- **Worker**: Main application handling code analysis workloads, AI interactions, and job orchestration
- **GitProxy**: Enables Backline to work with self-hosted git servers (GitLab Self-Managed, Bitbucket Data Center) by proxying git API operations; Backline reaches such a server only through it. Runs on the customer network and makes outbound-only connections to Backline cloud. Enabled by default
- **Janitor**: CronJob that performs automated maintenance tasks including JWT token refresh, Docker registry authentication updates, and worker/gitproxy image updates
- **ADOT Collector**: Sidecar container for exporting logs, traces, and metrics to Backline AI cloud infrastructure. Each log record carries the name of the pod that wrote it (`k8s.pod.name`)
- **SeaweedFS**: Object storage for static assets and operational data (deployed as a subchart). Can be replaced by your own S3; see [External S3 Storage](#external-s3-storage)
- **Coder Jobs**: Dynamically created Kubernetes Jobs for code execution (template embedded in worker ConfigMap)
- **Dependabot Upgrader Jobs**: Dynamically created Kubernetes Jobs for dependency updates (template embedded in worker ConfigMap)

## Installation

### Quick Start

Install the chart with required values:

```bash
# install Backline helm repository
helm repo add backline-ai https://backline-labs.github.io/charts
helm repo update backline-ai
# install the chart
helm install backline \
  backline-ai/backline \
  --namespace backline \
  --create-namespace \
  --set accessKey='<YOUR ACCESS KEY>'
```

### Installation with Custom Values File

Create a `custom-values.yaml` file with your configuration:

```yaml
accessKey: "your-secret-access-key"
```

Install using the custom values:

```bash
helm install backline backline-ai/backline \
  --values custom-values.yaml \
  --namespace backline
```

## Configuration Parameters

### Global Configuration

| Parameter           | Description                                                                                                                                                                     | Required | Default      |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ------------ |
| `accessKey`         | Authentication key for API access. Not needed when sourced from a secret manager via `externalSecrets.accessKey`                                                                | Yes      | `""`         |
| `baseUrl`           | The Backline address the installation connects to. Set it only to a dedicated address Backline gives you (see below); empty uses the default Backline address.                  | No       | `""`         |
| `namespaceOverride` | Override the default namespace                                                                                                                                                  | No       | `backline`   |
| `customCaCert`      | Base64-encoded PEM CA certificate(s) used for trusted communication with a self-hosted git host (internal/corporate CA). See "Trusting a self-hosted git server's internal CA". | No       | `""`         |
| `podAnnotations`    | Annotations added to every Backline pod, e.g. Istio sidecar settings. See [Pod Annotations](#pod-annotations)                                                                 | No       | `{}`         |

`baseUrl` re-points everything the installation sends to Backline: the Worker and GitProxy connections, AI model calls and the Janitor's credential refresh. Changing it restarts the Worker and GitProxy. It must be an address in the same Backline environment as the rest of the installation, which pulls its images and ships its logs there; the chart refuses to render when `baseUrl` is not a plain `https://` address (no port or path) or is another environment's default address. For example: `--set baseUrl=https://customerx.backline.ai`.

### Proxy Configuration

For clusters that route outbound traffic through a corporate proxy. When set, these are injected (both upper- and lower-case) into the worker, gitproxy and janitor containers. Leave empty to connect directly. The Kubernetes API server is always reached directly: the agent connects to it by IP, which host names like `.svc` don't match, so the chart adds it to `NO_PROXY` and it needs no entry of yours.

| Parameter          | Description                                                                                                | Default |
| ------------------ | ---------------------------------------------------------------------------------------------------------- | ------- |
| `proxy.httpProxy`  | Outbound HTTP proxy URL                                                                                    | `""`    |
| `proxy.httpsProxy` | Outbound HTTPS proxy URL                                                                                   | `""`    |
| `proxy.noProxy`    | Comma-separated hosts/CIDRs to reach directly — include your internal git server and in-cluster addresses | `""`    |

### External Secrets Configuration

Source the chart's static secrets from a secret manager through the External Secrets Operator instead of placing values in `values.yaml`. Enabling a secret renders an `ExternalSecret` in place of the `Secret`; see [External Secrets](#external-secrets) for the model, examples and troubleshooting.

| Parameter                                           | Description                                                                                                                   | Default                   |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| `externalSecrets.apiVersion`                        | API version served by your operator. Operators older than 0.17 need `external-secrets.io/v1beta1`                              | `external-secrets.io/v1`  |
| `externalSecrets.secretStoreRef.name`               | Default `SecretStore` / `ClusterSecretStore` every ExternalSecret reads from. Required once any secret below is enabled        | `""`                      |
| `externalSecrets.secretStoreRef.kind`               | `SecretStore` (namespaced) or `ClusterSecretStore`                                                                            | `SecretStore`             |
| `externalSecrets.refreshInterval`                   | Default interval at which the operator re-reads the provider                                                                  | `1h`                      |
| `externalSecrets.accessKey.enabled`                 | Sync the `accesskey` Secret from the provider. `accessKey` is then ignored                                                     | `false`                   |
| `externalSecrets.accessKey.remoteRef`               | ESO `remoteRef` for the `ACCESS_KEY` value. `key` is required; other ESO fields pass through                                   | `{key: ""}`               |
| `externalSecrets.customCaCert.enabled`              | Sync the `custom-ca` Secret from the provider. `customCaCert` is then ignored                                                  | `false`                   |
| `externalSecrets.customCaCert.remoteRef`            | ESO `remoteRef` for the PEM CA bundle. Add `decodingStrategy: Base64` if the provider stores it base64-encoded                 | `{key: ""}`               |
| `externalSecrets.objectStorage.enabled`             | Sync the `seaweedfs-s3-secret` Secret from the provider. `objectStorage.accessKey` / `objectStorage.secretKey` are then ignored | `false`                   |
| `externalSecrets.objectStorage.accessKey.remoteRef` | ESO `remoteRef` for the S3 access key                                                                                         | `{key: ""}`               |
| `externalSecrets.objectStorage.secretKey.remoteRef` | ESO `remoteRef` for the S3 secret key                                                                                         | `{key: ""}`               |
| `externalSecrets.<secret>.secretStoreRef`           | Per-secret override of the default store (`name` and/or `kind`)                                                               | unset                     |
| `externalSecrets.<secret>.refreshInterval`          | Per-secret override of the default refresh interval                                                                           | unset                     |

### Janitor Configuration

The Janitor component runs periodic maintenance tasks as a CronJob. It also keeps the Worker and GitProxy images on the newest published build, and `helm upgrade` preserves the tag it set, so leave `worker.image.tag` and `gitproxy.image.tag` empty. A tag set there is not a pin: each `helm upgrade` applies it, then the Janitor moves on to the newest build. To update an image without waiting for the Janitor, see [Janitor Job Failing](#janitor-job-failing).

| Parameter                           | Description        | Default              |
| ----------------------------------- | ------------------ | -------------------- |
| `janitor.image.registry`            | Registry for the `dtzar/helm-kubectl` image; point at a mirror of `docker.io` if needed | `docker.io`          |
| `janitor.image.pullPolicy`          | Image pull policy  | `IfNotPresent`       |
| `janitor.resources.requests.cpu`    | CPU request        | `100m`               |
| `janitor.resources.requests.memory` | Memory request     | `128Mi`              |
| `janitor.resources.limits.cpu`      | CPU limit          | `200m`               |
| `janitor.resources.limits.memory`   | Memory limit       | `256Mi`              |

### Worker Configuration

The Worker is the main application component.

| Parameter                          | Description                                        | Default                                                |
| ---------------------------------- | -------------------------------------------------- | ------------------------------------------------------ |
| `worker.replicaCount`              | Number of worker replicas                          | `1`                                                    |
| `worker.image.name`                | Image name                                         | `prod-runner`                                          |
| `worker.image.tag`                 | Image tag. Leave empty: the Janitor tracks the newest published build and `helm upgrade` keeps the tag it set. A set tag is applied on each upgrade, not pinned | `""`                                                   |
| `worker.image.pullPolicy`          | Image pull policy                                  | `IfNotPresent`                                         |
| `worker.resources.requests.cpu`    | CPU request                                        | `500m`                                                 |
| `worker.resources.requests.memory` | Memory request                                     | `1Gi`                                                  |
| `worker.resources.limits.cpu`      | CPU limit                                          | `2000m`                                                |
| `worker.resources.limits.memory`   | Memory limit                                       | `2Gi`                                                  |
| `worker.env`                       | Additional environment variables, e.g. the settings for [External S3 Storage](#external-s3-storage) | `[]`                                                   |
| `worker.envFromSecrets`            | Secrets whose keys become environment variables, as a list of `{ref: <secret name>}`, e.g. external S3 credentials | `[]`                                                   |
| `worker.nodeSelector`              | Node selector for pod assignment                   | `{}`                                                   |
| `worker.tolerations`               | Tolerations for pod assignment                     | `[]`                                                   |
| `worker.affinity`                  | Affinity rules for pod assignment                  | `{}`                                                   |
| `worker.researchEgressProxy`       | Send agentic research's documentation lookups through Backline's egress proxy. See [Web Lookups for Research](#web-lookups-for-research) | `true` |
| `worker.alwaysUsePackageRegistry`  | Fetch public packages through your configured package registry too, not only private ones. Enable when the cluster can't reach public registries such as Maven Central reliably. Applies to Java (Maven) packages; packages in other languages are still fetched from their public registries | `false` |

### GitProxy Configuration

GitProxy enables Backline to interact with on-prem git servers that are not accessible from the internet. It runs on the customer's network and communicates with Backline cloud via outbound HTTPS connections. No additional credentials are needed — GitProxy uses the same `accessKey` as the Worker.

| Parameter | Description | Default |
| --- | --- | --- |
| `gitproxy.enabled` | Enable GitProxy component | `true` |
| `gitproxy.replicaCount` | Number of GitProxy replicas | `1` |
| `gitproxy.image.name` | Image name | `prod-gitproxy` |
| `gitproxy.image.tag` | Image tag. Leave empty: the Janitor tracks the newest published build and `helm upgrade` keeps the tag it set. A set tag is applied on each upgrade, not pinned | `""` |
| `gitproxy.image.pullPolicy` | Image pull policy | `IfNotPresent` |
| `gitproxy.resources.requests.cpu` | CPU request | `250m` |
| `gitproxy.resources.requests.memory` | Memory request | `256Mi` |
| `gitproxy.resources.limits.cpu` | CPU limit | `500m` |
| `gitproxy.resources.limits.memory` | Memory limit | `512Mi` |
| `gitproxy.nodeSelector` | Node selector for pod assignment | `{}` |
| `gitproxy.tolerations` | Tolerations for pod assignment | `[]` |
| `gitproxy.affinity` | Affinity rules for pod assignment | `{}` |

GitProxy is enabled by default, and an upgrade with `--reset-then-reuse-values` turns it on unless your values set `gitproxy.enabled=false`. An installation whose git servers are all public (GitHub, GitLab.com, Bitbucket Cloud) may turn it off; Backline's calls to a self-hosted git server then fail with an error that names GitProxy.

**Disabling GitProxy:**

```bash
helm upgrade backline backline-ai/backline \
  --namespace backline \
  --reset-then-reuse-values \
  --set gitproxy.enabled=false
```

On Helm older than 3.14, see [Upgrading](#upgrading).

**Trusting a self-hosted git server's internal CA:**

If your git server's TLS certificate is signed by an internal/corporate CA, supply that CA so Backline trusts it (otherwise connections fail with `x509: certificate signed by unknown authority`). `customCaCert` takes the **base64-encoded PEM** of the CA certificate (or chain) as a single line — generate it from your CA file:

```bash
base64 -w0 ca.pem            # Linux (GNU base64)
# or, portable / macOS:
base64 < ca.pem | tr -d '\n'
```

Then set the value:

```yaml
customCaCert: "LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0t...=="   # base64 of your CA's PEM (or chain)
```

### SeaweedFS Configuration

| Parameter                                     | Description                                                                 | Default                         |
| --------------------------------------------- | --------------------------------------------------------------------------- | ------------------------------- |
| `objectStorage.accessKey`                     | S3 access key (worker + SeaweedFS gateway)                                  | `backline`                      |
| `objectStorage.secretKey`                     | S3 secret key (worker + SeaweedFS gateway). Empty generates a random key on first install that upgrades keep; set it for Argo CD and `helm template` (see [GitOps Deployments](#gitops-deployments)) | `""` (generated)                |
| `objectStorage.operationalRetention`          | How long objects in the `operational` bucket are kept; see [Object Retention](#object-retention) | `""` (`7d`)                     |
| `seaweedfs.enabled`                           | Enable the bundled store (`false` → use your own S3, see [External S3 Storage](#external-s3-storage)) | `true`                          |
| `seaweedfs.fullnameOverride`                  | Name prefix for SeaweedFS resources (used to build its service DNS)         | `seaweedfs`                     |
| `seaweedfs.master.enabled`                    | Run a standalone master (the all-in-one pod provides one)                   | `false`                         |
| `seaweedfs.volume.enabled`                    | Run standalone volume servers (the all-in-one pod provides one)             | `false`                         |
| `seaweedfs.volume.dataDirs[0].maxVolumes`     | Volume-count cap, passed to the pod as `-volume.max`                        | `100`                           |
| `seaweedfs.volume.dataDirs[0].name`           | Unused in all-in-one mode (data comes from `allInOne.data`)                 | `data1`                         |
| `seaweedfs.volume.dataDirs[0].type`           | Unused in all-in-one mode (data comes from `allInOne.data`)                 | `hostPath`                      |
| `seaweedfs.volume.dataDirs[0].hostPathPrefix` | Unused in all-in-one mode (data comes from `allInOne.data`)                 | `/ssd`                          |
| `seaweedfs.filer.enabled`                     | Run a standalone filer (the all-in-one pod provides one)                    | `false`                         |
| `seaweedfs.filer.port`                        | Filer HTTP port (endpoint for the retention hook)                           | `8888`                          |
| `seaweedfs.s3.enabled`                        | Run a standalone S3 gateway (the all-in-one pod provides one)               | `false`                         |
| `seaweedfs.s3.port`                           | S3 API port (exposed on the `seaweedfs-all-in-one` svc)                     | `8333`                          |
| `seaweedfs.allInOne.enabled`                  | Run the single-node all-in-one pod                                          | `true`                          |
| `seaweedfs.allInOne.data.type`                | Volume source for `/data` (`persistentVolumeClaim`, `hostPath`, `emptyDir`) | `persistentVolumeClaim`         |
| `seaweedfs.allInOne.data.size`                | Persistent volume size                                                      | `10Gi`                          |
| `seaweedfs.allInOne.data.storageClass`        | Storage class for the PVC (`""` = cluster default)                          | `""`                            |
| `seaweedfs.allInOne.s3.enabled`               | Expose the S3 gateway on the all-in-one pod                                 | `true`                          |
| `seaweedfs.allInOne.s3.enableAuth`            | Require the `objectStorage` credentials on S3 requests                      | `true`                          |
| `seaweedfs.allInOne.s3.existingConfigSecret`  | Secret holding the S3 identities (`seaweedfs_s3_config`)                    | `seaweedfs-s3-secret`           |
| `seaweedfs.allInOne.resources`                | All-in-one pod resource requests/limits                                     | `100m`/`512Mi` … `500m`/`4Gi`   |
| `seaweedfs.allInOne.podSecurityContext`       | All-in-one pod security context (see [Pod Security](#pod-security))         | UID/GID/fsGroup `1000`          |
| `seaweedfs.allInOne.collectorImage`           | Log sidecar image. Required when `worker.otel.collector.image` is set; use the same mirror image | `""` (default collector image)  |
| `seaweedfs.filer.podSecurityContext`          | Bucket-creation hook pod security context (read even with the filer off)    | UID/GID/fsGroup `1000`          |
| `seaweedfs.podAnnotations`                    | Annotations added to the SeaweedFS pods. See [Pod Annotations](#pod-annotations) | `{}`                       |

SeaweedFS logs are shipped to Backline by a collector sidecar in the all-in-one pod. Overriding `seaweedfs.allInOne.loggingOverrideLevel`, `sidecars`, `extraVolumes` or `extraVolumeMounts` stops them being shipped.


#### Object Retention

Objects written to the `operational` bucket are deleted 7 days later. `static-assets` has
no expiry.

To change the window, set `objectStorage.operationalRetention` to a count of 1-255 followed by
`m`, `h`, `d`, `w`, `M` (month) or `y`, so a year is written `1y` and not `365d`:

```yaml
objectStorage:
  operationalRetention: 30d
```

The bucket names are fixed by the chart. Before 1.6.0 the window was set with `ttl` in
`seaweedfs.allInOne.s3.createBuckets`; a `ttl` set there on `operational` is still honoured
while `operationalRetention` is empty.

The new window applies to objects written after the next `helm upgrade`; objects already
stored keep the expiry they were given when they were written.

`operational` and `static-assets` both hold regenerable data, so either can be emptied
by hand — substitute the bucket name:

```bash
# 1. drop the bucket and everything in it
kubectl exec -n backline deploy/seaweedfs-all-in-one -- \
  sh -c "echo 's3.bucket.delete -name operational' | weed shell"

# 2. re-create it, empty
kubectl exec -n backline deploy/seaweedfs-all-in-one -- \
  sh -c "echo 's3.bucket.create -name operational' | weed shell"
```

The retention window still applies to the re-created bucket.

#### External S3 Storage

Set `seaweedfs.enabled: false` to use AWS S3 or another S3-compatible store instead of the
bundled SeaweedFS. The chart then deploys no object store and gives the Worker no storage
settings, so supply them with `worker.env` and `worker.envFromSecrets`:

| Variable | Purpose | Default |
| --- | --- | --- |
| `AWS_REGION` | Region of the buckets. Required | unset |
| `AWS_OPERATIONAL_BUCKET` | Bucket for job state and results | `operational` |
| `AWS_STATIC_ASSETS_BUCKET` | Bucket for static assets | `static-assets` |
| `AWS_DEV_ENDPOINT` | Endpoint of an S3-compatible store (MinIO, Ceph, ...), addressed path-style. Leave unset for AWS S3 | unset |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | Static credentials, from a Secret referenced in `worker.envFromSecrets` | unset |

Credentials are resolved by the standard AWS SDK chain, so on EKS you can skip the static
keys and grant the `worker` service account access with an EKS Pod Identity association.

```yaml
seaweedfs:
  enabled: false

worker:
  env:
    - name: AWS_REGION
      value: us-east-1
    - name: AWS_OPERATIONAL_BUCKET
      value: acme-backline-operational
    - name: AWS_STATIC_ASSETS_BUCKET
      value: acme-backline-static-assets
    # S3-compatible store only:
    # - name: AWS_DEV_ENDPOINT
    #   value: https://s3.internal.example.com
  envFromSecrets:
    - ref: backline-s3-credentials
```

```bash
kubectl create secret generic backline-s3-credentials -n backline \
  --from-literal=AWS_ACCESS_KEY_ID='<access key>' \
  --from-literal=AWS_SECRET_ACCESS_KEY='<secret key>'
```

Before switching over:

- Create both buckets. The chart does not create them on an external store.
- Grant `s3:GetObject`, `s3:PutObject` and `s3:DeleteObject` on `arn:aws:s3:::<bucket>/*`, and
  `s3:ListBucket` on each bucket so a missing object reads as 404 rather than 403.
- Add a lifecycle rule that expires objects in the operational bucket, 7 days to match the
  bundled store. `objectStorage.operationalRetention` applies only to SeaweedFS.
- Coder and Upgrader Jobs read and write through presigned URLs the Worker issues, so their
  pods must reach the endpoint too.
- An endpoint whose certificate is signed by an internal CA is trusted once that CA is in
  `customCaCert`.

### Pod Security

Every pod the chart deploys, and every job the worker launches, meets the Kubernetes
Pod Security Standards `restricted` profile, so the chart installs under Pod Security
Admission or policy engines such as Kyverno enforcing `restricted`. Jobs rely on a
worker image that fills in the required security context; older worker images launch
jobs that `restricted` rejects.

SeaweedFS runs as its image's `seaweed` user (UID 1000) and relies on `fsGroup` to
own `/data`. On upgrade from an older chart, the kubelet regroups existing root-owned
data to GID 1000 on first start. Volume types that ignore `fsGroup` (many NFS
provisioners) need the data chowned to `1000:1000` once. `allInOne.data.type: hostPath`
is not permitted under `restricted`.

### Pod Annotations

Set pod annotations, such as Istio sidecar settings, in your values. Annotations added by
hand to the live Deployments or pods are not part of the release: a later `helm upgrade` or
pod restart can remove them, and the Coder Jobs the Worker launches never get them.

`podAnnotations` is added to every Backline pod: the Worker, GitProxy, the Janitor, the
chart's setup jobs and the Coder Jobs. SeaweedFS pods come from the SeaweedFS chart, so set
the same annotations under `seaweedfs.podAnnotations` too. A YAML anchor keeps the two in step:

```yaml
podAnnotations: &podAnnotations
  # Traffic to this range bypasses the Istio sidecar
  traffic.sidecar.istio.io/excludeOutboundIPRanges: "10.0.0.0/24"

seaweedfs:
  podAnnotations: *podAnnotations
```

On the command line, escape the dots in the annotation name:

```bash
--set-string 'podAnnotations.traffic\.sidecar\.istio\.io/excludeOutboundIPRanges=10.0.0.0/24'
```

Changing either value restarts the affected pods on the next `helm upgrade`. SeaweedFS stops
before its replacement starts, so object storage is unavailable for a few seconds. The
`checksum/*` annotations the charts set themselves cannot be overridden.

### Resource Profiles

Resource profiles define CPU, memory, and ephemeral-storage allocations for ephemeral jobs (Coder and Dependabot Upgrader).

| Profile   | CPU Request | CPU Limit | Memory Request | Memory Limit | Ephemeral Storage Request |
| --------- | ----------- | --------- | -------------- | ------------ | ------------------------- |
| `small`   | 250m        | 1000m     | 1Gi            | 2Gi          | 10Gi                      |
| `medium`  | 500m        | 2000m     | 4Gi            | 8Gi          | 10Gi                      |
| `large`   | 1000m       | 4000m     | 8Gi            | 16Gi         | 10Gi                      |
| `xlarge`  | 2000m       | 8000m     | 16Gi           | 32Gi         | 10Gi                      |

You can customize these profiles in your values file:

```yaml
resourceProfiles:
  small:
    requests:
      cpu: "250m"
      memory: "1Gi"
      ephemeral-storage: "10Gi"
    limits:
      cpu: "1000m"
      memory: "2Gi"
```

## High Availability Recommendations

The chart defaults are sized for a single-node evaluation install: one Worker replica and one GitProxy replica. The settings below make the deployment survive a node failure, a node drain, and a rolling cluster upgrade.

> **Note:** Backline does not enforce these settings. They are recommendations — apply the ones your cluster topology and availability targets call for.

### Component Availability Model

| Component | Workload | Scales out | Impact while unavailable |
| --------- | -------- | ---------- | ------------------------ |
| **Worker** | Deployment | Yes — `worker.replicaCount` | No new analysis or remediation work is picked up. Pods for already-dispatched Coder Jobs keep running |
| **GitProxy** | Deployment | Yes — `gitproxy.replicaCount` | Git API operations against the on-prem git server stall |
| **Janitor** | CronJob, `concurrencyPolicy: Forbid` | No — singleton by design | Secret rotation pauses: `session-jwt` (3 min) and `dockerconfig` (8 h) go stale, which eventually breaks telemetry export, ECR image pulls, and Coder Job authentication |
| **SeaweedFS** | all-in-one pod | No | Object storage reads/writes fail. The `operational` and `static-assets` buckets hold regenerable cache, so this is a performance loss, not data loss |
| **Coder / Upgrader Jobs** | one Job per task | N/A | Individual task fails; Kubernetes does not retry it (`backoffLimit: 0`, `restartPolicy: Never`) |

### Cluster Prerequisites

- **At least 2 schedulable nodes**, so Worker and GitProxy replicas can sit on different ones.
- **Zone awareness (optional).** To spread replicas across failure domains rather than nodes, set `topologyKey: topology.kubernetes.io/zone` in the affinity rules below, or use `topologySpreadConstraints`.

### Worker and GitProxy

Run at least two replicas of each. Neither component keeps state in the cluster — both make outbound connections to Backline cloud and pull their own work — so replicas need no coordination, leader election, or shared volume.

```yaml
worker:
  replicaCount: 2
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchLabels:
              app: worker
          topologyKey: kubernetes.io/hostname

gitproxy:
  enabled: true
  replicaCount: 2
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchLabels:
              app: gitproxy
          topologyKey: kubernetes.io/hostname
```

Use `requiredDuringSchedulingIgnoredDuringExecution` only when you have at least as many nodes as replicas; otherwise switch to `preferredDuringSchedulingIgnoredDuringExecution` so replicas still schedule on a smaller cluster. To spread across failure domains instead of nodes, set `topologyKey: topology.kubernetes.io/zone`.

Notes on rollouts:

- Both Deployments use the default `RollingUpdate` strategy (25% each way), which at two replicas rounds `maxUnavailable` down to 0 and `maxSurge` up to 1 — the replacement pod becomes ready before the old one is retired. Janitor-driven image updates and `rollout restart` therefore do not create a gap on their own. From four replicas up, `maxUnavailable` becomes 1; pin it to 0 explicitly if you need the same guarantee at that size.
- What a second replica buys you is coverage for the disruptions a rollout cannot schedule around: node failure, node drain, eviction under memory pressure, and liveness-probe restarts.

### Pod Disruption Budgets

The chart does not template PodDisruptionBudgets. Apply your own so a node drain cannot evict every replica at once — the chart labels Worker pods `app: worker` and GitProxy pods `app: gitproxy`:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: worker
  namespace: backline
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: worker
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: gitproxy
  namespace: backline
spec:
  minAvailable: 1
  selector:
    matchLabels:
      app: gitproxy
```

> **Warning:** Add a PDB only after raising `replicaCount` to 2 or more. `minAvailable: 1` against a single replica makes `kubectl drain` hang indefinitely.

### Janitor

The Janitor is deliberately a singleton — `concurrencyPolicy: Forbid` prevents two runs from writing the same secrets. It needs no HA configuration: the CronJob schedules a fresh Job every minute, and a lost node simply moves the next run elsewhere.

What it does need is monitoring. A failing Janitor has no visible effect until the secrets it maintains expire, and then image pulls and Coder Job authentication start failing. A failed Worker or GitProxy image update also fails the Job, so alerting on the last successful run catches stalled image updates too. Alert on that, or on the freshness annotation the Janitor stamps on each secret:

```bash
kubectl get cronjob janitor -n backline -o jsonpath='{.status.lastSuccessfulTime}'
kubectl get secret session-jwt -n backline -o jsonpath='{.metadata.annotations.backline\.ai/updatedAt}'
```

### Complete HA Values Example

Two Workers and two GitProxies, each pair spread across nodes:

```yaml
accessKey: "your-secret-access-key"

worker:
  replicaCount: 2
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchLabels:
              app: worker
          topologyKey: kubernetes.io/hostname

gitproxy:
  enabled: true
  replicaCount: 2
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector:
            matchLabels:
              app: gitproxy
          topologyKey: kubernetes.io/hostname
```

Apply it, then verify the spread and add the PodDisruptionBudgets from [Pod Disruption Budgets](#pod-disruption-budgets):

```bash
helm upgrade --install backline backline-ai/backline -n backline --values ha-values.yaml
```
```bash
# no two replicas of a component on the same node
kubectl get pods -n backline -o wide
```

## Network Policy Recommendations (Egress Whitelist)

If your organization enforces egress network policies (e.g., using Cilium, Calico, or other CNI-based firewalls), the Backline coder pods require outbound access to various external services for package management, source code access, and LLM API connectivity.

> **Note:** Backline does not manage or enforce these egress policies. This section provides recommendations for your network/security team to configure appropriate whitelists.

### DNS Resolution

DNS resolution is **required** for FQDN-based egress rules to function.

| Target | Port | Protocol | Description |
|--------|------|----------|-------------|
| `kube-dns` (kube-system namespace) | 53 | UDP/TCP | Kubernetes internal DNS |

### Backline
All pods need access to the Backline AI SaaS endpoint. Please reach out to your Backline contact person to obtain the list of relevant IPs for your tenant.

With a dedicated address (`baseUrl`), pods connect to that host on port 443, and Backline accepts connections to it only from the IP ranges registered for your tenant, so those ranges must include your cluster's egress IPs.

Besides the Backline address, the installation reaches these Backline-operated and third-party endpoints, all on port 443. Image pulls are made by the nodes' container runtime, so allow those hosts for node egress, not only pod egress.

| Purpose | FQDNs | Used by |
|---------|-------|---------|
| Backline API, workflow polling, LLM access, trace ingest | `app.backline.ai`, or your `baseUrl` host | worker, gitproxy, janitor, analysis pods |
| Backline images (`prod-runner`, `prod-gitproxy`, `prod-coder`) | `314146328431.dkr.ecr.us-east-1.amazonaws.com`, `prod-us-east-1-starport-layer-bucket.s3.us-east-1.amazonaws.com` | nodes; janitor (checks for new builds) |
| Log shipping | `logs.us-east-1.amazonaws.com` | telemetry collector sidecars |
| Metrics shipping | `aps-workspaces.us-east-1.amazonaws.com` | telemetry collector sidecar (worker) |
| Credentials for log and metrics shipping | `sts.us-east-1.amazonaws.com` | telemetry collector sidecars |
| Trace shipping | `xray.us-east-1.amazonaws.com` | telemetry collector sidecars |
| Telemetry collector image | `public.ecr.aws`, `d2glxqk2uabbnd.cloudfront.net` | nodes |
| Dependency-update jobs (`ghcr.io/dependabot/dependabot-updater-*`) | `ghcr.io`, `pkg-containers.githubusercontent.com` | nodes |
| Janitor and SeaweedFS images (Docker Hub, unless `janitor.image.registry` points at a mirror) | `registry-1.docker.io`, `index.docker.io`, `auth.docker.io`, `production.cloudflare.docker.com`, `production.cloudfront.docker.com` | nodes |

### Package Registries

Coder pods need access to package registries to install dependencies during code execution. Whitelist based on the languages your projects use.

#### JavaScript/Node.js (npm, yarn)

| FQDN | Port | Protocol |
|------|------|----------|
| `registry.npmjs.org` | 443 | TCP |
| `registry.yarnpkg.com` | 443 | TCP |
| `raw.githubusercontent.com` | 443 | TCP |
| `nodejs.org` | 443 | TCP |
| `*.nodejs.org` | 443 | TCP |

#### Python (PyPI, Conda)

| FQDN | Port | Protocol |
|------|------|----------|
| `pypi.org` | 443 | TCP |
| `files.pythonhosted.org` | 443 | TCP |
| `conda.anaconda.org` | 443 | TCP |
| `repo.anaconda.com` | 443 | TCP |

#### Java (Maven, Gradle)

| FQDN | Port | Protocol |
|------|------|----------|
| `repo.maven.apache.org` | 443 | TCP |
| `repo1.maven.org` | 443 | TCP |
| `search.maven.org` | 443 | TCP |
| `services.gradle.org` | 443 | TCP |
| `plugins.gradle.org` | 443 | TCP |
| `downloads.gradle.org` | 443 | TCP |

#### Go Modules

| FQDN | Port | Protocol |
|------|------|----------|
| `proxy.golang.org` | 443 | TCP |
| `sum.golang.org` | 443 | TCP |
| `storage.googleapis.com` | 443 | TCP |
| `go.dev` | 443 | TCP |

#### Rust (Cargo/crates.io)

| FQDN | Port | Protocol |
|------|------|----------|
| `crates.io` | 443 | TCP |
| `static.crates.io` | 443 | TCP |
| `index.crates.io` | 443 | TCP |

#### PHP (Composer)

| FQDN | Port | Protocol |
|------|------|----------|
| `repo.packagist.org` | 443 | TCP |
| `packagist.org` | 443 | TCP |

Composer downloads the packages themselves from GitHub, GitLab or Bitbucket, already allowed under [Source Code Managers](#source-code-managers).

### Container Registries

For container image analysis (e.g., via skopeo), whitelist the following registries:

| Registry | FQDNs | Port | Protocol |
|----------|-------|------|----------|
| **Docker Hub** | `docker.io`, `*.docker.io`, `production.cloudflare.docker.com`, `production.cloudfront.docker.com` | 443 | TCP |
| **Google (GCR/Artifact Registry)** | `gcr.io`, `*.gcr.io`, `*.pkg.dev` | 443 | TCP |
| **GitHub Container Registry** | `ghcr.io` | 443 | TCP |
| **Quay.io** | `quay.io` | 443 | TCP |
| **Azure Container Registry** | `*.azurecr.io` | 443 | TCP |

### Source Code Managers

Access to SCM platforms for cloning repositories and fetching code.

| Platform | FQDNs | Ports | Protocol |
|----------|-------|-------|----------|
| **GitHub** | `github.com`, `*.github.com` | 443, 22 | TCP |
| **GitLab** | `gitlab.com`, `*.gitlab.com` | 443, 22 | TCP |
| **Bitbucket** | `bitbucket.org`, `*.bitbucket.org` | 443, 22 | TCP |

> **Note:** Port 22 is required for SSH-based git operations. If your organization uses HTTPS-only, port 443 is sufficient.

### Web Lookups for Research

When Backline researches whether an upgrade changes behavior your code relies on, it reads the package's release notes and documentation. GitHub and the package registries are reached directly, like the rest of the installation. Other documentation sites are reached through Backline's egress proxy, so the cluster needs no route to them. This is on by default; with `worker.researchEgressProxy: false` research reaches those sites over the cluster's own route instead.

| Purpose | FQDN | Port | Used by |
|---------|------|------|---------|
| Egress proxy for research lookups (unless `worker.researchEgressProxy: false`) | `egress.backline.ai` (staging: `staging-egress.backline.ai`) | 443 | analysis pods |
| GitHub, for release notes and its API | `github.com`, `api.github.com`, `*.githubusercontent.com` | 443 | analysis pods |

- Only these lookups use the proxy. Installing dependencies, building and testing stay on your cluster's own network, as do the package registries and source code managers listed in this section, your `proxy.noProxy` hosts and your registry integrations.
- Research reads one page at a time through the proxy, with the installation's session token, through your `proxy.httpsProxy` when one is set.
- The proxy allows only reading (`GET` and `HEAD`) and reaches only sites on Backline's allowlist (the official documentation sites of widely used packages), on port 443, at public addresses. It opens its own encrypted connection to each site, so Backline sees the address of each page research reads; nothing can be posted to a site through it.
- Research's web search runs in Backline as well (`WEB_SEARCH_URL`), so the cluster needs no route to search engines.
- With the setting off, research reads documentation sites over the cluster's own network, and a site it can't reach is reported as not checked.

### LLM API Access

For direct LLM API access (when not using the internal LiteLLM proxy):

| Provider | FQDN | Port | Protocol |
|----------|------|------|----------|
| **Anthropic** | `api.anthropic.com` | 443 | TCP |

### AWS Services

#### AWS ECR (Elastic Container Registry)

If pulling images from AWS ECR, whitelist the following pattern for each region you use:

```
<account-id>.dkr.ecr.<region>.amazonaws.com
```

**Common regions to consider:**

| Region | ECR Endpoint Pattern |
|--------|---------------------|
| us-east-1 | `*.dkr.ecr.us-east-1.amazonaws.com` |
| us-east-2 | `*.dkr.ecr.us-east-2.amazonaws.com` |
| us-west-1 | `*.dkr.ecr.us-west-1.amazonaws.com` |
| us-west-2 | `*.dkr.ecr.us-west-2.amazonaws.com` |
| eu-west-1 | `*.dkr.ecr.eu-west-1.amazonaws.com` |
| eu-west-2 | `*.dkr.ecr.eu-west-2.amazonaws.com` |
| eu-central-1 | `*.dkr.ecr.eu-central-1.amazonaws.com` |
| ap-southeast-1 | `*.dkr.ecr.ap-southeast-1.amazonaws.com` |
| ap-northeast-1 | `*.dkr.ecr.ap-northeast-1.amazonaws.com` |

### Custom/Private Registries

If your organization uses private package registries, add them to your whitelist:

#### JFrog Artifactory

| FQDN | Port | Protocol |
|------|------|----------|
| `*.jfrog.io` | 443 | TCP |

#### Other Private Registries

Add your organization-specific registries as needed:

```yaml
# Example for internal registries
- matchName: "registry.internal.company.com"
- matchName: "nexus.internal.company.com"
- matchName: "artifactory.internal.company.com"
```

### Quick Reference: Minimal Egress Whitelist

For a minimal installation, ensure at least the following are whitelisted:

| Category | Essential FQDNs |
|----------|-----------------|
| **DNS** | kube-dns (internal) |
| **Backline Cloud** | Backline address, Backline images and telemetry (see [Backline](#backline)) |
| **SCM** | Your SCM provider (github.com, gitlab.com, or bitbucket.org) |
| **Package Registries** | Based on your tech stack (see above) |

### Troubleshooting Network Policy Issues

**Symptom:** Coder jobs failing with network timeout errors.

**Solution:**
1. Check if egress policies are blocking required domains
2. Review pod logs for connection refused or timeout errors:

```bash
kubectl logs -n backline job/<coder-job-name>
```

3. Verify DNS resolution is working:

```bash
kubectl run -n backline dns-test --rm -it --image=busybox -- nslookup github.com
```

4. Test connectivity to specific endpoints:

```bash
kubectl run -n backline net-test --rm -it --image=curlimages/curl -- curl -I https://registry.npmjs.org
```

## Secret Management

The chart manages secrets automatically through the Janitor CronJob. Understanding this system is critical for troubleshooting authentication issues.

### Static Secrets

**`accesskey`** - Created during chart installation
- Type: `Opaque`
- Contains: `ACCESS_KEY` for API authentication
- Source: Provided via `accessKey` in values.yaml, or synced from a secret manager via `externalSecrets.accessKey`
- Lifecycle: Created once, not automatically updated

**`custom-ca`** - Created only when a custom CA is configured
- Type: `Opaque`
- Contains: `ca.crt`, the PEM CA bundle mounted into Worker and GitProxy
- Source: Provided via `customCaCert` in values.yaml, or synced from a secret manager via `externalSecrets.customCaCert`

**`seaweedfs-s3-secret`** - Created when the bundled SeaweedFS is enabled
- Type: `Opaque`
- Contains: `accessKey` and `secretKey` used by the Worker, plus `seaweedfs_s3_config`, the identity file the S3 gateway loads
- Source: Provided via `objectStorage.accessKey` / `objectStorage.secretKey` in values.yaml, or synced from a secret manager via `externalSecrets.objectStorage`

All three carry `helm.sh/resource-policy: keep`, so Helm never deletes them. When one of them drops out of the release, because you removed `customCaCert`, disabled the bundled SeaweedFS, or turned off its ExternalSecret without providing an inline value, the Secret object stays in the cluster and has to be removed by hand:

```bash
kubectl delete secret custom-ca -n backline
```

### External Secrets

Each static secret above can be handed to the [External Secrets Operator](https://external-secrets.io) (ESO) instead of being written into `values.yaml`. When `externalSecrets.<secret>.enabled` is `true`, the chart renders an `ExternalSecret` in place of the `Secret`. ESO reads the value from your provider and writes a `Secret` with the name and keys the chart expects.

The chart is provider-agnostic. The ExternalSecrets it renders name only a store and the remote keys; the provider, its endpoint and its authentication live in the `SecretStore`, so the same values work with AWS Secrets Manager, Azure Key Vault, Google Secret Manager, HashiCorp Vault or any other [ESO provider](https://external-secrets.io/latest/provider/aws-secrets-manager/).

**Prerequisites:** ESO installed in the cluster, and a `SecretStore` (in the Backline namespace) or `ClusterSecretStore` authorized against your provider. The chart creates neither. Minimal stores for the common providers, each authenticating with the cluster's workload identity (the provider pages linked above list the other authentication options):

```yaml
# AWS Secrets Manager, via IRSA or EKS Pod Identity
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: backline-secrets
  namespace: backline
spec:
  provider:
    aws:
      service: SecretsManager
      region: us-east-1
---
# Azure Key Vault, via Azure Workload Identity
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: backline-secrets
  namespace: backline
spec:
  provider:
    azurekv:
      authType: WorkloadIdentity
      vaultUrl: https://<vault-name>.vault.azure.net
      serviceAccountRef:
        name: backline-secrets   # ServiceAccount federated with the managed identity
---
# Google Secret Manager, via GKE Workload Identity
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: backline-secrets
  namespace: backline
spec:
  provider:
    gcpsm:
      projectID: <project-id>
      auth:
        workloadIdentity:
          clusterLocation: <region-or-zone>
          clusterName: <cluster-name>
          serviceAccountRef:
            name: backline-secrets   # ServiceAccount bound to a GCP service account
---
# HashiCorp Vault (KV v2), via Kubernetes auth
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: backline-secrets
  namespace: backline
spec:
  provider:
    vault:
      server: https://vault.example.internal
      path: secret
      version: v2
      auth:
        kubernetes:
          mountPath: kubernetes
          role: backline
```

What `remoteRef.key` refers to depends on the provider:

| Provider              | `remoteRef.key`                                            | Notes                                                                                                                                                                  |
| --------------------- | ---------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AWS Secrets Manager   | Secret name or ARN, e.g. `backline/access-key`             | `property` selects one key of a JSON secret                                                                                                                            |
| Azure Key Vault       | Secret name, e.g. `backline-access-key` (or `secret/<name>`) | Names allow letters, digits and hyphens only. `property` selects one key of a JSON secret. Store the CA as a secret holding the PEM text, not as a Key Vault certificate |
| Google Secret Manager | Secret ID, e.g. `backline-access-key`                      | Names allow letters, digits, hyphens and underscores. `version` defaults to `latest`. `property` selects one key of a JSON secret                                     |
| HashiCorp Vault       | Path below the store's mount, e.g. `backline/access-key`   | Set `property` to the field name; without it ESO returns the whole secret as JSON                                                                                      |

Names made of letters, digits and hyphens are accepted by every provider, so the examples below use that form.

| Chart secret         | Enable with                            | Keys ESO must produce                                                   | Inline value it replaces                              |
| -------------------- | -------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------- |
| `accesskey`          | `externalSecrets.accessKey.enabled`    | `ACCESS_KEY`                                                            | `accessKey`                                           |
| `custom-ca`          | `externalSecrets.customCaCert.enabled` | `ca.crt` (PEM)                                                          | `customCaCert`                                        |
| `seaweedfs-s3-secret` | `externalSecrets.objectStorage.enabled` | `accessKey`, `secretKey`. The chart derives `seaweedfs_s3_config` from them | `objectStorage.accessKey`, `objectStorage.secretKey` |

The secrets the Janitor maintains (`session-jwt`, `dockerconfig` and `langfuse-config`; see [Dynamic Secrets](#dynamic-secrets)) are rotated automatically and cannot be sourced externally.

Secrets are independent: enable only the ones you keep in a secret manager and set the rest inline. Example with every secret in one store, whichever provider backs it:

```yaml
externalSecrets:
  secretStoreRef:
    name: backline-secrets
    kind: SecretStore
  accessKey:
    enabled: true
    remoteRef:
      key: backline-access-key        # plain-text secret
  customCaCert:
    enabled: true
    remoteRef:
      key: backline-internal-ca       # PEM bundle, as text
  objectStorage:
    enabled: true
    accessKey:
      remoteRef:
        key: backline-seaweedfs       # JSON secret: {"accessKey": "...", "secretKey": "..."}
        property: accessKey
    secretKey:
      remoteRef:
        key: backline-seaweedfs
        property: secretKey
```

If your provider stores one value per secret, drop `property` and point the two `objectStorage` entries at separate secrets. Secrets may also come from different stores, for example a shared `ClusterSecretStore` by default and a Vault store for the access key only:

```yaml
externalSecrets:
  secretStoreRef:
    name: platform-secrets
    kind: ClusterSecretStore
  accessKey:
    enabled: true
    secretStoreRef:
      name: vault-backline
      kind: SecretStore
    remoteRef:
      key: backline/access-key
      property: value
```

`remoteRef` is passed to ESO unchanged, so any field ESO supports for your provider works (`property`, `version`, `decodingStrategy`, `metadataPolicy`). A secret may also override the refresh interval, for example a CA that is stored base64-encoded and rarely changes:

```yaml
externalSecrets:
  customCaCert:
    enabled: true
    refreshInterval: 24h
    remoteRef:
      key: backline-internal-ca
      decodingStrategy: Base64
```

Notes:

- The provider value for `custom-ca` is the PEM text itself unless you set `decodingStrategy: Base64`. This differs from the inline `customCaCert`, which takes base64.
- Pods read these secrets at start, through environment variables and volume mounts. After you rotate a value in the provider, ESO updates the Secret on its next refresh, but running Worker, GitProxy and SeaweedFS pods keep the old value until restarted, for example with `kubectl rollout restart deployment/worker -n backline`.
- Switching a secret between inline values and ESO, in either direction, is an ordinary `helm upgrade`. The chart-managed Secrets carry `helm.sh/resource-policy: keep` and the ExternalSecrets use `creationPolicy: Orphan`, so the same Secret object is handed over between Helm and ESO without being deleted, and running pods are not disturbed. A secret that did not exist before the switch (for example `custom-ca` on an install without `customCaCert`) is created by ESO a moment after the new pods reference it, so a pod may log `FailedMount` once and then start normally. A consequence of the `keep` policy is that these Secrets also survive `helm uninstall` (see [Uninstall](#uninstall)), and that disabling an ExternalSecret without an inline replacement leaves the synced Secret in place until you delete it (see [Static Secrets](#static-secrets)).
- Operators older than 0.17 do not serve `external-secrets.io/v1`. Set `externalSecrets.apiVersion: external-secrets.io/v1beta1`. ESO 2.x serves only `v1`.

Verify that each ExternalSecret has synced:

```bash
kubectl get externalsecret -n backline
# STATUS should read SecretSynced and READY True. If not, the events explain why:
kubectl describe externalsecret accesskey -n backline
```

Troubleshooting:

- **`SecretSyncedError` with an authentication or connection error:** the store cannot reach, or is not authorized on, the provider. Check `kubectl get secretstore,clustersecretstore -A` and the store's events.
- **`no matches for kind "ExternalSecret"` on install:** ESO is not installed, or it serves a different API version than `externalSecrets.apiVersion`.
- **Worker pod in `CreateContainerConfigError` with `secret "accesskey" not found`:** the ExternalSecret has not synced yet. Pods start once it does; check its status as above.

### Dynamic Secrets

The Janitor CronJob automatically creates and rotates the following secrets:

**`session-jwt`** - JWT token for AWS authentication
- Type: `Opaque`
- Contains: `token` field with JWT from Backline API
- Refresh frequency: Every 3 minutes
- Usage: Used by ADOT collector for AWS service authentication (CloudWatch, X-Ray, AMP)
- Annotation: `backline.ai/updatedAt` tracks last update timestamp (epoch seconds)

**`dockerconfig`** - Docker registry credentials
- Type: `kubernetes.io/dockerconfigjson`
- Contains: ECR authentication credentials
- Refresh frequency: Every 8 hours
- Usage: Allows worker deployment to pull images from private ECR registry

**`langfuse-config`** - Trace export settings
- Type: `Opaque`
- Contains: `LANGFUSE_ENDPOINT`, Backline's trace ingest address on your `baseUrl` host; `LANGFUSE_BASIC_AUTH`, a token Backline signs for your tenant, accepted only by that address; `LANGFUSE_TIMEOUT`
- Refresh frequency: Every 8 hours
- Usage: The ADOT collector sidecars send traces to Backline with it, read when their pod starts. It holds no third-party credentials.
- The chart creates it with placeholder values on first install, so the pods can start before the Janitor fills it.

It also keeps the **`log-stream`** ConfigMap: `LOG_STREAM_NAME`, the tenant ID from the JWT, under which the ADOT collectors ship logs. It is not a setting. Pods do not start until it exists, so no logs ship without it; when it changes, the Janitor restarts the Worker (and GitProxy) so their collectors pick it up. The SeaweedFS pod also waits for it, but the Janitor does not restart that pod when the value changes, so its collector picks up a new value only when the pod next restarts.

### Troubleshooting Secret Issues

**ImagePullBackOff on worker pods:**
- Wait for janitor to create/refresh the `dockerconfig` secret.
- Manually trigger: `kubectl create job -n backline --from=cronjob/janitor janitor-manual`
- Check janitor logs: `kubectl logs -n backline job/janitor-<timestamp>`

**AWS authentication failures in ADOT collector:**
- Verify `session-jwt` secret exists: `kubectl get secret -n backline session-jwt`
- Check JWT expiration and refresh: `kubectl describe secret -n backline session-jwt`
- Ensure `accessKey` is valid

**Manual secret inspection:**
```bash
# Check all secrets
kubectl get secrets -n backline

# View secret annotations and age
kubectl describe secret -n backline session-jwt
kubectl describe secret -n backline dockerconfig

# Force janitor to run immediately
kubectl create job -n backline --from=cronjob/janitor janitor-manual
```

## Configuration Examples

### Minimal Installation

Minimal `values.yaml`:

```yaml
accessKey: "your-secret-key"
```

### Advanced Configuration

Advanced configuration with increased resources:

```yaml
accessKey: "your-secret-key"
namespaceOverride: "backline-prod"

janitor:
  resources:
    requests:
      cpu: "200m"
      memory: "256Mi"
    limits:
      cpu: "500m"
      memory: "512Mi"

worker:
  replicaCount: 2
  resources:
    requests:
      cpu: "1000m"
      memory: "2Gi"
    limits:
      cpu: "4000m"
      memory: "4Gi"

seaweedfs:
  allInOne:
    data:
      size: "50Gi"

resourceProfiles:
  medium:
    requests:
      cpu: "4000m"
      memory: "16Gi"
    limits:
      cpu: "4000m"
      memory: "16Gi"

# Enable GitProxy for on-prem git server connectivity
gitproxy:
  enabled: true
```


## Upgrading

Upgrade an existing release and keep the values you set before. On Helm 3.14 or later:

```bash
helm upgrade backline \
  backline-ai/backline \
  --namespace backline \
  --reset-then-reuse-values
```

`--reset-then-reuse-values` takes the defaults from the new chart version and applies the values you set on the previous release on top of them. Don't use `--reuse-values`: it keeps the values you set, but it also keeps the previous chart version's defaults, so defaults that the new version adds or changes do not apply. The upgrade can then fail to render (for example, 1.6.x to 1.7.x fails with `template: no template "backline.seaweedfsGoMemLimit"`) or render pods with outdated settings. On Helm older than 3.14, which has no `--reset-then-reuse-values`, upgrade with your values file instead (`helm get values backline -n backline > values.yaml`, then `-f values.yaml` as shown below). Leave out `--all`, which would save the old defaults too.

Or with a values file:

```bash
helm upgrade backline \
  backline-ai/backline \
  --namespace backline \
  --values updated-values.yaml
```

### Upgrading to 1.10.0

- Research's documentation lookups now go through Backline's egress proxy by default (`worker.researchEgressProxy: true`). An upgrade with `--reset-then-reuse-values` turns it on unless your values set `worker.researchEgressProxy=false`. Allow outbound HTTPS to `egress.backline.ai` (see [Web Lookups for Research](#web-lookups-for-research)); while it is blocked, research continues without those pages.

### Upgrading to 1.8.0

- GitProxy now runs by default (`gitproxy.enabled: true`): Backline reaches a self-hosted git server (GitLab Self-Managed, Bitbucket Data Center) only through it. An upgrade with `--reset-then-reuse-values` starts it unless your values set `gitproxy.enabled=false`. An installation whose git servers are all public may keep it off.

### Upgrading to 1.7.0

- The bundled SeaweedFS moves from 4.31 to 4.52. The upgrade restarts the SeaweedFS pod once; stored objects are kept, and object storage is unavailable until the new pod is ready.
- Pod annotations are now set with `podAnnotations` and `seaweedfs.podAnnotations` (see [Pod Annotations](#pod-annotations)). Earlier versions removed annotations added by hand to the SeaweedFS pod on every `helm upgrade`; move any such annotations into your values.

### Upgrading to 1.6.0

- `helm install` and `helm upgrade` print a **DEPRECATED VALUES** notice for every removed value your configuration still sets to something other than its old default. Values replayed from old defaults by `--reuse-values` stay silent.
- These values are no longer read; remove them from your values file: `environment`, `worker.service.httpPort`, `gitproxy.service.httpPort`, the `livenessProbe` / `readinessProbe` and `otel.enabled` of `worker` and `gitproxy`, `gitproxy.adapter.*` and `gitproxy.temporal.*`.
- `gitproxy.adapter.skipCertVerification` is gone. If you needed it to get past a TLS-inspecting proxy, supply that proxy's CA with `customCaCert` instead.
- These values are deprecated but still used, so installs that pull through a mirror keep working: `worker.otel.collector.image`, `gitproxy.otel.collector.image` (GitProxy falls back to the Worker's), `janitor.image.name` and `janitor.image.tag`. A future release will stop reading them.
- Existing installs keep their current SeaweedFS secret key; only new installs without `objectStorage.secretKey` get a generated one.
- Buckets are created by the chart's own hook, and the `operational` retention window moves to `objectStorage.operationalRetention`. A `ttl` you set on `operational` in `seaweedfs.allInOne.s3.createBuckets` is still honoured while the new value is empty; the rest of that list is no longer read.
- The Worker and GitProxy pods now roll whenever `helm upgrade` changes a ConfigMap they read, so the first upgrade to 1.6.0 restarts them.
- The tenant ID logs ship under moves from `adapter-config` to the Janitor-owned `log-stream` ConfigMap. Pods started by the upgrade wait (`CreateContainerConfigError`) until the Janitor's next run creates it, within about a minute; the rolling update keeps the existing pods running meanwhile.

### Migrating from MinIO to SeaweedFS

Releases before `1.3.0` bundled **MinIO** as the object store; `1.3.0+` replaces it with **SeaweedFS** (see [SeaweedFS Configuration](#seaweedfs-configuration)). Object data is **not** migrated — the `operational` / `static-assets` buckets hold regenerable cache, so the new store starts cold and repopulates. (To preserve objects, `mc mirror` / `rclone` from the old MinIO endpoint to the new SeaweedFS endpoint while both are reachable.)

For an orderly migration, retire MinIO **before** switching to the SeaweedFS chart so its volume is reclaimed cleanly:

```bash
# 1. On the MinIO-based release: disable MinIO, then remove its PVC
helm upgrade backline backline-ai/backline -n backline --reset-then-reuse-values --set minio.enabled=false
kubectl -n backline delete pvc minio --ignore-not-found
# 2. Upgrade to the SeaweedFS-based chart (1.3.0+)
helm upgrade backline backline-ai/backline -n backline --reset-then-reuse-values
```

If you upgrade in place instead, remove the leftover MinIO PVC afterward:

```bash
kubectl -n backline delete pvc minio --ignore-not-found
```

> **Stuck `Terminating` PV?** If the MinIO PV won't delete, the CSI provisioner that created it is likely no longer installed (e.g. the cluster switched its default StorageClass / EBS CSI driver), so the backing disk isn't reclaimed automatically. Find the disk via the PV's `.spec.csi.volumeHandle`, delete it at the cloud provider (e.g. `aws ec2 delete-volume --volume-id <id>`), then clear the finalizers: `kubectl patch pv <pv> -p '{"metadata":{"finalizers":null}}' --type=merge`.

## GitOps Deployments

The chart is built for Helm running against the cluster, and three of its mechanisms depend on that:

- **Live state at render time.** `lookup` keeps what the Janitor or an earlier install set: the Worker and GitProxy image tags, the generated `objectStorage.secretKey`, and the `langfuse-config` Secret, which is rendered only while it does not exist.
- **Janitor writes to chart objects.** It moves the `worker` and `gitproxy` container images and fills `langfuse-config`. The objects it creates itself (`session-jwt`, `dockerconfig`, the `log-stream` ConfigMap) are not part of the release.
- **Hooks.** Post-install and post-upgrade Jobs create the buckets and sweep retention.

A tool that renders without cluster access sees none of the live values, and a tool that corrects drift undoes the Janitor's changes. Configure your tool as below.

### Flux

Flux's helm-controller runs Helm install and upgrade inside the cluster, so `lookup` and hooks work as they do with the Helm CLI. Leave drift detection off, which is the default. If you enable it, ignore the fields the Janitor owns:

```yaml
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
spec:
  driftDetection:
    mode: enabled
    ignore:
      - paths: ["/spec/template/spec/containers/0/image"]
        target:
          kind: Deployment
          name: worker
      - paths: ["/spec/template/spec/containers/0/image"]
        target:
          kind: Deployment
          name: gitproxy
```

### Argo CD

Argo CD renders charts with `helm template`, so `lookup` returns nothing:

- Set `objectStorage.secretKey` (or source it with `externalSecrets.objectStorage`). Left empty, every render generates a new key.
- Every render carries the bootstrap image tag and placeholder `langfuse-config` values. Ignore those fields, and have syncs respect that, so a sync does not undo the Janitor:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
spec:
  ignoreDifferences:
    - group: apps
      kind: Deployment
      name: worker
      jqPathExpressions:
        - .spec.template.spec.containers[] | select(.name == "worker").image
    - group: apps
      kind: Deployment
      name: gitproxy
      jqPathExpressions:
        - .spec.template.spec.containers[] | select(.name == "gitproxy").image
    - kind: Secret
      name: langfuse-config
      jsonPointers:
        - /data
    # The SeaweedFS subchart regenerates this on every render; SFTP is disabled.
    - kind: Secret
      name: seaweedfs-sftp-secret
      jsonPointers:
        - /data
  syncPolicy:
    syncOptions:
      - RespectIgnoreDifferences=true
```

Argo CD runs the chart's post-install and post-upgrade hooks as PostSync hooks, so the bucket and retention Jobs run after every sync. Both are idempotent.

### helm template

Applying `helm template` output with `kubectl apply` has the Argo CD gaps and more: each apply resets the Janitor's fields, and hooks come out as plain Jobs, which a later apply cannot change because a Job's template is immutable. Prefer the Helm CLI, Flux or Argo CD. If you must render manifests yourself, render against the target cluster so `lookup` sees live state (Helm 3.13+), and set `objectStorage.secretKey`:

```bash
helm template backline backline-ai/backline -n backline -f values.yaml --dry-run=server > backline.yaml
```

## Uninstall

Remove the Helm release:

```bash
helm uninstall backline --namespace backline
```

**Note:** The PersistentVolumeClaim may not be automatically deleted if not created by the chart.

The Secrets `accesskey`, `custom-ca` and `seaweedfs-s3-secret` are kept on uninstall (they are marked `helm.sh/resource-policy: keep` so they can move between Helm and the External Secrets Operator), as are the Janitor-managed `session-jwt`, `dockerconfig` and `langfuse-config` and its `log-stream` ConfigMap. Delete the namespace, or the objects explicitly, to remove them:

```bash
kubectl delete secret -n backline accesskey custom-ca seaweedfs-s3-secret session-jwt dockerconfig langfuse-config --ignore-not-found
kubectl delete configmap -n backline log-stream --ignore-not-found
```

## Troubleshooting

### Worker Pod Not Starting

**Symptom:** Worker pod in `CrashLoopBackOff` or failing health checks.

**Solution:**
- Verify `accessKey` is correct.
- Check worker logs for authentication errors:

```bash
kubectl logs -n backline deployment/worker -c worker
```

### Janitor Job Failing

**Symptom:** Janitor Jobs fail repeatedly, or the Worker or GitProxy stays on an old image.

**Solution:**
- Check the logs of a failed run. Each run retries up to 2 times, each in a new pod, and the last failed Job's pods are kept:

```bash
kubectl get pods -n backline --sort-by=.metadata.creationTimestamp | grep janitor
kubectl logs -n backline <failed-janitor-pod>
```

- Common issues:
  - Invalid `accessKey`: Verify the key is correct
  - Network connectivity: Ensure the janitor can reach the resolved base URL
  - Worker/GitProxy image update failed: the other steps still run, but the Job is marked failed; the `[4/N]` / `[6/N]` log section shows why (e.g. `failed to list tags`)
- Each HTTP call times out after 2 minutes (30s to connect) and each run after 10 minutes, so a hung network call can't block later runs (the CronJob never overlaps runs).

**Updating an image without the Janitor:** set the newest published `<sha>-<ticks>` tag (ask Backline support for it) directly on the Deployment:

```bash
IMAGE=$(kubectl get deploy worker -n backline -o jsonpath='{.spec.template.spec.containers[?(@.name=="worker")].image}')
kubectl set image deployment/worker -n backline worker="${IMAGE%:*}:<sha>-<ticks>"
# GitProxy: the same with deploy/gitproxy and container gitproxy
```

`helm upgrade` keeps this tag as long as `worker.image.tag` / `gitproxy.image.tag` is empty. Use the newest tag: the Janitor only moves forward, so it replaces an older one on its next successful run.

### Image Pull Errors

**Symptom:** `ImagePullBackOff` errors on worker pods.

**Solution:**
- The janitor automatically creates and refreshes the `dockerconfig` secret
- Wait for the janitor to run (default: every minute)
- Manually trigger if needed:

```bash
kubectl create job -n backline --from=cronjob/janitor janitor-manual
```

## Support

For issues, questions, or feature requests, please contact [Backline support](mailto:support@backline.ai).
