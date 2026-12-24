# 03 — Linux Integrity Auditing and Cross-Distribution Containers

**Status:** Selected administration tasks completed; workstation integrity and application integration remain open.

## Objective
Audit a Fedora workstation after deployment, investigate package-state anomalies, validate available storage health signals, and provision an Ubuntu userspace for a distribution-specific application.

## Verified operations
- Reviewed high-priority boot journal entries and failed systemd units.
- Ran RPM verification and distinguished timestamp differences from other package discrepancies.
- Identified a missing `/etc/sysconfig/grub` symbolic link associated with the GRUB package state.
- Recreated the expected symlink to `../default/grub` and verified the relevant RPM package no longer reported a non-timestamp discrepancy.
- Examined Btrfs device error counters; all reported counters were zero at the time checked.
- Inspected SATA SMART diagnostics; overall status was reported as passing, without a verified result for a subsequently requested extended self-test.
- Installed Distrobox and entered a rootless Ubuntu 24.04 container with Podman.
- Began Cisco Packet Tracer 9.0.1 package integration; installer post-configuration/EULA interaction was unresolved.

## Limitations
Fedora installation-media verification failed repeatedly before installation was completed by bypassing the check. Subsequent package and filesystem inspections **do not establish installation-media integrity**. Do not represent this workstation as fully validated or the Packet Tracer GUI as operational.

## Next tests
Use verified boot media for any future trusted reinstall, verify the extended SMART test when available, audit package-manager status inside the container, and demonstrate successful GUI application launch before marking integration complete.

## Evidence to collect
Redacted RPM verification excerpts, symlink verification, SMART summary, Distrobox environment details, and a reproducible application deployment report.
