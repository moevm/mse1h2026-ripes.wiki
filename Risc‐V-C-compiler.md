Чтобы установить компилятор и собрать C программу нужно сделать:
1) Скачать архив [xpack-riscv-none-elf-gcc-15.2.0-1-win32-x64.zip](https://github.com/xpack-dev-tools/riscv-none-elf-gcc-xpack/releases/download/v15.2.0-1/xpack-riscv-none-elf-gcc-15.2.0-1-win32-x64.zip)[xpack-riscv-none-elf-gcc-15.2.0-1-win32-x64.zip](https://github.com/xpack-dev-tools/riscv-none-elf-gcc-xpack/releases/download/v15.2.0-1/xpack-riscv-none-elf-gcc-15.2.0-1-win32-x64.zip)

https://github.com/xpack-dev-tools/riscv-none-elf-gcc-xpack/releases/tag/v15.2.0-1

2) Распаковать в любое удобное место
3) В ripes в settings -> Compiler -> compiler path указываем путь до exe. Пример:
C:/projects/tools/xpack-riscv-none-elf-gcc-15.2.0-1/bin/riscv-none-elf-gcc.exe
4) После Editor меняем input type с assembly на C, вставляем код и нажимаем build. Программа готова к запуску
