[![Readme Card](https://github-readme-stats-fast.vercel.app/api/pin/?username=cyclone-github&repo=github_stats&theme=gruvbox)](https://github.com/cyclone-github/github_stats/)

[![GitHub issues](https://img.shields.io/github/issues/cyclone-github/github_stats.svg)](https://github.com/cyclone-github/github_stats/issues)
[![License](https://img.shields.io/github/license/cyclone-github/github_stats.svg)](LICENSE)
[![GitHub release](https://img.shields.io/github/release/cyclone-github/github_stats.svg)](https://github.com/cyclone-github/github_stats/releases)
[![Go Reference](https://pkg.go.dev/badge/github.com/cyclone-github/github_stats.svg)](https://pkg.go.dev/github.com/cyclone-github/github_stats)
[![CI](https://github.com/cyclone-github/github_stats/actions/workflows/deps-ci.yml/badge.svg?branch=main)](https://github.com/cyclone-github/github_stats/actions/workflows/deps-ci.yml)

# Cyclone's GitHub Stats

CLI tool written in Go to retrieve and track GitHub statistics for your favorite user repositories.

![image](https://i.imgur.com/4pBNN6K.png)

## Installation

GitHub Stats can be downloaded as a ready-to-use executable or compiled from source code using Go.

### Option 1: Download the latest release (recommended for most users)

Download: https://github.com/cyclone-github/github_stats/releases/latest

### Option 2: Install using Go

```bash
go install -trimpath -ldflags="-s -w" github.com/cyclone-github/github_stats@latest
```

### Option 3: Install the latest development version using Go

```bash
go install -trimpath -ldflags="-s -w" github.com/cyclone-github/github_stats@main
```

### Features:

- Tool to retrieve GitHub stats for your favorite user repositories
- Displays stars, watchers, forks and open issues
- Tracks changes in repository statistics between runs
- Add users for quickly recalling favorite GitHub repositories
- Option to remove users you no longer wish to keep track of
- Stores user configuration in `config.json`
- Supports caching and GitHub API rate limit detection
- Supports Linux, Windows and macOS

### Usage Examples:

```bash
./github_stats.bin
```

Follow the interactive prompts.

### Supported Options:

| Option | Description |
| --- | --- |
| `-version` | Display program version |
| `-help` | Display help |

### Compile from source:

Requirements:

- Git
- Go (see [go.mod](go.mod) for the required version)

```bash
git clone https://github.com/cyclone-github/github_stats.git
cd github_stats
go build -trimpath -ldflags="-s -w" -o github_stats .
```

To compile and install:

```bash
go install -trimpath -ldflags="-s -w" .
```

Compile from source code how-to:
- https://github.com/cyclone-github/scripts/blob/main/intro_to_go.txt

### Changelog:

- v0.3.0-2023-10-13; fixed watchers; added cache and rate limiting support
- v0.2.11; initial GitHub release
- See [Releases](https://github.com/cyclone-github/github_stats/releases) for version history.

### References:

- [GitHub REST API](https://docs.github.com/en/rest)
- [GitHub REST API Rate Limits](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)

### License:

GNU General Public License v2.0.

- Do not plagiarize, remove copyright notices, claim my work as your own, or redistribute any content in violation of the GPL v2.0 License.
- See [LICENSE](LICENSE) for licensing information.

If you find this tool useful, please consider giving this repository a star.
