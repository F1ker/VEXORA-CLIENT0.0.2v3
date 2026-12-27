# Changelog

## 0.0.2 — foundation hardening
- Добавлен Gradle settings file с Fabric Maven для plugin resolution.
- Версии Minecraft, Yarn, Loader и Fabric API вынесены в `gradle.properties`.
- Добавлены Java 21 release target и sources JAR.
- Дополнена Fabric metadata и указана иконка клиента.
- Добавлена безопасная валидация профилей и более надёжная запись конфигураций.
- Усилена валидация вариантов Mode/Multi и добавлен поиск зарегистрированных модулей.
- Расширены core smoke tests.

## 0.0.2 — initial beta
- Базовая Module System и Settings System.
- ClickGUI, Theme Manager, базовый HUD и FullBright.
- Начальная система конфигураций и GitHub Actions workflow.

## VEXORA 0.0.2 — Stage 3 ClickGUI
- Replaced the previous compact column layout with a centered client dashboard and category sidebar.
- Added module search and category navigation.
- Added in-GUI Classic / Liquid Glass surface switching.
- Added module cards, expand/collapse, animated toggles and functional settings controls.
- Added preset swatches and a continuous hue strip for color selection, dropdown cycling, key binding capture, text editing, multi-select, slider dragging and per-module reset.
- Updated default VEXORA accent to orange.
- Updated GitHub Actions JAR verification for the redesigned GUI.
