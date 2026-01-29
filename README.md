# 🚀 Social Media Backend – Spring Boot + JPA

A production-style **Social Media Backend Application** built using **Java, Spring Boot, Hibernate, and H2 Database**.

This project focuses on implementing real-world backend engineering concepts such as complex entity relationships, cascading operations, fetch strategies, and clean REST API architecture — instead of just basic CRUD.

---

## 🎯 Project Overview

Designed and developed a scalable backend system that models real-world relational data including users, roles, posts, carts, orders, payments, and addresses using Spring Data JPA.

The goal was to gain hands-on experience with database relationships and Hibernate internals used in production systems.

---

## 🚀 Key Implementations

- Designed normalized relational database schema
- Implemented One-to-One relationships
- Implemented One-to-Many & Many-to-One mappings
- Implemented Many-to-Many associations using Join Tables
- Built bi-directional relationships using mappedBy
- Configured Cascade operations (PERSIST, REMOVE, ALL)
- Optimized performance using Lazy & Eager Fetch strategies
- Resolved circular JSON references using @JsonIgnore
- Handled Hibernate StaleObjectStateException
- Managed nested entity persistence with transactions
- Developed RESTful APIs with proper layering
- Followed clean architecture (Controller → Service → Repository)

---

## 🏗️ Database / ER Design

### Core Entities

- Users
- Roles
- Posts / Social data
- Cart & CartItems
- Orders & OrderItems
- Products & Categories
- Payments
- Addresses

### Concepts Practiced

- Foreign Keys
- Join Tables
- Normalization
- Relationship Mapping
- Bidirectional Associations
- Multi-entity Transactions

---

## 🖼️ ER Diagram

<img width="817" height="856" alt="Image" src="https://github.com/user-attachments/assets/f1ca957d-1e8e-411a-9fc3-c1116121aa37" />


---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| Java | Core language |
| Spring Boot | Backend framework |
| Spring Data JPA | ORM layer |
| Hibernate | ORM implementation |
| H2 Database | Development & testing database |
| Maven | Build tool |
| Postman | API testing |

---

## 📂 Project Structure

controller → REST APIs

service → business logic

repository → database operations (JPA)

entity → database models

config → configuration files


