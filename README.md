# Transaction Processing System

## Overview
This is a simple bank transaction processing mini project in C. The program stores account records in a binary file named `bank.dat` and supports basic account management operations.

## Project Files
- `trans.c` — main C source code
- `README.md` — project documentation
- `.gitignore` — ignore editor and generated files
- `bank.dat` — database file created at runtime

## Features
- Add a new account
- Update account balance
- Delete an account
- Display all accounts
- Search for an account by number

## Build and Run
Compile with:

```bash
gcc trans.c -o trans
```

Run with:

```bash
./trans
```

> On Windows, use `trans.exe` after compilation.

## Usage
1. Choose an option from the menu.
2. Enter the account number and required details.
3. The program stores account data in `bank.dat`.

## Notes
- `bank.dat` is generated automatically if it does not exist.
- Avoid committing runtime files like `.dat` and editor settings by using `.gitignore`.

## About This Repository
This folder is prepared for upload to your GitHub repository with a clean structure and a tidy README.
