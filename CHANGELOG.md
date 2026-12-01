# Changelog
All notable changes to this project will be documented in this file.

Please be aware that this repo contains *two* versioned projects,
the webhook application released as a Docker image, and a Helm chart to deploy it.
The webhook version is managed via git tags,
the chart version is stated in its [`Chart.yaml`](deploy/cert-manager-webhook-anexia/Chart.yaml).

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

# Webhook application & image

## [webhook 1.2.2]

### Changed
* Go modules updated

## [webhook 1.2.1]

### Changed
* Go modules updated

## [webhook 1.2.0]

### Changed
* Upgrade Go 1.26 to 1.27 and update major dependencies
* Update base images (golang 1.27-alpine)
* Align envtest Kubernetes version with the k8s.io dependencies

## [webhook 1.1.0]

### Changed
* Upgrade Go 1.19 to 1.26 and all major dependencies
* Inject version at build time via ldflags
* Update base images (golang 1.26-alpine, alpine 3.23)

## [webhook 1.0.0]

### Changed
* Dependency updates

## [webhook 0.1.5]

### Changed
* Move from kaniko to docker/build-push-action

## [webhook 0.1.4]

### Added
* ClusterRole to list and watch PriorityLevelConfiguration and FlowSchema

### Changed
* Downgrade cert-manager to v1.9.2
  * Newer versions of `cert-manager` using `k8s.io/client-go > 0.24` which are querying k8s resources from `v1beta3` endpoints. This breaks compatibility with `kubernetes < 1.24`

## [webhook 0.1.3]
### Changed
* Update dependencies
* Switch to improved go-anxcloud CloudDNS interface

### Added
* Increased test coverage

## [webhook 0.1.0]
### Added
* Implemented cert-manager ACME webhook according to the requirements given in the template

# Helm chart

## [chart 1.0.6]
* Update image to app version 1.1.0
* Migrate Chart.yaml to apiVersion v2
* Add `podAnnotations` value to set annotations on the webhook pod

## [chart 1.0.4] (including earlier patch releases)
* Fix several deployment issues
* Set default port to unprivileged port 8080

## [chart 1.0.0]
* Sync to app version 1.0.0
* Add securityContext and other similar security changes

## [chart 0.1.3]
* Sync to app version 0.1.3

## [chart 0.1.2]
* Version bump without functional changes

## [chart 0.1.1]
* Version bump without functional changes

## [chart 0.1.0]
### Added
* Helm chart to deploy the Anexia cert-manager ACME webhook
* Role and RoleBinding to read Secrets which are needed to access the Anexia CloudDNS API

[webhook 1.2.2]: https://github.com/anexia-it/cert-manager-webhook-anexia/releases/tag/v1.2.2
[webhook 1.1.0]: https://github.com/anexia-it/cert-manager-webhook-anexia/releases/tag/v1.1.0
[webhook 1.0.0]: https://github.com/anexia-it/cert-manager-webhook-anexia/releases/tag/v1.0.0
[webhook 0.1.5]: https://github.com/anexia-it/cert-manager-webhook-anexia/releases/tag/v0.1.5
[webhook 0.1.4]: https://github.com/anexia-it/cert-manager-webhook-anexia/releases/tag/v0.1.4
[webhook 0.1.3]: https://github.com/anexia-it/cert-manager-webhook-anexia/releases/tag/v0.1.3
[webhook 0.1.0]: https://github.com/anexia-it/cert-manager-webhook-anexia/releases/tag/v0.1.0
[chart 1.0.6]: https://github.com/anexia-it/cert-manager-webhook-anexia/releases/tag/cert-manager-webhook-anexia-1.0.6
[chart 1.0.4]: https://github.com/anexia-it/cert-manager-webhook-anexia/releases/tag/cert-manager-webhook-anexia-1.0.4
[chart 1.0.0]: https://github.com/anexia-it/cert-manager-webhook-anexia/releases/tag/cert-manager-webhook-anexia-1.0.0
[chart 0.1.5]: https://github.com/anexia-it/cert-manager-webhook-anexia/releases/tag/cert-manager-webhook-anexia-0.1.5
[chart 0.1.4]: https://github.com/anexia-it/cert-manager-webhook-anexia/releases/tag/cert-manager-webhook-anexia-0.1.4
[chart 0.1.3]: https://github.com/anexia-it/cert-manager-webhook-anexia/releases/tag/cert-manager-webhook-anexia-0.1.3
[chart 0.1.1]: https://github.com/anexia-it/cert-manager-webhook-anexia/releases/tag/cert-manager-webhook-anexia-0.1.1
[chart 0.1.0]: https://github.com/anexia-it/cert-manager-webhook-anexia/releases/tag/cert-manager-webhook-anexia-0.1.0
