# agent-job Helm Chart Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [UNRELEASED]

## [v0.7.0]

### Updated

- Bumping chart version to v0.7.0 for scalr-agent v1.17.0

### Added

- `task.networkPolicy.excludedCIDRs` adds CIDRs that task pods may not reach. On GKE Dataplane V2, add the node subnet: without it task pods can still reach the GKE metadata server at `169.254.169.252:988`. See [GKE Dataplane V2](README.md#gke-dataplane-v2).

### Deprecated

- `persistence.data.enabled=true` uses shared mounts that break run isolation and can cause agent errors.

### Removed

- `serviceAccount.tokenTTL`. ([SCALRCORE-40253](https://scalr-labs.atlassian.net/browse/SCALRCORE-40253))

### Security

- **BREAKING:** Task pods no longer get the controller service account token. Agents older than 1.17.0 need it to cancel runs and check the runner container. If `agent.image.tag` pins an older agent, remove or update the pin before upgrading the chart. ([SCALRCORE-40253](https://scalr-labs.atlassian.net/browse/SCALRCORE-40253))
- The controller role no longer grants `pods/exec`. ([SCALRCORE-40253](https://scalr-labs.atlassian.net/browse/SCALRCORE-40253))
- When `task.allowMetadataService` is `false`, the policy also excludes the GKE metadata server at `169.254.169.252`. On GKE with Workload Identity Federation it serves the pod's credentials on port 988. On GKE Dataplane V2 this takes effect only with the node subnet in `task.networkPolicy.excludedCIDRs`.

## [v0.6.18]

### Updated

- Bumping chart version to v0.6.18 for scalr-agent v1.16.0

## [v0.6.17]

### Updated

- Bumping chart version to v0.6.17 for scalr-agent v1.15.0

**Notable changes** - the default runner image now ships Python 3.15 instead of 3.14 (3.14.10 to 3.15.2). Runs may need attention if hooks, scripts, or provisioners rely on a specific Python version or on packages installed for Python 3.14. Set `task.runner.image.tag: "0.6.4"` to keep the previous image.

### Updated

- Default runner image (`task.runner.image.tag`) bumped from `0.6.4` to `0.7.1`. Python goes from 3.14.10 to 3.15.2, kubectl from v1.37.1 to v1.37.3, gcloud from 590.0.1 to 594.0.1, AWS CLI from 2.38.6 to 2.42.4, and Azure CLI from 2.91.0 to 2.93.0. See changes: https://github.com/Scalr/runner/compare/0.6.4...0.7.1

### Security

- The new default runner image rebuilds Git LFS 3.8.1 with `github.com/klauspost/compress` 1.20.2 to fix CVE-2026-116591 in zstd downloads. Explicit image overrides must select tag `0.7.1` to receive the fix.

- The controller Role now allows creating Secrets, so task pods use an agent worker token in place of the agent pool token. If you override `rbac.rules`, add `create` on `secrets`.

## [v0.6.16]

### Updated

- Bumping chart version to v0.6.16 for scalr-agent v1.14.0

## [v0.6.15]

### Updated

- Bumping chart version to v0.6.15 for scalr-agent v1.13.0

## [v0.6.14]

### Updated

- Bumping chart version to v0.6.14 for scalr-agent v1.12.0

## [v0.6.13]

### Updated

- Bumping chart version to v0.6.13 for scalr-agent v1.11.0

## [v0.6.12]

### Updated

- Bumping chart version to v0.6.12 for scalr-agent v1.10.1

### Updated

- Default runner image (`task.runner.image.tag`) bumped from `0.6.3` to `0.6.4`. It updates `certifi` and `pip` in the Azure CLI environment, which no longer trust the compromised eMudhra `emSign ECC Root CA - G3`. See changes: https://github.com/Scalr/runner/compare/0.6.3...0.6.4

## [v0.6.11]

### Updated

- Bumping chart version to v0.6.11 for scalr-agent v1.10.0

### Added

- `task.networkPolicy.dnsEgressTo` sets the peers task pods may reach on port 53. The default, `namespaceSelector: {}`, keeps the current behavior. On large Cilium clusters, restrict it to the cluster DNS pods to avoid per-pod policy map overflow. See [DNS Egress on Cilium](README.md#dns-egress-on-cilium).

### Security

- Default runner image (`task.runner.image.tag`) bumped from `0.6.1` to `0.6.3`. It updates `libbrotli1` from 1.1.0-2+b7 to 1.1.0-2+deb13u1 to fix CVE-2026-111497. Python goes from 3.14.9 to 3.14.10, which fixes CVE-2026-115557 and CVE-2026-114583 and makes `ssl` reject certificate chains that use the compromised eMudhra intermediate CA keys. git-lfs goes from v3.8.0 to v3.8.1, gcloud from 590.0.0 to 590.0.1, and AWS CLI from 2.38.4 to 2.38.6. See changes: https://github.com/Scalr/runner/compare/0.6.1...0.6.3

## [v0.6.10]

### Updated

- Bumping chart version to v0.6.10 for scalr-agent v1.9.0

**Notable changes** - the default runner image now ships Python 3.14 instead of 3.13 (3.13.11 to 3.14.9). Runs may need attention if hooks, scripts, or provisioners rely on a specific Python version or on packages installed for Python 3.13. Set `task.runner.image.tag: "0.2.0"` to keep the previous image.

### Updated

- Default runner image (`task.runner.image.tag`) bumped from `scalr/runner:0.2.0` to `scalr/runner:0.6.1`. Python goes from 3.13.11 to 3.14.9, kubectl from v1.35.0 to v1.37.1, gcloud from 552.0.0 to 590.0.0, AWS CLI from 2.33.2 to 2.38.4, Azure CLI from 2.82.0 to 2.91.0, and scalr-cli from 0.17.6 to 0.18.1. See changes: https://github.com/Scalr/runner/compare/0.2.0...0.6.1

## [v0.6.9]

### Updated

- Bumping chart version to v0.6.9 for scalr-agent v1.8.0

### Added

- `task.hostAliases` and `task.dnsConfig` values, passed through to the task job pod spec, so hostname resolution for runner pods can be steered from the chart instead of by patching the AgentTaskTemplate.

## [v0.6.8]

### Updated

- Bumping chart version to v0.6.8 for scalr-agent v1.7.0

## [v0.6.7]

### Updated

- Bumping chart version to v0.6.7 for scalr-agent v1.6.0

## [v0.6.6]

### Updated

- Bumping chart version to v0.6.6 for scalr-agent v1.5.0

## [v0.6.5]

### Updated

- Bumping chart version to v0.6.5 for scalr-agent v1.4.0

## [v0.6.4]

### Updated

- Bumping chart version to v0.6.4 for scalr-agent v1.3.0

### Added

- Added `task.job.backoffLimit` (default `1`) to bound retries for task pods that fail before the workload starts, such as launch and infrastructure failures.
- Added a `kubeVersion: ">=1.35.0-0"` constraint so Helm rejects installation and upgrades on clusters older than Kubernetes 1.35.
- Added `agent.providerCache.dropKernelPages` (default `true`) to control dropping Linux kernel page cache entries for the provider cache directory, exported as `SCALR_AGENT_PROVIDER_CACHE_DROP_KERNEL_PAGES`.

### Changed

- Task Jobs now use a `podFailurePolicy` so a pod that already started the task is no longer retried. A container that exits non-zero fails the Job immediately, while a pod disrupted before it starts (eviction, preemption, node shutdown) is retried without consuming the backoff budget. Previously `backoffLimit` was fixed at `0` and never retried.
- Raised the default `task.runner.resources.limits.memory` from `2048Mi` to `8192Mi` to give run workloads more headroom before the memory limit is reached. With the default `task.runner.memorySoftLimitPercent` of `80`, a run has about `6553Mi` of effectively usable memory before the agent terminates it gracefully.

## [v0.6.3]

### Updated

- Bumping chart version to v0.6.3 for scalr-agent v1.2.1

## [v0.6.2]

### Updated

- Bumping chart version to v0.6.2 for scalr-agent v1.2.0

### Added

- Added `agent.providerNetworkMirrors` to configure OpenTofu/Terraform provider network mirrors. Each entry has a required `url`, an optional `token` bearer credential, and an optional `include` list of provider source address patterns (defaults to all providers). The chart renders the list as JSON into the `SCALR_AGENT_PROVIDER_NETWORK_MIRRORS` environment variable. Requires an agent version with network mirror support.
- Added a node-local disk backend for the cache directory (`persistence.cache.hostPath.{path,type}`), used when `persistence.cache.enabled` is true and `hostPath.path` is set (empty by default). The cache volume in task pods is then a `hostPath` mount that takes precedence over `persistentVolumeClaim`, while the controller keeps an ephemeral (`emptyDir`) cache volume. See [hostPath cache guide](docs/cache-persistence-hostpath.md) for details.
- Added `agent.binaryCache.sizeLimit` (default `5Gi`) and `agent.binaryCache.thresholdDays` (default `10`) to configure garbage collection of the local binary cache (OpenTofu, Terraform, Terragrunt, OPA, Checkov). Binaries unused for more than `thresholdDays` are removed, and least-recently-used binaries are evicted once the cache exceeds `sizeLimit`. The size limit is soft: a binary in use by an active run is never evicted.

### Changed

- The in-container bind mount for the binary cache moved from `/opt/bin` to `/opt/binary-cache`.

- The controller and worker containers now use the image's built-in `ENTRYPOINT`/`CMD` instead of the previously hard-coded `command: ["python", "-m", "tacoagent.cmd"]` in the chart. Optional overrides are available via `agent.controller.command`, `agent.controller.args`, `task.worker.command`, and `task.worker.args`, but default to empty and using the image default is recommended — overriding bypasses the image's tuned startup and may break the container or degrade its performance.

**Note:** incorrectly built custom images with a modified or missing default entrypoint may be affected. If you package custom `scalr/agent` images, ensure the default entrypoint is not stripped or overridden.

### Fixed

- Fixed `helm template`/`helm install` failing with `YAML parse error ... block sequence entries are not allowed in this context` when `persistence.data.persistentVolumeClaim.storageClassName` or `persistence.cache.persistentVolumeClaim.storageClassName` was set to `"-"`. Setting `"-"` now renders `storageClassName: ""` to disable dynamic provisioning. Existing setups are unaffected: an empty value still omits the field (cluster default storage class) and an explicit class name is still rendered as-is.

## [v0.6.1]

### Updated

- Bumping chart version to v0.6.1 for scalr-agent v1.1.0

### Added

- Added a PodDisruptionBudget for task pods (`task.podDisruptionBudget`), enabled by default with `maxUnavailable: 0`. Previously only the controller had a PDB (selecting `app.kubernetes.io/component: agent`), so task pods were not covered and could be evicted mid-run by the Eviction API during node upgrades/drains — the pod-level `safe-to-evict`/`karpenter` annotations do not protect against that path, only a PDB does. With the new PDB a draining node now waits for the running task to finish on its own before evicting it. Configurable via `task.podDisruptionBudget.enabled`, `minAvailable`, and `maxUnavailable`.

- Added mTLS client certificate configuration (`global.tls.clientCertSecret`, `global.tls.clientCert`, `global.tls.clientKey`) for mutual TLS authentication between the agent and Scalr. The bootstrap certificate and key are mounted read-only at `/etc/scalr-agent/ssl/` and mapped to `SCALR_AGENT_TLS_CERT_FILE` and `SCALR_AGENT_TLS_KEY_FILE`. Supports both existing Kubernetes secrets (including `kubernetes.io/tls` type) and inline PEM values. Applied to the controller and worker containers; the runner container is not affected. Note: mTLS is an upcoming Enterprise feature.

### Fixed

- Fixed `helm upgrade` failing with `YAML parse error ... mapping values are not allowed in this context` when `global.labels` was set. The common labels helper was emitting the rendered map on the same line as the preceding label, producing invalid YAML. Thanks to [@PabloPie](https://github.com/PabloPie) for reporting and contributing the fix in [#148](https://github.com/Scalr/agent-helm/pull/148).
- Fixed `global.labels` not being applied to pods. Labels set via `global.labels` now propagate to both workload `metadata.labels` and the pod template's `spec.template.metadata.labels` for the controller Deployment and task Jobs, matching the behavior users expect from a "global" label setting. Component-specific overrides (`global.podLabels`, `agent.podLabels`, `task.podLabels`) continue to take precedence on key collisions.
- Fixed `agent.podSecurityContext` and `task.podSecurityContext` having no effect when overriding values from `global.podSecurityContext`. Component-specific values now correctly take precedence over global defaults.

## [v0.5.79]

### Updated

- Bumping chart version to v0.5.79 for scalr-agent v1.0.5

## [v0.5.78]

### Updated

- Bumping chart version to v0.5.78 for scalr-agent v1.0.4

## [v0.5.77] - YANKED

### Updated

- Released as part of an internal process, superseded by v0.5.78

## [v0.5.76]

### Updated

- Bumping chart version to v0.5.76 for scalr-agent v1.0.0

## [v0.5.75]

### Updated

- Bumping chart version to v0.5.75 for scalr-agent v0.65.1

## [v0.5.74]

### Updated

- Bumping chart version to v0.5.74 for scalr-agent v0.65.0

## [v0.5.73]

### Updated

- Bumping chart version to v0.5.73 for scalr-agent v0.64.0

## [v0.5.72]

### Updated

- Bumping chart version to v0.5.72 for scalr-agent v0.63.1

### Added

- Added `task.runner.memorySoftLimitPercent` — memory soft limit as a percentage of the hard limit (`task.runner.resources.limits.memory`). The workload is gracefully terminated by the agent when memory usage exceeds this value, allowing OpenTofu/Terraform to push state before the hard limit is reached. Default: `80`.
- Added `task.runner.memoryWarnPercent` — memory warning threshold as a percentage of the soft limit (`task.runner.memorySoftLimitPercent`). A warning is logged to the run console when memory usage exceeds this value. Default: `90`.
- Pod labels and annotations are now mounted to `/etc/podinfo` in the agent worker and agent controller containers via the Downward API.
- Added Kubernetes resource attributes autodiscovery. Pod labels (`infra.scalr.io/app`, `infra.scalr.io/env`, `infra.scalr.io/service`) and Datadog annotations (`ad.datadoghq.com/tags`) are now automatically mapped to OTLP resource attributes.
- Added module and provider cache concurrency settings.
- Added `sentryDsn` setting.

### Changes

- Added `list` permission for `events` to allow the controller to include debug information for failed task pods.

## [v0.5.71]

### Updated

- Bumping chart version to v0.5.71 for scalr-agent v0.63.0

## [v0.5.70]

### Updated

- Bumping chart version to v0.5.70 for scalr-agent v0.62.0

## [v0.5.69]

### Updated

- Bumping chart version to v0.5.69 for scalr-agent v0.61.4

### Breaking Changes

- Updated Kubernetes requirements: 1.35 is now the minimum required version.

### Fixed

- Fixed `task.allowMetadataService` NetworkPolicy to be compatible with GKE Dataplane V2. Updated documentation with tested configurations and known limitations.

## [v0.5.68]

### Updated

- Bumping chart version to v0.5.68 for scalr-agent v0.61.3

### Breaking Changes

- **Selector labels changed**: The default `app.kubernetes.io/name` label changed from `agent-job` to `scalr-agent`. Kubernetes does not allow modifying Deployment selectors, so existing installations will fail to upgrade with "field is immutable" error.

  Migration options:

  - Delete the existing Deployment before upgrading (causes brief downtime, uninstallation will termineta active jobs):

    ```bash
    kubectl delete deployment <release-name> -n <namespace>
    helm upgrade --install <release-name> scalr-agent/agent-job ...
    ```

  - Preserve the old name to maintain compatibility (no downtime):

    ```bash
    helm upgrade --install <release-name> scalr-agent/agent-job \
    --set nameOverride="agent-job" ...
    ```

- **CRD replaced**: The `atasks.scalr.io` CRD has been replaced by `agenttasktemplates.scalr.io`. Existing `AgentTask` resources will no longer be recognized. The old CRD must be manually removed after upgrading:

  ```bash
  kubectl delete crd atasks.scalr.io
  ```

### Added

- Added `task.job.basename` option to override the base name prefix for spawned Kubernetes Jobs.
- Added "Task Naming" documentation section explaining how Job names are generated.
- Added workload-level labels and annotations for the Deployment (`agent.labels`, `agent.annotations`) and Job (`task.jobLabels`, `task.jobAnnotations`).
- Added global labels and annotations applied to all chart resources (`global.labels`, `global.annotations`).

### Changed

- Renamed CRD from `AgentTask` to `AgentTaskTemplate` for clarity, as the CRD defines a template for tasks, not a task itself.
- Default base name changed from chart name (`agent-job`) to `scalr-agent` for cleaner resource naming.
- Deployment and task template names now use the `fullname` template instead of hardcoded values.
- Updated RBAC to reference `agenttasktemplates` instead of `atasks`.
- Job naming scheme changed from `atask-xxx` to `<basename>-<run-id>-<stage>` (e.g., `scalr-agent-run-v0p500fu3s9ban8s8-plan`). This provides better control over job naming and uses run IDs familiar to users and operators for better observability.
- ClusterRole and ClusterRoleBinding names now include namespace prefix to avoid conflicts in multi-namespace deployments.

### Removed

- Removed `atasks.scalr.io` CRD (replaced by `agenttasktemplates.scalr.io`).
- Removed unused helper templates: `agent-job.componentName`, `agent-job.dataPVCName`, `agent-job.cachePVCName`.

### Fixed

- Fixed `podSecurityContext` description comments (incorrectly referenced `podAnnotations`).
- Fixed selector labels not being included in Deployment pod template labels.
- Fixed pod labels indentation in Deployment template.
- Fixed ClusterRoleBinding by removing incorrect `namespace` field from metadata.

## [v0.5.67]

### Updated

- Bumping chart version to v0.5.67 for scalr-agent v0.60.0

### Changed

- Clarified metadata service access defaults and configuration in documentation.
- Added "Security > Multi-tenant Isolation" section to documentation.
- The `task.runner.image` has switched from `scalr/agent-runner` to `scalr/runner`, the entrypoint is now installed via an external GCS script.

### Fixed

- Fixed `accessModes` configuration for PVC data volume.

## [v0.5.66]

### Updated

- Bumping chart version to v0.5.66 for scalr-agent v0.59.0

- Added `SCALR_AGENT_STATE_PERSISTENCE_ENABLED=1` to disable persistent state files.

## [v0.5.65]

### Updated

- Bumping chart version to v0.5.65 for scalr-agent v0.58.0

## [v0.5.64]

### Updated

- Bumping chart version to v0.5.64 for scalr-agent v0.57.0

## [v0.5.63]

### Updated

- Bumping chart version to v0.5.63 for scalr-agent v0.56.0

## [v0.5.62]

### Updated

- Bumping chart version to v0.5.62 for scalr-agent v0.55.2

## [v0.5.61]

### Updated

- Bumping chart version to v0.5.61 for scalr-agent v0.55.1

## [v0.5.60]

### Updated

- Bumping chart version to v0.5.60 for scalr-agent v0.55.0

- Initial release.
