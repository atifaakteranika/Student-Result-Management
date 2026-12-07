# Student Result Management System

Project Overview:

This is an interactive, responsive Student Result Management System built using HTML5, CSS3, and Vanilla JavaScript. It allows users to add student details and subject marks, automatically calculate totals, averages, and grades, and manage academic records with persistent browser storage.

* **Frontend:** HTML5, CSS3, JavaScript (ES6+)
* **Key Elements:** DOM Manipulation, Event Handling, Form Validation, LocalStorage, Array Methods (`find`, `filter`, `forEach`, `reduce`, `push`)

The system provides a clean, user-friendly interface for tracking student performance, searching and filtering records, and computing overall class averages.

Features:

* Add student information and subject marks with full input validation.
* Prevent duplicate Student IDs from being entered.
* Automatically calculate total marks, average marks, and grades.
* Display student results dynamically in an organized table.
* Search students by name or Student ID in real time.
* Filter student records by grade and delete individual entries.
* Calculate and display the overall class average dynamically.
* Persist all student records in `LocalStorage` so data remains saved after page refresh.

Project Structure:

```text
student-result-management/
├── index.html   # Main HTML layout and form structure
├── style.css    # Styling and responsive table design
└── script.js    # Core JavaScript logic, calculations, and LocalStorage handling
