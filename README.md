# 🍕 IDC Pizza – SQL Mini Project  
### **Data Analysis Using SQL | Foundation to Joins (Up to Day 15)**

---

## 📌 **Project Overview**

This mini project is part of my **21-Day SQL Challenge**, where I stepped into the role of a **Data Analyst at IDC Pizza**.  
The goal was to work with raw pizza sales data and apply SQL concepts learned so far — from database creation to multi-table joins — to uncover meaningful business insights.

---

## 🗂️ **Database Structure**

### **1. pizza_types**
| Column | Description |
|--------|-------------|
| pizza_type_id | Unique identifier for each pizza type |
| name | Pizza name |
| category | Category such as Classic, Veggie, Chicken, Supreme |
| ingredients | Description of ingredients |

### **2. pizzas**
| Column | Description |
|--------|-------------|
| pizza_id | Unique pizza identifier (includes size code) |
| pizza_type_id | Foreign key linking to pizza_types |
| size | Size of pizza (S, M, L, XL, XXL) |
| price | Price of that pizza-size combination |

### **3. orders**
| Column | Description |
|--------|-------------|
| order_id | Unique order number |
| date | Order date |
| time | Order time |

### **4. order_details**
| Column | Description |
|--------|-------------|
| order_details_id | Unique detail record |
| order_id | Links to orders table |
| pizza_id | Links to pizzas table |
| quantity | Number of pizzas ordered |

---

## 🧠 **SQL Concepts Applied**

### ✔️ Database creation and table design  
### ✔️ Filtering with `WHERE`, `IN`, `BETWEEN`, `LIKE`, `AND/OR/NOT`  
### ✔️ Aggregations:  
- `SUM`, `AVG`, `COUNT`, `MIN`, `MAX`  
- `GROUP BY` and `HAVING`  

### ✔️ Joins:
- `INNER JOIN`  
- `LEFT JOIN`  
- `RIGHT JOIN`  
- `SELF JOIN`  
- Multi-table joins  

### ✔️ Data cleaning:
- `DISTINCT`  
- Handling `NULL` values  
- Using `COALESCE`  

---

## 🔍 **Analysis Performed**

### **Phase 1: Foundation & Inspection**
- Created the full database schema  
- Loaded all tables  
- Basic inspection of rows & structure  

### **Phase 2: Filtering & Exploration**
- Identified most expensive pizza sizes  
- Used patterns to filter pizza names  
- Explored menu categories  
- Found orders within specific date/time ranges  

### **Phase 3: Sales Performance**
- Top-selling pizzas  
- Highest revenue categories  
- Day & hour-level sales trends  
- Self-Join to compare prices between different pizza sizes  
