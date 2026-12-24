# Enterprise IT Infrastructure — Technical Portfolio

**Mohamed ES-Sayoudy**  
Network Engineering · Linux Systems Administration · Infrastructure Troubleshooting

> A technical record of verified practical projects in a physical home lab. This portfolio distinguishes implemented systems from investigations and planned extensions.

## Scope

This portfolio documents the deployment, networking, administration, and troubleshooting of physical Linux and Windows infrastructure. The emphasis is on architecture, measured outcomes, fault isolation, and reproducible technical evidence—not basic setup exercises.

## Project index

| Project | Scope | Verified outcome | Status |
|---|---|---|---|
| [01 — Physical Linux Server Infrastructure](01-Linux-Server-Infrastructure/README.md) | Ubuntu Server, LVM, Netplan, OpenSSH | Headless administration and network access demonstrated | Operational core |
| [02 — Network Integration & Protocol Analysis](02-Network-Integration/README.md) | 4G uplink, Windows ICS, DHCP, NAT, Wireshark | Server Internet connectivity and DHCP DORA packet capture demonstrated | Core tests verified |
| [03 — Linux Integrity & Containerization](03-Linux-Integrity-Containerization/README.md) | Fedora, RPM, GRUB, Btrfs, SMART, Podman, Distrobox | GRUB package-state repair and Ubuntu container creation demonstrated | Partial; integrity follow-up pending |
| [04 — Enterprise Network Analysis](04-Enterprise-Network-Analysis/README.md) | Structured cabling, switching, endpoint restrictions | Conceptual study methodology documented | Investigation |
| [05 — Hardware Fault Isolation & Recovery](05-Hardware-Diagnostics/README.md) | POST failure, RAM/SSD/power isolation, Windows restoration | Systematic Dell diagnostics; separate Sony VAIO workstation delivered | Dell repair unresolved |

## Lab systems

| Device | Role | Confirmed resources | Current limitation |
|---|---|---|---|
| HP EliteBook | Windows administration workstation; future virtualization host | 11th-gen Intel Core i5, 24 GB RAM, 500 GB SSD | 32 GB RAM is a target, not installed |
| Dell Latitude 3410 | Planned Fedora workstation | 10th-gen Intel Core i5; 256 GB SSD previously used for Fedora | Power-on fault; proposed 16 GB RAM not verified |
| Dell OptiPlex-class desktop | Dedicated Ubuntu Server 24.04 LTS | 8 GB RAM, Apacer 480 GB SSD + Seagate 500 GB HDD (980 GB nominal) | Secondary data mount and additional services pending |
| Pentium desktop | Future lightweight Debian server | 2 GB RAM, 200 GB HDD | Debian deployment pending |
| ZTE router | Local Ethernet/Wi-Fi network | Network hardware | Internet uplink topology varies by test |

Hardware totals must not be represented as operational capacity until tested.

## Technical approach

1. Record the starting topology and environment.
2. Define a testable objective and expected observations.
3. Capture commands, outputs, packet traces, or screenshots where permitted.
4. Separate confirmed findings from hypotheses.
5. Document unresolved issues and next verification steps.
6. Remove credentials, identifiable device information, and organizational details before publishing evidence.

## Evidence policy

Evidence directories contain instructions or placeholders until genuine screenshots, configuration extracts, diagrams, or logs have been reviewed and sanitized. No unverified screenshot or completed deployment is claimed.

## Next infrastructure milestones

Centralized DNS, secure SSH keys, Samba storage, web services, container workloads, network segmentation, firewall policy, VPN access, monitoring, and configuration automation are **planned**—not completed.

_Last portfolio review: 2026-12-24._
