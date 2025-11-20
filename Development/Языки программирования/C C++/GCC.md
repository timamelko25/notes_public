GCC (GNU compiler collection) - свободно доступный оптимизирующий компилятор для языков C, C++.

Программа `gcc` представляет собой надстройку над группой компиляторов. В зависимости от расширений имен файлов, передаваемых в качестве параметров, и дополнительных опций `gcc` запускает препроцессоры, компиляторы, линкеры.

Препроцессор (предобработчик) - программа, принимающая на входе и выдающие данные, предназначенные для входа другой программы (например, компилятора). Препроцессор удаляет из кода комментарии, преобразует код в соответствии с макросами и выполняет иные директивы начинающиеся с символа `#`(`#include, #define, #pragma)`. 

[Препроцессором](https://ru.wikipedia.org/wiki/%D0%9F%D1%80%D0%B5%D0%BF%D1%80%D0%BE%D1%86%D0%B5%D1%81%D1%81%D0%BE%D1%80 "Препроцессор") выполняются следующие действия:
- замена соответствующих [диграфов](https://ru.wikipedia.org/wiki/%D0%94%D0%B8%D0%B3%D1%80%D0%B0%D1%84_\(%D1%8F%D0%B7%D1%8B%D0%BA%D0%B8_%D0%A1%D0%B8\) "Диграф (языки Си)") и [триграфов](https://ru.wikipedia.org/wiki/%D0%A2%D1%80%D0%B8%D0%B3%D1%80%D0%B0%D1%84_\(%D1%8F%D0%B7%D1%8B%D0%BA%D0%B8_%D0%A1%D0%B8\) "Триграф (языки Си)") на эквивалентные символы «`#`» и «`\`»;
- удаление экранированных [символов перевода строки](https://ru.wikipedia.org/wiki/%D0%9F%D0%B5%D1%80%D0%B5%D0%B2%D0%BE%D0%B4_%D1%81%D1%82%D1%80%D0%BE%D0%BA%D0%B8 "Перевод строки");
- замена строчных и блочных [комментариев](https://ru.wikipedia.org/wiki/%D0%9A%D0%BE%D0%BC%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%80%D0%B8%D0%B8_\(%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5\) "Комментарии (программирование)") пустыми строками (с удалением окружающих пробелов и символов табуляции);
- вставка (включение) содержимого произвольного файла (`#include`);
- [макроподстановки](https://ru.wikipedia.org/wiki/%D0%9C%D0%B0%D0%BA%D1%80%D0%BE%D1%81 "Макрос") (`#define`);
- условная [компиляция](https://ru.wikipedia.org/wiki/%D0%9A%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%86%D0%B8%D1%8F_\(%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5\) "Компиляция (программирование)") (`#if`, `#ifdef`, `#elif`, `#else`, `#endif`);
- вывод сообщений (`#warning`, `#error`).

Условная компиляция позволяет выбрать код для компиляции в зависимости от:
- модели [процессора](https://ru.wikipedia.org/wiki/%D0%A6%D0%B5%D0%BD%D1%82%D1%80%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9_%D0%BF%D1%80%D0%BE%D1%86%D0%B5%D1%81%D1%81%D0%BE%D1%80 "Центральный процессор") (платформы);
- разрядности адресов;
- размерности типов;
- наличия/отсутствия поддержки расширений языка;
- наличия/отсутствия библиотек и/или функций;
- особенностей поведения конкретных функций;
- и другого.

Флаги при компиляции:
- `-Wall` - компиляция с предупреждениями
- `-std=<int>` - указание стандарта
- `-pedantic` - проверка стандарта и если не соблюдены условия, то будут предупреждения
- `-S` - формирование ассемблерного кода

Директивы препроцессора:
- #define: определяет макрос или препроцессорный идентификатор
    
- #undef: отменяет определение макроса или идентификатора
    
- #ifdef: проверяет, определен ли идентификатор
    
- #ifndef: проверяет неопределенности идентификатор
    
- #include: включает текст из файла
    
- #if: проверяет условие выражение (как условная конструкция if)
    
- #else: задает альтернативное условие для #if
    
- #endif: окончание условной директивы #if
    
- #elif: задает альтернативное условие для #if
    
- #line: меняет номер следующей ниже строки
    
- #error: формирует текст сообщения об ошибке трансляции
    
- #pragma: определяет действия, которые зависят от конкретной реализации компилятора
    
- #: пустая директива, по сути ничего не делает


Этапы работы препроцессора:
- [лексический анализ](https://ru.wikipedia.org/wiki/%D0%9B%D0%B5%D0%BA%D1%81%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D0%B9_%D0%B0%D0%BD%D0%B0%D0%BB%D0%B8%D0%B7 "Лексический анализ") кода C/C++ ([синтаксический анализ](https://ru.wikipedia.org/wiki/%D0%A1%D0%B8%D0%BD%D1%82%D0%B0%D0%BA%D1%81%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D0%B9_%D0%B0%D0%BD%D0%B0%D0%BB%D0%B8%D0%B7 "Синтаксический анализ") не выполняется);
- обработка [директив](https://ru.wikipedia.org/wiki/%D0%94%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%B8%D0%B2%D0%B0_\(%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5\) "Директива (программирование)");
- выполнение подстановок:
    - [диграфов](https://ru.wikipedia.org/wiki/%D0%94%D0%B8%D0%B3%D1%80%D0%B0%D1%84_\(%D1%8F%D0%B7%D1%8B%D0%BA%D0%B8_%D0%A1%D0%B8\) "Диграф (языки Си)") и [триграфов](https://ru.wikipedia.org/wiki/%D0%A2%D1%80%D0%B8%D0%B3%D1%80%D0%B0%D1%84_\(%D1%8F%D0%B7%D1%8B%D0%BA%D0%B8_%D0%A1%D0%B8\) "Триграф (языки Си)");
    - [комментариев](https://ru.wikipedia.org/wiki/%D0%9A%D0%BE%D0%BC%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%80%D0%B8%D0%B8_\(%D0%BF%D1%80%D0%BE%D0%B3%D1%80%D0%B0%D0%BC%D0%BC%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5\) "Комментарии (программирование)");
    - директив;
    - [лексем](https://ru.wikipedia.org/wiki/%D0%9B%D0%B5%D0%BA%D1%81%D0%B5%D0%BC%D0%B0_\(%D0%B8%D0%BD%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%82%D0%B8%D0%BA%D0%B0\) "Лексема (информатика)"), заданных директивами.

Компилятор - программа, переводящая написанный на языке программирования код в набор машинных кодов.
Компиляция - сборка программы, включающая:
https://ru.wikipedia.org/wiki/%D0%9A%D0%BE%D0%BC%D0%BF%D0%B8%D0%BB%D1%8F%D1%82%D0%BE%D1%80

Линтер - статический анализатор для языка программирования, который сообщает о подозрительных или непереносимых на другие платформы выражения.

1. Препроцессинг (код -> чистый Си код)
	- Удаляются комментарии
	- Включаются header-файлы (`#include`)
	- Раскрываются макросы (`#define`)
	- Условная компиляция (`#ifdef`)
2. Компиляция (Си код -> Ассемблер)
3. Ассемблирование (Ассемблер -> Объектный файл (машинный код))
	- преобразование мнемоник в машинный коды (например, `pushq %rbp` → `0x55`)
4. Линковка (объектные файлы -> исполняемые файлы)


ELF
+-------------------+
| ELF Header        |
+-------------------+
| .text (код)       | ← Машинные инструкции
+-------------------+
| .data (данные)    | ← Инициализированные переменные  
+-------------------+
| .rodata (константы)| ← "Hello World!"
+-------------------+
| .bss (нулевые)    | ← Неинициализированные данные
+-------------------+
| Символьная таблица | ← Имена функций, переменных
+-------------------+
| Релокации         | ← Адреса для исправления
+-------------------+


gdb https://rus-linux.net/nlib.php?name=/MyLDP/algol/gdb/otladka-s-gdb.html#SEC40

log
```
crushhh: ~/segfault_file
$ gdb segfault segv.log
GNU gdb (Ubuntu 15.0.50.20240403-0ubuntu1) 15.0.50.20240403-git
Copyright (C) 2024 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
Type "show copying" and "show warranty" for details.
This GDB was configured as "x86_64-linux-gnu".
Type "show configuration" for configuration details.
For bug reporting instructions, please see:
<https://www.gnu.org/software/gdb/bugs/>.
Find the GDB manual and other documentation resources online at:
    <http://www.gnu.org/software/gdb/documentation/>.

For help, type "help".
Type "apropos word" to search for commands related to "word"...
Reading symbols from segfault...
(No debugging symbols found in segfault)
[New LWP 3117052]
[Thread debugging using libthread_db enabled]
Using host libthread_db library "/lib/x86_64-linux-gnu/libthread_db.so.1".
Core was generated by `./segfault'.
Program terminated with signal SIGSEGV, Segmentation fault.
#0  0x00005ae4f833a13d in main ()
(gdb) bt
#0  0x00005ae4f833a13d in main ()
(gdb) frame 0x00005ae4f833a13d
No frame at level 0x00005ae4f833a13d.
(gdb) frame #0
Invalid character '#' in expression.
(gdb) frame 0
#0  0x00005ae4f833a13d in main ()
(gdb) list
warning: 1      ../sysdeps/unix/sysv/linux/dl-vdso-setup.c: Нет такого файла или каталога
(gdb) disassemble
Dump of assembler code for function main:
   0x00005ae4f833a129 <+0>:     endbr64
   0x00005ae4f833a12d <+4>:     push   %rbp
   0x00005ae4f833a12e <+5>:     mov    %rsp,%rbp
   0x00005ae4f833a131 <+8>:     movq   $0x0,-0x8(%rbp)
   0x00005ae4f833a139 <+16>:    mov    -0x8(%rbp),%rax
=> 0x00005ae4f833a13d <+20>:    movl   $0x2a,(%rax)
   0x00005ae4f833a143 <+26>:    mov    $0x0,%eax
   0x00005ae4f833a148 <+31>:    pop    %rbp
   0x00005ae4f833a149 <+32>:    ret
End of assembler dump.
(gdb) info registers
rax            0x0                 0
rbx            0x7ffc11a68028      140720604610600
rcx            0x5ae4f833cdf8      99939463187960
rdx            0x7ffc11a68038      140720604610616
rsi            0x7ffc11a68028      140720604610600
rdi            0x1                 1
rbp            0x7ffc11a67f00      0x7ffc11a67f00
rsp            0x7ffc11a67f00      0x7ffc11a67f00
r8             0x0                 0
r9             0x7e8b4f26f380      139136793506688
r10            0x7ffc11a67c20      140720604609568
r11            0x203               515
r12            0x1                 1
r13            0x0                 0
r14            0x5ae4f833cdf8      99939463187960
r15            0x7e8b4f2a2000      139136793714688
rip            0x5ae4f833a13d      0x5ae4f833a13d <main+20>
eflags         0x10246             [ PF ZF IF RF ]
cs             0x33                51
ss             0x2b                43
ds             0x0                 0
es             0x0                 0
fs             0x0                 0
gs             0x0                 0
fs_base        0x7e8b4f24c740      139136793364288
gs_base        0x0                 0
(gdb) disas /m main
Dump of assembler code for function main:
   0x00005ae4f833a129 <+0>:     endbr64
   0x00005ae4f833a12d <+4>:     push   %rbp
   0x00005ae4f833a12e <+5>:     mov    %rsp,%rbp
   0x00005ae4f833a131 <+8>:     movq   $0x0,-0x8(%rbp)
   0x00005ae4f833a139 <+16>:    mov    -0x8(%rbp),%rax
=> 0x00005ae4f833a13d <+20>:    movl   $0x2a,(%rax)
   0x00005ae4f833a143 <+26>:    mov    $0x0,%eax
   0x00005ae4f833a148 <+31>:    pop    %rbp
   0x00005ae4f833a149 <+32>:    ret
End of assembler dump.
(gdb) info proc mappings
Mapped address spaces:

          Start Addr           End Addr       Size     Offset objfile
      0x5ae4f8339000     0x5ae4f833a000     0x1000        0x0 /home/crushhh/segfault_file/segfault
      0x5ae4f833a000     0x5ae4f833b000     0x1000     0x1000 /home/crushhh/segfault_file/segfault
      0x5ae4f833b000     0x5ae4f833c000     0x1000     0x2000 /home/crushhh/segfault_file/segfault
      0x5ae4f833c000     0x5ae4f833d000     0x1000     0x2000 /home/crushhh/segfault_file/segfault
      0x5ae4f833d000     0x5ae4f833e000     0x1000     0x3000 /home/crushhh/segfault_file/segfault
      0x7e8b4f000000     0x7e8b4f028000    0x28000        0x0 /usr/lib/x86_64-linux-gnu/libc.so.6
      0x7e8b4f028000     0x7e8b4f1b0000   0x188000    0x28000 /usr/lib/x86_64-linux-gnu/libc.so.6
      0x7e8b4f1b0000     0x7e8b4f1ff000    0x4f000   0x1b0000 /usr/lib/x86_64-linux-gnu/libc.so.6
      0x7e8b4f1ff000     0x7e8b4f203000     0x4000   0x1fe000 /usr/lib/x86_64-linux-gnu/libc.so.6
      0x7e8b4f203000     0x7e8b4f205000     0x2000   0x202000 /usr/lib/x86_64-linux-gnu/libc.so.6
      0x7e8b4f26a000     0x7e8b4f26b000     0x1000        0x0 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
      0x7e8b4f26b000     0x7e8b4f296000    0x2b000     0x1000 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
      0x7e8b4f296000     0x7e8b4f2a0000     0xa000    0x2c000 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
      0x7e8b4f2a0000     0x7e8b4f2a2000     0x2000    0x36000 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
      0x7e8b4f2a2000     0x7e8b4f2a4000     0x2000    0x38000 /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2
(gdb) x/10i $pc
=> 0x5ae4f833a13d <main+20>:    movl   $0x2a,(%rax)
   0x5ae4f833a143 <main+26>:    mov    $0x0,%eax
   0x5ae4f833a148 <main+31>:    pop    %rbp
   0x5ae4f833a149 <main+32>:    ret
   0x5ae4f833a14a:      add    %al,(%rax)
   0x5ae4f833a14c <_fini>:      endbr64
   0x5ae4f833a150 <_fini+4>:    sub    $0x8,%rsp
   0x5ae4f833a154 <_fini+8>:    add    $0x8,%rsp
   0x5ae4f833a158 <_fini+12>:   ret
   0x5ae4f833a159:      add    %al,(%rax)
(gdb) info frame
Stack level 0, frame at 0x7ffc11a67f10:
 rip = 0x5ae4f833a13d in main; saved rip = 0x7e8b4f02a1ca
 Arglist at 0x7ffc11a67f00, args:
 Locals at 0x7ffc11a67f00, Previous frame's sp is 0x7ffc11a67f10
 Saved registers:
  rbp at 0x7ffc11a67f00, rip at 0x7ffc11a67f08
```


Раскрутка компилятора (bootstrapping) - метод создания транслятора для некоторого ЯП, при котором транслятор пишется на том же ЯП, для трансляции которого создается. Используется для переноса трансляторов на новые архитектуры. Пример: интерпретатор CPython, Java