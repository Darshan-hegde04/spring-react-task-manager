
# Stage 1: Build the application
FROM maven:3.9.11-eclipse-temurin-17 AS build

WORKDIR /app

# Copy Maven configuration
COPY pom.xml .

# Copy application source
COPY src ./src

# Build executable JAR
RUN mvn -B -DskipTests package


# Stage 2: Run the application
FROM eclipse-temurin:17-jre

WORKDIR /app

# Copy packaged JAR from build stage
COPY --from=build /app/target/api-0.0.1-SNAPSHOT.jar app.jar

# Application port
EXPOSE 8080

# Start Spring Boot
ENTRYPOINT ["java", "-jar", "app.jar"]
