# Установка и приёмка

**SUPUS Automation Center / Clean Installer 0.6.1, исправленная сборка 09.12.2026.** Только авторизованные изолированные испытания Pre-Beta. Не устанавливать поверх существующего NetBox. Не использовать в недоверенной сети или production.

## Требования

| Параметр | Требование |
|---|---|
| ОС | Ubuntu Server 22.04 или 24.04 LTS (поддержка в preflight; 24.04 ещё не принята на VM) |
| VM | Рекомендуется 4 vCPU, 8 ГБ RAM, 40 ГБ диска согласно README установщика |
| Свободное место | Не менее 8 GiB в /opt — проверка preflight |
| Сеть | Назначенный серверу IPv4; разрешённая приватная подсеть RFC1918 /16 или уже, включающая IPv4 сервера |
| Системные требования | systemd, sudo/root, свободные TCP 80/443/5000/8001/5432/6379; отсутствие предыдущих установок и пользователей netbox/supus |
| Интернет | apt, GitHub, PyPI, Python.org (22.04), jsDelivr |
| Nmap | Обязательная внешняя зависимость, устанавливаемая отдельно администратором |

Ранее владелец подтвердил успешную установку 0.6 на Ubuntu 22.04. 10.12.2026 владелец проекта подтвердил успешную сквозную проверку исправленного Clean Installer 0.6.1 на новой VM: установщик скачан с GitHub через wget, установка прошла штатно, получен доступ к NetBox и SUPUS, успешно выполнена инвентаризация реальной сети. Развёртывание и первоначальная эксплуатационная проверка приняты. Версия ОС конкретной VM, результаты отдельной проверки после перезагрузки, подробные журналы и количественные итоги инвентаризации не предоставлены. Эта приёмка не означает сертификацию всех ОС, моделей оборудования, опциональных интеграций и регрессионных сценариев безопасности. Приёмка Ubuntu 24.04 остаётся отдельной. Установщик использует NetBox 4.4.5 без плагинов, Python 3.12, PostgreSQL, Redis, Nginx и SNMP. На 22.04 CPython 3.12.16 собирается из проверенного архива; на 24.04 используется пакет ОС.

## Подготовка и PREVIEW

Скачайте зашифрованный установщик и файл SHA-256 из [официального релиза SUPUS v0.6.1 Pre-Beta](https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/tag/supus-v0.6.1). Внешний ZIP зашифрован AES-256; пароль предоставляется отдельно через [Boosty](https://boosty.to/supus/about) и не публикуется в GitHub. Внутренний установочный ZIP не изменён. Проверка SHA-256 обнаруживает изменения, но не заменяет цифровую подпись. На новой VM подготовьте закрытый рабочий каталог:

```bash
sudo apt-get update
sudo apt-get install -y python3 unzip iproute2 p7zip-full wget
umask 077
mkdir -p "$HOME/supus-install-0.6.1"
chmod 700 "$HOME/supus-install-0.6.1"
cd "$HOME/supus-install-0.6.1"
```

Скачайте оба файла в подготовленный каталог. Выполняйте команды по порядку; при любой ошибке остановитесь. При распаковке 7-Zip запросит пароль интерактивно: не указывайте его в командной строке. Затем проверяется SHA-256 исходного ZIP по [BASELINE](../BASELINE.md) и внутренний манифест установщика.

```bash
wget -O SUPUS_Clean_Installer_0.6.1_Protected.zip 'https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/download/supus-v0.6.1/SUPUS_Clean_Installer_0.6.1_Protected.zip' && \
wget -O SUPUS_Clean_Installer_0.6.1_Protected.sha256 'https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/download/supus-v0.6.1/SUPUS_Clean_Installer_0.6.1_Protected.sha256'
```

Проверка и распаковка:

```bash
sha256sum -c SUPUS_Clean_Installer_0.6.1_Protected.sha256
7z x SUPUS_Clean_Installer_0.6.1_Protected.zip
printf '%s\n' '40149a9747e273fd72581bd04cc74b3c4dbf06cf637cefd2321f43a1d162a2f7  SUPUS_Clean_Installer_0.6.1.zip' | sha256sum -c -
unzip SUPUS_Clean_Installer_0.6.1.zip
cd SUPUS_Installer_0.6.1
sha256sum -c SHA256SUMS
python3 -B install.py
```

PREVIEW проверяет комплект, исходники payload, каталог, локализацию и синтаксис без развёртывания. При отсутствии Node.js проверка JS ограничена; фактическое развёртывание устанавливает Node.js. Если проверки не прошли, не запускать APPLY.

Отдельно получить Nmap в соответствии с условиями его лицензии:

```bash
sudo apt-get install nmap
nmap --version
```

## Развёртывание

```bash
sudo python3 -B install.py --apply
```

Ввести IPv4 сервера, разрешённую подсеть, DNS-имя (по умолчанию `supus.local`), подтверждение `ISOLATED-TEST`, логин/пароль администратора SUPUS (16–256 символов; Enter — генерация), при необходимости имя площадки NetBox. Никаких рабочих секретов и существующей БД не импортировать. Создаются:

- отдельные Python venv, PostgreSQL и Redis с индивидуальными паролями, NetBox и SUPUS;
- два API-пользователя и токена: инвентаризация и read-only диагностика, ограниченные loopback; токены уже прописаны в `.env`;
- 8 ролей, 51 тип (50 MikroTik и Generic Unknown Endpoint), 730 InterfaceTemplate, 14 custom fields; 0 либо 1 площадка; ноль реальных устройств, интерфейсов, кабелей, IP и префиксов;
- TLS CA и сертификат сервера, сервисы и пустой runtime; штатный Sync не запускается, таймер отключён.

Успех установки: `=== SUPUS CLEAN INSTALLER 0.6.1 PILOT PASS ===`. При ошибке сохранить журнал и состояние VM; не повторять APPLY поверх частичной установки. Автоматического удаления данных нет.

## Первый доступ

NetBox: `https://<IPv4>/`. SUPUS: `https://<IPv4>/supus/` либо `https://<hostname>/supus/`. Для hostname нужен клиентский DNS/hosts; `.local` может конфликтовать с mDNS. На клиент импортировать только публичный CA `/etc/supus-installer/tls/ca.crt`, не приватные ключи. Доверие к сертификату проверять, а не обходить проверку браузера.

Учётные данные первоначально сохраняются в `/root/SUPUS-install-credentials.txt` (0600) и выводятся в терминал. Перенести в защищённый менеджер секретов; после проверки удалить открытый файл. Не отправлять его, `.env` и приватные TLS-ключи в поддержку. Установленный NetBox и SUPUS используют отдельные логины.

## Проверка после перезагрузки (до первого Sync)

```bash
systemctl is-active postgresql redis-server netbox netbox-rq nginx supus-web
systemctl is-active supus-sync.timer
sudo nginx -t
sudo reboot
# После повторного входа, в распакованном каталоге комплекта:
cd "$HOME/supus-install-0.6.1/SUPUS_Installer_0.6.1"
sudo python3 -B verify_clean.py
```

Если рабочий каталог удалён — повторно распаковать архив по инструкции выше, не выполнять install.py --apply. verify_clean.py требует интерактивного ввода IPv4/логина/пароля SUPUS и проверяет чистое состояние. Не запускать его как критерий чистоты после обычной синхронизации. Таймер должен оставаться неактивным до принятия результатов. В журнале `/var/log/supus-clean-installer-0.6.1-*.log` (0600) искать этап отказа. Результат 33/33 относится к автономным тестам. Развёртывание исправленного установщика и инвентаризация реальной сети отдельно приняты владельцем проекта 10.12.2026. Проверки выше сохраняются как инструкция для каждой новой установки; сама приёмка не подтверждает отдельно перезагрузку или результат verify_clean.py.

Далее: [Первоначальная настройка](first-setup.md).

**Источники:** `install.py` (preflight, address, credentials, python_install, env_text, nginx_config, services, main), `README_RU.md`, `verify_clean.py`, `seed_mikrotik.py`, `TEST_RESULTS.txt` установщика.
