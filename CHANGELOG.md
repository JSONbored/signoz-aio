# Changelog

All notable changes to this project will be documented in this file.

## v0.153.0-aio.1 - 2026-12-04

### Maintenance

- Bump signoz to v0.153.0 (#116)

## v0.152.0-aio.3 - 2026-11-29

### Dependency Updates

- Update base images to v3.24.4 (#113)

### Features

- Offer the settings SigNoz added through v0.152.0 and rebase the parity fixture

## v0.152.0-aio.2 - 2026-11-28

### Build

- Move to the shared aio-base s6-overlay 3.2.3.2

## v0.152.0-aio.1 - 2026-11-28

### Fixes

- Update SigNoz with persistent telemetry and working percentile queries (#104)

### Maintenance

- Update upstream pins for signoz-aio (#108)

## v0.151.0-aio.1 - 2026-11-24

### Fixes

- Before replacing a June installation with bundled ClickHouse, stop the old container and back up appdata, its ClickHouse volume, and your configured metadata database. Migrate the complete stopped ClickHouse volume into /appdata/clickhouse using the steps in the repository README.
- Upgrade SigNoz to v0.151.0 and ClickHouse to 25.12.5, apply collector schema migrations, and restore histogram percentile queries (#104).

## 0.165.0-agent.1 - 2026-11-24

### Fixes

- Update the agent to OpenTelemetry Collector Contrib 0.165.0 and Alpine 3.23.8 (#104)

## v0.129.0-aio.1 - 2026-06-18

### Maintenance

- Bump signoz to v0.129.0

### Refactors

- Migrate to the shared aio-base s6 overlay (#97)

## 0.154.0-agent.1 - 2026-06-18

### Maintenance

- Bump signoz to v0.126.1

- Refresh fleet manifest contract

- Bump signoz to v0.127.0

- Update upstream pins for signoz-aio (#95)

- Bump signoz to v0.129.0

### Refactors

- Migrate to the shared aio-base s6 overlay (#97)

### Tests

- Use shared app test helpers

## v0.128.0-aio.1 - 2026-06-12

### Maintenance

- Update upstream pins for signoz-aio (#95)

## v0.127.0-aio.1 - 2026-06-05

### Maintenance

- Refresh fleet manifest contract

- Bump signoz to v0.127.0

### Tests

- Use shared app test helpers

## v0.126.1-aio.1 - 2026-05-31

### Maintenance

- Bump signoz to v0.126.1

## 0.153.0-agent.1 - 2026-05-28

### Maintenance

- Update upstream pins for signoz-aio

## v0.126.0-aio.1 - 2026-05-28

### Maintenance

- Update upstream pins for signoz-aio

## 0.152.1-agent.2 - 2026-05-26

### Documentation

- Add CA readme and screenshots

### Maintenance

- Remove retired test dependency file

## v0.125.1-aio.3 - 2026-05-26

### Documentation

- Add CA readme and screenshots

### Maintenance

- Remove retired test dependency file

## 0.152.1-agent.1 - 2026-05-21

### Fixes

- Secure generated collector config permissions

- Verify s6-overlay archives with pinned checksums

- Restore dev dependency manifest for policy tests

### Maintenance

- Reconcile app manifest

- Bump opentelemetry collector contrib to 0.152.1

## v0.125.1-aio.2 - 2026-05-21

### Fixes

- Secure generated collector config permissions

- Verify s6-overlay archives with pinned checksums

- Restore dev dependency manifest for policy tests

### Maintenance

- Reconcile app manifest

- Bump opentelemetry collector contrib to 0.152.1

## 0.152.0-agent.2 - 2026-05-21

### Maintenance

- Bump signoz to v0.125.1

## v0.125.1-aio.1 - 2026-05-21

### Maintenance

- Bump signoz to v0.125.1

## 0.152.0-agent.1 - 2026-05-17

### Maintenance

- Update upstream pins for signoz-aio (#69)

## v0.124.0-aio.1 - 2026-05-17

### Maintenance

- Update upstream pins for signoz-aio (#69)

## v0.121.1-aio.1 - 2026-05-05

### Build

- Harden apt package installs

### CI

- Use shared AIO workflows (#41)
- Centralize workflow drift checks (#42)
- Pin shared validation policy
- Use shared AIO workflows
- Sync workflow path filters
- Sync catalog publication state
- Pin publish helper workflow fix
- Pin next-wave aio-fleet workflows
- Pin Docker Hub primary workflow
- Pin control-plane workflow foundation

### Dependency Updates

- Update otel/opentelemetry-collector-contrib docker tag to v0.150.1 (#38)
- Update OpenTelemetry collector to v0.151.0
- Refresh SigNoz base image pins

### Features

- Add signoz collector companion (#37)
- Expose manual publish targets

### Fixes

- Sync shared validation and trunk cleanup
- Sync release shim path fallback
- Prefer Docker Hub image metadata

### Maintenance

- Sync shared repository boilerplate
- Move shared automation to aio-fleet
- Declare aio-fleet ownership
- Bump signoz to v0.121.1

### Refactors

- Use shared derived repo validation
- Use shared release helper shim
- Rename template policy tests

## v0.120.0-aio.2 - 2026-04-28

### Fixes

- Require explicit host agent mounts

## v0.120.0-aio.1 - 2026-04-28

### CI

- Sync bundled images from SigNoz compose (#31)

### Features

- Rebaseline the AIO template and runtime (#27)

### Fixes

- Skip no-op release drafts
- Make releases manual and gate heavy workflows
- Harden publish and changelog range (#26)

## v0.117.1-aio.1 - 2026-03-31

### Features

- Standardize package tags and add release automation (#18)

### Other Changes

- Initial commit
- Codex/bootstrap signoz aio (#2)
- Codex/bootstrap signoz aio (#3)
- Consolidate CI workflows
- Update non-major infrastructure updates (#7)
- Update docker/build-push-action action to v7 (#10)
- Update docker/login-action action to v4 (#11)
- Update docker/setup-buildx-action action to v4 (#12)
- Update docker/setup-qemu-action action to v4 (#13)
- Codex/fix signoz smoke checks (#14)
- Update clickhouse/clickhouse-server Docker tag to v26 (#9)
- Pin dependencies (#6)
- Codex/fix signoz smoke checks (#15)
- Fix Signoz template sync defaults
- Fix awesome-unraid sync for protected main

<!-- generated by git-cliff -->
