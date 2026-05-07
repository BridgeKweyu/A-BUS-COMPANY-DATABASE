 # 🚌 Nzali Bus Company — Database Documentation

> **File:** `BUS_COMPANY-1.accdb` — Microsoft Access Database  
> **Size:** ~13.5 MB  
> **Platform:** Microsoft Access (`.accdb` format — Access 2007 and later)

---

## 📖 Overview

This database manages the core operations of **Nzali Bus Company**, a transport business. It tracks the company's fleet of buses, drivers, routes, scheduled trips, passenger records, and ticket bookings. It also includes pre-built queries, forms, and reports for day-to-day operations and reporting.

---

## 🗄️ Database Schema

The database is organized around **5 core tables** with supporting queries, forms, and reports.

---

### 📋 Tables

#### 1. `BUSES`
Stores information about each bus in the fleet.

| Field | Description |
|---|---|
| `Bus ID` *(PK)* | Unique identifier for each bus |
| `Model` | Bus model (e.g., Mercedes, Isuzu, Mitsubishi, Toyota) |

---

#### 2. `DRIVERS`
Stores driver records.

| Field | Description |
|---|---|
| `Driver ID` *(PK)* | Unique identifier for each driver |

---

#### 3. `ROUTES`
Defines the routes operated by the company.

| Field | Description |
|---|---|
| `Route ID` *(PK)* | Unique identifier for each route |
| `Route Name` | Name/description of the route (e.g., Uthiru, Utero, Orangle, Bridge) |

---

#### 4. `TRIPS`
Records each scheduled trip, linking buses, drivers, and routes.

| Field | Description |
|---|---|
| `Trip ID` *(PK)* | Unique identifier for each trip |
| `Trip Date` | Date the trip was scheduled |
| `Bus ID` *(FK → BUSES)* | The bus assigned to the trip |
| `Route ID` *(FK → ROUTES)* | The route taken for the trip |
| `Driver ID` *(FK → DRIVERS)* | The driver assigned to the trip |

---

#### 5. `PASSENGERS`
Stores passenger contact and identity information.

| Field | Description |
|---|---|
| `Passenger ID` *(PK)* | Unique identifier for each passenger |
| `First Name` | Passenger's first name |
| `Last Name` | Passenger's last name |
| `Phone Number` | Passenger's contact number |

---

#### 6. `TICKETS`
Records each booking/ticket, linking passengers to trips.

| Field | Description |
|---|---|
| `Ticket ID` *(PK)* | Unique identifier for each ticket |
| `Trip ID` *(FK → TRIPS)* | The trip booked |
| `Passenger ID` *(FK → PASSENGERS)* | The passenger who booked |
| `Seat No` | Seat number assigned on the bus |
| `Amount Paid` | Fare amount paid for the ticket |

---

## 🔗 Entity Relationship Overview

```
BUSES ──────────────────┐
                        │ Bus ID
DRIVERS ────────────────┤
                        │ Driver ID
ROUTES ─────── Route ID ┤
                        ▼
                      TRIPS
                        │ Trip ID
                        ▼
                      TICKETS ◄──── PASSENGERS
                               Passenger ID
```

**Key relationships:**
- A **TRIP** is assigned one **BUS**, one **DRIVER**, and one **ROUTE**
- A **TICKET** belongs to one **TRIP** and one **PASSENGER**
- One trip can have multiple tickets (one per passenger/seat)

---

## 🔍 Queries

| Query Name | Description |
|---|---|
| `VIEW_PASSENGERS` | Lists passenger details alongside their ticket and trip information (Ticket ID, Passenger ID, First Name, Last Name, Seat No, Amount Paid) |
| `ROUTE_POPULARITY` | Aggregates ticket counts per route using `COUNT(TICKETS.[Ticket ID])`, useful for identifying the busiest routes |

There is also a revenue-related query that uses `SUM(TICKETS.[Amount Paid])` aggregated by trip date and route.

---

## 📝 Forms

| Form Name | Purpose |
|---|---|
| `BOOK_PASSENGER` | Form to record a new passenger ticket booking (captures Ticket ID, Passenger ID, Phone Number, Seat No, Amount Paid) |
| `DASHBOARD` | Main navigation/summary dashboard for the application |
| `TABLES` | View for browsing raw table data |

---

## 📊 Reports

| Report Name | Purpose |
|---|---|
| Trip/Bus Report | Displays trip details including Trip ID, Trip Date, Bus ID, Route ID, and Bus Model |
| Passenger Report | Passenger listing with booking details |

---

## 🚀 Getting Started

### Requirements
- Microsoft Access 2007 or later (to open `.accdb` files natively)
- Alternatively: [MDB Viewer Plus](https://www.alexnolan.net/software/mdb_viewer_plus.htm) (free, Windows) or LibreOffice Base

### Opening the Database
1. Clone or download this repository
2. Open `BUS_COMPANY-1.accdb` with Microsoft Access
3. Navigate using the **DASHBOARD** form for guided access, or use the left panel to browse tables, queries, forms, and reports directly

### Importing to Another System
If you want to migrate the data to a different database (e.g., MySQL, PostgreSQL, SQLite), you can:
1. Open the `.accdb` file in Microsoft Access
2. Export individual tables via **External Data → Export**
3. Or use a tool like [mdbtools](https://github.com/mdbtools/mdbtools) (Linux/macOS) to export to CSV

```bash
# Example using mdbtools (Linux)
mdb-tables BUS_COMPANY-1.accdb          # list all tables
mdb-export BUS_COMPANY-1.accdb BUSES    # export BUSES table as CSV
mdb-schema BUS_COMPANY-1.accdb          # export full schema as SQL
```

---

## 📁 Repository Structure

```
├── BUS_COMPANY-1.accdb    # Main Microsoft Access database file
└── README.md              # This documentation file
```

---

## 📌 Notes

- The database name referenced internally is **NZALI BUS COMPANY**
- Sample bus models recorded include: **Mercedes, Isuzu, Mitsubishi, Toyota**
- Sample route names include: **Uthiru, Utero, Orangle, Bridge, Mwendo, Muguka**
- The `.accdb` format is a binary file — use the tools above for version-control-friendly exports if you plan to track schema changes in Git

---
