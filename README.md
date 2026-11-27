# RateMyBite API

Backend REST API for **RateMyBite**, a food-scanning application developed as part of my university thesis.

The application allows users to search for and evaluate food products based on their ingredients and nutritional information. Products can be retrieved using their barcode or name, while the API also supports managing products, ingredients, companies, and food categories.

## Prerequisites

Before running the application locally, make sure you have installed:

- [Java JDK 21](https://adoptium.net/temurin/releases/?version=21)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Git](https://git-scm.com/)

If you want to run the API inside Docker, Java does not need to be installed on your machine.

## Getting Started

Clone the repository:

```bash
git clone https://github.com/akapno/ratemybite-api.git
cd ratemybite-api
```

## Option 1: Run Locally with Docker PostgreSQL

This option runs PostgreSQL in a Docker container while the Spring Boot application runs directly on your machine.

### 1. Start the database

The project includes a Docker Compose configuration for PostgreSQL.

Start the database container:

```bash
docker compose up -d db
```

This starts PostgreSQL with the following configuration:

| Setting | Value |
|---|---|
| Database | ratemybite |
| Username | user |
| Password | password |
| Host port | 5332 |
| Container port | 5432 |

Check that the database is running:

```bash
docker compose ps
```

### 2. Configure the application

The application uses the following database configuration:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5332/ratemybite
spring.datasource.username=user
spring.datasource.password=password
spring.datasource.driver-class-name=org.postgresql.Driver
```

Make sure the database exists before starting the application.

Configure the image upload directory in `application.properties`:

```properties
file.upload-dir=<YOUR_IMAGE_DIRECTORY>
```

### 3. Run the application

On Windows:

```powershell
.\gradlew.bat bootRun
```

On Linux/macOS:

```bash
./gradlew bootRun
```

The API will start at:

```text
http://localhost:8080
```

## Option 2: Run Everything with Docker

This option runs both the Spring Boot API and PostgreSQL in Docker containers.

### 1. Build the application image

Build the Docker image from the project root:

```bash
docker compose build
```

### 2. Start the containers

```bash
docker compose up -d
```

Check the container status:

```bash
docker compose ps
```

The API will be available at:

```text
http://localhost:8080
```

To view the application logs:

```bash
docker compose logs -f api
```

To stop the containers:

```bash
docker compose down
```

To stop the containers and delete the database volume as well:

```bash
docker compose down -v
```

**Warning:** The last command permanently deletes the PostgreSQL data stored in the Compose volume.

## Testing

API requests can be tested using Postman.

[<img src="https://run.pstmn.io/button.svg" alt="Run In Postman" style="width: 128px; height: 32px;">](https://god.gw.postman.com/run-collection/37874119-38a5386f-26e0-461d-b439-8dd5ae8f8021?action=collection%2Ffork&source=rip_markdown&collection-url=entityId%3D37874119-38a5386f-26e0-461d-b439-8dd5ae8f8021%26entityType%3Dcollection%26workspaceId%3D1e5509ba-7062-4d0d-90ec-ef407f75721e)
## Database

The application uses PostgreSQL as its relational database.

Hibernate manages entity persistence through Spring Data JPA. The database schema is updated automatically during application startup using the configured Hibernate DDL strategy.
