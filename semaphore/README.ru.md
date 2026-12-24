<div align="right">
  🌍 <a href="README.md"><b>English</b></a> &nbsp;|&nbsp; <b>Русский</b>
</div>

# Установка и hardening Semaphore UI

Self-hosted панель управления для запуска bare-metal плейбуков Ansible и Kubespray с RBAC, журналом запусков и шифрованным хранилищем секретов.

<details>
<summary>📋 <b>Показать команды установки systemd-сервиса</b></summary>

```console
sudo useradd --system --user-group --home-dir /var/lib/semaphore --shell /usr/sbin/nologin semaphore
sudo install -d -m 0700 -o semaphore -g semaphore /var/lib/semaphore /var/lib/semaphore/projects
sudo cp semaphore.service /etc/systemd/system/semaphore.service
sudo systemctl daemon-reload
sudo systemctl enable --now semaphore
```

</details>

## Безопасность и гигиена доступа

* **Минимальные права:** Работает от выделенного пользователя semaphore с UMask 0077 и правами 600 на config.json и database.sqlite.
* **Изоляция ключей:** Храните SSH-ключи и доступы в шифрованном Key Store Semaphore — никогда не коммитьте секреты в Git.
* **Сетевой доступ:** Не выставляйте порт 3000 напрямую в интернет — закройте его TLS-прокси или **[cloudflare-zero-trust-edge](https://github.com/devops-uz-support/cloudflare-zero-trust-edge/blob/main/README.ru.md)**.
