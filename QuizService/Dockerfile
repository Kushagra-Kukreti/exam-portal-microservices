
# Stage 1: Build the application
FROM gradle:9.8.2-jdk21 AS build

WORKDIR /app

# Copy Gradle configuration first
COPY gradlew .
COPY gradle ./gradle
COPY build.gradle .
COPY settings.gradle .

# Download dependencies
RUN chmod +x gradlew

# Copy application source
COPY src ./src

# Build executable Spring Boot JAR
RUN ./gradlew bootJar --no-daemon \
    && find build/libs -maxdepth 1 -name "*.jar" ! -name "*-plain.jar" \
       -exec cp {} /app/app.jar \;

# Stage 2: Run the application
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY --from=build /app/app.jar app.jar

EXPOSE 9082

ENTRYPOINT ["java", "-jar", "app.jar"]
