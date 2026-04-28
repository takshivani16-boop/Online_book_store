# 📊 Online Book Store Data Analysis (SQL Project)

## 📌 Project Overview
This project analyzes an online bookstore dataset using SQL to extract meaningful business insights.
It focuses on sales performance, customer behavior, and revenue trends.

---

## 🛠 Tools & Technologies
- MySQL
- MySQL Workbench

---

## 📂 Dataset Description
- Customers – customer details (name, city, country)
- Books – book information (title, genre, price, stock)
- Orders – transaction data (order date, quantity, customer_id, book_id)

---

## 🔗 Database Schema
Customers (1) → Orders ← (1) Books

---

## 🔍 Key Analysis Performed
- Top-selling books
- Total revenue calculation
- Best-performing genres
- Customer spending analysis
- Sales trend analysis

---

## 💻 Sample SQL Queries

### 🔹 Total Revenue
SELECT SUM(o.quantity * b.price) AS total_revenue
FROM Orders o
JOIN Books b ON o.book_id = b.book_id;

---

### 🔹 Best Performing Genre
SELECT b.genre, SUM(o.quantity) AS total_sales
FROM Orders o
JOIN Books b ON o.book_id = b.book_id
GROUP BY b.genre
ORDER BY total_sales DESC;

---

### 🔹 Highest Spending Customer
SELECT c.name, SUM(o.quantity * b.price) AS total_spent
FROM Customers c
JOIN Orders o ON c.customer_id = o.customer_id
JOIN Books b ON o.book_id = b.book_id
GROUP BY c.name
ORDER BY total_spent DESC
LIMIT 1;

---

## 📊 Key Insights
- Top books generate maximum revenue
- Some genres perform better than others
- High-value customers drive most sales
- Repeat customers are important

---

## 💡 Skills Demonstrated
- SQL (Basic to Advanced)
- JOIN operations
- Aggregate functions (SUM, COUNT)
- GROUP BY & HAVING
- Data analysis and problem solving

---

## 🚀 Future Improvements
- Add Power BI dashboard
- Use advanced SQL (window functions)
- Perform customer segmentation

---

## 📁 Project Files
- Dataset (CSV files)
- SQL queries
- PPT presentation

---

## 📬 Contact
Feel free to connect for feedback or collaboration.

---

⭐ If you like this project, give it a star on GitHub!
