# C Language Interactive Coding Practice Log

Captured from the step-by-step C coding session (continued seamlessly from Claude chat into this workspace).

---

## Concepts Mastered So Far

### 1. Hello World & Program Structure
```c
#include <stdio.h>

int main()
{
    printf("Hello, World!");
    return 0;
}
```
- **`#include <stdio.h>`**: Preprocessor directive that runs *before* compilation—tells the compiler that functions like `printf` exist in the Standard Input/Output library so `printf` isn't a stranger to the compiler.
- **`int main()`**: Entry point of every C program. `int` means it returns a whole number to the operating system.
- **`{ ... }`**: Marks the start and end of `main()`'s body.
- **`printf("...");`**: Function call that prints a string literal; every statement ends with `;`.
- **`return 0;`**: Ends `main()` and signals success (`0` errors) to the OS.
- **Compile & Run (SciTE / terminal):** `gcc hello.c` then `./a.out`.

**Mistakes Caught & Fixed:**
- **C is case-sensitive:** Always lowercase `int`, `printf`, `return` (never `Int`, `Printf`, `Return`).
- **No semicolon after `main()`:** Writing `int main();` turns it into a declaration and disconnects the `{ }` body.

---

### 2. Variables & Printing Values (`%d`)
```c
#include <stdio.h>

int main()
{
    int marks = 10;
    printf("the number is %d", marks);
    return 0;
}
```
- **Variable:** A named box in memory (`int marks = 10;`).
- **`=` (Assignment):** Stores `10` into `marks` (unlike math "equals").
- **`%d` (Format Specifier):** Placeholder inside `"..."` for a whole number (`int`).

**Mistakes Caught & Fixed:**
- `printf("count");` prints the literal word `count`, **not** the number inside `count`.
- `printf("the number is %d,marks");` keeps `,marks` *inside* the quotes as plain text. The comma and variable must be **outside** the closing quote: `printf("the number is %d", marks);`.

---

### 3. Comparison & Increment Operators (`++`)
- **Comparison operators** (return True / False): `<`, `>`, `<=`, `>=`, `==` (*is equal to* — distinct from `=` assignment).
- **Increment shortcut:** `marks++;` is shorthand for `marks = marks + 1;`.
- **`\n`:** Prints a newline so the next output starts on a fresh line.

**Mistakes Caught & Fixed:**
- Always include `return 0;` at the end of `main()`.
- **Never write `marks = marks++;`:** Combining assignment `=` and `++` on the same variable in one statement causes **undefined behavior**. Write `marks++;` alone on its own line.

---

### 4. Arithmetic & Compound Assignment Operators

| Operator | Meaning | Example | What It Does |
| :--- | :--- | :--- | :--- |
| `+` | Addition | `marks + 5` | Adds `5` |
| `-` | Subtraction | `marks - 5` | Subtracts `5` |
| `*` | Multiplication | `marks * 5` | Multiplies by `5` |
| `/` | Division | `marks / 5` | Divides by `5` |
| `%` | Modulus (remainder) | `10 % 3` | Remainder after dividing (`1`) |

**Adding or subtracting any amount (not just `1`):**
- Long form: `marks = marks + 5;`
- Shortcut (compound assignment):
  - `marks += 5;` (add `5` and store back)
  - `marks -= 5;` (subtract `5` and store back)
  - `marks *= 5;` (multiply by `5` and store back)
  - `marks /= 5;` (divide by `5` and store back)

---

## Current Checkpoint (Where We Left Off)
- **Active Exercise:** Write one line of code that subtracts `3` from `marks` using the compound assignment shortcut (`-=`).
- **Next Lesson After This:** `for` loop (`for(count = 0; count < 5; count++)`) and tracing it line by line.
