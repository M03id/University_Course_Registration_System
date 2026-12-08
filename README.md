University Course Registration System

1. Project Overview

The University Course Registration System is a Python-based application designed to manage university students, instructors, courses, course registration, grades, and academic reports.

The system uses Object-Oriented Programming (OOP) concepts and provides separate dashboards with role-based access control to ensure that each user can only access the information and operations appropriate to their role.

2. Main Features

2.1 Student and Instructor Management

- Register new students.
- Add new instructors.
- Store student and instructor information.
- Assign passwords to students and instructors.
- Validate IDs, names, and email addresses using Regular Expressions.
- Prevent duplicate student and instructor IDs.
- Search for students and instructors.
- Display user profiles without exposing passwords.

2.2 Login and Authentication

- Provide a Login Menu for accessing the system.
- Separate login functions for students and instructors.
- Verify user IDs and passwords.
- Allow up to three login attempts.
- Direct users to the appropriate dashboard based on their role.
- Display only the options available to the logged-in user.

2.3 Role-Based Access Control

The system applies different permissions for students and instructors:

Students:

- Can view their own profile and personal information only.
- Can view their own course schedule and grades.
- Cannot access other students' profiles, schedules, or academic records.

Instructors:

- Can view student details and academic information.
- Can view and manage only the courses assigned to them.
- Can assign and update grades only for students enrolled in their assigned courses.
- Cannot modify grades for courses belonging to other instructors.

2.4 Course Management

- Add, display, update, and remove courses.
- Support different course types, including Lecture and Lab.
- Store course information such as course code, name, capacity, and credits.
- Set course prerequisites.
- Assign each course to its responsible instructor.
- Allow instructors to view and manage only their assigned courses.
- Track available seats.

2.5 Course Registration

- Enroll students in courses.
- Drop registered courses.
- Use the currently logged-in student for registration operations instead of asking for another student's ID.
- Allow students to view only their own schedules.
- Check course availability.
- Validate course prerequisites.
- Prevent duplicate enrollment.
- Check course capacity before registration.
- Prevent dropping courses when the student already has a grade.

2.6 Grade Management

- Assign grades to students.
- Update existing grades.
- Validate grades within the range of 0–100.
- Verify the logged-in instructor before assigning or updating grades.
- Check that the course belongs to the instructor.
- Prevent instructors from modifying grades for students in courses they do not manage.

2.7 Academic Reports

- Generate academic reports based on user roles.
- Students can view their own grades, results, and GPA only.
- Instructors can access relevant student academic information.
- Display available course seats.
- Show course enrollment information.
- Generate academic reports and rankings where permitted.

2.8 Successful Courses Tracking and Graduation Requirements

- Use a dictionary to track students who have successfully passed courses.
- Store passed courses for each student.
- Update the dictionary when a student successfully completes a course.
- Use passed courses to track academic progress.
- A student must successfully pass all required courses to meet the graduation requirements.

3. System Dashboards

The system provides three separate dashboards:

3.1 Main Dashboard

- Acts as the main entry point to the system.
- Provides student registration.
- Provides login options for students and instructors.
- Directs users to the appropriate dashboard after successful login.

3.2 Student Dashboard

- View personal profile information.
- Browse available courses.
- Enroll in courses.
- Drop courses.
- View personal course schedule.
- View personal grades and GPA.
- View academic progress and passed courses.
- Access only the student's own information.

3.3 Instructor Dashboard

- View instructor profile information.
- View assigned courses only.
- Manage assigned courses.
- View students enrolled in assigned courses.
- View relevant student academic information.
- Assign and update grades for students in assigned courses.
- Access relevant academic reports.

4. Technologies Used

- Python 3: Main programming language.
- Object-Oriented Programming (OOP): Classes, objects, inheritance, and polymorphism.
- Regular Expressions (Regex): Input validation.
- Dictionaries and Lists: Managing users, courses, grades, and passed courses.
- JSON: Data storage, where implemented.
- Exception Handling: Handling runtime errors.

5. Project Structure

File| Description
"main.py"| Main program, Login Menu, and dashboard navigation
"people.py"| Person, Student, and Instructor classes, registration, and login
"courses.py"| Course classes, course management, and instructor assignment
"registration.py"| Student course registration, dropping, and schedule management
"assign_grade.py"| Assigning and updating grades with instructor permission checks
"reports.py"| Academic reports, GPA calculations, and role-based report access
"sample_data.py"| Loading sample students, instructors, courses, enrollments, and login credentials

6. Object-Oriented Programming Concepts

The project applies the following OOP concepts:

- Classes and Objects: Representing students, instructors, and courses.
- Inheritance: Student and Instructor inherit from the Person class.
- Polymorphism: Child classes override methods such as "display_profile()".
- Encapsulation: Organizing data and related methods inside classes.

7. Python Concepts Used

- Regular Expressions for validating user input.
- Functions for organizing the program.
- Lists and Dictionaries for storing and managing data.
- Exception Handling using "try" and "except".
- Lambda and Filter where appropriate.
- Recursion for prerequisite-related operations, where implemented.
- Iterators for handling collections.

8. Sample Data

The system includes sample data for testing:

- 4 sample students.
- 2 sample instructors.
- 5 sample courses.
- Sample course enrollments.
- Sample student grades.
- Sample login credentials for students and instructors.
- Course assignments linking instructors to their courses.

9. How to Run the Project

1. Make sure Python 3 is installed.
2. Open the project folder in your terminal or code editor.
3. Run the main file:

python3 main.py

On Windows:

python main.py

10. Error Handling and Validation

The system uses input validation and error handling to improve reliability:

- Validating student and instructor IDs.
- Validating email addresses.
- Preventing empty required fields.
- Checking passwords during login.
- Limiting login attempts.
- Preventing unauthorized access to other students' information.
- Checking instructor ownership before managing courses or modifying grades.
- Handling invalid course registration requests.
- Checking course prerequisites and available capacity.
- Preventing invalid grade values.

11. Conclusion

The University Course Registration System provides a structured way to manage university academic activities. It combines student and instructor management, course registration, grade management, academic reporting, and role-based access control in one application.

The system ensures that students can access only their own academic information, while instructors can manage their assigned courses and the students enrolled in them. It also tracks successfully completed courses to support academic progress and graduation requirements.