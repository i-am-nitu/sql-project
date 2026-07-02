# SQL Database Projects Portfolio

This README summarizes five SQL-based database projects that demonstrate practical database design, querying, and business logic using relational database concepts. The projects are presented as academic SQL assignments and are useful for learning database management, SQL querying, and real-world system modeling.

## Overview

These projects cover different business domains and increase in complexity:

1. Student Records Management System — Beginner level
2. Library Management System — Beginner level
3. Inventory Management System — Beginner level
4. Employee Payroll System — Intermediate level
5. Movie Rental Management System — Intermediate to Advanced level

Each project focuses on designing tables, applying constraints, writing CRUD queries, and using SQL features such as joins, grouping, and aggregate functions.

---

## 1. Student Records Management System

### Level: Beginner

### Purpose
This project models an academic information system for managing students, teachers, courses, enrollments, and grades. It is designed to replace manual academic record management with a centralized SQL database.

### Core Features
- Store student personal and academic data
- Manage teacher and course details
- Track student enrollments in courses
- Record grades and academic performance
- Generate reports using SQL queries

### Main Tables
- Students
- Teachers
- Courses
- Enrollments
- Grades

### SQL Concepts Covered
- DDL: CREATE, ALTER, DROP
- DML: INSERT, UPDATE, DELETE
- DQL: SELECT, WHERE, JOIN
- Aggregation and reporting
- Primary and foreign key relationships

### Why It Matters
This project helps students understand the basics of database normalization and how academic data can be organized in a relational manner.

---

## 2. Library Management System

### Level: Beginner

### Purpose
This project focuses on creating a digital system for managing books, members, librarians, and borrowing transactions in a library.

### Core Features
- Maintain a catalog of books
- Manage library members
- Record borrow and return transactions
- Track book availability
- Support query-based reporting

### Main Tables
- Books
- Members
- Librarians
- Borrowing

### SQL Concepts Covered
- Creating relational tables
- INSERT and UPDATE operations
- JOIN queries for member-book relationships
- Conditional filtering and sorting
- Basic reporting and availability checks

### Why It Matters
This project is a simple but practical introduction to transactional database systems and how real-world operations can be mapped into SQL tables.

---

## 3. Inventory Management System

### Level: Beginner

### Purpose
This project designs a basic inventory database to track products, suppliers, stock levels, and transactions such as sales and purchases.

### Core Features
- Manage product information
- Store supplier details
- Track stock quantity
- Record purchase and sales transactions
- Generate inventory and sales summaries

### Main Tables
- Products
- Suppliers
- Inventory
- Transactions

### SQL Concepts Covered
- Schema design and table creation
- Data manipulation and updates
- JOIN operations to connect products with inventory data
- Aggregate functions such as SUM, COUNT, and AVG
- Referential integrity through foreign keys

### Why It Matters
This project introduces the concept of operational databases where inventory movement must remain accurate and up to date.

---

## 4. Employee Payroll System

### Level: Intermediate

### Purpose
This project creates a payroll management database to manage staff information, attendance, salary components, and payroll processing.

### Core Features
- Store employee and department details
- Track attendance status
- Manage salary, bonus, and deduction data
- Process payroll records
- Create salary and attendance reports

### Main Tables
- Employees
- Attendance
- Salaries
- Payroll

### SQL Concepts Covered
- One-to-many relationships
- Complex joins across multiple tables
- Conditional logic in SQL queries
- Aggregate functions for analytics
- Updating and deleting records safely using WHERE clauses

### Why It Matters
This project is more business-oriented and demonstrates how SQL supports organizational operations such as payroll automation and reporting.

---

## 5. Movie Rental Management System

### Level: Intermediate to Advanced

### Purpose
This project implements a relational database for a movie rental business. It is the most comprehensive of the five projects and includes customer, rental, payment, and notification-related data.

### Core Features
- Manage movie inventory
- Track customers and staff
- Record rentals and return status
- Store payment information
- Monitor overdue rentals and business activity

### Main Tables
- Customers
- Staff
- Movies
- Rentals
- Payments
- Notifications

### SQL Concepts Covered
- Advanced schema design
- ENUM data types and constraints
- Relationships between multiple entities
- JOIN operations for detailed reports
- Subqueries, CTEs, and aggregate analysis
- Transaction management and data integrity

### Why It Matters
This project is closest to a real-world database system and helps learners understand how a full business operation can be modeled in SQL.

---

## Common Implementation Flow Across the Projects

Each project follows a similar development cycle:

1. Define the business requirements
2. Identify entities and relationships
3. Create the database schema using SQL
4. Apply primary keys, foreign keys, and constraints
5. Insert sample data into the tables
6. Write SELECT queries for data retrieval
7. Use joins and aggregate functions for reporting
8. Update or delete records where needed
9. Review the output and document the project results

---

## Skills Developed

By completing these projects, a learner can strengthen skills in:
- Relational database design
- Normalization and structure planning
- SQL query writing
- CRUD operations
- Data relationships and integrity
- Report generation and business analysis

---

## Recommended Learning Order

A good learning path would be:

1. Student Records Management System
2. Library Management System
3. Inventory Management System
4. Employee Payroll System
5. Movie Rental Management System

This order starts with simple data modeling and gradually introduces more advanced database concepts and business logic.

---

## Conclusion

These five SQL projects together provide a strong foundation in database management and SQL programming. They move from simple record handling to more complex business-system modeling and are ideal for students who want practical hands-on experience with relational databases.
