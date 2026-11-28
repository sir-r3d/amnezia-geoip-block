# AmneziaWG Russia Egress Block

**[English](#english) | [Русский](#русский)**

This project documents a narrow server-side firewall policy for self-hosted
AmneziaWG. It blocks VPN clients from reaching IP ranges registered to Russia,
while leaving the Ubuntu host and other VPN/proxy services unchanged.
It is useful when a server hosts multiple services and AmneziaWG users should
not accidentally connect to Russian destinations through the VPN server.

The policy filters destination IPs, not website ownership. A Russian service
hosted on a foreign IP may not be blocked, and a non-Russian service using a
Russian-registered IP may be blocked. The examples target Docker with the
`iptables-nft` backend and Docker's `DOCKER-USER` chain. Inspect every server
before applying them.

**Русский.** Это руководство по серверной блокировке российских IP-адресов
назначения для клиентов собственного AmneziaWG. Оно нужно, чтобы пользователи
случайно не открывали российские сайты через IP VPN-сервера, не затрагивая
другие VPN/прокси и трафик хоста. Фильтрация по GeoIP приблизительна:
местонахождение IP и принадлежность сайта могут не совпадать. Команды рассчитаны
на Docker с `iptables-nft` и `DOCKER-USER`; сначала проверьте свою конфигурацию.

## English

### Scope and safety

- AmneziaWG client traffic is filtered; host-originated traffic is not.
- Other VPN or proxy containers are excluded by matching the AmneziaWG-only
  container address and Docker bridge.
- Existing firewall rules and Docker-managed chains are not modified directly.
- IPv4 is implemented below. IPv6 must be inspected and configured separately
  if the VPN clients have IPv6 Internet access.
- Keep a second SSH session or provider console open while changing firewall
  rules. Never flush the complete firewall remotely.

### 1. Inspect the server

Run as root or prefix commands with `sudo`:

```bash
ip -br addr
docker ps
docker network ls
iptables -V
iptables -S DOCKER-USER
ip6tables -S DOCKER-USER
systemctl is-active docker nftables
```

Identify the AmneziaWG container by its image or name. Do not assume a fixed
container name. This guide does not apply unchanged if AmneziaWG is not in
Docker, if Docker uses its native nftables backend, or if `DOCKER-USER` is not
present. In those cases identify the actual `forward` path and use a separate
nftables policy instead.

### 2. Identify the AmneziaWG-only path

Replace the placeholder with the actual container name:

```bash
AMNEZIA_CONTAINER='replace-with-container-name'
docker exec "$AMNEZIA_CONTAINER" ip -br addr
docker exec "$AMNEZIA_CONTAINER" ip route
docker exec "$AMNEZIA_CONTAINER" ip -6 route
docker exec "$AMNEZIA_CONTAINER" iptables -t nat -S POSTROUTING
docker inspect -f '{{range .NetworkSettings.Networks}}{{.NetworkID}} {{.IPAddress}} {{end}}' "$AMNEZIA_CONTAINER"
ip -br addr
ip -6 route
```

Record all of the following:

1. The VPN tunnel interface and client subnet inside the container.
2. The container's outbound interface and its NAT rule.
3. The container's post-NAT IPv4 address.
4. The host Docker bridge used by that outbound path.

Do not confuse the VPN client subnet with the container's post-NAT address.
Inspect other containers so the selected source address cannot include another
VPN or proxy service. If AmneziaWG has multiple outbound paths, filter each
path or filter inside the AmneziaWG network namespace before NAT.

Check IPv6 carefully. If clients have IPv6 access, the IPv4 policy below does
not provide complete protection. Add and test an IPv6 rule on the actual IPv6
client path before claiming dual-stack coverage.

### 3. Install dependencies and set selectors

```bash
apt-get update
apt-get install -y ipset curl ca-certificates python3
install -d -m 0755 /var/lib/amnezia-ru-block
```

Create `/etc/default/amnezia-ru-block`, replacing both values with the results
from the previous step:

```bash
cat > /etc/default/amnezia-ru-block <<'EOF'
AMNEZIA_BRIDGE='replace-with-bridge-name'
AMNEZIA_CONTAINER_IP='replace-with-container-ipv4'
EOF
```

### 4. Install the list updater

Create `/usr/local/sbin/update-amnezia-ru-block`:

```bash
cat > /usr/local/sbin/update-amnezia-ru-block <<'SCRIPT'
#!/bin/bash
set -euo pipefail
source /etc/default/amnezia-ru-block
state=/var/lib/amnezia-ru-block
tmp=$(mktemp -d)
trap 'rm -rf "$tmp"' EXIT

curl -fsSL --max-time 60 \
  https://www.ipdeny.com/ipblocks/data/aggregated/ru-aggregated.zone \
  -o "$tmp/ru4.zone"
curl -fsSL --max-time 60 \
  https://www.ipdeny.com/ipv6/ipaddresses/aggregated/ru-aggregated.zone \
  -o "$tmp/ru6.zone"

python3 - "$tmp/ru4.zone" "$tmp/ru6.zone" "$tmp/ru4.restore" <<'PY'
import ipaddress
import sys

counts = []
with open(sys.argv[3], 'w', encoding='ascii') as commands:
    for path, family in ((sys.argv[1], 4), (sys.argv[2], 6)):
        count = 0
        with open(path, encoding='ascii') as source:
            for line in source:
                line = line.strip()
                if not line or line.startswith('#'):
                    continue
                network = ipaddress.ip_network(line, strict=False)
                if network.version != family:
                    raise ValueError(f'Unexpected IP family: {line}')
                count += 1
                if family == 4:
                    commands.write(f'add amnezia_ru4_new {network}\n')
        counts.append(count)
    if counts[0] < 1000 or counts[1] < 100:
        raise ValueError(f'Unexpectedly short lists: {counts}')
PY

ipset create amnezia_ru4 hash:net family inet hashsize 16384 maxelem 20000 -exist
ipset destroy amnezia_ru4_new 2>/dev/null || true
ipset create amnezia_ru4_new hash:net family inet hashsize 16384 maxelem 20000
ipset restore < "$tmp/ru4.restore"
ipset swap amnezia_ru4_new amnezia_ru4
ipset destroy amnezia_ru4_new
cp "$tmp/ru4.zone" "$state/ru4.zone"
cp "$tmp/ru6.zone" "$state/ru6.zone"

iptables -C DOCKER-USER -i "$AMNEZIA_BRIDGE" -s "$AMNEZIA_CONTAINER_IP" \
  -m set --match-set amnezia_ru4 dst -j DROP 2>/dev/null || \
iptables -I DOCKER-USER 1 -i "$AMNEZIA_BRIDGE" -s "$AMNEZIA_CONTAINER_IP" \
  -m set --match-set amnezia_ru4 dst -j DROP
SCRIPT
chmod 0755 /usr/local/sbin/update-amnezia-ru-block
bash -n /usr/local/sbin/update-amnezia-ru-block
```

The IPv6 list is downloaded, validated, and stored, but is not enforced by this
IPv4 rule. The IPv4 set is replaced atomically, so an existing valid set remains
attached while a new list is loaded. The script does not flush or replace
existing firewall rules.

### 5. Apply and inspect the rule

```bash
/usr/local/sbin/update-amnezia-ru-block
ipset list amnezia_ru4 | grep -E 'Name:|Number of entries:'
iptables -S DOCKER-USER
iptables -L DOCKER-USER -v -n
```

Expect a large IPv4 set and one rule scoped to the discovered bridge and
AmneziaWG container address. Do not continue if the rule matches a shared
bridge/address used by another service.

### 6. Test from an actual AmneziaWG client

First test an allowed destination:

```bash
curl -4 -I https://example.com
```

Then choose a current address from the set and verify membership:

```bash
ipset test amnezia_ru4 <IP-ADDRESS>
```

From a connected AmneziaWG client, try that address with a short timeout. The
connection should fail. Confirm that the matching counter increases:

```bash
iptables -L DOCKER-USER -v -n
```

An unreachable IP alone does not prove the firewall worked. Test any other VPN
or proxy service separately. Check the client split-tunnel configuration: traffic
excluded from the VPN goes directly from the client device and cannot be blocked
by this server. Test IPv6 separately when it is available.

### 7. Enable boot loading and daily updates

```bash
cat > /etc/systemd/system/amnezia-ru-block.service <<'EOF'
[Unit]
Description=Load AmneziaWG Russia destination block set
After=network-online.target docker.service
Wants=network-online.target docker.service

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/update-amnezia-ru-block

[Install]
WantedBy=multi-user.target
EOF
cat > /etc/systemd/system/amnezia-ru-block.timer <<'EOF'
[Unit]
Description=Refresh AmneziaWG Russia destination block set

[Timer]
OnBootSec=10min
OnUnitActiveSec=1d
RandomizedDelaySec=30min
Persistent=true

[Install]
WantedBy=timers.target
EOF
systemctl daemon-reload
systemctl enable amnezia-ru-block.service
systemctl enable --now amnezia-ru-block.timer
systemctl start amnezia-ru-block.service
systemctl list-timers amnezia-ru-block.timer
journalctl -u amnezia-ru-block.service -n 30 --no-pager
```

There may be a short unfiltered period before the boot service finishes. If a
fail-closed policy from the first packet is required, design and test an earlier
boot-time firewall policy. Investigate update failures; do not silently replace
a working list with an empty or malformed download.

### 8. Maintenance and rollback

```bash
systemctl status amnezia-ru-block.service amnezia-ru-block.timer
journalctl -u amnezia-ru-block.service -n 50 --no-pager
iptables -L DOCKER-USER -v -n
ipset list amnezia_ru4 | grep -E 'Name:|Number of entries:'
```

If the container address or bridge changes, update
`/etc/default/amnezia-ru-block`, remove the old scoped rule, run the service,
and repeat the tests. Do not widen the rule to all Docker traffic without
checking every hosted service.

To disable the policy:

```bash
systemctl disable --now amnezia-ru-block.timer amnezia-ru-block.service
source /etc/default/amnezia-ru-block
iptables -D DOCKER-USER -i "$AMNEZIA_BRIDGE" -s "$AMNEZIA_CONTAINER_IP" \
  -m set --match-set amnezia_ru4 dst -j DROP
ipset destroy amnezia_ru4
```

## Русский

Этот проект описывает узкую серверную политику firewall для собственного
AmneziaWG. Она запрещает VPN-клиентам подключаться к IP-сетям, зарегистрированным
в России, но не изменяет трафик самого Ubuntu-хоста и других VPN или прокси.
Это полезно, когда на одном сервере работают несколько сервисов и
нужно не допустить случайные подключения пользователей AmneziaWG к российским
направлениям.

Фильтрация выполняется по IP-адресу назначения, а не по владельцу сайта.
Российский сервис на иностранном IP может не попасть под блокировку, а другой
сервис на российском IP может быть заблокирован. Примеры рассчитаны на Docker
с бэкендом `iptables-nft` и цепочкой `DOCKER-USER`. Перед применением проверьте
конкретный сервер.

### Область действия и безопасность

- Фильтруется только трафик клиентов AmneziaWG.
- Другие VPN и прокси исключаются через адрес контейнера и Docker-мост.
- Существующие правила и цепочки Docker напрямую не редактируются.
- Ниже реализована IPv4-фильтрация. Если у клиентов есть IPv6-доступ, IPv6
  нужно отдельно исследовать и настроить.
- Оставьте вторую SSH-сессию или консоль провайдера. Не очищайте весь firewall
  при удалённом подключении.

### 1. Проверка сервера

```bash
ip -br addr
iptables -V
iptables -S DOCKER-USER
ip6tables -S DOCKER-USER
systemctl is-active docker nftables
```

Найдите контейнер AmneziaWG по имени или образу. Не используйте фиксированное
имя контейнера. Если AmneziaWG работает не в Docker, отсутствует `DOCKER-USER`
или Docker использует нативный nftables-бэкенд, эта инструкция не применяется
без изменений. Найдите фактический путь через `forward` и создайте отдельную
политику nftables. Не очищайте весь набор правил, не заменяйте
`/etc/nftables.conf` и не редактируйте существующие правила без проверки их назначения.

### 2. Определение пути AmneziaWG

Замените значение переменной на имя контейнера:

```bash
AMNEZIA_CONTAINER='replace-with-container-name'
docker exec "$AMNEZIA_CONTAINER" ip -br addr
docker exec "$AMNEZIA_CONTAINER" ip route
docker exec "$AMNEZIA_CONTAINER" ip -6 route
docker exec "$AMNEZIA_CONTAINER" iptables -t nat -S POSTROUTING
docker inspect -f '{{range .NetworkSettings.Networks}}{{.NetworkID}} {{.IPAddress}} {{end}}' "$AMNEZIA_CONTAINER"
ip -br addr
ip -6 route
```

Определите интерфейс VPN и подсеть клиентов, исходящий интерфейс контейнера и
NAT, адрес контейнера после NAT и Docker-мост на хосте. Не путайте подсеть VPN
клиентов с адресом контейнера. Проверьте остальные контейнеры, чтобы правило не
захватило другой VPN или прокси. При нескольких исходящих путях учтите каждый
из них или фильтруйте до NAT внутри сетевого пространства AmneziaWG.

Если у клиентов есть IPv6-доступ, IPv4-правила недостаточно. Добавьте отдельное
IPv6-правило на фактическом пути и протестируйте оба семейства адресов.

### 3. Установка и селекторы

```bash
apt-get update
apt-get install -y ipset curl ca-certificates python3
install -d -m 0755 /var/lib/amnezia-ru-block
cat > /etc/default/amnezia-ru-block <<'EOF'
AMNEZIA_BRIDGE='replace-with-bridge-name'
AMNEZIA_CONTAINER_IP='replace-with-container-ipv4'
EOF
```

### 4. Установка скрипта обновления

Создайте `/usr/local/sbin/update-amnezia-ru-block`:

```bash
cat > /usr/local/sbin/update-amnezia-ru-block <<'SCRIPT'
#!/bin/bash
set -euo pipefail
source /etc/default/amnezia-ru-block
state=/var/lib/amnezia-ru-block
tmp=$(mktemp -d)
trap 'rm -rf "$tmp"' EXIT

curl -fsSL --max-time 60 \
  https://www.ipdeny.com/ipblocks/data/aggregated/ru-aggregated.zone \
  -o "$tmp/ru4.zone"
curl -fsSL --max-time 60 \
  https://www.ipdeny.com/ipv6/ipaddresses/aggregated/ru-aggregated.zone \
  -o "$tmp/ru6.zone"

# Проверка формата и достаточной длины обоих списков.
python3 - "$tmp/ru4.zone" "$tmp/ru6.zone" "$tmp/ru4.restore" <<'PY'
import ipaddress
import sys

counts = []
with open(sys.argv[3], 'w', encoding='ascii') as commands:
    for path, family in ((sys.argv[1], 4), (sys.argv[2], 6)):
        count = 0
        with open(path, encoding='ascii') as source:
            for line in source:
                line = line.strip()
                if not line or line.startswith('#'):
                    continue
                network = ipaddress.ip_network(line, strict=False)
                if network.version != family:
                    raise ValueError(f'Unexpected IP family: {line}')
                count += 1
                if family == 4:
                    commands.write(f'add amnezia_ru4_new {network}\n')
        counts.append(count)
    if counts[0] < 1000 or counts[1] < 100:
        raise ValueError(f'Unexpectedly short lists: {counts}')
PY

# Атомарная замена набора без отключения действующего правила.
ipset create amnezia_ru4 hash:net family inet hashsize 16384 maxelem 20000 -exist
ipset destroy amnezia_ru4_new 2>/dev/null || true
ipset create amnezia_ru4_new hash:net family inet hashsize 16384 maxelem 20000
ipset restore < "$tmp/ru4.restore"
ipset swap amnezia_ru4_new amnezia_ru4
ipset destroy amnezia_ru4_new
cp "$tmp/ru4.zone" "$state/ru4.zone"
cp "$tmp/ru6.zone" "$state/ru6.zone"

iptables -C DOCKER-USER -i "$AMNEZIA_BRIDGE" -s "$AMNEZIA_CONTAINER_IP" \
  -m set --match-set amnezia_ru4 dst -j DROP 2>/dev/null || \
iptables -I DOCKER-USER 1 -i "$AMNEZIA_BRIDGE" -s "$AMNEZIA_CONTAINER_IP" \
  -m set --match-set amnezia_ru4 dst -j DROP
SCRIPT
```

Затем проверьте синтаксис:

```bash
chmod 0755 /usr/local/sbin/update-amnezia-ru-block
bash -n /usr/local/sbin/update-amnezia-ru-block
```

Скрипт загружает и проверяет IPv4/IPv6-списки IPdeny, атомарно заменяет IPv4
`ipset` и добавляет правило только для указанного Docker-моста и адреса
контейнера. IPv6-список сохраняется, но IPv6-блокировка не включается этим
IPv4-правилом.

### 5. Применение и проверка

```bash
/usr/local/sbin/update-amnezia-ru-block
ipset list amnezia_ru4 | grep -E 'Name:|Number of entries:'
iptables -S DOCKER-USER
iptables -L DOCKER-USER -v -n
```

Должен появиться большой IPv4-набор и одно правило, ограниченное обнаруженными
адресом контейнера и мостом. Если адрес или мост используются несколькими
сервисами, остановитесь и уточните путь.

### 6. Тестирование

Сначала проверьте разрешённый адрес:

```bash
curl -4 -I https://example.com
```

Проверьте тестовый российский IP в наборе:

```bash
ipset test amnezia_ru4 <IP-АДРЕС>
```

Из подключённого VPN-клиента попробуйте соединиться с этим IP с коротким
тайм-аутом. Запрос должен завершиться ошибкой, а счётчик правила увеличиться:

```bash
iptables -L DOCKER-USER -v -n
```

Недоступность адреса сама по себе ничего не доказывает. Отдельно проверьте
другие VPN или прокси, split tunneling и IPv6. Тест из контейнера не заменяет
сквозную проверку из реального VPN-клиента.

### 7. Автозагрузка и обновление

Создайте службу и таймер:

```bash
cat > /etc/systemd/system/amnezia-ru-block.service <<'EOF'
[Unit]
Description=Load AmneziaWG Russia destination block set
After=network-online.target docker.service
Wants=network-online.target docker.service

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/update-amnezia-ru-block

[Install]
WantedBy=multi-user.target
EOF
cat > /etc/systemd/system/amnezia-ru-block.timer <<'EOF'
[Unit]
Description=Refresh AmneziaWG Russia destination block set

[Timer]
OnBootSec=10min
OnUnitActiveSec=1d
RandomizedDelaySec=30min
Persistent=true

[Install]
WantedBy=timers.target
EOF
systemctl daemon-reload
systemctl enable amnezia-ru-block.service
systemctl enable --now amnezia-ru-block.timer
systemctl start amnezia-ru-block.service
systemctl list-timers amnezia-ru-block.timer
journalctl -u amnezia-ru-block.service -n 30 --no-pager
```

После загрузки системы возможен короткий период до запуска сервиса. Ошибки
обновления нужно проверять; рабочий набор не должен заменяться пустым списком.
Для политики fail-closed с первого пакета нужна отдельная ранняя настройка
firewall.

### 8. Обслуживание и откат

```bash
systemctl status amnezia-ru-block.service amnezia-ru-block.timer
journalctl -u amnezia-ru-block.service -n 50 --no-pager
iptables -L DOCKER-USER -v -n
ipset list amnezia_ru4 | grep -E 'Name:|Number of entries:'
```

При изменении адреса контейнера или моста обновите
`/etc/default/amnezia-ru-block`, удалите старое правило, запустите сервис и
повторите тесты. Не расширяйте правило на весь Docker без проверки всех
размещённых сервисов.

Для отключения:

```bash
systemctl disable --now amnezia-ru-block.timer amnezia-ru-block.service
source /etc/default/amnezia-ru-block
iptables -D DOCKER-USER -i "$AMNEZIA_BRIDGE" -s "$AMNEZIA_CONTAINER_IP" \
  -m set --match-set amnezia_ru4 dst -j DROP
ipset destroy amnezia_ru4
```

После настройки убедитесь, что IP из набора блокируется, нероссийский адрес
остаётся доступным, а Docker, VPN и прокси-сервисы работают. Для
каждого нового сервера путь, адреса, IPv6 и правила нужно проверять заново.
