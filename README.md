<div align="right">
  🌍 <b>English</b> &nbsp;|&nbsp; <a href="README.ru.md"><b>Русский</b></a>
</div>

<div align="left">
  ⬅️ Back to <a href="https://github.com/devops-arcgeom/devops-portfolio#track-b"><b>DevOps Portfolio</b></a> &nbsp;·&nbsp; <b>Topic:</b> on-prem &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/onprem-kubernetes-platform"><b>onprem-kubernetes-platform</b></a>
</div>

<div align="center">

# Ansible Kubespray &amp; Semaphore UI

### Dual-Network Inventory. Calico BGP (No Encap). Hardened Linux.

**Idempotent bare-metal Kubernetes lifecycle automation with OS baseline, hardening roles, and Semaphore UI.**

<br />

[![Scale Out](https://img.shields.io/badge/NODE%20SCALE--OUT-~2%20MIN-EE0000?style=for-the-badge&logo=ansible&logoColor=white)](#overview)
[![MTU](https://img.shields.io/badge/CALICO%20BGP-1500%20MTU%20L2-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](#features)
[![Idempotency](https://img.shields.io/badge/ROLES-100%25%20IDEMPOTENT-10B981?style=for-the-badge)](#security)
[![Semaphore](https://img.shields.io/badge/CONTROL%20PLANE-SEMAPHORE%20UI-2563EB?style=for-the-badge)](#how-it-works)

<p>
  <a href="#overview">💎 <b>Overview</b></a> &nbsp;·&nbsp;
  <a href="#features">✨ <b>Features</b></a> &nbsp;·&nbsp;
  <a href="#how-it-works">⚡ <b>How It Works</b></a> &nbsp;·&nbsp;
  <a href="#security">🛡️ <b>Security</b></a> &nbsp;·&nbsp;
  <a href="#deploy">🚀 <b>Quick Start</b></a> &nbsp;·&nbsp;
  <a href="#files">📚 <b>Files</b></a> &nbsp;·&nbsp;
  <a href="#faq">❓ <b>FAQ</b></a>
</p>

<p>
  <a href="#deploy"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20QUICK%20START-0066FF?style=for-the-badge" alt="Quick Start" /></a>
  <a href="inventory/production/hosts.ini"><img src="https://img.shields.io/badge/INSPECT%20INVENTORY-181717?style=for-the-badge&logo=ansible&logoColor=white" alt="Inspect Inventory" /></a>
  <a href="https://github.com/devops-arcgeom/devops-portfolio#projects"><img src="https://img.shields.io/badge/%E2%AC%85%20ALL%20REPOS-10B981?style=for-the-badge" alt="All Repos" /></a>
</p>

</div>

---

<a id="overview"></a>
## 💎 Overview &amp; Measured Impact

Turns blank Linux servers into a **hardened, role-isolated bare-metal Kubernetes cluster** powering **[onprem-kubernetes-platform ←](https://github.com/devops-arcgeom/onprem-kubernetes-platform)** — repeatable from day 1 through day-2 scaling.

| Challenge | Before | **After (Measured Impact)** |
| :--- | :--- | :--- |
| **Tunnel Overhead** | VXLAN/IPIP shrinks MTU &amp; burns CPU | **Full 1500 MTU** native L2 via Calico BGP (bird) |
| **Slow Node Expansion** | Full cluster rebuild per new server | **~2 min scale-out** via limited Kubespray scale run |
| **Snowflake Nodes** | Manual SSH, sysctl &amp; containerd edits | **100% idempotent roles** converge every server identically |
| **Loose SSH Keys** | Playbooks run from laptops | **Central Semaphore UI** with RBAC &amp; encrypted Key Store |

> 🏢 Topic: **on-prem** — zero cloud lock-in.

---

<a id="features"></a>
## ✨ Key Features

<table>
<tr>
<td valign="top" width="50%">

### 🌐 High-Speed K8s Defaults
* **Dual-network inventory** separating management DNS from L2 cluster IPs
* **Calico BGP + IPVS proxy** with VXLAN and IPIP explicitly disabled
* **Split-horizon NodeLocalDNS** resolving private domains reliably

</td>
<td valign="top" width="50%">

### 🛡️ Hardening &amp; Control Plane
* **os_baseline role:** swap off, overlay/br_netfilter modules, CRI sysctl &amp; chrony
* **node_hardening role:** locked-down SSH, rp_filter, syncookies &amp; containerd mirrors
* **Semaphore UI (systemd):** unprivileged user, UMask 0077 &amp; audit trail

</td>
</tr>
</table>

---

<a id="how-it-works"></a>
## ⚡ How It Works

1. **Apply os_baseline** to prepare Linux kernels, networking sysctl, and time sync.
2. **Apply node_hardening** to lock down SSH and configure private containerd mirrors.
3. **Bootstrap or scale** role-tainted nodes (control-plane, ingress, monitoring, workers) via Kubespray.
4. **Verify &amp; operate** through Semaphore UI with centralized logs and encrypted keys.

```mermaid
flowchart LR
    SEM["Semaphore UI\n(RBAC · Key Store)"] --> ANS["Ansible\n(os_baseline · node_hardening)"]
    ANS --> CP["k8s-cp\nControl Plane"]
    ANS --> N["k8s-i1 · k8s-m1 · k8s-w1\nRole-Tainted Nodes"]
    CP <-->|Calico BGP · 1500 MTU| N
```

---

<a id="security"></a>
## 🛡️ Security &amp; Reliability

<table>
<tr>
<td valign="top" width="50%">

### 🔑 Locked-Down SSH
Disables root login, passwords, and X11 forwarding with MaxAuthTries set to 3.

</td>
<td valign="top" width="50%">

### 🛡️ Network &amp; Kernel Tuning
Enforces rp_filter, tcp_syncookies, and clean panic-recovery reboot timers.

</td>
</tr>
<tr>
<td valign="top" width="50%">

### 🔒 Hardened Semaphore
Dedicated nologin account with UMask 0077 shielding database and config files.

</td>
<td valign="top" width="50%">

### ♻️ Auto TLS Renewal
Monthly systemd timer renews Kubernetes control-plane certificates automatically.

</td>
</tr>
</table>

---

<a id="deploy"></a>
## 🚀 Quick Start

| Step | Action | Check |
| :-: | :--- | :--- |
| **1** | Inspect inventory graph &amp; syntax-check playbooks | Exit code 0 offline |
| **2** | Run os-baseline.yml &amp; node-hardening.yml | All nodes converged |
| **3** | Run verify-cluster.yml | All nodes Ready, 0 stuck pods |

<details>
<summary>📋 <b>View Syntax-Check &amp; Run Commands</b></summary>

```console
ansible-inventory -i inventory/production/hosts.ini --graph
ansible-playbook -i inventory/production/hosts.ini playbooks/os-baseline.yml --syntax-check
ansible-playbook -i inventory/production/hosts.ini playbooks/node-hardening.yml --syntax-check
ansible-playbook -i inventory/production/hosts.ini playbooks/verify-cluster.yml --syntax-check
ansible-playbook -i inventory/production/hosts.ini playbooks/os-baseline.yml
ansible-playbook -i inventory/production/hosts.ini playbooks/node-hardening.yml
```

</details>

---

<a id="files"></a>
## 🏗️ Tech Stack &amp; Key Files

<div align="center">
  <img src="https://skillicons.dev/icons?i=ansible,kubernetes,linux" alt="Ansible, Kubernetes, Linux" />
</div>

<br />

| File | Purpose |
| :--- | :--- |
| **[inventory/production/hosts.ini](inventory/production/hosts.ini)** | Role-grouped dual-network Kubespray inventory |
| **[inventory/production/group_vars/k8s_cluster/k8s-cluster.yml](inventory/production/group_vars/k8s_cluster/k8s-cluster.yml)** | IPVS, NodeLocalDNS &amp; auto TLS renewal |
| **[inventory/production/group_vars/k8s_cluster/k8s-net-calico.yml](inventory/production/group_vars/k8s_cluster/k8s-net-calico.yml)** | Calico BGP zero-encapsulation config |
| **[roles/os_baseline/tasks/main.yml](roles/os_baseline/tasks/main.yml)** | Swap off, kernel modules &amp; chrony |
| **[roles/node_hardening/tasks/main.yml](roles/node_hardening/tasks/main.yml)** | SSH hardening &amp; containerd mirrors |
| **[semaphore/semaphore.service](semaphore/semaphore.service)** | Hardened Linux systemd unit |

<details>
<summary>📂 <b>View Directory Tree</b></summary>

```text
ansible-k8s-automation/
├── ansible.cfg
├── inventory/production/  # hosts.ini + group_vars/
├── roles/                 # os_baseline, node_hardening
├── playbooks/             # os-baseline, node-hardening, verify-cluster
├── semaphore/             # semaphore.service, README.md, README.ru.md
├── .gitignore
├── LICENSE
├── README.md
└── README.ru.md
```

</details>

---

<a id="faq"></a>
## ❓ Quick FAQ

<details>
<summary><b>Why disable VXLAN and IPIP in Calico?</b></summary>

Inside a single L2 domain, Calico BGP routes pod subnets natively without tunnel headers — delivering lower latency and full 1500 MTU.

</details>

<details>
<summary><b>Should Semaphore UI port 3000 be exposed publicly?</b></summary>

No — keep it internal or protect it behind **[cloudflare-zero-trust-edge](https://github.com/devops-arcgeom/cloudflare-zero-trust-edge)**.

</details>

---

<div align="center">

<p>
  <a href="https://github.com/devops-arcgeom/devops-portfolio#track-b">🏠 <b>Back to Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/onprem-kubernetes-platform"><b>onprem-kubernetes-platform</b></a> &nbsp;·&nbsp;
  <a href="#deploy">quick start</a> &nbsp;·&nbsp;
  <a href="#security">security</a> &nbsp;·&nbsp;
  <a href="#faq">faq</a>
</p>

<p><b>Part of the <a href="https://github.com/devops-arcgeom/devops-portfolio">DevOps Portfolio</a> — Topic: on-prem.</b></p>

<p><sub>#Ansible &nbsp;·&nbsp; #Kubespray &nbsp;·&nbsp; #CalicoBGP &nbsp;·&nbsp; #IPVS &nbsp;·&nbsp; #SemaphoreUI</sub></p>

</div>
