# SUPUS Automation Center

![SUPUS Automation Center](assets/branding/supus-banner.webp)

**Обнаружение сети · Инвентаризация · Топология · Автоматизация**

[English](README.md) · [Релиз](https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/tag/supus-v0.6.1) · [Установка](docs/ru/installation.md) · [Первая настройка](docs/ru/first-setup.md) · [Документация](docs/ru/README.md) · [Поддержка](SUPPORT.md)

SUPUS автоматизирует инвентаризацию сети в NetBox. По данным коммутаторов можно найти порт подключения устройства, увидеть на карте цепочку «коммутатор → IP-телефон → ПК» и отследить изменения в сети.

## Clean Installer 0.6.1 · Pre-Beta

**[Релиз от 11 декабря 2026 года](https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/tag/supus-v0.6.1) · Разовый платёж — 5 000 ₽**

[Лицензия SUPUS](LICENSE.md) действует во всех странах мира. Покупатели получают все обновления и новые версии без доплат на протяжении всей жизни проекта. Это касается и тех, кто купил Pre-Beta. Подписка и продление не требуются. Уже полученными версиями можно продолжать пользоваться и после завершения разработки.

Установщик разворачивает SUPUS и NetBox 4.4.5 без дополнительных плагинов на чистой виртуальной машине с Ubuntu Server. Для опроса коммутаторов доступны MikroTik RouterOS API и Generic SNMP.

> **Только для изолированного тестового стенда.** Не устанавливайте SUPUS поверх существующего NetBox и не открывайте стенд в интернет. Версия NetBox 4.4.5 подвержена [CVE-2026-29514](https://github.com/advisories/GHSA-f249-4qx6-hg68). Подробнее об [ограничениях сборки](docs/ru/known-limitations.md).

1. **Ознакомьтесь с [лицензией](LICENSE.md) и [условиями доступа](https://boosty.to/supus/posts/bd048c76-1ced-48ad-b3c0-c17be89bc0ee).** SUPUS выпускается в одной редакции. Пароль от архива предоставляется через [платную публикацию на Boosty](https://boosty.to/supus/posts/f367e875-4c07-4cf1-a0ed-69089c6400c6). Не публикуйте пароль и не передавайте его третьим лицам.
2. **Скачайте два файла из [GitHub Releases](https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/tag/supus-v0.6.1).** В разделе Assets выберите `SUPUS_Clean_Installer_0.6.1_Protected.zip` и `SUPUS_Clean_Installer_0.6.1_Protected.sha256`. Зашифрованный ZIP доступен публично. Архивы Source code не содержат установщик.
3. **Пройдите [установку и проверку](docs/ru/installation.md).** В инструкции приведены команды `wget`, проверка SHA-256 и запуск PREVIEW. Установите обязательную зависимость Nmap отдельно до запуска `--apply`.
4. **Выполните [первую настройку](docs/ru/first-setup.md).** Добавьте тестовый коммутатор с Primary IPv4 и включите нужный драйвер. Перед первым Sync сделайте снимок VM. Обычная синхронизация может изменять данные NetBox даже при включённом Preview.

## Основные возможности

![Шесть основных возможностей SUPUS](assets/branding/supus-features.webp)

*Концептуальная иллюстрация продукта.*

| Возможность | Описание |
| --- | --- |
| Обнаружение сети | MikroTik API, Generic SNMP и отдельно установленный Nmap |
| Инвентаризация | Коммутаторы, рабочие станции, IP-телефоны, принтеры и Wi-Fi-оборудование |
| Топология | Анализ LLDP и таблиц коммутации, физические связи и визуализация |
| Интеграция с NetBox | Синхронизация устройств, интерфейсов и IP-адресов |
| Monitor Equipment (ME) | Мониторинг портов, расходных материалов принтеров и клиентов точек доступа UniFi |
| Диагностика | Diagnostic Trace, проверки подсистем и история синхронизации |
| Безопасность | Проверки идентичности устройств, конфликтов IP и топологических изменений |
| Локализация | 19 языков интерфейса |

Полнота обнаружения зависит от оборудования, доступности сети, драйверов и качества полученных данных. Автоматически установить каждую физическую связь не всегда возможно.

## Требования и совместимость

- **Сервер.** Рекомендуется новая виртуальная машина с 4 vCPU, 8 ГБ оперативной памяти и 40 ГБ на диске.
- **Ubuntu Server.** Установщик допускает 22.04 и 24.04 LTS. Установку на 22.04.5 LTS подтвердили для версии 0.6. Исправленная сборка 0.6.1 прошла установку и первую инвентаризацию на новой VM. В отчёте не указана версия ОС этой VM. Успешная установка на 24.04 пока не подтверждена.
- **NetBox.** Текущий установщик использует 4.4.5. Поддержка более новых версий включена в [план развития](ROADMAP.md).
- **MikroTik.** В [каталоге](docs/ru/supported-hardware.md) 50 моделей и 730 шаблонов интерфейсов. Перед первой синхронизацией сверьте порты выбранной модели с реальным оборудованием.

## Техническая документация

В документации 1.0 RC6 собраны 16 руководств на русском и английском языках, справочник 103 параметров и индекс 165 Python-файлов. [Полный комплект](docs/README.md) · [Русский](docs/ru/README.md) · [English](docs/en/README.md) · [Проверенная сборка](docs/BASELINE.md).

- [Установка и приёмка](docs/ru/installation.md) · [Первоначальная настройка](docs/ru/first-setup.md)
- [Справочник конфигурации](docs/ru/configuration.md) · [Архитектура](docs/ru/architecture.md) · [Индекс модулей](docs/ru/module-index.md)
- [Обнаружение](docs/ru/discovery-engine.md) · [Идентификация и IPAM](docs/ru/device-identity-ipam.md) · [Топология](docs/ru/network-topology.md) · [Механизмы безопасности](docs/ru/safety-mechanisms.md)
- [Поддерживаемое оборудование](docs/ru/supported-hardware.md) · [Интеграции](docs/ru/integrations.md)
- [Руководство администратора](docs/ru/administrator-guide.md) · [Устранение неисправностей](docs/ru/troubleshooting.md)
- [Резервирование и восстановление](docs/ru/backup-recovery.md) · [Удаление](docs/ru/uninstallation.md) · [Известные ограничения](docs/ru/known-limitations.md)
- [План развития](ROADMAP.md) · [История версий](CHANGELOG.md) · [Безопасность](SECURITY.md) · [Поддержка](SUPPORT.md)

## Рекламный ролик

https://github.com/user-attachments/assets/51f8a44e-0cf1-4373-ab83-d7f34f6d7648

**SUPUS Commercial 9.0** · English · 1:35 · Full HD / 30 FPS

Краткая презентация возможностей SUPUS. [Оригинальный MP4](assets/video/SUPUS_Commercial_9_0_English_Synchronized_1080p30.mp4) · [Сведения о ролике](assets/video/README.md).

## SUPUS Product Travel — демонстрация продукта

https://github.com/user-attachments/assets/7917392f-8970-4a0b-bbc5-b9fa2383a631

**SUPUS Product Travel 1.1** · English · 3:07 · Full HD / 30 FPS

Ролик показывает синхронизацию, диагностику, SUPUS Trace, обзор инфраструктуры, мониторинг коммутаторов, принтеров и Wi-Fi, топологию, Path Finder, Zabbix Monitor и все 16 вкладок настроек.

Демонстрация основана на оригинальных HTML, CSS и JavaScript SUPUS с моделируемыми ответами API. Встроенная версия оптимизирована для просмотра на GitHub. [Сведения о видеоматериалах](assets/video/README.md).

В следующих редакциях SUPUS Commercial и SUPUS Product Travel планируется заменить музыкальное сопровождение. [Сведения о роликах](assets/video/README.md).

## SUPUS First Setup Guide — настройка после установки

**SUPUS First Setup Guide 1.0** · English · 5:57 · Full HD / 30 FPS · 27,97 МиБ

Пошаговое руководство по первоначальной настройке SUPUS после завершения Clean Installer 0.6.1 (исправленная сборка). Интеграция SUPUS и NetBox уже выполнена установщиком.

Добавление первого коммутатора, настройка драйверов и подсетей обнаружения, дополнительные интеграции телефонии, принтеров, Wi-Fi и Zabbix, диагностика, первая синхронизация, проверка результатов и расписание.

**[Скачать видеоинструкцию (MP4, Full HD)](https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/download/media-v1.0/SUPUS_First_Setup_Guide_1_0_English_Corrected_1080p30.mp4)** · [Сведения о видеоматериалах](assets/video/README.md)

Ролик доступен для скачивания в оригинальном качестве без дополнительного сжатия. Интерфейс SUPUS демонстрируется с моделируемыми ответами API. Действия в NetBox поясняются обучающими карточками.

## Галерея интерфейса

На скриншотах показан работающий интерфейс SUPUS. IP- и MAC-адреса обезличены, часть значений заменена демонстрационными данными. Нажмите на изображение, чтобы открыть его в полном размере.

| Функциональный модуль | Функциональный модуль |
| --- | --- |
| **Панель синхронизации**<br>[![Панель синхронизации](assets/screenshots/01-dashboard.png)](assets/screenshots/01-dashboard.png)<br>Этапы, состояние и прогресс синхронизации. | **Радиальная топология**<br>[![Радиальная топология](assets/screenshots/08-topology-radial.png)](assets/screenshots/08-topology-radial.png)<br>Сегменты сети и подключённые устройства. |
| **Общая топология**<br>[![Общая топология](assets/screenshots/09-topology-overview.png)](assets/screenshots/09-topology-overview.png)<br>Связи сетевого оборудования. | **Ветка коммутатора**<br>[![Ветка коммутатора](assets/screenshots/10-topology-branches.png)](assets/screenshots/10-topology-branches.png)<br>Физические порты и цепочки коммутатор → IP-телефон → ПК. |
| **Monitor Equipment — коммутаторы**<br>[![Monitor Equipment — коммутаторы](assets/screenshots/03-equipment.png)](assets/screenshots/03-equipment.png)<br>Карта портов, показатели SNMP и трафик. | **Мониторинг принтеров**<br>[![Мониторинг принтеров](assets/screenshots/02-printers.png)](assets/screenshots/02-printers.png)<br>Расходные материалы, предупреждения и счётчики. |
| **Мониторинг Wi-Fi**<br>[![Мониторинг Wi-Fi](assets/screenshots/04-wifi.png)](assets/screenshots/04-wifi.png)<br>Данные точки доступа и связи с клиентами. | **Настройки и локализация**<br>[![Настройки и локализация](assets/screenshots/07-settings.png)](assets/screenshots/07-settings.png)<br>Параметры интерфейса и выбор языка. |
| **SUPUS Diagnostics**<br>[![SUPUS Diagnostics](assets/screenshots/05-diagnostics.png)](assets/screenshots/05-diagnostics.png)<br>Пример диагностики с предупреждениями и ошибками. | **SUPUS Trace**<br>[![SUPUS Trace](assets/screenshots/06-trace.png)](assets/screenshots/06-trace.png)<br>Маршрут диагностики устройства и состояние защиты от записи. |

[Полная галерея](assets/screenshots/README.md)

## Фирменный стиль

[Брендбук SUPUS](assets/branding/supus-brandbook.webp) · [Рекламные материалы](assets/branding/README.md)

## Автор

**Subbotin Kirill (Mr.K1rIN)**

Copyright © 2026 Subbotin Kirill (Mr.K1rIN). SUPUS Automation Center — независимый проект без официальной связи с NetBox или MikroTik. [Проприетарная лицензия](LICENSE.md).
