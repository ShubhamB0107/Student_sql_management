# Java + SQL Hands-On Project

## 📌 Overview
This project demonstrates my hands-on experience in integrating **Java** applications with **MySQL** databases.  
It covers database creation, table management, CRUD operations, and complex queries such as **JOINS**, **GROUP BY**, and **aggregations**.

## 🛠️ Technologies Used
- **Java** (JDBC API)
- **MySQL**
- **SQL Commands**: DDL, DML, Joins, Group By, Aggregate Functions

## 📂 Project Structure
JavaSQLProject/
├── src/
│ ├── DatabaseConnection.java # MySQL connection setup
│ ├── CreateTables.java # Create database tables
│ ├── InsertData.java # Insert records into tables
│ ├── SelectData.java # Fetch records using SELECT
│ ├── JoinExample.java # Example of INNER JOIN
│ ├── UpdateDelete.java # Update and Delete queries
├── README.md # Project Documentation
└── SQL_Scripts/
├── create_database.sql
├── insert_data.sql
├── join_queries.sql

## ⚙️ Setup Instructions
1. Install MySQL and create a database:
   ```sql
   CREATE DATABASE company_db;

 2. Import the SQL scripts from the SQL_Scripts folder.
 3. Update your MySQL username and password in DatabaseConnection.java:
  String url = "jdbc:mysql://localhost:3306/company_db";
  String user = "root";
  String password = "your_password";

Bash-
javac *.java
java CreateTables
java InsertData
java JoinExample

📚 SQL Skills Demonstrated
Creating and dropping databases/tables

Inserting, updating, and deleting records

Retrieving data using SELECT

Performing INNER JOIN, LEFT JOIN, and RIGHT JOIN

Using GROUP BY, ORDER BY, and aggregate functions (SUM, AVG, COUNT)
