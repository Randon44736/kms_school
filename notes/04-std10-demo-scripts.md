# Std 10 Demo Scripts (Easy + Hard + Backups)

Source: `books/Std-10_ComputerStudies_EnglishMedium.pdf`

---

## Option 1 (EASY, Late-Syllabus): Ch. 15 — *Arrays* (pp. 284–285)

**Why choose this:** Usually uncovered by December, requires only 1 box diagram + 2 lines of code, and is impossible to mess up on the board.

### Board Layout
- **Left Side:** Problem (`marks0..marks59`) -> Syntax (`int marks[5] = {60, 65, 70, 75, 80};`)
- **Right Side:** 5-Box Memory Diagram (`[60][65][70][75][80]` labeled `marks[0]`..`marks[4]`)

### Minute-by-Minute Script (30 Minutes)
- **0:00–0:05 | Hook (The 60-Student Problem, p. 284):**
  - *Say:* "To store 1 student's marks in C, we write `int marks;`. What if the Principal asks us to store marks of **all 60 students** in this class? Should we type `int marks0, marks1, marks2... marks59;`? No! C gives us an **Array**—one single name holding a row of values of the **same data type**."
- **0:05–0:13 | Real-World Analogies:**
  - **Train Coaches:** A normal `int` variable is **1 single seat**. An array is a **train**—one name (`marks`), with numbered compartments side by side in memory.
  - **Indian Apartment Building (Why Index Starts at `0`):** "What is the bottom floor called in India? **Ground Floor (`0`)**, then `1`, `2`, `3`. In C, array box numbers (**index / subscript**) always start at **`0`**, never `1`."
- **0:13–0:21 | Board Code + Box Diagram (p. 285):**
  - Write declaration syntax: `datatype arrayname[size];` -> `int marks[60];`
  - Write initialization: `int marks[5] = {60, 65, 70, 75, 80};`
  - Draw 5 joined boxes:
    ```text
    +----+----+----+----+----+
    | 60 | 65 | 70 | 75 | 80 |
    +----+----+----+----+----+
    marks[0] [1]  [2]  [3]  [4]
    ```
  - Highlight: `marks[0]` is `60`, `marks[2]` is `70`, last index is **`4`** (`size - 1`). Also show `float percentages[20];` and `char strings[20];`.
- **0:21–0:26 | Micro-Task (Activity):**
  - Name 4 front-bench students `bench[0]`..`bench[3]`.
  - Ask a backbencher: *"For `int roll[10];`, what is the first index and the last index?"* (`0` and `9`!)
  - Notebook task (30 sec): *"Write 1 C line to declare an array for weights (`float`) of 25 students."* -> `float weight[25];`
- **0:26–0:30 | Rapid-Fire Recap:**
  1. *Can one `int` array hold both `"Rahul"` and `85`?* -> No, same data type only.
  2. *What is the index of the 1st element?* -> `0`.
  3. *In `int a[5] = {10, 20, 30, 40, 50};`, what is `a[3]`?* -> `40`.

### Tricky Question Defense
- *Q: "Why is `[2]` called a subscript?"*
- *A:* "In math we write $a_0, a_1, a_2$ below the line (sub-script). Keyboards use square brackets `a[2]` instead."

---

## Option 2 (HARD Made Easy): Ch. 14 — *Loop Control Structures (`for` loop)* (pp. 270–271)

**Why choose this:** Loops are the #1 tough C topic in late Std 10—teaching it with a dry-run trace table impresses observers.

### Board Layout
- **Left Side:** 3 Parts of `for` Loop + Example 14.1 (`count = 0; count < 5; count++`)
- **Right Side:** Step-by-Step Dry-Run Table (`count=0` to `5`) + Output (`* * * * *`)

### Minute-by-Minute Script (30 Minutes)
- **0:00–0:05 | Hook (Why Loops?):**
  - *Say:* "If I want to print `*` 5 times, I can copy-paste `printf("* ");` 5 times. What if I want to print your school name **1,000 times**? That's why we use a **Loop**—to repeat instructions until a condition becomes false."
- **0:05–0:11 | Real-World Analogy (Running 5 Laps on the School Ground):**
  1. **Start (`count = 0`):** Stand at the start line (0 laps done).
  2. **Condition (`count < 5`):** Check *"Are 5 laps finished?"* If True, run 1 lap.
  3. **Step (`count++`):** Add `+1` after finishing each lap.
- **0:11–0:21 | Board Code + Dry-Run Table (Example 14.1, pp. 270–271):**
  - Write on Left:
    ```c
    int count;
    for(count = 0; count < 5; count++)
    {
        printf("* ");
    }
    ```
  - Trace on Right (ask students *"True or False?"* for each row):
    ```text
    count = 0  |  0 < 5 (True)   |  prints: *
    count = 1  |  1 < 5 (True)   |  prints: *
    count = 2  |  2 < 5 (True)   |  prints: *
    count = 3  |  3 < 5 (True)   |  prints: *
    count = 4  |  4 < 5 (True)   |  prints: *
    count = 5  |  5 < 5 (False)  |  STOP! Exit loop
    ```
    Output: **`* * * * *`**
- **0:21–0:26 | Entry vs. Exit-Controlled Loop (p. 270):**
  - **Entry-Controlled (`for`, `while`):** **Movie Theatre**—ticket checked *before* entering (runs **0 times** if false).
  - **Exit-Controlled (`do...while`):** **Restaurant**—eat *first*, pay *after* (runs **at least 1 time**).
- **0:26–0:30 | Micro-Task + Recap:**
  - *"If I change `count < 5` to `count < 3`, how many stars print?"* (`3` stars).
  - *Which part of `for(exp1; exp2; exp3)` runs only once?* (`exp1`).

### Tricky Question Defense
- *Q: "What if we forget `count++`?"*
- *A:* "`count` stays `0` forever, `0 < 5` stays True forever, and the loop never stops—that's an **Infinite Loop**."

---

## Quick Backups for Std 10
- **Ch. 1 — *Introduction to HTML* (pp. 1–6):** Split board: `p1.html` Rainbow code (`<html>`, `<head>`, `<title>`, `<body>`, `<h1>`, `<p>`) on left, drawn Firefox window on right; `<h1>` (largest) to `<h6>` (smallest).
- **Ch. 9 — *Problem and Problem Solving* (pp. 175–176):** Odd/Even check using Pseudo code & Flowchart symbols (Oval = Start/End, Parallelogram = Input/Output).
- **Ch. 16 — *Function* (pp. 296–297):** **Library functions** (`printf()`, `pow(8, 2)` from `<math.h>`) vs. **User-defined functions** (`main()` delegating tasks to `function1()`, `function2()`, like a Principal delegating to subject teachers).
