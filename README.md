# Proxmox HAProxy Load Balancer (OpenTofu + Ansible)

Инфраструктура как код (IaC) для быстрого развертывания отказоустойчивого L4-балансировщика нагрузки на базе **Debian 13** и **HAProxy** в среде **Proxmox VE**.

Балансировщик распределяет веб-трафик (`80`, `443`) и почтовый трафик (`25`, `465`, `587`, `993`) между двумя воркерами с поддержкой `PROXY protocol v2` для передачи реальных IP-адресов клиентов.

---

## Структура проекта

```text
.
├── main.tf                    # Конфигурация ВМ и Cloud-Init для OpenTofu
├── cloud-init.yaml.tftpl      # Шаблон первичной настройки ОС (юзер, SSH, базовый UFW)
├── terraform.tfvars.example   # Пример файла переменных (скопировать в terraform.tfvars)
├── ansible/
│   ├── hosts.ini              # Инвентарь Ansible (в .gitignore, создается вручную)
│   ├── security.yml           # Настройка UFW, Fail2ban, sysctl и защита SSH
│   └── haproxy.yml            # Установка и конфигурация HAProxy
└── .gitignore                 # Исключение секретов, стейта и образов из Git
```

---

## Требования на управляющей машине

Перед запуском убедитесь, что установлены:
* **OpenTofu** (`tofu`) >= 1.6.0
* **Ansible** (`ansible-playbook`)
* **sshpass** (необходим для подключения Ansible по паролю):
  ```bash
  sudo apt update && sudo apt install -y sshpass
  ```

*(Примечание: если реестр `registry.opentofu.org` недоступен, настройте зеркало провайдеров в `~/.tofurc`).*

---

## Быстрый старт (развертывание с нуля)

### 1. Подготовка переменных OpenTofu
Скопируйте шаблон переменных и заполните своими данными (IP, VLAN, ресурсы ВМ, токен Proxmox и пароли):
```bash
cp terraform.tfvars.example terraform.tfvars
nano terraform.tfvars
```

### 2. Создание виртуальной машины
```bash
tofu init
tofu plan
tofu apply
```
*(Если образ `debian-13-genericcloud-amd64.img` уже существует в хранилище Proxmox, измените `file_name` в `main.tf` или укажите прямой путь к существующему образу).*

### 3. Подготовка инвентаря Ansible
Создайте файл `ansible/hosts.ini` (он добавлен в `.gitignore` и не попадет в репозиторий):
```ini
[lb]
lb-proxy-01 ansible_host=<IP_БАЛАНСИРОВЩИКА> ansible_user=admin ansible_password=<ПАРОЛЬ_ВМ> ansible_become_password=<ПАРОЛЬ_ВМ>
```

### 4. Настройка безопасности и сети
Раскатайте базовую защиту (закрытие SSH по подсетям через UFW, Fail2ban, сетевой тюнинг ядра):
```bash
cd ansible
ANSIBLE_HOST_KEY_CHECKING=False ansible-playbook -i hosts.ini security.yml
```

### 5. Установка и настройка HAProxy
Укажите реальные IP-адреса воркеров (`worker_1_ip`, `worker_2_ip`) и пароль от статистики (`stats_pass`) в файле `ansible/haproxy.yml`, затем запустите плейбук:
```bash
ANSIBLE_HOST_KEY_CHECKING=False ansible-playbook -i hosts.ini haproxy.yml
```

---

## Мониторинг и статистика

Веб-интерфейс статистики HAProxy доступен только из доверенных подсетей (`admin_cidrs`):

* **URL:** `http://<ip-haproxy>:8404/stats`
* **Логин и пароль:** задаются в файле `ansible/haproxy.yml` в переменных `stats_user` и `stats_pass`.

---

## Переконфигурация и обслуживание

* **Изменить IP воркеров, порты или отключить `send-proxy-v2`:**
  Отредактируйте блок `vars` в `ansible/haproxy.yml` и повторно запустите плейбук (конфиг автоматически проверится через `haproxy -c` перед перезапуском службы):
  ```bash
  ANSIBLE_HOST_KEY_CHECKING=False ansible-playbook -i hosts.ini haproxy.yml
  ```
* **Добавить новую админскую подсеть для SSH или статистики:**
  Обновите список `admin_cidrs` в `ansible/security.yml` и `ansible/haproxy.yml`, после чего прогоните оба плейбука.
