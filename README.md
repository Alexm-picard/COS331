# COS 331 Homework

C homework for COS 331, built up over seven assignments (`HW_1.c` to `HW_7.c`). The programs simulate a simple machine: they load programs written as 6-character instructions from text files into memory and run them (opcodes 0 to 35, and 99 to end a program).

From `HW_5.c` on, each loaded program gets a process control block (PCB) in a circular doubly linked list, and `HW_7.c` switches between programs every 5 instructions.

## Run

Build with a C compiler and pass one or more program files:

```bash
gcc HW_7.c -o hw7
./hw7 program1 program2
```

`program1`, `program2`, `project1Program`, `test` and `testProcess` are sample programs. `Homework4_1.txt` and `Homework4_2.txt` are example programs with comments.
