# Safety Mechanisms — механизмы безопасности

[Документация](README.md) · [Идентификация и IPAM](device-identity-ipam.md) · [Топология](network-topology.md) · [Первая настройка](first-setup.md)

Описание исправленного 0.6.1 по коду. Механизмы снижают конкретные риски записи, но не гарантируют полную защищённость, глобальный read-only или транзакционный откат.

## 1. Начальные значения и область действия

| Параметр | Начальное значение | Реальная область |
| --- | --- | --- |
| `SUPUS_DRIVER_MIKROTIK_ENABLED`, `SUPUS_GENERIC_SNMP_ENABLED` | false | Разрешение опроса драйверами |
| `NMAP_ENABLED` | false | Только стадия Nmap |
| `SUPUS_SYNC_SAFETY_GATE_MODE` | enforce | Политика кабелей endpoints и телефонов |
| `SUPUS_SYNC_PREVIEW_ENABLED` | true | Read-only shadow preview, не общий dry-run |
| `SUPUS_TOPOLOGY_SYNC_ENABLED` | false | Запись межкоммутаторной топологии; нужен для AP uplink apply |
| `SUPUS_PHONE_TOPOLOGY_APPLY`, `SUPUS_PHONE_PC_CABLE_APPLY` | false | Запись телефонной цепочки и предполагаемого PC-кабеля |
| `SUPUS_PHONE_DIRECT_CABLE_MIGRATE_APPLY` | false | Опциональная миграция кабеля, также контролируется MOVE |
| `SUPUS_INLINE_PHONE_INVENTORY_APPLY`, `SUPUS_INLINE_PORT_FIELDS_APPLY`, `SUPUS_INLINE_PHONE_RENAME_APPLY` | false | Отдельные операции inline phone |
| `SUPUS_WIFI_SYNC_ENABLED`, `SUPUS_WIFI_SYNC_APPLY`, `SUPUS_WIFI_UPLINK_APPLY` | false | Сбор контроллера, запись инвентаризации, uplink apply |
| `SUPUS_PRINTER_SYNC_ENABLED`, `SUPUS_PRINTER_SYNC_APPLY` | false | Pipeline принтеров и его запись |
| `SUPUS_PROFILE_NEW_DEVICE_ROLE_MODE` | off | Выбор роли нового Device по профилю |
| `SUPUS_AUTO_UPDATE_DEVICE_ROLES` | false | Автоматическая смена ролей в поддерживаемых путях |

Начальные значения из `install.py`; см. [справочник](configuration.md). Резервные значения кода могут отличаться. Даже при отключении topology/phone/Wi-Fi/printer apply включённые драйверы могут синхронизировать интерфейсы, а проводной endpoint writer — создавать/обновлять устройства, IP, интерфейсы и прямые кабели. Площадка endpoints не является глобальной ACL обнаружения. Используйте изолированный NetBox для испытаний записи вместо предполагаемого общего dry-run.

## 2. Safety gate кабелей endpoints и телефонов

`core/switching/sync_safety_gate.py` распознаёт `direct_endpoint`, `phone_uplink`, `phone_pc` для CREATE. Во всех режимах обязательны живые проверки: перечитать терминаторы и Device, проверить владельцев, имена, площадку, ожидаемые роли/MAC, глобальную уникальность, допустимость физического порта, занятость и требуемые доказательства. Ограничения терминаторов NetBox остаются последним барьером конкурентной записи. Сам gate не пишет в NetBox.

| Режим | CREATE | MOVE / DELETE | Журналирование |
| --- | --- | --- | --- |
| off | Обязательные проверки, при ошибке запрет | Старая политика вызывающего кода | Без обычного JSONL-аудита |
| audit | Обязательные проверки, при ошибке запрет | Записывает HOLD, но возвращает разрешение вызывающему коду; его проверки остаются | JSONL |
| enforce | Обязательные проверки, при ошибке запрет | Запрещены | JSONL; ошибка журнала запрещает решение |
| invalid | Запрещён | Запрещены | Сообщение об ошибке |

MOVE/DELETE здесь описывают возвращаемое решение gate, а не наличие удаления в каждом вызывающем пути. Очистка устаревших endpoint-кабелей отключена. Настройки gate предпочитают `.env` при наличии ключа. Область ограничена местами вызова, а не всеми writers кабелей, IPAM и Device. Межкоммутаторная запись и Wi-Fi uplink имеют свои проверки. Не ослабляйте режим gate для устранения HOLD.

## 3. Shadow preview и журналы

`run_shadow_preview` — read-only анализ внутри обычного Sync. Читается ограниченный снимок NetBox: Device, interfaces, cables; начальные лимиты 2500/12500/6000. Отчёт не разрешает apply, delete или move. Путь относительно `/opt/supusAPI`: `runtime/sync_safety/latest.json`. Журнал решений в audit/enforce: `runtime/sync_safety/gate_events.jsonl`. Ошибка preview регистрируется, но не останавливает обычную обработку кабелей. Preview и реальный writer — не взаимозаменяемые механизмы решений.

Локальная проверка только для чтения (авторизованный администратор; вывод может содержать инвентарные данные):

```bash
sudo test -f /opt/supusAPI/runtime/sync_safety/latest.json
sudo python3 -m json.tool /opt/supusAPI/runtime/sync_safety/latest.json
sudo tail -n 30 /opt/supusAPI/runtime/sync_safety/gate_events.jsonl
```

Файлы могут отсутствовать до соответствующего запуска. Не публикуйте сырые отчёты без обезличивания. Используйте Sync Issues, историю запуска, MultiHost и Change Tracking для сопоставления результата с идентичностью устройств и портов. Завершённый Sync может включать ошибки отдельных устройств и HOLD.

## 4. Остаточные риски и проверки

- Проводной IPAM использует поэтапное перечитывание, не транзакцию БД: назначение может частично пройти до ошибки следующей проверки. Перед повтором проверяйте фактические записи.
- Клиент NetBox устанавливает `session.verify=False`. Начальный URL — loopback HTTP; при внешнем HTTPS данная реализация не проверяет идентичность сервера. Это отдельный вопрос финального security review.
- Права API-токенов, сетевой доступ, привилегии сервисов и границы авторизации требуют итогового аудита. Наличие отдельного diagnostic token не доказывает глобальный read-only всех диагностических путей и writers.
- Отрицательные наблюдения требуют полной области сканирования и контекста защищённых идентичностей; `state=offline` не означает физическое удаление. Сохраняйте кабели.
- До включения расписания проверьте первый ручной Sync, сопоставьте фактические записи, разберите конфликты и сделайте резервную копию изолированной системы. Статический анализ не заменяет тесты конкурентных операций, перезагрузки, оборудования и развёртывания.

## 5. Контрольные сценарии (предложены, здесь не исполнялись)

Проверить запись обычного Sync только в целевой тестовый каталог; HOLD для невалидного MAC и дублей; сохранение занятого кабеля; блокировку endpoint-кабелей при неполной топологии; отсутствие offline-записи при частичном Nmap; запрет CREATE при ошибке живого чтения; запрет телефонной миграции в ENFORCE; read-only shadow preview; запрет действий при неправильном режиме gate. Зафиксировать состояние до/после и ID запуска. Приёмка развёртывания и инвентаризации владельцем от 10.12.2026 не пересматривается; перечисленные подробные сценарии регрессии безопасности проверяются отдельно.

Источники: `install.py`, `main.py`, `core/switching/sync_safety_gate.py` (`allow`, `_live_assessment`), `core/switching/sync_preview.py` (`run_shadow_preview`, `_snapshot`), `core/sync_endpoint_cables.py` (`remove_stale_endpoint_cables`), `core/integrations/netbox.py`, `core/integrations/netbox_sync.py`, `core/inventory/offline.py`, `core/switching/phone_topology.py`, `core/discovery/wifi_uplink.py`.
