# Dr. Blythe Frontend - Angular Web Application

This is the frontend web application for the Dr. Blythe medical management system, built with Angular. It provides a user-friendly interface for managing doctors, patients, appointments, and viewing analytics dashboards.

## Features

- **Doctor Management**: Add, view, edit, and manage doctor profiles and schedules.
- **Patient Management**: Register and manage patient records, medical history, and appointments.
- **Appointment Scheduling**: Create, view, and edit appointments with calendar integration.
- **Dashboard**: Interactive charts and reports using ApexCharts for insights into system metrics.
- **Responsive Design**: Built with Angular Material for a modern, mobile-friendly UI.

## Prerequisites

- Node.js (version 18 or higher)
- Angular CLI (install globally: `npm install -g @angular/cli`)

## Development Setup

### Install Dependencies

```bash
npm install
```

### Development Server

Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The application will automatically reload if you change any of the source files.

```bash
ng serve
```

### Code Scaffolding

Run `ng generate component component-name` to generate a new component. You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

## Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory.

```bash
ng build --configuration production
```

## Running Unit Tests

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).

```bash
ng test
```

## Running End-to-End Tests

Run `ng e2e` to execute the end-to-end tests via a platform of your choice. To use this command, you need to first add a package that implements end-to-end testing capabilities.

```bash
ng e2e
```

## API Integration

The frontend communicates with the Dr. Blythe backend API (running on `http://localhost:8080`) for all data operations. Ensure the backend is running before starting the frontend.

## Project Structure

```
frontend/
├── src/
│   ├── app/
│   │   ├── components/       # UI components (doctors, patients, appointments)
│   │   ├── services/         # API services
│   │   ├── models/           # TypeScript interfaces
│   │   └── utils/            # Utility functions
│   ├── assets/               # Static assets (images, styles)
│   └── environments/         # Environment configurations
├── angular.json              # Angular CLI config
└── package.json              # NPM dependencies
```

## Further Help

To get more help on the Angular CLI use `ng help` or go to the [Angular CLI Overview and Command Reference](https://angular.io/cli) page.
