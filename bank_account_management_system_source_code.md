/*
 * Bank Account Management System using Structures and Files
 * Course   : 26GE005 Problem Solving Using C
 * Concepts : Structures, Pointers to Structures, Functions, Binary File Handling,
 *            Input Validation, and Error Handling
 */

#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define FILE_NAME   "accounts.dat"
#define NAME_LEN    40
#define TYPE_LEN    15
#define MIN_BALANCE 500.0f

typedef struct {
    int   accNo;
    char  holderName[NAME_LEN];
    char  accType[TYPE_LEN];
    float balance;
} Account;

/* ---------- Function Prototypes ---------- */
int  accountExists(int accNo);
void createAccount(void);
void displayAllAccounts(void);
void searchAccount(void);
void depositMoney(void);
void withdrawMoney(void);
void printAccountSummary(const Account *acc);

/* Check if an account number already exists in the binary file */
int accountExists(int accNo)
{
    Account acc;
    FILE *fp = fopen(FILE_NAME, "rb");
    if (fp == NULL)
        return 0; /* File does not exist yet, so no duplicates */

    while (fread(&acc, sizeof(Account), 1, fp) == 1) {
        if (acc.accNo == accNo) {
            fclose(fp);
            return 1;
        }
    }
    fclose(fp);
    return 0;
}

/* Create a new bank account and append it to the binary file */
void createAccount(void)
{
    Account acc;
    FILE *fp;

    printf("Enter Account Number       : ");
    if (scanf("%d", &acc.accNo) != 1 || acc.accNo <= 0) {
        printf("Error: Account number must be a positive integer.\n");
        return;
    }
    if (accountExists(acc.accNo)) {
        printf("Error: Account number %d already exists.\n", acc.accNo);
        return;
    }

    printf("Enter Account Holder Name  : ");
    scanf("%39s", acc.holderName);

    printf("Enter Account Type (Savings/Current): ");
    scanf("%14s", acc.accType);

    printf("Enter Initial Deposit (Rs.): ");
    if (scanf("%f", &acc.balance) != 1 || acc.balance < MIN_BALANCE) {
        printf("Error: Initial deposit must be at least Rs. %.2f.\n", MIN_BALANCE);
        return;
    }

    fp = fopen(FILE_NAME, "ab");
    if (fp == NULL) {
        printf("Error: Unable to open data file for writing.\n");
        return;
    }
    fwrite(&acc, sizeof(Account), 1, fp);
    fclose(fp);
    printf("Account created successfully.\n");
}

/* Display all accounts stored in the binary file */
void displayAllAccounts(void)
{
    Account acc;
    int count = 0;
    float totalDeposits = 0.0f;
    FILE *fp = fopen(FILE_NAME, "rb");

    if (fp == NULL) {
        printf("No account records found.\n");
        return;
    }

    printf("\n%-10s %-18s %-12s %14s\n", "Acc No", "Holder Name", "Type", "Balance (Rs.)");
    printf("----------------------------------------------------------\n");
    while (fread(&acc, sizeof(Account), 1, fp) == 1) {
        printf("%-10d %-18s %-12s %14.2f\n",
               acc.accNo, acc.holderName, acc.accType, acc.balance);
        totalDeposits += acc.balance;
        count++;
    }
    fclose(fp);
    printf("----------------------------------------------------------\n");
    printf("Total accounts: %d | Total Bank Deposits: Rs. %.2f\n", count, totalDeposits);
}

/* Print a formatted summary of a single account using a structure pointer */
void printAccountSummary(const Account *acc)
{
    printf("\n----------- ACCOUNT SUMMARY -----------\n");
    printf("Account Number : %d\n", acc->accNo);
    printf("Holder Name    : %s\n", acc->holderName);
    printf("Account Type   : %s\n", acc->accType);
    printf("Current Balance: Rs. %.2f\n", acc->balance);
    printf("---------------------------------------\n");
}

/* Search for an account by account number */
void searchAccount(void)
{
    Account acc;
    int accNo, found = 0;
    FILE *fp = fopen(FILE_NAME, "rb");

    if (fp == NULL) {
        printf("No account records found.\n");
        return;
    }

    printf("Enter Account Number to search: ");
    scanf("%d", &accNo);

    while (fread(&acc, sizeof(Account), 1, fp) == 1) {
        if (acc.accNo == accNo) {
            printAccountSummary(&acc);
            found = 1;
            break;
        }
    }
    fclose(fp);

    if (!found)
        printf("Account number %d not found.\n", accNo);
}

/* Deposit money into an existing account and update the binary file */
void depositMoney(void)
{
    Account acc;
    int accNo, found = 0;
    float amount;
    FILE *fp = fopen(FILE_NAME, "r+b");

    if (fp == NULL) {
        printf("No account records found.\n");
        return;
    }

    printf("Enter Account Number for deposit: ");
    scanf("%d", &accNo);

    while (fread(&acc, sizeof(Account), 1, fp) == 1) {
        if (acc.accNo == accNo) {
            printf("Enter Deposit Amount (Rs.): ");
            scanf("%f", &amount);
            if (amount <= 0) {
                printf("Error: Deposit amount must be positive.\n");
            } else {
                acc.balance += amount;
                fseek(fp, -(long)sizeof(Account), SEEK_CUR);
                fwrite(&acc, sizeof(Account), 1, fp);
                printf("Deposit successful. New Balance: Rs. %.2f\n", acc.balance);
            }
            found = 1;
            break;
        }
    }
    fclose(fp);

    if (!found)
        printf("Account number %d not found.\n", accNo);
}

/* Withdraw money from an existing account while enforcing minimum balance */
void withdrawMoney(void)
{
    Account acc;
    int accNo, found = 0;
    float amount;
    FILE *fp = fopen(FILE_NAME, "r+b");

    if (fp == NULL) {
        printf("No account records found.\n");
        return;
    }

    printf("Enter Account Number for withdrawal: ");
    scanf("%d", &accNo);

    while (fread(&acc, sizeof(Account), 1, fp) == 1) {
        if (acc.accNo == accNo) {
            printf("Enter Withdrawal Amount (Rs.): ");
            scanf("%f", &amount);
            if (amount <= 0) {
                printf("Error: Withdrawal amount must be positive.\n");
            } else if (acc.balance - amount < MIN_BALANCE) {
                printf("Error: Insufficient balance. Minimum balance of Rs. %.2f must be maintained.\n",
                       MIN_BALANCE);
            } else {
                acc.balance -= amount;
                fseek(fp, -(long)sizeof(Account), SEEK_CUR);
                fwrite(&acc, sizeof(Account), 1, fp);
                printf("Withdrawal successful. New Balance: Rs. %.2f\n", acc.balance);
            }
            found = 1;
            break;
        }
    }
    fclose(fp);

    if (!found)
        printf("Account number %d not found.\n", accNo);
}

int main(void)
{
    int choice;

    do {
        printf("\n===== BANK ACCOUNT MANAGEMENT SYSTEM =====\n");
        printf("1. Create New Account\n");
        printf("2. Display All Accounts\n");
        printf("3. Search Account / Balance Inquiry\n");
        printf("4. Deposit Money\n");
        printf("5. Withdraw Money\n");
        printf("6. Exit\n");
        printf("Enter your choice: ");

        if (scanf("%d", &choice) != 1) {
            printf("Invalid input. Exiting.\n");
            break;
        }

        switch (choice) {
            case 1: createAccount();      break;
            case 2: displayAllAccounts(); break;
            case 3: searchAccount();      break;
            case 4: depositMoney();       break;
            case 5: withdrawMoney();      break;
            case 6: printf("Thank you for using the Bank Account Management System.\n"); break;
            default: printf("Invalid choice. Please try again.\n");
        }
    } while (choice != 6);

    return 0;
}