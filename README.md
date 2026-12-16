# Volunteer Shift Hub

This Spring Boot project is set up for the Volunteer Shift Hub REST API. The current setup includes Spring MVC, JPA, Bean Validation, Spring Security's JWT resource-server dependencies, and an Actuator health endpoint. The domain endpoints, JWT configuration, and role and ownership rules are part of the application implementation.

[Volunteer Shift Hub project brief](https://drive.google.com/file/d/1j5TrJNPszaodRXk0bd2Aw2U3Tcd1PLye/view)

## Run locally

Use JDK 17 or newer and run these commands from this directory. The Maven Wrapper downloads the pinned Maven version on its first run.

```sh
./mvnw spring-boot:run
```

The default `local` profile runs on loopback with an in-memory H2 database. Check startup from another terminal.

```sh
curl -fsS http://127.0.0.1:8080/actuator/health
```

A successful response contains `"status":"UP"`.

## Run with PostgreSQL

Stop the local app before running Docker Compose so port 8080 is free.

```sh
docker compose up --build
```

The app uses the `postgres` profile and listens on the same loopback URL. Compose keeps database data in the `volunteer_db` volume. Its default database password is for local development. Set `VOLUNTEER_DB_PASSWORD` in your environment or `.env` before the first start to use a different password.

To run the app against an existing PostgreSQL database, set `VOLUNTEER_DB_URL` to its JDBC URL and supply `VOLUNTEER_DB_USER` and `VOLUNTEER_DB_PASSWORD`. Start the app with `./mvnw spring-boot:run -Dspring-boot.run.profiles=postgres`.

## Verify and package

```sh
./mvnw verify
```

Verification runs the application smoke test with H2 and packages the executable JAR in `target/`. GitHub Actions runs the same verification on pushes and pull requests.
