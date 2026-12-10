# Справочник интеграций

Исправленная сборка 0.6.1. Связь с NetBox уже создаёт установщик. Используйте разрешённые сети управления; дополнительные подсистемы изначально выключены. Значения ниже относятся к чистой установке, а не резервным значениям отдельных модулей. См. [справочник настроек](configuration.md) и [первую настройку](first-setup.md).

## NetBox

Установщик задаёт API URL и отдельные токены инвентаризации и диагностики. Сохраняйте loopback-конфигурацию и области полномочий, не создавайте новые токены без причины. В `core/integrations/netbox.py` используется `session.verify=False` — известное ограничение безопасности, а не штатная схема безопасной удалённой интеграции. Не направляйте клиент на недоверенный удалённый сервис. Обычный Sync не является глобально read-only. Не путайте диагностический токен и токен инвентаризации. Перед записью проверяйте роли, типы, Primary IPv4 и площадки. См. [идентификацию и IPAM](device-identity-ipam.md).

## MikroTik

| Параметр | Начальное значение / назначение |
| --- | --- |
| `SUPUS_DRIVER_MIKROTIK_ENABLED` | false; включение драйвера через registry |
| `MIKROTIK_USER`, `MIKROTIK_PASSWORD` | пусто; выделенная учётная запись с необходимыми правами чтения |
| `MIKROTIK_PORT` | 8728; TCP-порт API |

`get_connection()` сначала вызывает Nmap с `-Pn -p 8728,8729 --open`: до пяти попыток, тайм-аут одного процесса 10 с, пауза между попытками 3 с. Хотя бы один стандартный порт должен определиться, даже если в настройках выбран другой. Затем librouteros подключается к `MIKROTIK_PORT`; открытый порт при предварительном тесте не доказывает доступность настроенного порта. TLS-обёртка клиенту не передаётся, выбор 8729 не настраивает API-SSL. Ограничивайте источник доступа и используйте защищённую сеть управления. Сверяйте интерфейсы, bridge host, LLDP, ARP и DHCP с фактическим оборудованием. Отсутствие LLDP-записи не означает разрыв кабеля.

## Generic SNMP

Включите `SUPUS_GENERIC_SNMP_ENABLED` (изначально false), задайте `SUPUS_SWITCH_SNMP_COMMUNITY`, `SUPUS_SWITCH_SNMP_TIMEOUT` (изначально 2 с). Драйвер коммутаторов использует внешние snmpget/snmpwalk, SNMP v2c, IF-MIB, bridge/VLAN-таблицы FDB и LLDP. SNMPv3-учётные данные не реализованы. Community SNMP v2c передаётся без шифрования. Ограничивайте опрос разрешёнными IP и read-only представлением. Сверяйте bridge-port с ifIndex и физическими портами; ответ агента без нужных таблиц не подтверждает полное обнаружение. SNMP Monitor Equipment и принтеров настраивается отдельно.

## Внешний Nmap

Устанавливается отдельно (см. [установку](installation.md)); установщик не включает и не загружает его автоматически. Для обнаружения endpoints задайте `NMAP_ENABLED=true` и `NMAP_NETWORKS`. Определите необходимые профили принтеров, VoIP и Wi-Fi (`SUPUS_NMAP_PRINTER_NETWORKS`, `SUPUS_NMAP_VOIP_NETWORKS`, `SUPUS_NMAP_WIFI_NETWORKS`). Формат: через запятую канонические IPv4 CIDR /16–/32, отдельные IPv4 или диапазоны. Начальный `SUPUS_NMAP_WORKERS=2`. Nmap также используется для предварительной проверки RouterOS API независимо от флага сканирования конечных устройств. Видимость MAC зависит от доступности и L2-смежности; routed-обнаружение не следует считать прямым доказательством ARP/FDB. См. [Discovery Engine](discovery-engine.md).

## IP-телефония

Инвентаризация LLDP/FDB, а не настройка АТС/SIP. Задайте VoIP-профиль и существующие `SUPUS_NETBOX_PHONE_ROLE` (IP Phone), `SUPUS_INLINE_PHONE_DEVICE_TYPE` (Unknown Endpoint). До проверки доказательств сохраняйте false для `SUPUS_PHONE_TOPOLOGY_APPLY`, `SUPUS_PHONE_PC_CABLE_APPLY`, `SUPUS_INLINE_PHONE_INVENTORY_APPLY`, `SUPUS_INLINE_PHONE_RENAME_APPLY`, `SUPUS_PHONE_DIRECT_CABLE_MIGRATE_APPLY`. Прямой кабель телефона и предполагаемая связь с ПК — разные механизмы; перенос существующего кабеля — самостоятельная потенциально изменяющая операция. См. [топологию](network-topology.md) и [безопасность](safety-mechanisms.md).

## Принтеры

Настройте `SUPUS_PRINTER_SNMP_COMMUNITY` и `SUPUS_NMAP_PRINTER_NETWORKS`; исходный `SUPUS_PRINTER_SCAN_SCOPE=printer` требует явного профиля принтеров. Режим `all` расширяет опрос до подходящих кандидатов индекса, а не создаёт неограниченное сканирование IP. Включите `SUPUS_PRINTER_SYNC_ENABLED`; оставьте `SUPUS_PRINTER_SYNC_APPLY=false` для preview принтерной стадии (остальной Sync может записывать данные). Обнаружение использует snmpgetnext по поддереву расходников Printer-MIB `1.3.6.1.2.1.43.11.1.1`, сначала 2c, затем 1. Кандидат должен находиться в индексе endpoints и совпадать с живым Nmap MAC и его единственным IP. Рабочие потоки 1–8 (исходно 4); SNMP-обнаружение параллельно, запись в NetBox последовательно. Анализируйте счётчики detected, previewed, updated, unmapped, identity_mismatch, identity_ambiguous, snmp_failed, errors. Сверяйте расходники и неподдерживаемые значения с оборудованием. Preview не подтверждает правильность роли или физического кабеля. APPLY включайте отдельно после проверки.

## UniFi

| Параметр | Требование |
| --- | --- |
| `SUPUS_WIFI_UNIFI_URL` | Только HTTPS origin, например `https://controller.example.invalid:8443`, без пути, query, credentials и fragment |
| `SUPUS_WIFI_UNIFI_MODE` | classic (исходно) или unifi_os |
| `SUPUS_WIFI_UNIFI_USER`, `SUPUS_WIFI_UNIFI_PASSWORD` | Учётная запись с доступом к спискам устройств и клиентов |
| `SUPUS_WIFI_UNIFI_SITE` | Внутренний ID site контроллера, исходно `default`, буквы/цифры/подчёркивание/дефис |
| `SUPUS_WIFI_UNIFI_TLS_VERIFY`, `SUPUS_WIFI_UNIFI_CA` | true; опциональный локальный CA bundle; не отключайте проверку |
| `SUPUS_WIFI_UNIFI_TIMEOUT` | Исходно 10 с; runtime 2–30 с на запрос |
| `SUPUS_WIFI_NETBOX_SITE` | Существующая площадка, при пустом значении NETBOX_ENDPOINT_SITE |
| `SUPUS_WIFI_AP_ROLE`, `SUPUS_WIFI_CLIENT_ROLE` | Access Point / Wireless; существующие роли NetBox |
| `SUPUS_WIFI_SYNC_ENABLED`, `SUPUS_WIFI_SYNC_APPLY` | Исходно false/false, сначала сбор, отдельно запись инвентаризации |
| `SUPUS_WIFI_UPLINK_APPLY` | false; отдельное разрешение физического uplink; задайте `SUPUS_WIFI_UPLINK_SWITCH_SITE` и `SUPUS_WIFI_UPLINK_AP_INTERFACE` (Ethernet) |
| `SUPUS_ME_WIFI_LIVE_ENABLED` | false; отдельный live-опрос из ME |

Classic авторизуется через `/api/login`; UniFi OS — `/api/auth/login` и префикс `/proxy/network` для Network API. Сбор через `/api/s/{site}/stat/device` и `/api/s/{site}/stat/sta`; redirects отключены, используются cookies сессии и возвращённый CSRF-токен. Учётная запись должна допускать эти запросы. Совместимость со всеми версиями контроллеров, cloud-only/MFA-входом не установлена. Проверьте `runtime/wifi_inventory.json`, идентичность AP/клиентов и площадки; различайте ассоциацию и физический uplink, включайте каждый APPLY после проверки.

## Zabbix Monitor

Read-only JSON-RPC. Укажите `SUPUS_ZABBIX_API_URL=https://zabbix.example.invalid/api_jsonrpc.php` (обязателен полный endpoint), `SUPUS_ZABBIX_API_TOKEN` с правами чтения, при необходимости `SUPUS_ZABBIX_CA_BUNDLE` (локальный файл CA), `SUPUS_ZABBIX_GROUP_IDS` — числовые ID через запятую. Код принимает HTTP, но это раскрывает bearer credentials; используйте HTTPS. Включите `SUPUS_ZABBIX_ENABLED` (изначально false). Клиент передаёт Bearer Authorization кроме `apiinfo.version`, не следует redirects. Запросы включают `problem.get`, `trigger.get` (monitored triggers), историю событий; подтверждение, закрытие и перенастройка проблем не выполняются. Вкладки active, recent, history; периоды 1/7/30/90 дней. Универсальная совместимость версий не заявляется.

| Параметр | Исходное | Диапазон редактора | Диапазон runtime |
| --- | ---: | --- | --- |
| `SUPUS_ZABBIX_REFRESH_SECONDS` | 60 | 5–86400 | 15–3600 с |
| `SUPUS_ZABBIX_TIMEOUT_SECONDS` | 10 | 1–600 | 2–30 с |
| `SUPUS_ZABBIX_PROBLEM_LIMIT` | 100 | 1–10000 | 1–250 |
| `SUPUS_ZABBIX_MIN_SEVERITY` | 2 | 0–5 | 0–5 |
| `SUPUS_ZABBIX_NOTIFY_MIN_SEVERITY` | 3 | 0–5 | 0–5 |

Runtime ограничивает значения, превышающие его диапазон; уведомления изначально выключены. Это фильтры отображения SUPUS, а не изменение триггеров Zabbix. Сверяйте результат с интерфейсом Zabbix, правами и фильтрами групп; пустой список не доказывает отсутствие проблем инфраструктуры.

## За пределами принятой поддержки

Исторический `core/integrations/windows_dhcp.py` содержит тест pypsexec с созданием/удалением удалённой службы. Из `main.py` этой сборки он не вызывается, не является принятой промышленной интеграцией. Не запускайте его в качестве проверки обнаружения. Расширенная multivendor-поддержка, SNMPv3, IPv6 endpoint discovery и универсальная совместимость UniFi/Zabbix здесь не сертифицируются.

**Источники:** `core/integrations/netbox.py`, `core/drivers/mikrotik/api.py`, `core/discovery/nmap_check.py`, `core/drivers/generic_snmp/snmp.py`, `core/drivers/generic_snmp/driver.py`, `core/discovery/network_profiles.py`, `core/printers/printer_pipeline.py`, `core/discovery/wifi_sync.py`, `core/discovery/wifi_uplink.py`, `core/monitoring/equipment_wifi_live.py`, `core/monitoring/zabbix_monitor.py`, `main.py`, `web/settings_api.py`, `install.py`.
