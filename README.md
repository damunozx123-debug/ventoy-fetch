![VENTOY FETCH | Ice in Silicon banner](assets/ice-in-silicon/readme-banner.svg)

# Ventoy Fetch

## Repository status — 25 December 2026

Default-branch source reviewed at [`9ff62b31be6c`](https://github.com/damunozx123-debug/ventoy-fetch/commit/9ff62b31be6c72f015c4dbf9f3bd103617c63640). Recorded push CI: [CLI verification and catalog screenshot](https://github.com/damunozx123-debug/ventoy-fetch/actions/runs/41768991188) — success. Package metadata declares version 7.0.1. Source is available on master; no GitHub release assets are listed. The single-command installer and CLI CI are merged, but device compatibility and availability of individual upstream ISO sources require live checks.

## One-action install (Termux / Linux)

**Recommended:** In Termux, paste this once:

```bash
curl -fsSL https://raw.githubusercontent.com/damunozx123-debug/ventoy-fetch/master/install.sh | bash
```

The installer acquires required system packages, handles the Android storage-permission prompt, copies the Python-standard-library application into private writable storage, and launches its interactive selector. It does **not** compile source or require pip, a ZIP extractor or chmod. Review [install.sh](install.sh) before executing the remote script. For offline checkouts: `bash install.sh`.

Subsequent launches: `~/.local/bin/ventoy-fetch --gui`. Optional aria2, GPG, YAML and Termux:API integrations remain optional; they are not downloaded when unused.


> **👋 Meet the maker:** I'm [Daniel Munoz](https://github.com/damunozx123-debug/ventoy-fetch/blob/master/PORTFOLIO.md), an Auckland-based Linux/Android problem-solver open to [**junior IT opportunities**](mailto:damunozx123@gmail.com?subject=IT%20work%20opportunity), [**paid troubleshooting**](https://github.com/damunozx123-debug/ventoy-fetch/blob/master/WORK_WITH_ME.md) and contributor or investment discussions. [**See the project shelf →**](https://github.com/damunozx123-debug/ventoy-fetch/blob/master/PROJECTS.md)
**🚀 [Download source ZIP](https://github.com/damunozx123-debug/ventoy-fetch/archive/refs/heads/master.zip)** · **[Try the setup guide](#quick-start)** · **[Report a bug](https://github.com/damunozx123-debug/ventoy-fetch/issues)** · ⭐ **[Star this repository](https://github.com/damunozx123-debug/ventoy-fetch)** if it helped you.

*Source ZIP is Python code for Termux, not an installable Android APK; follow the setup instructions below.*


**Build a recovery or multiboot ISO collection directly from Termux.**

A Python utility for discovering, selecting, downloading and verifying operating-system and recovery ISOs for [Ventoy](https://www.ventoy.net/) USB drives. Designed for Android + Termux, including situations where a desktop computer is unavailable.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![Platform](https://img.shields.io/badge/Platform-Android%20%2F%20Termux-2d8a68) ![Version](https://img.shields.io/badge/Version-7.0.1-84d7ff) ![Status](https://img.shields.io/badge/Status-source%20available-75879a)

## At a glance

| Capability | What you get |
| --- | --- |
| **Touch-friendly selection** | `--gui` opens a checkbox interface when `dialog` is available, with built-in text selection as a fallback |
| **Resumable downloads** | Optional `aria2`, concurrent jobs, retry with backoff and resume support |
| **Integrity reporting** | SHA-256/SHA-512 and GPG verification where upstream checksums/signatures are published |
| **Flexible collections** | Filter by role such as `pentest`, `recovery` or `distros` |
| **Phone-aware operation** | Optional Termux wake-lock, notifications and battery checks |
| **Audit trail** | JSON manifest recording downloads, hashes and whether verification was possible |

> **Safety and transparency:** A download without a trustworthy upstream checksum is marked **unverified**, not silently treated as safe. This tool downloads ISOs; it does **not** partition or flash drives automatically.

## Quick start

In Termux, from the cloned repository:

```sh
pkg install python curl -y
termux-setup-storage
python3 ventoy_fetch.py --list
python3 ventoy_fetch.py --gui
```

For a no-download inspection first:

```sh
python3 ventoy_fetch.py --dry-run
```

## Main commands

```sh
python3 ventoy_fetch.py                 # fetch all supported automatic sources
python3 ventoy_fetch.py --gui           # choose images interactively
python3 ventoy_fetch.py --role pentest  # limit selection to one role
python3 ventoy_fetch.py --list          # show sources and available roles
python3 ventoy_fetch.py --dry-run       # resolve metadata; do not download
python3 ventoy_fetch.py --verify-only   # verify already downloaded files
```

Useful options:

| Option | Behaviour |
| --- | --- |
| `--output-dir PATH` | Destination folder (default via config or `~/storage/shared/Ventoy`) |
| `--jobs N` | Concurrent download count, default **3** |
| `--downloader {auto,curl,aria2}` | Choose the download backend |
| `--force` | Re-fetch when you explicitly want to |
| `--no-wake-lock` | Do not request a Termux wake-lock |
| `--no-notify` | Do not use Termux notifications |

## Optional packages

| Package | Additional functionality |
| --- | --- |
| `aria2` | Parallel/multiconnection downloads |
| `gnupg` | Best-effort verification of published `.asc` / `.sig` signatures |
| `pyyaml` | Support for `config.yaml` |
| `dialog` | Terminal checklist interface |
| `termux-api` and the Termux:API app | Wake-lock, notifications and battery checks |

The tool detects optional packages. Their absence should not prevent the built-in basic CLI workflow.

## ISO catalog

Available sources are resolved at runtime where possible; published sizes below are **approximate** and may change.

| Source | Role / purpose | Approximate size |
| --- | --- | ---: |
| Kali Linux | Security and pentesting | 4.5 GB |
| Parrot OS (Security) | Security and pentesting | 4 GB |
| CAINE | Forensics | 4 GB |
| Arch Linux | General Linux | 1.2 GB |
| Ubuntu Desktop LTS | General Linux | 5.4 GB |
| SystemRescue | Recovery | 1.4 GB |
| Clonezilla | Backups / recovery | 500 MB |
| GParted Live | Partitioning | 700 MB |
| Boot-Repair-Disk | Boot repair | 1 GB |
| Rescatux | Boot repair | 700 MB |
| Super Grub2 Disk | Boot repair | 20 MB |
| Ultimate Boot CD | Diagnostics | 1 GB |
| DBAN | Drive wiping | 20 MB |
| ShredOS | Drive wiping | 30 MB |
| Hiren's BootCD PE | Windows recovery | Manual download |

**Hiren's BootCD PE** is manual-only because the project does not rely on third-party mirrors to guess at an installer URL. For the live list, run `--list`.

## Configuration

Place a `config.json` (or `config.yaml` when PyYAML is installed) beside the script. See [config.example.json](config.example.json). Command-line flags override the corresponding config defaults.

```json
{
  "output_dir": "/sdcard/Ventoy",
  "jobs": 3,
  "downloader": "auto",
  "wake_lock": true,
  "notify": true
}
```

## Verification and manifest

Each run maintains `ventoy_fetch_manifest.json` in the output directory. It records which files completed or failed, their associated status and available hashes/signatures. `--verify-only` rechecks local files without downloading new images.

Verification depends on what publishers actually provide. A file may be explicitly labelled **unverified** if no upstream checksum or signature is available. Always prefer official publisher download channels.

## Copy to Ventoy

After downloading and checking images, copy the finished `.iso` files to the filesystem on a correctly prepared Ventoy USB drive. Ventoy can boot supported images found on that drive without needing to flash each ISO individually.

This tool does **not** create a Ventoy partition layout, bypass device permissions or erase disks. Double-check the destination, particularly for drive-wiping ISO images.

## Contributing and project files

- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md)
- [Python project metadata](pyproject.toml)
- [Tests](tests/)
- [Configuration example](config.example.json)

Maintained by [Daniel Munoz](https://github.com/damunozx123-debug). The readme describes source functionality, not a claim that every upstream download endpoint has recently been tested.


## Behind the project

<img src="assets/creator-avatar.svg" width="112" alt="Relaxed penguin engineer mascot" align="right"/>

I'm Dan, an independent developer experimenting with Linux, Android/Termux, automation and practical modifications. I like building tools that make complicated tasks easier. The penguin is my creator mascot, not a claim of project certification or endorsement.

## Install guides and real CLI screenshot

- [Termux step-by-step installation](docs/INSTALL_TERMUX.md)
- [Screenshot provenance and capture guide](docs/SCREENSHOTS.md)
- [CLI installer verification workflow](.github/workflows/verify-cli.yml)

![Actual Ventoy Fetch catalog CLI output from Linux CI](docs/screenshots/catalog-cli.png)

*This is a real command output capture from an automated Linux runner, not an Android screenshot or proof of ISO booting.*
