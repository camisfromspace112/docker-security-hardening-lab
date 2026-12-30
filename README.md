# docker-security-hardening-lab

Hands-on Docker hardening lab comparing an insecure baseline stack against a hardened web stack with before/after verification artifacts.

## Repository Layout

- `01-insecure-stack/`: Baseline `docker-compose.yml` and `audit-results/` (`baseline-checks.txt`, `nmap-baseline.txt`).
- `02-hardened-stack/`: Hardened `docker-compose.yml` and `audit-results/` (`after-checks.txt`, `nmap-hardened.txt`, `noexec-check.txt`).

## Before vs. After Verification

| Check | `01-insecure-stack` (Baseline) | `02-hardened-stack` (Hardened) |
| :--- | :--- | :--- |
| **Image** | `nginx:latest` | `nginx:1.31.11-alpine` |
| **Port binding** | `0.0.0.0:8080->80/tcp` | `127.0.0.1:8080->80/tcp` |
| **Privileges / Caps** | Default unhardened | `privileged: false`, `cap_drop: [ALL]`, `cap_add: [CHOWN, SETGID, SETUID]` |
| **Root filesystem** | Writable default | `read_only: true` + `tmpfs` mounts (`/var/cache/nginx`, `/var/run`, `/tmp`) |
| **`/tmp` execution** | Not restricted by `noexec` in baseline | `noexec` verified (`Permission denied` on staged script) |
| **Container user (`id`)** | `uid=0(root)` | `uid=0(root)` (pending non-root migration) |
| **Nmap `-sV` (`127.0.0.1:8080`)** | `8080/tcp open http nginx 1.31.11` | `8080/tcp open http nginx 1.31.11` |

## Known Follow-Ups / Backlog

- Migrate `hardened-web` to a true non-root runtime user so `CHOWN`, `SETGID`, and `SETUID` are no longer required at startup.
- Add automated verification (`verify.sh`) and CI scanning workflows.
