# Database Basics: Entities and Relationships

## Introduction
**Entities** and **relationships** are the building blocks of an **Entity-Relationship (ER) model**. They help us structure and organize data in a database.

---

## 1. Entities
Entities are **real-world objects or concepts** that can be uniquely identified.

### Key Points:
- **What it is**: A "thing" like a person, place, or object.
- **Examples**: `Customer`, `Product`, `Order`.
- **In a Database**:
  - Represented as a **table**.
  - Each **row** is an instance of the entity.
  - Each **column** is an **attribute** (e.g., `first_name`, `last_name`).

### Inside a Table:
- **Primary Key (PK)**:
  - A **unique, not null** identifier for each record.
  - Example: `UserID` in a `Users` table.
  - Hard to change, especially with many relationships.
  - Tip: Use a **Surrogate Key** (e.g., auto-incremented number or UUID) for simplicity.
- **Foreign Key (FK)**:
  - A column that **refers to a primary key** in another table.
  - Example: `OrderID` in an `Orders` table referring to `UserID` in `Users`.

---

## 2. Relationships
Relationships define how entities **connect** or **interact** with each other.

### Key Points:
- **What it is**: A link between two or more entities.
- **Examples**:
  - A `Customer` places an `Order`.
  - A `Product` belongs to a `Category`.
- **In a Database**:
  - Implemented using **foreign keys**.
  - Example: `UserID` in `Orders` links to `UserID` in `Users`.

---

## 💡 Pro Tip: Surrogate Key
A **surrogate key** is an **artificial key** used to uniquely identify records in a table.

### Why Use It?
- **No Business Meaning**: Not tied to real-world data (e.g., auto-incremented numbers or UUIDs).
- **Stable**: Doesn’t change, even if other data changes.
- **Simple**: Easier to manage than complex natural keys.

### Example:
- Instead of using `Email` as a primary key, use a surrogate key like `UserID`.

## Summary
- **Entities**: Tables with rows (records) and columns (attributes).
- **Relationships**: Connections between tables using foreign keys.
- **Surrogate Key**: A system-generated, unique identifier for simplicity and stability.

--- 
## References
* [Video from Otávio Miranda](https://youtu.be/lHYV_H1526Q?si=qvXYcIKUFyGbU--F)