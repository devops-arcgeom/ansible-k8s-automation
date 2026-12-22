<div align="right">
  🌍 <a href="README.md"><b>English</b></a> &nbsp;|&nbsp; <b>Русский</b>
</div>

<div align="left">
  ⬅️ Назад к <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md#track-b"><b>DevOps-портфолио</b></a> &nbsp;·&nbsp; <b>Тег:</b> on-prem &nbsp;·&nbsp; <a href="https://github.com/devops-arcgeom/onprem-kubernetes-platform/blob/main/README.ru.md"><b>onprem-kubernetes-platform</b></a>
</div>

<div align="center">

# Ansible Kubespray и Semaphore UI

### Двусетевой inventory. Calico BGP (без encap). Hardened Linux.

**Идемпотентная автоматизация bare-metal Kubernetes с ролями подготовки ОС, hardening и Semaphore UI.**

<br />

[![Scale Out](https://img.shields.io/badge/ВВОД%20НОДЫ-~2%20МИН-EE0000?style=for-the-badge&logo=ansible&logoColor=white)](#overview)
[![MTU](https://img.shields.io/badge/CALICO%20BGP-1500%20MTU%20L2-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](#features)
[![Idempotency](https://img.shields.io/badge/РОЛИ-100%25%20ИДЕМПОТЕНТНО-10B981?style=for-the-badge)](#security)
[![Semaphore](https://img.shields.io/badge/УПРАВЛЕНИЕ-SEMAPHORE%20UI-2563EB?style=for-the-badge)](#how-it-works)

<p>
  <a href="#overview">💎 <b>Обзор</b></a> &nbsp;·&nbsp;
  <a href="#features">✨ <b>Возможности</b></a> &nbsp;·&nbsp;
  <a href="#how-it-works">⚡ <b>Как работает</b></a> &nbsp;·&nbsp;
  <a href="#security">🛡️ <b>Безопасность</b></a> &nbsp;·&nbsp;
  <a href="#deploy">🚀 <b>Запуск</b></a> &nbsp;·&nbsp;
  <a href="#files">📚 <b>Файлы</b></a> &nbsp;·&nbsp;
  <a href="#faq">❓ <b>FAQ</b></a>
</p>

<p>
  <a href="#deploy"><img src="https://img.shields.io/badge/%F0%9F%9A%80%20БЫСТРЫЙ%20СТАРТ-0066FF?style=for-the-badge" alt="Быстрый старт" /></a>
  <a href="inventory/production/hosts.ini"><img src="https://img.shields.io/badge/СМОТРЕТЬ%20INVENTORY-181717?style=for-the-badge&logo=ansible&logoColor=white" alt="Смотреть inventory" /></a>
  <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md#projects"><img src="https://img.shields.io/badge/%E2%AC%85%20ВСЕ%20РЕПО-10B981?style=for-the-badge" alt="Все репо" /></a>
</p>

</div>

---

<a id="overview"></a>
## 💎 Обзор и измеримый эффект

Превращает чистые Linux-серверы в **защищённый bare-metal кластер Kubernetes с ролевой изоляцией** для **[onprem-kubernetes-platform ←](https://github.com/devops-arcgeom/onprem-kubernetes-platform/blob/main/README.ru.md)** — повторяемо от первого запуска до расширения.

| Задача | Было | **Стало (измеримый эффект)** |
| :--- | :--- | :--- |
| **Потери на туннелях** | VXLAN/IPIP режут MTU и грузят CPU | **Полный 1500 MTU** в L2 через Calico BGP (bird) |
| **Долгое расширение** | Пересборка кластера под новый сервер | **~2 мин ввод ноды** через ограниченный scale.yml |
| **Разнобой серверов** | Ручные правки SSH, sysctl и containerd | **100% идемпотентные роли** для всех узлов |
| **SSH-ключи на ноутбуках** | Локальные запуски без аудита | **Единый Semaphore UI** с RBAC и Key Store |

> 🏢 Тег: **on-prem** — без привязки к облакам.

---

<a id="features"></a>
## ✨ Ключевые возможности

<table>
<tr>
<td valign="top" width="50%">

### 🌐 Быстрая сеть Kubernetes
* **Двусетевой inventory** разделяет management DNS и L2-адреса кластера
* **Calico BGP + IPVS proxy** с отключёнными VXLAN и IPIP
* **Split-horizon NodeLocalDNS** стабильно резолвит внутренние зоны

</td>
<td valign="top" width="50%">

### 🛡️ Hardening и панель управления
* **Роль os_baseline:** swap off, модули overlay/br_netfilter, sysctl и chrony
* **Роль node_hardening:** защита SSH, rp_filter, syncookies и зеркала containerd
* **Semaphore UI (systemd):** отдельный пользователь, UMask 0077 и лог запусков

</td>
</tr>
</table>

---

<a id="how-it-works"></a>
## ⚡ Как это работает

1. **Запустите os_baseline** — готовит ядро Linux, сетевой sysctl и синхронизацию времени.
2. **Запустите node_hardening** — закрывает SSH и прописывает зеркала containerd.
3. **Разверните или расширьте кластер** с ролевыми taints через Kubespray.
4. **Эксплуатируйте через Semaphore UI** с общим аудитом и шифрованным Key Store.

```mermaid
flowchart LR
    SEM["Semaphore UI\n(RBAC · Key Store)"] --> ANS["Ansible\n(os_baseline · node_hardening)"]
    ANS --> CP["k8s-cp\nControl Plane"]
    ANS --> N["k8s-i1 · k8s-m1 · k8s-w1\nНоды с ролями"]
    CP <-->|Calico BGP · 1500 MTU| N
```

---

<a id="security"></a>
## 🛡️ Безопасность и надёжность

<table>
<tr>
<td valign="top" width="50%">

### 🔑 Закрытый SSH-доступ
Отключены root-вход, пароли и X11 forwarding; лимит MaxAuthTries равен 3.

</td>
<td valign="top" width="50%">

### 🛡️ Защита сети и ядра
Включены rp_filter, tcp_syncookies и автоперезагрузка при kernel panic.

</td>
</tr>
<tr>
<td valign="top" width="50%">

### 🔒 Защищённый Semaphore
Отдельный nologin-аккаунт и UMask 0077 для базы данных и конфигурации.

</td>
<td valign="top" width="50%">

### ♻️ Автообновление TLS
Ежемесячный systemd-таймер обновляет сертификаты control-plane автоматически.

</td>
</tr>
</table>

---

<a id="deploy"></a>
## 🚀 Быстрый старт

| Шаг | Действие | Проверка |
| :-: | :--- | :--- |
| **1** | Проверить граф inventory и синтаксис плейбуков | Код возврата 0 офлайн |
| **2** | Выполнить os-baseline.yml и node-hardening.yml | Все ноды приведены к эталону |
| **3** | Выполнить verify-cluster.yml | Все ноды Ready, 0 зависших подов |

<details>
<summary>📋 <b>Показать команды проверки и запуска</b></summary>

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
## 🏗️ Стек и ключевые файлы

<div align="center">
  <img src="https://skillicons.dev/icons?i=ansible,kubernetes,linux" alt="Ansible, Kubernetes, Linux" />
</div>

<br />

| Файл | Назначение |
| :--- | :--- |
| **[inventory/production/hosts.ini](inventory/production/hosts.ini)** | Двусетевой inventory Kubespray по ролям |
| **[inventory/production/group_vars/k8s_cluster/k8s-cluster.yml](inventory/production/group_vars/k8s_cluster/k8s-cluster.yml)** | IPVS, NodeLocalDNS и автообновление TLS |
| **[inventory/production/group_vars/k8s_cluster/k8s-net-calico.yml](inventory/production/group_vars/k8s_cluster/k8s-net-calico.yml)** | Calico BGP без инкапсуляции |
| **[roles/os_baseline/tasks/main.yml](roles/os_baseline/tasks/main.yml)** | Отключение swap, модули ядра и chrony |
| **[roles/node_hardening/tasks/main.yml](roles/node_hardening/tasks/main.yml)** | Hardening SSH и зеркала containerd |
| **[semaphore/semaphore.service](semaphore/semaphore.service)** | Защищённый systemd-юнит Semaphore UI |

<details>
<summary>📂 <b>Показать дерево файлов</b></summary>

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
## ❓ Частые вопросы

<details>
<summary><b>Зачем отключать VXLAN и IPIP в Calico?</b></summary>

В едином L2-домене Calico BGP маршрутизирует подсети подов напрямую без заголовков туннелей — ниже задержка и полный 1500 MTU.

</details>

<details>
<summary><b>Нужно ли открывать порт 3000 Semaphore UI в интернет?</b></summary>

Нет — держите его внутри сети или закройте через **[cloudflare-zero-trust-edge](https://github.com/devops-arcgeom/cloudflare-zero-trust-edge/blob/main/README.ru.md)**.

</details>

---

<div align="center">

<p>
  <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md#track-b">🏠 <b>Назад к портфолио</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/devops-arcgeom/onprem-kubernetes-platform/blob/main/README.ru.md"><b>onprem-kubernetes-platform</b></a> &nbsp;·&nbsp;
  <a href="#deploy">запуск</a> &nbsp;·&nbsp;
  <a href="#security">безопасность</a> &nbsp;·&nbsp;
  <a href="#faq">faq</a>
</p>

<p><b>Часть <a href="https://github.com/devops-arcgeom/devops-portfolio/blob/main/README.ru.md">DevOps-портфолио</a> — Тег: on-prem.</b></p>

<p><sub>#Ansible &nbsp;·&nbsp; #Kubespray &nbsp;·&nbsp; #CalicoBGP &nbsp;·&nbsp; #IPVS &nbsp;·&nbsp; #SemaphoreUI</sub></p>

</div>
