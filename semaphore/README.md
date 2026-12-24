<div align="right">
  🌍 <b>English</b> &nbsp;|&nbsp; <a href="README.ru.md"><b>Русский</b></a>
</div>

# Semaphore UI Setup &amp; Hardening

Self-hosted control plane for executing bare-metal Ansible and Kubespray playbooks with RBAC, audit logs, and encrypted secret storage.

<details>
<summary>📋 <b>View systemd Installation Commands</b></summary>

```console
sudo useradd --system --user-group --home-dir /var/lib/semaphore --shell /usr/sbin/nologin semaphore
sudo install -d -m 0700 -o semaphore -g semaphore /var/lib/semaphore /var/lib/semaphore/projects
sudo cp semaphore.service /etc/systemd/system/semaphore.service
sudo systemctl daemon-reload
sudo systemctl enable --now semaphore
```

</details>

## Security &amp; Access Hygiene

* **Least privilege:** Runs as dedicated semaphore user with UMask 0077 and mode 600 on config.json and database.sqlite.
* **Key Store isolation:** Store SSH keys and inventory credentials in Semaphore's encrypted Key Store — never commit secrets to Git.
* **Network exposure:** Never expose port 3000 directly to the internet — front it with TLS reverse proxy or **[cloudflare-zero-trust-edge](https://github.com/devops-uz-support/cloudflare-zero-trust-edge)**.
