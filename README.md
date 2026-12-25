# Bank Account Management System using Structures and Files

A menu-driven C console application developed for **26GE005 Problem Solving Using C** (Mini Project). It manages customer bank accounts persistently using binary file handling (`accounts.dat`) and C structures.

## Features
- **Create New Account**: Validates unique account numbers and enforces a minimum initial deposit of Rs. 500.00.
- **Display All Accounts**: Lists all stored accounts in a formatted table along with total bank deposits.
- **Search Account / Balance Inquiry**: Looks up an account by account number and displays a formatted account summary.
- **Deposit Money**: Validates positive deposit amounts and updates the account balance in-place using `fseek()`.
- **Withdraw Money**: Validates positive withdrawal amounts and ensures the minimum balance of Rs. 500.00 is maintained.

## How to Compile and Run

### Using GCC (Linux / macOS / MinGW on Windows)
```bash
gcc -Wall -Wextra bank_management.c -o bank_management
./bank_management
```

## Team Members
| No. | Name | Register Number |
| --- | ---- | --------------- |
| 1 | ESHANTH S J | 7376261ME131 |
| 2 | DHARANEESH V | 7376261ME127 |
| 3 | GOKUL S | 7376261ME134 |

## Syllabus Concepts Used
- Data types, operators, and expressions
- Control statements (`switch`, `do-while`, `if-else`)
- Character arrays and strings
- Modular functions and prototypes
- Structures (`typedef struct`) and pointers to structures (`->`)
- Binary file handling (`fopen`, `fread`, `fwrite`, `fseek`, `fclose`)
- Input validation and file error handling
