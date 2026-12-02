FROM gradle:8.10.2-jdk17-alpine as builder
workdir /home/gradle/project
copy --chown=gradle:gradle . .
run chown -R gradle:gradle /home/gradle/project
user gradle
run ./gradlew bootjar --no-daemon

from eclipse-temurin:17-jre-alpine
workdir /app
run addgroup -S spring && adduser -S -u 1001 spring -G spring
copy --from=builder /home/gradle/project/build/libs/shoplite.jar /app/app.jar
user spring:spring
expose 8080
entrypoint ["java", "-jar", "/app/app.jar"]
