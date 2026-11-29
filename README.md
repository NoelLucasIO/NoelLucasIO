# Noel Lucas

Infrastructure engineer with 26+ years across storage, Linux, networking, security and observability.
Multi-petabyte object storage, Prometheus/Thanos and Splunk observability, and DR planning for
enterprise and financial-sector environments.

### Currently building
**[sre-lab](https://github.com/NoelLucasIO/sre-lab)**: a home-lab reliability platform built the way production should be:
Terraform modules with remote state, CI/CD with change-risk gates and automatic rollback,
SLO-based burn-rate alerting, and timed DR drills with measured RTO/RPO.

**[ansible-homelab](https://github.com/NoelLucasIO/ansible-homelab)**: Ansible content run from Ansible Automation Platform 2.7
with a custom execution environment: host bootstrap, journal shipping to Loki and Splunk, and KVM VM provisioning
with addresses allocated from Infoblox NIOS. Idempotent, ansible-lint (production profile) and gitleaks in CI.

**[kiss-kubernetes](https://github.com/NoelLucasIO/kiss-kubernetes)**: Keep It Stupid Simple air-gapped Kubernetes 1.37 on
Fedora Server 45 with Ansible and AAP: one checksum-verified bundle crosses the gap, VMs are kickstarted on KVM, and the
cluster scales from a single node to an HA control plane. SELinux enforcing, no default route needed, tested end to end.

### Stack
Linux · Podman · Terraform · Ansible / AAP · Kubernetes (kubeadm/k3s/RKE2) · Prometheus · Grafana · S3 object storage · TLS/PKI · DNS

### Writing
Technical articles and postmortems at **[noellucas.io](https://noellucas.io)**
