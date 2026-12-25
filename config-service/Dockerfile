FROM eclipse-temurin:17-jre-alpine
## VOLUME /tmp
RUN apk add --no-cache curl
WORKDIR /app
COPY target/*.jar app.jar
ENTRYPOINT [ "java", "-jar", "app.jar" ]

