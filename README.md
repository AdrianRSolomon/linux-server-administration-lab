# Linux Server Administration & Hardening Lab

> **Project status: 🟡 Planned**
> Nothing in this repository has been deployed or verified yet. Status labels are updated only when evidence exists in `evidence/` and `screenshots/`.

## Overview
A hands-on lab simulating the administration of a secure Linux server for a small business. A headless Ubuntu Server 24.04 LTS virtual machine (`LNX-SRV01`) is built on KVM/QEMU, administered only over SSH, hardened, and used to host an Nginx website with automated backups.

**Simulated scenario:** Maintaining secure Linux servers for a business environment.

## Objectives
- [ ] Install Ubuntu Server 24.04 LTS
- [ ] Configure static networking
- [ ] Create and manage users and groups
- [ ] Configure SSH securely (key-only, no root login)
- [ ] Manage permissions and ownership
- [ ] Configure UFW (default deny incoming)
- [ ] Install and configure Nginx
- [ ] Manage services with systemd
- [ ] Monitor logs and system resources
- [ ] Implement automated backups and **test a restore**
- [ ] Apply Linux security hardening

## Architecture
See [docs/architecture.md](docs/architecture.md) and [diagrams/architecture.mmd](diagrams/architecture.mmd).

```mermaid
flowchart LR
    A[Ubuntu host<br/>ThinkPad X1] -->|SSH key auth| B
    subgraph KVM[KVM/QEMU - libvirt NAT network]
        B[LNX-SRV01<br/>Ubuntu Server 24.04 LTS<br/>1 vCPU / 1 GB RAM / 20 GB]
        B --> C[Nginx]
        B --> D[UFW]
        B --> E[Backup job]
    end
    A -->|HTTP test| C
```

## Technologies
Ubuntu Server 24.04 LTS, KVM/QEMU, libvirt, OpenSSH, UFW, Nginx, systemd/journald, Bash, cron or systemd timers.

## Resource Plan
| Setting | Value |
|---|---|
| vCPU | 1 |
| RAM | 1 GB |
| Disk | 20 GB qcow2 (thin provisioned) |
| Network | libvirt NAT (range to be verified on the host) |

## Installation & Configuration
_Planned: documented step by step as the lab is built._

## Testing & Validation
See the evidence checklist in [docs/testing.md](docs/testing.md).

## Troubleshooting
See [docs/troubleshooting.md](docs/troubleshooting.md).

## Security Considerations
- Key-only SSH, root login disabled (after key login is verified)
- Default-deny firewall, only required ports open
- Non-root admin account using sudo
- No private keys, passwords or tokens are ever committed (see `.gitignore`)

## Lessons Learned
_To be completed after the build._

## Future Improvements
_To be completed after the build._

## Progress Tracker
| Phase | Status |
|---|---|
| 1. Understand | Completed (planning notes) |
| 2. Plan | Completed |
| 3. Implement | Planned |
| 4. Configure | Planned |
| 5. Test | Planned |
| 6. Document | In Progress |
| 7. Assessment | Planned |
