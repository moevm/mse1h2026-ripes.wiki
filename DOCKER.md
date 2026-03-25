В папку **`./docker/`** добавлены новый **Dockerfile** и **docker-compose.yml** для запуска окружения.

Вся работа осуществляется в директории ./docker/

```bash
   cd ./docker
```

## Подготовка (toolchain для C)
Если нужно будет **собирать/запускать программы на C**, необходимо скачать и распаковать на свой компьютер toolchain (GCC для RISC-V )

https://static.dev.sifive.com/dev-tools/riscv64-unknown-elf-gcc-8.3.0-2020.04.1-x86_64-linux-ubuntu14.tar.gz

Далее укажите путь до этой папки через переменную окружения в `.env`:

1. Скопируйте шаблон:
   ```bash
   cp env.example .env
   ```
2. Откройте `.env` и задайте:
   ```dotenv
   RISCV_TOOLCHAIN_DIR=C:/projects/tools/riscv64-unknown-elf-gcc-8.3.0-2020.04.1-x86_64-linux-ubuntu14
   ```
   (для Windows лучше использовать `/`, а не `\`)

3. После запуска в программе надо будет зайти в edit-settings-compiler и в compiler path указать /home/developer/toolchain/bin/riscv64-unknown-elf-gcc

## Запуск/остановка
Запуск:
```bash
docker compose up -d
```

Остановка:
```bash
docker compose down
```

## Доступ к приложению
Контейнер запустит приложение и выведет его в браузер по адресу:

`http://localhost:6080/vnc.html`