# 🚀 Smart Elevator Control System

![alt text](diagram-export-11-04-2026-00_07_16.png)

## 📌 Overview

This project models a **Smart Elevator Control System** designed for large buildings like malls, hospitals, and office complexes.
It supports multiple buildings, elevators, zones, ride requests, and maintenance tracking.

---

## 🏢 Entities

### Infrastructure

* **BUILDING** – Stores building details
* **FLOOR** – Floors within a building
* **ZONES** – Logical grouping of floors
* **ELEVATOR_SHAFT** – Physical shaft structure
* **ELEVATOR** – Elevator assigned to a shaft and zone

---

### 🚦 Operations

* **FLOOR_REQUEST** – User-generated lift requests
* **RIDE_ASSIGNMENT** – Assigns requests to elevators
* **RIDE_LOG** – Stores ride history

---

### ⚙️ Monitoring

* **ELEVATOR_STATUS** – Real-time elevator state
* **MAINTENANCE_RECORD** – Maintenance tracking

---

## 🔗 Relationships (Simplified)

* One **Building** → many Floors, Zones, Shafts, Requests
* One **Shaft** → one Elevator
* One **Zone** → many Elevators
* One **Floor** → many Requests
* One **Request** → one Assignment and one Ride Log
* One **Elevator** → many Assignments, Rides, Status updates, Maintenance records

---

## 🎯 Features

* Multi-building support
* Zone-based elevator optimization
* Floor-level request tracking
* Ride assignment and logging
* Real-time elevator status monitoring
* Maintenance lifecycle tracking

---

## 💡 Design Highlights

* Separation of **static data** (building, elevator) and **dynamic data** (requests, rides)
* Efficient handling of high-rise buildings using **zones**
* Supports analytics through ride and maintenance history

---

## 🏁 Conclusion

A scalable and efficient backend design for managing elevator systems in modern infrastructure.
