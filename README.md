# svc-plus Scoop Bucket

Official [Scoop](https://scoop.sh) bucket for **svc.plus** / **ai-workspace-lab** Windows applications (`xconnect`, `xworkmate`, and related tools).

Manifests in this repository are automatically synchronized by [`ai-workspace-lab/distribution`](https://github.com/ai-workspace-lab/distribution).

## Usage

### Global (GitHub / `repo.svc.plus`)

Add the bucket directly from GitHub:

```powershell
scoop bucket add svc-plus https://github.com/ai-workspace-lab/scoop-bucket
```

Or via the global Dumb-HTTP Git mirror:

```powershell
scoop bucket add svc-plus https://repo.svc.plus/scoop/bucket.git
```

### Mainland China Mirror (`cn-repo.svc.plus`)

For faster downloads in Mainland China (using `cn-dl.svc.plus` artifact URLs when available):

```powershell
scoop bucket add svc-plus https://cn-repo.svc.plus/scoop/bucket.git
```

### Install Applications

```powershell
scoop install svc-plus/xconnect
scoop install svc-plus/xworkmate
```

### Update Applications

```powershell
scoop update
scoop update xconnect xworkmate
```

## Notes

- **Global bucket**: references `dl.svc.plus` or GitHub Releases binary URLs.
- **CN mirror (`cn-repo.svc.plus/scoop/bucket.git`)**: references `cn-dl.svc.plus` binary URLs when synced, falling back cleanly when a release binary is not yet mirrored.
- See [`ai-workspace-lab/distribution`](https://github.com/ai-workspace-lab/distribution) for APT, YUM/DNF, Homebrew, WinGet, and one-line installer scripts (`install.ps1` / `install.sh`).

## License

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

- **Primary License**: [Apache-2.0](LICENSE)
- **Supplemental Addendum**: [NO CLAUDE License (`MITNC-1.0`)](LICENSE-MITNC-1.0) (upstream reference: <https://github.com/the-shop/mitnc>)
- **SPDX Expression**: `Apache-2.0 AND LicenseRef-MITNC-1.0`

The supplemental `MITNC-1.0` addendum applies to Shipyard original works and modifications only. It is a source-available addendum (not OSI-approved open source); existing upstream and third-party license notices remain intact.
