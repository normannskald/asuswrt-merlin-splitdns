# Changelog

All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/).

## [v1.2.4] — 2026-12-11

### 🇷🇺 Русский
- **Фикс гонки слотов Web UI и `menuTree.js` (`/tmp/addonwebui.lock`)**: `mount_ui()` и `unmount_ui()` переведены на стандартный для аддонов Asuswrt-Merlin общий lock-файл `/tmp/addonwebui.lock` (`flock -x` с атомарным `mkdir`-фоллбэком при отсутствии `flock`), защищающий всю критическую секцию: выбор слота, деплой `.asp`, патчинг `menuTree.js` и bind-mount.
- **Атомарный захват слота и переиспользование при обновлении**: добавлен атомарный захват слота через `set -C` (`O_CREAT|O_EXCL`) для защиты от аддонов без блокировки, исправлена фоллбэк-функция `am_get_webui_page()` под поведение `/usr/sbin/helper.sh`, обеспечено переиспользование существующего слота `AS_SPLITDNS_UI_PAGE` на месте и переход на PID-уникальный временный файл (`${MENUTREE_TMP}.new.$$`).

### 🇬🇧 English
- **Web UI slot & `menuTree.js` race condition fix (`/tmp/addonwebui.lock`)**: migrated `mount_ui()` and `unmount_ui()` to the standard Asuswrt-Merlin shared `/tmp/addonwebui.lock` (`flock -x` with an atomic `mkdir` fallback when `flock` is unavailable), wrapping slot allocation, ASP deployment, `menuTree.js` patching, and bind-mount refresh in one critical section.
- **Atomic slot claiming & in-place upgrade reuse**: added `set -C` (`O_CREAT|O_EXCL`) atomic slot claiming against non-locking addons, aligned fallback `am_get_webui_page()` with `/usr/sbin/helper.sh`, reused existing `AS_SPLITDNS_UI_PAGE` slots in-place during upgrades, and switched `menuTree.js` updates to PID-unique temp files (`${MENUTREE_TMP}.new.$$`).

---

## [v1.2.3] — 2026-12-08

### 🇷🇺 Русский
- **Фикс индикатора прогресса (>100%)**: перед отправкой формы на `/start_apply.htm` вызывается `showLoading()` без числового аргумента, чтобы не запускать второй параллельный таймер `LoadingTime()` в `popup.js` прошивки (прогресс теперь строго 0%–100%).
- **Фикс дедлока `rc_service` при `service-event`**: при вызове из веб-интерфейса (`SPLITDNS_IN_SERVICE_EVENT=1`) перезапуск `service restart_dnsmasq` выполняется в отвязанном фоновом процессе после выхода из `service-event`, устраняя 15-секундное зависание и пропуск `restart_dnsmasq`.

### 🇬🇧 English
- **Loading progress bar fix (>100%)**: call argumentless `showLoading()` before submitting to `/start_apply.htm` so firmware `popup.js` does not run two concurrent `LoadingTime()` timers (progress now stays within 0%–100%).
- **`service-event` `rc_service` deadlock fix**: when invoked from Web UI (`SPLITDNS_IN_SERVICE_EVENT=1`), detach `service restart_dnsmasq` into a background subshell after `dnsmasq --test` passes, eliminating the 15-second `rc` wait and skipped `restart_dnsmasq` event.

---

## [v1.2.2] — 2026-12-08

### 🇷🇺 Русский
- **Фикс проверки обновлений**: при недоступности GitHub или отсутствии соединения `cmd_check_update` возвращает явный JSON со статусом `error`, а веб-интерфейс показывает жёлтое предупреждение вместо ошибочного «Установлена актуальная версия» (плюс добавлен поллинг ответа роутера в фоллбэке).
- **Фикс обновления версии после самообновления**: `cmd_update` запускает `mount_ui` и `apply` уже из новой версии скрипта, а веб-интерфейс автоматически синхронизирует статус версии после обновления с предыдущих релизов без перезапуска `dnsmasq`.

### 🇬🇧 English
- **Update check fix**: when GitHub or the repository is unreachable, `cmd_check_update` now returns explicit `"status": "error"` JSON and the Web UI displays a yellow warning instead of misleadingly reporting "Up to date" (with polling for the router-side fallback).
- **Self-update version refresh fix**: `cmd_update` now invokes `mount_ui` and `apply` from the newly installed script, and the Web UI automatically syncs stale post-update status from earlier releases without restarting `dnsmasq`.

---

## [v1.2.1] — 2026-10-29

### 🇷🇺 Русский
- **Фикс модального окна**: подсказки к полям (hint) теперь корректно отображаются поверх модального окна.
- **Фикс разделительной линии**: ширина линии в модальном окне выровнена по ширине формы.

### 🇬🇧 English
- **Modal dialog fix**: field help tooltips now render properly on top of the modal window.
- **Divider line fix**: modal header separator line now fits within the dialog width.

---

## [v1.2.0] — 2026-10-29

### 🇷🇺 Русский
- **Добавлен блок «Профили DNS»**: возможность создавать неограниченное число апстрим-профилей с модальным окном добавления, поддержкой IPv4, IPv6, портов и готовыми пресетами популярных DNS-провайдеров.
- **Фикс таблицы с правилами**: поля ввода правил расширены до многострочных с гибкой валидацией любых разделителей.
- **Фикс диагностики резолвинга**: фоновый запуск теста резолвинга без перезагрузки веб-страницы.
- **Фикс интерфейса**: перемещение блока настроек в нижнюю часть страницы и добавление копирайта проекта.

### 🇬🇧 English
- **Added DNS Profiles block**: ability to configure multiple upstream profiles via modal dialog with IPv4, IPv6, port support, and popular presets.
- **Rules table fix**: multiline fields for domains and comments with flexible delimiter parsing.
- **Resolution diagnostics fix**: silent background execution without page reload.
- **UI fix**: moved settings block to bottom and added copyright footer.

---

## [v1.1.0] — 2026-10-28

### 🇷🇺 Русский
- **Обновлённый интерфейс**: дизайн таблицы правил, диагностики и управления настройками приведён в соответствие со стилем прошивки Asuswrt-Merlin.
- **Удобные пресеты**: кнопки быстрой подстановки национальных зон и госсервисов прямо над таблицей правил.
- **Управление правилами**: добавлено редактирование строк и изменение приоритета перетаскиванием (Drag-and-Drop).

### 🇬🇧 English
- **Redesigned Web UI**: rules table, diagnostics, and settings management aligned with Asuswrt-Merlin styling.
- **Quick-Fill Presets**: one-click buttons for national zones and government services above the rules table.
- **Rule Management**: added in-place editing and drag-and-drop rule priority reordering.

---

## [v1.0.0] — 2026-10-27

### 🇷🇺 Русский
- Первый релиз аддона.

### 🇬🇧 English
- Initial release.
