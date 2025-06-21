# 🛠️ Project Roadmap

The **ATM Banking System** began as a Micro Project,  
but it's growing into a feature-rich **Mini Project** with practical logic, secure flows, and long-term expansion potential.

This roadmap tracks the journey, highlights progress, and outlines future milestones.

---

## ✅ Completed Milestones

- [x] Account creation with holder info, PIN, mobile, and email
- [x] Auto account number generation from `Accounts List.txt`
- [x] Deposit & Withdraw logic with file-based balance update
- [x] Balance enquiry with PIN check
- [x] Mobile number and email update (old value + captcha check)
- [x] Captcha system (random, case-sensitive, 3 attempts)
- [x] PIN verification with 3 attempts and exception handling
- [x] Admin password check (using `Password.txt`)
- [x] Input validations: PIN, mobile, email formatting
- [x] Project documented with full GitHub Wiki

---

## 🔜 In Progress / Planned

- [ ] `change_pin()` — secure PIN update with old PIN and captcha
- [ ] `transfer()` — transfer money between two valid accounts
- [ ] `transaction_log()` — maintain logs like `ACXXXX_log.txt` for each user
- [ ] Mini statement — display last 5 transactions with timestamps
- [ ] Admin-only account deletion (with password + captcha)
- [ ] CLI main menu loop for cleaner UX
- [ ] GUI version using `Tkinter` (experimental)

---

## 🔄 Refactoring Goals

- [ ] Break down large functions into smaller, reusable components
- [ ] Add input sanitization helper methods
- [ ] Create `file_utils.py` to manage read/write ops
- [ ] Implement consistent error handling and custom exceptions
- [ ] Create `error_log.txt` to track all exceptions during runtime

---

## 🧠 Long-Term Vision

- Start simple with a file-based backend to build logic muscle
- Upgrade to a **database** system (like SQLite or PostgreSQL) for better data handling
- Add **security enhancements**:
  - PIN encryption using `hashlib` or `bcrypt`
  - Masking sensitive inputs during entry
  - File permission restrictions on `.txt` data
- Keep all logic **handwritten by developers** — no code generators
- Use this project as a **personal backend sandbox** to explore real-world system design
- Make it a **portfolio-grade, recruiter-ready** project

---

> This isn’t just a student build —  
> It’s a full-stack thought process in motion.

📅 **Current Phase**: Refactoring & Feature Expansion  
🕒 **Last Updated**: *2025-06-21, 3:15 AM*  
🎶 **Background Music**: *Poyiraa Mama – Kuberaa*

---

*— By Chief & Jaga (and Friday, silently watching)*
