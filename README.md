# 🏦 Banking Management System

A console-based banking application written in **Java** with **JDBC** and **MySQL**. Users can register, log in, open a bank account, and perform everyday transactions: credit, debit, transfer, and balance checks. All data is stored in a MySQL database.

---

## 📦 Features

- **User registration and login** with email and password
- **Account creation** with an auto-generated account number (starting at `10000100`)
- **Credit money** to your account
- **Debit money** from your account, with an insufficient-balance check
- **Transfer money** between accounts
- **Balance inquiry**
- **4-digit security PIN** required for every transaction
- **SQL injection protection** using `PreparedStatement` throughout
- **Transaction safety**: debit/credit/transfer run with auto-commit off, with commit and rollback

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| Language  | Java (JDK 8 or higher) |
| Database  | MySQL 8.x |
| Connectivity | JDBC with MySQL Connector/J 8.1.0 |
| Interface | Command-line (console) |

---

## 📂 Project Structure

```
Banking-Management-System/
├── src/
│   └── BankingManagementSystem/
│       ├── BankingApp.java       # Entry point: main menu, login flow, DB connection
│       ├── User.java             # Registration, login, user lookup
│       ├── Accounts.java         # Account creation and lookup
│       └── AccountManager.java   # Debit, credit, transfer, balance check
├── Database Schema.png           # Screenshot of the table structure
├── .gitignore
└── README.md
```

---

## 🗄️ Database Schema

The app uses a database named `banking_system` with two tables, shown in `Database Schema.png`.

**`User`**

| Field      | Type         | Null | Key |
|------------|--------------|------|-----|
| full_name  | varchar(255) | NO   |     |
| email      | varchar(255) | NO   | PRI |
| password   | varchar(255) | NO   |     |

**`Accounts`**

| Field          | Type          | Null | Key |
|----------------|---------------|------|-----|
| account_number | bigint        | NO   | PRI |
| full_name      | varchar(255)  | NO   |     |
| email          | varchar(255)  | NO   | UNI |
| balance        | decimal(10,2) | NO   |     |
| security_pin   | char(4)       | NO   |     |

---

## 🚀 Getting Started

### Prerequisites

- [JDK 8+](https://adoptium.net/) installed (`java -version` and `javac -version` should work)
- [MySQL Server 8.x](https://dev.mysql.com/downloads/mysql/) running locally
- [MySQL Connector/J 8.1.0](https://dev.mysql.com/downloads/connector/j/) (the `.jar` file)

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/Banking-Management-System.git
cd Banking-Management-System
```

### 2. Set up the database

Log in to MySQL and run:

```sql
CREATE DATABASE banking_system;
USE banking_system;

CREATE TABLE User (
    full_name VARCHAR(255) NOT NULL,
    email     VARCHAR(255) NOT NULL,
    password  VARCHAR(255) NOT NULL,
    PRIMARY KEY (email)
);

CREATE TABLE Accounts (
    account_number BIGINT NOT NULL,
    full_name      VARCHAR(255) NOT NULL,
    email          VARCHAR(255) NOT NULL,
    balance        DECIMAL(10,2) NOT NULL,
    security_pin   CHAR(4) NOT NULL,
    PRIMARY KEY (account_number),
    UNIQUE (email)
);
```

### 3. Configure the database connection

Open `src/BankingManagementSystem/BankingApp.java` and update the credentials to match your MySQL setup:

```java
private static final String url = "jdbc:mysql://localhost:3306/banking_system";
private static final String username = "root";
private static final String password = "your_mysql_password";
```

### 4. Add the MySQL driver

Place `mysql-connector-j-8.1.0.jar` in a `lib/` folder at the project root.

### 5. Compile and run

**Linux / macOS**

```bash
mkdir -p out
javac -cp "lib/mysql-connector-j-8.1.0.jar" -d out src/BankingManagementSystem/*.java
java -cp "out:lib/mysql-connector-j-8.1.0.jar" BankingManagementSystem.BankingApp
```

**Windows**

```bat
mkdir out
javac -cp "lib\mysql-connector-j-8.1.0.jar" -d out src\BankingManagementSystem\*.java
java -cp "out;lib\mysql-connector-j-8.1.0.jar" BankingManagementSystem.BankingApp
```

**IntelliJ IDEA:** open the folder as a project, add the Connector/J jar under *File → Project Structure → Libraries*, then run `BankingApp`.

---

## 💻 Usage

```
*** WELCOME TO BANKING SYSTEM ***

1. Register
2. Login
3. Exit
```

1. **Register** with your full name, email, and password.
2. **Login** with your email and password.
3. On first login, choose **Open a new Bank Account**: enter your name, an initial deposit, and a 4-digit security PIN. You'll receive your account number.
4. From the account menu you can:

```
1. Debit Money
2. Credit Money
3. Transfer Money
4. Check Balance
5. Log Out
```

Each transaction asks for your security PIN.

---

## ⚠️ Known Limitations

This is a learning project and is **not production-ready**. Things to improve:

- **Passwords and PINs are stored in plain text.** Use a hashing algorithm such as bcrypt or Argon2.
- **Database credentials are hardcoded** in `BankingApp.java`. Move them to environment variables or a config file that is not committed.
- **Transfers don't verify that the receiver account exists** or block transfers to your own account.
- **No validation of amounts**: negative or zero values are not rejected.
- **Money is handled as `double`** in Java. `BigDecimal` is safer for currency.
- **After a login failure or after logging out, the menu falls through to the Exit case** in `BankingApp.java` (a missing `break` in `case 2`), so the program exits instead of returning to the main menu.
- Invalid (non-numeric) input in the menus will throw an exception.

---


