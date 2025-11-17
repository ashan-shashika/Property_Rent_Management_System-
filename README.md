# 📘 Property Rent Management System – DB Structure

This repository contains a Jupyter Notebook used to generate **fully synthetic** dataset files for a Property Rent Management System. All data is created programmatically using Python and does **not** include any real personal or property information.

---

## 🚀 Features

- Generates realistic **users**, **roles**, **units**, **unit details**, **viewing slots**, and **booking data**
- Uses **Faker** for artificial names, addresses, and descriptions
- Uses **NumPy** for controlled randomness and probability-based selections
- Outputs clean, structured **CSV files** ready for database import
- Designed for SQLite (DB Browser) or any relational database
- Demonstrates clean schema design and referential integrity

---

## 🛠️ Technologies Used

- Python  
- Faker  
- NumPy  
- pandas  
- Jupyter Notebook  
- SQLite / DB Browser  

---

## 🔐 Database Keys Overview

### 🔑 Primary Keys (PK)

| Table          | Primary Key |
|----------------|-------------|
| users          | user_id     |
| roles          | role_id     |
| units          | unit_id     |
| unit_details   | unit_id     |
| viewing_slots  | slot_id     |
| slot_bookings  | booking_id  |

---

### 🔗 Foreign Keys (FK)

| Table          | Foreign Key     | References              |
|----------------|------------------|--------------------------|
| user_roles     | user_id         | users(user_id)          |
| user_roles     | role_id         | roles(role_id)          |
| units          | owner_user_id   | users(user_id)          |
| unit_details   | unit_id         | units(unit_id)          |
| viewing_slots  | unit_id         | units(unit_id)          |
| viewing_slots  | owner_user_id   | users(user_id)          |
| slot_bookings  | slot_id         | viewing_slots(slot_id)  |
| slot_bookings  | user_id         | users(user_id)          |

_All foreign keys use **ON DELETE CASCADE** to automatically remove dependent records._

---

### 🧩 Composite Keys

| Table       | Composite Key       | Purpose                             |
|-------------|----------------------|-------------------------------------|
| user_roles  | (user_id, role_id)   | Prevents duplicate role assignments |
