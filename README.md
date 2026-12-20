# DocMind – AI-Powered Document Assistant

DocMind is a full-stack, Retrieval-Augmented Generation (RAG) based document assistant. It allows users to upload documents and interact with their content through an AI-powered question-answering system.

The application uses Spring Boot for backend services, React for the frontend, PostgreSQL with pgvector for vector storage, and OpenAI models for embeddings and AI-generated responses.

## Features

- User registration and login using JWT authentication.
- Document upload and management.
- Document-based question answering using RAG.
- Semantic similarity search.
- Vector storage using PostgreSQL and pgvector.
- REST API integration between frontend and backend.
- Interactive React-based user interface.

## Tech Stack

### Backend

- Java 21
- Spring Boot 4
- Spring AI
- Spring Data JPA
- Spring Security
- JWT Authentication
- Maven

### Frontend

- React 19
- TypeScript
- Vite
- Tailwind CSS
- Axios
- Zustand

### Database and AI

- PostgreSQL
- pgvector
- OpenAI API

## Project Structure

```text
DocMind/
├── src/
│   └── main/
│       └── java/
│       └── resources/
├── frontend/
│   └── docmind-frontend/
│       ├── public/
│       ├── src/
│       └── package.json
├── docker-compose.yml
├── init.sql
├── pom.xml
├── mvnw.cmd
└── README.md
```

## Prerequisites

Install the following before running the project:

- Java 21
- Node.js and npm
- Docker Desktop
- Git
- OpenAI API key with available API credits

## Installation and Setup

### 1. Clone the Repository

```bash
https://github.com/TejasRaypalwar/DocMind
```

### 2. Start PostgreSQL Using Docker

```bash
docker compose up -d
```

PostgreSQL configuration:

| Setting  | Value    |
| -------- | -------- |
| Database | docmind  |
| Username | postgres |
| Password | postgres |
| Port     | 5434     |

### 3. Configure Environment Variables

Set your OpenAI API key and other required environment variables.

Never commit API keys or private credentials to GitHub.

### 4. Run the Backend

From the project root:

```bash
.\mvnw.cmd spring-boot:run
```

Backend URL:

`http://localhost:8081`

Swagger API documentation:

`http://localhost:8081/swagger-ui/index.html`

### 5. Run the Frontend

Open another terminal:

```bash
cd frontend/docmind-frontend
npm install
npm run dev
```

Frontend development URL:

`http://localhost:5173`

## API Endpoints

| Method | Endpoint                       | Description         |
| ------ | ------------------------------ | ------------------- |
| POST   | /api/v1/auth/register          | Register user       |
| POST   | /api/v1/auth/login             | User login          |
| POST   | /api/v1/documents/upload       | Upload document     |
| GET    | /api/v1/documents              | Get documents       |
| DELETE | /api/v1/documents/{id}         | Delete document     |
| POST   | /api/v1/chat/query             | Ask questions       |
| POST   | /api/v1/chat/stream            | Stream AI responses |
| POST   | /api/v1/chat/search/similarity | Semantic search     |

## Important Notes

- OpenAI API access requires a valid API key and available API credits.
- Keep credentials and secret keys outside the Git repository.
- The frontend and backend run on separate development servers.
- Configure the frontend API base URL to point to the backend.

## Future Improvements

- Support for additional document formats.
- Improved document processing.
- Better chat history management.
- Deployment to a cloud platform.
- Additional AI model integrations.

## Author

Tejas Raypalwar

Developed as a full-stack learning project using Java, Spring Boot, React, PostgreSQL, and AI technologies.
