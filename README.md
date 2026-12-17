# Mifos Build Conventions - Plugins

A suite of Gradle plugins for standardized project layouts and builds low configuration requirements.

[![License](https://img.shields.io/badge/License-MPL--2.0-blue.svg)](LICENSE)

## Branches

- `dev` is the active development branch — all PRs should target `dev`.
- `main` holds released versions.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and our [Code of Conduct](CODE_OF_CONDUCT.md).

## Building the entire project
```bash
./gradlew clean build publish
```

## Profiling Gradle Builds
```bash
./gradlew build --profile
```

## Generate the documentation
```bash
./gradlew asciidoctorZip
```
