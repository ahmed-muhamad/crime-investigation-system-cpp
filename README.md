# Crime Investigation Management System (C++)

A console application for police record keeping. Administrators and officers log in to add, view, search, modify and delete criminal records (name, crime and date of arrest). Records are held in a dynamically resized array with automatic ID assignment.

| | |
|---|---|
| Course | CSE131 Computer Programming, Ain Shams University |
| Term | Fall 2022 |
| Stack | C++ (structs, dynamic memory, pointers and references) |
| Type | Team project, 5 members |

## Features

- **Two roles.** The administrator signs in with a username and password and can manage every record. Officers get a reduced menu for viewing and searching.
- **Records.** Add, delete, modify, display all, and search by ID.
- **Input validation.** Entries are checked and re-prompted when invalid, and IDs are assigned automatically so they never repeat.
- **Dynamic storage.** The record array grows and shrinks at runtime, with records passed by pointer and reference.

## Run

```sh
g++ -std=c++17 -o crime_system "Criminal Investigation System.cpp"
./crime_system
```

The interface uses `system("cls")` to clear the screen, so it is meant for the Windows console. A prebuilt Windows executable is not included in the repository.

## Repository structure

```
Criminal Investigation System.cpp        full source
Criminal Investigation System Code.txt   the same source as plain text, submitted with the report
Criminal Investigation System Report.pdf project report: overview, design, functions and sample runs
Criminal Investigation System Report.docx editable version of the report
```

## Documentation

- [Project report](Criminal%20Investigation%20System%20Report.pdf)

## Team

Ahmed Mohamed Mostafa, Ahmed Ehab El-Baramony, Ahmed El-Henawy, Omar Azab, Omar Hussein.
