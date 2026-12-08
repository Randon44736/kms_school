# Demo Prep Additions (From Claude Review & Rehearsal)

Additional rehearsal tips, chapter nuances, and repository improvements gathered from the Claude review session.

---

## 1. The 5-Step Rehearsal Formula (Anchor Method)
For every chapter you teach, drill these 5 things before walking into class:
1. **1-Sentence Anchor ("Why")** — the core idea in plain language.
2. **Core Facts Drilled Cold** — memorized as a family/pattern, not word-for-word definitions.
3. **Hands-On Practice** — software clicks twice (for Writer/Calc/HTML) or hand-drawn board diagram/trace table.
4. **Tech-Fail Fallback Decided in Advance** — board-only / chart-paper backup if projector or PC fails.
5. **Opening Hook & Closing Recap Line Rehearsed Out Loud** — under 30 seconds.

---

## 2. Std 9 Additions

### Ch. 11: Computer Security (Easy / Board-Only)
- **Anchor Line:** *"We store valuable digital stuff (passwords, photos, bank details), and some people try to misuse it—security is how we stop them."*
- **5 Malware Types as a Family (easy mental shapes):**
  - **Virus** -> needs a host file to spread (like a cold needs a person).
  - **Worm** -> spreads on its own, no host needed.
  - **Trojan** -> disguise—looks helpful, isn't.
  - **Ransomware** -> locks your files, demands money.
  - **Spyware / Adware** -> the quiet watcher vs. the noisy pop-up one.
- **One Password Pair to Lock In:** `P@ndas$5Rocks` (strong) vs. `panda123` (weak).
- **Hook:** *"How many of you have a password on your phone? Would you tell it to a stranger?"*

### Ch. 8: Mail Merge in LibreOffice Writer (Alternative Hard Software Demo)
- **Anchor Line:** *"Instead of typing the same invitation 5 times and editing each name by hand, Mail Merge does it automatically."*
- **3 Building Blocks (in order):**
  1. **Main Document** -> the template (same for everyone, e.g., invitation letter).
  2. **Data Source** -> the list of names/addresses (different for everyone).
  3. **Merge Fields** -> the placeholders connecting the two.
- **Pre-Demo Practice:** Click through `Tools -> Mail Merge Wizard` in LibreOffice Writer **at least twice** with 2–3 sample names so Step 3 ("Select Address List -> Create") feels automatic.
- **Fallback if Projector Fails:** Draw the 5-step wizard flow and 3 building blocks on the board/chart paper, focusing on the concepts.
- **Transition Line:** *"If I want 30 names on 30 certificates, would I type each one by hand?"*

---

## 3. Std 10 Additions

### Ch. 15: Arrays (Easy / Board-Only)
- **Anchor Line:** *"Instead of 60 separate variables for 60 students' marks, one array gives you 60 boxes under one name."*
- **3 Concrete Declarations Ready on Board:**
  ```c
  int marks[60];
  char strings[20];
  float percentages[20];
  ```
- **Drill Zero-Indexing:** In `int marks[5] = {60, 65, 70, 75, 80};`, `marks[0]` is `60` and `marks[4]` is `80`.
- **Prep:** Pick 4–5 sample names/positions in advance for the "human array" activity.

### Ch. 14: `for` Loop (Hard / Board-Only + Trace)
- **Anchor Line:** *"Instead of writing 100 separate `printf` statements, a loop repeats automatically."*
- **5-Step Mental Model (Recite from memory):**
  1. Evaluate `expression1` (runs once).
  2. Evaluate `expression2` (condition—if false, stop).
  3. If true, run the statement block.
  4. Evaluate `expression3` (the step).
  5. Go back to step 2.
- **Nested Loop Scope Decision:** Decide *before* class whether to tease the number-triangle output (`1 / 1 2 / 1 2 3 / 1 2 3 4`) as *"next class"* or attempt full nested code—do not decide mid-lecture.
- **Recap Line:** *"A `for` loop has three parts—start, condition, step—and repeats until the condition goes false."*

---

## 4. Repo Gaps Tracked from Claude Review
- [x] Document expected files in `books/README.md`
- [x] Track C practice progress and ongoing checkpoint in `notes/06-c-coding-practice-log.md`
- [x] Capture timing segments & no-projector fallbacks in demo prep notes
- [ ] Add Principal / Management Interview Q&A in `notes/05-ongoing-future-notes.md`
- [ ] Add short personal-use license note if sharing publicly later
