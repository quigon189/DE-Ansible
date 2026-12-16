## Подготовка Proxmox nodes
Все операции будут выполнятся на машине с установленной Proxmox VE. Для текущего руководства используется Альт Образование на котором из стандартного репозитория (p11) учтановлен `pve` и все требуемые зависимости, включая `ifupdown2` и отключены `etcnet` и `NetworkManager`

## Подготовка managed nodes

- Установить и настроить `openssh-server`, `python3-module-proxmoxer` и `python3-module-requests`

```bash
sudo apt-get update
sudo apt-get install -y python3-module-proxmoxer python3-module-requests openssh-server
```

```bash
sudo systemctl enable --now sshd
```

```bash
sudo useradd -m -s /bin/bash ansible
sudo passwd ansible
```

```bash
echo "имя_пользователя ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/ansible
chmod 0440 /etc/sudoers.d/ansible
visudo -c
```

## Подготовка controle node

- Установить необходимы зависимости:

```bash
sudo apt-get update
sudo apt-get install ansible git
```

- Установить модуль libvirt для ansible

```bash
ansible-galaxy collection install community.proxmox
ansible-galaxy collection list | grep proxmox
```

- Настройка ssh подключния

```bash
ssh-keygen -t ed25519 -C "ansible-control-node"
ssh-copy-id -i ~/.ssh/id_ed25519.pub ansible@IP_УПРАВЛЯЕМОЙ_НОДЫ
ssh ansible@IP_УПРАВЛЯЕМОЙ_НОДЫ
```
