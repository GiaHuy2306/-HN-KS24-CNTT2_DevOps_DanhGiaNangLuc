FROM gradle:8.10.2-jdk17-alpine AS build
WORKDIR /workspace
COPY . .
RUN gradle --no-daemon bootJar

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
RUN addgroup -S shoplite && adduser -S shoplite -G shoplite
COPY --from=build /workspace/build/libs/shoplite.jar /app/shoplite.jar
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}
USER shoplite
EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s --start-period=45s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1:8080/actuator/health || exit 1
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
