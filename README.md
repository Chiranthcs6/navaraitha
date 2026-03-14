# Navaritha 

**Navaritha** is a comprehensive marketplace web application designed for farmers to rent and lease farming equipment efficiently. 

## Features

- **Equipment Marketplace:** Browse and rent farming equipment from other farmers.
- **User Authentication:** Secure login and registration flows (powered by JWT & bcrypt).
- **Responsive UI:** Custom-built frontend interface using Vanilla HTML, CSS, and JS.
- **File Uploads:** Support for uploading equipment images.
- **Real-time Updates:** WebSocket integration for real-time capabilities.
- **Containerized Architecture:** Fully dockerized (via Podman/Docker Compose) for simple deployment and environment consistency.

##  Tech Stack

- **Frontend:** HTML5, Vanilla JavaScript, CSS. Served statically via Nginx.
- **Backend:** Node.js (v22), Express.js
- **Databases:** 
  - **PostgreSQL** (Relational data, User accounts, etc.)
  - **MongoDB** (NoSQL data storage)
- **Infrastructure:** Podman / Docker Compose, Nginx (Reverse Proxy)

##  Architecture Overview

The application runs using a multi-container architecture orchestrated by `podman-compose` / `docker-compose`:

1. **Nginx (`navaritha_nginx`)**: Exposed on port `9900`. Serves static files from the `/public` directory and proxies any requests to `/api/` to the backend Node.js server.
2. **Node.js API (`navaritha_node`)**: Runs the backend application on port `3000` internally. Connects to both Postgres and MongoDB.
3. **PostgreSQL (`navaritha_postgres`)**: Runs PostgreSQL v18.3. Uses `./db/psql_init.sql` for initialization.
4. **MongoDB (`navaritha_mongo`)**: Runs MongoDB v4.4. 

##  Getting Started

### Prerequisites

Ensure you have one of the following installed on your system:
- [Podman](https://podman.io/) & [Podman Compose](https://github.com/containers/podman-compose) (Recommended)
- [Docker](https://www.docker.com/) & Docker Compose

### Installation & Execution

1. **Clone the repository** (if you haven't already)
   ```bash
   git clone https://github.com/therexdy/navaritha.git
   cd navaritha
   ```

2. **Start the containers**
   Using Podman:
   ```bash
   podman-compose up -d
   ```
   Or using Docker:
   ```bash
   docker-compose up -d
   ```

3. **Access the Application**
   - **Frontend:** Open your browser and navigate to `http://localhost:9900`
   - **Backend API:** Available at `http://localhost:9900/api/`

##  Project Structure

```text
.
├── app_media/          # Uploaded media and equipment images
├── db/                 # Database initialization scripts (psql_init.sql, etc.)
├── nginx.conf          # Nginx configuration (Routing & Reverse Proxying)
├── podman-compose.yml  # Container orchestration setup
├── public/             # Frontend assets (HTML, CSS, JS)
├── src/                # Backend Node.js source code (main.js)
├── package.json        # Node.js dependencies and scripts
└── README.md           # Project documentation
```

##  Environment & Configuration

Environment variables and configurations are pre-defined in `podman-compose.yml`. For production, ensure you override these with secure credentials:
- **Postgres:** `POSTGRES_USER`, `POSTGRES_PASSWORD`
- **Mongo:** `MONGO_URL`
- **Node:** `JWT_SECRET`, `PORT`, and Database connection details.

##  License

This project is licensed under the ISC License.
