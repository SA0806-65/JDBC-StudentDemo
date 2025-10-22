# JDBC Student Demo

A simple Java console application that uses JDBC to interact with a MySQL database. It allows users to insert, update, and view student records.

## 🚀 Features

- Insert student name and email into the database
- View all student records
- Update a student's email by name
- (Optional) Delete student records

## 🛠 Technologies Used

- Java
- JDBC (Java Database Connectivity)
- MySQL
- Git & GitHub

## 🗃️ Database Setup

Create a MySQL database and table:

```sql
CREATE DATABASE jdbc;

USE jdbc;

CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    email VARCHAR(100)
);
