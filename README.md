# 💊 Pharmacy Management System — Database System 2 Project (IST207)

**Egyptian Russian University — Faculty of Management, Economic and Business Technology**
Group 6 | Supervised by Lecturer Assistant Reham Abdallah & Dr. Ghada Nabil

A full relational database design and implementation for a pharmacy management platform, covering the complete database lifecycle: requirements gathering → ERD → normalized schema mapping → SQL implementation → advanced querying → views, stored procedures, and triggers.

## 📋 Overview

The system models the core entities of a pharmacy ecosystem — **patients, doctors, employees, suppliers, insurance providers, drugs, drug companies, and inventory** — and the relationships between them (orders, bills, prescriptions, supply chains).

## 🧩 Key Features

- **ERD Design**: Full entity-relationship diagram with super/sub-type entities (`Person` → `Employee`, `Doctor`, `Patient`, `Supplier`) and multi-valued attributes (address, phone).
- **Normalized Relational Schema**: Mapped from the ERD into 18+ tables, handling multi-valued attributes, weak entities, and many-to-many relationships via junction tables (e.g. `pharmacy_inventory_drug`, `supplier_drug`).
- **DDL**: Complete `CREATE TABLE` statements with primary/foreign key constraints.
- **DML**: Seed data across all tables (patients, doctors, orders, bills, prescriptions, drugs, inventory).
- **DQL**: 10+ multi-table JOIN queries and nested subqueries for business reporting (e.g. revenue per employee, prescriptions per doctor, discounts, insurance coverage).
- **Views**: Reusable views for drug info, prescription details, inventory info, and supplier info.
- **Stored Procedures**: Parameterized procedures for adding people, retrieving doctors by specialization, updating salaries, and fetching orders by patient.
- **Triggers**: `AFTER INSERT` / `AFTER DELETE` triggers on the drugs table for automatic audit logging.

## 🗂️ Repository Structure

```
├── 01_requirements.sql        -- Business requirements & rules
├── 02_erd.png                 -- Entity-Relationship Diagram
├── 03_schema_mapping.sql      -- ERD-to-relational mapping
├── 04_ddl.sql                 -- Table creation (DDL)
├── 05_dml_seed_data.sql       -- Sample data (DML)
├── 06_dql_queries.sql         -- Joins & nested queries (DQL)
├── 07_views.sql                -- Views
├── 08_stored_procedures.sql   -- Stored procedures
├── 09_triggers.sql            -- Audit triggers
└── Pharmacy_Management_System_Report.pdf  -- Full project report
```

## 🛠️ Tech Stack

`SQL Server` · `T-SQL` · `Software Ideas Modeler` (ERD design)

## 👥 Team

- Alhosna Ezzat Elshenawy
- Mariam Tamer Mohammed
- Eriny Daood Zakaria
- Mariem Hany Monir
- Ahmed Ebrahim Ahmed

## 📄 License

Academic project — Egyptian Russian University, 2024.
