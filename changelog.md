# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Added
- CLI help message support via `-h`, `-?`, `--help`.
- CLI usage description in `ShowHelp()` method.

### Changed
- Refactored command-line argument parsing to be position-independent.
- Arguments starting with `-` are treated as options.
- Non-option arguments are interpreted as file paths (Source, then Destination).
