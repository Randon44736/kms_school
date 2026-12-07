# C Language Code Basics for School Teaching (GSEB Std 10)

> **Syllabus Note:** In the GSEB textbooks, **C Language is taught in Std 10 (Ch. 10–16)** and **Std 11 (Ch. 6–10)**. Std 9 does **not** include C Language.

In the Std 10 textbook, programs are typed in the **SciTE** editor (on Ubuntu Linux) and compiled using `gcc` (`./a.out`).

---

## 1. The 5-Line Skeleton of Every C Program (Ch. 10, pp. 193–195)

Memorize this template—every Std 10 C program uses `int main()` and `return 0;` (avoid `void main()`):

```c
#include<stdio.h>
int main()
{
    printf("Welcome to C!");
    return 0;
}
```

### Real-World Explanation for Each Line
- **`#include<stdio.h>`** -> Like bringing your **school toolbox** into class. Without it, C doesn't know commands like `printf` and `scanf`.
- **`int main()`** -> The **Main Entrance Door**. Execution always starts here.
- **`{ ... }`** -> The **walls of the room**. Everything inside belongs to `main()`.
- **`;` (semicolon)** -> Like a **full stop (`.`)** in English. Missing it gives a compile error.
- **`return 0;`** -> Tells the computer: *"Program finished cleanly with 0 errors."*
- **Compiler (`gcc`)** -> Like a **Gujarati-to-Hindi translator** (textbook p. 192). Computers only understand `0` and `1`, so the compiler translates C code into machine `0`s and `1`s.

---

## 2. Variables & 3 Basic Data Types (Ch. 11, p. 216)

A **variable** is a **labeled storage box** in memory. The data type tells C what kind of value the box can hold:

| Data Type | Meaning | Real-World Example | C Code Example | Format Specifier |
| :--- | :--- | :--- | :--- | :--- |
| **`int`** | Whole numbers (no decimal) | Roll number, age, marks | `int marks = 85;` | `%d` |
| **`float`** | Decimal numbers | Price (`99.50`), percentage | `float price = 99.50;` | `%f` |
| **`char`** | Single letter/symbol | Grade (`'A'`), `'Y'`/`'N'` | `char grade = 'A';` | `%c` |

---

## 3. Input & Output: `printf()` and `scanf()` (Ch. 10 & 12)

- **`printf("...");`** -> **Speaker / Screen** (prints output to the user).
- **`scanf("%d", &marks);`** -> **Microphone / Keyboard** (takes input from the user and stores it in `marks`; `&` means *"at the memory address of `marks`"*).

---

## 4. Complete 9-Line Demo Program (Textbook Example 13.1, p. 256)

Combines variables, `printf`, `scanf`, and `if`:

```c
#include<stdio.h>
int main()
{
    int marks;
    printf("Enter your marks: ");
    scanf("%d", &marks);
    if(marks > 80)
        printf("Congratulations...\n");
    printf("Have a Nice Time...\n");
    return 0;
}
```

### Dry Run on the Board
- **If user types `85`:** `85 > 80` is **True** -> prints `Congratulations...` AND `Have a Nice Time...`.
- **If user types `50`:** `50 > 80` is **False** -> skips `Congratulations...`, prints only `Have a Nice Time...`.

---

## 5. Quick Reference: Key C Building Blocks (Ch. 13–15)

- **Decision (`if` / `if-else`, Ch. 13):** Like a **Traffic Signal** or checking exam pass/fail.
- **Loop (`for`, Ch. 14):** Like **running 5 laps around a ground** (Start, Check condition, Increment).
- **Array (`int marks[5]`, Ch. 15):** Like **train coaches** or **apartment floors starting at Ground Floor `0`**.
