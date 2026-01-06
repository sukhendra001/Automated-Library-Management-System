# Automated Library Management System

## 📌 Project Overview
The Automated Library Management System is a Java-based desktop application developed to automate and manage core library operations efficiently.  
The system includes a **secure Admin Login module**, ensuring that only authorized users can access and manage library data.

This application is currently designed as an **Admin-only system**, providing centralized control over books and staff records using a MySQL database.

---

## 🖥️ Application Type
- Desktop Application  
- Admin-based Secure System  

---

## 🔐 Login System
- Admin login authentication using database credentials
- Unauthorized users cannot access the system
- Login validation implemented using JDBC and MySQL
- Admin details stored securely in the database

---

## 🚀 Features
- Admin login system
- View available books
- Add new books
- Remove books from the library
- Manage staff details
- Remove staff records
- Edit admin information
- Real-time database operations using JDBC
- User-friendly GUI built with Java Swing

---

## 🛠️ Technology Stack
- **Programming Language:** Java  
- **GUI Framework:** Java Swing  
- **Database:** MySQL  
- **Database Connectivity:** JDBC  
- **IDE Used:** NetBeans  

---

## 🗄️ Database Details
- **Database Name:** `library`

### Tables Used:
- `admin` – stores admin login credentials and details  
- `books` – stores book information  
- `staffs` – stores library staff data  

---

## ▶️ How to Run the Project
1. Clone the repository:
   ```bash
   git clone https://github.com/sukhendra001/Automated-Library-Management-System.git
2. Open the project in NetBeans IDE.

3. Create a MySQL database named library.

4. Create the required tables:

    admin
    books
    staffs

5. Update database credentials in the code:
   String url = "jdbc:mysql://localhost:3306/library";
   String user = "root";
   String password = "your_password";

6. Add the MySQL JDBC Driver to project libraries.

7. Run the Login Page class to start the application.

8. ## 📷 Screenshots

### 🔐 Admin Login
![Admin Login](screenshots/login.png)

### 📊 Dashboard
![Dashboard](screenshots/dashboard.png)

### 📘 Available Books
![Available Books](screenshots/book_available.png)

### ➕ Add Book
![Add Book](screenshots/add_book.png)

### ❌ Remove Book
![Remove Book](screenshots/remove_book.png)

### 👨‍💼 Staff Details
![Staff Details](screenshots/staff_details.png)

### ➕ Add Staff
![Add Staff](screenshots/add_staff.png)

### ✏️ Edit Admin
![Edit Admin](screenshots/edit_admin.png)


