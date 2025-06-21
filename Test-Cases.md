# 🧪 Test Cases

Here’s a collection of manual test cases run against the ATM Banking System.

Each case checks if the expected flow, validation, or error handling works as intended.

---

## ✅ Account Creation

| Input                       | Expected Output                          |
|----------------------------|------------------------------------------|
| Valid 4-digit PIN, 10-digit mobile, valid email | Account created successfully |
| PIN = "123", "abcd"        | Rejected – KeyError: PIN must be 4 digits |
| Mobile = "123456"          | Rejected – KeyError: Invalid mobile number |
| Email = "chief.com"        | Rejected – KeyError: Invalid email ID |
| Duplicate holder name      | Rejected – FileExistsError |

---

## 💰 Deposit

| Input                    | Expected Output                         |
|-------------------------|-----------------------------------------|
| Valid account + PIN + ₹1000 | Balance increases by ₹1000              |
| Amount = 0 or negative   | Rejected – ValueError raised           |
| Invalid account number   | Rejected – "HOLDER NOT FOUND" message  |
| Wrong PIN (3 times)      | Rejected – "WRONG PASSWORD"            |

---

## 💸 Withdraw

| Input                    | Expected Output                         |
|-------------------------|-----------------------------------------|
| Valid acc + PIN + ₹500  | Balance reduces by ₹500 if sufficient  |
| Amount > balance         | Rejected – "Insufficient Balance"       |
| Amount = -100, 0         | Rejected – "Amount must be greater than zero" |
| Wrong PIN (3 tries)      | Access denied                          |

---

## 🔍 Enquiry

| Input                    | Expected Output                         |
|-------------------------|-----------------------------------------|
| Valid acc + PIN         | Displays current balance                |
| Wrong PIN               | Rejected – "WRONG PASSWORD"             |
| Invalid acc number      | Rejected – "HOLDER NOT FOUND"           |

---

## 🔁 Mobile / Email Update

| Input                                 | Expected Output                             |
|--------------------------------------|---------------------------------------------|
| Correct old info + captcha passed    | Info updated in file                        |
| Wrong old mobile/email               | Rejected – "ACCESS DENIED"                  |
| New info same as old                 | Rejected – ValueError                       |
| 3x wrong CAPTCHA                     | Rejected – "CAPTCHA FAILED"                 |

---

## 🤖 Captcha System

| Input                             | Expected Output          |
|----------------------------------|--------------------------|
| Matching captcha (case-sensitive)| ✅ Returns `True`         |
| Wrong captcha once/twice         | Retry allowed            |
| 3x wrong captcha                 | ❌ Returns `False`        |

---

## 🔐 Admin Password Check

| Input              | Expected Output          |
|-------------------|--------------------------|
| Matches file       | ✅ Returns `True`         |
| Mismatch (typo)    | ❌ Returns `False`        |
| Extra newline in file | Handled via `.strip()` ✅ |

---

## 🧪 Edge & UX Behavior

- All input fields strip spaces automatically
- Errors are shown cleanly using `try/except`
- System never crashes on bad input – always responds

---

> These tests were performed manually during late-night sessions powered by music and caffeine ☕🎶  
> If you know, you know.

