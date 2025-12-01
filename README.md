# Student Management System (Java Console Application)

A feature-rich Java OOP-based Student Management System that supports adding, deleting, updating, searching, and managing student academic records.
This program demonstrates abstraction, inheritance, interfaces, encapsulation, dynamic data structures, and menu-driven interaction.

🚀 Features
👤 Student Operations

Add a new student

Delete an existing student

Update full student details

Update only marks (auto recalculates grade)

Search student by roll number

View all students

🧠 Concepts Used

Abstract classes (Person)

Inheritance (Student extends Person)

Interfaces (RecordActions)

Encapsulation (private attributes + getters/setters)

Collections Framework (LinkedHashMap, ArrayList)

Menu-driven CLI interaction

📝 Grade Criteria
Marks	Grade
≥ 90	A
≥ 75	B
≥ 60	C
< 60	D
▶️ How to Run

Compile the Java file:

javac StudentManagementApp.java


Run the application:

java StudentManagementApp

📌 Menu Options

You will see the following menu:

1. Add Student
2. Delete Student
3. Update Student
4. Marks Update
5. Search Student
6. View All Students
7. Exit

📂 Project Structure

Person (abstract class)
Stores basic attributes: name, email.
Forces subclasses to implement displayInfo().

Student (inherits Person)
Holds roll no, course, marks, grade.
Automatically calculates grade via private method calc().

RecordActions (interface)
Defines actions like add, delete, search, update, view.

StudentManager
Implements the interface using a LinkedHashMap for ordered storage.

StudentManagementApp (main)
Provides interactive menu-based operations.

🖥 Output Example
1.Add 2.Delete 3.Update 4.MarksUpdate 5.Search 6.ViewAll 7.Exit
Choose: 1
Roll: 101
Name: John
Email: john@gmail.com
Course: BCA
Marks: 92
Added
