# 🗂️ Project Structure

Here’s a breakdown of all the core files and what they do in the ATM Banking System:

---

## 📁 Core Files

| File Name             | Purpose |
|----------------------|---------|
| `ATM.py`             | Contains the complete ATM class with all operations: create, deposit, withdraw, update, etc. |
| `Accounts List.txt`  | Stores all created account references as `HolderName:AccountNumber`. Used for generating new account numbers. |
| `default.txt`        | Acts as the template structure for new account files. |
| `Password.txt`       | Stores the admin password for secured actions like future delete or audit ops. |
| `ACXXXX.txt`         | A separate file for each account storing personal info and balance (e.g., `AC1001.txt`). |
| `GUI.py` *(optional)*| Reserved for future GUI implementation — not part of current terminal version. |

---

## 📄 Sample Structure of an Account File

Each `ACXXXX.txt` file holds the account info in a fixed layout:

```txt
ACCOUNT HOLDER: Chief
PIN: 1234
MOBILE NO: 9876543210
EMAIL ID: chief@example.com
BALANCE: 5000
