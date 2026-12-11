# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 2.0.0

### Breaking Changes
- Funcky.Money now depends on `Funcky` 4.x (`[4.0.0, 5.0.0)`). Funcky 4 contains breaking changes,
  so consumers have to upgrade to Funcky 4 together with this release.

### Internal
- Tests use `Funcky.Xunit` 3.0.0 (`FunctionalAssert` was replaced by `Assert` extensions).
- Updated `Microsoft.SourceLink.GitHub` to 11.0.101 to resolve a vulnerable transitive
  `Microsoft.Build.Tasks.Git` dependency (GHSA-23fw-v26w-5fgq).
- The build now uses the .NET 11 SDK (`global.json` 11.0.101); target frameworks are unchanged.
- Packages are published by CI like in Funcky: nightlies from `main` to GitHub Packages,
  releases from version tags (e.g. `2.0.0`) to nuget.org via Trusted Publishing.
- Fixed the package's project and repository URLs, which pointed to the Funcky repository.

## 1.4.0

### Changed
- Money division is now implemented directly instead of as the inverse of a multiplication,
  which avoids the intermediate rounding/precision loss of the previous approach.
- Target frameworks are now `net10.0` and `netstandard2.0` (the `net6.0` target was dropped;
  consumers on older runtimes are still covered by `netstandard2.0`).
- Updated dependencies, most notably `Funcky` 3.6.0.

### Internal
- Switched to NuGet's built-in Central Package Management (`Directory.Packages.props`).
- The ISO 4217 source generator now uses a fully cacheable incremental pipeline.
- General modernization (primary constructors, collection expressions, sealed types).

## 1.1.0

## 1.0.1

## 1.0.0
