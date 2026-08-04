# syntax=docker/dockerfile:1

# ---------- Build Stage ----------
FROM eclipse-temurin:17-jdk AS builder

WORKDIR /app

# Copy Maven wrapper and pom first (better cache)
COPY .mvn .mvn
COPY mvnw .
COPY pom.xml .

RUN chmod +x mvnw

# Download dependencies into a persistent cache mount, so the Maven local
# repo survives across builds even when this layer itself gets invalidated
# or Docker's build cache is pruned. Without this, every build re-resolves
# the entire Spring Boot BOM tree from Maven Central from scratch.
RUN --mount=type=cache,target=/root/.m2 \
    ./mvnw dependency:go-offline

# Copy application source
COPY src src

# Build application
RUN --mount=type=cache,target=/root/.m2 \
    ./mvnw clean package -DskipTests

# ---------- Runtime Stage ----------
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY --from=builder /app/target/*.jar app.jar

EXPOSE 8081

ENTRYPOINT ["java", "-jar", "app.jar"]