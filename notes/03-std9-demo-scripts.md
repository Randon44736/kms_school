# Std 9 Demo Scripts (Easy + Hard + Backups)

Source: `books/Std-9 Computer Studies EnglishMedium.pdf`

---

## Option 1 (EASY, Late-Syllabus): Ch. 11 — *Introduction to Computer Security* (pp. 170–173)

**Why choose this:** Very last chapter in Std 9 (almost certainly uncovered), zero coding syntax risk, and high student engagement.

### Board Layout
- **Left Side:** Title + **Weak vs. Strong Password** (`"panda123"` vs `"P@ndas$5Rocks"`)
- **Right Side:** **5 Cyber Safety Traps** (`1. OTP/2FA`, `2. Public Wi-Fi`, `3. .apk Apps`, `4. App Permissions`, `5. Cyberbullying`)

### Minute-by-Minute Script (30 Minutes)
- **0:00–0:04 | Hook (House Lock vs. Digital Lock):**
  - *Say:* "Raise your hand: when your family goes out, do you leave the house door unlocked? Why not? Today, your Aadhaar card, school records, photos, and UPI money live inside phones and computers. Protecting them is called **Computer Security / Cybersecurity**."
- **0:04–0:13 | Password Challenge (Table 11.2, p. 173):**
  - Write `"panda123"` (Weak) vs `"P@ndas$5Rocks"` (Strong) on the board.
  - *Explain:* Hackers guess names, birthdays, and `123` in seconds. Strong passwords mix **4 things**: Uppercase + Lowercase + Numbers + Symbols.
  - *Micro-Task (30 sec):* "In your rough notebook, invent ONE strong dummy password (never write your real one!)." Walk down the aisle and check 2–3 notebooks.
- **0:13–0:24 | "Safe or Trap?" Real-World Game (Table 11.2):**
  - Ask with raised hands only:
    1. **OTP / 2FA:** Someone calls saying *"You won ₹50,000, tell me your 6-digit OTP."* -> **TRAP!** Never share OTP; enable **2FA (Two-Factor Authentication)**.
    2. **Public Wi-Fi:** Using free railway station Wi-Fi for banking/UPI -> **TRAP!** Use trusted Wi-Fi and check **HTTPS**.
    3. **Unknown `.apk` & Permissions:** Installing a paid game's `.apk` sent on WhatsApp, or a Flashlight app asking for **Contacts** permission -> **TRAP!** Only use Play Store / App Store.
    4. **Cyberbullying:** Someone sends mean messages online -> **Don't reply/react; take a screenshot and report to parents or teachers.**
- **0:24–0:30 | Rapid-Fire Recap (Call Backbenchers):**
  1. *Name the 4 ingredients of a strong password.* -> Uppercase, Lowercase, Numbers, Symbols.
  2. *What does 2FA stand for?* -> Two-Factor Authentication.
  3. *Should you install `.apk` files from unknown links?* -> No, official stores only.

### Tricky Question Defense
- *Q: "Is fingerprint lock enough?"*
- *A:* "Fingerprint protects your phone if someone holds it, but hackers attack accounts online—that's why strong passwords and 2FA are still essential."

---

## Option 2 (HARD Made Easy): Ch. 2 — *Data Representations (Binary & Storage)* (pp. 22–25)

**Why choose this:** Students find Decimal-to-Binary scary; teaching the book's "Binary Coin" trick makes it feel like a game and showcases technical mastery.

### Board Layout
- **Left Side:** **Binary Coins Table** (`8 | 4 | 2 | 1`) + `13` -> `1101`
- **Right Side:** **Practice** (`10` -> `1010`, `7` -> `0111`) + **RAM (Study Desk) vs. SSD (Bookshelf)**

### Minute-by-Minute Script (30 Minutes)
- **0:00–0:04 | Hook (Light Switch = `0` and `1`):**
  - Point to the classroom light switch.
  - *Say:* "A computer runs on electricity—and electricity only has two states: **ON (`1`)** and **OFF (`0`)**. Every photo, song, and number inside a computer is made of `0`s and `1`s. One single `0` or `1` is a **Bit**, and 8 bits make 1 **Byte**."
- **0:04–0:15 | The "Binary Coin" Method (Book pp. 22–23):**
  - Draw:
    ```text
    Place Value :  |  8  |  4  |  2  |  1  |
    Binary Digit:  |  1  |  1  |  0  |  1  |
    ```
  - *Say:* "Imagine you only have **4 special coins**: ₹8, ₹4, ₹2, and ₹1. Let's make **₹13**:"
    - Can we use ₹8? **Yes** (`1`). Remaining: $13 - 8 = 5$.
    - Can we use ₹4? **Yes** (`1`). Remaining: $5 - 4 = 1$.
    - Can we use ₹2? **No, too big** (`0`).
    - Can we use ₹1? **Yes** (`1`). Remaining: $1 - 1 = 0$.
  - Result: $13_{10} = 1101_2$ ($8 + 4 + 0 + 1 = 13$).
- **0:15–0:21 | Micro-Task (30 Seconds):**
  - "Using the `8 | 4 | 2 | 1` coins, convert **`10`** and **`7`** into Binary in your notebook. Hands up when done!"
  - Check 2 notebooks down the aisle, then ask a backbencher (`10` = `1010`, `7` = `0111`).
- **0:21–0:27 | RAM vs. Secondary Storage (Table 2.2, p. 25):**
  - **RAM (Primary Storage)** = **Study Desk** (fast, holds what you're using right now; cleared when power goes off = volatile).
  - **SSD / Hard Drive (Secondary Storage)** = **Bookshelf / Cupboard** (permanent storage even when power is off).
- **0:27–0:30 | Rapid-Fire Recap:**
  1. *How many bits in 1 Byte?* -> 8 bits.
  2. *What is `1010` in decimal?* -> $8 + 2 = 10$.
  3. *Which memory clears when power turns off—RAM or SSD?* -> RAM.

### Tricky Question Defense
- *Q: "What if the number is bigger than 15, like 25?"*
- *A:* "Just keep doubling to the left: `16`, `32`, `64`, `128`—exact same coin game!"

---

## Quick Backups for Std 9
- **Ch. 10 — *Enhancing Presentation* (pp. 152–153):** **Slide Transition** = *turning the entire page of a book* vs. **Custom Animation** = *how individual text/photos enter onto the stage*.
- **Ch. 1 — *Introduction to Computer* (pp. 1–5):** **Hardware** (touchable parts) vs. **Software** (programs) vs. **Firmware** (embedded in hardware like BIOS/washing machine/router), plus **TIFRAC** (India's first domestic computer at TIFR, 1960).
