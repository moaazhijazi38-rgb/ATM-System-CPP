# 🏧 ATM System (C++)

A console-based **ATM Simulation System** built in C++ that allows bank clients to securely log in and perform everyday banking transactions. The system uses a flat-file database (`MyFile.text`) designed to be shared seamlessly with a companion Bank Management System.

---

## ✨ Features

* **Client Authentication:** Secure login using **Account Number** and **PIN Code** validated against stored client records.
* **Quick Withdraw:** Fast cash withdrawal with preset amounts (`20`, `50`, `100`, `200`, `400`, `600`, `800`, `1000`), confirmation prompt, and real-time balance verification.
* **Normal Withdraw:** Custom withdrawal amounts restricted to **multiples of 5**, with strict input validation (`cin.fail()` handling) and overdraft prevention.
* **Deposit:** Add positive amounts to the account balance with immediate persistence to the data file.
* **Check Balance:** View the current available account balance at any time.
* **Session Management:** Clean logout functionality that returns directly to the login screen for the next client.

---

## 🗂️ Data Storage Format

Client records are stored in a flat text file named `MyFile.text` in the project directory, using `#//#` as a field delimiter:

```text
AccountNumber#//#PinCode#//#ClientName#//#Phone#//#AccountBalance
