# Employee Management System – Java Desktop Application

A modular and object-oriented Java-based desktop application developed for managing employee information at **Colombo Institute of Studies**. This project was created as part of the **Object Oriented Programming (CSE4006)** coursework under the **Higher Diploma in Computing and Software Engineering** program.

## 📌 Project Overview

This application is designed to streamline HR operations such as:

- Creating HR accounts (admin feature)
- Adding and managing departments and designations
- Adding and searching employee records
- Viewing and managing employee data in a structured way

The system is based on Java Swing and demonstrates robust implementation of Object-Oriented Programming (OOP) principles like encapsulation, inheritance, abstraction, and polymorphism.

## 🖥️ Technologies Used

- **Language:** Java
- **IDE:** NetBeans IDE 8.2+
- **UI:** Java Swing
- **Persistence:** File-based (no external DB)
- **OOP Concepts:** Abstraction, Inheritance, Encapsulation, Polymorphism
- **Tools:** Document Filters, DefaultTableModel, JOptionPane

## ⚙️ Key Features

### 🧑‍💼 Admin Panel

- Login authentication
- Create HR Manager or Assistant accounts
- Access HR menu interface

### 👨‍💼 HR Manager/Assistant Features

- Add new departments
- Add new designations
- Add new employees
- Search employees by EPF, name, department, or designation
- View all employee details
- Update dynamic dropdowns based on file data

### 🧪 OOP Principles Demonstrated

- **Encapsulation**: Private fields with public getters/setters
- **Abstraction**: Interface/abstract class usage for GUI and file handling
- **Inheritance**: GUI windows extend JFrame; shared interfaces
- **Polymorphism**: Overridden methods and dynamic GUI behavior

## 📁 Project Structure

```
/EmployeeManagementSystem
│
├── src/
│   ├── login_page.java
│   ├── Admin_Menu.java
│   ├── HR_Interface.java
│   ├── Add_Department.java
│   ├── Add_Designation.java
│   ├── Add_Employee.java
│   ├── Search_Employee.java
│   ├── FileHandler.java
│   └── FieldSize.java
├── Main.java
└── /data/                   # Text files storing HR, employee, department, designation info
```

## 📝 Installation & Usage

### Prerequisites

- Java SE Development Kit (JDK) 8 or higher
- NetBeans IDE 8.2 or higher
- OS: Windows/macOS/Linux

### Steps

1. Clone or download the repository
2. Open NetBeans → `File` → `Open Project` → Select the project folder
3. Run `Main.java` to launch the application

### Admin Credentials (for testing)

```
Username: sanjaya
Password: sanjaya
User Type: ADMIN
```

## 🧪 Sample Screens & Diagrams

- Use Case Diagram
- Class Diagram
- Sequence Diagrams for major use cases
- Screenshots of Login, Admin Menu, HR Menu, Add Employee, etc.
> *(See `/docs` or `/screenshots` folder if uploaded)*

## 🧠 Lessons Learned

- Full application design using core OOP concepts
- UI development with Swing
- Managing state using file-based persistence
- Abstraction and modularity in large-scale desktop apps

## 🛡️ License

This project is licensed under a custom license based on  
**CC BY-NC-ND 4.0**.

© 2025 Sanjaya Hewage (SP)

**You may:**
- View, use, and share for educational and personal purposes.

**You may not:**
- Commercially redistribute or modify the application without permission.

See the full `LICENSE` file for terms.

---

## 📬 Contact

For academic queries or collaboration:

- Email: [pethumhewage66@gmail.com](mailto:pethumhewage66@gmail.com)

---

> “Efficient HR Management through Object-Oriented Design – Experience the future of employee tracking at Colombo Institute of Studies.”
