# 🎧 Audiobooks Platform API

A fully functional, high-performance RESTful Web API designed for an e-commerce platform dedicated to audiobooks. This project focuses on complex database relationships, standardized communication, and robust monitoring.

---

## 🛠 Tech Stack & Core Features

* **Framework:** ASP.NET Core 8 (Web API)
* **Database:** **SQL Server** managed via **Entity Framework Core**.
* **ORM Sophistication:** Utilized **EF Core Fluent API** to design and maintain complex relational schemas:
    * **1:N (One-to-Many):** User to Order management.
    * **N:M (Many-to-Many):** Order to Product (Audiobook) relationships with optimized junction tables.
* **Global Exception Handling:** Implemented a centralized middleware to standardize API responses, ensuring proper **HTTP Status Codes** (404, 401, 403, 500) for all edge cases.
* **Logging & Monitoring:** Integrated **Serilog** for comprehensive file-based event logging, enabling real-time application health monitoring and error tracking.

---

## 🏗 Database Architecture

The system is built on a relational foundation designed for scalability:
- **Identity:** Secure user management and profile data.
- **Catalog:** Audiobooks, Authors, and Categories with optimized search indexes.
- **Sales Engine:** Complex ordering logic that handles multiple items per transaction.

---

## 🚀 Key Implementation Highlights

### 1. Standardized API Responses
Instead of messy `try-catch` blocks in every controller, I implemented a **Global Exception Middleware**. This ensures that the client always receives a clean, predictable JSON response even if something goes wrong on the server.

### 2. Fluent API Configuration
Used Fluent API over Data Annotations to keep Domain Models "clean" and handle complex database constraints like `OnDelete: Cascade` or `Many-to-Many` mapping without polluting the entities.

### 3. Professional Logging with Serilog
Configured structured logging to track:
- Unexpected runtime errors.
- Performance bottlenecks.
- Critical business events (e.g., failed payments or unauthorized access attempts).

---

## 💻 Setup Instructions

1. **Clone the Project:**
   ```bash
   git clone [https://github.com/yourusername/AudiobooksAPI.git](https://github.com/yourusername/AudiobooksAPI.git)
