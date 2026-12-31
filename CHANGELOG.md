# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/)
and this project adheres to [Semantic Versioning](https://semver.org/).

## 3.0.5

### Changed

- Test on Node.js 26 as well as 22 and 24, and use it to build and publish.

## 3.0.4

### Changed

- CI runs on pushes and PRs to master and `ver/**` only. Rename the workflows as they show on the Actions tab (CI, Format, Cut version, Publish) with readable run titles; one version cut at a time, with a required version input; the version tag is pushed only together with its branch (`git push --atomic`); format skips fork and Dependabot PRs.
- Pin workflow runners to `ubuntu-24.04`.
- Harden the deploy workflows.
- Update GitHub Actions to Node.js 24 runtimes.

## 3.0.3

### Fixed

- `EventbridgeClient.putEvents` entry `Time` serialization.

## 3.0.2

### Changed

- Bump the runtime dependencies to their current majors.
- Modernize the development toolchain (ESLint 9 flat config).

## 3.0.1

- Version bump; no functional changes.

## 3.0.0

### Changed

- (**Breaking**) Require Node.js 22+.
- Upgrade the development toolchain to Node.js 22.

## 2.0.0 / 2026-06-08

### Changed

- (**Breaking**) Migrate `@meltwater/*` dependencies to `@pureskillgg/*`.

## 1.8.0 / 2024-04-09

### Added

- `SchedulerClient`.

## 1.7.1 / 2022-10-09

### Fixed

- `S3Client.getObjectJson` did not handle stream response.

## 1.7.0 / 2022-10-09

### Added

- `S3Client.getObjectJson` will automatically decompress
  body if `Content-Encoding` starts with `gzip`.
- `S3Client.putObjectJson` will automatically gzip body if `Content-Encoding`
  starts with `gzip`.

## 1.6.0 / 2022-03-25

### Added

- New property `DynamodbDocumentClient.db`.
- New property `DynamodbDocumentClient.tableName`.

## 1.5.0 / 2022-02-25

### Changed

- Update all dependencies.

## 1.4.1 / 2021-12-21

### Fixed

- CI steps.

## 1.4.0 / 2021-12-20

### Changed

- Release under the MIT license.

## 1.3.0 / 2021-09-27

### Added

- `DynamodbDocumentClient.transactGet`.
- `DynamodbDocumentClient.transactWrite`.

## 1.2.1 / 2021-08-30

### Changed

- Update dependencies.

## 1.2.0 / 2021-07-17

### Changed

- The internal AWS client used by each wrapper class is now cached
  and reused according to the `name` parameter.
  This allows the reuse of TCP connections even if
  a new instance of the wrapper class is created per-request.

## 1.1.1 / 2021-07-08

### Changed

- Update aws-sdk to v3.20.0.

## 1.1.0 / 2021-05-07

### Added

- Throw `DynamodbMissingKeyError` when missing hash or range keys.

## 1.0.0 / 2021-05-01

- Initial release.
