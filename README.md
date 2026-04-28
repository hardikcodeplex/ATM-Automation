# 🏦 ATM Simulation System (Python)

This project is a simple **ATM (Automated Teller Machine) simulation** built using Python. It demonstrates basic banking operations using **Object-Oriented Programming (OOP)** concepts.

---

## 📌 Features

* ✅ Account creation with user details
* 💰 Deposit money
* 💸 Withdraw money (with balance check)
* 📊 Display current balance
* 🧾 Mini statement with transaction history
* 🕒 Timestamp for each transaction

---

## 🛠️ Technologies Used

* Python 3
* Built-in `datetime` module

---

## 🚀 How It Works

1. User enters:

   * First name & last name
   * Account ID
   * Account type
   * PIN
   * Initial deposit

2. The system creates an account and logs the first transaction.

3. A menu-driven interface allows users to:

   * Check balance
   * Deposit money
   * Withdraw money
   * View mini statement
   * Exit

---

## 📂 Project Structure

```
ATM_Project/
│── atm.py
│── README.md
```

---

## ▶️ How to Run

1. Make sure Python is installed
2. Clone this repository:

```bash
git clone https://github.com/your-username/atm-simulation.git
```

3. Navigate to the project folder:

```bash
cd atm-simulation
```

4. Run the program:

```bash
python atm.py
```

---

## 🧠 Concepts Used

* Classes & Objects
* Encapsulation
* Lists & Dictionaries
* User Input Handling
* Loop-based Menu System

---

## ⚠️ Known Issue

⚠️ Constructor method is incorrectly written as `_init_` instead of `__init__`.
Fix it like this:

```python
def __init__(self, first_name, last_name, account_id, account_type, pin, balance):
```

---

## 🔮 Future Improvements

* Add PIN authentication before transactions
* Support multiple user accounts
* Store data using files or a database
* Add GUI using Tkinter or PyQt
* Improve error handling

---

## 🤝 Contributing

Feel free to fork this repository and submit pull requests to improve the project.

---

## 📄 License

This project is open-source and available under the MIT License.

---

## 🙌 Acknowledgment

This project is built for learning purposes to understand how real-world ATM systems can be modeled in Python.

---
