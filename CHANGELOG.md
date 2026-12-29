# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [Unreleased]

### Added

- `avro` exporter: new `--format [idl|avsc]` option (default `idl`, unchanged
  behavior). `--format avsc` writes native Avro JSON Schema (`.avsc`) files
  directly, one self-contained file per top-level struct, instead of AVRO IDL
  (`.avdl`). Reuses the exporter's existing struct/enum/dependency-resolution
  logic; removes the need to export `.avdl` and separately convert it with
  `avro-tools idl2schemata` to get `.avsc` output.
- `--types-overlays/-L` option for all commands supporting `--types` (except `vspec export id`). Partial types files are merged into the types tree, so headers can be defined in any of the files. Modifications of existing nodes are logged as warnings.
- `vspec diff` now emits a top-level `references` map (`{"output_type": "<struct label>"}`) on struct-typed `PROPERTY` events, declaring the dependency on the referenced struct `ENTITY`. Lets `modl sync` (ddmodl>=0.7.0) re-contract dependent properties when the referenced struct itself gets a new contract. See [diff.md](docs/diff.md#references).
- `vspec diff` now emits a top-level `property_paths` list, declaring every concrete literal runtime path (and its instance `tags`) at which each binding-eligible property occurs, including struct-field usage-site flattening and an entity instance-delta cascade. Required by `modl sync` (ddmodl>=0.8.0). See [diff.md](docs/diff.md#property_paths).
- `vspec diff` `property_paths` are now computed from the vss-tools tree (parsed and instance-expanded for both snapshots) instead of a hand-rolled expansion, so reported paths match `vspec export` output (no phantom paths for leaves declared below an instance, `instances_relation: sibling` supported). A snapshot model that cannot be expanded now fails the diff. Consistency rules between `changes` and `property_paths` are documented in [diff.md](docs/diff.md#consistency-between-changes-and-property_paths).
- `vspec diff` no longer emits `ENTITY` events for instance branches (e.g. `Vehicle.Axle.Axle1.Wheel.Left`); instances are reported only through the `instances` aspect and `property_paths`. Events anchored below an instance (`Vehicle.Foo.Red.Extra`) are re-parented to their nearest authored ancestor, so no `ENTITY` `MODIFIED` event without a prior concept is fabricated. Fixes `modl sync` failing with `No concept found with current_label ...`.
- Bumped `ddmodl` to `0.8.0`. `vspec diff`'s `instances`/`instances_added`/`instances_removed` aspects are now per-dimension maps (`{"dimension1": [...], "dimension2": [...]}`) instead of flat Cartesian-product path-string lists, matching modl's new dimension-map IR contract. The top-level `instantiate` field has been removed from `PROPERTY` events entirely — it has no representation in modl's IR anymore (previously-generated diff reports relying on it must be regenerated).



### Fixed

- `vspec compose` wrote the unit keys of `units.yaml` in lowercase (`kPa` → `kpa`), so every exporter reading the snapshot emitted lowercased units. The original key is kept now.
- `vspec diff` compares unit keys case-insensitively, so a casing-only difference between two snapshots (e.g. a snapshot written before the fix above) is not reported as a removed plus an added unit.
- `protobuf` exporter: `protoc` rejected the output if two signals of a branch had the same `allowed` value, which is the case in the VSS standard catalog. The enum values now start with the name of their enum, e.g. `SourceEnum_UNKNOWN` instead of `UNKNOWN`. The numbers are unchanged.

### Removed

Franca export removed

## 6.1

### Added

- `vspec compose` command: bundles a vspec model and all its dependencies (includes, overlays, units, quantities) into a self-contained snapshot folder. Validates the full expanded model before writing, then serialises the raw authored content faithfully — preserving `instances`, instance-level overrides, and custom struct types. See [compose.md](docs/compose.md).
- `vspec diff` command: compares two compose snapshots and reports every change (ADDED, REMOVED, MODIFIED) as structured JSON. Detects renames via the `fka` field and cascades them to child nodes automatically. See [diff.md](docs/diff.md).
- `includes` now supported as property as an alternative to `#include`
- New attribute `instances_relation` to support sibling relationship
- qudt supported for units
- Avro exporter added
- VHAL exporter added

### Changed

- **Breaking**: Unit descriptions (`unit` field) must now be globally unique across all quantities. Previously accepted duplicate unit descriptions in `units.yaml` will now fail validation with a clear error message identifying the conflicting unit keys.
- **Breaking**: `vspec export id` now writes struct/type static UIDs to `--types-output` (or, if omitted, to a file named `structs_<output>` next to `--output`) instead of merging them into the main `--output` file. Previously, using `--types` produced a vspec with two top-level roots that other tools cannot load.
- Enhanced `s2dm` exporter that provides increased traceability of the performed mapping, reporting name conversions, correspondences, etc.
- Minimum Python version is now 3.11


## 6.0

### Changed

- `uuid` handling. As the tool [vspec2id](docs/id.md) has been added the VSS-project has agreed that there no longer is a need to support
  the legacy `uuid` functionality.
- The parameters `--uuid`/`--no-uuid` are now removed.
- Columns (or similar) for UUID in generated output has also been removed. An exception is binary output which still contain a byte for UUID, however always 0.

### Added

- `plantuml` exporter
- `ROS 2 Interface` exporter
- `s2dm` exporter

### Removed

 - vspec2ttl removed
- `graphql` exporter

## 5.0

### Major restructure of repository structure and CLI

The vss-tools repository content structure and CLI has changed significantly
For more information see [vspec documentation](docs/export.md)

### Change in UUID handling.

As the tool [vspec2id](docs/id.md) has been added the VSS-project has agreed that there no longer is a need to support
the legacy uuid functionality.

- The parameter `--uuid` is now deprecated and a warning is given if used.

_No warning given any longer if `--no-uuid` is used due to refactored cli interface_

### Tools installed as binaries without `.py` extension

The project has been switched to poetry and all tools are available in your PATH once vss-tools is installed via pip.

### Logging arguments

General args have been extended with logging arguments `--log-level` and `--log-file`.

## SAMM Exporter added

See [documentation](https://github.com/COVESA/vss-tools/blob/master/docs/samm.md)

## APIGEAR Exporter added

See [documentation](https://github.com/COVESA/vss-tools/blob/master/docs/apigear.md)

## 4.2

No significant changes in vss-tools

## 4.1

### Struct support in vspec2ddsidl

The vspec2ddsidl tool now supports structs

### Jsonschema tool added

A new tool vspec2jsonschema has been added

### Id generator tool added

A new tool vspec2id has been added. It can be used to generate and maintain unique identifiers for signals.

### Unit files and quantity files

A new syntax has been introduced for unit files. The old syntax is still supported.
Domains have now been renamed to Quantities.
In addition to this a quantity file format has been defined, and the tool will inform
if units refer to a quantity that has not been defined an information message will be printed.

## 4.0

### Struct support feature

In VSS-Tools 4.0 structs are supported in the following exporters:

- JSON
- Yaml
- CSV
- Protobuf

Other exporters do not support structs.

It is possible to use specify muliple type files with `--types`, and to use types in combination with overlays.
For more information see [vspec documentation](docs/export.md)

### Change in UUID handling.

For VSS-Tools 4.0 the following behavior is implemented:

- By default no UUIDs are generated.
- The parameter `--no-uuid` is now considered deprecated, and a warning is given if `--no-uuid` is used.
- No warning is given if neither `--uuid` nor `--no-uuid` is used.
- If both `--uuid` and `--no-uuid` is used an error is given.

### Default unit file removed from vss-tools

The default unit file `config.yaml`
has been removed from VSS-tools. This means that either a file `units.yaml` in the same directory as the `*.vspec`
file must exist, or a unit file must be specified by `-u`.
From now on, if new units are needed for the VSS catalog they shall be added to the
[VSS catalog file](https://github.com/COVESA/vehicle_signal_specification/blob/master/spec/units.yaml).

## 3.1

[Complete release notes including VSS-Tools changes](https://github.com/COVESA/vehicle_signal_specification/releases/tag/v3.1)

### Struct Support

Support for defining signals with struct type added.
For VSS 3.1 as experimental feature only supported by JSON exporter.
For more information see [vspec documentation](docs/export.md)

### Change in UUID handling.

As of today most tools in this repository add UUIDs to generated output by default. An parameter `--no-uuid` exists to suppress output of UUIDs.
It has been decided in VSS-project to change default behavior so that default is to not generate UUIDs.
The change will be gradually introduced over multiple releases.

For VSS-Tools 3.1 the following behavior is implemented:

- Generation of UUIDs is still default.
- A new parameter `--uuid` has been introduced to explicitly request that UUIDs shall be generated.
- If neither `--uuid` nor `--no-uuid` is used a warning will be given informing that default behavior will change in the future.
- If both `--uuid` and `--no-uuid` is used an error will be given.

### The tools vspec2c and vspec2ocf are now obsolete

The tools vspec2c and vspec2ocf in the contrib folder has been moved to the obsolete folder.
The background is that they have been broken for a long period and no one has volunteered to fix them.

### Support for specifying unit files

Add new parameter `-u` has been introduced, see [documentation](https://github.com/COVESA/vss-tools/blob/master/docs/export.md#handling-of-units).
Use of default unit file deprecated.
At the same time a unit file has been added to [VSS](https://github.com/COVESA/vehicle_signal_specification/blob/master/spec/units.yaml),
allowing VSS tooling to control their own units rather than relying on units in VSS-tools.
Default behavior for units have changed, if there is a file `units.yaml` in the same directory as the `*.vspec`
file it will be used, only if not existing `config.yaml` in vss-tools will be used.

## 3.0

[Complete release notes including VSS-Tools changes](https://github.com/COVESA/vehicle_signal_specification/releases/tag/v3.0)

### Overlay Support

Overlays introduced to allow customization of VSS. See [documentation](https://covesa.github.io/vehicle_signal_specification/rule_set/overlay/).
See [vss-tools documentation](https://github.com/COVESA/vss-tools/blob/master/docs/export.md) on how to include overlays when transforming VSS.
