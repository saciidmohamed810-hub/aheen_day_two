TECHNICAL WRITING LAB
Name: SAID MOHAMED ABDILLE
EXERCISE A: USER MANUAL PROCEDURE
Setting Up a GitHub Repository from Scratch and Making a First Commit
Introduction
This procedure explains how to create a GitHub repository and make your first commit. It is intended for first-semester computing students who are new to GitHub.
Prerequisites
Before starting, you need:
A computer with internet access.
A web browser such as Google Chrome.
A GitHub account.
Git installed on your computer.
Basic knowledge of using a computer.
A project folder containing at least one file.
Step-by-Step Procedure
Step 1: Open GitHub.
Action: Open your web browser and visit https://github.com.
Expected Result: The GitHub homepage appears.
Step 2: Sign in to GitHub.
Action: Enter your GitHub username and password and click Sign in.
Expected Result: Your GitHub dashboard opens.
Step 3: Create a new repository.
Action: Click the plus (+) icon and select New repository.
Expected Result: The repository creation page appears.
Step 4: Enter the repository name.
Action: Type aheen_day_2 in the repository name field.
Expected Result: The repository name is displayed in the field.
Step 5: Set repository visibility.
Action: Select Public.
Expected Result: Your repository will be publicly accessible.
Step 6: Add a README file.
Action: Tick the Add a README file checkbox.
Expected Result: GitHub will create a README.md file automatically.
Step 7: Create the repository.
Action: Click Create repository.
Expected Result: Your new repository opens and displays the README.md file.
Step 8: Install Git.
Action: Download and install Git from https://git-scm.com/downloads.
Expected Result: Git is installed on your computer.
Step 9: Open your project folder.
Action: Open the terminal or command prompt inside your project folder.
Expected Result: The terminal opens in your project directory.
Step 10: Initialize Git.
Action: Enter the following command:
git init
Expected Result: Git initializes a local repository.
Step 11: Add project files.
Action: Enter the following command:
git add .
Expected Result: Your project files are added to the staging area.
Step 12: Make your first commit.
Action: Enter the following command:
git commit -m "First commit"
Expected Result: Git saves your changes as the first commit.
Step 13: Connect to GitHub.
Action: Enter the following command, replacing the URL with your actual repository URL:
git remote add origin https://github.com/YOUR-USERNAME/aheen_day_2.git
Expected Result: Your local repository is connected to GitHub.
Step 14: Push your files.
Action: Enter the following commands:
git branch -M main
git push -u origin main
Expected Result: Your project files are uploaded to GitHub.
Screenshot Description
The screenshot should show the GitHub repository page with the repository name aheen_day_2, the README.md file, and the project description. It should also show that the repository is public.
Troubleshooting
Common Error: Authentication Failed.
This error occurs when GitHub cannot verify your identity.
Solution:
Check that you are using the correct GitHub username.
Make sure you are authenticated.
Use a personal access token or GitHub authentication when Git requests credentials.
Conclusion
Creating a GitHub repository and making a first commit helps developers manage their project files and track changes. GitHub also makes it easier to share projects and collaborate with other developers.
EXERCISE B: API REFERENCE ENTRY
Create a New Task API
Overview
The Create a New Task API allows an authenticated user to create a new task inside a project management application.
The task contains a title, description, assignee, due date, and priority level.
HTTP Method and Endpoint
HTTP Method: POST
Endpoint: /api/v1/projects/{project_id}/tasks
Content Type: application/json
Authentication: Bearer Token
Description
This endpoint creates a new task in a specified project. The user must be authenticated before creating a task. The API validates the submitted information and saves the task if all required fields are correct.
Request Parameters
Path Parameters
Parameter: project_id
Data Type: Integer
Required: Yes
Description: Unique ID of the project where the task will be created.
Query Parameters
This endpoint does not require any query parameters.
Body Parameters
Parameter: title
Data Type: String
Required: Yes
Description: Name or title of the task.
Parameter: description
Data Type: String
Required: No
Description: Additional information about the task.
Parameter: assignee_id
Data Type: Integer
Required: Yes
Description: ID of the user assigned to the task.
Parameter: due_date
Data Type: String (Date)
Required: Yes
Description: Date when the task should be completed.
Parameter: priority
Data Type: String
Required: Yes
Description: Priority level of the task. Accepted values are low, medium, and high.
Request Headers
Authorization: Required. Contains the user's Bearer access token.
Content-Type: Required. Specifies application/json as the request format.
Accept: Optional. Specifies that the client expects a JSON response.
Example Request Body
{ "title": "Complete Python Assignment", "description": "Finish the Python programming exercises and submit them.", "assignee_id": 102, "due_date": "2026-12-30", "priority": "high" }
Example Request
POST /api/v1/projects/15/tasks HTTP/1.1
Host: api.example.com
Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json
Accept: application/json
Request Body:
{ "title": "Complete Python Assignment", "description": "Finish the Python programming exercises.", "assignee_id": 102, "due_date": "2026-12-30", "priority": "high" }
Successful Response
HTTP Status Code: 201 Created
This response means that the task has been successfully created.
Example Response Body:
{ "success": true, "message": "Task created successfully", "data": { "id": 501, "project_id": 15, "title": "Complete Python Assignment", "description": "Finish the Python programming exercises.", "assignee_id": 102, "due_date": "2026-12-30", "priority": "high", "status": "pending", "created_at": "2026-12-25T10:30:00Z" } }
HTTP Response Codes
201 Created
The task was successfully created.
400 Bad Request
The request contains invalid information.
401 Unauthorized
The authentication token is missing or invalid.
403 Forbidden
The user does not have permission to create tasks in the project.
404 Not Found
The specified project or assignee does not exist.
409 Conflict
The request conflicts with an existing resource or project rule.
415 Unsupported Media Type
The request does not use the supported JSON content type.
422 Unprocessable Entity
The request data fails validation, such as an invalid priority or date.
429 Too Many Requests
The user has exceeded the allowed request limit.
500 Internal Server Error
An unexpected server error occurred.
Validation Rules
The title must not be empty.
The description is optional.
The assignee ID must belong to an existing user.
The due date must use the YYYY-MM-DD format.
The priority must be low, medium, or high.
The user must have permission to create tasks in the project.
Conclusion
The Create a New Task API provides a structured way for authenticated users to add tasks to projects. It uses the POST method and accepts JSON data. Proper validation and authentication help ensure that tasks are created securely and correctly.
FINAL CONCLUSION
Technical writing is important in software engineering because it helps developers communicate instructions, explain APIs, and present technical information clearly. Writing a user manual teaches people how to use software tools, while API documentation explains how developers interact with software services. Good technical documentation should be clear, accurate, organized, and easy to understand.

