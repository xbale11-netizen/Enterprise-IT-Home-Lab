# 01 — Physical Linux Server Infrastructure

**Status:** Operational core verified; extended services pending.

## Objective
Deploy a dedicated headless Linux server that can be administered remotely, with predictable network addressing and a storage layout suitable for later lab workloads.

## Implemented and verified
- Ubuntu Server 24.04.5 LTS installed on a physical desktop with an Apacer 480 GB SATA SSD and 8 GB RAM.
- Secondary Seagate Barracuda ST500DM002 500 GB 7200 RPM HDD detected as `/dev/sdb` (465.8 GiB) on 2026-12-14. Total nominal storage: 980 GB. SMART overall assessment passed, with historical reported uncorrectable errors; not suitable as the sole copy of important data. Permanent `/data` mount not yet verified.
- LVM-backed installation with a 100 GiB ext4 root logical volume and remaining volume-group capacity available for future allocation.
- Ethernet network configuration managed through Netplan / systemd-networkd.
- OpenSSH remote login tested from a Windows administration laptop.
- DHCP networking and remote reachability demonstrated on the local lab network.
- Router-side address reservation for 192.168.1.10 was previously verified under one network topology.
- A separate Windows ICS test later assigned 192.168.137.81; these are **different test environments**, not simultaneous fixed addresses.

## Architecture
```text
Administration workstation
        |
  ZTE LAN / Wi-Fi
        |
Ubuntu Server — Ethernet
```

For an alternate 4G Internet-sharing topology, see [Network Integration](../02-Network-Integration/README.md).

## Verification boundary
SSH key-based authentication, Samba, Nginx, VPN, Docker workloads, backup jobs, and server hardening are planned, not confirmed deployed. Intermittent SSH connection resets were observed and remain an item for investigation.

## Evidence to collect
Sanitized Netplan configuration, logical volume inventory, SSH session test, interface/route snapshot, and a redacted topology diagram.

Do not upload real passwords, private keys, complete host identifiers, or provider account details.
