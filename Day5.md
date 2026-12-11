# PG Rent Alerter – Day 5 Report

## Today's Objective
Implement bed assignment and automatic room availability checking using SQL.

## Tasks Completed
1. Inserted the first bed assignment for resident Shivu.
2. Used LEFT JOIN to identify vacant beds.
3. Calculated occupied and vacant beds using COUNT() and GROUP BY.
4. Used CASE WHEN to display room availability.
5. Added three sample residents: Rahul, Kiran and Arun.
6. Assigned all four beds in Room 101.
7. Verified that Room 101 automatically changed to FULL.

## SQL Concepts Learned
- LEFT JOIN
- COUNT()
- GROUP BY
- CASE WHEN
- INSERT INTO
- IS NULL

## Final Room Availability

| Room | Total Beds | Occupied | Vacant | Status |
|---|---:|---:|---:|---|
| Bhadra (101) | 4 | 4 | 0 | FULL |
| Tunga (102) | 4 | 0 | 4 | AVAILABLE |
| Tunga Bhadra (103) | 5 | 0 | 5 | AVAILABLE |

## Challenge Result
Score: 3/3 (100%)

## Day 5 Outcome
Successfully implemented automatic room availability checking based on active bed assignments.

## Next Day
Continue PG Rent Alerter development with resident and bed assignment management.