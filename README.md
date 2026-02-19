# Shell Scripts

![Bash](https://img.shields.io/badge/Bash-%3E%3D4.0-green?logo=gnubash)
![License](https://img.shields.io/badge/License-MIT-green)
![ShellCheck](https://img.shields.io/badge/ShellCheck-Passing-brightgreen)
![Scripts](https://img.shields.io/badge/Scripts-15-blue)

Production-quality shell scripts for DevOps operations. Features structured logging, error handling, argument parsing, dry-run modes, and idempotent execution. All scripts are ShellCheck-verified.

## Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Scripts](#scripts)
- [Quick Start](#quick-start)
- [Common Features](#common-features)
- [Configuration](#configuration)
- [Testing](#testing)
- [Contributing](#contributing)
- [License](#license)

## Overview

Every script follows these standards:

- `#!/usr/bin/env bash` shebang
- `set -euo pipefail` strict mode
- Structured logging with timestamps
- Error handling with trap and cleanup
- Help/usage via `-h` or `--help`
- Argument parsing
- Dry-run mode where applicable
- ShellCheck verified (zero warnings)

## Prerequisites

- Bash >= 4.0
- Standard Unix utilities
- Script-specific dependencies in each `--help`

## Project Structure

```
shell-scripts/
├── scripts/
│   ├── backup-database.sh
│   ├── restore-database.sh
│   ├── ssl-check.sh
│   ├── disk-cleanup.sh
│   ├── log-rotate.sh
│   ├── health-check.sh
│   ├── deploy.sh
│   ├── rollback.sh
│   ├── secrets-rotate.sh
│   ├── k8s-debug.sh
│   ├── docker-cleanup.sh
│   ├── system-info.sh
│   ├── benchmark.sh
│   ├── security-audit.sh
│   └── sync-files.sh
├── lib/
│   ├── logging.sh
│   ├── colors.sh
│   └── common.sh
├── tests/
│   ├── test_backup.sh
│   └── run_tests.sh
├── .shellcheckrc
├── Makefile
└── README.md
```

## Scripts

| Script | Description | Dry-run | Idempotent |
|--------|-------------|:-------:|:----------:|
| **backup-database.sh** | PostgreSQL/MySQL backup with rotation | ✅ | ✅ |
| **restore-database.sh** | Database restore with verification | ✅ | - |
| **ssl-check.sh** | TLS certificate expiration check | N/A | ✅ |
| **disk-cleanup.sh** | Safe disk cleanup (logs, caches, temp) | ✅ | ✅ |
| **log-rotate.sh** | Custom log rotation with compression | ✅ | ✅ |
| **health-check.sh** | Multi-service health verification | N/A | ✅ |
| **deploy.sh** | Generic deployment with pre/post hooks | ✅ | ✅ |
| **rollback.sh** | Rollback with health verification | ✅ | - |
| **secrets-rotate.sh** | Secrets rotation (Vault/K8s/cloud) | ✅ | - |
| **k8s-debug.sh** | K8s pod troubleshooting | N/A | ✅ |
| **docker-cleanup.sh** | Docker resource pruning | ✅ | ✅ |
| **system-info.sh** | System information collection | N/A | ✅ |
| **benchmark.sh** | Basic system benchmark | N/A | ✅ |
| **security-audit.sh** | Basic security audit | N/A | ✅ |
| **sync-files.sh** | Rsync wrapper with logging | ✅ | ✅ |

## Quick Start

```bash
chmod +x scripts/*.sh

./scripts/ssl-check.sh --domains example.com,api.example.com
./scripts/disk-cleanup.sh --dry-run --min-age 30
./scripts/backup-database.sh \
  --type postgresql \
  --host localhost \
  --database myapp \
  --output /backups/ \
  --retention 30
```

## Common Features

### Logging

```
[2024-01-15 10:30:45] [INFO] Starting backup of database 'myapp'
[2024-01-15 10:30:46] [WARN] Disk usage above 80%
[2024-01-15 10:31:00] [ERROR] Connection refused to host 'db.example.com'
```

### Error Handling

```bash
#!/usr/bin/env bash
set -euo pipefail

cleanup() {
  local exit_code=$?
  rm -f "${TEMP_FILE:-}"
  exit "$exit_code"
}
trap cleanup EXIT ERR INT TERM
```

## Configuration

Scripts can be configured via:

1. **Command-line arguments** (highest priority)
2. **Environment variables** (prefixed with `SCRIPT_`)
3. **Config file** (`~/.config/devops-scripts/config`)

## Testing

```bash
make test
make lint
```

## Contributing

1. Fork the repository
2. Follow the script template pattern
3. Ensure ShellCheck passes
4. Submit a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
