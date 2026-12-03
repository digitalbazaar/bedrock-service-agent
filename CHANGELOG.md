# bedrock-service-agent ChangeLog

## 10.5.0 - 2026-12-dd

### Changed
- Use `@bedrock/service-core@12`.

## 10.4.0 - 2026-06-24

### Changed
- Always schedule another zcap refresh check if a zcap refresh policy is
  explicitly not found (404) or if access to read it is explicitly denied (403)
  to improve resiliency and to enable zcaps to eventually auto-refresh if, for
  example, a policy was only added after the instance was configured. Policies
  that can be retrieved that intentionally prohibit refresh with `refresh=false`
  will still cause refresh attempts to stop until the configuration is manually
  updated again. This does mean that policies that intentionally prohibit zcap
  refresh that cannot be retrieved due to an expired refresh zcap (resulting in
  a 403) will NOT cause the refresh job to stop asking for refresh, which is
  less polite behavior, but triggers more logging about the problem. This
  approach optimizes for helping to correct mistakes (more common) rather than
  for explicit prohibition use cases.

### Fixed
- Ensure default refresh `after` time considered non-refreshed zcaps, not just
  refreshed zcaps. This fixes a bug where refresh processing could set a
  refresh `after` time beyond when a zcap needed a refresh, simply because the
  zcap did not need a zcap at the time of processing.

## 10.3.1 - 2025-11-16

### Fixed
- Ensure `refresh.after` is an absolute (not a relative) timestamp.

## 10.3.0 - 2025-11-16

### Added
- Add `refreshZcaps({serviceType, config, signal})` utility function that can
  be called from a service's `refreshHandler`. This function will attempt to
  refresh any zcaps in a service object `config`, provided that the `config`
  has the required refresh zcap (`config.zcaps.refresh`). The function will
  return whether refresh is `enabled` and `after` what timestamp the next
  refresh ought to occur. If the function returns `refresh.enabled=true`
  then it will also return `config` with an updated (where only the zcaps
  may be updated, no other changes, including no incrementing of the
  `sequence` value). These values can be used by the caller to write the
  update refresh information and, if relevant, updated `config` to storage
  after making any other implementation specific updates to the `config`
  or refresh information as needed.

## 10.2.0 - 2025-07-26

### Added
- Add `addDocumentRoutes()` helper function to register service object
  (aka instance) HTTP routes for a particular document type.

## 10.1.0 - 2025-05-22

### Changed
- Use `@digitalbazaar/lru-memoize@4`. Existing cache defaults and options
  are coerced from previous versions to the new version.

## 10.0.0 - 2025-03-08

### Changed
- Update dependencies.
  - `@digitalbazaar/webkms-client@14.1.2`.
- Update peer dependencies.
  - `@bedrock/core@6.3.0`.
  - `@bedrock/did-io@10.4.0`.
  - `@bedrock/jsonld-document-loader@5.2.0`.
  - **BREAKING**: `@bedrock/mongodb@11`.
    - Use MongoDB driver 6.x and update error names and details.
    - See changelog for details.
- Update dev dependencies.
- Update test dependencies.

## 9.0.3 - 2025-03-04

### Fixed
- Return passed `record` instead of resulting record from mongodb calls to
  enable using newer mongodb driver.
- Use `result.modifiedCount` to enable newer mongodb driver.
- Remove unused `background` option from mongodb index creation.

## 9.0.2 - 2024-08-02

### Fixed
- Use `...cache.peek(key)` in cache record rotation management code to
  avoid extending record TTL when not actually accessing cache for use.

## 9.0.1 - 2024-08-01

### Changed
- Update test dependencies.

## 9.0.0 - 2024-08-01

### Changed
- **BREAKING**: Update peer dependencies:
  - `@bedrock/did-context@6`
  - `@bedrock/jsonld-document-loader@5.1.0`
  - `@bedrock/security-context@9`
  - `@bedrock/veres-one-context@16`
- Update minor dependencies.
- Update test dependencies.

## 8.1.0 - 2024-07-10

### Added
- Add retry logic for failed service agent generation.

### Changed
- Use `@digitalbazaar/webkms-client@14`. This version requires
  bedrock-kms-http 19+ on the connected WebKMS system.

## 8.0.2 - 2023-10-19

### Fixed
- Fix unhandled promise rejection that could arise from getting
  uncached records.

## 8.0.1 - 2023-09-19

### Fixed
- Fix peer deps:
  - Use `@bedrock/did-context@5`.
  - Use `@bedrock/jsonld-document-loader@4`.
  - Use `@bedrock/security-context@8`.
  - Use `@bedrock/veres-one-context@15`.

### Changed
- Update test deps.

## 8.0.0 - 2023-09-18

### Changed
- **BREAKING**: Drop support for Node.js < 18.
- **BREAKING**: Change the return value of the `documentStores.get` API. The
  API now returns `{documentStore, expires}`.
- Use `@digitalbazaar/edv-client@16`. This version requires Node.js 18+.
- Use `@digitalbazaar/http-client@4`. This version requires Node.js 18+.
- Use `@digitalbazaar/webkms-client@13`. This version requires Node.js 18+.
- Use `@digitalbazaar/ed25519-signature-2020@5`.
- Use `@digitalbazaar/ezcap@4`.

## 7.0.1 - 2023-08-27

### Fixed
- Fix unhandled promise rejection that could occur during ephemeral agent
  rotation.

## 7.0.0 - 2023-04-18

### Changed
- **BREAKING**: Update peerdep `@bedrock/did-io` to v10 that uses
  `@digitalbazaar/did-method-key@v5.0`. By default, `did:key` DIDs
  that use either Ed25519 or P-256 are now supported.

## 6.2.0 - 2022-11-13

### Changed
- Change dev mode default meter to work with `@bedrock/meter@5`.

## 6.1.0 - 2022-08-02

### Changed
- Use `@digitalbazaar/webkms-client@12`. Should be no
  external changes.

## 6.0.0 - 2022-06-30

### Changed
- **BREAKING**: Require Node.js >=16.
- Update dependencies.
- **BREAKING**: Update peer dependencies.
  - `@bedrock/app-identity@4`
  - `@bedrock/did-io@9`
- Test on Node.js 18.x.
- Use `package.json` `files` field.
- Lint module.

## 5.1.1 - 2022-05-18

### Fixed
- Fix cache value rotation code.

## 5.1.0 - 2022-05-09

### Added
- Add ephemeral agent to optimize invocation of service agent's zcaps.

## 5.0.0 - 2022-05-05

### Changed
- **BREAKING**: Use `@digitalbazaar/edv-client@14` with new blind
  attribute version. This version is incompatible with previous
  versions and a manual migration must be performed to update all
  EDV documents to use the new blind attribute version -- or a new
  deployment is required.

## 4.0.0 - 2022-04-29

### Changed
- **BREAKING**: Update peer deps:
  - `@bedrock/core@6`
  - `@bedrock/app-identity@3`
  - `@bedrock/did-context@4`
  - `@bedrock/did-io@8`
  - `@bedrock/express@8`
  - `@bedrock/https-agent@4`
  - `@bedrock/jsonld-document-loader@3`
  - `@bedrock/mongodb@10`
  - `@bedrock/security-context@7`
  - `@bedrock/veres-one-context@14`.

## 3.0.0 - 2022-04-05

### Changed
- **BREAKING**: Rename package to `@bedrock/service-agent`.
- **BREAKING**: Convert to module (ESM).
- **BREAKING**: Remove default export.
- **BREAKING**: Require node 14.x.

## 2.0.0 - 2022-03-01

### Changed
- **BREAKING**: Use `@digitalbazaar/webkms-client@10` and
  `@digitalbazaar/edv-client@13`.
- **BREAKING**: Move zcap revocations to `/zcaps/revocations` in
  test suite to better future proof.

## 1.0.1 - 2022-02-24

### Fixed
- Fix `ensureConfigOverride` for `service-agent.kms.kmsModule`.

## 1.0.0 - 2022-02-20

- See git history for changes.
