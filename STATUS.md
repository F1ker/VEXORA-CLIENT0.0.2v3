# VEXORA 0.0.2 — STATUS

## Этапы
- Этап 1 — Foundation: базовая архитектура, Module System, Settings System, Config Manager и CI workflow присутствуют в проекте. Полная Gradle-сборка ранее не подтверждена.
- Этап 2 — Design System: базовые цвета, темы, UI drawing helpers, Inter font и иконки присутствуют.
- Этап 3 — ClickGUI: реализован новый экран с категориями, поиском, переключением Classic / Liquid Glass, карточками модулей, раскрытием настроек, Toggle, Slider, Mode/Dropdown, Color Picker (preset swatches + hue strip), Keybind, Multi-select, Text Input и Reset Settings.

## Важные ограничения
- Liquid Glass сейчас использует полупрозрачные слои, контуры и блики. Настоящее размытие игрового фона (framebuffer blur) не реализовано и не заявляется.
- Встроенные элементы редактируют реальные значения `Setting` и состояние модулей; сохранение выполняется существующим `VexoraClient.save()` при закрытии GUI и остановке клиента.
- В этом окружении Gradle не установлен, поэтому настоящая сборка против Minecraft 1.21.11 / Fabric API не запускалась.
- Автоматические тесты с заглушками не подтверждают runtime-совместимость рендеринга Minecraft.

## Проверки
- Java runtime: 21.
- `java tools/RunTests.java`: запускать в CI; локальный Gradle build не выполнен.
- GitHub Actions workflow: `.github/workflows/build.yml`; workflow создаёт Gradle Wrapper, собирает JAR и публикует artifact `vexora-jar`.

## Следующее
Этап 4 — Config Manager UI и расширение операций управления профилями.
