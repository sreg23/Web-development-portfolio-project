
# Bucket List Manager — MERN Stack

A full-stack web application developed as part of my Computer Science coursework at Oregon State University and subsequently modernized for my professional software engineering portfolio.

## Live Demo

- [Launch Application](https://web-development-portfolio-project-1.onrender.com)
- [Professional Portfolio](https://sreg23.github.io/projects/)

The application uses a shared sample database. Initial loading may take longer when the backend service is idle.

## Features

- Create, view, update, and delete bucket list entries.
- Manage activities, target years, and deadlines.
- Responsive React user interface.
- Client-side navigation using React Router.
- Server-side data validation and error handling.
- Persistent cloud-hosted database storage.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, JavaScript, HTML5, CSS3 |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas |
| ODM | Mongoose 9 |
| API | REST, JSON, HTTP |
| Routing | React Router |
| Deployment | Render |
| Version Control | Git, GitHub |

## Application Architecture

The application separates the presentation, application logic, and data persistence layers.

```mermaid
flowchart TD
    A[User Browser] --> B[React Frontend]
    B <-->|HTTP / JSON| C[Express REST API]
    C <--> D[Mongoose Data Model]
    D <--> E[(MongoDB Atlas)]
```

- **Frontend:** React components, forms, navigation, and API requests.
- **Controller:** Express routes, request processing, and HTTP responses.
- **Model:** Mongoose schema definitions, validation, and database operations.
- **Database:** MongoDB Atlas for persistent document storage.

## REST API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/buckets` | Retrieve all bucket list entries |
| GET | `/buckets/:id` | Retrieve a specific entry |
| POST | `/buckets` | Create a new entry |
| PUT | `/buckets/:id` | Update an existing entry |
| DELETE | `/buckets/:id` | Delete an entry |

## Database Schema

Each bucket list document contains the following fields:

| Field | Type | Description |
|---|---|---|
| `_id` | ObjectId | Unique document identifier |
| `bucketTitle` | String | Bucket list title |
| `bucketActivity` | String | Activity description |
| `targetYear` | Number | Target completion year |
| `deadlineDate` | Date | Completion deadline |

The Mongoose model enforces required fields, string trimming, year validation, and deadline validation.

## Repository Structure

```text
Web-development-portfolio-project/
├── backend/
│   ├── bucketList-controller.mjs
│   ├── bucketList-model.mjs
│   ├── package.json
│   └── package-lock.json
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── package-lock.json
├── .gitignore
└── README.md
```

## Local Development

### Prerequisites

- Node.js 22.12 or newer within a supported Node.js release line
- npm
- MongoDB database or MongoDB Atlas account
- Git

### Clone the Repository

```bash
git clone https://github.com/sreg23/Web-development-portfolio-project.git
cd Web-development-portfolio-project
```

### Start the Backend

```bash
cd backend
npm ci
```

Create a `.env` file inside the backend directory with your own MongoDB connection string:

```env
MONGODB_CONNECT_STRING=your_mongodb_connection_string
PORT=3000
```

Start the backend:

```bash
npm start
```

### Start the Frontend

Open a separate terminal from the repository root:

```bash
cd frontend
npm ci
npm start
```

The frontend development server proxies relative API requests to the local backend.

Do not commit environment files or database credentials to version control.

## Deployment

The frontend and backend are deployed as separate Render services, with MongoDB Atlas providing cloud-hosted database storage.

GitHub integration enables automatic deployment when changes are pushed to the main branch.

## Maintenance and Modernization

Following the initial academic implementation, the application was updated to improve maintainability and deployment readiness.

- Migrated the backend from Mongoose 6 to Mongoose 9.
- Modernized database connection and update operations.
- Improved database update validation.
- Removed unnecessary frontend dependencies.
- Applied compatible dependency security patches.
- Verified production builds and live CRUD functionality.

## Demo Limitations

This application is an educational portfolio demonstration rather than a production multi-user service. The public demo uses shared sample data and does not implement individual user authentication.

The Order page is an experimental feature retained from the original academic coursework. It demonstrates React form handling and is not intended to function as a production e-commerce or payment processing system.

The Bucket List Manager is the primary functional component of this project.

## Author

**Reggie Smith**

Computer Science — Oregon State University

- [Professional Portfolio](https://sreg23.github.io/)
- [GitHub Profile](https://github.com/sreg23)
