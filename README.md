# VEXORA CLIENT 0.0.2 (этап 1)

Обычный клиентский Fabric-мод. **Статус: настоящий Gradle build ещё не выполнялся, в игре не проверялся.**

## Требования
Minecraft Java 1.21.11, Fabric Loader 0.18.1 или новее, Java 21, Fabric API для 1.21.11.

## Получить JAR через GitHub Actions
1. Распакуйте ZIP на компьютере.
2. Создайте репозиторий на github.com и загрузите в его корень содержимое архива.
3. Убедитесь, что есть `.github/workflows/build.yml` (если скрытая папка не загрузилась:
   Add file -> Create new file, введите этот путь и вставьте текст файла).
4. Actions -> build -> Run workflow.
5. Зелёная галочка: скачайте артефакт `vexora-jar`.
6. Красный крестик: пришлите лог упавшего шага, начиная с первой ошибки.

## Gradle Wrapper
В архиве его нет: бинарный `gradle-wrapper.jar` нельзя было получить без сети.
Workflow создаёт настоящий Wrapper и отдаёт артефактом `gradle-wrapper`. Распакуйте его
в корень проекта и закоммитьте (на Linux/macOS: `chmod +x gradlew`).

## Локальная сборка
JDK 21 и Gradle 9.2.1: `gradle wrapper --gradle-version 9.2.1`, затем `./gradlew build`
(Windows: `gradlew.bat build`). Результат: `build/libs/VEXORA-CLIENT-0.0.2.jar`.

## Установка
1. Установите Fabric Loader для 1.21.11 (fabricmc.net/use).
2. Положите JAR мода и Fabric API в `.minecraft/mods`
   (Windows: `%appdata%\.minecraft\mods`, Linux: `~/.minecraft/mods`,
   macOS: `~/Library/Application Support/minecraft/mods`).
3. Запустите профиль Fabric.

## Управление
- Right Shift (переназначается в настройках управления): меню в игровом мире.
- ЛКМ по модулю: включить; ПКМ: настройки; колесо: прокрутка.
- HUD по умолчанию выключен.

## Конфигурации
Папка `.minecraft/config/vexora/`. Сохранение: при закрытии меню, переключении модуля
клавишей и выходе из игры. Профили default, pvp, build; смена после закрытия меню.

См. `STATUS.md` (что сделано и чего нет) и `ARCHITECTURE.md` (как добавлять модули).
