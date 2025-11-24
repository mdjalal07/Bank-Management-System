🚀 Bank Management System (C++ OOP Project)

A simple Bank Management System built using C++, following Object-Oriented Programming (OOP) principles.
The project simulates real banking features such as account creation, login, deposit, withdrawal, balance check, and transaction history — all stored securely using file handling.

📌 Features
✅ 1. Create New Bank Account

User can create a new account with:

Full name

Email

Phone number

Aadhaar number

Secure password

Automatically assigns a unique Account Number

Sets minimum balance = ₹500

Saves account data to file

Adds first transaction entry

✅ 2. Login to Existing Account

Login using:

Account Number

Password

Loads user data from file

Grants access to the main menu

✅ 3. Deposit Money

Add money to your bank balance

Automatically updates :

Balance

Transaction history

Appends deposit record in file

✅ 4. Withdraw Money

Withdraw money if sufficient balance

Updates:

Balance

Transaction history

Prevents invalid/negative withdrawals

✅ 5. Check Balance

Shows current available balance instantly

✅ 6. View Account Details

Displays:

Account holder name

Account number

Aadhaar number

Email

Phone number

Current balance

✅ 7. View Full Transaction History

Shows all account activity including:

Deposits

Withdrawals

Initial deposit

🗂️ Project Structure
📁 Bank-Management-System
│── bankManagementSystem.cpp   # Main C++ source code
│── CBOI101.txt (example accounts auto-generated)
│── README.md

🧾 Technologies Used

C++

Object-Oriented Programming

File Handling (txt-based persistent storage)

ANSI Color Codes (for better console UI)

▶️ How to Run the Program
1. Compile the program
g++ bankManagementSystem.cpp -o bankapp

2. Run the executable
./bankapp

🔐 Data Storage Format

Each account is stored as a separate file:

<ACCOUNT_NUMBER>.txt


This file contains:

Name
Account Number
Password
Aadhaar Number
Email
Phone Number
Balance
Transaction Lines...

🎯 OOP Concepts Used

Classes & Objects

Encapsulation

Data Hiding

Methods / Member Functions

Constructors

File Handling

Vectors


⭐ Author

Md Jalal
Simple console-based C++ banking project using OOP & file handling.
