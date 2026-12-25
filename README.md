# Управление учебной инфраструктурой Proxmox VE

Репозиторий содержит Ansible playbook'и для подготовки нод Proxmox VE, сборки cloud-init шаблонов ВМ, управления пользователями PVE и рабочими местами.

## Требования и подготовка окружения

### Proxmox VE ноды

Операции выполняются на машине с установленным Proxmox VE. В текущем руководстве используется Альт Образование с пакетом `pve` из стандартного репозитория (`p11`), включая `ifupdown2`; `etcnet` и `NetworkManager` должны быть отключены.

1. Установить и включить SSH, а также необходимые пакеты:

```bash
sudo apt-get update
sudo apt-get install -y openssh-server rsync python3-module-proxmoxer python3-module-requests
sudo systemctl enable --now sshd
```

2. Создать пользователя `ansible` и настроить sudo без пароля:

```bash
sudo useradd -m -s /bin/bash ansible
sudo passwd ansible

echo "ansible ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/ansible
sudo chmod 0440 /etc/sudoers.d/ansible
sudo visudo -c
```

3. С control node скопировать SSH-ключ на ноду.

### Хранилище PVE

Для сборки шаблонов используется dir-хранилище (в конфиге по умолчанию `local`). Для него должны быть разрешены типы содержимого `images`, `import` и `snippets`:

```bash
# Посмотреть текущие типы содержимого
sudo pvesm status
sudo cat /etc/pve/storage.cfg

# Включить необходимые типы содержимого
sudo pvesm set local --content iso,vztmpl,backup,images,import,snippets
```

Playbook самостоятельно создаёт каталоги:

- `/var/lib/vz/import` — для синхронизированных образов (`storage.import_dir`);
- `/var/lib/vz/snippets` — для cloud-init user-data (`storage.snippet_dir`).

Если используются другие имена хранилищ или путей, измените `config/clusters.yaml`. Убедитесь, что на хранилище достаточно места: исходный qcow2 и диски собранных шаблонов занимают несколько гигабайт.

### Control node

```bash
sudo apt-get update
sudo apt-get install -y ansible git rsync python3-module-proxmoxer python3-module-requests
```

Установить коллекцию Proxmox:

```bash
ansible-galaxy collection install community.proxmox
ansible-galaxy collection list | grep proxmox
```

Настроить SSH-доступ к нодам PVE:

```bash
ssh-keygen -t ed25519 -C "ansible-control-node"
ssh-copy-id -i ~/.ssh/id_ed25519.pub ansible@IP_УПРАВЛЯЕМОЙ_НОДЫ
```

Модули `community.proxmox` выполняются на `localhost`, поэтому Python-модули `proxmoxer` и `requests` нужны на control node.

### Managed nodes (рабочие места)

Для рабочих мест (`workplaces`) понадобятся SSH-доступ под пользователем `ansible` и sudo без пароля — аналогично настройке нод PVE.

## Конфигурация

Каталоги `config/` и `images/` исключены из Git. Скопируйте примеры и отредактируйте:

```bash
cp -r config.example.d config
mkdir -p images
cp /path/to/alt-p11-cloud-x86_64.qcow2 images/
```

Актуальные примеры с комментариями находятся в `config.example.d/`.

### `config/clusters.yaml`

Описывает ноды/кластеры Proxmox VE:

- `name` — имя ноды; должно совпадать с `inventory_hostname` при выполнении задач на ноде;
- `group` — группа inventory (для шаблонов должна быть `pve_clusters`);
- `api_host`, `api_user`, `api_password` — доступ к Proxmox API;
- `storage.local` — PVE storage для `import` и `snippets`;
- `storage.disk` — storage для импортированного диска шаблона (по умолчанию равен `storage.local`);
- `storage.import_dir`, `storage.snippet_dir` — каталоги на ноде (по умолчанию `/var/lib/vz/import` и `/var/lib/vz/snippets`);
- `network.bridge_default` — мост, через который ВМ собирается и получает доступ к репозиториям;
- `users` — пользователи PVE для `pve_users.yaml`.

### `config/templates.yaml`

Описывает шаблоны. Каждый шаблон из списка собирается на каждом кластере из `clusters.yaml`.

Основные поля:

- `name` — имя шаблона и имя cloud-init snippet;
- `vmid` — VMID шаблона; если он занят другой ВМ, playbook упадёт с ошибкой;
- `local_source` — путь к исходному qcow2 относительно каталога playbook (образ синхронизируется на ноды в `import_dir`);
- `ostype` (по умолчанию `l26`), `memory` (512), `cores` (1);
- `cloud_init.user`, `cloud_init.password` — пользователь и пароль, создаваемые cloud-init (SSH-вход по паролю отключён, пароль используется для консоли);
- `cloud_init.ipconfig0` — сеть на время сборки (обычно `ip=dhcp`);
- `cloud_init.packages` — пакеты, устанавливаемые в образ во время сборки (требуется доступ к репозиториям из собираемой ВМ);
- `cloud_init.frr_daemons` — необязательный список демонов FRR; для них создаётся `/etc/frr/daemons.conf` с `<daemon>=yes` (например, `bgpd`, `ospfd`, `ospf6d`);
- `cloud_init.cloud_config.write_files` — файлы, создаваемые cloud-init (например, универсальный netplan для клонов и `/etc/sysctl.d/99-ip-forward.conf`);
- `cloud_init.cloud_config.runcmd` — дополнительные команды, выполняемые после установки пакетов и до выключения ВМ.

Универсальный `/etc/netplan/50-cloud-init.yaml` с `match: name: "en*"` и `dhcp4: true` нужен, чтобы клоны получали сеть с новым MAC-адресом. Иначе cloud-init при сборке привяжет netplan к MAC сборочной ВМ.

### `config/workplaces.yaml`

Описывает рабочие места и локальных пользователей:

- `name` — имя хоста в inventory;
- `group` — группа inventory (обычно `workplaces`);
- `host` — адрес managed node;
- `local_users` — список пользователей с полями `name`, `groups`, `comment`, `password_hash`.

### `config/polygons.yaml`

Пример структуры описания учебного полигона. В текущих playbook пока не используется и оставлен как заготовка.

## Playbooks

### `pve_templates.yaml` — сборка шаблонов

```bash
ansible-playbook pve_templates.yaml
```

Что делает playbook:

1. Собирает динамический inventory из конфигурации (`_build_inventory.yaml`).
2. На нодах `pve_clusters`:
   - создаёт каталоги `import_dir` и `snippet_dir`;
   - синхронизирует `images/` в `import_dir`;
   - генерирует cloud-init snippet `/var/lib/vz/snippets/<name>-user.yaml`.
3. Snippet содержит:
   - пользователя из `cloud_init` с паролем, `lock_passwd: false`, `shell: /bin/bash`;
   - установку пакетов из `cloud_init.packages` через `apt-get update/install` (с `set -e`);
   - генерацию `/etc/frr/daemons.conf` при заданном `frr_daemons`;
   - файлы и команды из `cloud_config`;
   - `touch /etc/cloud/cloud-init.disabled` — cloud-init отключается в будущих клонах для быстрой загрузки;
   - `poweroff` после завершения сборки.
4. На `localhost` через Proxmox API:
   - проверяет конфликт VMID;
   - пропускает шаблоны, уже существующие по имени;
   - создаёт ВМ с cloud-init диском `ide2`, сетью `net0` на `bridge_default`, `ipconfig0` и `cicustom`;
   - импортирует диск из `<storage.local>:import/<basename>` на `storage.disk`;
   - ставит загрузку с `scsi0`, запускает ВМ и ждёт её выключения (до 10 минут);
   - удаляет cloud-init диск `ide2` и настройки `cicustom,ipconfig0,net0,ciupgrade`;
   - преобразует ВМ в шаблон.

Повторный запуск идемпотентен: существующие шаблоны пропускаются.

Во время сборки ВМ должна иметь доступ к репозиториям пакетов. После сборки пакеты уже находятся в образе, поэтому клонам интернет для установки не нужен.

### `cleanup_templates.yaml` — удаление шаблонов и образов

Playbook поддерживает теги:

```bash
# Полностью удалить шаблоны (ВМ, диски, purge) и cloud-init snippets
ansible-playbook cleanup_templates.yaml --tags templates

# Удалить только синхронизированные образы из import_dir на нодах PVE
ansible-playbook cleanup_templates.yaml --tags images

# Выполнить полную очистку (шаблоны + snippets + образы)
ansible-playbook cleanup_templates.yaml
```

Удаляются только ВМ, имя которых совпадает с `templates[].name`, и только образы, указанные в `templates[].local_source`. Остальные файлы в `import_dir` не затрагиваются.

> Если у шаблона есть linked-клоны, PVE не позволит удалить базовый образ шаблона, пока клоны не удалены.

### `pve_users.yaml` и `cleanup_pve_users.yaml` — пользователи PVE

```bash
ansible-playbook pve_users.yaml
ansible-playbook cleanup_pve_users.yaml
```

Создают и удаляют пользователей PVE из списка `clusters[].users`.

### `workplaces.yaml` и `cleanup_workplaces.yaml` — рабочие места

```bash
ansible-playbook workplaces.yaml
ansible-playbook cleanup_workplaces.yaml
```

Создают и удаляют локальных пользователей на хостах из `config/workplaces.yaml`.

### `_build_inventory.yaml`

Служебный playbook: формирует inventory из `config/clusters.yaml` и `config/workplaces.yaml`, добавляя хосты в группы `pve_clusters` и `workplaces`. Подключается через `import_playbook` в остальных playbook'ах.

## Проверка

На ноде PVE:

```bash
sudo qm list
sudo qm config 9000
sudo ls -la /var/lib/vz/snippets /var/lib/vz/import
```

Проверка собранного шаблона: склонировать его, добавить сетевой интерфейс на `vmbr0`, включить qemu-guest-agent и запустить. В клоне должны быстро подняться DHCP, установленные пакеты, нужные сервисы и действовать настройки из `cloud_config`.
