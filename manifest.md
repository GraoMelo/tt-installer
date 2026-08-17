# tt-installer dry-run evidence matrix

Generated: 2026-08-17T20:11:57Z
Installer build: matejak/argbash + scripts/inline-ttis.sh
Source: install.m4 @ 2c801d5
Runner: Linux 6.18.35.2-microsoft-standard-WSL2 x86_64

| Distro | Fixture | Expected platform | .cast | .log | GIF | Status |
| ------ | ------- | ----------------- | ----- | ---- | --- | ------ |
| ubuntu:22.04 | tests/fixtures/dry-run-ubuntu-22.04.ttis | Platform: ubuntu 22.04 (apt-get) | ubuntu-22.04.cast | ubuntu-22.04.log | yes | PASS |
| ubuntu:24.04 | tests/fixtures/dry-run-apt.ttis | Platform: ubuntu 24.04 (apt-get) | ubuntu-24.04.cast | ubuntu-24.04.log | yes | PASS |
| debian:13 | tests/fixtures/dry-run-debian-13.ttis | Platform: debian 13 (apt-get) | debian-13.cast | debian-13.log | yes | PASS |
| fedora:41 | tests/fixtures/dry-run-fedora-41.ttis | Platform: fedora 41 (dnf) | fedora-41.cast | fedora-41.log | yes | PASS |
| fedora:42 | tests/fixtures/dry-run-dnf.ttis | Platform: fedora 42 (dnf) | fedora-42.cast | fedora-42.log | yes | PASS |
| fedora:43 | tests/fixtures/dry-run-fedora-43.ttis | Platform: fedora 43 (dnf) | fedora-43.cast | fedora-43.log | yes | PASS |

## Artifacts

- `*.cast`: asciinema terminal recording; play with `asciinema play <file>`.
- `*.log`: plain-text transcript of the same session.
- `*.gif`: animated preview rendered from the cast (when agg is available).
- `checksums.sha256`: integrity hashes for all artifacts.
