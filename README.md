# scoop-bucket

[![CI](https://github.com/PleaseDont/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/PleaseDont/scoop-bucket/actions/workflows/ci.yml)
[![Excavator](https://github.com/PleaseDont/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/PleaseDont/scoop-bucket/actions/workflows/excavator.yml)

A curated [Scoop](https://scoop.sh) bucket for Windows. Manifests are validated by CI and checked for upstream updates automatically with GitHub Actions.

## Installation

Install [Scoop](https://scoop.sh) first, then add this bucket and install a package:

```pwsh
scoop bucket add scoop-bucket https://github.com/PleaseDont/scoop-bucket
scoop install scoop-bucket/nsh
```

Replace `nsh` with any manifest name listed in [Available software](#available-software).

## Updating

```pwsh
scoop update            # Update Scoop and all bucket manifests
scoop update nsh        # Update a single installed package
scoop update *          # Update all installed packages
```

## Available software

| Manifest | Description | Upstream |
| --- | --- | --- |
| `nsh` | Command-line tools and runtimes for building Native Shell apps with TSX and Rust. | [longbridge/nsh](https://github.com/longbridge/nsh) |
| `cat-mail` | Fast, native Rust email client for Linux, macOS, and Windows, with a CLI and local MCP server for AI agents. | [yangkx1024/cat-mail](https://github.com/yangkx1024/cat-mail) |
| `clash-lite` | Lightweight desktop proxy client built with Rust, NSH, and Concord. Source is available for noncommercial use. | [ClashLite/Clash-Lite](https://github.com/ClashLite/Clash-Lite) |
| `dbdelve` | Fast and lightweight database client made with Rust and GPUI. | [ShayanAbbas1/dbdelve](https://github.com/ShayanAbbas1/dbdelve) |

## Automation

- **Excavator** checks upstream releases every 4 hours and updates manifests when a new version is available.
- **CI** runs the bucket tests on every push and pull request.

Each package is distributed under its own upstream license; see the individual manifest for details.
