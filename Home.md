# Transf-ORM-CLI Wiki

Welcome to the Transf-ORM-CLI documentation! This wiki contains comprehensive guides, tutorials, and reference documentation for using and contributing to Transf-ORM-CLI.

## Contents

### Getting Started

- [[Installation]] - How to install Transf-ORM-CLI
- [[Quick Start]] - Get up and running in minutes
- [[Basic Usage]] - Common commands and workflows

### Documentation

- [[Configuration]] - Configure your ORM transformations
- [[Command Reference]] - Complete list of CLI commands
- [[Schema Transformation]] - Understanding schema transformations
- [[Database Support]] - Supported databases and versions

### Technical Documentation

- [Technical Documentation](Technical-Documentation) - Deep-dive docs on the implementation (architecture, Pivot IR, importers, CLI)

### Guides

- [[Advanced Configuration]] - Complex transformation scenarios
- [[Custom Plugins]] - Create custom transformation plugins
- [[Performance Tuning]] - Optimize your transformations
- [[Troubleshooting]] - Common issues and solutions

### Contributing

- [[Contributing Guide]] - How to contribute to the project
- [[Development Setup]] - Set up your development environment
- [[Roadmap]] - Planned features and improvements

## Quick Links

- [GitHub Repository](https://github.com/Transf-ORM/Transf-ORM-CLI)
- [Report an Issue](https://github.com/Transf-ORM/Transf-ORM-CLI/issues)
- [[Maintainers]] - Who to contact for different components
- [Security Policy](https://github.com/Transf-ORM/Transf-ORM-CLI/blob/main/SECURITY.md)
- [License](https://github.com/Transf-ORM/Transf-ORM-CLI/blob/main/LICENSE)

## Features

**Schema Import**
Parses Prisma schemas into a universal intermediate representation, the [Pivot IR](Pivot-IR)

**Type-Safe**
Built with Rust for reliability and performance

**Lossless by Design**
Unrecognized ORM-specific attributes are preserved in `OrmMetadata.unknown_features`
instead of being dropped

See [Vision](Vision) for what's planned beyond this (multi-ORM support, code generation,
a SaaS platform).

## Latest Release

For information about the latest release, features, and changes, please check the [GitHub Releases](https://github.com/Transf-ORM/Transf-ORM-CLI/releases) page.

## Getting Help

- Check the [[Troubleshooting]] page
- [Search existing issues](https://github.com/Transf-ORM/Transf-ORM-CLI/issues)
- [Open a discussion](https://github.com/Transf-ORM/Transf-ORM-CLI/discussions)