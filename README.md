
# AI Expense Tracker (Microservices Architecture)

A distributed AI-powered expense tracking system built using **Java Spring Boot**, **Python**, **Kafka**, and **Kong API Gateway**.

---

## 🧩 Microservices Overview

- **[Auth Service](https://github.com/OM-TIWARI123/AuthService)**  
  Handles user authentication and authorization. Publishes user details to Kafka for downstream services.

- **[User Service](https://github.com/OM-TIWARI123/UserService)**  
  Consumes user data from Kafka and manages user profiles and related information.

- **[DS Service (LangChain + Python)](https://github.com/OM-TIWARI123/ds_service)**  
  Processes raw bank debit/credit messages using LangChain AI, converts them into structured JSON, and pushes to Kafka.

- **[Expense (Ledger) Service](https://github.com/OM-TIWARI123/ledger_Service)**  
  Consumes transaction data from Kafka, stores expenses in MySQL, and supports CRUD operations for expense management.

- **[Config / Gateway Service](https://github.com/OM-TIWARI123/exemsesde)**  
  Contains configuration files and setup for **Kong API Gateway** to route requests across services.

---

Each service runs independently and communicates asynchronously via **Apache Kafka**.
