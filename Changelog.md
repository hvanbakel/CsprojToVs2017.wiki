# Changelog
The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Added
- New `dotnet migrate-2017` CLI (can be also used as high-level library)
- `--verbosity` option in new CLI (`dotnet migrate-2017 -v diag <command>`)
- Evaluation mode in new CLI (`dotnet migrate-2017 evaluate`)
- `--force-transformations` option in new CLI
- `ITransformationSet` interface and noop implementation
- `BasicReadTransformationSet` that contains the bare minimum to operate
- `ChainTransformationSet` that allows chaining multiple sets
- `Vs15TransformationSet` that contains all implemented transformations
- `TargetTransformationExecutionMoment` enum (`Normal`/`Early`/`Late`)
- `ITransformationWithDependencies` and `ITransformationWithTargetMoment`
- "`AppContainerExe`" `OutputType` support
- `IEnumerable<Project> ProjectConverter.ProcessSolutionFile(Solution)`
- `Project ProjectConverter.ProcessProjectFile(FileInfo, Solution, [ProjectReference])`
- `IReadOnlyList<string> Solution.UnsupportedProjectPaths` property (filled by `SolutionReader`)
- `IReadOnlyList<string> ConversionOptions.ForceDefaultTransforms` property

### Changed
- Refactor `ProjectConverter.TransformationsToApply()` to do topological sort (ordering) on a transformation graph by stages
- `--output-path` is now `--old-output-path` in new CLI
- `--assembly-info` is now `--keep-assembly-info` in new CLI
- Change internal method naming, some methods are public now
- New CLI does **not** do recursive `*.csproj` conversion by default
- New CLI allows glob patterns, like `**\*.sln` to process all solution files in all subdirectories

### Deprecated
- Old `Project2015To2017.Console` CLI is inferior in the set of features and their quality
- `ProjectConverter.Convert(string)` was an attempt to make almighty library entrypoint

### Removed
- `<SolutionDir />` is not simplified away anymore due to issues it causes

### Fixed
- TFVC file writeability issue
- Simplification issues on unsupported conditional properties
- Missing `<GenerateAssemblyInfo>false</GenerateAssemblyInfo>` property when multiple _AssemblyInfo_ files are present (regression)
- Known CLI issues are all fixed in new CLI
- NuGet name casing across the project
- Flaky test due to existence of temporary file