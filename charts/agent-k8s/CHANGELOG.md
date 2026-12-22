# agent-k8s Helm Chart Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [UNRELEASED]

## [v0.6.19]

### Updated

- Bumping chart version to v0.6.19 for scalr-agent v1.17.0

**Upgrade recommendation**

If an upgraded worker picks up a pending task pod created by the old controller, manually
canceling the run may not stop the current command. Tasks already running when the upgrade
starts are unaffected.

For busy pools, consider scaling the controller Deployment to zero replicas and waiting for
its task pods (`app.kubernetes.io/name=agent-k8s-task`) to finish before running `helm upgrade`.
If you do, restore the controller's previous replica count after the worker DaemonSet rolls out.

### Security

- When `restrictMetadataService` is `true`, agent pods also cannot reach the GKE metadata server at `169.254.169.252`. On GKE with Workload Identity Federation it serves the pod's credentials on port 988, which bypassed the block on `169.254.169.254`.

## [v0.6.18]

### Updated

- Bumping chart version to v0.6.18 for scalr-agent v1.16.0

## [v0.6.17]

### Updated

- Bumping chart version to v0.6.17 for scalr-agent v1.15.0

**Notable changes** - the default runner image now ships Python 3.15 instead of 3.14 (3.14.10 to 3.15.2). Runs may need attention if hooks, scripts, or provisioners rely on a specific Python version or on packages installed for Python 3.14. Set `agent.container_task_image: scalr/runner:0.6.4` to keep the previous image.

### Updated

- Default runner image (`agent.container_task_image`) bumped from `scalr/runner:0.6.4` to `scalr/runner:0.7.1`. Python goes from 3.14.10 to 3.15.2, kubectl from v1.37.1 to v1.37.3, gcloud from 590.0.1 to 594.0.1, AWS CLI from 2.38.6 to 2.42.4, and Azure CLI from 2.91.0 to 2.93.0. See changes: https://github.com/Scalr/runner/compare/0.6.4...0.7.1

### Security

- The new default runner image rebuilds Git LFS 3.8.1 with `github.com/klauspost/compress` 1.20.2 to fix CVE-2026-116591 in zstd downloads. Explicit image overrides must select `scalr/runner:0.7.1` to receive the fix.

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

- Default runner image (`agent.container_task_image`) bumped from `scalr/runner:0.6.3` to `scalr/runner:0.6.4`. It updates `certifi` and `pip` in the Azure CLI environment, which no longer trust the compromised eMudhra `emSign ECC Root CA - G3`. See changes: https://github.com/Scalr/runner/compare/0.6.3...0.6.4

## [v0.6.11]

### Updated

- Bumping chart version to v0.6.11 for scalr-agent v1.10.0

### Security

- Default runner image (`agent.container_task_image`) bumped from `scalr/runner:0.6.1` to `scalr/runner:0.6.3`. It updates `libbrotli1` from 1.1.0-2+b7 to 1.1.0-2+deb13u1 to fix CVE-2026-111497. Python goes from 3.14.9 to 3.14.10, which fixes CVE-2026-115557 and CVE-2026-114583 and makes `ssl` reject certificate chains that use the compromised eMudhra intermediate CA keys. git-lfs goes from v3.8.0 to v3.8.1, gcloud from 590.0.0 to 590.0.1, and AWS CLI from 2.38.4 to 2.38.6. See changes: https://github.com/Scalr/runner/compare/0.6.1...0.6.3

## [v0.6.10]

### Updated

- Bumping chart version to v0.6.10 for scalr-agent v1.9.0

**Notable changes** - the default runner image now ships Python 3.14 instead of 3.13 (3.13.11 to 3.14.9). Runs may need attention if hooks, scripts, or provisioners rely on a specific Python version or on packages installed for Python 3.13. Set `agent.container_task_image: scalr/runner:0.2.0` to keep the previous image.

### Updated

- Default runner image (`agent.container_task_image`) bumped from `scalr/runner:0.2.0` to `scalr/runner:0.6.1`. Python goes from 3.13.11 to 3.14.9, kubectl from v1.35.0 to v1.37.1, gcloud from 552.0.0 to 590.0.0, AWS CLI from 2.33.2 to 2.38.4, Azure CLI from 2.82.0 to 2.91.0, and scalr-cli from 0.17.6 to 0.18.1. See changes: https://github.com/Scalr/runner/compare/0.2.0...0.6.1

## [v0.6.9]

### Updated

- Bumping chart version to v0.6.9 for scalr-agent v1.8.0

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

## [v0.6.3]

### Updated

- Bumping chart version to v0.6.3 for scalr-agent v1.2.1

## [v0.6.2]

### Updated

- Bumping chart version to v0.6.2 for scalr-agent v1.2.0

## [v0.6.1]

### Updated

- Bumping chart version to v0.6.1 for scalr-agent v1.1.0

## [v0.5.80]

### Updated

- Bumping chart version to v0.5.80 for scalr-agent v1.0.5

## [v0.5.79]

### Updated

- Bumping chart version to v0.5.79 for scalr-agent v1.0.4

## [v0.5.78] - YANKED

### Updated

- Released as part of an internal process, superseded by v0.5.79

## [v0.5.77] - YANKED

### Updated

- Released as part of an internal process, superseded by v0.5.79

## [v0.5.76] - YANKED

### Updated

- Released as part of an internal process, superseded by v0.5.79

## [v0.5.75]

### Updated

- Bumping chart version to v0.5.75 for scalr-agent v1.0.0

## [v0.5.74]

### Updated

- Bumping chart version to v0.5.74 for scalr-agent v0.65.1

## [v0.5.73]

### Updated

- Bumping chart version to v0.5.73 for scalr-agent v0.65.0

## [v0.5.72]

### Updated

- Bumping chart version to v0.5.72 for scalr-agent v0.64.0

## [v0.5.71]

### Updated

- Bumping chart version to v0.5.71 for scalr-agent v0.63.1

## [v0.5.70]

### Updated

- Bumping chart version to v0.5.70 for scalr-agent v0.63.0

## [v0.5.69]

### Updated

- Bumping chart version to v0.5.69 for scalr-agent v0.62.0

## [v0.5.68]

### Updated

- Bumping chart version to v0.5.68 for scalr-agent v0.61.4

## [v0.5.67]

### Updated

- Bumping chart version to v0.5.67 for scalr-agent v0.61.3

### Added

- Added `agent.container_task_image_mode` configuration option to control runner image behavior. Set to `golden` to use a single [runner image](https://hub.docker.com/r/scalr/runner) for all runs, or `legacy` (default) to use software-specific Docker images (e.g., `scalr/opentofu:x.y.z`, depending on workspace settings). In golden mode, OpenTofu/Terraform and other IaC tools are shipped as binary releases from scalr.io rather than bundled in Docker images. Note that not all software versions are available as binary releases on the Scalr platform, and some older OPA/Checkov versions may not be available. For newer accounts, golden runner image mode is already enforced by default by the Scalr platform, ignoring this option. For older accounts, use this option to enable golden mode on individual agents or contact the Scalr Team to enable it globally.
- Added the default for `agent.container_task_image`. The default image is `scalr/runner:0.2.0`. From now on, the default image will only be changed alongside agent updates.
- **Breaking**: `agent.container_task_image_registry` now only applies to legacy mode (`agent.container_task_image_mode=legacy`) and affects legacy runner images only: `scalr/terraform`, `scalr/opentofu`, `openpolicyagent/opa`, `infracost/infracost`, and `bridgecrew/checkov`. For the golden runner image in golden mode, specify the full image path including registry in `agent.container_task_image` instead.
- Added "Requirements" section documenting that Kubernetes 1.29 or later is required. Older versions may work but only maintained Kubernetes versions are officially supported.
- Added "Root User Limitation" section documenting nuances of user configuration.

## [v0.5.66]

### Updated

- Bumping chart version to v0.5.66 for scalr-agent v0.60.0

### Added

- Added `agent.container_task_image` option to configure a custom runner image. See more at <https://docs.scalr.io/docs/configuration#scalr_agent_container_task_image>. If you've used `extraEnv.SCALR_AGENT_CONTAINER_TASK_IMAGE`, please upgrade to the `agent.container_task_image` option to avoid Helm collisions.
- Added "Performance Optimization" section to documentation.

### Changes

- Removed CPU and memory limits for workers. Workers handle many concurrent runs, so their workloads are variable and unpredictable, and default limits can become a performance bottleneck.

## [v0.5.65]

### Updated

- Bumping chart version to v0.5.65 for scalr-agent v0.59.0

## [v0.5.64]

### Updated

- Bumping chart version to v0.5.64 for scalr-agent v0.58.0

## [v0.5.63]

### Updated

- Bumping chart version to v0.5.63 for scalr-agent v0.57.0

## [v0.5.62]

### Updated

- Bumping chart version to v0.5.62 for scalr-agent v0.56.0

## [v0.5.61]

### Updated

- Bumping chart version to v0.5.61 for scalr-agent v0.55.2

## [v0.5.60]

### Updated

- Bumping chart version to v0.5.60 for scalr-agent v0.55.1

## [v0.5.59]

### Updated

- Bumping chart version to v0.5.59 for scalr-agent v0.55.0

## [v0.5.58]

### Updated

- Bumping chart version to v0.5.58 for scalr-agent v0.53.0

### Changes

- Use the newer `SCALR_AGENT` prefix for environment variables.

### Removed

- Deprecated configuration options for workspace plugins GC.

## [v0.5.57]

### Updated

- Bumping chart version to v0.5.57 for scalr-agent v0.52.3

### Added

- Added `controllerPodAnnotations` and `workerPodAnnotations` for component-specific pod annotations.

## [v0.5.56]

### Updated

- Bumping chart version to v0.5.56 for scalr-agent v0.52.2

## [v0.5.55]

### Updated

- Bumping chart version to v0.5.55 for scalr-agent v0.52.1

## [v0.5.54]

### Updated

- Bumping chart version to v0.5.54 for scalr-agent v0.52.0

## [v0.5.53]

### Updated

- Bumping chart version to v0.5.53 for scalr-agent v0.51.0

## [v0.5.52]

### Updated

- Bumping chart version to v0.5.52 for scalr-agent v0.50.0

## [v0.5.51]

### Updated

- Bumping chart version to v0.5.51 for scalr-agent v0.49.0

## [v0.5.50]

### Updated

- Bumping chart version to v0.5.50 for scalr-agent v0.48.0

### Fixed

- Fixed a regression introduced in 0.5.49, where the default for `serviceAccount.create` was changed to `false`. The default has been restored to `true`.

## [v0.5.49]

### Updated

- Bumping chart version to v0.5.49 for scalr-agent v0.48.0

### Changes

- **Amazon EFS**: Set default efsMountOptions for EFS/NFS cache timings:

```yaml
efsMountOptions:
  - acregmin=1
  - acregmax=3
  - acdirmin=1
  - acdirmax=3
```

These settings ensure that the NFS attribute cache is kept minimal, providing better read-after-write consistency across pods.
For more information, see: <https://www.ibm.com/docs/en/aix/7.2.0?topic=client-nfs-file-attribute-cache-tuning>

- Split the `securityContext` configuration into a more detailed `podSecurityContext` and per-container `securityContext`.
- Drop Linux capabilities in `securityContext` by default.
- Add an option to configure `automountServiceAccountToken`. It is enabled by default to preserve the previous behavior.
- Add `app.kubernetes.io/component` label for worker and controller.
- Make `agent.url` Helm config optional.

## [v0.5.48]

### Updated

- Bumping chart version to v0.5.48 for scalr-agent v0.47.0

## [v0.5.47]

### Updated

- Bumping chart version to v0.5.47 for scalr-agent v0.46.0

## [v0.5.46]

### Updated

- Bumping chart version to v0.5.46 for scalr-agent v0.45.0

## [v0.5.45]

### Updated

- Bumping chart version to v0.5.45 for scalr-agent v0.44.4

## [v0.5.44]

### Updated

- Bumping chart version to v0.5.44 for scalr-agent v0.44.2

## [v0.5.43]

### Updated

- Bumping chart version to v0.5.43 for scalr-agent v0.44.0

## [v0.5.42]

### Updated

- Bumping chart version to v0.5.42 for scalr-agent v0.43.1

## [v0.5.41]

### Updated

- Bumping chart version to v0.5.41 for scalr-agent v0.43.0

## [v0.5.40]

### Updated

- Bumping chart version to v0.5.40 for scalr-agent v0.42.0

## [v0.5.39]

### Updated

- Bumping chart version to v0.5.39 for scalr-agent v0.41.0

## [v0.5.38]

### Updated

- Bumping chart version to v0.5.38 for scalr-agent v0.40.0

## [v0.5.37]

### Updated

- Bumping chart version to v0.5.37 for scalr-agent v0.39.0

## [v0.5.36]

### Updated

- Bumping chart version to v0.5.36 for scalr-agent v0.38.1

## [v0.5.35]

### Updated

- Bumping chart version to v0.5.35 for scalr-agent v0.38.0

## [v0.5.34]

### Updated

- Bumping chart version to v0.5.34 for scalr-agent v0.37.1

## [v0.5.33]

### Updated

- Bumping chart version to v0.5.33 for scalr-agent v0.37.0

## [v0.5.32]

### Updated

- Bumping chart version to v0.5.32 for scalr-agent v0.36.0

## [v0.5.31]

### Updated

- Bumping chart version to v0.5.31 for scalr-agent v0.35.0

## [v0.5.30]

### Updated

- Bumping chart version to v0.5.30 for scalr-agent v0.34.0

## [v0.5.29]

### Updated

- Bumping chart version to v0.5.29 for scalr-agent v0.33.0

## [v0.5.28]

### Updated

- Bumping chart version to v0.5.28 for scalr-agent v0.32.0

## [v0.5.27]

### Updated

- Bumping chart version to v0.5.27 for scalr-agent v0.31.0

## [v0.5.26]

### Updated

- Bumping chart version to v0.5.26 for scalr-agent v0.30.0

## [v0.5.25]

### Updated

- Bumping chart version to v0.5.25 for scalr-agent v0.29.0

## [v0.5.24]

### Updated

- Bumping chart version to v0.5.24 for scalr-agent v0.28.0

## [v0.5.23]

### Updated

- Bumping chart version to v0.5.23 for scalr-agent v0.28.0

## [v0.5.22]

### Updated

- Bumping chart version to v0.5.22 for scalr-agent v0.27.0

### Added

- Added `restrictMetadataService` option. When set to true, applies pod network policy that blocks outbound access to instance metadata service.

## [v0.5.21]

### Updated

- Bumping chart version to v0.5.21 for scalr-agent v0.26.1

## [v0.5.20]

### Updated

- Bumping chart version to v0.5.20 for scalr-agent v0.26.0

## [v0.5.19]

### Updated

- Bumping chart version to v0.5.19 for scalr-agent v0.25.0

- Added the option to mount the EFS filesystem to the EKS cluster as the `agent.data_home` directory.
- Added the option to enable automatic mounting of service account tokens into the agent task pods.
- Added `agent.tokenExistingSecretKey` option to specify the custom secret key for the agent token.

## [v0.5.18]

### Updated

- Bumping chart version to v0.5.18 for scalr-agent v0.24.0

## [v0.5.17]

### Updated

- Bumping chart version to v0.5.17 for scalr-agent v0.23.0

## [v0.5.16]

### Updated

- Bumping chart version to v0.5.16 for scalr-agent v0.22.0

## [v0.5.15]

### Updated

- Bumping chart version to v0.5.15 for scalr-agent v0.21.0

## [v0.5.14]

### Updated

- Bumping chart version to v0.5.14 for scalr-agent v0.20.0

## [v0.5.13]

### Updated

- Bumping chart version to v0.5.13 for scalr-agent v0.19.0

## [v0.5.12]

### Updated

- Bumping chart version to v0.5.12 for scalr-agent v0.18.1

## [v0.5.11]

### Updated

- Bumping chart version to v0.5.11 for scalr-agent v0.17.0

## [v0.5.10]

### Updated

- Bumping chart version to v0.5.10 for scalr-agent v0.16.0

- Added the `agent.container_task_ca_cert` configuration option for installing the CA bundle into a task container.

## [v0.5.9]

### Updated

- Bumping chart version to v0.5.9 for scalr-agent v0.15.0

## [v0.5.8]

### Updated

- Bumping chart version to v0.5.8 for scalr-agent v0.14.1

## [v0.5.7]

### Updated

- Bumping chart version to v0.5.7 for scalr-agent v0.14.0

## [v0.5.6]

### Updated

- Bumping chart version to v0.5.6 for scalr-agent v0.13.0

## [v0.5.5]

### Updated

- Bumping chart version to v0.5.5 for scalr-agent v0.12.0

## [v0.5.4]

### Updated

- Bumping chart version to v0.5.4 for scalr-agent v0.10.1

## [v0.5.3]

### Updated

- Bumping chart version to v0.5.3 for scalr-agent v0.9.1

## [v0.5.2]

### Updated

- Bumping chart version to v0.5.2 for scalr-agent v0.9.0

## [v0.5.1]

### Updated

- Bumping chart version to v0.5.1 for scalr-agent v0.8.1

## [v0.5.0]

### Added

- Added `agent.tokenExistingSecret` option to specify the custom secret for the agent token.

### Updated

- Synchronizing Chart `version` with `appVersion`.

## [v0.2.5]

### Added

- Added the worker/controller modes to the agent-k8s chart

### Updated

- Updating Agent version to 0.5.0

## [v0.2.4]

### Updated

- Updating Agent version to 0.1.36

## [v0.2.3]

### Fixed

- Fix invalid service account reference.

## [v0.2.2]

### Fixed

- Improve the agent-k8s chart description
- Note about relation to agent-docker chart.

## [v0.2.1]

### Added

- Chart description
- Kubernetes deployment diagram

## [v0.2.0]

### Added

- Automatically rollout deployment on the Sclar token change

## [v0.1.0]

### Added

- Initial release.
