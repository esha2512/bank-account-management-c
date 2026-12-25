/*
 * Bank Account Management System using Structures and Files
 * Course   : 26GE005 Problem Solving Using C
 * Concepts : Structures, Pointers to Structures, Functions,
 *            Binary File Handling, Input Validation, Error Handling
 */

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>
#include <limits.h>
#include <math.h>

#define FILE_NAME   "accounts.dat"
#define NAME_LEN    40
#define TYPE_LEN    15
#define INPUT_LEN   100
#define MIN_BALANCE 500.0

typedef struct {
    int accNo;
    char holderName[NAME_LEN];
    char accType[TYPE_LEN];
    double balance;
} Account;

/* ---------- Function Prototypes ---------- */
int  readLine(const char *prompt, char *buf, size_t size);
int  readInt(const char *prompt, int *value);
int  readAmount(const char *prompt, double *value);
int  equalsIgnoreCase(const char *a, const char *b);
int  findAccount(FILE *fp, int accNo, Account *acc);
void createAccount(void);
void displayAllAccounts(void);
void searchAccount(void);
void updateBalance(int isDeposit);
void printAccountSummary(const Account *acc);

/* Read one full line. Returns 0 if the line is too long. */
int readLine(const char *prompt, char *buf, size_t size)
{
    int ch;
    char *newline;

    printf("%s", prompt);
    fflush(stdout);
    if (fgets(buf, (int)size, stdin) == NULL) {
        printf("\nInput closed. Exiting.\n");
        exit(EXIT_SUCCESS);
    }

    newline = strchr(buf, '\n');
    if (newline != NULL) {
        *newline = '\0';
        return 1;
    }

    /* Discard the rest of an over-long line */
    ch = getchar();
    if (ch == '\n' || ch == EOF)
        return 1;
    while ((ch = getchar()) != '\n' && ch != EOF)
        ;
    return 0;
}

/* Read a positive integer. Returns 1 on success. */
int readInt(const char *prompt, int *value)
{
    char buf[INPUT_LEN], *end;
    long n;

    if (!readLine(prompt, buf, sizeof buf))
        return 0;
    n = strtol(buf, &end, 10);
    if (end == buf || *end != '\0' || n <= 0 || n > INT_MAX)
        return 0;
    *value = (int)n;
    return 1;
}

/* Read a positive amount. Returns 1 on success. */
int readAmount(const char *prompt, double *value)
{
    char buf[INPUT_LEN], *end;
    double n;

    if (!readLine(prompt, buf, sizeof buf))
        return 0;
    n = strtod(buf, &end);
    if (end == buf || *end != '\0' || !isfinite(n) || n <= 0)
        return 0;
    *value = n;
    return 1;
}

int equalsIgnoreCase(const char *a, const char *b)
{
    while (*a && *b) {
        if (tolower((unsigned char)*a) != tolower((unsigned char)*b))
            return 0;
        a++;
        b++;
    }
    return *a == *b;
}

/* Find an account. On success the file position is just after the record. */
int findAccount(FILE *fp, int accNo, Account *acc)
{
    while (fread(acc, sizeof(Account), 1, fp) == 1) {
        if (acc->accNo == accNo)
            return 1;
    }
    return 0;
}

/* Create a new account and append it to the binary file */
void createAccount(void)
{
    Account acc;
    char type[INPUT_LEN];
    FILE *fp;
    int exists = 0, ok;

    memset(&acc, 0, sizeof acc);

    if (!readInt("Enter Account Number       : ", &acc.accNo)) {
        printf("Error: Account number must be a positive integer.\n");
        return;
    }

    fp = fopen(FILE_NAME, "rb");
    if (fp != NULL) {
        Account temp;
        exists = findAccount(fp, acc.accNo, &temp);
        fclose(fp);
    }
    if (exists) {
        printf("Error: Account number %d already exists.\n", acc.accNo);
        return;
    }

    if (!readLine("Enter Account Holder Name  : ", acc.holderName,
                  sizeof acc.holderName) || acc.holderName[0] == '\0') {
        printf("Error: Name must be 1 to %d characters.\n", NAME_LEN - 1);
        return;
    }

    if (!readLine("Enter Account Type (Savings/Current): ", type, sizeof type))
        type[0] = '\0';
    if (equalsIgnoreCase(type, "Savings")) {
        strcpy(acc.accType, "Savings");
    } else if (equalsIgnoreCase(type, "Current")) {
        strcpy(acc.accType, "Current");
    } else {
        printf("Error: Account type must be Savings or Current.\n");
        return;
    }

    if (!readAmount("Enter Initial Deposit (Rs.): ", &acc.balance) ||
        acc.balance < MIN_BALANCE) {
        printf("Error: Initial deposit must be at least Rs. %.2f.\n", MIN_BALANCE);
        return;
    }

    fp = fopen(FILE_NAME, "ab");
    if (fp == NULL) {
        printf("Error: Unable to open data file for writing.\n");
        return;
    }
    ok = fwrite(&acc, sizeof(Account), 1, fp) == 1;
    if (fclose(fp) != 0)
        ok = 0;

    if (ok)
        printf("Account created successfully.\n");
    else
        printf("Error: Could not save the account.\n");
}

/* Display all accounts stored in the binary file */
void displayAllAccounts(void)
{
    Account acc;
    int count = 0;
    double totalDeposits = 0.0;
    FILE *fp = fopen(FILE_NAME, "rb");

    if (fp == NULL) {
        printf("No account records found.\n");
        return;
    }

    printf("\n%-10s %-25s %-10s %14s\n", "Acc No", "Holder Name", "Type", "Balance (Rs.)");
    printf("--------------------------------------------------------------\n");
    while (fread(&acc, sizeof(Account), 1, fp) == 1) {
        printf("%-10d %-25.25s %-10s %14.2f\n",
               acc.accNo, acc.holderName, acc.accType, acc.balance);
        totalDeposits += acc.balance;
        count++;
    }
    fclose(fp);
    printf("--------------------------------------------------------------\n");
    printf("Total accounts: %d | Total Bank Deposits: Rs. %.2f\n", count, totalDeposits);
}

/* Print a summary of one account using a structure pointer */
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
    int accNo;
    FILE *fp = fopen(FILE_NAME, "rb");

    if (fp == NULL) {
        printf("No account records found.\n");
        return;
    }

    if (!readInt("Enter Account Number to search: ", &accNo))
        printf("Error: Invalid account number.\n");
    else if (findAccount(fp, accNo, &acc))
        printAccountSummary(&acc);
    else
        printf("Account number %d not found.\n", accNo);

    fclose(fp);
}

/* Deposit (isDeposit = 1) or withdraw (isDeposit = 0) money */
void updateBalance(int isDeposit)
{
    Account acc;
    int accNo;
    double amount;
    FILE *fp = fopen(FILE_NAME, "r+b");

    if (fp == NULL) {
        printf("No account records found.\n");
        return;
    }

    if (!readInt("Enter Account Number: ", &accNo)) {
        printf("Error: Invalid account number.\n");
    } else if (!findAccount(fp, accNo, &acc)) {
        printf("Account number %d not found.\n", accNo);
    } else if (!readAmount("Enter Amount (Rs.): ", &amount)) {
        printf("Error: Amount must be a positive number.\n");
    } else if (!isDeposit && acc.balance - amount < MIN_BALANCE) {
        printf("Error: Insufficient balance. Minimum balance of Rs. %.2f must be maintained.\n",
               MIN_BALANCE);
    } else {
        acc.balance += isDeposit ? amount : -amount;
        if (fseek(fp, -(long)sizeof(Account), SEEK_CUR) == 0 &&
            fwrite(&acc, sizeof(Account), 1, fp) == 1 &&
            fflush(fp) == 0) {
            printf("%s successful. New Balance: Rs. %.2f\n",
                   isDeposit ? "Deposit" : "Withdrawal", acc.balance);
        } else {
            printf("Error: Could not update the account.\n");
        }
    }
    fclose(fp);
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

        if (!readInt("Enter your choice: ", &choice))
            choice = 0;

        switch (choice) {
            case 1: createAccount();      break;
            case 2: displayAllAccounts(); break;
            case 3: searchAccount();      break;
            case 4: updateBalance(1);     break;
            case 5: updateBalance(0);     break;
            case 6: printf("Thank you for using the Bank Account Management System.\n"); break;
            default: printf("Invalid choice. Please try again.\n");
        }
    } while (choice != 6);

    return 0;
}
