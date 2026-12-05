# xlib-go

A collection of reusable Go libraries for systems programming, networking, and protocol implementation.

This repository contains independent packages designed to complement the Go standard library. The primary goals are simplicity, portability, minimal dependencies, and reusable APIs.

## Design Goals

- Standard library–first design
- Minimal external dependencies
- Cross-platform support where practical
- Low-allocation and zero-copy implementations where appropriate
- Small, focused, and composable packages
- Reusable infrastructure without application-specific logic

## Documentation

Package documentation is available on [pkg.go.dev](https://pkg.go.dev/github.com/xtaci/xlib-go), or simply browse the source code.

## Stability

We keep the public API/ABI stable within the same major version.

Experimental or rapidly evolving code lives in `unstable` packages or at [rbqvq/lib](https://github.com/rbqvq/lib) or [CoiaPrant/lib](https://gitlab.com/CoiaPrant/lib), where compatibility is not guaranteed.

## Installation

```bash
go get github.com/xtaci/xlib-go
```

## License

Unless otherwise specified, this repository is licensed under the MIT/BSD 3-Clause License. See the `LICENSE` file for details.

Some source files may include bundled or derived code from third-party projects. Such files retain their original license headers where required. If a source file does not contain an explicit license header, refer to the `LICENSE` file in the corresponding bundled upstream source (if present). Otherwise, the repository's top-level `LICENSE` applies.

Known third-party licenses used within this repository include:

- BSD 3-Clause
- MIT
