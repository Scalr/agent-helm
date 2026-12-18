# agent-job

![Version: 0.6.18](https://img.shields.io/badge/Version-0.6.18-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 1.16.0](https://img.shields.io/badge/AppVersion-1.16.0-informational?style=flat-square)

A Helm chart for deploying the Scalr Agent on a Kubernetes cluster.
It uses a job-based model, where each Scalr Run is isolated
in its own Kubernetes Job.

See the [official documentation](https://docs.scalr.io/docs/agent-pools) for more information about Scalr Agents.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Overview](#overview)
- [Architecture Diagram](#architecture-diagram)
- [Versioning Policy](#versioning-policy)
- [Agent Task Naming](#agent-task-naming)
- [Custom Runner Image](#custom-runner-image)
- [High Availability](#high-availability)
- [Performance Optimization](#performance-optimization)
- [Termination](#termination)
- [HTTP Proxy](#http-proxy)
- [Custom Certificate Authorities](#custom-certificate-authorities)
- [Mutual TLS (mTLS)](#mutual-tls-mtls)
- [Volumes](#volumes)
- [Security](#security)
- [Provider Network Mirrors](#provider-network-mirrors)
- [Network Requirements](#network-requirements)
- [Job History Management](#job-history-management)
- [Metrics and Observability](#metrics-and-observability)
- [RBAC](#rbac)
- [Custom Resource Definitions](#custom-resource-definitions)
- [Planned Changes](#planned-changes)
- [Troubleshooting and Support](#troubleshooting-and-support)
- [Configuration](#configuration)
- [Maintainers](#maintainers)

## Prerequisites

- Kubernetes 1.35+ (both the control plane and all nodes running agent task pods)
- Helm 3.0+
- Optional: [ReadWriteMany](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes) volume for [Cache Volume Persistence](#cache-volume-persistence)

## Installation

To install the chart with the release name `scalr-agent`:

```shell
# Add the Helm repo
helm repo add scalr-agent https://scalr.github.io/agent-helm/
helm repo update

# Install or upgrade the chart
helm upgrade --install scalr-agent scalr-agent/agent-job \
  --set agent.token="<agent-pool-token>"
```

## Overview

The `agent-job` Helm chart deploys a [Scalr Agent](https://docs.scalr.io/docs/agent-pools) that uses a job-based architecture to execute IaC tasks in Kubernetes.

The chart consists of two Kubernetes resources: **[agent](#agent)** and **[agent task](#agent-task)**.

### Agent

The agent is a [Kubernetes Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/), deployed by default as a single replica consisting of one container:

- **controller**: The Scalr Agent process in controller mode, based on the `scalr/agent` image.

The agent controller is responsible for polling incoming tasks from Scalr and launching them as isolated Kubernetes Jobs.

See [agent deployment template](https://github.com/Scalr/agent-helm/blob/master/charts/agent-job/templates/agent.yaml).

### Agent Task

Each agent task is a [Kubernetes Job](https://kubernetes.io/docs/concepts/workloads/controllers/job/) created by the agent controller. It consists of two isolated containers:

- **runner**: The environment where the run (Terraform/OpenTofu operations, OPA policies, shell hooks, etc.) is executed, based on the [scalr/runner](https://hub.docker.com/r/scalr/runner) image.
- **worker**: The Scalr Agent process in worker mode, that supervises task execution, using the [scalr/agent](https://hub.docker.com/r/scalr/agent) image.

The task template is defined via a [Custom Resource Definition](#custom-resource-definitions)(CRD). The agent **controller** uses this resource to create Jobs from a template fully managed by this Helm chart. The controller may patch the Job definition to inject dynamic resources, such as labels and annotations with resource IDs (run ID, workspace ID, etc.).

The runner and worker containers share a single disk volume, allowing the worker to provision the configuration version, providers, and software binaries required by the runner container.

The number of agent task Jobs depends on the active workload that the Scalr platform delegates to the agent pool to which the agent is connected.

See [agent task Job CRD template](https://github.com/Scalr/agent-helm/blob/master/charts/agent-job/templates/task.yaml).

### Pros

- Cost-efficient for bursty workloads — e.g., deployments with high number of Runs during short periods and low activity otherwise, as resources allocated on demand for each Scalr Run.
- High multi-tenant isolation, as each Scalr Run always has its own newly provisioned environment.
- Better observability, as each Scalr Run is tied to its own unique Pod.

### Cons

- Requires access to the Kubernetes API to launch new Pods.
- Requires a ReadWriteMany Persistent Volume configuration for provider/binary caching. This type of volume is generally vendor-specific and not widely available across all cloud providers.

## Architecture Diagram

<p align="center">
  <img src="assets/deploy-diagram.drawio.svg" />
</p>

## Versioning Policy

This chart deploys the [Scalr Agent](https://docs.scalr.io/docs/agent-pools) using the [`scalr/agent`](https://hub.docker.com/r/scalr/agent) image. The agent supports multiple runtimes beyond Kubernetes and is versioned independently from this chart.

Each new agent release triggers a new chart release with an updated `appVersion`. By default the chart deploys the matching agent image: `agent.image.tag` is empty and falls back to `.Chart.AppVersion`. Upgrade the agent by upgrading the chart to a release that ships the agent version you want.

The two changelogs cover different scopes:

- [Scalr Agent changelog](https://docs.scalr.io/docs/changelog) — application-level changes and new Scalr platform functionality
- [CHANGELOG.md](CHANGELOG.md) — chart-level changes: Kubernetes resources, values, and defaults

> [!WARNING]
> Setting `agent.image.tag` to an agent version other than the chart's `appVersion` is not recommended. Each chart release is tested and coordinated with a specific agent version, and mismatched combinations may include breaking changes between the application and the chart's Kubernetes resources.

## Agent Task Naming

When the agent controller spawns a Kubernetes Job for a Scalr Run, the Job is named using the pattern:

```shell
<basename>-<run-id>-<stage>
```

Where:

- **basename**: Configurable prefix derived from the chart's fullname (defaults to `scalr-agent`). Override with `task.job.basename`.
- **run-id**: Unique identifier assigned by the Scalr platform (e.g., `run-v0p500fu3s9ban8s8`).
- **stage**: The execution stage (e.g., `plan`, `apply`, `policy`, etc).

If the final Job name after concatenation exceeds 63 characters (the Kubernetes Job name limit), the basename prefix will be omitted.

Examples:

| Release Name | `task.job.basename` | Resulting Job Name |
|--------------|---------------------|-------------------|
| scalr-agent | (empty) | scalr-agent-run-abcd1234-plan |
| prod-agent | (empty) | prod-agent-run-abcd1234-apply |
| scalr-agent | my-jobs | my-jobs-run-abcd1234-policy |
| scalr-agent | my-extra-long-....-basename | run-abcd1234-policy |

To customize the basename:

```shell
helm upgrade --install scalr-agent scalr-agent/agent-job \
  --set task.job.basename="custom-prefix"
```

## Custom Runner Image

The chart uses the [`scalr/runner`](https://hub.docker.com/r/scalr/runner) image by default to provision run environments ([source](https://github.com/Scalr/runner)). This is the image that hosts Terraform/OpenTofu, OPA policies, and shell hooks. You can override `task.runner.image.*` to point at a custom runner image.

A custom runner image **must**:

- Include a user with UID/GID `1000`. By default, Scalr images include a `scalr` user with `1000:1000`.
- Include `/bin/sh` and `curl`.
- Include glibc 2.32 or later.

For OpenTofu/Terraform operations, it is recommended to also include `git` and `ssh`, which the CLI may use when downloading modules from remote Git servers.

Example override:

```shell
helm upgrade --install scalr-agent scalr-charts/agent-job \
  --set agent.token="<agent-token>" \
  --set task.runner.image.repository="registry.example.com/custom-runner" \
  --set task.runner.image.tag="v1.2.3"
```

Alternatively, install run-time tooling on demand via Workspace hooks. This avoids rebuilding the image but adds latency to every run.

## High Availability

This section describes strategies for hardening the deployment for high availability (HA).

### Separate Controllers and Task Pods

It is recommended to run agent controller pods and task job pods on separate node pools. This prevents resource-intensive run workloads from competing with controllers for CPU and memory, which could delay run scheduling or cause controller eviction. It also allows upgrading or resizing the task node pool without interrupting the controllers that schedule incoming runs.

Use `agent.nodeSelector` and `task.nodeSelector` to pin each to its own node pool. The `role` key below is an arbitrary custom label — apply it to your nodes first (`kubectl label nodes <node> role=main`), or substitute a built-in cloud label such as `eks.amazonaws.com/nodegroup`, `cloud.google.com/gke-nodepool`, or `agentpool`.

```yaml
agent:
  nodeSelector:
    role: main
task:
  nodeSelector:
    role: scalr-agent-runs
```

With task pods on a dedicated node pool, you can also scale that pool down to zero during periods of inactivity and let the cluster autoscaler provision nodes on demand when runs arrive. For clean scale-to-zero, taint the task nodes (`kubectl taint nodes <node> dedicated=scalr-agent-runs:NoSchedule`) and add a matching toleration under `task.tolerations`, so unrelated workloads can't land there and pin the nodes:

```yaml
task:
  nodeSelector:
    role: scalr-agent-runs
  tolerations:
    - key: dedicated
      operator: Equal
      value: scalr-agent-runs
      effect: NoSchedule
```

### Multiple Controller Replicas

By default the chart runs a single controller replica (`agent.replicaCount: 1`). Increasing the replica count distributes the run scheduling load and ensures the agent pool remains available during voluntary disruptions such as node upgrades or pod restarts.

```shell
helm upgrade --install scalr-agent scalr-agent/agent-job \
  --set agent.replicaCount=2
```

When `agent.replicaCount > 1`, the chart automatically creates a `PodDisruptionBudget` (controlled by `agent.podDisruptionBudget`) that keeps at least one controller available during voluntary disruptions.

For zone-level resilience inside a single cluster, combine `replicaCount` with `agent.topologySpreadConstraints` so replicas land in different availability zones (and on different nodes within a zone). This is the recommended single-cluster HA configuration:

```yaml
agent:
  replicaCount: 2
  topologySpreadConstraints:
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: ScheduleAnyway
      labelSelector:
        matchLabels:
          app.kubernetes.io/name: agent-job
    - maxSkew: 1
      topologyKey: kubernetes.io/hostname
      whenUnsatisfiable: ScheduleAnyway
      labelSelector:
        matchLabels:
          app.kubernetes.io/name: agent-job
```

`whenUnsatisfiable` controls what happens when the spread constraint cannot be satisfied:

- `ScheduleAnyway` - soft guarantee, pods will co-locate on a single zone/node if no better option exists
- `DoNotSchedule` - hard guarantee, pods stay Pending until the spread can be satisfied

Use `whenUnsatisfiable: DoNotSchedule` if you require strict spread (pods stay `Pending` rather than co-locating).

### Multi-Cluster HA

For high availability within a single cluster, prefer the single-release configuration above (`replicaCount` + `topologySpreadConstraints` + the auto-created PDB). Running multiple Helm releases inside the same cluster duplicates operational surface (values, rollouts, PVCs, metrics) without buying isolation that a dedicated node pool with taints doesn't already provide.

For multi-cluster or multi-region resilience, install `agent-job` once per cluster against the same Scalr agent pool. Each release carries its own token, PVCs, and upgrade cadence; the Scalr agent pool sees them as additional controllers and load-balances scheduling across all of them. A cluster-level failure or maintenance window then takes out at most one slice of capacity.

## Performance Optimization

The following additional configurations are recommended to optimize Scalr Run startup time and overall chart performance.

### Optimize Run Startup Time

This chart uses Jobs to launch Scalr Runs, so fast Job launch is critical for low Scalr Run startup latency. Common bottlenecks that may introduce latency include slow image pull times on cold nodes. To optimize this, you can:

- Use image copies in an OCI-compatible registry mirror (Google Container Registry, Amazon Elastic Container Registry, Azure Container Registry, and similar) located in the same region as your node pool. This enables faster pull times and reduces the risk of hitting Docker Hub rate limits.
- Enable [Image Streaming](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/image-streaming) (GKE only) to improve Job launch time.
- [Build](#custom-runner-image) and use a smaller runner image tailored to your requirements. The default `task.runner.image` includes a wide variety of tools, including cloud CLIs (GCE, AWS, Azure), scripting language interpreters, and more, which makes it a relatively large image and may negatively impact image pull times.
- Use a [DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/) to preemptively cache all images used in this chart (`scalr/agent`, `scalr/runner`) on clusters with a fixed number of nodes.
- Use [buffer pods](docs/buffer-pods.md) on clusters with autoscaling enabled - buffer pods keep nodes warm to eliminate cluster autoscaler cold-start delays and pre-cache images at the same time.

You can configure [OTLP monitoring](#metrics-and-observability) and use the [scalr_agent.core.kubernetes_job_startup_latency_seconds](https://docs.scalr.io/docs/metrics#scalr_agentcorekubernetes_job_startup_latency_seconds) metric to track run startup time. You may observe spikes during node scaling, but good average values range from 3 to 5 seconds.

### Use Persistent Cache

A major performance bottleneck in any IaC pipeline is the time spent re-downloading binaries, providers, and modules during each run. To optimize this, we recommend enabling [Cache Directory Persistence](#cache-volume-persistence).

## Termination

Both the controller (long-lived service) and worker (short-lived, one per run) agents maintain a registration and liveness indicator within the Scalr Agent Pool throughout their entire runtime. When an agent stops, it deregisters itself from the Scalr platform as part of its shutdown procedure after receiving a SIGTERM signal.

Because agents may be managing an active run stage, it is important to allow them to terminate gracefully rather than being abruptly stopped with SIGKILL, which would leave no opportunity to perform a graceful shutdown of the underlying OpenTofu/Terraform workload or push a status update to the Scalr platform, and can lead to undefined behavior — ranging from degraded performance and Scalr Run processing delays to agent capacity issues, stuck runs, or even OpenTofu/Terraform state loss.

### Pod Eviction

To reduce the risk of Pod eviction for active Scalr agents, the default configuration applies the following annotations for common autoscalers such as Cluster Autoscaler, GKE Autopilot, and Karpenter:

```yaml
cluster-autoscaler.kubernetes.io/safe-to-evict: "false"
karpenter.sh/do-not-evict: "true"
karpenter.sh/do-not-disrupt: "true"
autopilot.gke.io/priority: "high"
```

Monitor node resource pressure and eviction events to ensure stable operation.

### Scalr Run Out-of-Memory Termination

The runner container executes Scalr Run workloads and processes end-user IaC configuration and code, resulting in highly variable memory utilization and an elevated risk of exceeding the memory limit and triggering an OOM kill.

When a runner container exceeds its memory limit, Kubernetes sends SIGKILL directly to the process with no opportunity to clean up. For OpenTofu/Terraform workloads, this can result in state loss or corruption if the process is killed before it can push state.

To address this, the Scalr agent monitors memory usage inside the runner container and sends SIGTERM before the hard limit is reached, giving OpenTofu/Terraform time to push state and exit cleanly.

The agent uses a two-tier memory limit model:

- **Warn threshold** (`task.runner.memoryWarnPercent`, default 90% of soft limit) — when exceeded, a warning is logged to the run console after the run completes, indicating the workload is approaching its memory limit.
- **Soft limit** (`task.runner.memorySoftLimitPercent`, default 80% of hard limit) — when exceeded, the agent sends SIGTERM to the workload. OpenTofu/Terraform handles SIGTERM gracefully by pushing state before exiting. The headroom between the soft and hard limits gives the process time to complete the state push.
- **Hard limit** (`task.runner.resources.limits.memory`) — enforced by Kubernetes. If the process does not exit after SIGTERM and memory continues to grow, the container is killed with SIGKILL.

The gap between the soft limit and the hard limit is the memory budget available for the state push after SIGTERM is sent. OOM termination is not precise and may fail during sudden memory spikes, so sufficient headroom is important to handle the race between graceful termination and the Kubernetes hard kill.

- Setting `task.runner.memorySoftLimitPercent` too high (e.g., 95%) leaves little headroom — if memory continues to grow after SIGTERM, the process may be killed before the state push completes.
- Setting `task.runner.memorySoftLimitPercent` too low (e.g., 50%) may cause premature termination of workloads that would otherwise have completed successfully.

The default of 80% is a reasonable balance for most workloads. If you are experiencing state loss during OOM events, consider lowering this value or increasing `task.runner.resources.limits.memory`.

> [!NOTE]
> `task.runner.memorySoftLimitPercent` and `task.runner.memoryWarnPercent` have no effect when `task.runner.resources.limits.memory` is not set.

## HTTP Proxy

Configure HTTP proxy settings for external connectivity:

```yaml
global:
  proxy:
    enabled: true
    httpProxy: "http://proxy.example.com:8080"
    httpsProxy: "http://proxy.example.com:8080"
    noProxy: "localhost,127.0.0.1,.svc,.cluster.local,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,169.254.169.254"
```

The `noProxy` setting should include Kubernetes internal domains to avoid routing cluster traffic through the proxy.

**NetworkPolicy and proxy port**

When `task.allowMetadataService` is false (the default), the chart creates a NetworkPolicy for task pods that allows DNS (port 53) and egress to the internet while blocking the VM metadata service. That policy does not allow egress to arbitrary ports (such as a proxy). If you use an HTTP proxy (e.g. on port 3128 or 8080), task pods must be allowed to reach it.

Create a **separate** NetworkPolicy that allows egress from task pods to the proxy (by port and, if you want, by pod or namespace selector). Do not edit the policy created by the chart. Chart upgrades or redeploys can overwrite that policy; keeping proxy egress in your own policy keeps it under your control and avoids it being reverted.

## Custom Certificate Authorities

If your environment uses custom or self-signed certificates, you can configure the CA bundle used by the agent for TLS validation. This configuration sets the **primary CA bundle** for all agent HTTPS connections (to Scalr API, VCS providers, provider registries, etc.).

> [!IMPORTANT]
> This replaces the system default CA certificates. If you need to trust both custom CAs and public CAs, include the complete certificate chain with both your custom certificates and standard root CAs in the bundle.

You can provide the CA bundle in two ways:

**Option 1: Inline CA bundle**

```yaml
global:
  tls:
    caBundle: |
      -----BEGIN CERTIFICATE-----
      MIIDXTCCAkWgAwIBAgIJAKZ...
      -----END CERTIFICATE-----
      -----BEGIN CERTIFICATE-----
      MIIEFzCCAv+gAwIBAgIUDiCT...
      -----END CERTIFICATE-----
```

**Option 2: Reference existing secret**

```yaml
global:
  tls:
    caBundleSecret:
      name: "my-ca-bundle"
      key: "ca-bundle.crt"
```

To create the secret:

```shell
kubectl create secret generic my-ca-bundle \
  --from-file=ca-bundle.crt=/path/to/your/ca-bundle.crt \
  -n scalr-agent
```

If both `caBundleSecret.name` and `caBundle` are set, `caBundleSecret` takes precedence.

## Mutual TLS (mTLS)

> [!IMPORTANT]
> mTLS is an upcoming Enterprise feature.
> See the [Scalr mTLS documentation](https://docs.scalr.io/docs/mtls) for details.

Mutual TLS (mTLS) adds transport-layer identity verification on top of the existing JWT authentication. With standard TLS only the server is verified; mTLS requires the agent to also present a client certificate during the TLS handshake, proving to Scalr that the request originates from a legitimate agent host. This means a stolen JWT alone is no longer sufficient — the attacker also needs the pool private key, which stays on operator-managed infrastructure. This is separate from the [Custom Certificate Authorities](#custom-certificate-authorities) configuration, which controls CA trust for outbound connections.

The bootstrap certificate and private key are mounted read-only at `/etc/scalr-agent/ssl/` and mapped to `SCALR_AGENT_TLS_CERT_FILE` and `SCALR_AGENT_TLS_KEY_FILE`. The configuration applies to the controller and worker containers; the runner container is not affected.

To obtain an mTLS certificate, generate an EC P-256 private key and CSR (Certificate Signing Request):

```shell
openssl ecparam -genkey -name prime256v1 -noout -out scalr-agent.key
openssl req -new -key scalr-agent.key -out scalr-agent.csr -subj "/CN=agent-pool"
```

Then submit the CSR via the Agent Pool UI when registering a new agent, or via the **Certificates** tab on the Agent Pool page. Scalr signs the CSR and returns a certificate. The private key never leaves the operator host.

Once you have both the private key and the signed certificate, configure the chart using one of the following options:

**Option 1: Reference existing secret**

Works with both `kubernetes.io/tls` and `Opaque` secret types. A `kubernetes.io/tls` secret uses `tls.crt` and `tls.key` keys by default:

```yaml
global:
  tls:
    clientCertSecret:
      name: "scalr-agent-mtls"
```

To create the secret:

```shell
kubectl create secret tls scalr-agent-mtls \
  --cert=/path/to/scalr-agent.crt \
  --key=/path/to/scalr-agent.key \
  -n scalr-agent
```

For an Opaque secret with non-standard keys, specify the key names:

```yaml
global:
  tls:
    clientCertSecret:
      name: "my-mtls-secret"
      certKey: "client.crt"
      keyKey: "client.key"
```

**Option 2: Inline PEM values from files**

```shell
helm upgrade --install scalr-agent scalr-agent/agent-job \
  --set-file global.tls.clientCert=/path/to/scalr-agent.crt \
  --set-file global.tls.clientKey=/path/to/scalr-agent.key
```

Or in a values file:

```yaml
global:
  tls:
    clientCert: |
      -----BEGIN CERTIFICATE-----
      MIIDXTCCAkWgAwIBAgIJAKZ...
      -----END CERTIFICATE-----
    clientKey: |
      -----BEGIN EC PRIVATE KEY-----
      MHQCAQEEIIr...
      -----END EC PRIVATE KEY-----
```

If both `clientCertSecret.name` and `clientCert`/`clientKey` are set, `clientCertSecret` takes precedence.

## Volumes

Two volumes are always attached to run Pods:

- **Data Volume**

  The data volume stores temporary workspace data needed for processing a run, including run metadata and source code.

  The default configuration uses ephemeral `emptyDir` storage with a 4GB limit.

  The volume is mounted at `agent.dataDir`, which must be readable, writable, and executable.

- **Cache Volume**

  The cache volume stores software binaries, OpenTofu/Terraform providers and modules. This volume is mounted to both the worker (full access) and runner (read-only access to some directories) containers.

  The default configuration uses ephemeral `emptyDir` storage with a 1GB limit. By default, this is used only for the software binaries cache (since it is the default location for these tools), and the OpenTofu/Terraform provider cache is disabled by default.

  The volume is mounted at `agent.cacheDir`, which must be readable, writable, and executable.

### Cache Volume Persistence

It's recommended to enable persistent storage with `ReadWriteMany` access mode or per-node disk to share the cache across all task pods. This significantly improves performance by avoiding repeated downloads (saves 1-5 minutes per task).

Benefits of persistent cache:

- Faster task execution (no provider/modules/binaries re-downloads)
- Reduced network bandwidth usage
- Better fault tolerance during module/provider registry outages

When enabling a persistent cache directory, it is recommended to also enable provider cache (`providerCache.enabled=true`) and module cache (`moduleCache.enabled=true`). Otherwise, only software binaries (Terraform/OpenTofu/OPA/Infracost/etc.) will be cached.

Learn more about [Provider Cache](https://docs.scalr.io/docs/providers-cache) and [Module Cache](https://docs.scalr.io/docs/modules-cache).

**Configuration Example with PVC**:

```yaml
persistence:
  cache:
    enabled: true
    persistentVolumeClaim:
      # Use existing PVC
      claimName: "my-cache-pvc"
      # Or create new PVC (omit claimName)
      storageClassName: "nfs-client"
      storage: 40Gi
      accessMode: ReadWriteMany
agent:
  providerCache:
    enabled: true
    sizeLimit: 20Gi # soft-limit
```

> [!NOTE]
> RWX PersistentVolumes are network-based storage (NFS, Filestore, EFS, and similar). Their IO capacity is shared by every task pod mounting the volume, so under high run concurrency — or on volume tiers with low provisioned IOPS/throughput — the disk itself can become the bottleneck, slowing down every run in the pool. It is important to monitor the volume's IOPS, throughput, and read latency, and alert before it saturates. See [All Runs Are Uniformly Slow](#all-runs-are-uniformly-slow) for the symptoms of a saturated cache volume.

**Configuration Example with hostPath**:

Alternatively, for workloads where a shared network volume becomes the bottleneck, the cache can be backed by a node-local disk (local SSD) via `persistence.cache.hostPath` — a local disk is faster than any network volume, at the cost of a per-node cache scope. With `persistence.cache.enabled` and `hostPath.path` set, task pods mount the cache from the node path, taking precedence over `persistentVolumeClaim`, while the controller keeps an ephemeral cache volume. The node path must be prepared (made writable by the agent user) by a cluster-wide node-preparation DaemonSet — see the [hostPath guide](docs/cache-persistence-hostpath.md).

```yaml
persistence:
  cache:
    enabled: true
    hostPath:
      # Setting the path selects the hostPath backend. Use a subdirectory of a
      # node-local disk mount — see the hostPath guide for per-platform paths.
      path: /mnt/disks/ssd0/scalr-agent-cache
agent:
  providerCache:
    enabled: true
    sizeLimit: 20Gi # soft-limit, per node
```

If configured correctly, you should see confirmation in the Scalr Run console that plugins are being used from cache:

```shell
Initializing modules...
Initialized 8 modules in 4.12s (8 used from cache)
Initializing plugins...
Initialized 20 plugins in 6.09s (20 used from cache)
```

See detailed guides:

- [GKE Filestore](docs/cache-persistence-filestore.md) (shared RWX cache)
- [Amazon EFS](docs/cache-persistence-efs.md) (shared RWX cache)
- [Node-local disk / hostPath](docs/cache-persistence-hostpath.md) (per-node cache)

### Data Volume Persistence

Each task pod gets its own `emptyDir` by default. Sharing a data PVC with `persistence.data.enabled=true` is deprecated.
Back up any data you need before disabling this option. Helm removes the PVC if the chart created it.

## Security

This section describes the security model of the chart, covering how the agent authenticates with the Scalr platform, how run workloads are isolated, and how access to cloud credentials is controlled.

### Authentication and Authorization

The agent authenticates with the Scalr platform using a token hierarchy with progressively narrower scopes — each token is a JWT and carries only the permissions required for its specific role:

1. Agent Pool Token — a long-lived token configured via the `agent.token` Helm value (passed to agent services as `SCALR_AGENT_TOKEN`). It identifies the agent to the Scalr platform and is used only during initial registration and startup.
2. Agent Session Token — a token generated by the Scalr platform when the agent connects to the pool, valid only for that specific agent session. Used to acquire new tasks from the agent pool and for VCS relay communication. Exists only for the lifetime of the agent session.
3. Agent Task Token — a token generated by the Scalr platform during task acquisition for the agent worker, valid only for that specific task execution. Used for task-specific API calls, downloading the configuration version, and streaming logs. Scoped to the run's workspace. Exists only for the lifetime of the task.
4. Scalr Run Token — a token generated by the Scalr platform during task acquisition for the runner container, valid only for that specific task execution. Passed to the run environment as the `SCALR_TOKEN` environment variable for the OpenTofu/Terraform remote state backend. Scoped to the minimum permissions required for a run: `workspaces:read`, `workspaces:lock`, `module-versions:read`, `state-versions:read`, and `state-versions:create` within the context of the run's workspace. Exists only for the lifetime of the task.

All API calls authenticate via `Authorization: Bearer <token>` headers. All tokens are passed to containers via Kubernetes Secrets and mounted as environment variables — they are never embedded in plaintext in Pod specs, ConfigMaps, or chart values.

Communication with the Scalr platform uses HTTPS exclusively, making all traffic transparent for proxying and monitoring by agent operators. All connections are outbound — the Scalr platform never initiates inbound connections to the agent, and the agent never exposes any TCP ports.

In addition to regular HTTP API calls, the agent establishes an outbound connection to the Scalr relay service (`relay.<scalr-url>`) — an HTTP long-polling channel used for Scalr-to-agent messaging. The Scalr platform pushes messages about available tasks and cancellation signals through this relay.

If an Agent Pool Token is revoked (e.g. from the Scalr Agent Pool tokens page), subsequent API calls return `401`, which causes the agents using it to shut down.

### Multi-tenant Isolation

This chart provides strong isolation for multi-tenant environments by deploying each run in a separate container with restricted filesystem access.

The agent worker process and the run environment process (where OpenTofu/Terraform is executed) are separated into different containers and communicate via a minimalistic IPC mechanism.
The run environment process has no filesystem access except to its own data directory, ensuring runs cannot interfere with each other or access shared system resources.

### Runner Security Context

Runner pods inherit their Linux user, group, seccomp, and capability settings from `task.runner.securityContext`. The defaults run the container as the non-root UID/GID `1000`, drop all Linux capabilities, and enforce a read-only root filesystem.

The default is strict and compatible with Terraform/OpenTofu workloads, and it’s generally not recommended to change it. However, it can be useful to disable `readOnlyRootFilesystem` and switch the user to root if you need to install packages via package managers like `apt-get` or `dnf` from Workspace hooks.

### Access to VM Metadata Service

> [!WARNING]
> This feature has known [limitations](#limitations). Verify that it is effective for your setup before relying on it.

The chart includes an `task.allowMetadataService` configuration option to control task pod access to the VM metadata service at `169.254.169.254`, used by AWS, GCP, and Azure to expose instance metadata and credentials.

By default, the chart creates a [NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/) for task pods that blocks egress traffic to `169.254.169.254/32` and to the GKE metadata server at `169.254.169.252/32`. All other outbound traffic is allowed. Controller pods are not affected.

To disable this policy and allow access to the VM metadata service, set:

```shell
$~ helm upgrade ... \
    --set task.allowMetadataService=true
```

#### Limitations

This feature relies on egress NetworkPolicy enforcement, which requires a compatible [CNI plugin](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/network-policy#plugins). Effectiveness may vary depending on how your cloud provider implements the Instance Metadata Service (IMDS).

Ensure your cluster uses a CNI plugin that supports egress NetworkPolicies. Tested configurations:

| Cluster   | CNI / network setup                                                                 | IMDS blocked |
|-----------|--------------------------------------------------------------------------------------|:------------:|
| AWS EKS   | Amazon VPC CNI (data plane) + Calico for network policy only (tigera-operator with `cni.type: AmazonVPC`) | ✅ |
| GKE       | Dataplane V1 (Calico)                                                               | ❌ |
| GKE       | [Dataplane V2](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/dataplane-v2) (Cilium/eBPF) | ✅ with the node subnet in `task.networkPolicy.excludedCIDRs`, see [GKE Dataplane V2](#gke-dataplane-v2) |
| Azure AKS | Azure CNI (network plugin) + Cilium (network data-plane)                          | ✅ |

**Note (EKS):** Pod networking is provided by Amazon VPC CNI. Calico is used only as the network policy engine (no Calico data plane); the VPC CNI is patched so Calico can enforce policy (e.g. `ANNOTATE_POD_IP=true` on the aws-node DaemonSet)

#### GKE Dataplane V2

On GKE with Workload Identity Federation, the GKE metadata server runs on every node and serves the pod's Google credentials on `169.254.169.252:988`. Cilium treats that address as the node itself. Any allowed CIDR that contains the node IP also allows `169.254.169.252`, so the default policy does not block it.

Add the subnet of your cluster nodes to `task.networkPolicy.excludedCIDRs`:

```yaml
task:
  networkPolicy:
    excludedCIDRs:
      - 10.0.0.0/24 # the node subnet of the cluster
```

Task pods then cannot reach any node IP, including NodePort and hostNetwork services. To check the block, run a pod with the task pod labels and request `http://169.254.169.252:988/computeMetadata/v1/instance/service-accounts/default/token` with the `Metadata-Flavor: Google` header. The request must time out.

### DNS Egress on Cilium

The NetworkPolicy allows DNS (port 53) to the peers in `task.networkPolicy.dnsEgressTo`. The default, `namespaceSelector: {}`, matches every pod in the cluster.

Cilium stores allowed peers in a per-pod policy map with a default limit of 16384 entries. Each pod identity the DNS rule matches takes two entries, one per protocol, on every task pod. In clusters with more than about 8000 Cilium identities, the map overflows, the agent logs `Failed to add PolicyMap key ... no space left on device`, and task pods can lose DNS. This applies to GKE Dataplane V2 and other Cilium clusters.

Restrict the rule to the cluster DNS pods. Include `node-local-dns` when NodeLocal DNSCache is enabled:

```yaml
task:
  networkPolicy:
    dnsEgressTo:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: kube-system
        podSelector:
          matchExpressions:
            - key: k8s-app
              operator: In
              values: [kube-dns, node-local-dns]
```

Check the labels of your DNS pods first. Some distributions, such as OpenShift, run DNS in another namespace or with other labels.

## Provider Network Mirrors

The agent can install OpenTofu/Terraform providers from [provider network mirrors](https://opentofu.org/docs/internals/provider-network-mirror-protocol/) instead of the origin registries, for example when runs execute in a network without access to the public registries. When caching providers from the dependency lockfile, the agent downloads them from the mirrors in the configured order and falls back to the origin registry itself. During `init`, OpenTofu/Terraform consults the mirrors and falls back to the origin registry only when a mirror returns a clean 404 for a provider it does not serve. Static GCS/S3 bucket mirrors return 403 for missing objects, so they must replicate every provider matched by their `include` patterns. Requires Terraform >= 0.15 and is not supported for Terragrunt runs.

```yaml
agent:
  providerNetworkMirrors:
    - url: https://mirror.example.com/
      include:
        - registry.terraform.io/*/*
        - registry.opentofu.org/*/*
```

`include` limits a mirror to matching provider source addresses (`hostname/namespace/type`, where `*` matches a whole segment) and defaults to all providers. An optional `token` adds a bearer credential for the mirror. The token is rendered into the pod spec as a plain environment variable value:

```yaml
agent:
  providerNetworkMirrors:
    - url: https://private-mirror.example.com/
      token: "<bearer-token>"
```

## Network Requirements

The agent requires outbound HTTPS access to the following endpoints:

| Hostname                              | Port | Purpose                                                                                                                                                              |
| ------------------------------------- | ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| scalr.io                              | 443  | Polling for new tasks, posting status updates and logs, downloading IaC configuration versions, private modules, and software binary releases |
| docker.io, docker.com, cloudfront.net | 443  | Pulling the [scalr/agent](https://hub.docker.com/r/scalr/agent) and [scalr/runner](https://hub.docker.com/r/scalr/runner) images                                    |
| registry.opentofu.org                 | 443  | Downloading public providers and modules from the OpenTofu Registry                                                                                                  |
| registry.terraform.io                 | 443  | Downloading public providers and modules from the Terraform Registry                                                                                                 |

Ensure the agent can also reach any services required by your OpenTofu/Terraform configurations or hook scripts, such as cloud provider APIs, VCS providers, or custom software distribution endpoints.

If you use custom module or provider registries, or Docker registry mirrors, additional network access rules may be required.

## Job History Management

Kubernetes automatically removes Jobs after `task.job.ttlSecondsAfterFinished` seconds (default: 60). Increase this value for debugging or to preserve job history longer, or decrease it to optimize cluster resource usage.

## Metrics and Observability

The agent can be configured to send telemetry data, including both trace spans and metrics, using [OpenTelemetry](https://opentelemetry.io/).

OpenTelemetry is an extensible, open-source telemetry protocol and platform that enables the Scalr Agent to remain vendor-neutral while producing telemetry data for a wide range of platforms.

The agent emits OTLP over gRPC (default port `4317`) to an [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) that you deploy. The Collector receives the telemetry and forwards it to your observability backend (Datadog, Grafana Cloud, Prometheus + Tempo, etc.) — neither the controller nor the workers push to backends directly.

The endpoint is a `host:port` reachable from both the controller Pod and the task worker Pods, where `host` is the DNS name (or IP) of your Collector — not a fixed value. Common forms:

- `<collector-service>:4317` — Kubernetes Service in the same namespace (e.g. `my-otel-collector:4317`).
- `<collector-service>.<namespace>.svc.cluster.local:4317` — Service in a different namespace (e.g. `otel-collector.observability.svc.cluster.local:4317`).
- An external or vendor gateway hostname (e.g. `otel.example.com:4317`).

Enable telemetry for both the agent controller deployment and the agent worker jobs by configuring an OpenTelemetry collector endpoint:

```yaml
otel:
  enabled: true
  endpoint: "<otel-collector-host>:4317"  # gRPC endpoint
  metricsEnabled: true
  tracesEnabled: false  # Optional: enable distributed tracing
```

See [all configuration options](#configuration).

Learn more about [available metrics](https://docs.scalr.io/docs/metrics).

### Verify

Once telemetry is configured, the agent controller and agent worker emit a confirmation log event at startup:

```json
{
  "event": "OpenTelemetry metrics enabled",
  "level": "info",
  "logger_name": "tacoagent.telemetry",
  "timestamp": "2026-05-11 11:21:58.470827",
  "kubernetes_mode": "worker",
  "otlp_endpoint": "<your-otel-endpoint>:4317",
  "attrs": {
    "service.name": "agent",
    "service.version": "1.0.0",
    "deployment.environment.name": "",
    "kube_namespace": "system-agent",
    "kube_component": "worker",
    "app": "scalr.io"
  }
}
```

If the agent cannot push metrics to the collector, you will see OpenTelemetry warnings and errors in the logs:

```json
{
  "event": "Failed to export metrics to <your-otel-endpoint>:4317, error code: StatusCode.INTERNAL",
  "level": "error",
  "logger_name": "opentelemetry.exporter.otlp.proto.grpc.exporter",
  "timestamp": "2026-05-11 10:32:12.292258"
}
```

If you see this:

- Ensure the collector endpoint is reachable from both the controller Pod and task worker Pods.
- Ensure the collector is healthy and accepting OTLP gRPC traffic.
- Ensure no NetworkPolicy, service mesh, or egress firewall is blocking traffic between the agent and the collector.
- If using TLS or a vendor gateway, ensure credentials and any required headers are correctly set.

Verify both the agent controller (persistent Deployment) and the agent worker (started per run as a Kubernetes Job).

### Resource Attributes Autodiscovery

When running in Kubernetes, the agent automatically discovers and enriches OTLP resource attributes
from pod labels and annotations mounted via the Downward API.

#### Scalr Tag Autodiscovery

The following pod labels are mapped to OTLP resource attributes:

| Label | Default | OTLP Attribute |
|---|---|---|
| `infra.scalr.io/app` | — | `app` |
| `infra.scalr.io/env` | — | `deployment.environment.name` |
| `infra.scalr.io/service` | `scalr-agent` | `service.name` |

#### Datadog Tag Autodiscovery

The agent supports [Datadog Tag Autodiscovery](https://docs.datadoghq.com/containers/kubernetes/tag/?tab=datadogoperator#tag-autodiscovery) via the `ad.datadoghq.com/tags` pod annotation. Tags defined in this annotation are parsed as a JSON object and merged into the OTLP resource attributes.

Example:

```yaml
annotations:
  ad.datadoghq.com/tags: '{"env":"production","team":"backend"}'
```

When the annotation is present on task pods, it is automatically extended with account and workspace context:

```yaml
annotations:
  ad.datadoghq.com/tags: '{"env":"production","team":"backend","account_name":"mainiacp","account_id":"acc-svrcncgh453bi8g","workspace_name":"main","workspace_id":"ws-v0p5qsps90tv7tvuc"}'
```

### Sentry Error Tracking

To enable error reporting to [Sentry](https://sentry.io/), configure the DSN for both the agent controller and task pods:

```yaml
agent:
  sentryDsn: "https://<key>@<org>.ingest.sentry.io/<project>"
```

Leave `sentryDsn` empty (the default) to disable Sentry integration.

## RBAC

By default the chart provisions:

- **ServiceAccount** used by the controller and task pods
- **Role/RoleBinding** with namespaced access to manage pods/jobs and related resources needed for task execution
- **ClusterRole/ClusterRoleBinding** granting read access to `AgentTaskTemplate` resources (`agenttasktemplates.scalr.io`)

Set `rbac.create=false` to bring your own ServiceAccount/Rules, or adjust permissions with `rbac.rules` and `rbac.clusterRules`.

## Custom Resource Definitions

This chart bundles the `agenttasktemplates.scalr.io` CRD and installs or upgrades it automatically via Helm. The CRD defines the job template that the controller uses to create task pods.

Installing the CRD requires cluster-admin permissions or a role with `customresourcedefinitions` create/update at cluster scope. The identity running `helm install` must have these permissions.

Verify installation:

```shell
kubectl get crd agenttasktemplates.scalr.io
```

## Planned Changes

This section outlines planned architecture changes that may be relevant for long-term chart maintenance.

### Update Minimum Requirements to Kubernetes 1.36 Once GA

Update the minimum required Kubernetes version to 1.36, which includes the stable [ImageVolume](https://kubernetes.io/docs/tasks/configure-pod-container/image-volumes/) feature and containerd 2.2+ with [subPath](https://github.com/containerd/containerd/pull/11578) support for ImageVolume.
In Kubernetes 1.35 (current minimal required version), ImageVolume is in Beta status but enabled by default, and we consider it ready for limited usage.
This chart relies on ImageVolume to provision application components via OCI registry and plans to use this feature more heavily in the future.

## Troubleshooting and Support

### CRD Installation Fails: Insufficient Permissions

If `helm install` fails with an error like:

```
Error: failed to install CRD crds/agenttasktemplate.yaml: 1 error occurred:
    * customresourcedefinitions.apiextensions.k8s.io is forbidden: User "..." cannot create resource
      "customresourcedefinitions" in API group "apiextensions.k8s.io" at the cluster scope
```

The identity running `helm install` does not have cluster-admin permissions. This chart installs the [CRD](#custom-resource-definitions) on first install, which requires cluster-scoped `customresourcedefinitions` create/update access.

**Fix:** Run `helm install` with a cluster-admin account (or an IAM role/user bound to `cluster-admin`). On EKS, this typically means using the IAM entity that created the cluster or one explicitly granted access via `aws-auth` / EKS access entries:

```shell
# Verify the current identity has sufficient permissions
kubectl auth can-i create customresourcedefinitions --all-namespaces
```

If the output is `yes`, proceed with the install. If `no`, switch to a cluster-admin context before running `helm install`.

### Task Pod Fails with StartError: "/usr/bin/runner/exec-loop: no such file or directory"

Agent task pods fail to start with:

```
Error: failed to create containerd task: failed to create shim task: OCI runtime create failed: runc create failed: unable to start container process: error during container init: exec: "/usr/bin/runner/exec-loop": stat /usr/bin/runner/exec-loop: no such file or directory
```

The runner binaries are delivered to task pods through the Kubernetes [ImageVolume](https://kubernetes.io/docs/tasks/configure-pod-container/image-volumes/) feature, which requires Kubernetes 1.35+ (see [Prerequisites](#prerequisites)). On older clusters, or when the `ImageVolume` feature gate is disabled, the volume is mounted empty and the runner container cannot find its entrypoint.

> [!IMPORTANT]
> The 1.35+ requirement applies to **both the control plane and every node** that runs agent task pods — the ImageVolume mount is performed by the kubelet on the node. Cloud provider UIs typically show the control plane version, while node pools are upgraded separately and often lag behind: a cluster reported as 1.35 may still run 1.34 nodes, which produces exactly this error.

**Fix:** Upgrade the cluster — including all node pools — to Kubernetes 1.35 or later. Check both the control plane and node versions:

```shell
# Control plane version
kubectl version

# Node (kubelet) versions and container runtimes
kubectl get nodes -o wide
```

### All Runs Are Uniformly Slow

A distinctive performance pattern: every operation in every run takes longer than usual — plan, apply, provider initialization, hooks — and the slowness is roughly linear across all of them. This usually points to a node-level resource bottleneck rather than a problem in any particular run:

- **Node CPU saturation.** Monitor CPU utilization on the nodes running task pods. When run concurrency pushes nodes near 100% CPU, every container on the node slows down proportionally. Watch for CPU throttling as well if task containers have CPU limits set.
- **Network-attached disk saturation.** If the cache volume is a network-based PVC (NFS, Filestore, EFS), monitor its IOPS, throughput, and read latency. A saturated cache volume slows every run in the pool at once — provider initialization is IO-heavy, and all task pods share the same volume capacity.

To confirm the cache volume is the culprit, compare performance with the network disk detached: temporarily disable the persistent cache (`persistence.cache.enabled=false`, falling back to ephemeral `emptyDir`) and re-run the same workload. If runs speed up significantly, the volume's IO capacity is the bottleneck — consider a higher-throughput volume tier or a node-local disk cache (see [Cache Volume Persistence](#cache-volume-persistence)).

### Debug Logging

If you encounter internal system errors or unexpected behavior, enable debug logs:

```shell
helm upgrade scalr-agent scalr-agent-helm/agent-job \
  --reuse-values \
  --set agent.debug="1"
```

Then collect logs ([see below](#collecting-logs)) and open a support request at [Scalr Support Center](https://scalr-labs.atlassian.net/servicedesk/customer/portal/31) and attach them to your support ticket.

### Collecting Logs

When inspecting logs, you'll need both the agent log (from the `scalr-agent-*` deployment pod) and the task log (from an `scalr-agent-run-*` job pod). Job pods are available for 60 seconds after completion by default. You may want to increase this time window using `task.job.ttlSecondsAfterFinished` to allow more time for log collection.

Use `kubectl logs` to retrieve logs from the `scalr-agent-*` pods:

```shell
kubectl logs -n <namespace> <task-pod-name> --all-containers
```

### Getting Support

For issues not covered above, or if you need additional assistance, open a support ticket at [Scalr Support Center](https://scalr-labs.atlassian.net/servicedesk/customer/portal/31).
For errors, see the detailed steps at https://docs.scalr.io/docs/troubleshooting#creating-a-support-ticket on how to gather the right information to speed up issue resolution.

## Requirements

Kubernetes: `>=1.35.0-0`

## Configuration

The chart is configured through the Helm values listed below — set them with `--set key=value` or a custom values YAML file. Each value has a sensible default for a standard deployment.

The Scalr Agent process itself reads its configuration from `SCALR_AGENT_*` environment variables, described in the [Scalr Agent configuration reference](https://docs.scalr.io/docs/configuration). This chart translates the relevant Helm values into those variables for you.

Where a value controls one of these agent variables, its description carries an "Exports" note that links the reference (where the variable is documented). The note is informational only — always configure the agent through the Helm values, not by setting the agent variables yourself.

The chart exposes `agent.extraEnv` (and the per-container `agent.controller.extraEnv` / `task.worker.extraEnv` / `task.runner.extraEnv`), which can extend the environment variables passed to the containers.

> [!WARNING]
> `agent.extraEnv` is meant only for exceptional cases and should not be used as the main configuration mechanism for the agent.
> Setting `SCALR_AGENT_*` variables by hand bypasses related chart logic (a dedicated value often does more — e.g., the cache persistence options are coupled with volume provisioning).
> Additionally, overriding existing variables may lead to non-deterministic behavior when resolving duplicate environment entries and may break Helm upgrades.
> If a setting has no dedicated Helm value, open an issue.

### Agent

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| agent.affinity | object | <pre>{}</pre> | Node affinity for the controller pod. |
| agent.annotations | object | <pre>{}</pre> | Additional annotations for the Deployment (workload object). |
| agent.binaryCache.sizeLimit | string | `"5Gi"` | Binary cache (OpenTofu, Terraform, Terragrunt, OPA, Checkov) soft size limit. The agent garbage-collects the local binary cache, evicting least-recently-used binaries once the cache exceeds this limit. The limit is soft: a binary in use by an active run is never evicted. Must be tuned according to cache directory size. <br>Exports `SCALR_AGENT_BINARY_CACHE_SIZE_LIMIT_MB`. |
| agent.binaryCache.thresholdDays | int | `10` | Number of days a binary may remain unused before it is removed from the cache. <br>Exports `SCALR_AGENT_BINARY_CACHE_THRESHOLD_DAYS`. |
| agent.cacheDir | string | `"/var/lib/scalr-agent/cache"` | Cache directory where the agent stores provider binaries, plugin cache, and metadata. This directory must be readable, writable, and executable. <br>Exports [`SCALR_AGENT_CACHE_DIR`](https://docs.scalr.io/docs/configuration#scalr_agent_cache_dir). |
| agent.controller | object | <pre>{<br>&nbsp;&nbsp;"args":&nbsp;[],<br>&nbsp;&nbsp;"command":&nbsp;[],<br>&nbsp;&nbsp;"extraEnv":&nbsp;[],<br>&nbsp;&nbsp;"extraEnvFrom":&nbsp;[],<br>&nbsp;&nbsp;"securityContext":&nbsp;{}<br>}</pre> | Controller-specific configuration. |
| agent.controller.args | list | <pre>[]</pre> | Override the controller container arguments. Leave empty to use the image's default (recommended). WARNING: same caveats as `command` above — overriding may break the controller or affect performance negatively. |
| agent.controller.command | list | <pre>[]</pre> | Override the controller container entrypoint. Leave empty to use the image's default ENTRYPOINT/CMD (recommended). WARNING: only set this if you know exactly what you are doing. Overriding the entrypoint bypasses the image's tuned startup and may break the controller or degrade its performance. The image ships the correct command; keep this empty in normal operation. |
| agent.controller.extraEnv | list | <pre>[]</pre> | Additional environment variables for the controller container only. Meant only for rare workarounds — do not use it to configure the agent (see the warning above the values table). |
| agent.controller.extraEnvFrom | list | <pre>[]</pre> | Additional environment variable sources for the controller container. |
| agent.controller.securityContext | object | <pre>{}</pre> | Default security context for agent controller container. |
| agent.dataDir | string | `"/var/lib/scalr-agent/data"` | Data directory where the agent stores workspace data (configuration versions, modules, and providers). This directory must be readable, writable, and executable. <br>Exports [`SCALR_AGENT_DATA_DIR`](https://docs.scalr.io/docs/configuration#scalr_agent_data_dir). |
| agent.debug | string | `"0"` | Activates debug logging output. <br>Exports [`SCALR_AGENT_DEBUG`](https://docs.scalr.io/docs/configuration#scalr_agent_debug). |
| agent.extraEnv | object | <pre>{}</pre> | Additional environment variables for agent controller and worker containers. Meant only for rare workarounds — do not use it to configure the agent (see the warning above the values table). |
| agent.image | object | <pre>{<br>&nbsp;&nbsp;"pullPolicy":&nbsp;"IfNotPresent",<br>&nbsp;&nbsp;"repository":&nbsp;"scalr/agent",<br>&nbsp;&nbsp;"tag":&nbsp;""<br>}</pre> | Agent image configuration (used by both controller and worker containers). |
| agent.image.pullPolicy | string | `"IfNotPresent"` | Image pull policy. |
| agent.image.repository | string | `"scalr/agent"` | Docker repository for the Scalr Agent image. |
| agent.image.tag | string | `""` | Image tag. Defaults to the chart appVersion if not specified. |
| agent.labels | object | <pre>{}</pre> | Additional labels for the Deployment (workload object). |
| agent.logFormat | string | `"json"` | The log formatter. Options: plain, dev or json. Defaults to json. <br>Exports [`SCALR_AGENT_LOG_FORMAT`](https://docs.scalr.io/docs/configuration#scalr_agent_log_format). |
| agent.moduleCache.concurrency | int | `10` | Maximum number of threads used for module cache operations (initialization and caching). This value is global for the Scalr service and applies across all concurrent runs. Increasing it will increase resource consumption and may improve module cache speed, but the effect depends on individual setups. <br>Exports [`SCALR_AGENT_MODULE_CACHE_CONCURRENCY`](https://docs.scalr.io/docs/configuration#scalr_agent_module_cache_concurrency). |
| agent.moduleCache.enabled | bool | `false` | Enable module caching. Disabled by default since the default configuration uses an ephemeral volume for the cache directory. <br>Exports [`SCALR_AGENT_MODULE_CACHE_ENABLED`](https://docs.scalr.io/docs/configuration#scalr_agent_module_cache_enabled). |
| agent.moduleCache.sizeLimit | string | `"40Gi"` | Module cache soft limit. Must be tuned according to cache directory size. <br>Exports [`SCALR_AGENT_MODULE_CACHE_SIZE_LIMIT_MB`](https://docs.scalr.io/docs/configuration#scalr_agent_module_cache_size_limit_mb). |
| agent.nodeSelector | object | <pre>{}</pre> | Node selector for assigning the controller pod to specific nodes. Example: `--set agent.nodeSelector."node-type"="agent-controller"` |
| agent.podAnnotations | object | <pre>{}</pre> | Controller-specific pod annotations (merged with global.podAnnotations, overrides duplicate keys). |
| agent.podDisruptionBudget | object | <pre>{<br>&nbsp;&nbsp;"enabled":&nbsp;true,<br>&nbsp;&nbsp;"maxUnavailable":&nbsp;null,<br>&nbsp;&nbsp;"minAvailable":&nbsp;1<br>}</pre> | PodDisruptionBudget configuration for controller high availability. Only applied when replicaCount > 1. Ensures minimum availability during voluntary disruptions. |
| agent.podDisruptionBudget.enabled | bool | `true` | Enable PodDisruptionBudget for the controller. |
| agent.podDisruptionBudget.maxUnavailable | string | `nil` | Maximum number of controller pods that can be unavailable. Either minAvailable or maxUnavailable must be set, not both. |
| agent.podDisruptionBudget.minAvailable | int | `1` | Minimum number of controller pods that must be available. Either minAvailable or maxUnavailable must be set, not both. |
| agent.podLabels | object | <pre>{}</pre> | Controller-specific pod labels (merged with global.podLabels, overrides duplicate keys). |
| agent.podSecurityContext | object | <pre>{}</pre> | Controller-specific pod security context (merged with global.podSecurityContext, overrides duplicate keys). |
| agent.providerCache.concurrency | int | `10` | Maximum number of threads used for provider installations. This value is global for the Scalr service and applies across all concurrent runs. Increasing it will increase resource consumption and may improve provider installation speed, but the effect depends on individual setups. <br>Exports [`SCALR_AGENT_PROVIDER_CACHE_CONCURRENCY`](https://docs.scalr.io/docs/configuration#scalr_agent_provider_cache_concurrency). |
| agent.providerCache.dropKernelPages | bool | `true` | Drop Linux kernel page cache entries for the OpenTofu/Terraform provider cache directory. This frees cached filesystem pages while keeping all provider files in place. <br>Exports [`SCALR_AGENT_PROVIDER_CACHE_DROP_KERNEL_PAGES`](https://docs.scalr.io/docs/configuration#scalr_agent_provider_cache_drop_kernel_pages). |
| agent.providerCache.enabled | bool | `false` | Enable provider caching. Disabled by default since the default configuration uses an ephemeral volume for the cache directory. <br>Exports [`SCALR_AGENT_PROVIDER_CACHE_ENABLED`](https://docs.scalr.io/docs/configuration#scalr_agent_provider_cache_enabled). |
| agent.providerCache.sizeLimit | string | `"40Gi"` | Provider cache soft limit. Must be tuned according to cache directory size. <br>Exports [`SCALR_AGENT_PROVIDER_CACHE_SIZE_LIMIT_MB`](https://docs.scalr.io/docs/configuration#scalr_agent_provider_cache_size_limit_mb). |
| agent.providerNetworkMirrors | list | <pre>[]</pre> | OpenTofu/Terraform provider network mirrors, as a list of mirror objects. Each entry has a required `url`, an optional `token` bearer credential, and an optional `include` list of provider source address patterns (`hostname/namespace/type`, `*` matches a whole segment; defaults to all providers). Note: a `token` set here is rendered into the pod spec as a plain env value. <br>Exports [`SCALR_AGENT_PROVIDER_NETWORK_MIRRORS`](https://docs.scalr.io/docs/configuration#scalr_agent_provider_network_mirrors). |
| agent.replicaCount | int | `1` | Number of agent controller replicas. |
| agent.resources | object | <pre>{<br>&nbsp;&nbsp;"requests":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"cpu":&nbsp;"100m",<br>&nbsp;&nbsp;&nbsp;&nbsp;"memory":&nbsp;"256Mi"<br>&nbsp;&nbsp;}<br>}</pre> | Resource requests and limits for the agent controller container. |
| agent.sentryDsn | string | `""` | Sentry DSN for error reporting integration. Leave empty to disable. <br>Exports [`SCALR_AGENT_SENTRY_DSN`](https://docs.scalr.io/docs/configuration#scalr_agent_sentry_dsn). |
| agent.terminationGracePeriodSeconds | int | `180` | Grace period in seconds before forcibly terminating the controller container. Sets the controller worker shutdown timeout in seconds for graceful SIGTERM shutdown before SIGKILL. <br>Exports [`SCALR_AGENT_WORKER_GRACE_SHUTDOWN_TIMEOUT`](https://docs.scalr.io/docs/configuration#scalr_agent_worker_grace_shutdown_timeout). |
| agent.token | string | `""` | The agent pool token for accessing the Scalr API. <br>Exports [`SCALR_AGENT_TOKEN`](https://docs.scalr.io/docs/configuration#scalr_agent_token). |
| agent.tokenExistingSecret | object | <pre>{<br>&nbsp;&nbsp;"key":&nbsp;"token",<br>&nbsp;&nbsp;"name":&nbsp;""<br>}</pre> | Pre-existing Kubernetes secret for the Scalr Agent token. |
| agent.tokenExistingSecret.key | string | `"token"` | Key within the secret that holds the token value. |
| agent.tokenExistingSecret.name | string | `""` | Name of the secret containing the token. |
| agent.tolerations | list | <pre>[]</pre> | Node tolerations for the controller pod. Expects input structure as per specification <https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.27/#toleration-v1-core>. Example: `--set agent.tolerations[0].key=dedicated,agent.tolerations[0].operator=Equal,agent.tolerations[0].value=agent-controller,agent.tolerations[0].effect=NoSchedule` |
| agent.topologySpreadConstraints | object | <pre>{}</pre> | Topology spread constraints for the controller pod. |
| agent.url | string | `""` | The Scalr API endpoint the agent connects to. For agent pool tokens generated after Scalr 8.162.0 this value is optional. <br>Exports [`SCALR_URL`](https://docs.scalr.io/docs/configuration#scalr_url). |

### Global

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| global.annotations | object | <pre>{}</pre> | Global annotations applied to all chart resources (metadata.annotations). |
| global.imageNamespace | string |  | Global image namespace/organization override for all images. Replaces the namespace in repositories (e.g., "myorg" changes "scalr/runner" to "myorg/runner"). Combined: registry="gcr.io/project" + namespace="myorg" + repo="scalr/runner" → "gcr.io/project/myorg/runner:tag" Leave empty to preserve original namespace. |
| global.imagePullSecrets | list | <pre>[]</pre> | Global image pull secrets for private registries. |
| global.imageRegistry | string |  | Global Docker registry override for all images. Prepended to image repositories. Example: "us-central1-docker.pkg.dev/myorg/images" Leave empty to use default Docker Hub. |
| global.labels | object | <pre>{}</pre> | Global labels applied to all chart resources (metadata.labels), including pods. |
| global.podAnnotations | object | <pre>{}</pre> | Global pod annotations applied to all pods. |
| global.podLabels | object | <pre>{}</pre> | Global pod labels applied to all pods. |
| global.podSecurityContext | object | <pre>{<br>&nbsp;&nbsp;"fsGroup":&nbsp;1000,<br>&nbsp;&nbsp;"fsGroupChangePolicy":&nbsp;"OnRootMismatch",<br>&nbsp;&nbsp;"runAsGroup":&nbsp;1000,<br>&nbsp;&nbsp;"runAsNonRoot":&nbsp;true,<br>&nbsp;&nbsp;"runAsUser":&nbsp;1000,<br>&nbsp;&nbsp;"seLinuxOptions":&nbsp;{},<br>&nbsp;&nbsp;"seccompProfile":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"type":&nbsp;"RuntimeDefault"<br>&nbsp;&nbsp;},<br>&nbsp;&nbsp;"supplementalGroups":&nbsp;[],<br>&nbsp;&nbsp;"sysctls":&nbsp;[]<br>}</pre> | Security context applied to all pods. |
| global.podSecurityContext.fsGroup | int | `1000` | File system group for volume ownership. |
| global.podSecurityContext.fsGroupChangePolicy | string | `"OnRootMismatch"` | File system group change policy. |
| global.podSecurityContext.runAsGroup | int | `1000` | Group ID for all containers in the pod. |
| global.podSecurityContext.runAsNonRoot | bool | `true` | Run pod as non-root for security. |
| global.podSecurityContext.runAsUser | int | `1000` | User ID for all containers in the pod. |
| global.podSecurityContext.seLinuxOptions | object | <pre>{}</pre> | SELinux options for the pod. |
| global.podSecurityContext.seccompProfile | object | <pre>{<br>&nbsp;&nbsp;"type":&nbsp;"RuntimeDefault"<br>}</pre> | Seccomp profile for enhanced security. |
| global.podSecurityContext.supplementalGroups | list | <pre>[]</pre> | Supplemental groups for the containers. |
| global.podSecurityContext.sysctls | list | <pre>[]</pre> | Sysctls for the pod. |

### Global.Proxy

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| global.proxy | object | <pre>{<br>&nbsp;&nbsp;"enabled":&nbsp;false,<br>&nbsp;&nbsp;"httpProxy":&nbsp;"",<br>&nbsp;&nbsp;"httpsProxy":&nbsp;"",<br>&nbsp;&nbsp;"noProxy":&nbsp;""<br>}</pre> | HTTP proxy configuration for external connectivity. |
| global.proxy.enabled | bool | `false` | Enable injection of HTTP(S) proxy settings into all agent pods. |
| global.proxy.httpProxy | string | `""` | HTTP proxy URL applied to all agent containers. Example: "http://proxy.example.com:8080" <br>Exports [`HTTP_PROXY`](https://docs.scalr.io/docs/configuration#http-proxy). |
| global.proxy.httpsProxy | string | `""` | HTTPS proxy URL applied to all agent containers. Example: "http://proxy.example.com:8080" <br>Exports [`HTTPS_PROXY`](https://docs.scalr.io/docs/configuration#http-proxy). |
| global.proxy.noProxy | string | `""` | Comma-separated list of addresses bypassing proxy routing. Recommended to include Kubernetes internal domains to avoid routing cluster traffic through the proxy. Example: "localhost,127.0.0.1,.svc,.cluster.local,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16" <br>Exports [`NO_PROXY`](https://docs.scalr.io/docs/configuration#http-proxy). |

### Global.TLS

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| global.tls | object | <pre>{<br>&nbsp;&nbsp;"caBundle":&nbsp;"",<br>&nbsp;&nbsp;"caBundleSecret":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"key":&nbsp;"ca-bundle.crt",<br>&nbsp;&nbsp;&nbsp;&nbsp;"name":&nbsp;""<br>&nbsp;&nbsp;},<br>&nbsp;&nbsp;"clientCert":&nbsp;"",<br>&nbsp;&nbsp;"clientCertSecret":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"certKey":&nbsp;"tls.crt",<br>&nbsp;&nbsp;&nbsp;&nbsp;"keyKey":&nbsp;"tls.key",<br>&nbsp;&nbsp;&nbsp;&nbsp;"name":&nbsp;""<br>&nbsp;&nbsp;},<br>&nbsp;&nbsp;"clientKey":&nbsp;""<br>}</pre> | TLS/SSL configuration for custom certificate authorities. |
| global.tls.caBundle | string | `""` | Inline CA bundle content as an alternative to caBundleSecret. Provide the complete CA certificate chain in PEM format. If both caBundleSecret.name and caBundle are set, caBundleSecret takes precedence. Example: caBundle: |   -----BEGIN CERTIFICATE-----   MIIDXTCCAkWgAwIBAgIJAKZ...   -----END CERTIFICATE-----   -----BEGIN CERTIFICATE-----   MIIEFzCCAv+gAwIBAgIUDiCT...   -----END CERTIFICATE----- |
| global.tls.caBundleSecret | object | <pre>{<br>&nbsp;&nbsp;"key":&nbsp;"ca-bundle.crt",<br>&nbsp;&nbsp;"name":&nbsp;""<br>}</pre> | Reference to an existing Kubernetes secret containing a CA bundle. This CA bundle is mounted to all agent pods and used for outbound TLS validation (e.g., Scalr API, VCS, registries). The secret must exist in the same namespace as the chart installation. If both caBundleSecret.name and caBundle are set, caBundleSecret takes precedence. <br>Exports [`SCALR_AGENT_CA_CERT`](https://docs.scalr.io/docs/configuration#scalr_agent_ca_cert). |
| global.tls.caBundleSecret.key | string | `"ca-bundle.crt"` | Key within the secret that contains the CA bundle file. |
| global.tls.caBundleSecret.name | string | `""` | Name of the Kubernetes secret containing the CA bundle. Leave empty to use the inline caBundle or system certificates. |
| global.tls.clientCert | string | `""` | Inline PEM-encoded client certificate for mTLS. Creates a chart-managed secret. If both clientCertSecret.name and clientCert are set, clientCertSecret takes precedence. Example: clientCert: |   -----BEGIN CERTIFICATE-----   MIIDXTCCAkWgAwIBAgIJAKZ...   -----END CERTIFICATE----- |
| global.tls.clientCertSecret | object | <pre>{<br>&nbsp;&nbsp;"certKey":&nbsp;"tls.crt",<br>&nbsp;&nbsp;"keyKey":&nbsp;"tls.key",<br>&nbsp;&nbsp;"name":&nbsp;""<br>}</pre> | Reference to an existing Kubernetes secret containing the mTLS client certificate and private key. Used for mutual TLS authentication between the agent and Scalr. The secret must exist in the same namespace as the chart installation. Supports both `kubernetes.io/tls` and `Opaque` secret types. If both clientCertSecret.name and clientCert/clientKey are set, clientCertSecret takes precedence. <br>Exports [`SCALR_AGENT_TLS_CERT_FILE`](https://docs.scalr.io/docs/configuration#scalr_agent_tls_cert_file) and [`SCALR_AGENT_TLS_KEY_FILE`](https://docs.scalr.io/docs/configuration#scalr_agent_tls_key_file). |
| global.tls.clientCertSecret.certKey | string | `"tls.crt"` | Key within the secret that contains the PEM-encoded client certificate. |
| global.tls.clientCertSecret.keyKey | string | `"tls.key"` | Key within the secret that contains the PEM-encoded private key. |
| global.tls.clientCertSecret.name | string | `""` | Name of the Kubernetes secret containing the client certificate and key. Leave empty to use inline clientCert/clientKey or to disable mTLS. |
| global.tls.clientKey | string | `""` | Inline PEM-encoded private key for mTLS. Creates a chart-managed secret. Must be provided together with clientCert. Example: clientKey: |   -----BEGIN EC PRIVATE KEY-----   MHQCAQEEIIr...   -----END EC PRIVATE KEY----- |

### OpenTelemetry

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| otel.enabled | bool | `false` | Enable OpenTelemetry integration. |
| otel.endpoint | string | `"http://otel-collector:4317"` | Host:port address of the OpenTelemetry collector gRPC server. <br>Exports [`SCALR_AGENT_OTLP_ENDPOINT`](https://docs.scalr.io/docs/configuration#scalr_agent_otlp_endpoint). |
| otel.metricsEnabled | bool | `true` | Collect and export metrics. <br>Exports [`SCALR_AGENT_OTLP_METRICS_ENABLED`](https://docs.scalr.io/docs/configuration#scalr_agent_otlp_metrics_enabled). |
| otel.tracesEnabled | bool | `false` | Collect and export traces. <br>Exports [`SCALR_AGENT_OTLP_TRACES_ENABLED`](https://docs.scalr.io/docs/configuration#scalr_agent_otlp_traces_enabled). |

### Persistence

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| persistence.cache | object | <pre>{<br>&nbsp;&nbsp;"emptyDir":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"sizeLimit":&nbsp;"1Gi"<br>&nbsp;&nbsp;},<br>&nbsp;&nbsp;"enabled":&nbsp;false,<br>&nbsp;&nbsp;"hostPath":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"path":&nbsp;"",<br>&nbsp;&nbsp;&nbsp;&nbsp;"type":&nbsp;"DirectoryOrCreate"<br>&nbsp;&nbsp;},<br>&nbsp;&nbsp;"persistentVolumeClaim":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"accessMode":&nbsp;"ReadWriteMany",<br>&nbsp;&nbsp;&nbsp;&nbsp;"claimName":&nbsp;"",<br>&nbsp;&nbsp;&nbsp;&nbsp;"storage":&nbsp;"90Gi",<br>&nbsp;&nbsp;&nbsp;&nbsp;"storageClassName":&nbsp;"",<br>&nbsp;&nbsp;&nbsp;&nbsp;"subPath":&nbsp;""<br>&nbsp;&nbsp;}<br>}</pre> | Cache directory storage configuration. Stores OpenTofu/Terraform providers, modules and binaries. Mounted to both worker (for agent cache) and runner (for binary/plugin cache) containers. |
| persistence.cache.emptyDir | object | <pre>{<br>&nbsp;&nbsp;"sizeLimit":&nbsp;"1Gi"<br>}</pre> | EmptyDir volume configuration (used when enabled is false). |
| persistence.cache.emptyDir.sizeLimit | string | `"1Gi"` | Size limit for the emptyDir volume. |
| persistence.cache.enabled | bool | `false` | Enable persistent storage for cache directory. Highly recommended: Avoids re-downloading providers and binaries (saves 1-5 minutes per run). When false, providers and binaries are downloaded fresh for each task. When true, cache is shared across all task pods for significant performance improvement (may vary depending on RWM volume performace). |
| persistence.cache.hostPath | object | <pre>{<br>&nbsp;&nbsp;"path":&nbsp;"",<br>&nbsp;&nbsp;"type":&nbsp;"DirectoryOrCreate"<br>}</pre> | Node-local disk (hostPath) backend for the cache directory. Used when `persistence.cache.enabled` is true and `hostPath.path` is set: task pods mount the cache from the node path, taking precedence over `persistentVolumeClaim`, while the controller keeps an ephemeral (`emptyDir`) cache volume. Intended for local SSDs or sized boot disks: much faster than any network volume, but the cache is per-node and not shared across nodes. Note that hostPath volumes are forbidden under the PSA `baseline`/`restricted` profiles. The node path must be made writable by the agent user via a cluster-wide node-preparation DaemonSet, installed once per cluster — see the [hostPath cache guide](docs/cache-persistence-hostpath.md). |
| persistence.cache.hostPath.path | string | `""` | Absolute path on the node backing the cache. Empty (default) keeps the PVC backend, and setting a path selects the hostPath backend. The directory must be readable, writable, and executable for the agent user, and backed by a real disk with enough space — see [choosing the node path](docs/cache-persistence-hostpath.md#step-1-choose-the-node-path) for platform-specific recommendations. |
| persistence.cache.hostPath.type | string | `"DirectoryOrCreate"` | hostPath [type](https://kubernetes.io/docs/concepts/storage/volumes/#hostpath-volume-types). Note: a missing directory is created owned by root (0755), not writable by the non-root agent — the node-preparation DaemonSet from the guide fixes the ownership. |
| persistence.cache.persistentVolumeClaim | object | <pre>{<br>&nbsp;&nbsp;"accessMode":&nbsp;"ReadWriteMany",<br>&nbsp;&nbsp;"claimName":&nbsp;"",<br>&nbsp;&nbsp;"storage":&nbsp;"90Gi",<br>&nbsp;&nbsp;"storageClassName":&nbsp;"",<br>&nbsp;&nbsp;"subPath":&nbsp;""<br>}</pre> | PersistentVolumeClaim configuration (used when enabled is true). |
| persistence.cache.persistentVolumeClaim.accessMode | string | `"ReadWriteMany"` | Access mode for the PVC. Use ReadWriteMany to share cache across multiple task pods. Note: ReadWriteMany requires compatible storage class (e.g., NFS, EFS, Filestore). |
| persistence.cache.persistentVolumeClaim.claimName | string | `""` | Name of an existing PVC. If empty, a new PVC named `<release-name>-cache` is created. |
| persistence.cache.persistentVolumeClaim.storage | string | `"90Gi"` | Storage size for the PVC. |
| persistence.cache.persistentVolumeClaim.storageClassName | string | `""` | Storage class for the PVC. Leave empty to use the cluster's default storage class. Set to "-" to disable dynamic provisioning and require a pre-existing PVC. |
| persistence.cache.persistentVolumeClaim.subPath | string | `""` | Optional subPath for mounting a specific subdirectory of the volume. Useful when sharing a single PVC across multiple installations. |
| persistence.data | object | <pre>{<br>&nbsp;&nbsp;"emptyDir":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"sizeLimit":&nbsp;"4Gi"<br>&nbsp;&nbsp;},<br>&nbsp;&nbsp;"enabled":&nbsp;false,<br>&nbsp;&nbsp;"persistentVolumeClaim":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"accessMode":&nbsp;"ReadWriteOnce",<br>&nbsp;&nbsp;&nbsp;&nbsp;"claimName":&nbsp;"",<br>&nbsp;&nbsp;&nbsp;&nbsp;"storage":&nbsp;"4Gi",<br>&nbsp;&nbsp;&nbsp;&nbsp;"storageClassName":&nbsp;"",<br>&nbsp;&nbsp;&nbsp;&nbsp;"subPath":&nbsp;""<br>&nbsp;&nbsp;}<br>}</pre> | Data directory storage configuration. Stores workspace data including configuration versions, modules, and run metadata. This directory is mounted to the worker sidecar container. |
| persistence.data.emptyDir | object | <pre>{<br>&nbsp;&nbsp;"sizeLimit":&nbsp;"4Gi"<br>}</pre> | EmptyDir volume configuration (used when enabled is false). |
| persistence.data.emptyDir.sizeLimit | string | `"4Gi"` | Size limit for the emptyDir volume. |
| persistence.data.enabled | bool | `false` | Use a shared data PVC (deprecated). Defaults to one `emptyDir` per task pod. |
| persistence.data.persistentVolumeClaim | object | <pre>{<br>&nbsp;&nbsp;"accessMode":&nbsp;"ReadWriteOnce",<br>&nbsp;&nbsp;"claimName":&nbsp;"",<br>&nbsp;&nbsp;"storage":&nbsp;"4Gi",<br>&nbsp;&nbsp;"storageClassName":&nbsp;"",<br>&nbsp;&nbsp;"subPath":&nbsp;""<br>}</pre> | PersistentVolumeClaim configuration (used when enabled is true). |
| persistence.data.persistentVolumeClaim.accessMode | string | `"ReadWriteOnce"` | Access mode for the PVC. |
| persistence.data.persistentVolumeClaim.claimName | string | `""` | Name of an existing PVC. If empty, a new PVC named `<release-name>-data` is created. |
| persistence.data.persistentVolumeClaim.storage | string | `"4Gi"` | Storage size for the PVC. |
| persistence.data.persistentVolumeClaim.storageClassName | string | `""` | Storage class for the PVC. Leave empty to use the cluster's default storage class. Set to "-" to disable dynamic provisioning and require a pre-existing PVC. |
| persistence.data.persistentVolumeClaim.subPath | string | `""` | Optional subPath for mounting a specific subdirectory of the volume. |

### RBAC

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| rbac.clusterRules | list |  | Cluster-wide RBAC rules (applied via ClusterRole bound in the release namespace). |
| rbac.create | bool | `true` | Create the namespaced Role/RoleBinding and cluster-scope RoleBinding. |
| rbac.rules | list |  | Namespaced RBAC rules granted to the controller ServiceAccount. |

### Service account

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| serviceAccount.annotations | object | <pre>{}</pre> | Annotations for the service account. |
| serviceAccount.automountToken | bool | `true` | Whether to automount the service account token in pods. |
| serviceAccount.create | bool | `true` | Create a Kubernetes service account for the Scalr Agent. |
| serviceAccount.labels | object | <pre>{}</pre> | Additional labels for the service account. |
| serviceAccount.name | string | `""` | Name of the service account. Generated if not set and create is true. |

### Task

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| task.affinity | object | <pre>{}</pre> | Node affinity for task job pods. |
| task.allowMetadataService | bool | `false` | When set to `true`, disables the NetworkPolicy that blocks access to the VM metadata service (`169.254.169.254`) for agent task containers. When set to `false` (default), a NetworkPolicy is created to prevent workloads from accessing cloud credentials or instance metadata. |
| task.dnsConfig | object | <pre>{}</pre> | DNS configuration for task job pods (nameservers, searches, options). Expects input structure as per specification <https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.27/#poddnsconfig-v1-core>. |
| task.extraVolumes | list | <pre>[]</pre> | Additional volumes for task job pods. |
| task.hostAliases | list | <pre>[]</pre> | Host aliases for task job pods, written to `/etc/hosts` of every container in the pod. Use this to pin a hostname to a specific address, for example to route `github.com` around an unhealthy edge. Expects input structure as per specification <https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.27/#hostalias-v1-core>. Example: `--set task.hostAliases[0].ip=140.82.112.3,task.hostAliases[0].hostnames[0]=github.com` |
| task.job | object | <pre>{<br>&nbsp;&nbsp;"backoffLimit":&nbsp;1,<br>&nbsp;&nbsp;"basename":&nbsp;"",<br>&nbsp;&nbsp;"ttlSecondsAfterFinished":&nbsp;60<br>}</pre> | Job configuration for task execution. |
| task.job.backoffLimit | int | `1` | Number of retries for task pods that fail before the workload starts, such as launch and infrastructure failures. A pod failure policy stops retries once the workload has started, so only pre-start failures use this budget. |
| task.job.basename | string | `""` | Base name prefix for spawned Kubernetes Jobs (defaults to fullname, e.g., "scalr-agent"). Jobs are named as `<basename>-<run-id>`. See README for details on task naming. |
| task.job.ttlSecondsAfterFinished | int | `60` | Time in seconds after job completion before it is automatically deleted. |
| task.jobAnnotations | object | <pre>{}</pre> | Additional annotations for the Job (workload object). |
| task.jobLabels | object | <pre>{}</pre> | Additional labels for the Job (workload object). |
| task.networkPolicy.dnsEgressTo | list | <pre>[<br>&nbsp;&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"namespaceSelector":&nbsp;{}<br>&nbsp;&nbsp;}<br>]</pre> | NetworkPolicy peers that task pods may reach on port 53 (UDP and TCP). The default allows every namespace. See [DNS Egress on Cilium](#dns-egress-on-cilium) for large Cilium clusters. |
| task.networkPolicy.excludedCIDRs | list | <pre>[]</pre> | CIDRs that task pods may not reach, added to the metadata service addresses. On GKE Dataplane V2, add the node subnet, or task pods can still reach the GKE metadata server. See [GKE Dataplane V2](#gke-dataplane-v2). |
| task.nodeSelector | object | <pre>{}</pre> | Node selector for assigning task job pods to specific nodes. Example: `--set task.nodeSelector."node-type"="agent-worker"` |
| task.podAnnotations | object | <pre>{}</pre> | Task-specific pod annotations (merged with global.podAnnotations, overrides duplicate keys). |
| task.podDisruptionBudget | object | <pre>{<br>&nbsp;&nbsp;"enabled":&nbsp;true,<br>&nbsp;&nbsp;"maxUnavailable":&nbsp;0,<br>&nbsp;&nbsp;"minAvailable":&nbsp;null<br>}</pre> | PodDisruptionBudget configuration for task pods. Protects in-flight task pods from voluntary disruptions (e.g. node upgrades, drains) via the Eviction API. With the default `maxUnavailable: 0`, a draining node waits for a running task to finish on its own before evicting it, instead of killing it mid-run. Tasks are short-lived, so node upgrades still proceed through their normal flow (GKE/kubectl drain has its own timeout). |
| task.podDisruptionBudget.enabled | bool | `true` | Enable PodDisruptionBudget for task pods. |
| task.podDisruptionBudget.maxUnavailable | int | `0` | Maximum number of task pods that can be unavailable. Either minAvailable or maxUnavailable must be set, not both. |
| task.podDisruptionBudget.minAvailable | string | `nil` | Minimum number of task pods that must be available. Either minAvailable or maxUnavailable must be set, not both. |
| task.podLabels | object | <pre>{}</pre> | Task-specific pod labels (merged with global.podLabels, overrides duplicate keys). |
| task.podSecurityContext | object | <pre>{}</pre> | Task-specific pod security context (merged with global.podSecurityContext, overrides duplicate keys). |
| task.runner | object | <pre>{<br>&nbsp;&nbsp;"extraEnv":&nbsp;{},<br>&nbsp;&nbsp;"extraVolumeMounts":&nbsp;[],<br>&nbsp;&nbsp;"image":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"pullPolicy":&nbsp;"IfNotPresent",<br>&nbsp;&nbsp;&nbsp;&nbsp;"repository":&nbsp;"scalr/runner",<br>&nbsp;&nbsp;&nbsp;&nbsp;"tag":&nbsp;"0.7.1"<br>&nbsp;&nbsp;},<br>&nbsp;&nbsp;"memorySoftLimitPercent":&nbsp;80,<br>&nbsp;&nbsp;"memoryWarnPercent":&nbsp;90,<br>&nbsp;&nbsp;"resources":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"limits":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"cpu":&nbsp;"4000m",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"memory":&nbsp;"8192Mi"<br>&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;"requests":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"cpu":&nbsp;"500m",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"memory":&nbsp;"512Mi"<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;},<br>&nbsp;&nbsp;"securityContext":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"allowPrivilegeEscalation":&nbsp;false,<br>&nbsp;&nbsp;&nbsp;&nbsp;"capabilities":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"drop":&nbsp;[<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"ALL"<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;]<br>&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;"privileged":&nbsp;false,<br>&nbsp;&nbsp;&nbsp;&nbsp;"readOnlyRootFilesystem":&nbsp;true,<br>&nbsp;&nbsp;&nbsp;&nbsp;"runAsNonRoot":&nbsp;true,<br>&nbsp;&nbsp;&nbsp;&nbsp;"seLinuxOptions":&nbsp;{}<br>&nbsp;&nbsp;}<br>}</pre> | Runner container configuration (environment where Terraform/OpenTofu commands are executed). |
| task.runner.extraEnv | object | <pre>{}</pre> | Additional environment variables for the runner container. Meant only for rare workarounds — do not use it to configure the agent (see the warning above the values table). |
| task.runner.extraVolumeMounts | list | <pre>[]</pre> | Additional volume mounts for the runner container. |
| task.runner.image | object | <pre>{<br>&nbsp;&nbsp;"pullPolicy":&nbsp;"IfNotPresent",<br>&nbsp;&nbsp;"repository":&nbsp;"scalr/runner",<br>&nbsp;&nbsp;"tag":&nbsp;"0.7.1"<br>}</pre> | Runner container image settings. Default image: https://hub.docker.com/r/scalr/runner, repository: https://github.com/Scalr/runner Note: For Scalr-managed agents, this may be overridden by Scalr account image settings. |
| task.runner.image.pullPolicy | string | `"IfNotPresent"` | Image pull policy. |
| task.runner.image.repository | string | `"scalr/runner"` | Default repository for the runner image. |
| task.runner.image.tag | string | `"0.7.1"` | Default tag for the runner image. |
| task.runner.memorySoftLimitPercent | int | `80` | Memory soft limit as a percentage of the hard limit (task.runner.resources.limits.memory). When memory usage exceeds this value, the process will be gracefully terminated by the agent. Graceful termination ensures that OpenTofu/Terraform workloads push state before exiting, preventing state loss. Setting this value too high reduces the memory headroom available for state push and increases the risk of state loss. Have no effect when task.runner.resources.limits.memory is not set. For example, when task.runner.resources.limits.memory is set to 1000Mi and memorySoftLimitPercent is 80%, the workload will be gracefully terminated when memory usage reaches 800Mi. <br>Exports `SCALR_AGENT_MEMORY_MONITOR_SOFT_LIMIT_PERCENT`. |
| task.runner.memoryWarnPercent | int | `90` | Memory warning threshold as a percentage of the soft limit (task.runner.memorySoftLimitPercent). A warning is logged to the run console when memory usage exceeds this value, indicating that the workload is at risk of being terminated due to high memory usage. The warning is reported after the run completes. Has no effect when task.runner.memorySoftLimitPercent or task.runner.resources.limits.memory are not set. <br>Exports `SCALR_AGENT_MEMORY_MONITOR_WARN_PERCENT`. |
| task.runner.resources | object | <pre>{<br>&nbsp;&nbsp;"limits":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"cpu":&nbsp;"4000m",<br>&nbsp;&nbsp;&nbsp;&nbsp;"memory":&nbsp;"8192Mi"<br>&nbsp;&nbsp;},<br>&nbsp;&nbsp;"requests":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"cpu":&nbsp;"500m",<br>&nbsp;&nbsp;&nbsp;&nbsp;"memory":&nbsp;"512Mi"<br>&nbsp;&nbsp;}<br>}</pre> | Resource requests and limits for the runner container. Note: For scalr-managed agents, this may be overridden by Scalr platform billing resource tier presets. Note: The memory effectively available to a run is the hard limit scaled by task.runner.memorySoftLimitPercent (default 80%), so the 8192Mi default leaves about 6553Mi for the workload before the agent terminates it gracefully. |
| task.runner.securityContext | object | <pre>{<br>&nbsp;&nbsp;"allowPrivilegeEscalation":&nbsp;false,<br>&nbsp;&nbsp;"capabilities":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"drop":&nbsp;[<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"ALL"<br>&nbsp;&nbsp;&nbsp;&nbsp;]<br>&nbsp;&nbsp;},<br>&nbsp;&nbsp;"privileged":&nbsp;false,<br>&nbsp;&nbsp;"readOnlyRootFilesystem":&nbsp;true,<br>&nbsp;&nbsp;"runAsNonRoot":&nbsp;true,<br>&nbsp;&nbsp;"seLinuxOptions":&nbsp;{}<br>}</pre> | Security context for the runner container. The default declaration duplicates some critical options from podSecurityContext to keep them independent. |
| task.runner.securityContext.allowPrivilegeEscalation | bool | `false` | Allow privilege escalation. |
| task.runner.securityContext.capabilities | object | <pre>{<br>&nbsp;&nbsp;"drop":&nbsp;[<br>&nbsp;&nbsp;&nbsp;&nbsp;"ALL"<br>&nbsp;&nbsp;]<br>}</pre> | Container capabilities restrictions for security. |
| task.runner.securityContext.privileged | bool | `false` | Run container in privileged mode. |
| task.runner.securityContext.readOnlyRootFilesystem | bool | `true` | Read-only root filesystem. |
| task.runner.securityContext.runAsNonRoot | bool | `true` | Run container as non-root user for security. |
| task.runner.securityContext.seLinuxOptions | object | <pre>{}</pre> | SELinux options for the container. |
| task.sidecars | list | <pre>[]</pre> | Additional sidecar containers for task job pods. |
| task.startupTimeoutSeconds | int | `180` | Maximum time in seconds for the agent worker container to become ready and begin Scalr run execution. If the pod does not start within this period, the controller fails the Scalr run and deletes the job. <br>Exports `SCALR_AGENT_KUBERNETES_TASK_STARTUP_TIMEOUT_SECONDS`. |
| task.terminationGracePeriodSeconds | int | `360` | Grace period in seconds before forcibly terminating task job containers. Sets the worker shutdown timeout in seconds for graceful SIGTERM shutdown before SIGKILL. <br>Exports [`SCALR_AGENT_WORKER_GRACE_SHUTDOWN_TIMEOUT`](https://docs.scalr.io/docs/configuration#scalr_agent_worker_grace_shutdown_timeout). |
| task.tolerations | list | <pre>[]</pre> | Node tolerations for task job pods. Expects input structure as per specification <https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.27/#toleration-v1-core>. Example: `--set task.tolerations[0].key=dedicated,task.tolerations[0].operator=Equal,task.tolerations[0].value=agent-worker,task.tolerations[0].effect=NoSchedule` |
| task.worker | object | <pre>{<br>&nbsp;&nbsp;"args":&nbsp;[],<br>&nbsp;&nbsp;"command":&nbsp;[],<br>&nbsp;&nbsp;"extraEnv":&nbsp;{},<br>&nbsp;&nbsp;"extraVolumeMounts":&nbsp;[],<br>&nbsp;&nbsp;"resources":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"limits":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"memory":&nbsp;"1024Mi"<br>&nbsp;&nbsp;&nbsp;&nbsp;},<br>&nbsp;&nbsp;&nbsp;&nbsp;"requests":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"cpu":&nbsp;"250m",<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"memory":&nbsp;"256Mi"<br>&nbsp;&nbsp;&nbsp;&nbsp;}<br>&nbsp;&nbsp;},<br>&nbsp;&nbsp;"securityContext":&nbsp;{}<br>}</pre> | Worker container configuration (sidecar that supervises task execution). |
| task.worker.args | list | <pre>[]</pre> | Override the worker container arguments. Leave empty to use the image's default (recommended). WARNING: same caveats as `command` above — overriding may break the worker or affect performance negatively. |
| task.worker.command | list | <pre>[]</pre> | Override the worker container entrypoint. Leave empty to use the image's default ENTRYPOINT/CMD (recommended). WARNING: only set this if you know exactly what you are doing. Overriding the entrypoint bypasses the image's tuned startup and may break the worker or degrade its performance. The image ships the correct command; keep this empty in normal operation. |
| task.worker.extraEnv | object | <pre>{}</pre> | Additional environment variables for the worker container (merged with agent.extraEnv). Meant only for rare workarounds — do not use it to configure the agent (see the warning above the values table). |
| task.worker.extraVolumeMounts | list | <pre>[]</pre> | Additional volume mounts for the worker container. |
| task.worker.resources | object | <pre>{<br>&nbsp;&nbsp;"limits":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"memory":&nbsp;"1024Mi"<br>&nbsp;&nbsp;},<br>&nbsp;&nbsp;"requests":&nbsp;{<br>&nbsp;&nbsp;&nbsp;&nbsp;"cpu":&nbsp;"250m",<br>&nbsp;&nbsp;&nbsp;&nbsp;"memory":&nbsp;"256Mi"<br>&nbsp;&nbsp;}<br>}</pre> | Resource requests and limits for the worker container. |
| task.worker.securityContext | object | <pre>{}</pre> | Security context for the worker container. |

### Other Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| fullnameOverride | string | `""` | Override the full name of resources (takes precedence over nameOverride). |
| nameOverride | string | `""` | Override the base name used in resource names (defaults to "scalr-agent"). |

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| scalr | <packages@scalr.com> |  |

----------------------------------------------
Autogenerated from chart metadata using [helm-docs v1.14.2](https://github.com/norwoodj/helm-docs/releases/v1.14.2)
