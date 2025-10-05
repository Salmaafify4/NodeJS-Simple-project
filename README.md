Description:
A small RESTful API built using Node.js (Express) to manage students and courses. It includes full CRUD operations, input validation using express-validator, and handles enrollments between students and courses.

Key Features:

POST /students → Add new student with validation (name, email, age ≥16).

GET /students → Retrieve all students.

GET /students/:id → Retrieve student by ID.

PUT /students/:id → Update student data with validation.

POST /courses → Add new course (title, credit hours between 1–6).

GET /courses → Retrieve all courses.

POST /enroll → Enroll student in a course (valid studentId & courseId).

Technologies Used:

Node.js

Express.js

Express-validator

JavaScript (ES6)

Highlights:

Implemented data validation and error handling

Used arrays to simulate data storage

Wrote clean, structured, and readable code
