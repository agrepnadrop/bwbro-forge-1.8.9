# Предварительное восстановление и аудит модов (Minecraft 1.8.9)

## Входные файлы
- `NameSpoofer-1.4.jar` — Forge FML coremod. Manifest указывает `FMLCorePlugin: com.dropclient.namespoofer.asm.FMLLoadingPlugin`; есть ASM `IClassTransformer`, который изменяет `net.minecraft.client.gui.FontRenderer`.
- `SmoothFont-1.8.9-1.15.jar` — несмотря на имя и `mcmod.info` (`modid=smoothfont`, `name=SmoothFont`), содержит пакет `com.dimchig.bedwarsbro`, классы BedwarsBro и графические ресурсы `assets/bedwarsbro`.

## Содержимое
- `namespoofer-bytecode/` — `javap`-дизассемблирование собственных классов NameSpoofer, включая сигнатуры, константы и инструкции JVM.
- `bedwarsbro-bytecode/` — то же для классов BedwarsBro.
- `bedwarsbro-assets/` — извлечённые ресурсы и исходный `mcmod.info`.
- `CLASS_INVENTORY.txt` — список классов двух модов.

## Ограничение
Это НЕ декомпилированный Java source и НЕ готовые Fabric/Ornithe моды. `javap` показывает байткод, а не восстанавливает исходный Java-код. В среде выполнения отсутствует Java-декомпилятор (CFR/FernFlower/Vineflower/Procyon), а сеть контейнера недоступна для получения инструмента. Поэтому я не буду выдавать этот пакет за исходники или рабочие JAR.

## Целевая среда
OneClient для Minecraft 1.8.9 использует Ornithe и требует Java 25. Это подтверждается страницей установки OneClient и документацией OneConfig/Ornithe. Нужно собирать моды под 1.8.9 Ornithe, не Forge и не обычный современный Fabric 1.21+. Java 25 — версия среды запуска; целевой байткод можно держать совместимым с Java 8, если этого требует выбранный стек.

## Критические места миграции
- NameSpoofer: Forge Coremod/LaunchWrapper transformer и Forge command registration нельзя просто положить в папку `mods`; трансформер надо переписать на Mixin/Ornithe-подход, команды — на поддерживаемую клиентскую регистрацию/обработчик.
- BedwarsBro: Forge event bus, `@Mod`, `Configuration`, `ClientRegistry`, Forge GUI config factory, Forge render/chat/tick/input events и Forge hooks требуют отдельных адаптеров к Ornithe/OSL/Mixin. Это не механическая замена metadata.

## Следующий этап
Нужен декомпилятор для получения читаемых `.java` файлов, затем миграция и сборка/проверка запуска в реальном OneClient 1.8.9. Архив пригоден как промежуточный forensic-пакет, но устанавливать его в игру нельзя.
