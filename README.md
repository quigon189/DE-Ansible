## Подготовка managed nodes

- Установить и настроить openssh-server, libvirt + kvm/qemu, python3-libvirt, python3-xml

```bash
sudo apt-get update
sudo apt-get install -y libvirt-daemon libvirt-kvm qemu-kvm python3-module-libvirt python3-module-lxml openssh-server
```

```bash
sudo systemctl enable --now libvirtd
sudo systemctl enable --now sshd
```

```bash
sudo useradd -m -s /bin/bash имя_пользователя
sudo passwd имя_пользователя
```

```bash
echo "имя_пользователя ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/ansible
chmod 0440 /etc/sudoers.d/ansible
visudo -c
```

- для доступа пользователя без root к обордованию user session. у ansible пользователя есть доступ к root

```bash
sudo gpasswd -a имя_пользователя vmusers
```

## Подготовка controle node

- Установить необходимы зависимости:

```bash
sudo apt-get update
sudo apt-get install ansible openssh-server git
```

- Установить модуль libvirt для ansible

```bash
ansible-galaxy collection install community.libvirt
ansible-galaxy collection list | grep libvirt
```

- Настройка ssh подключния

```bash
ssh-keygen -t ed25519 -C "ansible-control-node"
ssh-copy-id -i ~/.ssh/id_ed25519.pub ansible@IP_УПРАВЛЯЕМОЙ_НОДЫ
ssh ansible@IP_УПРАВЛЯЕМОЙ_НОДЫ
```
