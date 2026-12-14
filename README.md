# Michael Bremser

**Infrastructure & DevOps Engineering | Ventura, CA**

I'm 41, I don't have a CS degree, and I'm not pretending otherwise. What I have is fifteen years of operational leadership in high-end hospitality — managing systems with no margin for error, under pressure, for people who don't care how the machinery works. The wine was the product. The infrastructure was the job.

I've been managing a segmented home network behind pfSense for seven years. The homelab has been running for three. In 2025 I decided to stop treating it as a hobby.


---

## The Infrastructure

I don't run tutorials. I run a network I have to maintain, troubleshoot, and make real tradeoffs on.

**Beleriand — Three-Node Proxmox VE Cluster**
- Physical nodes: `Erebor` (10Gb), `Nogrod` and `Belegost` (2.5Gb), with a dedicated 1Gb Corosync network
- Six isolated network segments via VLAN-aware Linux bridge: VLAN 11 (Storage), VLAN 20 (Trusted), VLAN 30 (DMZ), VLAN 40 (IoT), VLAN 50 (Guest WiFi), VLAN 99 (Infrastructure)
- pfSense security gateway — stateful packet inspection, inter-VLAN routing, firewall policy
- `Aglarond` — TrueNAS SCALE VM on Erebor, 3× WD Red 4TB in RAIDZ1, NFS exports via custom StorageClass to all k3s workloads
- `Isengard` — Docker host on Erebor running Forgejo, Pi-hole, and Unifi Controller
- `Orthanc` — Home Assistant VM on Erebor
- `Pelargir` — Jellyfin VM on Nogrod with iGPU passthrough for hardware transcoding
- `Barazinbar` — Tailscale subnet router on Nogrod
- `Nargothrond` — k3s worker VM on Erebor, added to take stateful workloads off Belegost
- `khazad-dum` — bare-metal GPU node with 2× AMD Radeon Pro V620, joined to k3s for LLM inference

**Kubernetes**
- k3s cluster spread across the Proxmox hosts: control plane on Nogrod, workers on Belegost and Erebor (`Nargothrond`), plus `khazad-dum` as the GPU node
- Managed by Flux from my own Forgejo. Secrets live in Git, encrypted with SOPS + age, with YubiKeys as recipients
- Immich on CloudNativePG Postgres, behind deny-all NetworkPolicies
- Self-hosted LLM inference: KServe schedules the model servers onto the V620s through the AMD GPU device plugin, and a LiteLLM gateway gives my agents one OpenAI-compatible endpoint

The naming convention is Tolkien.

Linux as a daily driver for seven years (Manjaro until this fall, Fedora Sway Atomic now) — not because a job required it.

---

## Active Repos

| Repo | What it is |
|------|------------|
| [homelab](https://github.com/michael-bremser/homelab) | The live Flux config for the k3s cluster: SOPS secrets, CloudNativePG, KServe GPU inference on AMD V620s, LiteLLM gateway, monitoring. |
| [pelargir](https://github.com/michael-bremser/pelargir) | Jellyfin on Proxmox with Intel Quick Sync hardware transcoding. Media on `aglarond` via NFS. Access via Tailscale from anywhere. |
| [dotfiles-bash](https://github.com/michael-bremser/dotfiles-bash) | Shell configuration and tooling. |

---

## Current Focus

Kubernetes certifications — passed CKAD in October 2026. CKA is next.

These are hands-on performance-based exams. Two hours, live cluster, no multiple choice. The homelab is the study environment.

---

## Stack

`Kubernetes` `k3s` `Flux` `Kustomize` `SOPS` `Helm` `Docker`
`Proxmox VE` `pfSense` `TrueNAS SCALE` `NGINX` `Cloudflare Tunnel` `Tailscale`
`Linux` `Git` `Bash` `VLAN` `NFS` `Pi-hole` `Forgejo` `Home Assistant`
`KServe` `ROCm` `LiteLLM` `CloudNativePG` `Prometheus` `Grafana` `MetalLB` `Caddy`

---

## Background

Sommelier at [San Ysidro Ranch](https://www.sanysidroranch.com) — Forbes Five-Star property, one of the best wine programs on the West Coast. Before that, Beverage Manager at La Cumbre Country Club where I built a data model to automate consumption tracking and cut procurement waste.

The operational judgment transfers. The ability to learn hard things on purpose transfers. The tolerance for systems that break at 9pm on a Saturday definitely transfers.

[LinkedIn](https://linkedin.com/in/michael-bremser) · [Email](mailto:mike.bremser@gmail.com)
