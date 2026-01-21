

## 1. Why is db.json not suitable as a database for real projects?

Using a `db.json` file (or any flat file) as a database may work for small demos or practice projects, but it is not suitable for real-world applications due to several limitations:

### 🔴 Performance

* Every read or write operation requires loading the entire file into memory.
* As data grows, operations become slower and inefficient.

### 🔴 Scalability

* File-based storage cannot handle large datasets or high traffic.
* It does not support distributed systems or horizontal scaling.

### 🔴 Reliability

* If the file gets corrupted or deleted, all data can be lost.
* No built-in backup, recovery, or crash-handling mechanisms.

### 🔴 Concurrency Issues

* Multiple users writing at the same time can overwrite data.
* No proper locking or transaction support.

✅ Therefore, `db.json` is good for learning but not for production systems.

---

## 2. Ideal Characteristics of a Database System

A good database system does much more than just store data. It should provide the following:

### ✅ Performance

* Fast read and write operations even with large data volumes.

### ✅ Concurrency

* Multiple users should be able to access and modify data at the same time without conflicts.

### ✅ Reliability

* Data should not be lost even during system crashes or failures.

### ✅ Data Integrity

* Ensures data accuracy and consistency using constraints, validations, and rules.

### ✅ Scalability

* Should handle growing data and increasing users without performance degradation.

### ✅ Fault Tolerance

* Should continue working even if some components fail (using replication, backups, etc.).

---

## 3. Types of Databases and Their Use Cases

### 🔹 1. Relational Databases (SQL)

These store data in tables with rows and columns and use SQL for querying.

**Examples:** MySQL, PostgreSQL, Oracle, SQL Server

**Use Cases:**

* Banking systems
* E-commerce platforms
* School/college management systems
* Financial applications where data consistency is critical

---

### 🔹 2. Non-Relational Databases (NoSQL)

These store data in flexible formats like documents, key-value pairs, graphs, or columns.

**Examples:** MongoDB, Firebase, Redis, Cassandra

**Use Cases:**

* Social media apps
* Real-time chat applications
* Big data analytics
* Applications requiring fast scaling and flexible schemas

---

✅ Both types are used based on project requirements such as structure, scalability, and consistency needs.

---

✔️ End of File
