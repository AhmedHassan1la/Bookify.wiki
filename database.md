# 🗄️ Database Documentation - Bookify

This page describes the database schema, relationships, and how to manage data in the Bookify project.

## ⚙️ Database Engine
* **Type:** SQL Server (Relational Database)
* **ORM:** Entity Framework Core
* **Approach:** Code First Migrations

## 📊 Main Tables & Schema
Below are the primary tables used in the system:

| Table Name | Description | Key Fields |
| :--- | :--- | :--- |
| **Books** | Stores book details | Id, Title, Author, ISBN, CategoryId |
| **Categories** | Book classifications | Id, Name, Description |
| **Users** | System users/Admin data | Id, UserName, Email, PasswordHash |
| **Subscribers** | People who rent books | Id, FullName, Email, NationalId |
| **Rentals** | Records of borrowed books | Id, BookId, SubscriberId, RentalDate, ReturnDate |

## 🔗 Relationships (ERD)
* **Category ↔ Books:** One-to-Many (One category can have many books).
* **Books ↔ Rentals:** One-to-Many (One book can be rented multiple times).
* **Subscribers ↔ Rentals:** One-to-Many (One subscriber can have multiple rental records).

## 🛠️ How to Update Database
If you make changes to the models, run the following commands in the **Package Manager Console**:

1. **Create a Migration:**
   `Add-Migration YourMigrationName`

2. **Update Database:**
   `Update-Database`