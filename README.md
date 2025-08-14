# dcit318-assignment3-11029647
# What I Built
I developed five C# applications showcasing advanced programming concepts such as records, interfaces, generics, collections, exception handling, and file operations.

## Question 1: Finance Management System
I built a transaction management system that uses records, interfaces, and sealed classes. A Transaction record stores financial data, while three processors—Bank Transfer, Mobile Money, and Crypto Wallet—implement the ITransactionProcessor interface. I created an Account base class and a sealed SavingsAccount to prevent overdrafts. The system processes various transactions, updates balances, and enforces business rules.

## Question 2: Healthcare System
I created a patient and prescription management system utilizing generics and collections. A generic Repository class can store any data type and was used for Patient and Prescription objects. Prescriptions are grouped by patient ID using a dictionary, with methods to retrieve patient-specific data. This demonstrated how generics improve code reusability and type safety.

## Question 3: Warehouse Inventory System
I designed an inventory management system with custom exception handling. ElectronicItem and GroceryItem classes implement the IInventoryItem interface, and a generic InventoryRepository manages both. Custom exceptions handle duplicate items, missing items, and invalid quantities, ensuring safe error handling for multiple inventory types.

## Question 4: Student Grading System
I implemented a file-based grading system that reads student data from text files and generates reports. The Student class contains grade calculation logic, with custom exceptions for invalid data formats. The program validates CSV data, assigns letter grades, and writes formatted reports to output files, demonstrating safe file I/O with proper error handling.

## Question 5: Inventory Data Persistence
I built a data logging system using C# records and file operations. An immutable InventoryItem record and a generic InventoryLogger enable saving and loading inventory data. JSON serialization preserves data between sessions, showing how records ensure immutability and generics provide reusable file operations.

## Technical Skills Demonstrated
Through these projects, I gained expertise in immutable data handling with records, interface-based design, reusable and type-safe coding with generics, structured data management with collections, robust error handling via custom exceptions, and persistent storage using file operations.

How to Run
Each project is in a separate folder:

cd Question[1-5]  
dotnet run  
repository url: https://github.com/Pappyjedu/dcit318-assignment3-11029647.git
