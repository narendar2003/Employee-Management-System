Employee Management System (EMS)

A comprehensive application designed to simplify and automate employee record management. This system allows administrators to efficiently add, view, update, and remove employee details, replacing manual record-keeping with a centralized database.

🚀 Features

• Employee CRUD Operations: Create, read, update, and delete employee profiles (name, email, role, department, salary, and joining date).
• Search & Filtering: Quickly locate employee records by ID, name, or department.
• Role-Based Access Control: Secure login authentication separating Admin privileges from standard Employee views.
• Department Management: Organize staff into specific departments and track team structures.
• Responsive Dashboard: Clean user interface for viewing key workforce metrics at a glance.

🛠️ Tech Stack

• Backend: Java, Spring Boot
• Frontend: HTML5, CSS3, JavaScript
• Database: MySQL
• Tools: Git, Maven, Postman

⚙️ Installation & Setup

1. Download the Project
Download the project ZIP file directly from this repository and extract it to your local machine, or clone it using Git from your IDE.
2. Configure the Database
	• Open your MySQL server and create a new database named employee_db.
	• Open src/main/resources/application.properties and update your database username and password.
3. Run the Application
Open a terminal inside the project folder and run:bash
mvn spring-boot:run
Use code with caution.
4. Access the App
Open your browser and go to localhost:8080

📡 API Endpoints


Method	Endpoint	Description
GET
	/api/employees	Fetch all employees
GET
	/api/employees/{id}	Fetch a single employee by ID
POST
	/api/employees	Add a new employee
PUT
	/api/employees/{id}	Update existing employee details
DELETE
	/api/employees/{id}	Delete an employee record


🤝 Contributing

Contributions are welcome! Feel free to fork this repository, create a feature branch, and submit a pull request.
Contributions are welcome! Feel free to fork this repository, create a feature branch, and submit a pull request.
