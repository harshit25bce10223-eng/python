1. Problem Statement
Traditional library management often relies on manual record-keeping using physical registers or unorganized spreadsheets. This leads to several inefficiencies:

Time Consumption: Manually searching for book availability or member details is slow.

Data Redundancy & Errors: Handwriting creates legibility issues, and duplicate records can easily occur.

Difficulty in Tracking: It is difficult to quickly ascertain which books are currently issued, lost, or available.

Modification Issues: Updating a member's address or a book's status in a physical ledger results in messy, unreadable records.

The Solution: A Python-based CLI (Command Line Interface) Library Management System that digitizes record-keeping, allowing for instant search, neat tabular display, and easy data modification.


2. Scope of the Project
This project aims to develop a lightweight, console-based application to manage the core resources of a library.

In-Scope:

Book Management: Storing details like Title, Author, Publisher, Edition, Genre, Price, and Availability Status.

Member Management: Storing details like Name, Contact, Address, Membership Expiry, and Number of Books Issued.

Data Visualization: Using the pandas library to present data in a clean, grid-like format.

CRUD Operations: The system performs Create, Read, Update, and Delete operations for both books and members.

Out-of-Scope (for this version):

Permanent database storage (SQL/File handling is not currently implemented; data is volatile).

User authentication (Login system).

Automatic calculation of fines or late fees.


3. Target Users
Primary User: Librarians / Library Administrators.

They are the ones interacting with the console to input data and query the system.

Secondary Stakeholders (Beneficiaries):

Students/Members: They benefit from faster service when asking if a book is available.

Management: They benefit from organized data regarding the library's inventory.


4. High-Level Features
The system is divided into two primary modules:

A. Book Management Module
Add Book: Allows the librarian to input new inventory with a unique Book ID. It includes validation to prevent duplicate IDs.

Search Book:

By ID: Quick retrieval of a specific book.

By Category: Filter books by Author, Publisher, Genre, or Availability Status (Available/Issued).

Modify Book: Update specific details (e.g., changing the price, correcting a title, or changing status from 'Available' to 'Issued').

Delete Book: Remove records of lost or damaged books.


B. Member Management Module
Registration: Add new members with unique Member IDs, capturing personal details and membership dates (DOJ/MED).

Member Search: Locate members by Name, Address, or Membership Status (Active/Expired).

Update Member: functionality to update contact info, address, or increment the "Books Issued" counter.

Cancel Membership: Remove a member from the system.


C. Utility & Interface Features
Tabular Display: Utilizes pandas and markdown to render dictionaries into professional, easy-to-read tables on the command line.

Error Handling: Includes try-except blocks to handle invalid inputs (e.g., entering text when a number is required) without crashing the program.

Menu-Driven Navigation: A nested loop structure that allows the user to navigate between modules easily without restarting the program.