# Hospital Management System (HMS)

A robust, offline desktop application built using Python, Tkinter, and MySQL to streamline healthcare administration. This system simplifies patient registration, prescription generation, and healthcare record management with a clean and data-dense user interface.

## 🚀 Features

- **Full CRUD Support:** Seamlessly Create, Read, Update, and Delete patient records and prescriptions.
- **Dynamic Field Population:** Built-in Treeview event binding allows data to instantly auto-populate into input fields upon clicking a record row.
- **Digital Prescription Generator:** Automatically processes and generates clean, formatted textual prescription sheets inside the GUI application.
- **Defensive Error Handling:** Integrated input validations and graphical warning dialogs (`messagebox`) to secure active database transactions.
- **Scrollable Data Table:** Organized database overview featuring responsive horizontal and vertical scrollbars.

---

## 🛠️ Technologies Used

- **Language:** Python 3.x
- **GUI Framework:** Tkinter & `ttk` (Themed Tkinter)
- **Database:** MySQL
- **Database Connector:** `mysql-connector-python`

---

## 📋 Database Setup

Before running the application, make sure you have MySQL installed and running. Create the required database and table using the following SQL queries:

```sql
-- 1. Create the database
CREATE DATABASE Mydata;

-- 2. Use the database
USE Mydata;

-- 3. Create the hospital table
CREATE TABLE hospital (
    Nameoftablets VARCHAR(100),
    Reference_No VARCHAR(50) PRIMARY KEY,
    dose VARCHAR(50),
    Numbersoftablets VARCHAR(50),
    lot VARCHAR(50),
    issuedate VARCHAR(50),
    expdate VARCHAR(50),
    dailydose VARCHAR(50),
    storage VARCHAR(100),
    nhsnumber VARCHAR(50),
    patientname VARCHAR(100),
    DOB VARCHAR(50),
    patientaddress VARCHAR(255)
);