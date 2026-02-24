# Архитектура IO в Ripes

Подсистема IO реализует **memory-mapped I/O** — периферия отображается в адресное пространство процессора и доступна через `lw`/`sw`.

## Ключевые компоненты

### IOBase (`iobase.h/cpp`)

Абстрактный базовый класс (наследует `QWidget`). Каждое устройство обязано реализовать:

- `ioRead(offset, size)` / `ioWrite(offset, value, size)` — чтение/запись со стороны процессора
- `byteSize()` — размер области памяти в байтах
- `registers()` — вектор `RegDesc` (имя, режим R/W/RW, разрядность, смещение, флаг экспорта)
- `baseName()`, `description()`, `parameterChanged(id)`

Параметры устройства (`IOParam`) хранятся в `m_parameters` — имя, значение, диапазон. Редактируются через UI, сериализуются через **cereal**.

Дополнительные символы (`IOSymbol`) экспортируются через `extraSymbols()` — константы вроде `WIDTH`, `HEIGHT`, `N`.

Безопасное удаление: деструктор наследника **обязан** вызвать `unregister()`, который через `condition_variable` дожидается, пока `IOManager` отпишет устройство от процессора.

### IORegistry (`ioregistry.h`)

Центральный реестр типов. Три элемента:

- `IOType` — enum: `LED_MATRIX`, `SWITCHES`, `DPAD`, `MOUSE`, `KEYBOARD`, `SEVEN_SEGMENT`
- `IOTypeTitles` — имена для UI
- `IOFactories` — фабрики `createIO<T>(parent)`

### IOManager (`iomanager.h/cpp`)

Синглтон. Управляет жизненным циклом периферии:

- **Адресация** — устройства размещаются последовательно начиная с `RIPES_SETTING_PERIPHERALS_START`. При изменении размера — полная перестройка адресов.
- **Регистрация в процессоре** — `addIORegion(addr, size, functors)` подключает `ioRead`/`ioWrite` к памяти симулятора.
- **Карта памяти** (`MemoryMap`) — включает и периферию, и секции программы (`.text`, `.data`).
- **Символы** — генерирует `PERIPHERAL_BASE`, `_SIZE`, `_REGNAME`, `_REGNAME_OFFSET` + файл `ripes_system.h`.

### Модели MVC

- **RegisterMapModel** — карта регистров устройства (Name, Address, R/W, Size). Только чтение.
- **PeriphParamModel** — параметры устройства (Name, Value). Редактируемый, делегат `PeriphParamDelegate` создаёт `QSpinBox`.
- **MemoryMapModel** — глобальная карта памяти (Name, Size, Range). Только чтение.

## Устройства

| Устройство | Размер | Регистры | Особенности |
|---|---|---|---|
| **LED Matrix** | `W×H×4` байт | По одному 24-bit RGB на светодиод | Параметры: Width, Height, LED size. Символы: `WIDTH`, `HEIGHT` |
| **Switches** | 4 байта | Один регистр (R), бит n = переключатель n | Параметр: кол-во (1–32). Символ: `N` |
| **D-Pad** | 16 байт | 4 регистра (R): UP/DOWN/LEFT/RIGHT, 1 бит | Управление клавишами WASD |
| **Mouse** | 20 байт | X, Y (R), LBUTTON, RBUTTON (R), SCROLL (RW) | Область 350×300. Символы: `WIDTH`, `HEIGHT` |
| **Keyboard** | 8 байт | KEY_DATA (R, извлекает из буфера), KEY_STATUS (RW, размер/очистка) | Буфер с мьютексом. Символ: `BUF_SIZE` |
| **Seven Segment** | `digits×4` байт | По регистру на цифру, биты 0–6 = сегменты, бит 7 = точка | Параметры: кол-во цифр (1–8), размер |

## Добавление нового устройства

1. Создать класс-наследник `IOBase`, реализовать виртуальные методы, вызвать `unregister()` в деструкторе
2. В `ioregistry.h`: добавить значение в `IOType`, запись в `IOTypeTitles` и `IOFactories`