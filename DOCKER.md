В папку **`./docker/`** добавлены Dockerfile и compose-файлы для запуска окружения.

Вся работа осуществляется в директории `./docker/`:

```bash
cd ./docker
```

## (Опционально) Toolchain для C
Если нужно **собирать/запускать программы на C**, скачайте и распакуйте toolchain (GCC для RISC-V):

```text
https://static.dev.sifive.com/dev-tools/riscv64-unknown-elf-gcc-8.3.0-2020.04.1-x86_64-linux-ubuntu14.tar.gz
```

Далее **укажите путь** до распакованной папки через переменную окружения в `.env`:

1) Скопируйте шаблон:
```bash
cp env.example .env
```

2) Откройте `.env` и задайте:
```dotenv
RISCV_TOOLCHAIN_DIR=C:/projects/tools/riscv64-unknown-elf-gcc-8.3.0-2020.04.1-x86_64-linux-ubuntu14
```
(для Windows лучше использовать `/`, а не `\`)

3) После запуска в программе: `edit-settings-compiler` → `compiler path`:
```text
/home/developer/toolchain/bin/riscv64-unknown-elf-gcc
```

## Запуск/остановка

### Запуск (без toolchain)
```bash
docker compose up -d
```

### Запуск (с toolchain)
```bash
docker compose -f docker-compose.yml -f docker-compose.toolchain.yml up -d
```

Остановка:
```bash
docker compose down
```

## Доступ к приложению
`http://localhost:6080/vnc.html`