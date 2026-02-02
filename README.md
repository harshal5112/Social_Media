# 🚀 JPA Relationships API – Spring Boot

A backend practice project focused on implementing **real-world JPA/Hibernate relationships** and understanding how complex entity mappings behave in production systems.

Built a small **Social Media style REST API** to design, test, and optimize One-to-One, One-to-Many, and Many-to-Many relationships with proper cascading and fetch strategies.

---

## ✨ Key Highlights

✔ Designed multiple interconnected entities  
✔ Implemented One-to-One, One-to-Many, Many-to-Many mappings  
✔ Bi-directional relationships with proper owning side handling  
✔ Cascade operations (ALL, PERSIST, REMOVE)  
✔ Lazy vs Eager loading optimization  
✔ Solved circular JSON issues using `@JsonIgnore`  
✔ Resolved Hibernate `StaleObjectStateException`  
✔ Built and tested REST APIs for all modules  
✔ Clean layered architecture (Controller → Service → Repository)

---

## 🛠 Tech Stack

- Java
- Spring Boot
- Spring Data JPA (Hibernate)
- H2 Database
- Maven
- Lombok

---

## 🧩 Architecture

```
Controller  →  Service  →  Repository  →  Database
```

- Controller → REST endpoints  
- Service → Business logic  
- Repository → JPA operations  
- Entity → Relationship mapping  

---

## ⚙️ Run Locally

```bash
git clone <https://github.com/harshal5112/Social_Media>
mvn spring-boot:run
```

H2 Console:
```
http://localhost:8080/h2-console
```

---

## 🎯 Outcome

This project helped me:

- Model relational databases correctly
- Implement complex entity relationships
- Understand cascading & fetch performance
- Handle real Hibernate edge cases
- Build production-style backend APIs

---

⭐ Clean implementation focused on **backend fundamentals + database design mastery**
