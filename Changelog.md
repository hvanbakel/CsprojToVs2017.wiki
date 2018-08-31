# Changelog
The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Added
- New `dotnet migrate-2017` CLI (can be also used as high-level library)
- `ITransformationSet` interface and noop implementation
- `BasicReadTransformationSet` that contains the bare minimum to operate
- `ChainTransformationSet` that allows chaining multiple sets
- `Vs15TransformationSet` that contains all implemented transformations
- `TargetTransformationExecutionMoment` enum (`Normal`/`Early`/`Late`)
- `ITransformationWithDependencies` and `ITransformationWithTargetMoment`
- "`AppContainerExe`" `OutputType` support

### Changed
- Refactor `ProjectConverter.TransformationsToApply()` to do topological sort (ordering) on a transformation graph by stages

### Deprecated
- Old `Project2015To2017.Console` CLI is inferior in the set of features and their quality
- `ProjectConverter.Convert(string)` was an attempt to make almighty library entrypoint

### Removed
- `<SolutionDir />` is not simplified away anymore due to issues it causes

### Fixed
- TFVC file writeability issue
- Known CLI issues are all fixed in new CLI
- NuGet name casing across the project
- Flaky test due to existence of temporary file