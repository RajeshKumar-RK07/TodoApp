# Todo Manager

A full-stack task management application built to handle everyday tasks. The main goal of this project was to build a clean, functional CRUD application focusing heavily on code quality, modular architecture, and modern best practices.

## Overview
This application allows users to create, search, edit, and delete tasks. It groups tasks by 'Work' and 'Personal' categories and tracks Priority levels (High/Medium/Low). 

I prioritized a solid architectural foundation for this assignment:
- **Backend:** C# .NET 8.0 Web API using Entity Framework Core and SQLite. I implemented Data Transfer Objects (DTOs) to separate the API contract from the database layer, and used a global Exception Middleware to handle errors cleanly.
- **Frontend:** React.js. The UI is built with functional components and React hooks. I strictly typed the component props using `prop-types` and separated the API calls into a dedicated service layer to keep the UI components clean and focused.

## Getting Started

### 1. Start the API (Backend)
Open a terminal and navigate to the `TodoApi` folder:
```bash
cd TodoApi
```
The project uses SQLite, so there is no database server to install or configure. Just apply the migrations to generate the local `.db` file:
```bash
dotnet ef database update
```
*(If you don't have the EF Core tools installed, you can get them via: `dotnet tool install --global dotnet-ef`)*

Run the API:
```bash
dotnet run
```
The backend will start on `http://localhost:5000`.

### 2. Start the UI (Frontend)
Open a new terminal and navigate to the `todo-client` folder:
```bash
cd todo-client
```
Install the required packages:
```bash
npm install
```
Start the React app:
```bash
npm start
```
The browser will automatically open to `http://localhost:3000`.

## Key Technical Decisions
- **SQLite:** Chosen for portability. It makes it extremely easy for anyone reviewing this code to run it immediately without setting up SQL Server or PostgreSQL.
- **DTOs:** Added `TodoCreateDto` and `TodoUpdateDto` to prevent over-posting vulnerabilities and securely decouple the database models from the endpoints.
- **Custom Error Middleware:** Instead of repetitive `try-catch` blocks in every controller, exceptions are caught globally and returned as formatted JSON.
- **Environment Variables:** The frontend connects to the backend via a configurable `.env` file, making it easy to swap out the API URL for production deployments.
