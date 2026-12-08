# Changelog

All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](https://semver.org/).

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
