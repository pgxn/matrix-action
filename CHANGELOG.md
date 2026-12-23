# Changelog

All notable changes to this project will be documented in this file. It uses the
[Keep a Changelog] format, and this project adheres to [Semantic Versioning].

  [Keep a Changelog]: https://keepachangelog.com/en/1.1.0/
  [Semantic Versioning]: https://semver.org/spec/v2.0.0.html
    "Semantic Versioning 2.0.0"

## [v0.1.3] — 2026-12-23

### 🪲 Bug Fixes

*   Fixed a but where an update removed platforms from `platforms.json` due to
    a lack of error checking when fetching the list. `update_list.js` now
    raises an error if an attempt to fetch an HTTP resource fails. Thanks to
    @jsc0218 for the report (#2).

  [v0.1.3]: https://github.com/pgxn/postgres-action/compare/v0.1.2...v0.1.3

## [v0.1.2] — 2026-12-15

### 🆙 Dependencies

*   Upgraded the Ubuntu ARM runner from `ubuntu-24.04-arm` to
    `ubuntu-26.04-arm`.

  [v0.1.2]: https://github.com/pgxn/postgres-action/compare/v0.1.1...v0.1.2

## [v0.1.1] — 2026-09-26

The theme of this release is *Pasto.*

### 🏗️ Build Setup

*   Renamed the action on the Marketplace to "PGXN Matrix Action", as the
    previous name was meant as a placeholder.

  [v0.1.1]: https://github.com/pgxn/postgres-action/compare/v0.1.0...v0.1.1

## [v0.1.0] — 2026-09-25

The theme of this release is *Comprehensiveness.*

### ⚡ Improvements

*   First release
*   Assembles matrix for Linux, macOS, and Windows GitHub runners
*   Updates daily based on canonical Postgres packaging sources for versions
*   Filter on versions, release status, OS, architecture

### 🏗️ Build Setup

*   Made it a GitHub Action!

### 📚 Documentation

*   Wrote a [README]

  [v0.1.0]: https://github.com/pgxn/postgres-action/compare/a5b67e0...v0.1.0
  [README]: README.md
