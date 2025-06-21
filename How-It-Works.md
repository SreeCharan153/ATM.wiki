# ⚙️ How It Works

This document explains the inner workings of the **ATM Banking System**, how each feature flows, and how core functions interact with file storage.

---

## 🏦 Account Creation

- User enters:  
  → Holder Name  
  → 4-digit PIN (validated)  
  → 10-digit Mobile Number  
  → Email ID (validated with '@')

- System calls `self.ac()` to generate the next account number (`AC1001`, `AC1002`, etc.)  
- A new `.txt` file is created from `default.txt` as a base.
- Entered values are updated into specific lines (holder, pin, mobile, email).
- Entry is added to `Accounts List.txt` for tracking.

---

## 💰 Deposit

- User provides account number.
- PIN is validated using `check()`.
- Balance is fetched from line 5 (`BALANCE:<amount>`) of the respective account file.
- User enters amount.
  → Input is validated: must be positive, numeric.
- Balance is updated, file rewritten with new value.

---

## 💸 Withdraw

- Similar to deposit flow:
  → Account and PIN verification  
  → Current balance is fetched  
  → Amount is input and validated  
  → Withdrawal proceeds only if balance is sufficient  
- File is updated with reduced balance.

---

## 🔍 Balance Enquiry

- Account number and PIN are verified.
- Line 5 of the user’s `.txt` file is read and printed with formatting.

---

## 🔁 Update Mobile or Email

- User selects update option: 1 for mobile, 2 for email.
- Required old data is input for verification.
- Captcha is generated and must be solved within 3 attempts.
- If both checks pass, the file is updated with the new mobile/email.

---

## 🔐 PIN Verification – `check()`

- Triggered before every critical action.
- Reads line 2 of the file: `PIN:<xxxx>`
- Compares input PIN (int) to stored PIN (int).
- Allows 3 attempts, else returns False with error.

---

## 🤖 Captcha Verification – `captcha()`

- Random 6-character string of letters+digits.
- Case-sensitive.
- User must match it exactly.
- 3 tries max. Else, access is denied.

---

## 🔑 Password Check – `password_check()`

- Reads password from `Password.txt` (one-liner).
- Used for potential admin-level functions (e.g. account deletion, log access).
- Compares user input after stripping `\n` from file read.

---

## ⚙️ Core Logic Principle

The project follows a simple but strict rule:  
**Each account = one file**.  
Everything is file-driven — no databases, no external dependencies.

This keeps the system:
- 📂 Transparent
- 🧪 Easy to test
- 🛠️ Easy to debug

---

> Built with love, logic, and a whole lot of late-night refactoring.
