# 🏧 ATM System (C++)

A console-based **ATM Simulation System** built in C++ that allows bank clients to securely log in and perform everyday banking transactions. The system uses a flat-file database (`MyFile.text`) designed to be shared seamlessly with a companion Bank Management System.

## ✨ Features

* **Client Authentication:** Secure login using **Account Number** and **PIN Code** validated against stored client records.
* **Quick Withdraw:** Fast cash withdrawal with preset amounts (`20`, `50`, `100`, `200`, `400`, `600`, `800`, `1000`), confirmation prompt, and real-time balance verification.
* **Normal Withdraw:** Custom withdrawal amounts restricted to **multiples of 5**, with strict input validation (`cin.fail()` handling) and overdraft prevention.
* **Deposit:** Add positive amounts to the account balance with immediate persistence to the data file.
* **Check Balance:** View the current available account balance at any time.
* **Session Management:** Clean logout functionality that returns directly to the login screen for the next client.

## 🗂️ Data Storage Format

Client records are stored in a flat text file named `MyFile.text` in the project directory, using `#//#` as a field delimiter:

```text
AccountNumber#//#PinCode#//#ClientName#//#Phone#//#AccountBalance
```

**Example (`MyFile.text`):**
```text
A150#//#1234#//#Moaaz Hijazi#//#0912345678#//#5000.000000
```

> **Note:** Make sure `MyFile.text` exists in the same directory as the executable with at least one valid client record before running the program.

## 🛠️ Technical Highlights

* **Procedural Architecture:** Modularized into clean, single-purpose functions for screens, input validation, and file I/O.
* **File Handling (`fstream`):** Loads records into a `std::vector<stData>` in memory and synchronizes updates back to `MyFile.text` after every transaction.
* **Input Validation:** Handles invalid data types and out-of-range inputs safely using `cin.clear()` and `cin.ignore()`.

## 🚀 How to Run

1. Clone the repository:
```bash
git clone [https://github.com/moaazhijazi38-rgb/ATM-System-CPP.git](https://github.com/moaazhijazi38-rgb/ATM-System-CPP.git)
```
2. Open the project in **Visual Studio** (or compile via `g++` on Windows):
```bash
g++ main.cpp -o ATMSystem.exe
./ATMSystem.exe
```
*(Note: Uses `system("cls")` and `system("pause")`, so it is tailored for Windows).*

## 👤 Author

**Moaaz Hijazi**
* GitHub: [@moaazhijazi38-rgb](https://github.com/moaazhijazi38-rgb)
