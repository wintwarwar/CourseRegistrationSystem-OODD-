# CourseRegistrationSystem-OODD
A desktop-based University Course Registration System developed in Java using Swing and MySQL. The system provides separate interfaces for administrators, professors, and students to manage course registration and academic information.
**Features**
Administrator
Confirm course registrations
View student course registrations
Add and manage courses
Manage class schedules
Assign professors to courses
View grades
Professor
View assigned/managed courses
View students
Assign student grades
View teaching schedule
Student
Sign up and log in
View courses available for their semester
Register for courses
View personal class schedule
View grades
View personal information
**Technologies Used**
Language: Java
GUI: Java Swing
Database: MySQL
Database Connectivity: JDBC
IDE project format: Eclipse

**Project Structure**

UniversityCourseRegistrationSystem/
├── src/
│   ├── Home/
│   ├── administrator/
│   ├── login/
│   ├── professor/
│   └── student/
├── bin/                 # Compiled class files (included in the project archive)
├── .classpath
└── .project

**Requirements**
Before running the application, make sure you have:
Java JDK installed
MySQL Server installed and running
MySQL Connector/J added to the project's build path
An Eclipse IDE (or another Java IDE that supports Java projects)

**Database Configuration**
The application connects to a local MySQL database using the following connection settings in the Java source files:
Database: University
Host:     localhost
Port:     3306
Username: root
Password: 1234

**Important**: These are the connection values currently written in the project source code. Update the JDBC connection settings in the relevant Java files to match your own MySQL configuration. For a real deployment, do not keep database credentials hard-coded in source code.
The provided project archive does not include a standalone SQL database script. You will need to create and populate the University database with the tables and fields expected by the application before running it.
**How to Run**
Install and start MySQL Server.
Create and configure the University database and its required tables.
Open Eclipse.
Select File → Import → Existing Projects into Workspace.
Choose the extracted UniversityCourseRegistrationSystem project folder.
Add MySQL Connector/J to the project's build path:
Right-click the project.
Select Build Path → Configure Build Path.
Add the MySQL Connector/J JAR under Libraries.
Check that the database connection settings in the source code match your MySQL setup.
Open src/Home/Home.java.
Run Home.java as a Java Application.
The application starts at the welcome screen. Select Enter System to proceed to the login and role-selection screens.
**Notes**
The project uses Java Swing windows for its graphical user interface.
Database operations are performed through JDBC.
A working MySQL database and the expected schema are required for database-related features.
Login details and database setup data are not documented in the source archive; configure them for your own environment.
**Project Purpose**
This project demonstrates a university course registration workflow with role-based interfaces for administrators, professors, and students.
