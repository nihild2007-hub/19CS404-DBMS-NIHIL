24001990
19CS404-DBMS-Lab-Manual
Repository navigation
Code
Pull requests
Agents
Actions
Projects
Security and quality
Insights
You’re making changes in a project you don’t have write access to. Submitting a change will write it to a new branch in your fork nihild2007-hub/19CS404-DBMS-NIHIL, so you can send a pull request.
19CS404-DBMS-Lab-Manual/Experiment1_ER_Diagram
/
problem_statement.md
in
main

Edit

Preview
Indent mode

Spaces
Indent size

2
Line wrap mode

Soft wrap
Editing problem_statement.md file contents
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51
52
53
54
55
56
57
58
59
60
61
62
63
64
65
66
# ER Diagram Workshop – Submission Template

## Objective
To understand and apply ER modeling concepts by creating ER diagrams for real-world applications.

## Purpose
Gain hands-on experience in designing ER diagrams that represent database structure including entities, relationships, attributes, and constraints.

---


##  Scenario C: Restaurant Table Reservation & Ordering

###  Business Context
A popular restaurant wants to manage *reservations, orders, and billing*.

###  Requirements
- Customers can *reserve tables* or walk in.  
- Each reservation includes *date, time, number of guests*.  
- Customers place *food orders linked to reservations*.  
- Each order contains *multiple dishes; dishes belong to **categories* (starter, main, dessert).  
- *Bills* generated per reservation, including food and service charges.  
- *Waiters* assigned to serve reservations.  

###  ER Diagram
<img width="4512" height="2190" alt="erdplus" src="https://github.com/user-attachments/assets/d5af98b1-09fe-4d32-b84a-dca4a6968459" />

###  Entities and Attributes
| Entity    | Attributes (PK, FK) | Notes |
|-----------|----------------------|-------|
| Customer  | CustomerID (PK), Name, Contact | Makes reservations |
| Reservation | ReservationID (PK), Date, Time, Guests, CustomerID (FK), TableID (FK) | Booking info |
| Table     | TableID (PK), Capacity, Location | Dining tables |
| Order     | OrderID (PK), ReservationID (FK), Time | Linked to reservations |
| Dish      | DishID (PK), Name, Category, Price | Ordered item |
| OrderDetail | OrderID (FK), DishID (FK), Quantity | Resolves M:N |
| Bill      | BillID (PK), ReservationID (FK), Amount, ServiceCharge | Final payment |
| Waiter    | WaiterID (PK), Name | Assigned to reservations |

###  Relationships and Constraints
| Relationship | Cardinality | Participation | Notes |
|--------------|-------------|---------------|-------|
| Customer–Reservation | 1:N | Partial | A customer can have multiple reservations |
| Reservation–Table | 1:1 | Total | One reservation per table |
| Reservation–Order | 1:N | Total | Orders linked to reservation |
| Order–Dish | M:N | Total | Resolved using OrderDetail |
| Reservation–Bill | 1:1 | Total | One bill per reservation |
| Reservation–Waiter | 1:1 | Partial | Assigned waiter |

###  Assumptions
- Each reservation *occupies one table* only.  
- Bills always generated *per reservation*.  
- Service charges fixed percentage (not modeled).  

---
##  Instructions for Students
1. Complete *all three scenarios (A, B, C)*.  
2. Identify *entities, relationships, and attributes* for each scenario.  
3. Draw ER diagrams using *draw.io / diagrams.net* (or hand-drawn & scanned).  
4. Fill in *Entities, Relationships, Assumptions* tables.  
5. Export the completed Markdown (with diagrams) as a *single PDF*.  

---

  End of Submission Template

Use Control + Shift + m to toggle the tab key moving focus. Alternatively, use esc then tab to move to the next interactive element on the page.
No file chosen
Attach files by dragging & dropping, selecting or pasting them.
