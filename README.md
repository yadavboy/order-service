# Order Service

Sample Spring Boot Order Service upgraded to **Spring Boot 3.5.9** and **Java 21**.

## Build and run

```bash
mvn clean verify
mvn spring-boot:run
```

The application runs on port `5000`.

## API

```http
GET http://localhost:5000/orders
```

Returns the sample orders sorted by price in ascending order.

## Build and run with Docker

Build the JAR and Docker image:

```bash
mvn clean package -DskipTests
docker build -t order-service:latest .
```

Run locally:

```bash
docker run --rm -p 5000:5000 order-service:latest
```

Test the endpoint at `http://localhost:5000/orders`.

## AWS CodeBuild

The included `buildspec.yml` selects the Corretto 21 runtime and packages `target/order-service.jar` as the build artifact.

## AWS ECR / ECS

Push the Docker image to an ECR repository, then reference its full image URI in an ECS task definition. Configure the container port as `5000`.
