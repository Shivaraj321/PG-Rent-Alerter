# PG RENT ALERTER
## DAY 03 – MYSQL DATABASE CREATION REPORT

**Project Name:** PG Rent Alerter  
**Day:** 03  
**Module:** Database Development  
**Database:** MySQL 8.0.46  
**Status:** Completed

---

### 1. Objective

The main objective of Day 3 was to create the MySQL database for the PG Rent Alerter project and implement the six tables identified during Day 2 database design.

### 2. Software Used

- MySQL Server 8.0.46
- MySQL Command Line Client
- Windows Operating System

### 3. Database Created

Database name:

`pg_rent_alerter`

SQL command:

```sql
CREATE DATABASE pg_rent_alerter;
```

Selected the database using:

```sql
USE pg_rent_alerter;
```

### 4. Tables Created

The following six tables were successfully created.

**1. residents**

Stores resident personal and contact information.

Important columns:
- res_id (Primary Key)
- res_name
- res_contact_no
- res_email
- res_join_date
- res_status

**2. rooms**

Stores PG room information.

Important columns:
- rm_id (Primary Key)
- rm_name
- rm_total_beds

**3. beds**

Stores individual bed information.

Important columns:
- bed_id (Primary Key)
- rm_id (Foreign Key)
- bed_number

**4. bed_assignments**

Maintains resident bed assignment history.

Important columns:
- assignment_id (Primary Key)
- res_id (Foreign Key)
- bed_id (Foreign Key)
- start_date
- end_date
- assignment_status

**5. rents**

Stores monthly rent obligations.

Important columns:
- rent_id (Primary Key)
- res_id (Foreign Key)
- assignment_id (Foreign Key)
- rent_month
- rent_year
- rent_amount
- due_date
- rent_status

**6. payments**

Stores actual rent payment transactions.

Important columns:
- payment_id (Primary Key)
- rent_id (Foreign Key)
- payment_amount
- payment_date
- payment_method
- transaction_reference
- payment_status

### 5. SQL Commands Practised

```sql
CREATE DATABASE pg_rent_alerter;

SHOW DATABASES;

USE pg_rent_alerter;

CREATE TABLE ...;

SHOW TABLES;

DESCRIBE residents;

DESCRIBE rooms;

DESCRIBE beds;

DESCRIBE bed_assignments;

DESCRIBE rents;

DESCRIBE payments;

SELECT DATABASE();
```

### 6. Concepts Learned

1. Database creation and selection.
2. Creating tables using SQL.
3. Primary Key and Foreign Key.
4. AUTO_INCREMENT.
5. NOT NULL constraint.
6. DEFAULT constraint.
7. UNIQUE constraint.
8. SQL data types: INT, VARCHAR, DATE, DECIMAL, TINYINT and SMALLINT.
9. Relationships between database tables.

### 7. Final Database Verification

Executed:

```sql
SHOW TABLES;
```

Successfully verified all six tables:

1. bed_assignments
2. beds
3. payments
4. rents
5. residents
6. rooms

### 8. Challenges and Learning

- Understood why rooms and beds must be stored separately.
- Learned how Foreign Keys connect different tables.
- Understood how to preserve historical bed assignments.
- Understood the difference between monthly rent obligations and actual payments.
- Practised creating and verifying database tables through the MySQL Command Line Client.

### 9. Day 3 Learning Outcome

Successfully created the PG Rent Alerter database and implemented all six planned tables.

Understood the basic SQL commands and database relationships required for the project.

### 10. Next Day Plan

**Day 4 – Primary Keys, Foreign Keys and Database Relationships**

Planned activities:
- Understand PK and FK in detail.
- Study relationships between all six tables.
- Practise inserting sample data.
- Verify relationships using SQL queries.

---

**Day 3 Status: COMPLETED**

**Project:** PG Rent AlerterB