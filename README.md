# 🏥 Hospital Management System

A **Database Management System (DBMS) project** designed to manage and organize various hospital operations, including patient information, doctors, nurses, rooms, medical records, medicines, billing, insurance claims, and payments.

The main objective of this project is to provide a structured relational database that improves hospital data management and reduces the complexity of maintaining records manually.

---

## 📌 Project Overview

The **Hospital Management System (HMS)** provides a database-based solution for managing essential hospital information.

The system stores and manages information related to:

* Patients
* Doctors
* Nurses
* Medical Records
* Rooms
* Medicines
* Bills
* Payments
* Insurance Claims
* Doctor-Patient Treatment Relationships

The project demonstrates important **Database Management System concepts**, including relational database design, primary and foreign keys, SQL queries, joins, subqueries, functions, triggers, and cursors.

---

## 🎯 Objectives

The main objectives of this project are:

* Efficiently manage hospital-related data
* Maintain patient and doctor information
* Manage patient room allocation
* Store patient treatment and medical records
* Manage medicine information
* Handle patient billing
* Track different payment methods and payment status
* Store patient insurance claim information
* Establish relationships between doctors and patients
* Demonstrate practical implementation of DBMS concepts

---

## 🛠️ Technologies Used

* **SQL**
* **Relational Database Management System (RDBMS)**
* **PL/pgSQL**
* **Database Functions**
* **Database Triggers**
* **Cursors**
* **Joins and Subqueries**

---

## 🗄️ Database Tables

The database contains the following major tables:

### 1. DOCTOR

Stores information about doctors.

Main attributes:

* `DOCTOR_ID` – Primary Key
* `SPECIALITY`
* `NAME`
* `PHONE_NO`

---

### 2. PATIENT

Stores patient information.

Main attributes:

* `PATIENT_ID` – Primary Key
* `FIRST_NAME`
* `LAST_NAME`
* `PHONE_NO`
* `BIRTH_DATE`

---

### 3. NURSE

Stores information about nurses.

Main attributes:

* `NURSE_ID` – Primary Key
* `ROOM_NO`
* `NURSE_NAME`
* `NURSE_AGE`

---

### 4. RECORDS

Stores patient treatment and admission-related records.

Main attributes:

* `RECORD_ID` – Primary Key
* `DOCTOR_ID` – Foreign Key
* `DATE_ADMITTED`
* `TREATMENT`
* `DATE_DISCHARGED`

---

### 5. ROOM

Stores hospital room information and patient allocation.

Main attributes:

* `ROOM_NO` – Primary Key
* `PATIENT_ID` – Foreign Key
* `TYPE`

Room types include:

* General
* Deluxe
* Super Deluxe

---

### 6. MEDICINE

Stores medicine information associated with patients.

Main attributes:

* `MEDICINE_ID` – Primary Key
* `PATIENT_ID` – Foreign Key
* `QUANTITY`
* `PRICE`
* `NAME`

---

### 7. BILL

Stores billing information for patients.

Main attributes:

* `BILL_NO` – Primary Key
* `PATIENT_ID` – Foreign Key
* `DOCTOR_CHARGES`
* `ROOM_CHARGES`
* `MEDICINE_CHARGES`

---

### 8. CANBE

Stores diagnosis-related associations with patients.

Main attributes:

* `DIAGNOSIS_ID`
* `PATIENT_ID` – Foreign Key

---

### 9. TREATS

Represents the relationship between doctors and patients.

Main attributes:

* `DOCTOR_ID` – Foreign Key
* `PATIENT_ID` – Foreign Key

---

### 10. INSURANCE_CLAIM

Stores insurance claim details for patients.

Main attributes:

* `PATIENT_ID` – Foreign Key
* `INS_NAME`
* `INS_BENEFITSCONTACT`
* `INS_CLAIMADD`
* `AMOUNT`

---

### 11. PAYMENT

Stores payment details associated with patient bills.

Main attributes:

* `PAYMENT_ID` – Primary Key
* `BILL_NO` – Foreign Key
* `TYPE`
* `STATUS`

Supported payment examples include:

* Cash
* Card
* UPI
* Net Banking
* Cheque

Payment status can be:

* Paid
* Pending

---

## 🔗 Database Relationships

The project uses **Primary Keys and Foreign Keys** to maintain relationships and referential integrity between tables.

Important relationships include:

* Patient → Room
* Patient → Medicine
* Patient → Bill
* Patient → Insurance Claim
* Doctor → Records
* Doctor ↔ Patient through `TREATS`
* Bill → Payment

---

## 🔍 SQL Queries Implemented

The project demonstrates different SQL operations and queries, including:

* Finding available rooms according to room type
* Displaying patients with their doctors
* Finding patients who made payments using cash
* Finding patients whose names start with a specific character
* Finding nurses within a specific age range
* Sorting doctor names
* Deleting records
* Displaying rooms associated with patients
* Joining room and patient information
* Combining patient first and last names
* Displaying patients with their associated doctors
* Finding insurance information based on conditions
* Displaying medical records associated with doctors

---

## ⚙️ Database Functions

### Medicine Total Function

A database function is implemented to calculate the total medicine price based on quantity and price.

Conceptually:

```sql
Total Price = Quantity × Price
```

Example:

```sql
SELECT * FROM total(50, 100);
```

---

### Insurance Claim Function

A function is implemented to retrieve:

* Patient ID
* Insurance Name
* Insurance Amount

from the `INSURANCE_CLAIM` table.

---

## ⚡ Database Triggers

The project demonstrates the use of database triggers for maintaining historical records.

### Delete Trigger

Before deleting a record from the `PAYMENT` table, the old payment information is stored in another table.

This helps preserve deleted payment records.

### Update Trigger

Before updating a payment record, the previous version of the payment information is stored in another table.

This provides a basic mechanism for maintaining an audit/history of changes.

---

## 🔄 Cursor Implementation

A database cursor is used to retrieve doctors with the speciality:

```sql
SPECIALITY = 'Dermatology'
```

The cursor demonstrates how database records can be processed sequentially.

---

## 💡 DBMS Concepts Demonstrated

This project covers several important DBMS concepts:

* Database Design
* Relational Schema
* Entity-Relationship Model
* Data Dictionary
* Primary Keys
* Foreign Keys
* Referential Integrity
* SQL DDL
* SQL DML
* INSERT Operations
* SELECT Queries
* DELETE Operations
* UPDATE Operations
* Joins
* Subqueries
* Aggregate Operations
* SQL Functions
* PL/pgSQL Functions
* Database Triggers
* Cursors

---

## 🚀 Advantages

The Hospital Management System aims to provide:

* Improved hospital data management
* Reduced manual record keeping
* Better organization of patient information
* Efficient doctor-patient data management
* Simplified billing and payment tracking
* Better room management
* Organized medical records
* Insurance claim management
* Improved data consistency through database relationships

---

## 🔮 Future Improvements

The project can be extended with:

* Web-based user interface
* Patient registration portal
* Doctor dashboard
* Online appointment booking
* Authentication and authorization
* Role-based access control
* Online payment integration
* Automatic bill generation
* Medicine inventory management
* Appointment notifications
* Advanced reporting dashboard
* REST API integration
* Cloud database deployment

---

## 👨‍💻 Developed By

**Dhyey Visodiya**

Department of Information Technology
Faculty of Technology
Dharmsinh Desai University

---

## 📚 Project Type

**Database Management System (DBMS) Project**

---

## 📝 Conclusion

The **Hospital Management System** demonstrates the practical implementation of relational database concepts for managing hospital operations. The project organizes information related to patients, doctors, nurses, rooms, medicines, billing, insurance, and payments while demonstrating SQL concepts such as relationships, joins, functions, triggers, and cursors.

The system can serve as a foundation for developing a complete web-based or application-based Hospital Management System in the future.
