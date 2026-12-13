# BLS-ISP NethServer 8 Software Repository

This repository provides the NethServer 8 (NS8) Software Center index for modules published by **BLS-ISP**.

## Available Modules

- **[Vaultwarden](https://github.com/BLS-ISP/NS8-Vaultwarden)** (`ghcr.io/bls-isp/vaultwarden`) â€” Self-hosted, Bitwarden-compatible password manager server with Admin Panel, NS8 Smarthost integration, LDAP/AD user invitation sync, Mobile Push Notifications, and automated online SQLite backup/restore.
- **[GitLab CE](https://github.com/BLS-ISP/NS8-GitLab)** (`ghcr.io/bls-isp/gitlab`) â€” Self-hosted GitLab Community Edition DevSecOps platform for Git repositories, CI/CD (with auto-registered rootless Podman Runner), Container Registry, NS8 LDAP/AD authentication, Smarthost integration, and Git over SSH.
- **[VPN Portal](https://github.com/BLS-ISP/ns8-vpnportal)** (`ghcr.io/bls-isp/vpnportal`) â€” Business Roadwarrior & Site-to-Site VPN combining WireGuard and IPv4/IPv6 DS-Lite OpenVPN TCP fallback with live NS8 Active Directory / OpenLDAP user lifecycle sync, Traefik TOTP 2FA Self-Service Portal, and compliance Audit Logging.
- **[Mail Toolbox](https://github.com/BLS-ISP/ns8-mailtoolbox)** (`ghcr.io/bls-isp/mail-toolbox`) â€” Bilingual (`EN` / `DE`) mail administration suite featuring a delegated secretariat Out-of-Office & forwarding portal (with non-destructive SOGo coexistence), central Before-DKIM dynamic AD/LDAP company signatures, daily spam quarantine digest with scanner-safe release, Rspamd mail-tracking search, external POP3/IMAP connectors, and an automatic `ns8-imapsync` Sync Bridge.
- **[SoftwareManager](https://github.com/BLS-ISP/ns8-softwaremanager)** (`ghcr.io/bls-isp/softwaremanager`) â€” Central cross-platform endpoint, OS patch (Windows WUA & Linux APT/DNF), and self-service Software Center manager for Windows and Linux workstations and servers with Ed25519-signed deployments, custom SHA-256 package repository, maintenance windows, and NS8 AD/LDAP authentication.
- **[AdvancedPolicyManager](https://github.com/BLS-ISP/ns8-advancedpolicymanager)** (ghcr.io/bls-isp/advancedpolicymanager) â€” Bilingual (DE / EN), live AD/LDAP group discovery, cross-platform policy, privilege, and workstation configuration manager for Windows, Linux, and macOS endpoints with NS8 Samba AD & OpenLDAP integration, 4-category visual Rule Builder, priority conflict simulator, and lightweight Rust agent with desired-state rollback.
- **[Central Monitoring Hub](https://github.com/BLS-ISP/ns8-centralmonitoringservice)** (`ghcr.io/bls-isp/central-monitoring-hub`) â€” Multi-tenant MSP monitoring, logging, alerting, and Grafana portal hub with Snappy/Protobuf server-side tenant stamping, PromQL AST isolation, optional S3/MinIO + Thanos long-term retention, NS8 LDAP/AD SSO, 78 standard alert rules, and 1-click Windows/Linux/Docker agent bundles.
- **[Central Monitoring Collector](https://github.com/BLS-ISP/ns8-centralmonitoringservice)** (`ghcr.io/bls-isp/central-monitoring-collector`) â€” Lightweight rootless Grafana Alloy site collector for customer NethServer 8 clusters and LAN infrastructure (Proxmox VE, Windows, Linux, SNMP v2c/v3, RFC5424 Syslog) with outbound HTTPS push and local disk WAL buffering.

- **[GitLab Runner](https://github.com/BLS-ISP/NS8-GitLab-Runner)** (ghcr.io/bls-isp/gitlab-runner) â€” Isolated rootless GitLab CI/CD Runner with Podman executor for multi-instance and multi-node horizontal scaling.
- **[Proxmox VE](https://github.com/BLS-ISP/ns8-proxmox)** (`ghcr.io/bls-isp/proxmox`) â€” 1-click privileged Proxmox VE 9 (Debian 13 Trixie) KVM/LXC hypervisor running directly on the NS8 host kernel (`/dev/kvm`) with NS8 Cockpit infrastructure control center (Host-LAN-Bridge with 60s auto-rollback, optional Host-ZFS with Secure Boot guard, WireGuard Multi-Node mesh, NS8 AD/LDAP realm & ACL sync, and Restic config-only Backup Guard).
- **[OKD](https://github.com/BLS-ISP/ns8-okd)** (`ghcr.io/bls-isp/okd`) â€” Lightweight containerized Kubernetes (`k3s`) with the official OKD Web Console (`origin-console`), OLM OperatorHub, Helm, Dex OIDC SSO (local admin + NS8 Samba AD / OpenLDAP), optional userspace NFS `ReadWriteMany` storage, and 1-click multi-node worker scaling over NethServer 8 WireGuard.
- **[BetterRepo](https://github.com/BLS-ISP/ns8-betterrepo)** (`ghcr.io/bls-isp/betterrepo`) â€” Standalone, zero-container Community App Marketplace for NethServer 8 with `ns8-apps` discovery across 15+ forges, numeric repository priorities (`0â€“1000`), lossless multi-repository subversion selection, per-instance repository pinning & version tracks (`<M>.x`, `<M>.<m>.x`, `=<semver>`), and transparent non-blocking `rootfull` warnings.
- **[VR-Video](https://github.com/GeneraBlack/VR-Video)** (`ghcr.io/generablack/vrvideo`) — Update-stable VRChat cross-platform (PC, Quest/Android, iOS) media relay, dynamic YouTube playlist slot resolver with automatic `yt-dlp` updates, and remote configuration service for the `com.vrvideo.player` world plugin.

## How to add this repository in NethServer 8

In the NethServer 8 Cluster Admin UI, navigate to **Settings â†’ Software repositories â†’ Add repository**:

- **Name:** `bls-isp`
- **URL:**
  ```text
  https://raw.githubusercontent.com/BLS-ISP/ns8-nethforge/repomd/ns8/updates/
  ```

Repository metadata (`repodata.json`) is rebuilt automatically every 6 hours (`00:25`, `06:25`, `12:25`, `18:25` UTC) and on every push to `main`.
