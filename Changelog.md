# ClickScript Changelog

© 2026 josiahbetzdixon665-eng. All Rights Reserved.

---

## v1 *(December 9, 2026)*

### What's New
* **Added `let` (Variables):** Assigns an **ID** (variable name) to any non-negative integer.
* **Added `write` (Output):** Outputs the value of any **known** variable to the **terminal**.

### Example Code
```text
Line 1: let number = 1;
Line 2: write number;
```
### Expected Output
```text
1
```

> **Note:** This is an early release of ClickScript. Version 1 only supports integer variable assignment and variable output.

## v2 *(December 11, 2026)*

### What's New
* **Added 'cls' (Command):** Clears screen. Needs a semicolon at the end to function.
* **Added 'check' (Output):** Checks to make sure a conditional is **True** or **False**
* **Added conditional statements:** !=, ==, >, >=, <, <=.
* **Added arithmetic:** Handles math using PEMAS, can also handle parathesis.
* **Added Boolean:** **True** and **False**

### Example Code
```text
> let x = 1;
> let y = 2;
> let z = y > x;
> check z;
True
> write x;
1
> let a = 3 + x;
> check z > a;
False
>
```
