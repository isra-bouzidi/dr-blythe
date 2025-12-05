# Dr. Blythe - Medical Management System

## Overview

Dr. Blythe is a comprehensive medical management system designed to streamline the operations of healthcare facilities. It provides functionalities for managing doctors, patients, and appointments, enabling efficient scheduling, record-keeping, and patient care coordination.

The system consists of:
- **Backend**: A robust REST API built with Spring Boot and Java, handling business logic, data persistence, and integrations.
- **Frontend**: A modern web interface built with Angular, offering an intuitive user experience for managing medical records and appointments.
- **Database**: PostgreSQL for reliable data storage, with Liquibase for database migrations.
- **CI/CD**: Automated pipelines using GitLab CI for testing, building, and deploying to staging and production environments.

## Features

### Doctor Management
- **Add Doctors**: Register new doctors with details such as name, specialization, contact information, and availability.
- **View Doctors**: Browse and search through the list of doctors with filtering options.
- **Edit Doctors**: Update doctor information, including profile details and schedules.
- **Doctor Details**: View comprehensive profiles, including assigned patients and appointment history.

### Patient Management
- **Add Patients**: Register new patients with personal details, medical history, and contact information.
- **View Patients**: List and search patients, with options to filter by status or assigned doctor.
- **Edit Patients**: Update patient records, including medical notes and treatment plans.
- **Patient Details**: Access detailed patient profiles, including appointment history and health records.

### Appointment Scheduling
- **Create Appointments**: Schedule new appointments between doctors and patients, specifying date, time, and purpose.
- **View Appointments**: Display upcoming and past appointments in a calendar or list view.
- **Edit Appointments**: Modify appointment details, reschedule, or cancel as needed.
- **Appointment Details**: View full appointment information, including notes and follow-up actions.

### Dashboard and Analytics
- **Interactive Dashboard**: Visualize key metrics using charts and graphs powered by ApexCharts.
- **Reports**: Generate reports on appointments, patient statistics, and doctor performance.
- **Real-time Updates**: Live updates on appointment statuses and system notifications.

### User Authentication and Security
- **Azure OAuth Integration**: Secure login using Azure Active Directory for user authentication.
- **Role-based Access**: Different access levels for administrators, doctors, and staff.
- **Data Security**: Encrypted data storage and secure API endpoints.

### Additional Integrations
- **Beacon Integration**: Connect with external beacon services for location-based features.
- **Email Notifications**: Automated email scheduling for appointment reminders and updates.
- **API Documentation**: Comprehensive Swagger UI for easy API exploration and testing.

## Tech Stack

### Backend
- **Framework**: Spring Boot
- **Language**: Java 17+
- **Database**: PostgreSQL
- **ORM/Migrations**: JPA/Hibernate, Liquibase
- **Build Tool**: Maven
- **Containerization**: Docker (for local database setup)

### Frontend
- **Framework**: Angular 17+
- **UI Library**: Angular Material
- **Charts**: ApexCharts
- **Build Tool**: Angular CLI
- **Styling**: SCSS

### DevOps
- **CI/CD**: GitLab CI
- **Containerization**: Docker Compose
- **Version Control**: Git

## Prerequisites

Before setting up the project, ensure you have the following installed on your system:

- **Java**: JDK 17 or higher
- **Node.js**: Version 18 or higher (for frontend)
- **Docker**: For running the PostgreSQL database locally
- **Maven**: For building the backend (usually bundled with IDEs like IntelliJ IDEA)
- **Angular CLI**: For managing the frontend (install globally via `npm install -g @angular/cli`)
- **Git**: For version control

## Setup Instructions

### 1. Clone the Repository

```bash
git clone <repository-url>
cd dr-blythe
```

### 2. Backend Setup

#### Environment Variables
The backend requires several environment variables for database connections, authentication, and integrations. Create a `.env` file in the `backend/` directory or set them in your IDE's run configuration.

Required variables:
- **Database**:
  - `DATABASE_USERNAME`: PostgreSQL username
  - `DATABASE_PASSWORD`: PostgreSQL password
  - `DATABASE_URL`: JDBC URL (e.g., `jdbc:postgresql://localhost:5432/dr_blythe`)

- **Azure Authentication** (for OAuth):
  - `CLIENT_ID`: Azure client ID
  - `TENANT_ID`: Azure tenant ID
  - `CLIENT_SECRET`: Azure client secret
  - `AUTHORIZATION_URL`: Azure authorization URL
  - `TOKEN_URL`: Azure token URL

- **Beacon Integration**:
  - `BEACON_URL`: URL for Beacon service

- **Scheduler**:
  - `FREQUENCY_CAMPAIGN_DONE`: Frequency for campaign completion checks
  - `FREQUENCY_SEND_EMAIL`: Frequency for email sending

- **Swagger**:
  - `SWAGGER_OAUTH2_REDIRECT_URL`: Redirect URL for Swagger OAuth2

**Note**: Sensitive values are stored in `backend/Passwords.kdbx`. Contact the team for access.

#### Start the Database
Use Docker Compose to run PostgreSQL locally:

```bash
cd backend
docker-compose up -d
```

Alternatively, run PostgreSQL manually:
```bash
docker run -d \
  --name dr-blythe-db \
  -e POSTGRES_USER=<username> \
  -e POSTGRES_PASSWORD=<password> \
  -e POSTGRES_DB=dr_blythe \
  -p 5432:5432 \
  --restart unless-stopped \
  postgres:16
```

#### Run the Backend
```bash
cd backend
mvn clean compile
mvn clean install
mvn spring-boot:run
```

The backend will start on `http://localhost:8080`.

If using IntelliJ IDEA, use the pre-configured run configuration for "Dr. Blythe Backend".

### 3. Frontend Setup

#### Install Dependencies
```bash
cd frontend
npm install
```

#### Run the Development Server
```bash
ng serve
```

The frontend will be available at `http://localhost:4200`. It will automatically reload on code changes.

## Running the Application

1. Ensure the backend is running on port 8080.
2. Ensure the frontend is running on port 4200.
3. Open your browser and navigate to `http://localhost:4200` to access the application.

The frontend communicates with the backend API for all data operations.

## API Documentation

The backend provides interactive API documentation via Swagger UI.

- **URL**: `http://localhost:8080/api/swagger-ui/index.html`
- **Features**: Explore endpoints, test requests, view response schemas.

## Database Migrations

Database schema changes are managed via Liquibase. Migration files are located in `backend/src/main/resources/db/migrations/`.

To apply migrations:
- Migrations run automatically when the Spring Boot application starts.
- For manual control, use Liquibase CLI or integrate with your IDE.

## Testing

### Backend Tests
```bash
cd backend
mvn test
```

### Frontend Tests
```bash
cd frontend
ng test
```

## Building for Production

### Backend
```bash
cd backend
mvn clean package
```

This creates a JAR file in `target/` directory.

### Frontend
```bash
cd frontend
ng build --configuration production
```

Build artifacts are stored in `dist/`.

## Deployment

The project uses GitLab CI for automated deployment:

- **Stages**:
  - Cleanup
  - Test
  - Build
  - Publish
  - Deploy to UAT
  - Deploy to Production

Pipelines are triggered on commits to specific branches (e.g., `main` for production).

For manual deployment:
1. Build the backend JAR.
2. Build the frontend dist.
3. Deploy to your server/container environment (e.g., Docker, Kubernetes).

## Project Structure

```
dr-blythe/
├── backend/                 # Spring Boot backend
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/        # Java source code
│   │   │   └── resources/   # Config files, migrations
│   │   └── test/            # Unit tests
│   ├── pom.xml              # Maven configuration
│   └── docker-compose.yml   # Local DB setup
├── frontend/                # Angular frontend
│   ├── src/
│   │   ├── app/             # Angular components, services
│   │   └── assets/          # Static assets
│   ├── angular.json         # Angular config
│   └── package.json         # NPM dependencies
├── openapi/                 # API specifications
├── .gitlab-ci.yml           # CI/CD pipeline
├── docker-compose.yml       # Project-wide Docker setup
└── README.md                # This file
```

## Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature-name`.
3. Make your changes and commit: `git commit -m 'Add some feature'`.
4. Push to the branch: `git push origin feature/your-feature-name`.
5. Open a pull request.

### Code Style
- **Backend**: Follow Java coding standards, use Spring Boot conventions.
- **Frontend**: Use Angular CLI linting, follow Angular style guide.
- Ensure all tests pass before submitting PRs.

## Support

For questions or issues:
- Check the API documentation.
- Review existing issues in the repository.
- Contact the development team.

## License

This project is licensed under [Your License Here]. See LICENSE file for details.
