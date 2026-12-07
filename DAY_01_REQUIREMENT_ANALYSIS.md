# PG RENT ALERTER
## DAY 01 – REQUIREMENT ANALYSIS

### 1. Project Name
PG Rent Alerter

### 2. Problem Statement
PG owners currently manage resident details, room allocation, monthly rent and payment records manually. Maintaining these records in notebooks is difficult and can lead to missed rent payments, forgotten due dates and difficulty tracking vacant beds.

PG Rent Alerter aims to simplify and automate these activities.

### 3. Main Users
1. PG Owner
2. Residents

### 4. Project Modules

**Module 1 – Resident Management**
- Add residents
- View resident details
- Update resident information
- Mark residents as inactive when they leave

**Module 2 – Room and Bed Management**
- Add rooms
- Manage individual beds
- Assign beds to residents
- Check occupied and vacant beds

**Module 3 – Rent Management**
- Generate monthly rent records
- Set rent amounts
- Set rent due dates
- Track pending and overdue rent

**Module 4 – Payment Management**
- Record rent payments
- Store payment date and method
- Maintain payment history
- Track payment status

**Module 5 – Notification Management**
- Send reminders two days before rent due dates
- Notify owners about upcoming and current due payments
- Send payment confirmations
- Send overdue reminders

**Module 6 – Reports**
- Monthly rent collection
- Pending rent details
- Resident payment history
- Monthly income
- Occupied and vacant beds

### 5. Business Rules
1. A resident cannot be assigned to an occupied bed.
2. If a room is full, suggest other rooms with vacant beds.
3. Only full rent payments are accepted.
4. Late payments are accepted and marked as paid late.
5. Residents receive reminders two days before the due date.
6. Previous rent records must remain unchanged when rent increases.
7. Historical resident and bed assignment records must be preserved.

### 6. Technology Roadmap
- Core Java
- MySQL
- JDBC
- Servlets and JSP
- Hibernate
- Spring Boot
- HTML, CSS and JavaScript

### 7. Day 01 Completion
Requirement analysis completed. Identified the project problem, users, modules, business rules and technology roadmap.