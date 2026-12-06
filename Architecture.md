## Architecture

### Overview
The system works within two Docker containers in a private bridge network. Everything is set up using bash scripts (without Docker Compose).

    host (Bash scripts, ./sis)
       |
       |  docker exec
       v
    +-----------+    sis-net (bridge)    +-----------+
    |  sis-app  | ---------------------> |  sis-db   |
    |  C++ CLI  |       port 5432        | PostgreSQL|
    +-----------+                        +-----------+
                                               |
                                         sis-db-data (volume)

### Containers
- **sis-db**: official `postgres:latest` Docker image. Data is persisted in the named volume `sis-db-data` mounted at `/var/lib/postgresql`.
- **sis-app**: our own image created by the `Dockerfile` (multi-stage build on Ubuntu 24.04, runs as non-root `sis` user). It is kept alive using `sleep infinity`, all commands are executed inside the container using `docker exec`.

### Scripts
- `start.sh`: sets up the network, volume, starts the database, waits for `pg_isready`, builds the image, starts `sis-app`, checks if `sis-app` can access `sis-db`.
- `stop.sh`: removes containers and the network, retains the volume.
- `status.sh`: prints the status of containers, network and volume.
- `push.sh`: pushes the image for both architectures (amd64, arm64) to Docker Hub.
- `./sis`: forwards CLI commands to `sis-app`.
- All configurations are provided via `.env` (template: `.env.example`).

### C++ application (Week 3)
- C++17, CMake, libpqxx for PostgreSQL.
- Planned commands: `add`, `list`, `update`, `delete`.
- Parameterized queries, transaction management, input validation, logging.
- Unit/integration tests using GoogleTest, automated in CI.