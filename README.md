# SmartCampus Management System 🎓

**Final Java Assessment – GNC College | BTech 2nd Year**

----------------------------------------

## 📋 Problem Statement

Build a **Smart Campus Management System** in Java that allows an admin to:

- Manage Students and Courses
- Enroll Students in Courses
- Handle invalid inputs gracefully via custom exceptions
- Process enrollments asynchronously using Threads
- Persist data to files (bonus)

------------------------------------------

## ✨ Features

| Feature | Details |
|---|---|
| Student Management | Add and view students with ID, name, email |
| Course Management | Add courses with ID, name, and fee |
| Enrollment System | Enroll a student in multiple courses; prevents duplicates |
| Menu-Driven UI | Interactive console menu with 7 options |
| Exception Handling | `InvalidFeeException`, `RecordNotFoundException`, `DuplicateEnrollmentException` |
| Multithreading | `EnrollmentProcessor` thread with `synchronized` block (thread-safe) |
| File Handling *(Bonus)* | Auto-save/load via Java serialisation (`data/*.dat`) |
| **Unique Feature** | **10% GST applied automatically** via `calculateFee()` in the `Enrollable` interface |

------------------------------------------

## 🏗️ Project Structure


gnc-java-final-assessment-smartcampus/
├── src/main/java/com/smartcampus/
│   ├── SmartCampusApp.java              ← Main entry point (menu loop)
│   ├── model/
│   │   ├── Enrollable.java              ← Interface with calculateFee()
│   │   ├── Student.java                 ← Student POJO
│   │   └── Course.java                  ← Course POJO (implements Enrollable)
│   ├── service/
│   │   └── CampusService.java           ← Business logic layer
│   ├── exception/
│   │   ├── InvalidFeeException.java
│   │   ├── RecordNotFoundException.java
│   │   └── DuplicateEnrollmentException.java
│   ├── thread/
│   │   └── EnrollmentProcessor.java     ← Runnable with synchronized block
│   └── filehandler/
│       └── DataFileHandler.java         ← Save/load serialised data
├── pom.xml                              ← Maven configuration
├── build.gradle                         ← Gradle configuration
├── settings.gradle
├── .gitignore
├── screenshots/
└── README.md


------------------------------------------

## 🧩 OOP Concepts Used

| Concept | Where Applied |
|---|---|
| Classes & Objects | `Student`, `Course`, `CampusService` |
| Interface | `Enrollable` → `calculateFee()` |
| Inheritance (implicit) | `RuntimeException` subclasses |
| Encapsulation | Private fields + getters/setters in all models |
| Polymorphism | `Enrollable` reference to `Course` objects |
| Collections | `HashMap<Integer, Student>`, `HashMap<Integer, List<Course>>` |

--------------------------------------

## ❓ MCQ Answers (Justified in Code)

| MCQ | Answer | Implementation |
|---|---|---|
| 1 – Collections | **B** `HashMap<Student, ArrayList<Course>>` | `CampusService.enrollments` |
| 2 – Exception Handling | **C** Custom `InvalidFeeException` | `CampusService.addCourse()` |
| 3 – Multithreading | **B** `synchronized` block | `EnrollmentProcessor.run()` |
| 4 – OOP Design | **B** Interface | `Enrollable` interface |

--------------------------------------

## 🚀 How to Run

### Prerequisites
- Java 17+
- Maven **or** Gradle

### Option A – Maven

bash
# Compile and package
mvn clean package

# Run the fat JAR
java -jar target/smartcampus-app.jar


### Option B – Gradle

bash
# Run directly
./gradlew run

# Build fat JAR then run
./gradlew jar
java -jar build/libs/smartcampus-app.jar


### Option C – Plain javac (no build tool)

bash
find src -name "*.java" > sources.txt
javac -d out @sources.txt
java -cp out com.smartcampus.SmartCampusApp


------------------------------------------

## 🖥️ Sample Output


╔══════════════════════════════════════╗
║   SmartCampus Management System      ║
║   GNC College – BTech 2nd Year       ║
╚══════════════════════════════════════╝

┌─────────────────────────────────┐
│           MAIN MENU             │
├─────────────────────────────────┤
│  1. Add Student                 │
│  2. Add Course                  │
│  3. Enroll Student in Course    │
│  4. View All Students           │
│  5. View Enrollments            │
│  6. Process Enrollment (Thread) │
│  7. Save Data to File           │
│  0. Exit                        │
└─────────────────────────────────┘
Enter choice: Abhay Sharma
⚠ Please enter a valid integer.
Enter choice: 101
⚠ Invalid option. Please try again.

┌─────────────────────────────────┐
│           MAIN MENU             │
├─────────────────────────────────┤
│  1. Add Student                 │
│  2. Add Course                  │
│  3. Enroll Student in Course    │
│  4. View All Students           │
│  5. View Enrollments            │
│  6. Process Enrollment (Thread) │
│  7. Save Data to File           │
│  0. Exit                        │
└─────────────────────────────────┘
Enter choice: 1

-- Add Student --
Enter Student ID   : 101
Enter Name         : Abhay Sharma
Enter Email        : sharmaabhay0010@gmail.com
✔ Student added: Student[ID=101 | Name=Abhay Sharma         | Email=sharmaabhay0010@gmail.com]

┌─────────────────────────────────┐
│           MAIN MENU             │
├─────────────────────────────────┤
│  1. Add Student                 │
│  2. Add Course                  │
│  3. Enroll Student in Course    │
│  4. View All Students           │
│  5. View Enrollments            │
│  6. Process Enrollment (Thread) │
│  7. Save Data to File           │
│  0. Exit                        │
└─────────────────────────────────┘
Enter choice: 2

-- Add Course --
Enter Course ID    : 201
Enter Course Name  : B.Tech CSE AIML
Enter Fee (₹)      : 132000
✔ Course added: Course[ID=201 | Name=B.Tech CSE AIML           | BaseFee=132000.00 | WithGST=145200.00]

┌─────────────────────────────────┐
│           MAIN MENU             │
├─────────────────────────────────┤
│  1. Add Student                 │
│  2. Add Course                  │
│  3. Enroll Student in Course    │
│  4. View All Students           │
│  5. View Enrollments            │
│  6. Process Enrollment (Thread) │
│  7. Save Data to File           │
│  0. Exit                        │
└─────────────────────────────────┘
Enter choice: 3

-- Enroll Student --
Enter Student ID   : Khushi Narula
⚠ Please enter a valid integer.
Enter Student ID   : 301
Enter Course ID    : 201
✘ Enrollment Error: Student ID 301 not found.

┌─────────────────────────────────┐
│           MAIN MENU             │
├─────────────────────────────────┤
│  1. Add Student                 │
│  2. Add Course                  │
│  3. Enroll Student in Course    │
│  4. View All Students           │
│  5. View Enrollments            │
│  6. Process Enrollment (Thread) │
│  7. Save Data to File           │
│  0. Exit                        │
└─────────────────────────────────┘
Enter choice: 3

-- Enroll Student --
Enter Student ID   : 101
Enter Course ID    : 201
✔ Enrollment request queued: Abhay Sharma → B.Tech CSE AIML

┌─────────────────────────────────┐
│           MAIN MENU             │
├─────────────────────────────────┤
│  1. Add Student                 │
│  2. Add Course                  │
│  3. Enroll Student in Course    │
│  4. View All Students           │
│  5. View Enrollments            │
│  6. Process Enrollment (Thread) │
│  7. Save Data to File           │
│  0. Exit                        │
└─────────────────────────────────┘
Enter choice: 4

-- Registered Students --
Student[ID=101 | Name=Abhay Sharma         | Email=sharmaabhay0010@gmail.com]

┌─────────────────────────────────┐
│           MAIN MENU             │
├─────────────────────────────────┤
│  1. Add Student                 │
│  2. Add Course                  │
│  3. Enroll Student in Course    │
│  4. View All Students           │
│  5. View Enrollments            │
│  6. Process Enrollment (Thread) │
│  7. Save Data to File           │
│  0. Exit                        │
└─────────────────────────────────┘
Enter choice: 5
No enrollments found.

┌─────────────────────────────────┐
│           MAIN MENU             │
├─────────────────────────────────┤
│  1. Add Student                 │
│  2. Add Course                  │
│  3. Enroll Student in Course    │
│  4. View All Students           │
│  5. View Enrollments            │
│  6. Process Enrollment (Thread) │
│  7. Save Data to File           │
│  0. Exit                        │
└─────────────────────────────────┘
Enter choice: 6

-- Process Enrollment via Thread --
Enter Student ID   : 101
Enter Course ID    : 201
[Main] Thread 'Enrollment-Thread-101-201' started. Processing in background...

[Thread] Processing enrollment for: Abhay Sharma → B.Tech CSE AIML

┌─────────────────────────────────┐
│           MAIN MENU             │
├─────────────────────────────────┤
│  1. Add Student                 │
│  2. Add Course                  │
│  3. Enroll Student in Course    │
│  4. View All Students           │
│  5. View Enrollments            │
│  6. Process Enrollment (Thread) │
│  7. Save Data to File           │
│  0. Exit                        │
└─────────────────────────────────┘
Enter choice: [Thread] ✔ Enrollment confirmed: Abhay Sharma in B.Tech CSE AIML | Fee (incl. GST): ₹145200.00
7
[File] Students saved to data/students.dat
[File] Courses saved to data/courses.dat
[File] Enrollments saved to data/enrollments.dat

┌─────────────────────────────────┐
│           MAIN MENU             │
├─────────────────────────────────┤
│  1. Add Student                 │
│  2. Add Course                  │
│  3. Enroll Student in Course    │
│  4. View All Students           │
│  5. View Enrollments            │
│  6. Process Enrollment (Thread) │
│  7. Save Data to File           │
│  0. Exit                        │
└─────────────────────────────────┘
Enter choice: 8
⚠ Invalid option. Please try again.

┌─────────────────────────────────┐
│           MAIN MENU             │
├─────────────────────────────────┤
│  1. Add Student                 │
│  2. Add Course                  │
│  3. Enroll Student in Course    │
│  4. View All Students           │
│  5. View Enrollments            │
│  6. Process Enrollment (Thread) │
│  7. Save Data to File           │
│  0. Exit                        │
└─────────────────────────────────┘
Enter choice: 0
[File] Students saved to data/students.dat
[File] Courses saved to data/courses.dat
[File] Enrollments saved to data/enrollments.dat
Goodbye! Data saved.

------------------------------------------

## 📁 Data Persistence

On **Exit (option 0)** or **Save (option 7)**, data is written to:

data/students.dat
data/courses.dat
data/enrollments.dat

These files are reloaded automatically on the next startup.

-------------------------------------------

## 🔒 Anti-Plagiarism Declaration

- All variable names are original and self-explanatory
- Logic is independently designed; no code copied from external sources
- **Unique Feature Added:** Automatic 10% GST calculation via `Enrollable.calculateFee()`
- README written entirely by the submitting student

---------------------------------------------

## 👤 Author

**Name:Abhay Sharma 
**Roll No:2408101530001  
**College:** GNC College – BTech 2nd Year  
**Date:** April 2026

OUTPUTS ARE ATTACHED BELOW 


![Image Alt](https://github.com/Abhay8170/gnc-java-final-assessment-smartcampus/blob/f10fca0f9d605b66d69ee23fc5fcd6c10366f9ab/output1.png)
![Image Alt](https://github.com/Abhay8170/gnc-java-final-assessment-smartcampus/blob/f10fca0f9d605b66d69ee23fc5fcd6c10366f9ab/output2.png)
![Image Alt](https://github.com/Abhay8170/gnc-java-final-assessment-smartcampus/blob/f10fca0f9d605b66d69ee23fc5fcd6c10366f9ab/Output3.png)
![Image Alt](https://github.com/Abhay8170/gnc-java-final-assessment-smartcampus/blob/f10fca0f9d605b66d69ee23fc5fcd6c10366f9ab/Output4.png)
