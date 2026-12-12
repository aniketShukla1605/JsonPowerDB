# JsonPowerDB Project Manager

A lightweight web-based Project Management application built using **HTML, CSS, JavaScript, Bootstrap 5, and JsonPowerDB**. The application allows users to store, retrieve, update, and delete project records using JsonPowerDB REST APIs.

## Description

JsonPowerDB Project Manager is a simple CRUD (Create, Read, Update, Delete) application developed to demonstrate the integration of JsonPowerDB with a frontend web application.

The application provides an interface to manage project details, including:

- Project ID
- Project Name
- Assigned To
- Assignment Date
- Deadline

All project records are stored in JsonPowerDB, making it possible to manage project information without setting up a traditional backend server.

### Technologies Used

- **HTML5** – Application structure
- **CSS3** – Styling
- **Bootstrap 5** – Responsive user interface
- **JavaScript** – Application logic and API integration
- **JsonPowerDB** – Database and REST API operations

## Benefits of Using JsonPowerDB

JsonPowerDB is a lightweight, high-performance database that provides REST APIs for interacting with data.

Key benefits include:

1. **Serverless Database Operations:** Interact with the database directly through REST APIs without developing a separate backend for basic database operations.
2. **Simple API Integration:** Perform CRUD operations using HTTP requests.
3. **Schema Flexibility:** Store JSON data without requiring complex table definitions beforehand.
4. **Faster Development:** Reduce development time by avoiding extensive backend and database configuration.
5. **Lightweight:** Suitable for small applications, prototypes, and projects that require quick database integration.
6. **JSON-Based Data Handling:** Work with structured JSON records, making integration with JavaScript straightforward.

## Scope of Functionalities

The application provides the following functionalities:

| Functionality | Description |
|---|---|
| Create Project | Add a new project with its details |
| Retrieve Project | Load a project using its Project ID |
| View Projects | Display all saved projects |
| Update Project | Modify existing project information |
| Delete Project | Remove a project record |
| Database Configuration | Configure API URL, database name, relation name, and connection token |
| Input Validation | Validate required fields and ensure the deadline is not earlier than the assignment date |

## Examples of Use

### 1. Adding a Project

Enter the project details in the form and click **Save Project**. The application stores the record in JsonPowerDB.

Example:

```json
{
  "Project_ID": "1001",
  "Project_Name": "Student Dashboard",
  "Assigned_To": "Aniket Shukla",
  "Assignment_Date": "2026-12-12",
  "Deadline": "2026-12-14"
}
```

### 2. Viewing Projects

The Saved Projects section retrieves records from JsonPowerDB and displays them in a table.

### 3. Updating a Project

Enter an existing Project ID, load its details, make the necessary changes, and click **Update Project**.

### 4. Deleting a Project

Select the Delete action corresponding to a project to remove its record from the database.

## Database Configuration

The application uses the following database configuration:

| Parameter | Value |
|---|---|
| Database Name | COLLEGE-DB |
| Relation Name | PROJECT-TABLE |
| Database | JsonPowerDB |
| API Base URL | `https://api.login2explore.com:5577` |

**Note:** A valid JsonPowerDB connection token is required to perform database operations. Configure your own token through the Database Settings section of the application. Never commit your connection token to GitHub.

## Project Status

**Status: Completed – Core CRUD functionality implemented.**

The application supports:

- Creating project records.
- Retrieving individual project records.
- Displaying saved projects.
- Updating existing records.
- Deleting project records.

Further improvements may include search, filtering, pagination, and enhanced error handling.

## Release History

### v1.0.0 – Initial Release

- Created the Project Manager user interface using HTML, CSS, and Bootstrap 5.
- Integrated JsonPowerDB REST APIs.
- Implemented project creation and retrieval.
- Added project listing functionality.
- Implemented update and delete operations.
- Added database configuration and input validation.
- Added error handling for database operations.

**GitHub Release:** [v1.0.0](https://github.com/aniketShukla1605/jsonpowerdb-project-manager/releases/tag/v1.0.0)

*Note: Create and publish the v1.0.0 GitHub release after pushing this README and the project code. The release link is a suggested tag, not a published release yet.*

## Sources

- [JsonPowerDB Official Website](https://login2explore.com/)
- [JsonPowerDB REST API Documentation](https://login2explore.com/jpdb/docs.html)
- [JsonPowerDB Database View](https://api.login2explore.com:5577/user/jpdb_view.html)
- [README Template by dbader](https://github.com/dbader/readme-template)

## Author

**Aniket Shukla**

- GitHub: [aniketShukla1605](https://github.com/aniketShukla1605)
