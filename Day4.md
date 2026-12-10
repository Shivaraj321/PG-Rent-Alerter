# PG Rent Alerter – Day 4 Report

## 1. Today's Objective
- Practise SQL commands using MySQL.
- Insert records into existing database tables.
- Understand Primary Keys and Foreign Keys.
- Understand One-to-Many relationships.
- Practise SQL JOIN operations.
- Retrieve information from multiple tables.

## 2. Database Tables Reviewed

Reviewed the structure of all six tables using the DESC command:

1. residents
2. rooms
3. beds
4. bed_assignments
5. rents
6. payments

## 3. Records Inserted

### Residents
| RES_ID | RES_NAME | RES_STATUS |
|---|---|---|
| 1 | shivu | active |
| 2 | nithu | not active |

### Rooms
| RM_ID | RM_NAME | RM_TOTAL_BEDS |
|---|---|---|
| 101 | bhadra | 4 |
| 102 | tunga | 4 |
| 103 | tunga bhadra | 5 |

### Beds

Successfully inserted 13 bed records.

- Room 101: 4 beds
- Room 102: 4 beds
- Room 103: 5 beds

Total beds: 13

## 4. SQL Concepts Learned

- INSERT INTO – Insert records into tables.
- SELECT – Retrieve records.
- WHERE – Filter records.
- ORDER BY – Sort records.
- ASC – Ascending order.
- DESC – Descending order.
- COUNT() – Count records.
- SUM() – Calculate totals.
- JOIN – Combine records from multiple tables.
- AUTO_INCREMENT – Automatically generate unique IDs.

## 5. Database Relationships

Understood the One-to-Many relationship:

- One room can have multiple beds.
- One resident can have multiple bed assignments over time.
- Bed assignments connect residents and beds.

Also understood that rm_id is not required in bed_assignments because it can be retrieved through the beds table using bed_id.

## 6. SQL JOIN Practice

Practised connecting four tables:

- residents
- bed_assignments
- beds
- rooms

Retrieved resident names, room names, and bed numbers using JOIN.

## 7. SQL Practice Test

Completed 10 SQL practice questions and an additional 3-question challenge.

Topics included:
- Selecting specific columns.
- Filtering records.
- Sorting records.
- Aggregate functions.
- Joining multiple tables.

Final challenge score: 2.5/3.

## 8. Day 4 Outcome

Successfully reviewed all six table structures, inserted room and bed records, practised SQL queries, and understood relationships between multiple database tables.

## 9. Next Day

Continue developing the PG Rent Alerter database by practising data retrieval, relationships, and rent/payment operations.

---

**Project:** PG Rent Alerter  
**Day:** 4  
**Status:** Completed