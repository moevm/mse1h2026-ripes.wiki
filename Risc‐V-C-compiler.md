Чтобы установить компилятор и собрать C программу нужно сделать:
1) Скачать архив riscv64-unknown-elf-gcc-8.3.0-2020.04.1-x86_64-w64-mingw32.zip
https://github.com/sifive/freedom-tools/releases/tag/v2020.04.0-Toolchain.Only
2) Распаковать в любое удобное место
3) В ripes в settings -> Compiler -> compiler path указываем путь до exe. 
Пример: C:/projects/tools/riscv64-unknown-elf-gcc-8.3.0-2020.04.1-x86_64-w64-mingw32/bin/riscv64-unknown-elf-gcc.exe
4) После Editor меняем input type с assembly на C, вставляем код и нажимаем build. Программа готова к запуску
