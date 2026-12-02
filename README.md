# Employee Management System

A full-stack learning project for managing employee records through a React interface and a Spring Boot REST API.

## Technology stack

React 18, Axios, React Router, Tailwind CSS; Java 17, Spring Boot 3.1.2, Spring Data JPA and MySQL.

## Architecture

```text
employee-system-ui → REST controller → service → repository → MySQL
```

- [Backend](employee-system-api): controller, service and persistence layers.
- [Frontend](employee-system-ui): React application.

## REST API

- GET /api/v1/employees — list
- POST /api/v1/employees — create
- GET /api/v1/employees/{id} — retrieve
- PUT /api/v1/employees/{id} — update
- DELETE /api/v1/employees/{id} — delete

## Local setup

Prerequisites: Java 17, Node.js/npm and a running MySQL instance. Create the database `employee_system` or override the datasource URL. Set your own database credentials using Spring Boot environment variables; do not reuse or commit passwords.

From the repository root, in separate terminals:

```bash
cd employee-system-api
bash mvnw spring-boot:run
```

```bash
cd employee-system-ui
npm ci
npm start
```

The frontend normally runs on port 3000 and Spring Boot on port 8080. Check local configuration if these differ.

## Screenshots

![Application screenshot](Sample-UI-1.PNG)

## Verification and limitations

Backend test command: `bash mvnw test` from the backend directory. Frontend build: `npm run build` from the frontend directory. These commands have not been executed as part of this documentation update. Review database credential handling, validation and error handling before deployment.

## License

See [LICENSE](LICENSE).
