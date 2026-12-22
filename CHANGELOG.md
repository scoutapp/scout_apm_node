# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.2.3] - 2026-12-22

### Security
- Bumped `http-cache-semantics` from 4.2.0 to 4.3.0 ([#396](https://github.com/scoutapp/scout_apm_node/pull/396))
- Bumped dev-only dependency `mysql2` from 3.22.3 to 3.25.0 ([#394](https://github.com/scoutapp/scout_apm_node/pull/394))

### Changed
- Bumped `semver` from 7.8.1 to 7.8.6 ([#395](https://github.com/scoutapp/scout_apm_node/pull/395))

## [2.2.2] - 2026-12-02

### Security
- Bumped `cross-spawn` from 7.0.6 to 7.1.2 ([#388](https://github.com/scoutapp/scout_apm_node/pull/388))
- Bumped `form-data` from 2.5.5 to 2.5.6 ([#389](https://github.com/scoutapp/scout_apm_node/pull/389))
- Bumped `follow-redirects` from 1.16.1 to 1.16.3 ([#390](https://github.com/scoutapp/scout_apm_node/pull/390))
- Bumped `brace-expansion` from 1.1.14 to 1.1.22 ([#391](https://github.com/scoutapp/scout_apm_node/pull/391))

### Changed
- Bumped dev-only dependency `http-proxy-middleware` from 2.0.10 to 2.0.12 ([#387](https://github.com/scoutapp/scout_apm_node/pull/387))

## [2.2.1] - 2026-10-20

### Security
- Bumped `moment` from 2.30.1 to 2.31.0 ([#383](https://github.com/scoutapp/scout_apm_node/pull/383))
- Bumped `proxy-addr` from 2.0.7 to 2.0.8 ([#385](https://github.com/scoutapp/scout_apm_node/pull/385))

### Changed
- Bumped `follow-redirects` from 1.16.0 to 1.16.1 ([#384](https://github.com/scoutapp/scout_apm_node/pull/384))

## [2.2.0] - 2026-09-22

### Changed
- Bumped core-agent to 1.6.0 ([#379](https://github.com/scoutapp/scout_apm_node/pull/379))

### Added
- `caCert` config option to pass `--ca-cert` flag to core-agent ([#378](https://github.com/scoutapp/scout_apm_node/pull/378))
- Event-loop lag context (mean/max/p99, in ms) on each web request and background job, via `perf_hooks.monitorEventLoopDelay()` ([#382](https://github.com/scoutapp/scout_apm_node/pull/382))

## [2.1.1] - 2026-08-27

### Security
- Removed the `download` dependency and replaced core-agent downloading/extraction with Node's built-in `https`/`zlib` plus `tar-stream`, eliminating the vulnerable `decompress`, `got`, and `http-cache-semantics` transitive dependencies. Extraction now guards against path traversal ("zip slip"). ([#374](https://github.com/scoutapp/scout_apm_node/pull/374))
- Moved the test-only `tmp` dependency to `devDependencies` and bumped it to `0.2.7`, removing it from production installs. ([#374](https://github.com/scoutapp/scout_apm_node/pull/374))

## [2.1.0] - 2026-07-21

### Added
- BullMQ Worker job instrumentation — automatic `Job/{name}` spans with queue, priority, and queue-time context ([#355](https://github.com/scoutapp/scout_apm_node/pull/355))
- Sequelize v6 integration — automatic `SQL/Query` spans ([#356](https://github.com/scoutapp/scout_apm_node/pull/356))
- Log management: forward `pino`, `winston`, and `console` logs to Scout ([#363](https://github.com/scoutapp/scout_apm_node/pull/363))
- Logs are enriched with the active transaction ID and request context ([#362](https://github.com/scoutapp/scout_apm_node/pull/362))
- Logs now include the request's controller/job entrypoint ([#368](https://github.com/scoutapp/scout_apm_node/pull/368))
- NestJS guard, pipe, and interceptor spans, plus `@nestjs/schedule` job tracing ([#364](https://github.com/scoutapp/scout_apm_node/pull/364))
- Express per-middleware spans ([#367](https://github.com/scoutapp/scout_apm_node/pull/367))
- Debug-level dump of active configuration at startup ([#365](https://github.com/scoutapp/scout_apm_node/pull/365))

### Fixed
- `api.Context.add()` is now synchronous ([#362](https://github.com/scoutapp/scout_apm_node/pull/362))

### Security
- Bumped `tmp` to `0.2.6` and removed the unused `tmp-promise` dependency, resolving [CVE-2025-54798](https://github.com/advisories/GHSA-52f5-9888-hmc6) ([#346](https://github.com/scoutapp/scout_apm_node/pull/346))

## [2.0.2] - 2026-06-05

### Changed
- Bumped `mongodb` from `^4` to `^6` (Node >=16.20.1 compatible)
- Bumped `@prisma/client` and `prisma` from `^5` to `^6` (Node >=18.18 compatible)
- Bumped `typescript` from `^4.9` to `^5.0`

## [2.0.1] - 2026-06-05

### Changed
- Publish workflow now uses OIDC trusted publishing ([#337](https://github.com/scoutapp/scout_apm_node/pull/337))
- Removed compiled `dist/` files from source control ([#339](https://github.com/scoutapp/scout_apm_node/pull/339))

## [2.0.0] - 2026-06-04

### Added
- `init()` single-call setup API with `node --require` preload support ([#315](https://github.com/scoutapp/scout_apm_node/pull/315))
- Error monitoring: `captureError()` API, Express error middleware, and global unhandled rejection/exception handlers ([#313](https://github.com/scoutapp/scout_apm_node/pull/313))
- NestJS middleware and exception filter instrumentation ([#307](https://github.com/scoutapp/scout_apm_node/pull/307))
- NestJS route pattern resolution via router walk for Express v5 / NestJS v11 ([#332](https://github.com/scoutapp/scout_apm_node/pull/332))
- Prisma integration using Prisma 6+ TracingHelper global contract ([#306](https://github.com/scoutapp/scout_apm_node/pull/306))
- MongoDB instrumentation via CommandMonitor API ([#310](https://github.com/scoutapp/scout_apm_node/pull/310))
- Redis integrations: ioredis and node-redis ([#305](https://github.com/scoutapp/scout_apm_node/pull/305))
- `fetch` instrumentation via `diagnostics_channel` (Node 18+) ([#309](https://github.com/scoutapp/scout_apm_node/pull/309))
- `trackJobQueueTime()` helper and `scout.queue_time_ns` / `queue` context names for background job latency ([#335](https://github.com/scoutapp/scout_apm_node/pull/335))
- `SCOUT_HOST` / `ingest_url` config option for self-hosted deployments ([#311](https://github.com/scoutapp/scout_apm_node/pull/311))
- `httpProxy` config option to pass `--proxy` flag to core-agent ([#308](https://github.com/scoutapp/scout_apm_node/pull/308))
- `logPayloadContent` config option to log span and error payloads for debugging ([#312](https://github.com/scoutapp/scout_apm_node/pull/312))
- GitHub Actions CI with MockAgent and integration test suite across Node 18/20/22 ([#303](https://github.com/scoutapp/scout_apm_node/pull/303))

### Changed
- All spans per request are now sent as a single `BatchCommand` wire message, matching the Python agent and resolving atomicity issues during core-agent reconnects ([#326](https://github.com/scoutapp/scout_apm_node/pull/326))
- Core-agent is now daemonized (`--daemonize true`) — workers no longer own the process lifecycle, fixing cluster shutdown and always-spawns bugs ([#325](https://github.com/scoutapp/scout_apm_node/pull/325))
- Core-agent `ingest_url` is now written to a `config.toml` file instead of passed as a CLI flag ([#334](https://github.com/scoutapp/scout_apm_node/pull/334))
- Bumped default core-agent version to v1.5.1 ([#328](https://github.com/scoutapp/scout_apm_node/pull/328))
- Replaced `cls-hooked` with Node's built-in `AsyncLocalStorage` ([#318](https://github.com/scoutapp/scout_apm_node/pull/318))
- Replaced TSLint with ESLint + typescript-eslint ([#320](https://github.com/scoutapp/scout_apm_node/pull/320))
- Updated `uuid` dependency ([#319](https://github.com/scoutapp/scout_apm_node/pull/319))

### Removed
- Nuxt 2 (EOL) integration ([#321](https://github.com/scoutapp/scout_apm_node/pull/321))

## [0.2.3] - 2021-09-28

### Changes
- bugfix/270 Fix types field in package.json ([#270](https://github.com/scoutapp/scout_apm_node/issues/270))

## [0.2.2] - 2021-01-28

### Changed
-  See `v0.2.2-rc.0` -> `v0.2.2-rc.1` changes

## [0.2.2-rc.1] - 2021-01-28

### Changed
- bugfix/264 Ensure that undefined spans are not `stop()`ed ([#264](https://github.com/scoutapp/scout_apm_node/issues/264))
- bugfix/254 Fix log level filtering ([#254](https://github.com/scoutapp/scout_apm_node/issues/254))

## [0.2.2-rc.0] - 2021-01-25

### Changed
- bugfix/260 Fix Incorrect check if agent is running on a TCP socket ([#260](https://github.com/scoutapp/scout_apm_node/issues/260))

## [0.2.1] - 2020-12-16

## [0.2.1-rc.1] - 2020-12-16

### Changed
- Fix sudden exits on Mac OSX ([#256](https://github.com/scoutapp/scout_apm_node/issues/256))

## [0.2.0] - 2020-10-10

### Added
- feature/120 Report CPU and memory usage statistics ([#120](https://github.com/scoutapp/scout_apm_node/issues/120))
- feature/233 Support TCP socket communication ([#233](https://github.com/scoutapp/scout_apm_node/issues/233))

### Changed
- bugfix/238 Fix endpoints behind express.router not being monitored ([#238](https://github.com/scoutapp/scout_apm_node/issues/238))

## [0.2.0-rc.0] - 2020-09-23

### Added
- feature/242 Capture request queue time ([#242](https://github.com/scoutapp/scout_apm_node/issues/242))
- feature/237 Update core agent to 1.3.0 ([#237](https://github.com/scoutapp/scout_apm_node/issues/237))

### Changed
- Bump decompress from 4.2.0 to 4.2.1
- Bump node-fetch from 2.6.0 to 2.6.1
- bugfix/239 reduce memory usage & remove leaks ([#239](https://github.com/scoutapp/scout_apm_node/issues/239))

## [0.1.12] - 2020-08-13

### Changed
- README: add missing " to scout.api.Context.addSync example

## [0.1.11] - 2020-08-13

### Changed
-  See `v0.1.11-rc.0` -> `v0.1.11-rc.2` changes

## [0.1.11-rc.2] - 2020-08-13

### Changed
- bugfix/226 Add warning when config was missing during `scout.install`, support remembering config used in `scout.install`/`scout.expressMiddleware`) ([#226](https://github.com/scoutapp/scout_apm_node/issues/226))

## [0.1.11-rc.1] - 2020-06-26

### Changed
- bugfix/221 Fix setup being repeatedly performed during initial requests ([#221](https://github.com/scoutapp/scout_apm_node/issues/221))

## [0.1.11-rc.0] - 2020-06-25

### Changed
- bugfix/219 Timed out requests cause errors during context addition ([#219](https://github.com/scoutapp/scout_apm_node/issues/219))
- bugfix/214 Better documentation around integrations, waiting for setup ([#214](https://github.com/scoutapp/scout_apm_node/issues/214))

## [0.1.10] - 2020-06-23

### Changed
-  See `v0.1.10-rc.0` -> `v0.1.10-rc.2` changes

## [0.1.10-rc.2] - 2020-06-19

### Changed
- HOTFIX: support for externally located `node_modules` folders during library resolution ([PR](https://github.com/scoutapp/scout_apm_node/pull/215))

## [0.1.10-rc.1] - 2020-06-18

### Added
- feature/209 Add HTTPS integration and tests ([#209](https://github.com/scoutapp/scout_apm_node/issues/209))

### Changed
- bugfix/201 Lazy initial load of global scout during express request ([#201](https://github.com/scoutapp/scout_apm_node/issues/201))
- bugfix/202 Fix package.json resolution for libraries in ApplicationMetadata ([#202](https://github.com/scoutapp/scout_apm_node/issues/202))
- bugfix/183 Fix URL building ([#183](https://github.com/scoutapp/scout_apm_node/issues/183))

## [0.1.10-rc.0] - 2020-06-15

### Added
- bugfix/200 investigate nuxt failure (adds preliminary nuxt support) ([#200](https://github.com/scoutapp/scout_apm_node/issues/200))

## [0.1.9] - 2020-05-31

### Changed
- HOTFIX: Fix http integration when instrumetation is not present
- bugfix/196 Allow upper and lower case log levels ([#196](https://github.com/scoutapp/scout_apm_node/issues/196))

## [0.1.9-rc.0] - 2020-04-28

### Changed
- bugfix/187 Avoid failing on windows ([#187](https://github.com/scoutapp/scout_apm_node/issues/187))
- bugfix/186 Create transaction if one does not exist ([#186](https://github.com/scoutapp/scout_apm_node/issues/186))
- bugfix/191 Sequelize integration failure due to postgres integration ([#191](https://github.com/scoutapp/scout_apm_node/issues/191))
- bugfix/190 dependabot Update js-yaml from 3.12.2 to 3.13.1 ([#190](https://github.com/scoutapp/scout_apm_node/issues/190))

## [0.1.8] - 2020-03-11

### Added
- feature/174 bump core agent version to 1.2.8 ([#174](https://github.com/scoutapp/scout_apm_node/issues/174))
- feature/169 detect application root ([#169](https://github.com/scoutapp/scout_apm_node/issues/169))

### Changed
- bugfix/171 Ensure addContext takes name + value everywhere ([#171](https://github.com/scoutapp/scout_apm_node/issues/171))
- bugfix/172 backtraces do not contain useful frames ([#172](https://github.com/scoutapp/scout_apm_node/issues/172))
- bugfix/170 agent does not reconnect ([#170](https://github.com/scoutapp/scout_apm_node/issues/170))

## [0.1.7] - 2020-03-02

### Changed
- bugfix: Fix incorrect argument to handler in express integration ([#166](https://github.com/scoutapp/scout_apm_node/issues/166))

## [0.1.6] - 2020-02-28

### Changed
- bugfix: Fix Template/Render span not being passed to core-agent ([#162](https://github.com/scoutapp/scout_apm_node/issues/162))
- bugfix: Fix unreachable core agent exception ([#161](https://github.com/scoutapp/scout_apm_node/issues/161))

## [0.1.5] - 2020-02-25

### Changed
- bugfix: Fix missing express properties ([#157](https://github.com/scoutapp/scout_apm_node/issues/157))

## [0.1.4] - 2020-02-25

### Changed
- bugfix: export expressMiddleware in scout bundle

## [0.1.3] - 2020-02-25

### Added
- feature: directly ignore transaction ([#148](https://github.com/scoutapp/scout_apm_node/issues/148))
- feature: add ignoring transaction to top level API ([#153](https://github.com/scoutapp/scout_apm_node/issues/153))

### Changed
- bugfix: trim library export ([#149](https://github.com/scoutapp/scout_apm_node/issues/149))
- bugfix: dont send traces for unknown routes ([#151](https://github.com/scoutapp/scout_apm_node/issues/151))

## [0.1.2] - 2020-02-21

### Added
- feature: Use addContext for single tags, top level scout.addContext method ([#138](https://github.com/scoutapp/scout_apm_node/issues/138))
- feature: Winston support for log-level inheritance ([#135](https://github.com/scoutapp/scout_apm_node/issues/135)

### Changed
- bugfix: custom socketPath not honored ([#139](https://github.com/scoutapp/scout_apm_node/issues/139)
- bugfix: overlapping span ordering (i.e. sql query + render) ([#140](https://github.com/scoutapp/scout_apm_node/issues/140)

## [0.1.1] - 2020-01-10
### Added
- feature: Modify dashboard send tests to send at the end ([#128](https://github.com/scoutapp/scout_apm_node/issues/128))
- feature: enable express controller exception catching ([#127](https://github.com/scoutapp/scout_apm_node/issues/127))

### Changed
- bugfix: Fix span parent nesting and add test ([#129](https://github.com/scoutapp/scout_apm_node/issues/129))

## [0.1.0] - 2015-10-06
### Added
- Initial implementation of NodeJS agent

[Unreleased]: https://github.com/scoutapp/scout_apm_node/compare/v2.2.2...HEAD
[2.2.2]: https://github.com/scoutapp/scout_apm_node/compare/v2.2.1...v2.2.2
[2.2.1]: https://github.com/scoutapp/scout_apm_node/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/scoutapp/scout_apm_node/compare/v2.1.1...v2.2.0
[2.1.1]: https://github.com/scoutapp/scout_apm_node/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/scoutapp/scout_apm_node/compare/v2.0.2...v2.1.0
[2.0.2]: https://github.com/scoutapp/scout_apm_node/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/scoutapp/scout_apm_node/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/scoutapp/scout_apm_node/compare/v0.2.3...v2.0.0
[0.2.3]: https://github.com/scoutapp/scout_apm_node/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/scoutapp/scout_apm_node/compare/v0.2.2-rc.1...v0.2.2
[0.2.2-rc.1]: https://github.com/scoutapp/scout_apm_node/compare/v0.2.2-rc.0...v0.2.2-rc.1
[0.2.2-rc.0]: https://github.com/scoutapp/scout_apm_node/compare/v0.2.1...v0.2.2-rc.0
[0.2.1]: https://github.com/scoutapp/scout_apm_node/compare/v0.2.1-rc.1...v0.2.1
[0.2.1-rc.1]: https://github.com/scoutapp/scout_apm_node/compare/v0.2.0...v0.2.1-rc.1
[0.2.0]: https://github.com/scoutapp/scout_apm_node/compare/v0.2.0-rc.0...v0.2.0
[0.2.0-rc.0]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.12...v0.2.0-rc.0
[0.1.12]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.11...v0.1.12
[0.1.11]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.11-rc.2...v0.1.11
[0.1.11-rc.2]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.11-rc.1...v0.1.11-rc.2
[0.1.11-rc.1]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.11-rc.0...v0.1.11-rc.1
[0.1.11-rc.0]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.10...v0.1.11-rc.0
[0.1.10]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.10-rc.2...v0.1.10
[0.1.10-rc.2]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.10-rc.1...v0.1.10-rc.2
[0.1.10-rc.1]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.10-rc.0...v0.1.10-rc.1
[0.1.10-rc.0]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.9...v0.1.10-rc.0
[0.1.9]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.9-rc.0...v0.1.9
[0.1.9-rc.0]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.8...v0.1.9-rc.0
[0.1.8]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.7...v0.1.8
[0.1.7]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/scoutapp/scout_apm_node/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/scoutapp/scout_apm_node/releases/tag/v0.1.0
