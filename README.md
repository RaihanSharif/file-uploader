# File Uploader

A full-stack file storage application inspired by Google Drive, allowing users to manage personal files and organise them into folders. Built with Node.js, Express and PostgreSQL, with cloud-based file storage.

## Screenshots

![File Uploader - login](./docs/screenshots/signup.png)
![File Uploader - folder](./docs/screenshots/folder.png)
![File Uploader - breadcrumbs](./docs/screenshots/breadcrumbs.png)

## Features

- **User authentication** – Register and log in using Passport.js, with password hashing and persistent sessions.
- **Folder management** – Create, rename and delete folders, including nested folder structures.
- **File uploads** – Upload files to cloud storage, with a 50MB upload limit.
- **File management** – Download, rename and delete uploaded files.
- **User-specific storage** – Files and folders are associated with individual accounts.
- **Persistent sessions** – Sessions are stored in PostgreSQL rather than relying on in-memory storage.

## Tech Stack

| Technology                  | Purpose                                                    |
| --------------------------- | ---------------------------------------------------------- |
| **Node.js**                 | JavaScript runtime for the backend                         |
| **Express 5**               | HTTP server, routing and middleware                        |
| **EJS**                     | Server-side rendering of dynamic HTML views                |
| **PostgreSQL (Neon)**       | Relational database for users, files, folders and sessions |
| **Prisma ORM**              | Database modelling, queries and schema management          |
| **Passport.js**             | Local authentication strategy                              |
| **bcryptjs**                | Password hashing and verification                          |
| **express-session**         | User session management                                    |
| **Multer**                  | Multipart file uploads and request handling                |
| **Supabase Storage**        | Cloud storage for uploaded files                           |
| **Render**                  | Application hosting and deployment                         |
| **JavaScript (ES Modules)** | Application logic and modular code organisation            |

## Getting Started

### Prerequisites

- Node.js (20.11+)
- npm
- PostgreSQL database
- Supabase project with a storage bucket

### Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/RaihanSharif/file-uploader.git
cd file-uploader
npm install
```

### Environment variables

Create a `.env` file in the project root:

```env
DATABASE_URL=your_postgresql_connection_string
SESSION_SECRET=your_session_secret
SUPABASE_URL=your_supabase_project_url
SUPABASE_API=your_supabase_api_key
```

Create a Supabase Storage bucket named `TOPFileUploader`.

### Database setup

Generate the Prisma client and synchronise the database schema:

```bash
npx prisma generate
npx prisma db push
```

### Run locally

Start the application:

```bash
npm start
```

Open `http://localhost:3000`.

For development, you can also use:

```bash
npm run dev
```

## Deployment

The application was deployed using three cloud services:

| Service  | Responsibility                |
| -------- | ----------------------------- |
| Render   | Hosts the Express application |
| Neon     | Managed PostgreSQL database   |
| Supabase | Cloud file storage            |

The application separates file storage from relational data: Supabase stores uploaded files, while PostgreSQL stores file metadata, folder relationships and user information.

**Live demo:** The application has been deployed to Render, but the live instance may be unavailable because its functionality depends on an active Supabase Storage service. No live demo link is provided.

## Engineering Decisions

### Separating file storage and metadata

Files are stored in Supabase Storage, while PostgreSQL stores their metadata and relationships using Prisma.

This keeps binary file storage separate from the relational data used to organise and manage files.

### Relational data modelling

Prisma models users, sessions, folders and files.

Folders use a self-referencing relationship to support nested structures. Database constraints also prevent duplicate folder and file names within the same location.

### Authentication and session management

Passport.js handles local authentication, with bcrypt used for password verification.

Express sessions are persisted using a Prisma-backed session store, allowing sessions to survive application restarts.

### File handling

Multer handles multipart file uploads using memory storage, with a 50MB file-size limit.

Files are uploaded to Supabase, while their storage paths and metadata are maintained in PostgreSQL. Downloading, renaming and deleting files involves coordinating changes across both services.

## Project Structure

```text
file-uploader/
├── controllers/       # Request handling and application logic
├── middleware/        # Authentication and validation
├── prisma/
│   ├── queries/       # Database operations
│   └── schema.prisma  # Database models
├── public/            # Static assets
├── routes/            # Application routes
├── views/             # EJS templates
├── app.js             # Application entry point
├── mountRoutes.js     # Middleware and route configuration
├── prisma.config.js   # Prisma configuration
└── package.json       # Dependencies and scripts
```

## What I Learned

- Building a full-stack application with Express and PostgreSQL.
- Implementing authentication and persistent session management.
- Modelling relational data and nested folder structures with Prisma.
- Handling file uploads and downloads using Multer and Supabase Storage.
- Coordinating database operations with external cloud services.
- Deploying an application using Render, Neon and Supabase.
