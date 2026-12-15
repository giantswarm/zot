# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Add the `io.giantswarm.application.managed` annotation to `Chart.yaml`, as the chart metadata standard requires.
- Update architect to v10.20.0 (giantswarm/zot#321)

## [2.12.0] - 2026-10-20

### Changed

- Update to Zot `v2.1.22` (upstream chart `0.1.127`). On-demand sync now copies only the platform a client
  requests instead of every platform of a multi-arch image, and `extensions.sync.registries[].onDemandInBackground`
  can return a miss immediately while the image syncs in the background. `preserveDigest` is deprecated and ignored,
  Docker media types need `http.compat: ["docker2s2"]`.
- `config` sets `config.json` as a YAML object, rendered into a Secret. The config volume is a projected volume
  and the pod checksum annotations are renamed to `checksum/configFiles` and `checksum/secretFiles`, so pods roll
  once on upgrade.

## [2.11.0] - 2026-10-20

### Added

- `route.backendTrafficPolicy.timeout` sets the Envoy Gateway timeouts of the Zot route. Without it Envoy's
  default 15s route request timeout applies to the whole response, so large blob pulls on management clusters
  with a slow uplink fail with a 504. `http.requestTimeout: 0s` disables it.

### Changed

- `route.backendTrafficPolicy.connection` is part of `values.schema.json`, like the new `timeout`. Neither was
  validated before, so a misspelled field such as `bufferLimt` rendered into the policy and was silently
  dropped. Both now accept only the fields of Envoy Gateway v1.9: values with any other `connection` or
  `timeout` key, which rendered before, now fail schema validation.

### Fixed

- `podDisruptionBudget.minAvailable` and `podDisruptionBudget.maxUnavailable` are usable again. The generated
  `values.schema.json` typed both as `null` only, because `values.yaml` defaults them to `null`, so
  `helm install --set podDisruptionBudget.minAvailable=1` failed schema validation and no PodDisruptionBudget
  could ever be created. Both now accept an integer, a percentage string or null.

- The chart unit tests run and pass. They did not: all 65 errored, first on the schema defect above and then
  because the deployment and statefulset suites restrict rendering to one template while both templates
  `include` `configmap.yaml` and `secret.yaml` for their checksum annotations.

- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.

## [2.10.0] - 2026-09-24

### Changed

- Update to Zot `v2.1.20`.

## [2.9.1] - 2026-09-03

### Changed

- Update to Zot `v2.1.20`.
- Added more trimming to the calculated value for the `helm.sh/chart` label.

## [2.9.0] - 2026-07-21

### Changed

- Update to upstream Helm Chart `v0.1.122` and Zot `v2.1.18`.

## [2.8.0] - 2026-06-16

### Changed

- Update to upstream Helm Chart `v0.1.117` and Zot `v2.1.17`.

## [2.7.0] - 2026-05-07

### Changed

- Update to upstream Helm Chart `v0.1.112` and Zot `v2.1.16`.

## [2.6.2] - 2026-01-23

### Changed

- Update to upstream Helm Chart `v0.1.95` and Zot `v2.11.13`.

## [2.6.1] - 2026-01-22

### Changed

- Updated chart metadata

## [2.6.0] - 2026-01-12

### Added

- Add Envoy Gateway BackendTrafficPolicy to support custom buffer size.

## [2.5.0] - 2025-12-18

### Added

- Add Gateway API support with HTTPRoute template (also supports GRPCRoute, TCPRoute, TLSRoute, UDPRoute).
- Add Envoy Gateway SecurityPolicy support for authentication and authorization (basicAuth, CORS, JWT, OIDC, extAuth, authorization).

### Changed

- Migrate Chart.yaml annotations to new format as per https://docs.giantswarm.io/reference/platform-api/chart-metadata/
## [2.4.0] - 2025-11-21

### Changed

- Update to upstream Helm Chart `v0.1.91` and Zot `v2.1.11`.

## [2.3.7] - 2025-11-05

### Changed

- Fixed: set observability tenant to 'giantswarm'

## [2.3.6] - 2025-11-04

### Changed

- Fixed: remove 'additionalProperties: false' from values.yaml schema.

## [2.3.5] - 2025-11-04

### Changed

- Upgrade to upstream Helm chart `v0.1.83` (patch release) and `zot` 2.1.10

## [2.3.4] - 2025-11-04

### Changed

- Add the team tenant observability label to pod templates
- switch helm schema generation to `https://github.com/dadav/helm-schema/`, add it to pre-commit config and
  add some missing annotations

## [2.3.3] - 2025-09-02

### Changed

- Upgrade to use upstream v2.1.8 image

## [2.3.2] - 2025-09-02

### Changed

- Upgrade to upstream Helm chart `v0.1.79` (patch release)

## [2.3.1] - 2025-08-05

### Changed

- Upgrade to upstream Helm chart `v0.1.78` (patch release)

## [2.3.0] - 2025-07-15

### Changed

- Upgrade to upstream Helm chart `v0.1.75`
  - Added support for headless service, see: https://github.com/project-zot/helm-charts/pull/68

## [2.2.1] - 2025-07-01

### Changed

- Update Helm values schema

## [2.2.0] - 2025-06-26

### Changed

- Bump default `zot` image tag to `v2.1.5`.
- Migrate Deployment and PVC to a StatefulSet when persistency is enabled.

## [2.1.0] - 2025-03-19

### Changed

- Update to `project-zot/helm-charts` version `0.1.67`.
- Bump default `zot` image tag to `v2.1.2`.

## [2.0.1] - 2024-11-04

### Fixed

- Fixed duplicate entry in `ServiceMonitor` resources.

## [2.0.0] - 2024-10-09

### Changed

- Moved `.serviceMonitor` Helm values under `.metrics` to conform upstream chart.
  - Additionally, now `.metrics.enabled` and `.metrics.serviceMonitor.enabled` must both be set to true to
    deploy the ServiceMonitor to conform upstream.
- Bump default `zot` image tag to `v2.1.1`.

### Removed

- Removed `.serviceMonitor.namespace` as it was not used and upstream does not use it either.

## [1.1.0] - 2024-07-16

### Changed

- Update to `project-zot/helm-charts` version `0.1.58`.
  - Update Default Zot container image tag to version
    [v2.1.0](https://github.com/project-zot/zot/releases/tag/v2.1.0)

## [1.0.0] - 2024-06-17

### Added

- Added support for setting `.spec.template.spec.priorityClassName` for the Zot deployment via Helm value
  `.priorityClassName`. Defaults to empty string, meaning a priority class does not get set by default.
- Added setting to VPA to control max allowed CPU and memory. Defaults to `750m` and `2048Mi`.

### Changed

- Changed default service type to `ClusterIP`.
- Changed default node port to `32767` and it is added to the service only when service type is `NodePort`.
- Enabled `PVC` creation by default.
- Changed default resource requests to `300m` CPU and `1024Mi` memory, limits to `500m` CPU and `1536Mi`
  memory.

## [0.3.1] - 2024-04-08

- update to zot 2.0.3

## [0.3.0] - 2024-04-08

- added:
  - mount an emptyDir volume to /tmp

## [0.2.0] - 2024-04-03

- added:
  - an ability to use basic auth for service monitor

## [0.1.5] - 2024-03-19

- fixed:
  - remove extra quotes from the policy expection name

## [0.1.4] - 2024-03-19

## [0.1.4] - 2024-03-19

- fixed:
  - Add separating dashes to the pvc template

## [0.1.3] - 2024-03-19

- added:
  - Add a Kyverno Exception to allow PVCs

## [0.1.2] - 2024-03-13

- fixed:
  - Remove duplicating labels

## [0.1.1] - 2024-03-12

- fixed:
  - chart is now pushed to the correct catalog

## [0.1.0] - 2024-03-12

- initial release compatible with vintage and CAPI

[Unreleased]: https://github.com/giantswarm/zot/compare/v2.12.0...HEAD
[2.12.0]: https://github.com/giantswarm/zot/compare/v2.11.0...v2.12.0
[2.11.0]: https://github.com/giantswarm/zot/compare/v2.10.0...v2.11.0
[2.10.0]: https://github.com/giantswarm/zot/compare/v2.9.1...v2.10.0
[2.9.1]: https://github.com/giantswarm/zot/compare/v2.9.0...v2.9.1
[2.9.0]: https://github.com/giantswarm/zot/compare/v2.8.0...v2.9.0
[2.8.0]: https://github.com/giantswarm/zot/compare/v2.7.0...v2.8.0
[2.7.0]: https://github.com/giantswarm/zot/compare/v2.6.2...v2.7.0
[2.6.2]: https://github.com/giantswarm/zot/compare/v2.6.1...v2.6.2
[2.6.1]: https://github.com/giantswarm/zot/compare/v2.6.0...v2.6.1
[2.6.0]: https://github.com/giantswarm/zot/compare/v2.5.0...v2.6.0
[2.5.0]: https://github.com/giantswarm/zot/compare/v2.4.0...v2.5.0
[2.4.0]: https://github.com/giantswarm/zot/compare/v2.3.7...v2.4.0
[2.3.7]: https://github.com/giantswarm/zot/compare/v2.3.6...v2.3.7
[2.3.6]: https://github.com/giantswarm/zot/compare/v2.3.5...v2.3.6
[2.3.5]: https://github.com/giantswarm/zot/compare/v2.3.4...v2.3.5
[2.3.4]: https://github.com/giantswarm/zot/compare/v2.3.3...v2.3.4
[2.3.3]: https://github.com/giantswarm/zot/compare/v2.3.2...v2.3.3
[2.3.2]: https://github.com/giantswarm/zot/compare/v2.3.1...v2.3.2
[2.3.1]: https://github.com/giantswarm/zot/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/giantswarm/zot/compare/v2.2.1...v2.3.0
[2.2.1]: https://github.com/giantswarm/zot/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/giantswarm/zot/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/giantswarm/zot/compare/v2.0.1...v2.1.0
[2.0.1]: https://github.com/giantswarm/zot/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/giantswarm/zot/compare/v1.1.0...v2.0.0
[1.1.0]: https://github.com/giantswarm/zot/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/giantswarm/zot/compare/v0.3.1...v1.0.0
[0.3.1]: https://github.com/giantswarm/zot/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/giantswarm/zot/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/zot/compare/v0.1.5...v0.2.0
[0.1.5]: https://github.com/giantswarm/zot/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/giantswarm/zot/compare/v0.1.4...v0.1.4
[0.1.4]: https://github.com/giantswarm/zot/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/giantswarm/zot/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/giantswarm/zot/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/giantswarm/zot/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/giantswarm/zot/releases/tag/v0.1.0
