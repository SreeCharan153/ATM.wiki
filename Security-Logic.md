# 🔐 Security Logic

Security is a **core pillar** of this ATM system. Every sensitive action is gated with multiple layers of validation, from PINs to CAPTCHAs to admin passwords.

This file documents all the protections built into the system.

---

## 🔢 PIN Verification (`check()` function)

- Every user action (deposit, withdraw, enquiry, update) begins with a PIN check.
- The PIN is stored on **line 2** of each account file: `PIN:1234`
- PINs must be 4-digit integers.
- System allows **3 attempts**:
  → On success: action continues  
  → On failure: access denied, function returns `False`

### ✋ Handles:
- Invalid inputs (non-numeric, short pins) using `try/except`
- Repeated failures → no access granted

---

## 🤖 Captcha Verification (`captcha()` function)

- A 6-character random string is generated from:
  → `ascii_letters + digits` (uppercase, lowercase, 0–9)
- Captcha is **case-sensitive**
- User has **3 attempts** to match it exactly

### ✅ Used Before:
- Updating mobile number
- Updating email
- Any operation where identity reconfirmation is needed

---

## 🔐 Admin Password Check (`password_check()`)

- Stored in `Password.txt` as a single line.
- Checked before allowing **admin-only actions** like:
  - Future account deletion
  - Logs/audit trail
- Compared securely using `strip()` to handle `\n` issues

```python
with open('Password.txt') as f:
    password = f.read().strip()
return pw == password
