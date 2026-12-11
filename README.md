# Bank System (C++)

Console banking demo from a 2021 OOP course. An employee logs in with a national ID and
password, then uses a text menu to create a client with an account, create a loan ("leon"),
create a card, transfer money between two clients, and list clients. Data is saved to
`$`-separated text files in the working directory, and each class validates its own fields
(14-digit national ID, 11-digit Egyptian phone, 4-digit PIN, minimum balance 1000, loans
20,000-1,000,000 over 6-84 months at 6-17%).

## Build and run
Needs g++ or any C++11 compiler, no external libraries. `main.cpp` holds `main()`; every
other file is a header.

    g++ -std=c++11 -o bank main.cpp
    ./bank

## Data files
`clients.txt`, `accounts.txt`, `cards.txt`, `leons.txt`, `employees.txt` and `ids.txt` live in
the working directory. They ship empty, so no employee exists to log in with. Add one line
to `employees.txt` in the order `Parser.h` expects:

    nationalId$employeeId$fullName$phone$salary$isAdmin$password
    12345678912345$1$Noura Saad Ali$01012345678$4000$1$1234

The name must be 10-20 letters and spaces and the salary at least 2400, or the setters
silently drop the value.

## What it demonstrates
- Inheritance (Person -> Client, Person -> Employee) and composition (Client owns a Card, an
  Account and a vector of Leon loans)
- One ValidationManager holding every format rule
- Text-file persistence with an ID counter in `ids.txt`
- Recursive input helpers that re-ask until a value passes

## Files
main.cpp, Bank.h, ATM.h, Client.h, Employee.h, Person.h, Account.h, Card.h, Leon.h, Date.h,
FileManager.h, Parser.h, ValidationManager.h, the six .txt data files, Bank System.cbp

## Notes
Menu items 5 (delete client), 7 (change password) and 8 (show info) print but do nothing; the
switch in Bank.h handles 1, 2, 3, 4 and 6 only. ATM.h is a finished ATM class that `main()`
never calls.
