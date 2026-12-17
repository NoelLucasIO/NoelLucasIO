# Noel Lucas

**Object storage, infrastructure & reliability engineering · Linux, networking, security and observability**

[![noellucas.io](https://img.shields.io/badge/web-noellucas.io-0A66C2)](https://www.noellucas.io/)
[![Credly](https://img.shields.io/badge/Credly-certifications-FF6B00)](https://www.credly.com/users/noel-lucas.d331ccf6)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ndlucas-0A66C2)](https://www.linkedin.com/in/ndlucas/)

- **Storage at scale:** sole subject-matter expert for 40+ PB of object storage across eight sites
  (Hitachi HCP, HCP for Cloud Scale, VSP One Object), plus the load balancing and observability around it.
- **Infrastructure as code:** Terraform, Ansible Automation Platform and GitHub Actions, with approval
  gates, automatic rollback and nightly drift detection.
- **Reliability you can measure:** SLO burn-rate alerting with real on-call, and a timed DR drill that
  recovered in 23 minutes against a 60-minute target.
- **ITSM in practice:** ServiceNow in production on my last assignment (incidents, CMDB, changes through
  CAB), and in the lab Alertmanager opens and resolves ServiceNow incidents through Event-Driven Ansible
  while automation runs inside standard changes.
- **Security built in:** a private CA with a hardware-held root, SSO, signed commits, and secret
  scanning over full history in CI.

## Projects

| Project | What it shows | Proof |
|---|---|---|
| **[sre-lab](https://github.com/NoelLucasIO/sre-lab)** | SRE practice end to end: Terraform with locked state and policy-as-code, CI/CD with approval gates and auto-rollback, SLOs and on-call, offsite backups | VMs rebuilt in **70 s** · DR drill **23 min** vs 60 · real outage paged in **10 min**, blameless postmortem |
| **[ansible-homelab](https://github.com/NoelLucasIO/ansible-homelab)** | The whole lab run from AAP 2.7: unattended vendor-appliance builds on KVM (Hitachi HCP, VSP One Object, Ivanti vTM) with Infoblox IPAM, step-ca PKI, Keycloak / AD SSO, Proxmox Backup Server with an offsite copy, patching by policy for Linux and Windows (routine updates nightly, newer versions after an AAP approval, snapshot first, health-checked rollback), and ServiceNow ITSM: Event-Driven Ansible turns alerts into incidents, jobs run gated by standard changes, NetBox feeds the CMDB | ansible-lint production profile · gitleaks over full history in CI · every Alertmanager route asserted with amtool before deploy |
| **[kiss-kubernetes](https://github.com/NoelLucasIO/kiss-kubernetes)** | Air-gapped Kubernetes on Fedora Server 45: one checksum-verified bundle crosses the gap, single node to HA control plane, SELinux enforcing | **31/31** verify checks · **0** SELinux denials · HA failover in **~25 s** |
| **[Utilities](https://github.com/NoelLucasIO/Utilities)** | Small, self-contained tools from the workstation, the lab and the field | see below |

**From Utilities:**
- **hcp-mcp**: an MCP server that gives an AI assistant safe access to Hitachi Content Platform: search,
  capacity, replication health and tenant admin, with two privilege-separated servers, a dry run for every
  write and lockout-safe logins. **134 tests.** ([write-up](https://ai.noellucas.io/hcp-mcp.html))
- **vsp1o-mcp**: an MCP server for VSP One Object with three privilege-separated servers (management API
  through a least-privilege Keycloak client, S3 as one user, node operations over SSH), a one-call health
  report that matches findings to known issues, a dry run for every change and typed confirmation for
  one-way ones. **45 tests.** ([write-up](https://ai.noellucas.io/vsp1o-mcp.html))
- **hcp-mqe-search**: searches HCP namespaces through the Metadata Query API and summarizes them by size,
  age and type (tested on HCP 10.1, no dependencies).
- **rhino-kvm-build**: builds a single-node VSP One Object S Series 4.4.x VM on KVM/libvirt from the installer ISO,
  scripted from install to a working node, with prompts for hardware, networking, DNS and NTP.
  **Only for non-production dev use.**
- **vsp1o-kvm-build**: builds a 3-node VSP One Object 3.4.x lab cluster on KVM/libvirt from the installer ISO:
  unattended OS install, deployment and DNS/NTP cutover in about 45 minutes, with optional Keycloak admin,
  signed region certificate and S Series storage component through the management API.
  **Only for non-production dev use.**
- **ad-ldaps-cert-check**: finds every AD domain controller through DNS and checks its LDAPS certificate
  for expiry, trust and name match.
- **ssl-pfx-converter**: splits a PFX bundle (such as a Venafi download) into key, certificate, chain and full chain.
- **g9-wake-fix**: clears flickering frames on a monitor after it wakes (NVIDIA, KDE Plasma on Wayland).

## Stack

| Area | Tools |
|---|---|
| Storage | Hitachi HCP · HCP for Cloud Scale · VSP One · S3 object storage · Nasuni |
| Automation | Ansible / AAP · Event-Driven Ansible · Terraform · GitHub Actions · Python · Bash |
| Platform | Linux (Fedora / RHEL) · KVM / libvirt · Podman · Kubernetes (kubeadm, k3s, RKE2) · AWS |
| Observability & ITSM | Prometheus · Thanos · Alertmanager · Grafana · Loki · Splunk · PagerDuty · ServiceNow (ITSM, CMDB, change) |
| Network & security | DNS / Infoblox NIOS · F5 BIG-IP (LTM, GTM) · Ivanti vTM · TLS / PKI (step-ca, Venafi) · Keycloak / Active Directory |

**Certifications:** Oracle Certified Professional (OCP) · CompTIA Linux+, Network+, Project+
· badges on [Credly](https://www.credly.com/users/noel-lucas.d331ccf6)

## Writing

- **[Tideline: patching by policy](https://tideline.noellucas.io/)**: every pending update (Linux, containers, firmware, appliances, Windows VMs) in one dashboard, then installed by policy from AAP with approvals, a backup first and automatic rollback
- **[VSP One Object: an architecture reference](https://vsp1o.noellucas.io/)**: Hitachi's Kubernetes-based S3 platform, checked against a running 3.4.1 cluster, with a topology and one S3 PUT traced end to end
- **[hcp-mcp: an AI that works on HCP without the keys to it](https://ai.noellucas.io/hcp-mcp.html)**: an MCP server for Hitachi Content Platform, designed around what it must never be able to do
- **[Two Clusters, One Link](https://hcp.noellucas.io/replication.html)**: HCP active-active replication, measured: timings, link health and three certificate traps
- **[Cairn and Hearth](https://ai.noellucas.io/)**: a memory for Claude (an MCP server over PostgreSQL) and a local LLM for my books
- **[Hitachi Content Platform: an architecture reference](https://hcp.noellucas.io/)**: what the product documentation leaves out
- More articles and postmortems at **[noellucas.io](https://www.noellucas.io/)**
