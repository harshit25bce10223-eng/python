Project Title: CLI Library Management System (LMS)

1. Overview of the Project
LMS is a lightweight, console-based application designed to digitize and streamline the daily operations of a library. Traditional manual methods (registers and ledgers) are prone to errors, data redundancy, and slow retrieval speeds.

This project utilizes Python's data manipulation capabilities to create an efficient system for:

Managing the Book Inventory (acquisition, tracking, and cataloging).

Managing Member Records (registration, contact details, and subscription status).

Visualizing data in clear, organized tables using the pandas library.

Note: This version utilizes volatile memory (dictionaries), meaning data is reset when the program closes.

2. Features
A. Book Management
Inventory Addition: Add new books with comprehensive details (Title, Author, Publisher, Edition, Genre, Price).

Smart Search: Locate books using specific ID, or filter by Author, Publisher, Genre, or Availability Status.

Status Tracking: Real-time updates on whether a book is 'Available' (A) or 'Issued' (I).

Modification: Edit details of existing books (e.g., price updates or status changes).

Deletion: Remove records of lost or discarded books.

B. Member Management
Registration: Onboard new members with personal details and Date of Joining (DOJ).

Membership Tracking: Monitor 'Active' or 'Expired' membership statuses.

Issue Tracking: specific counters to track how many books a specific member currently holds.

Search & Modify: Quickly find member contact info or update their address/status.

C. User Interface
Tabular Display: Uses pandas to render dictionary data into clean, grid-formatted tables on the command line.

Menu-Driven Navigation: A nested menu system allows users to switch between modules without restarting the application.

Error Handling: robust input validation to prevent crashes when users enter invalid data types.

3. Technologies & Tools Used
Programming Language: Python 3.13

Data Structures: Nested Dictionaries (for fast O(1) lookups by ID).

External Libraries:

pandas: Used for DataFrames to organize data for display.

tabulate: (Required dependency) Used by pandas to render the Markdown tables.

Interface: Command Line Interface (CLI).

4. Steps to Install & Run the Project
Prerequisites
Ensure you have Python 3.13.

Installation
Download the Code: Save the provided Python script as lbs.py.

Install Dependencies: Open your terminal or command prompt and run the following command to install the required libraries:

pip install pandas tabulate
(Note: tabulate is required for the to_markdown function used in the code).

Running the Application
Navigate to the folder containing your file via the terminal.

Run the following command:
python lbs.py

5. Instructions for Testing
Follow these steps to verify the system is working correctly:

Test Case 1: Adding and Viewing a Book

Run the program. Select 1) Books -> 1) Add books.

Enter 1 book to add.

Input: ID: 101, Title: The Alchemist, Author: Coelho, Pub: Harper, Ed: 1, Genre: Fiction, Price: 500, Status: A.

Once added, select 2) Display all books.

Expected Result: A grid table should appear showing the book details.


Test Case 2: Searching and Updating

Select 3) Search books -> 1) Select by category -> 1) Search by author.

Enter Coelho.

Expected Result: The system displays the row for "The Alchemist".


Go back to the menu and select 4) Modify books.

Enter ID 101. Select option 7) Update status. Change it to I (Issued).

Display all books again to verify the status changed from 'A' to 'I'.


Test Case 3: Error Handling

Select 1) Add books.

When asked for "How many books", type five (text instead of a number).

Expected Result: The system should print "Invalid Input" and not crash.