# DAY 02 – DATABASE DESIGN

## Project
PG Rent Alerter

## Objective
To understand database design and identify the tables required for the PG Rent Alerter project.

## Main Database Tables
1. residents
2. rooms
3. beds
4. bed_assignments
5. rents
6. payments

## Important Concepts Learned
- Primary Key (PK)
- Foreign Key (FK)
- Table relationships
- Bed-based occupancy
- Historical bed assignments
- Monthly rent records
- Payment transaction records

## Important Business Rules
1. Each resident occupies an individual bed.
2. A bed cannot be assigned to two active residents at the same time.
3. When a resident leaves, preserve the old bed assignment.
4. Set the resident status to INACTIVE when they permanently leave.
5. Keep monthly rent records separate from payment records.
6. Preserve historical rent amounts even if the current rent changes.

## Day 2 Learning Outcome
Understood how to divide project information into database tables and how primary keys and foreign keys connect those tables.

**Status:** Completed
