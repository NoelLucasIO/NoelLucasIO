# Noel Lucas

Infrastructure, platform and reliability engineer with 26+ years across storage, Linux, networking, security
and observability. Most recently owned 40+ PB of object storage across eight sites; today I build the platform
around it as code: Terraform, Ansible Automation Platform, CI/CD, SLO-based alerting and tested DR.

### Currently building
**[sre-lab](https://github.com/NoelLucasIO/sre-lab)**: a home-lab reliability platform built the way production should be:
Terraform modules with remote state, CI/CD with change-risk gates and automatic rollback,
SLO-based burn-rate alerting, and timed DR drills with measured RTO/RPO (23-minute rebuild against a 60-minute target).

**[ansible-homelab](https://github.com/NoelLucasIO/ansible-homelab)**: the whole lab run from Ansible Automation Platform 2.7
with a custom execution environment. Unattended builds of vendor appliances on KVM (Hitachi HCP, Ivanti vTM) with addresses
allocated from Infoblox NIOS, a step-ca private CA with a YubiKey-held offline root, Keycloak / Active Directory SSO,
encrypted Proxmox Backup Server backups with an offsite copy on Backblaze B2, and three small AI services (Cairn, Hearth and
the hcp-mcp servers for HCP).
Idempotent, ansible-lint (production profile) and gitleaks in CI.

**[kiss-kubernetes](https://github.com/NoelLucasIO/kiss-kubernetes)**: Keep It Stupid Simple air-gapped Kubernetes 1.37 on
Fedora Server 45 with Ansible and AAP: one checksum-verified bundle crosses the gap, VMs are kickstarted on KVM, and the
cluster scales from a single node to an HA control plane. SELinux enforcing, no default route needed, tested end to end.

**[Utilities](https://github.com/NoelLucasIO/Utilities)**: a growing collection of small scripts and tools from my workstation,
home lab and field work, each self-contained, tested and documented. So far: **hcp-mcp** is an MCP server that gives an AI
assistant safe access to Hitachi Content Platform: search, capacity, replication health and tenant administration, with two
privilege-separated servers, dry runs for every write and lockout-safe logins ([write-up](https://ai.noellucas.io/hcp-mcp.html));
**hcp-mqe-search** searches Hitachi Content Platform
namespaces through the Metadata Query API and summarizes them by size, age and type (tested on HCP 10.1, no dependencies);
**ad-ldaps-cert-check** finds every AD domain controller through DNS and checks its LDAPS certificate for expiry, trust and
name match; **ssl-pfx-converter** splits a PFX bundle (such as a Venafi download) into key, certificate, chain and full chain;
and **g9-wake-fix** clears flickering frames on a monitor after it wakes, on NVIDIA with KDE Plasma (Wayland).

### Stack
Linux · Podman · Terraform · Ansible / AAP · GitHub Actions · Kubernetes (kubeadm/k3s/RKE2) · Python · AWS ·
Prometheus · Grafana · Loki · S3 object storage · TLS/PKI · DNS / Infoblox

### Writing
- **[hcp-mcp: an AI that works on HCP without the keys to it](https://ai.noellucas.io/hcp-mcp.html)**: an MCP server for Hitachi Content Platform, designed around what it must never be able to do
- **[Two Clusters, One Link](https://hcp.noellucas.io/replication.html)**: HCP active-active replication, measured: timings, link health and three certificate traps
- **[Cairn and Hearth](https://ai.noellucas.io/)**: a memory for Claude (an MCP server over PostgreSQL) and a local LLM for my books
- **[Hitachi Content Platform: an architecture reference](https://hcp.noellucas.io/)**: what the product documentation leaves out
- More articles and postmortems at **[noellucas.io](https://www.noellucas.io/)**
