# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.1] - 2026-12-28

### Fixed

- Correct the Hermes decompiler requirement to the maintained `hermes-dec>=0.1.8` release so clean installs resolve normally.

### Changed

- Remove unused `frida-tools`, `qark`, and `mypy` dependencies; Frida uses the Python API directly and Qark remains an external CLI prerequisite.
