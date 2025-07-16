# 📁 Part 01 – Functions (Using ITI DB & Company DB)

This section outlines the required SQL Server user-defined functions to be implemented.

---

## 1. Scalar Function – Get Month Name
- **Input:** Date  
- **Output:** Month name of that date  

---

## 2. Multi-Statement Table-Valued Function – Range Between Two Numbers
- **Input:** 2 integers  
- **Output:** All values between them  

---

## 3. Table-Valued Function – Student Full Info
- **Input:** Student Number  
- **Output:** Full Name + Department Name  

---

## 4. Scalar Function – Student ID Message
- **Input:** Student ID  
- **Logic:**
  - If First + Last Name = NULL → "First name & last name are null"
  - If First Name = NULL → "first name is null"
  - If Last Name = NULL → "last name is null"
  - Else → "First name & last name are not null"

---

## 5. Function – Formatted Hiring Date
- **Input:** Integer format code  
- **Output:** Department Name + Manager Name + Hire Date (formatted)

---

## 6. Multi-Statement Table-Valued Function – Student Name Options
- **Input:** A string  
- **Output:**
  - `"first name"` → Student First Name  
  - `"last name"` → Student Last Name  
  - `"full name"` → Student Full Name (use ISNULL)

---

## 7. Function (Using MyCompany DB) – Employees in a Project
- **Input:** Project Number  
- **Output:** All employees working on that project

---

🛠️ You are expected to implement each function inside SQL Server Management Studio using `CREATE FUNCTION`.  
🧪 Don’t forget to test your functions with meaningful inputs.
