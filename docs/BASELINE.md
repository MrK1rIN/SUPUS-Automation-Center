# Technical Documentation 1.0 RC6 — source baseline

[SUPUS Automation Center · Clean Installer 0.6.1 Pre-Beta](https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/tag/supus-v0.6.1) · [License / Лицензия](../LICENSE.md)

Author of SUPUS Automation Center — Subbotin Kirill (Mr.K1rIN).

The installer was corrected on 9 December 2026, tested by the project owner on 10 December and published on 11 December. Documentation 1.0 RC6 describes that corrected build with NetBox 4.4.5 and no NetBox plugins.

Установщик исправлен 9 декабря 2026 года. Владелец проверил сборку 10 декабря и опубликовал её 11 декабря. Документация 1.0 RC6 описывает исправленный установщик с NetBox 4.4.5 без плагинов.

## SHA-256

| Archive / Архив | SHA-256 |
| --- | --- |
| Encrypted download / Зашифрованный файл `SUPUS_Clean_Installer_0.6.1_Protected.zip` | `45c94e9ed2d6ecc35505779f62aef676413a21708a1bcb4f675e18b68b35e8c1` |
| Inner archive / Внутренний файл `SUPUS_Clean_Installer_0.6.1.zip` | `40149a9747e273fd72581bd04cc74b3c4dbf06cf637cefd2321f43a1d162a2f7` |

Verify the downloaded ZIP before entering the password. After extraction, verify the inner archive, then all 15 files in `SHA256SUMS`. See [installation](en/installation.md).

Сверьте скачанный ZIP до ввода пароля. После распаковки проверьте внутренний архив и все 15 файлов из `SHA256SUMS`. См. [инструкцию по установке](ru/installation.md).

## Documentation scope

The configuration reference covers 103 generated settings and the index lists 165 Python files, including tools, tests and compatibility wrappers. The reference was prepared using synthetic inputs without issuing network scans, starting services or writing to NetBox. The test report records 33 local tests. The owner’s live deployment check is separate.

## Acceptance / open work

**Accepted — deployment and initial live operation:** On 10 December 2026, the project owner confirmed successful end-to-end testing of corrected Clean Installer 0.6.1 on a new VM: the installer was downloaded from GitHub using wget, installation completed normally, both NetBox and SUPUS were accessible, and live network inventory was performed successfully. This is an owner-reported acceptance, not an independently witnessed deployment. The VM OS/version, reboot evidence, detailed run logs and inventory counts were not provided. This acceptance does not certify every OS, hardware model, optional integration, or safety regression scenario.

| Acceptance step | Status |
|---|---|
| Download release asset from GitHub using wget | PASS — owner-confirmed |
| Installation on a new VM | PASS — owner-confirmed |
| NetBox access | PASS — owner-confirmed |
| SUPUS access | PASS — owner-confirmed |
| Live network inventory | PASS — owner-confirmed |

The owner tested the restricted build tagged `v0.6.1-pre-beta`. The [public release](https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/tag/supus-v0.6.1) uses the tag `supus-v0.6.1` and an encrypted outer archive.

**Further testing** covers persistence after reboot, Ubuntu 24.04, runtime configuration behavior, device identity, IPAM, topology, recovery and removal. Security and third-party license compatibility still require review.

## Статус приёмки (RU)

- 10.12.2026 владелец проекта подтвердил успешную сквозную проверку исправленного Clean Installer 0.6.1 на новой VM: установщик скачан с GitHub через wget, установка прошла штатно, получен доступ к NetBox и SUPUS, успешно выполнена инвентаризация реальной сети. Этап развёртывания и первоначальной эксплуатационной проверки закрыт по решению владельца (ACCEPTED).
- Владелец проверял сборку с тегом `v0.6.1-pre-beta`. [Публичный релиз](https://github.com/MrK1rIN/SUPUS-Automation-Center/releases/tag/supus-v0.6.1) имеет тег `supus-v0.6.1` и зашифрованный внешний архив.
- 33/33 — результат автономных тестов из отчёта сборки, не число проверок на VM.
- Версия ОС конкретной VM, результаты отдельной проверки после перезагрузки, подробные журналы и количественные итоги инвентаризации не предоставлены. Эта приёмка не означает сертификацию всех ОС, моделей оборудования, опциональных интеграций и регрессионных сценариев безопасности.
- Остаются проверки Ubuntu 24.04, восстановления, удаления, безопасности и совместимости лицензий сторонних компонентов.
- Версия установщика, SHA-256 и исходный код не изменены. RC6 — номер редакции документации, а не установщика.

## Revision history / История редакций

The following entries record checks at the time of each documentation revision, before the public release. See the beginning of this page for the current package and checksums.

Ниже приведена история проверок до публичного релиза. Ссылку на выпущенную сборку и её контрольные суммы см. в начале страницы.

## RC3 scope addition / дополнение RC3

Four bilingual implementation references added following static inspection of the corrected installer payload: Discovery Engine, Device Identity & IPAM, Network Topology, Safety Mechanisms. The original 10 RC2 language manuals are unchanged. The archive SHA-256 and 15 installer manifest entries were rechecked. This revision did not import/run SUPUS, execute network scans, change NetBox, modify the installer or update GitHub. No new runtime tests were executed. Existing owner acceptance is retained. The 33/33 figure is the earlier installer test report.

Добавлены четыре двуязычных описания по статическому чтению исправленного payload. Десять исходных руководств RC2 сохранены без изменений. Повторно проверены SHA-256 архива и 15 записей установщика. Запуска SUPUS, сканирования, записи NetBox, изменения установщика или GitHub не было; новых runtime-тестов не проводилось. Приёмка владельца сохранена.

## RC4 scope addition / дополнение RC4

Eight new language manuals: Supported Hardware, Integrations, Administrator Guide and Troubleshooting. All 18 prior subject manuals remain byte-identical; only navigation and baseline status are updated. The catalog is extracted from CATALOG.txt (50 entries, sum 730). New references are static source review, not hardware certification or reproduced troubleshooting tests. Zabbix URL, group delimiter and actual runtime bounds are clarified in Integrations; the existing configuration reference records editor constraints, not necessarily effective runtime limits. Corrected installer SHA-256 and all 15 manifest entries were rechecked. Owner installation acceptance is unchanged. No source modification, service execution, external network requests, NetBox writes or GitHub changes. Remaining subject manuals: Backup & Recovery, Uninstallation Guide, Known Limitations. Independent security and licensing acceptance remains pending.

Добавлены восемь языковых руководств (четыре темы). Все 18 предыдущих тематических файлов сохранены побайтно; обновлены навигация и baseline. Каталог взят из CATALOG.txt (50 строк, сумма 730). Новые материалы основаны на статическом чтении кода, не на сертификации оборудования или воспроизведении неисправностей. URL, разделитель групп и фактические границы runtime Zabbix уточнены в Integrations; существующий справочник конфигурации отражает ограничения редактора, не обязательно runtime. SHA-256 и 15 записей установщика повторно проверены. Приёмка установки владельцем сохранена. Исходники не менялись, службы не запускались, сетевых запросов, записей NetBox и изменений GitHub не было. Остались Backup & Recovery, Uninstallation Guide, Known Limitations, отдельные безопасность и лицензирование.

## RC5 scope addition / дополнение RC5

All 16 subject manuals are now present in both languages (32 subject files and 4 navigation/baseline files). Backup & Recovery, Uninstallation Guide and Known Limitations were added. Administrative backup and reversible shutdown examples are proposed, not executed; no destructive restoration or removal commands are supplied. The previous administrator guides are updated to point to the new manuals. Historical RC2–RC4 records above describe their respective revisions, not current outstanding documentation tasks. The corrected archive digest and all 15 installer manifest entries were rechecked. Owner installation acceptance is retained. Documentation content acceptance and public distribution authorization remain separate. No application, service, network or NetBox operations, changes to installer or GitHub, or new external advisory/licensing audit were performed.

Все 16 тематических руководств представлены на EN/RU (32 тематических файла и 4 файла навигации/baseline). Добавлены резервирование, удаление и ограничения. Примеры административного резервирования и обратимой остановки предложены, не выполнялись; разрушительных команд восстановления или удаления нет. Руководства администратора актуализированы ссылками на новые разделы. Записи RC2–RC4 выше являются историей редакций, а не текущим списком незавершённых тем. SHA-256 архива и 15 записей манифеста повторно проверены. Приёмка установки сохранена. Утверждение документации и публичное распространение — отдельные решения. Приложение и службы не запускались, сетевых операций и записей в NetBox не было; установщик и GitHub не изменялись, повторного внешнего аудита advisory/лицензий не проводилось.

## RC5 final structural verification / итоговая структурная проверка

- Source archive SHA-256: PASS; installer manifest 15/15; payload ZIP integrity: PASS; 165 Python files.
- Subject language parity: 16/16 in EN and RU; navigation covers every subject; 103 distinct configuration rows per language.
- Local Markdown links: 163/163 PASS (file targets, not external links or anchor verification).
- Existing subject files: 24/26 byte-identical; two administrator manuals updated only to link the new sections. Six new subject files.
- Bash syntax of the new backup and shutdown examples: PASS; no command execution on an installed system.
- Targeted obvious credential/private-key marker check of six new manuals: PASS; not a complete secret scan.

Структурная проверка: SHA-256 и 15/15 записей установщика, целостность payload и 165 Python-файлов; 16/16 тем EN/RU; 103 ключа в каждом справочнике; 163/163 локальных ссылок на файлы; 24/26 прежних руководств побайтно сохранены, два обновлены навигационно. Синтаксис новых Bash-примеров проверен без выполнения. Поиск явных маркеров секретов в шести новых файлах не выявил совпадений; это не полный аудит конфиденциальности.

## RC6 acceptance update / актуализация приёмки RC6

The owner confirmed the GitHub wget download, clean installation, access to both products and live network inventory. RC6 changes acceptance and related status statements only; operational instructions, configuration keys, module index and technical algorithms are unchanged. Historical RC3–RC5 checks above refer to those revisions. No independent live test or source-code change was performed for RC6.

Владелец подтвердил загрузку wget с GitHub, штатную установку, доступ к обоим продуктам и инвентаризацию реальной сети. RC6 меняет только статус приёмки и связанные формулировки; инструкции, ключи настроек, индекс модулей и алгоритмы сохранены. Исторические проверки RC3–RC5 относятся к соответствующим редакциям. Независимого живого испытания и изменения исходников в RC6 не проводилось.
