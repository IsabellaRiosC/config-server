# Config Server

## Run locally

1. Build:
   mvn clean package
2. Run:
   mvn spring-boot:run

## Run with Docker Compose

0. Configure env variables (single source for Redis port):
   copy .env.example .env
   # edit .env and set REDIS_PORT if needed
1. Start container:
   docker compose up -d --build
2. Check running container:
   docker ps --filter "name=container-config-server"
3. Stop container:
   docker compose down

Config Server URL:
- http://localhost:8888

Health endpoint:
- http://localhost:8888/actuator/health

## Notes

- `docker-compose.yml` creates the container with name `container-config-server`.
- `REDIS_PORT` is centralized in `.env` (default in `.env.example` is `6379`). Change it there to avoid editing multiple files.
- `config-repo` is mounted as read-only in `/app/config-repo` so native config files are available inside the container.
- The Docker image builds the JAR inside a Maven build stage, so no local `target/*.jar` is required before `docker compose up --build`.
- This service is ready to be registered in Eureka in the next step.
