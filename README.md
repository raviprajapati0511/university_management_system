# University Management System

A desktop-based console application designed in C++ utilizing Object-Oriented Programming (OOP) principles to streamline and manage data tracking for both students and teaching faculty. The application incorporates file handling to ensure persistent data storage across sessions.

---

## 🚀 Features

### 👤 Student Management Section
*   **Persistent Storage:** Create and append new student records directly into structured flat-text databases.
*   **Dynamic Search:** Query records by the student's first name to pull comprehensive profiles (Name, Registration Number, and Class Section).
*   **Polymorphic Record Deletion:** Remove records safely via a virtual function cleanup flow.

### 💼 Teacher Management Section
*   **Detailed Biodata Profiles:** Track core organizational parameters including academic qualification, work experience, salary details, weekly lecture distribution, address, and medical details (Blood Group).
*   **Search & Lookup:** Efficient retrieval of full operational profiles by name queries.
*   **File Cleanups:** Remove obsolete faculty records seamlessly from storage logs.

### 🎨 Visual & UI Polish
*   Custom rendering styles utilizing native `Windows.h` APIs.
*   Enforced standardized typographical layout configurations (Arial Font, specific size configurations).
*   High-contrast context colored windows built natively for the command line interface.

---

## 🛠️ Object-Oriented Programming (OOP) Concepts Applied

The application is structured explicitly to demonstrate essential core paradigms of Object-Oriented Programming in C++:

*   **Inheritance:** The `student` class inherits from the base `person` class, promoting code reusability and establishing structured data hierarchies.
*   **Polymorphism (Runtime):** The `person` class defines a pure virtual function `virtual void deleting() = 0;`. This abstract interface enforces dynamic binding, allowing the `student` class to override and supply its own specific deletion algorithm at runtime.
*   **Encapsulation:** Class properties (such as student identity metrics and extensive teacher data objects) are grouped tightly alongside their respective logical functions inside distinct object contexts.

---

## 📂 File Handling Architecture

Data management does not rely on volatile runtime memory arrays alone. Instead, it utilizes standard `<fstream>` objects to coordinate persistent state changes across flat data storage files:
*   `student.txt` - Serves as the tracking ledger for all student profiles.
*   `teacher.txt` - Tracks full structured operational profiles for all teaching staff.
*   `temp.txt` - Utilized as an intermediate staging buffer to ensure secure sequential deletion operations without losing structural data integrity.

---

## 💻 Prerequisites & Setup

### Environment Dependencies
This application utilizes platform-specific APIs (`<windows.h>` and `<conio.h>`) for console buffer alterations and keypress captures. It is intended to run natively on **Windows OS environments**.

### Compilation & Running
Use any standard C++ compiler (such as `g++` via MinGW or MSVC) to compile the source code file:

```bash
# Compile the source code file
g++ main.cpp -o UniversityManagement.exe

# Run the executable application
./UniversityManagement.exe
