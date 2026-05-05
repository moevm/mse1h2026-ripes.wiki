# Тесты устройств ввода-вывода (I/O)

В проекте реализованы юнит- и интеграционные тесты для периферийных устройств (мышь, клавиатура, семисегментный индикатор), а также один полноценный end-to-end сценарий с RISC-V программой. Все тесты находятся в каталоге test и регистрируются через CMakeLists.txt.

## Состав тестов

### 1. tst_io_mouse.cpp — `IOMouse`
Юнит-тесты периферии «мышь» (взаимодействие через `QMouseEvent`):
- **`mouse_moveClampsAndUpdatesRegisters`** — события `MouseMove` корректно обновляют регистры `X` и `Y`; координаты вне диапазона `[0, WIDTH-1]`/`[0, HEIGHT-1]` ограничиваются (clamping), а не оборачиваются.
- **`mouse_buttonsAndScroll`** — отслеживание состояния кнопок (`LBUTTON`, `RBUTTON` независимо), запись произвольных значений в регистр `SCROLL` (программный ack), полный сброс состояния по `reset()`.

### 2. tst_io_keyboard.cpp — `IOKeyboard`
Юнит-тесты FIFO-клавиатуры (через `QKeyEvent`):
- **`keyboard_keyPressEnqueuesAndStatusReflectsBuffer`** — нажатия попадают в FIFO, `KEY_STATUS` отражает количество элементов, чтение `KEY_DATA` извлекает их в порядке FIFO; неотображаемые клавиши (например, `F1`) игнорируются.
- **`keyboard_writeStatusClearsBuffer`** — буфер очищается записью ненулевого значения в `KEY_STATUS`, а также вызовом `reset()`.
- **`keyboard_bufferOverflowIsBounded`** — при переполнении лишние события молча отбрасываются; `KEY_STATUS` никогда не превышает параметр `BUFSIZE`.

### 3. tst_io_7indicator.cpp — `IO7Indicator`
Юнит-тесты семисегментного индикатора:
- **`sevenSegment_writeReadRoundTrip`** — запись/чтение паттернов сегментов на выровненных смещениях, сохранение только младшего байта 32-битной записи, игнорирование невыровненных доступов и адресов вне диапазона, обнуление по `reset()`.
- **`sevenSegment_numDigitsParameterResizes`** — изменение параметра `NUM_DIGITS` корректно изменяет `byteSize()` и количество регистров.

### 4. tst_io_integration.cpp — интеграция с `IOManager` и процессором
Проверяет связку периферии, карты памяти и RISC-V симулятора:
- **`integration_processorMemoryReachesPeripheral`** — чтение из адресного пространства процессора попадает в `ioRead()` периферии (мышь).
- **`integration_processorMemoryWriteReachesPeripheral`** — запись через память процессора отражается во внутреннем состоянии периферии (индикатор).
- **`integration_multiplePeripheralsHaveDistinctRegions`** — несколько периферий получают непересекающиеся регионы; трафик в один регион не «протекает» в другой.
- **`integration_assemblerSymbolsExportedForPeripherals`** — `IOManager` экспортирует символы ассемблера `<NAME>_BASE`, `<NAME>_SIZE` и регистровые символы (например, `KEY_DATA`, `KEY_STATUS`) с корректными абсолютными адресами.
- **`integration_resetClearsAllPeripherals`** — `IOManager::reset()` обнуляет состояние всех зарегистрированных периферий за один вызов.
- **`integration_removalUnregistersFromMemoryMap`** — удаление периферии убирает её из карты памяти и освобождает соответствующий I/O-регион процессора.
- **`e2e_mouseInputDrivesIndicatorViaRiscvProgram`** — полноценный end-to-end сценарий: `QMouseEvent` → регистр мыши → RISC-V программа (`lw`/`sw`, ассемблируется с символами `IOManager`) → семисегментный индикатор → проверка значения; завершение через `ecall Exit2`.

## Сборка и запуск

Тесты собираются как часть CMake-проекта Ripes (требуется Qt6 с компонентом Test). Регистрация выполнена макросом `create_qtest` в CMakeLists.txt — каждый тест становится отдельным исполняемым файлом и одновременно тестом CTest.

1) Открыть вкладку Actions в GitHub.
2) В левой колонке выбрать workflow IO tests.
3) Нажать Run workflow, при необходимости изменить поле ref (ветка/тег/SHA), затем Run workflow.
4) По завершении в логах задания test будет результат CTest по каждому из четырёх исполняемых файлов.