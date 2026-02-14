Inventory Management Database (SQLite)

A relational inventory management system built using SQLite, demonstrating schema design, data integrity, business rules, views, indexing, and trigger-based validation.

This project simulates a small-scale inventory backend with stock tracking, low-stock reporting, and enforced business constraints.

Features

Relational schema with foreign key constraints

Normalised table structure

Indexed columns for performance

Stock calculation using SQL aggregation

Low-stock reporting via SQL views

Business rule enforcement using triggers

Append-only stock movement model

Error handling via trigger-based validation

Database Structure
Tables

categories – Product categories

suppliers – Supplier records

products – Product catalogue

stock_movements – Inventory transaction log (IN / OUT)

Relationships

Products belong to categories

Products can be linked to suppliers

Stock movements reference products

Foreign key constraints enforced

Business Logic
Stock Calculation

Stock on hand is calculated dynamically:

IN movements increase quantity

OUT movements decrease quantity

Aggregated using SUM() with CASE logic

Implemented via:

vw_stock_on_hand view

vw_low_stock view

Data Integrity

The system enforces:

No negative stock levels

No updates to stock movement records

No deletion of stock movement records

Movement types restricted to IN or OUT

These are enforced using SQLite triggers with RAISE(ABORT).

Example Queries

View current stock:

SELECT * FROM vw_stock_on_hand;


View low stock items:

SELECT * FROM vw_low_stock;


Insert stock movement:

INSERT INTO stock_movements (product_id, movement_type, quantity, note)
VALUES (1, 'IN', 50, 'Initial stock');

Project Structure
inventory-management-database/
│
├── database/
├── scripts/
│   ├── 01_schema.sql
│   ├── 02_seed_data.sql
│   └── 03_queries.sql
├── docs/
└── README.md

Skills Demonstrated

Relational database design

SQL (DDL & DML)

Constraints and indexing

Views and aggregation logic

Trigger-based business rule enforcement

Backend data modelling principles

Purpose

This project was built as part of backend skill development to strengthen practical database design and SQL implementation skills relevant to graduate software engineering roles.
