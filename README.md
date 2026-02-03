
# Republic AI Testnet — запуск валидатора на Ubuntu 22.04 (с фиксом GLIBC)

> **Проблема:** официальный `republicd` требует **GLIBC ≥ 2.38**, а в Ubuntu 22.04 — **GLIBC 2.35**  
> **Решение:** ставим **локальную GLIBC 2.39** в `/opt` и запускаем `republicd` через **wrapper** (обёртку), не трогая системную glibc.

Этот README — **развёрнутый гайд** с пояснениями, быстрыми командами и разделом **ошибки → решения**.

---

## Содержание
- [0. Важно перед стартом](#0-важно-перед-стартом)
- [1. Требования](#1-требования)
- [2. Установка зависимостей](#2-установка-зависимостей)
- [3. Установка republicd](#3-установка-republicd)
- [4. Фикс GLIBC на Ubuntu 22.04](#4-фикс-glibc-на-ubuntu-2204)
- [5. Инициализация ноды](#5-инициализация-ноды)
- [6. Быстрая синхронизация (State Sync)](#6-быстрая-синхронизация-state-sync)
- [7. Запуск ноды + проверка статуса](#7-запуск-ноды--проверка-статуса)
- [8. Ключи и адреса (wallet / valoper)](#8-ключи-и-адреса-wallet--valoper)
- [9. Faucet](#9-faucet)
- [10. Создание валидатора](#10-создание-валидатора)
- [11. Делегация (self / external)](#11-делегация-self--external)
- [12. Проверка статуса валидатора](#12-проверка-статуса-валидатора)
- [13. Validator → Site linking (Keplr)](#13-validator--site-linking-keplr)
- [14. Автозапуск через systemd (ВАЖНО с wrapper)](#14-автозапуск-через-systemd-важно-с-wrapper)
- [15. Шпаргалка команд](#15-шпаргалка-команд)
- [16. Диагностика](#16-диагностика)
- [17. Типовые ошибки и решения](#17-типовые-ошибки-и-решения)

---

## 0. Важно перед стартом

### Освободить порты (если были другие Cosmos-ноды: Stable и т.п.)
`republicd` использует стандартные порты CometBFT:
- **26656** (P2P)
- **26657** (RPC)

Проверка:
```bash
ss -ltnp | egrep ':(26656|26657)\s' || echo "OK: ports are free"
````

Остановка других нод (примерно, если знаешь сервис):

```bash
sudo systemctl stop stabled 2>/dev/null || true
sudo systemctl disable stabled 2>/dev/null || true
sudo pkill -f stabled || true
sudo pkill -f stable || true
```

---

## 1. Требования

Рекомендуемо:

* Ubuntu 22.04 LTS
* 4+ vCPU
* 8–16 GB RAM
* 200–500 GB SSD
* Открыть порты: `26656` (наружу), `26657` можно оставить локально (127.0.0.1)

---

## 2. Установка зависимостей

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl jq git wget
```

---

## 3. Установка republicd

Скачиваем бинарник в отдельное имя, чтобы не путать с wrapper:

```bash
VERSION="v0.1.0"
sudo curl -L "https://media.githubusercontent.com/media/RepublicAI/networks/main/testnet/releases/${VERSION}/republicd-linux-amd64" \
  -o /usr/local/bin/republicd.bin

sudo chmod +x /usr/local/bin/republicd.bin
```

> Почему `.bin`?
> Чтобы `/usr/local/bin/republicd` занял wrapper (обёртка), и дальше **все команды `republicd ...` работали одинаково**.

---

## 4. Фикс GLIBC на Ubuntu 22.04

### 4.1 Что будет без фикса

При запуске:

```
republicd: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.38' not found
```

### 4.2 Почему нельзя обновлять системную glibc

Обновление системной glibc на Ubuntu 22.04 может:

* сломать apt
* сломать systemd
* привести к не загрузке системы

### 4.3 Установка локальной GLIBC 2.39 в /opt

```bash
wget -O glibc-2.39.tar.gz \
  https://raw.githubusercontent.com/coinsspor/coinsspor/main/glibc-2.39-ubuntu24.tar.gz

tar -xzf glibc-2.39.tar.gz
sudo mkdir -p /opt/glibc-2.39/lib
sudo mv glibc-transfer/* /opt/glibc-2.39/lib/
```

Проверка, что загрузчик существует:

```bash
ls -lah /opt/glibc-2.39/lib/ld-linux-x86-64.so.2
```

### 4.4 Создание wrapper `/usr/local/bin/republicd` (ОБЯЗАТЕЛЬНО)

```bash
sudo tee /usr/local/bin/republicd >/dev/null <<'EOF'
#!/usr/bin/env bash
exec /opt/glibc-2.39/lib/ld-linux-x86-64.so.2 \
  --library-path /opt/glibc-2.39/lib \
  /usr/local/bin/republicd.bin "$@"
EOF

sudo chmod +x /usr/local/bin/republicd
```

Проверка:

```bash
republicd version
```

Должен быть commit-hash (например `1052eb1`).

---

## 5. Инициализация ноды

### 5.1 Выставляем HOME и создаём папку (ВАЖНО)

Если `REPUBLIC_HOME` пустой — будет паника:
`panic: could not create directory ""`

```bash
export REPUBLIC_HOME="/root/.republicd"
mkdir -p "$REPUBLIC_HOME"
```

> ⚠️ Если запускаешь не от root — укажи свой путь, например:
> `export REPUBLIC_HOME="/home/<user>/.republicd"`

### 5.2 Init

```bash
republicd init YOUR_MONIKER \
  --chain-id raitestnet_77701-1 \
  --home "$REPUBLIC_HOME"
```

### 5.3 Genesis

```bash
curl -s https://raw.githubusercontent.com/RepublicAI/networks/main/testnet/genesis.json \
  > "$REPUBLIC_HOME/config/genesis.json"
```

---

## 6. Быстрая синхронизация (State Sync)

State sync может ускорить синхронизацию, но в тестнете бывает нестабилен.

### 6.1 Включить state sync

```bash
RPC="https://statesync.republicai.io"
H=$(curl -s $RPC/block | jq -r .result.block.header.height)
T=$((H-1000))
HASH=$(curl -s "$RPC/block?height=$T" | jq -r .result.block_id.hash)

sed -i -E "
s|enable = false|enable = true|;
s|rpc_servers = .*|rpc_servers = \"$RPC,$RPC\"|;
s|trust_height = .*|trust_height = $T|;
s|trust_hash = .*|trust_hash = \"$HASH\"|
" "$REPUBLIC_HOME/config/config.toml"
```

### 6.2 Если state sync завис (очень частый кейс)

Признаки:

* в логах бесконечно `Discovering snapshots for 15s`
* `latest_block_height: 0` и время `1970-01-01`
* или `Snapshot rejected format=3`

Тогда **просто отключаем** state sync и синкаемся обычным blocksync:

```bash
sed -i -E 's|enable = true|enable = false|' \
  "$REPUBLIC_HOME/config/config.toml"
```

> ⚠️ Важно: после отключения statesync перезапусти ноду:
> `sudo systemctl restart republicd` (если systemd) или останови/запусти вручную.

---

## 7. Запуск ноды + проверка статуса

### 7.1 Ручной запуск (первый тест)

```bash
republicd start --home "$REPUBLIC_HOME" --chain-id raitestnet_77701-1
```

### 7.2 RPC статус

```bash
curl -s http://127.0.0.1:26657/status | jq '.result.sync_info'
```

Полезные поля:

* `catching_up: true` — ещё синкается
* `catching_up: false` — синк завершён

---

## 8. Ключи и адреса (wallet / valoper)

⚠️ **Republic использует OS keyring**.
Если создать ключи в `file`, а потом читать в `os` — увидишь:
`No records were found in keyring`

> ⚠️ `mykey` — это ПРИМЕР. **Придумай своё имя ключа** (например `main`, `validator`, `wallet`) и используй его везде дальше.
> Посмотреть список ключей:
>
> ```bash
> republicd keys list --home "$REPUBLIC_HOME" --keyring-backend os
> ```

### 8.1 Создать ключ

```bash
republicd keys add mykey --home "$REPUBLIC_HOME" --keyring-backend os
```

### 8.2 Адрес кошелька (rai1...)

```bash
republicd keys show mykey -a --home "$REPUBLIC_HOME" --keyring-backend os
```

### 8.3 Valoper (raivaloper1...) — нужен для сайта/дешборда

```bash
republicd keys show mykey --bech val -a \
  --home "$REPUBLIC_HOME" \
  --keyring-backend os
```

---

## 9. Faucet

Получите RAI через faucet проекта (обычно Discord).
Минимум: **1000 RAI + запас на комиссии**.

### 9.1 Проверка баланса (до/после faucet)

> ⚠️ `mykey` — ПРИМЕР. Замените на своё имя ключа.

```bash
WALLET=$(republicd keys show mykey -a --home "$REPUBLIC_HOME" --keyring-backend os)

republicd query bank balances "$WALLET" \
  --node tcp://127.0.0.1:26657
```

---

## 10. Создание валидатора

> ⚠️ `YOUR_MONIKER` — замени на свой moniker
> ⚠️ `mykey` — замени на своё имя ключа

### 10.1 PubKey валидатора

В некоторых сборках `republicd` команда `tendermint show-validator` может отсутствовать.
Поэтому даю два варианта.

**Вариант A (если команда есть):**

```bash
VAL_PUBKEY=$(republicd tendermint show-validator --home "$REPUBLIC_HOME")
echo "$VAL_PUBKEY"
```

**Вариант B (надёжный, без tendermint):**

```bash
VAL_PUBKEY=$(jq -r '.pub_key.value' "$REPUBLIC_HOME/config/priv_validator_key.json")
echo "$VAL_PUBKEY"
```

### 10.2 validator.json (минимальный self-delegate)

> ⚠️ Номиналы: `arai` — базовый denom сети.
> 1 RAI = `1000000000000000000arai` (18 знаков).

```bash
cat > validator.json <<EOF
{
  "pubkey":{"@type":"/cosmos.crypto.ed25519.PubKey","key":"$VAL_PUBKEY"},
  "amount":"1000000000000000000arai",
  "moniker":"YOUR_MONIKER",
  "commission-rate":"0.10",
  "commission-max-rate":"0.20",
  "commission-max-change-rate":"0.01",
  "min-self-delegation":"1"
}
EOF
```

### 10.3 Tx create-validator

```bash
republicd tx staking create-validator validator.json \
  --from mykey \
  --chain-id raitestnet_77701-1 \
  --home "$REPUBLIC_HOME" \
  --keyring-backend os \
  --node tcp://127.0.0.1:26657 \
  --gas auto --gas-adjustment 1.5 \
  --fees 20000000000000000arai \
  -y
```

### 10.4 Проверить, что транзакция попала в блок

> После create-validator на выводе будет `txhash`. Проверяем так:

```bash
republicd query tx <TXHASH> --node tcp://127.0.0.1:26657
```

Или ищем событие `create_validator` внутри ответа.

---

## 11. Делегация (self / external)

> ⚠️ `mykey` — ПРИМЕР. Замените на своё имя ключа.

### 11.1 Узнать valoper адрес

```bash
VALOPER=$(republicd keys show mykey --bech val -a --home "$REPUBLIC_HOME" --keyring-backend os)
echo "$VALOPER"
```

### 11.2 Self-delegate (увеличить стейк)

Пример: делегировать 0.9 RAI (оставить часть на комиссии):

```bash
republicd tx staking delegate "$VALOPER" 900000000000000000arai \
  --from mykey \
  --home "$REPUBLIC_HOME" --keyring-backend os \
  --chain-id raitestnet_77701-1 \
  --node tcp://127.0.0.1:26657 \
  --gas auto --gas-adjustment 1.5 \
  --fees 20000000000000000arai \
  -y
```

### 11.3 Проверить делегации на валидатора (своего)

```bash
DELEGATOR=$(republicd keys show mykey -a --home "$REPUBLIC_HOME" --keyring-backend os)

republicd query staking delegation "$DELEGATOR" "$VALOPER" \
  --node tcp://127.0.0.1:26657 \
  --chain-id raitestnet_77701-1
```

---

## 12. Проверка статуса валидатора

> ⚠️ `mykey` — ПРИМЕР. Замените на своё имя ключа.

```bash
VALOPER=$(republicd keys show mykey --bech val -a \
  --home "$REPUBLIC_HOME" --keyring-backend os)

republicd query staking validator "$VALOPER" \
  --node tcp://127.0.0.1:26657 \
  --chain-id raitestnet_77701-1
```

Статусы:

* `BOND_STATUS_UNBONDED` — не в активном сете
* `BOND_STATUS_BONDED` — активный валидатор

Макс. валидаторов / denom:

```bash
republicd query staking params \
  --node tcp://127.0.0.1:26657 \
  --chain-id raitestnet_77701-1
```

---

## 13. Validator → Site linking (Keplr)

> Цель: привязать валидатор к сайту через Keplr.
> ⚠️ Частая ошибка на сайте: `This address is not a registered validator`.

### 13.1 Что важно понимать

1. **Keplr показывает `rai1...` (делегаторский адрес)** — это нормально.
2. Валидатор в сети идентифицируется как **`raivaloper1...`**.
3. Сайт обычно проверяет, что подключенный кошелёк (`rai1...`) действительно является **делегатором валидатора** (через `create_validator`), и/или просит подписать сообщение.

### 13.2 Чек-лист перед привязкой

1. Нода полностью синхронизирована:

```bash
curl -s http://127.0.0.1:26657/status | jq -r '.result.sync_info.catching_up'
```

Должно быть `false`.

2. Валидатор реально зарегистрирован:

```bash
VALOPER=$(republicd keys show mykey --bech val -a --home "$REPUBLIC_HOME" --keyring-backend os)

republicd query staking validator "$VALOPER" \
  --node tcp://127.0.0.1:26657 \
  --chain-id raitestnet_77701-1
```

Если команда отдаёт `validator:` — значит валидатор существует в сети.

3. В Keplr импортирован **тот же seed**, что и ваш ключ `mykey` (или тот же аккаунт).

### 13.3 Если сайт пишет “не зарегистрирован”

Самые частые причины:

* валидатор ещё не создан (не было успешного `create-validator`)
* транзакция ещё не подтверждена (проверь `query tx <TXHASH>`)
* подключили в Keplr **не тот аккаунт** (адрес `rai1...` отличается от `republicd keys show mykey -a`)
* нода ещё синкается, или сайт догоняет индекс (в тестнете бывает задержка)

---

## 14. Автозапуск через systemd (ВАЖНО с wrapper)

Критично: systemd должен запускать **wrapper** `/usr/local/bin/republicd`,
а не сырой бинарник, иначе снова будет проблема с glibc.

Создаём drop-in override:

```bash
sudo mkdir -p /etc/systemd/system/republicd.service.d

sudo tee /etc/systemd/system/republicd.service.d/override.conf >/dev/null <<'EOF'
[Service]
Environment=REPUBLIC_HOME=/root/.republicd
ExecStart=
ExecStart=/usr/local/bin/republicd start --home /root/.republicd --chain-id raitestnet_77701-1
Restart=always
RestartSec=3
LimitNOFILE=65535
EOF
```

Применяем:

```bash
sudo systemctl daemon-reload
sudo systemctl restart republicd
sudo systemctl enable republicd
```

Проверка:

```bash
systemctl status republicd --no-pager -l
```

Убедись, что в статусе видно `ld-linux-x86-64.so.2 ... republicd.bin start ...` — это значит wrapper реально используется.

---

## 15. Шпаргалка команд

### Статус ноды

```bash
curl -s http://127.0.0.1:26657/status | jq '.result.sync_info'
```

### Проверка портов

```bash
ss -ltnp | egrep ':(26656|26657)\s' || true
```

### Логи systemd

```bash
journalctl -u republicd -n 100 --no-pager -l
journalctl -u republicd -f --no-pager
```

### Старт/стоп/рестарт

```bash
sudo systemctl restart republicd
sudo systemctl stop republicd
sudo systemctl start republicd
```

### Кто держит 26657

```bash
ss -ltnp | grep 26657 || true
```

### Посмотреть peers/seeds (если нужно)

```bash
grep -nE 'persistent_peers|seeds' "$REPUBLIC_HOME/config/config.toml"
```

### Баланс (быстро)

```bash
republicd query bank balances <rai1-address> --node tcp://127.0.0.1:26657
```

### Получить свои адреса (rai1 / raivaloper1)

```bash
republicd keys show <your_key_name> -a --home "$REPUBLIC_HOME" --keyring-backend os
republicd keys show <your_key_name> --bech val -a --home "$REPUBLIC_HOME" --keyring-backend os
```

---

## 16. Диагностика

### 16.1 RPC “connection refused”

Если:
`dial tcp 127.0.0.1:26657: connect: connection refused`

Значит нода **не запущена** или падает.

Проверяем:

```bash
systemctl status republicd --no-pager -l
journalctl -u republicd -n 80 --no-pager -l
```

### 16.2 Проверка, что wrapper корректный

```bash
head -n 5 /usr/local/bin/republicd
file /usr/local/bin/republicd.bin
ls -lah /opt/glibc-2.39/lib/ld-linux-x86-64.so.2
```

### 16.3 “Валидатор не найден” — быстрый разбор

1. Проверить, что create-validator успешен:

```bash
republicd query tx <TXHASH> --node tcp://127.0.0.1:26657
```

2. Проверить valoper:

```bash
VALOPER=$(republicd keys show mykey --bech val -a --home "$REPUBLIC_HOME" --keyring-backend os)
republicd query staking validator "$VALOPER" --node tcp://127.0.0.1:26657 --chain-id raitestnet_77701-1
```

---

## 17. Типовые ошибки и решения

### ❌ `GLIBC_2.38 not found`

✅ Используй раздел [Фикс GLIBC](#4-фикс-glibc-на-ubuntu-2204)
Убедись, что запускаешь `republicd` (wrapper), а не `republicd.bin`.

---

### ❌ `/usr/local/bin/republicd: invalid ELF header`

Причина: ты сделал symlink/замену на файл, который **не является ELF бинарником** (например, скачался HTML, или не тот файл).
✅ Решение: восстановить бинарник `.bin` и wrapper как в разделе 3–4.

---

### ❌ `panic: could not create directory ""`

Причина: переменная `REPUBLIC_HOME` пустая или не задана, и клиент пытается создать папку `""`.
✅ Решение:

```bash
export REPUBLIC_HOME="/root/.republicd"
mkdir -p "$REPUBLIC_HOME"
```

---

### ❌ `No records were found in keyring`

Причина: ключ создан в одном backend (`os`), а читаешь из другого (`file`).
✅ Всегда используй `--keyring-backend os`.

---

### ❌ State sync завис: `Discovering snapshots for 15s` / `latest_block_height: 0` / `1970-01-01`

Причина: snapshots/format в тестнете нестабильны.
✅ Отключи statesync и синхронизируйся обычным способом:

```bash
sed -i -E 's|enable = true|enable = false|' "$REPUBLIC_HOME/config/config.toml"
sudo systemctl restart republicd
```

---

### ❌ `validator ... not found`

Причина: валидатор ещё не создан / tx не подтверждён / используешь не тот valoper.
✅ Проверь txhash:

```bash
republicd query tx <TXHASH> --node tcp://127.0.0.1:26657
```

---

### ❌ `auth failure: conn.ID ... mismatch`

Обычно это проблема с конкретным peer в persistent peers.
✅ В большинстве случаев можно игнорировать — нода подключится к другим пирам.
Если мешает — обнови peers/seeds из официальных источников сети (или удали проблемный peer).

---

## Контакты / комьюнити

Чат: [https://t.me/nod3r_team](https://t.me/nod3r_team)
Бот: [https://t.me/wiki_nod3r_bot](https://t.me/wiki_nod3r_bot)
