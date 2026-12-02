FROM gradle:8.10.2-jdk17-alpine AS builder
WORKDIR /home/gradle/project
RUN chown gradle:gradle .
COPY --chown=gradle:gradle . .
USER gradle
RUN gradle --no-daemon bootJar

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
RUN addgroup -S spring && adduser -S -u 1001 -G spring spring
COPY --from=builder /home/gradle/project/build/libs/shoplite.jar /app/app.jar
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}
USER spring:spring
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
