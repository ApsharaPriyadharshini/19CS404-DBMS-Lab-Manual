# ER Diagram Workshop – Submission Template

## Objective
To understand and apply ER modeling concepts by creating ER diagrams for real-world applications.

## Purpose
Gain hands-on experience in designing ER diagrams that represent database structure including entities, relationships, attributes, and constraints.

---

# Scenario A: City Fitness Club Management

**Business Context:**  
FlexiFit Gym wants a database to manage its members, trainers, and fitness programs.

**Requirements:**  
- Members register with name, membership type, and start date.  
- Each member can join multiple programs (Yoga, Zumba, Weight Training).  
- Trainers assigned to programs; a program may have multiple trainers.  
- Members may book personal training sessions with trainers.  
- Attendance recorded for each session.  
- Payments tracked for memberships and sessions.

### ER Diagram:
<img width="1010" height="676" alt="image" src="https://github.com/user-attachments/assets/32fed578-04e8-4115-b60f-91a08408f542" />


### Entities and Attributes

<img width="972" height="281" alt="image" src="https://github.com/user-attachments/assets/f79aaffb-f421-4ac8-90e8-99a6e1581214" />

### Relationships and Constraints
<img width="827" height="307" alt="image" src="https://github.com/user-attachments/assets/9d1c9976-c74e-4042-8283-ddb611ad15f7" />
           |            |               |       |

### Assumptions
- A member can join multiple programs.
- Trainers can be assigned to multiple programs.
- Personal training sessions always involve one trainer and one member.
 
 

---

# Scenario B: City Library Event & Book Lending System

**Business Context:**  
The Central Library wants to manage book lending and cultural events.

**Requirements:**  
- Members borrow books, with loan and return dates tracked.  
- Each book has title, author, and category.  
- Library organizes events; members can register.  
- Each event has one or more speakers/authors.  
- Rooms are booked for events and study.  
- Overdue fines apply for late returns.

### ER Diagram:
<img width="868" height="842" alt="image" src="https://github.com/user-attachments/assets/f9c5c7fd-bb4d-4c10-8659-26ae35bc4380" />


### Entities and Attributes

<img width="851" height="280" alt="image" src="https://github.com/user-attachments/assets/5bfeeac9-960a-48b4-9d79-b518ba7d8612" />


### Relationships and Constraints
<img width="826" height="245" alt="image" src="https://github.com/user-attachments/assets/76fbd8bd-eeff-42ac-8f2b-a7edbbea82bb" />


### Assumptions
- A member can borrow multiple books, but each loan entry is for one book at a time.
- FineAmount is calculated separately and stored in the Loan entity.
- A room can host many events but an event can take place in only one room.

 

---

# Scenario C: Restaurant Table Reservation & Ordering

**Business Context:**  
A popular restaurant wants to manage reservations, orders, and billing.

**Requirements:**  
- Customers can reserve tables or walk in.  
- Each reservation includes date, time, and number of guests.  
- Customers place food orders linked to reservations.  
- Each order contains multiple dishes; dishes belong to categories (starter, main, dessert).  
- Bills generated per reservation, including food and service charges.  
- Waiters assigned to serve reservations.

### ER Diagram:
<img width="952" height="625" alt="image" src="https://github.com/user-attachments/assets/c1eba71a-783d-4c91-913a-cf4564c39ed2" />


### Entities and Attributes

<img width="872" height="283" alt="image" src="https://github.com/user-attachments/assets/ac2f75e2-3ccb-4c02-9eae-24e501060111" />


### Relationships and Constraints

<img width="698" height="271" alt="image" src="https://github.com/user-attachments/assets/ad9dcf50-7e71-4cec-99b0-df3c85832c4b" />


### Assumptions
- A customer may or may not make a reservation before ordering.
- Each order contains one dish per entry (multiple dishes = multiple order entries).
- Billing is done per reservation, not per individual order.
- A waiter can serve multiple orders but an order is handled by exactly one waiter.



---

## Instructions for Students

1. Complete **all three scenarios** (A, B, C).  
2. Identify entities, relationships, and attributes for each.  
3. Draw ER diagrams using **draw.io / diagrams.net** or hand-drawn & scanned.  
4. Fill in all tables and assumptions for each scenario.  
5. Export the completed Markdown (with diagrams) as **a single PDF**
