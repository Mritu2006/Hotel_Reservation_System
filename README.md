# 🏨 Hotel Reservation System

A console-based Hotel Reservation System
developed using  Java, JDBC, and MySQL.
This project allows users to manage hotel room reservations through a simple menu-driven interface.

The system provides essential CRUD (Create, Read, Update, Delete) operations to efficiently manage guest reservations.

## 🚀 Features

- Reserve a Room: Add a new hotel reservation with guest details, room number, and contact number.
- View Reservations:** Display all existing reservations in a formatted table.
- Get Room Number: Retrieve a room number using the reservation ID and guest name.
- Update Reservations: Modify guest name, room number, and contact number.
- Delete Reservations: Remove an existing reservation using its reservation ID.
- Exit System: Safely exit the application.

## 🛠️ Technologies Used

- Programming Language:Java
- Database: MySQL
- Database Connectivity:JDBC (Java Database Connectivity)
- IDE: IntelliJ IDEA / Eclipse / VS Code

## 📋 Prerequisites

Before running this project, make sure you have:

- Java JDK installed.
- MySQL Server installed and running.
- MySQL Connector/J JDBC driver.
- Any Java IDE or terminal.

## ⚙️ Database Setup

Step 1: Create the database

CREATE DATABASE hotel_db;
USE hotel_db;


Step 2: Create the reservations table


CREATE TABLE reservations (
    reservation_id INT AUTO_INCREMENT PRIMARY KEY,
    guest_name VARCHAR(100) NOT NULL,
    room_number INT NOT NULL,
    contact_number VARCHAR(20) NOT NULL,
    reservation_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);


## ▶️ How to Run the Project

1. Clone this repository:
git clone https://github.com/your-username/Hotel-Reservation-System.git

2. Open the project in your preferred Java IDE.

3. Add the MySQL Connector/J JDBC driver to your project dependencies.

4. Update your database credentials in the Java source code:


private static final String url = "jdbc:mysql://localhost:3306/hotel_db";

private static final String username = "root";

private static final String password = "your_password";


5. Make sure your MySQL server is running and the database is created.

6. Compile and run HotelReservationSystem.java

## 🖥️ Application Menu


========== HOTEL MANAGEMENT SYSTEM ==========

1. Reserve a room
2. View Reservations
3. Get Room Number
4. Update Reservations
5. Delete Reservations
0. Exit

Choose an option:

## 📚 Concepts Learned

Through this project, I practiced:

- Java programming and OOP fundamentals.
- JDBC connectivity with MySQL.
- SQL queries and database operations.
- CRUD operations.
- Exception handling.
- Java Scanner for user input.
- Working with Statement and ResultSet.
- Database integration with Java applications.

## 🔮 Future Enhancements

- Implement PreparedStatement for secure database queries.
- Add user authentication and admin login.
- Prevent duplicate room bookings.
- Add room availability checking.
- Develop a graphical user interface (GUI).
- Add payment management functionality.

## 👨‍💻 Author
GitHub: https://github.com/Mritu2006

