

---

# 📘 Employee Management System (Java)

## 📌 Project Overview

The **Employee Management System** is a **console-based Java application** designed to manage employee records for a small company.
It demonstrates **Object-Oriented Programming concepts** and effective use of the **Object class methods** such as `equals()` and `toString()`.

The system allows HR to **add, view, update, delete, search, and analyze employees**, while ensuring **no duplicate employee IDs** are allowed.

---

## 🎯 Objectives

* Manage employee data efficiently using Java
* Prevent duplicate employee entries using logical equality
* Demonstrate real-world usage of:

  * `equals()` method
  * `toString()` method
* Practice CRUD operations using **arrays of objects**

---

## 🛠️ Technologies Used

* **Language:** Java
* **Concepts:**

  * Object-Oriented Programming (OOP)
  * Object Class (`equals()`, `toString()`)
  * Arrays of Objects
  * String Handling
  * Console-based input/output

---

## 👤 Employee Details

Each employee has the following attributes:

* `id` – Unique Employee ID
* `name` – Employee Name
* `department` – Department Name
* `salary` – Employee Salary

---

## ⚙️ Functional Features

### 1️⃣ Add Employee

* Stores employees in an array (maximum 20).
* Prevents duplicate employee IDs using overridden `equals()`.
* Displays all employees using overridden `toString()`.

### 2️⃣ Display All Employees

* Shows all stored employees with formatted details.

### 3️⃣ Update Employee

* Updates employee details (name, department, salary) using employee ID.

### 4️⃣ Delete Employee

* Deletes an employee by ID.
* Shifts remaining records to maintain array order.

### 5️⃣ Search Employee

* Searches for an employee by ID and displays details.

### 6️⃣ Count Employees by Department

* Counts employees belonging to a specific department.

### 7️⃣ Exit

* Safely exits the application.

---

## 🧠 Java Concepts Demonstrated

| Concept           | Usage                                 |
| ----------------- | ------------------------------------- |
| `equals()`        | Prevent duplicate employee IDs        |
| `toString()`      | Display employee details              |
| Encapsulation     | Private fields with controlled access |
| Arrays of Objects | Store and manage employees            |
| String Handling   | Department comparison                 |
| CRUD Operations   | Add, Read, Update, Delete             |

---

## 📋 Sample Console Output

```
Welcome to Employee Management System

1. Add Employee
2. Display All Employees
3. Update Employee
4. Delete Employee
5. Search Employee by ID
6. Count Employees by Department
7. Exit

Choose an option: 1

Enter Employee ID: 101
Enter Name: Alice
Enter Department: IT
Enter Salary: 50000
Employee added successfully!

Current Employees:
Employee[ID=101, Name=Alice, Department=IT, Salary=50000]
```

---

## 🧪 Validation Rules

* Employee ID must be **unique**
* Duplicate IDs are rejected
* All comparisons are done using **logical equality**, not reference equality

---

## 📂 Project Structure

```
EmployeeManagementSystem/
│
├── Employee.java
├── Solution.java
└── README.md
```

---

## 🚀 How to Run the Project

1. Compile the program:

   ```bash
   javac Solution.java
   ```

2. Run the application:

   ```bash
   java Solution
   ```

3. Follow the menu instructions in the console.

---

## ✅ Learning Outcomes

* Strong understanding of Java Object class
* Hands-on experience with `equals()` and `toString()`
* Real-world CRUD logic using arrays
* Improved confidence in Java console-based applications

---

## 🏁 Conclusion

This project serves as a **solid foundation** for understanding how Java objects behave in real applications.
It is especially useful for **placements, assessments, and interviews** where Object class concepts are frequently tested.

---


