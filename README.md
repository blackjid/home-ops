<div align="center">

<img src="https://camo.githubusercontent.com/5b298bf6b0596795602bd771c5bddbb963e83e0f/68747470733a2f2f692e696d6775722e636f6d2f7031527a586a512e706e67" align="center" width="144px" height="144px"/>

### <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f680/512.gif" alt="🚀" width="16" height="16"> My Home Operations Repository <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f6a7/512.gif" alt="🚧" width="16" height="16">

_... managed with Flux, Renovate, and GitHub Actions_ <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f916/512.gif" alt="🤖" width="16" height="16">

</div>

<div align="center">

[![Discord](https://img.shields.io/discord/673534664354430999?label&logo=discord&logoColor=white&color=blue)](https://discord.gg/home-operations)&nbsp;&nbsp;
[![Talos](https://kromgo.blkh.dev/badges/talos_version)](https://talos.dev)&nbsp;&nbsp;
[![Kubernetes](https://kromgo.blkh.dev/badges/kubernetes_version)](https://kubernetes.io)&nbsp;&nbsp;
[![Flux](https://kromgo.blkh.dev/badges/flux_version)](https://fluxcd.io)&nbsp;&nbsp;
![Renovate](https://img.shields.io/badge/enabled-blue?logo=renovate)

</div>

<div align="center">

[![Age](https://kromgo.blkh.dev/badges/cluster_birth_age)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![Uptime](https://kromgo.blkh.dev/badges/cluster_uptime_age)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![Nodes](https://kromgo.blkh.dev/badges/cluster_node_count)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![Pods](https://kromgo.blkh.dev/badges/cluster_pod_count)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![CPU](https://kromgo.blkh.dev/badges/cluster_cpu_usage)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![Memory](https://kromgo.blkh.dev/badges/cluster_memory_usage)](https://github.com/home-operations/kromgo)&nbsp;&nbsp;
[![Alerts](https://kromgo.blkh.dev/badges/cluster_alert_count)](https://github.com/home-operations/kromgo)

</div>

<div align="center">

[![Status-Page](https://img.shields.io/badge/status-blkh.dev-green)](https://status.blkh.dev)&nbsp;&nbsp;
[![GitHub last commit](https://img.shields.io/github/last-commit/blackjid/home-ops?color=purple)](https://github.com/blackjid/home-ops/commits/main)

</div>

---

## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f4a1/512.gif" alt="💡" width="20" height="20"> Overview

This is a mono repository for my home infrastructure and Kubernetes cluster. It is my humble homelab: I use it to learn and to run my home services, like home automation, media and observability. I try to follow Infrastructure as Code (IaC) and GitOps practices, with [Talos](https://www.talos.dev), [Kubernetes](https://kubernetes.io/), [Flux](https://github.com/fluxcd/flux2), [Renovate](https://github.com/renovatebot/renovate), and [GitHub Actions](https://github.com/features/actions) as the main tools.

---

## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f331/512.gif" alt="🌱" width="20" height="20"> Kubernetes

The cluster runs on [Talos](https://www.talos.dev) with three control-plane nodes (`k8s-0`, `k8s-1`, `k8s-2`) that also run workloads. Workloads and block storage share the resources of the nodes. A NAS on the network provides NFS shares and the backup repository.

### Core Components

- Networking: [cilium](https://github.com/cilium/cilium) provides eBPF-based networking, [multus](https://github.com/k8snetworkplumbingwg/multus-cni) attaches extra networks to pods, and [envoy-gateway](https://github.com/envoyproxy/gateway) routes HTTP traffic with the Gateway API. [cloudflared](https://github.com/cloudflare/cloudflared) sends public traffic through a Cloudflare tunnel, and [external-dns](https://github.com/kubernetes-sigs/external-dns) keeps DNS records in sync.
- Security and secrets: [cert-manager](https://github.com/cert-manager/cert-manager) manages SSL/TLS certificates. [external-secrets](https://github.com/external-secrets/external-secrets) with [1Password Connect](https://github.com/1Password/connect) injects secrets into Kubernetes.
- Storage and data protection: [longhorn](https://github.com/longhorn/longhorn) and [miroir](https://github.com/home-operations/miroir) provide replicated block storage, [csi-driver-nfs](https://github.com/kubernetes-csi/csi-driver-nfs) mounts NAS shares, and [kopiur](https://github.com/home-operations/kopiur) backs up and restores volumes with Kopia. [spegel](https://github.com/spegel-org/spegel) runs a stateless OCI image mirror inside the cluster.
- Upgrades and automation: [tuppr](https://github.com/home-operations/tuppr) upgrades Talos and Kubernetes, [actions-runner-controller](https://github.com/actions/actions-runner-controller) runs self-hosted GitHub Actions runners, and [konflate](https://github.com/home-operations/konflate) renders Flux changes for pull request review.
- Observability: [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack), [grafana](https://github.com/grafana/grafana), [victoria-logs](https://github.com/VictoriaMetrics/VictoriaMetrics) with [fluent-bit](https://github.com/fluent/fluent-bit), and [gatus](https://github.com/TwiN/gatus) for the status page.

### GitOps

[Flux](https://github.com/fluxcd/flux2) watches my [kubernetes](./kubernetes/) folder (see Directories below) and makes the changes to my cluster based on the state of my Git repository.

Flux searches the `kubernetes/apps` folder recursively. In each directory, it stops at the top-level `kustomization.yaml` and applies all the resources that it lists. That `kustomization.yaml` usually has only a namespace resource and one or more Flux kustomizations (`ks.yaml`). Each Flux kustomization then applies a `HelmRelease` or other resources of the application.

[Renovate](https://github.com/renovatebot/renovate) watches my entire repository for dependency updates. For each update, it creates a PR automatically. After a PR merges, Flux applies the changes to my cluster.

### Directories

This Git repository contains the following directories.

```sh
📁 bootstrap      # helmfile and resources to bootstrap the cluster
📁 kubernetes
├── 📁 apps       # applications, grouped by namespace
├── 📁 components # re-useable kustomize components
└── 📁 flux       # flux cluster entrypoint
📁 talos          # talos machine config and per-node patches
```

### Flux Workflow

This is a high-level look at how Flux deploys my applications with dependencies. A `Kustomization` can depend on other `Kustomization` resources. Flux applies it only after each dependency is healthy. The example below shows that Flux does not deploy `home-assistant` until Longhorn, the Multus networks and the Kopiur backup repository are ready.

```mermaid
graph TD
    A>Kustomization: kopiur] -->|Creates| B[HelmRelease: kopiur]
    C>Kustomization: kopiur-repository] -->|Depends on| A
    D>Kustomization: longhorn] -->|Creates| E[HelmRelease: longhorn]
    F>Kustomization: multus-networks]
    G>Kustomization: home-assistant] -->|Depends on| C
    G -->|Depends on| D
    G -->|Depends on| F
    G -->|Creates| H(HelmRelease: home-assistant)
```

---

## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f636_200d_1f32b_fe0f/512.gif" alt="😶" width="20" height="20"> Cloud Dependencies

Most of my infrastructure and workloads are self-hosted, but I rely on the cloud for some key parts of my setup.

| Service                                   | Use                                                            |
| ----------------------------------------- | -------------------------------------------------------------- |
| [1Password](https://1password.com/)       | Secrets with [External Secrets](https://external-secrets.io/)  |
| [Cloudflare](https://www.cloudflare.com/) | Public DNS and tunnel                                          |
| [GitHub](https://github.com/)             | Hosting this repository and continuous integration/deployments |
| [Pushover](https://pushover.net/)         | Kubernetes alerts from Alertmanager                            |

---

## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f30e/512.gif" alt="🌎" width="20" height="20"> DNS

Two instances of [ExternalDNS](https://github.com/kubernetes-sigs/external-dns) run in my cluster. One syncs private DNS records to my UniFi gateway with the [ExternalDNS webhook provider for UniFi](https://github.com/home-operations/external-dns-unifi-webhook). The other syncs public DNS records to Cloudflare. The `HTTPRoute` of an application attaches to one of two gateways: `envoy-internal` or `envoy-external`. Public records are created only for routes on `envoy-external`.

---

## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/2699_fe0f/512.gif" alt="⚙" width="20" height="20"> Hardware

| Node    | Device                                  | CPU                       | RAM   | OS Disk                          | Data Disks                  | Function                          |
| ------- | --------------------------------------- | ------------------------- | ----- | -------------------------------- | --------------------------- | --------------------------------- |
| `k8s-0` | ASUS Chromebox 3 (MrChromebox firmware) | Intel Core i7-8550U 4C/8T | 32 GB | 1 TB WD_BLACK SN850X NVMe        | -                           | Kubernetes control plane + worker |
| `k8s-1` | ASUS Chromebox 3 (MrChromebox firmware) | Intel Core i7-8550U 4C/8T | 32 GB | 1 TB Samsung 980 NVMe            | -                           | Kubernetes control plane + worker |
| `k8s-2` | Intel NUC8i7BEH                         | Intel Core i7-8559U 4C/8T | 32 GB | 250 GB Samsung 970 EVO Plus NVMe | 1 TB Crucial MX500 SATA SSD | Kubernetes control plane + worker |

---

## <img src="https://fonts.gstatic.com/s/e/notoemoji/latest/1f64f/512.gif" alt="🙏" width="20" height="20"> Gratitude and Thanks

Thanks to all the people who donate their time to the [Home Operations](https://discord.gg/home-operations) Discord community, specially to:

- [onedr0p/home-ops](https://github.com/onedr0p/home-ops)
- [bjw-s-labs/home-ops](https://github.com/bjw-s-labs/home-ops)
- [melotic/home-ops](https://github.com/melotic/home-ops)
- [dsluo/homelab](https://github.com/dsluo/homelab)
- [billimek/k8s-gitops](https://github.com/billimek/k8s-gitops)
- [carpenike/k8s-gitops](https://github.com/carpenike/k8s-gitops)

See [kubesearch.dev](https://kubesearch.dev/) for ideas on what to deploy and how to deploy it.
