# Архитектура и границы компонентов

Статический анализ payload исправленного 0.6.1. SUPUS — отдельное приложение, не плагин NetBox. NetBox хранит инвентарь; SUPUS собирает наблюдения и синхронизирует данные. Сетевые наблюдения не равнозначны подтверждённым физическим соединениям.

```mermaid
flowchart TD
  B[Browser] -->|HTTPS 443| N[Nginx]
  N -->|Loopback 8001| NB[NetBox Gunicorn]
  N -->|Loopback 5000 /supus/| W[SUPUS Flask]
  NB --> P[PostgreSQL]
  NB --> R[Redis]
  Q[NetBox RQ worker] --> R
  W -->|manual run| S[main.py]
  T[systemd timer] --> U[supus-sync.service]
  U --> S
  S -->|NetBox API| NB
  S --> MT[MikroTik API]
  S --> SN[SNMP]
  S --> NM[External Nmap]
  S --> WF[UniFi]
  S --> H[SUPUS runtime]
  W --> NB
  W --> H
  W --> Z[Zabbix API]
  W --> M[Live equipment polling]
```

Диаграмма логическая, не исчерпывающий список вызовов. Nginx слушает заданный IPv4 80/443, динамические backend-порты только на loopback. SUPUS Web и Sync в пилотной сборке запускаются от root (у Sync нет отдельного User=); NetBox/RQ — netbox. Это известное ограничение безопасности, не рекомендация для production.

| Сервис | Назначение | Исходное состояние |
|---|---|---|
| `netbox.service` | Gunicorn API/UI, 127.0.0.1:8001 | Включён |
| `netbox-rq.service` | RQ worker high/default/low | Включён |
| `postgresql`, `redis-server` | Хранилище NetBox и очереди, loopback | Включены |
| `nginx` | HTTPS, proxy, доступ разрешённой подсети | Включён |
| `supus-web.service` | Flask, 127.0.0.1:5000 | Включён |
| `supus-sync.service` | oneshot `main.py` | Не запущен |
| `supus-sync.timer` | Запуск Sync, исходный интервал 15 мин | Отключён |

## Слои кода

| Путь | Ответственность |
|---|---|
| `main.py` | Оркестрация штатной синхронизации, стадии и финализация |
| `core/drivers/` | Реестр, детектор и сбор данных MikroTik / Generic SNMP |
| `core/discovery/` | Профили сетей, Nmap, SNMP, Wi-Fi |
| `core/inventory/` | Поиск устройств, индексы, endpoint sync, IP и offline reconciliation |
| `core/integrations/` | NetBox API, кеш и синхронизация; наличие других файлов не доказывает заявленную интеграцию |
| `core/switching/` | Интерфейсы, топология, кабели, телефонные цепочки, preview, safety и история |
| `core/printers/` | SNMP-обогащение принтеров, расходные материалы, backup и live view |
| `core/monitoring/` | ME, topology, телеметрия, Path Finder и Zabbix |
| `core/diagnostic/` | Диагностика, Trace, каталог модулей и автономные проверки |
| `core/orchestration/` | Sync runner, PID/status и issues |
| `web/` | Flask routes/blueprints, Settings, защита, UI и локализация |

См. [индекс Python-файлов](module-index.md). Совместимые обёртки в корне `core/` не являются независимыми подсистемами.

## Последовательность Sync

`main.py`: NetBox API → инвентарь кандидатов → опрос драйверами → интерфейсы и наблюдения → построение топологии и условная синхронизация → профили Nmap и endpoint index → подготовка Wi-Fi → endpoint sync → inline/phone и preview → кабели → offline reconciliation → Wi-Fi commit/uplink → printer pipeline → финальная синхронизация и история/Change Tracking. Эта последовательность отражает вызовы, а не атомарную транзакцию всего процесса. Ошибки отдельных стадий могут быть частичными. Preview не означает read-only режим обычного Sync.

## Файловые границы

- `/opt/netbox` — приложение NetBox; `/opt/supusAPI` — SUPUS и отдельный venv.
- `/opt/supusAPI/.env` — конфигурация с секретами; `.settings_backups` — резервные копии настроек, тоже чувствительные.
- `/opt/supusAPI/runtime` — status.json, console.log, autotest, diagnostics, backups/printers, sync_safety/history и network_changes. Gate пишет `runtime/sync_safety/gate_events.jsonl`.
- `/etc/supus-installer/tls` — сертификаты и ключи; `/etc/systemd/system` — созданные unit-файлы; `/var/log/supus-clean-installer-0.6.1-*.log` — журнал установки.

**Границы безопасности:** Web guard требует Basic credentials или подписанную сессию для динамических маршрутов, проверяет same-origin для небезопасных HTTP-методов; Settings дополнительно проверяет администратора. NetBox legacy client отключает TLS verification, но штатная установка использует loopback HTTP. Safety Gate предназначен для определённых кабельных операций, не глобального управления всеми изменениями. Режимы и отдельные APPLY-флаги не заменяют backup и отдельную приёмку.

**Источники:** `install.py:services/nginx_config/env_text`, `main.py`, `web/app.py`, `web/security_guard.py`, `web/settings_api.py`, `core/integrations/netbox.py`, `core/orchestration/sync_runner.py`, `core/switching/sync_safety_gate.py`.
