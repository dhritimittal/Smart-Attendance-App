# Smart Attendance Management System

## Project Overview
The Smart Attendance Management System is a desktop-based application built to automate and streamline the attendance tracking process for educational institutions. It replaces manual roll-calling with a digitized, database-backed workflow, allowing for efficient record-keeping, real-time statistics, and comprehensive reporting.

## Advanced Java Features Implemented
This application demonstrates a strong understanding of Advanced Java Programming concepts, including:
* **MVC & DAO Architecture:** Clean separation of concerns using Data Access Objects (with Java Generics) to isolate SQL logic from the UI.
* **JDBC & SQLite Integration:** Persistent data storage using raw JDBC, leveraging `PreparedStatement` to prevent SQL injection and transaction management (`setAutoCommit(false)`) for batch processing.
* **Java Swing & Concurrency:** A robust graphical interface utilizing `JTabbedPane`, `JTable` with custom renderers, and `SwingWorker` to perform heavy database operations on background threads without freezing the Event Dispatch Thread (EDT).
* **Modern Java API (Java 8+):** Extensive use of the Stream API and Lambda expressions for data filtering and aggregation, alongside the `java.time.LocalDate` API for accurate temporal data handling.
* **File I/O (NIO):** Automated generation and export of attendance reports to CSV format using `BufferedWriter` and modern `java.nio.file.Paths`.
* **Custom Exception Handling:** Centralized error management using a custom `AttendanceException` class.

## Application Modules
1. **Authentication:** Secure login system differentiating between `ADMIN` and `TEACHER` roles, restricting sensitive operations.
2. **Dashboard:** A quick-glance UI providing live statistics on students, courses, and today's attendance records.
3. **Student & Course Management:** Full CRUD (Create, Read, Update, Delete) capabilities for managing the institution's roster and curriculum.
4. **Attendance Tracking:** A bulk-entry table interface to mark an entire class's presence or absence efficiently.
5. **Reporting:** Dynamic generation of attendance percentages and the ability to export raw data to `.csv` files for administrative use.

## Prerequisites
* Java Development Kit (JDK) 11 or higher
* Apache Maven

## Setup & Execution
1. Clone this repository.
2. Navigate to the project root directory.
3. Compile the project and download dependencies using Maven:
   ```bash
   mvn clean compile