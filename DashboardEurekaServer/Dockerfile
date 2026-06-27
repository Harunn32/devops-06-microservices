# --- Aşama 1: Derleme (Build Stage) ---
FROM eclipse-temurin:21-jdk-jammy AS builder
WORKDIR /app

COPY build.gradle settings.gradle ./
COPY DashboardEurekaServer ./DashboardEurekaServer

RUN apt-get update && apt-get install -y wget unzip && \
    wget https://services.gradle.org/distributions/gradle-8.5-bin.zip -P /tmp && \
    unzip -d /opt/gradle /tmp/gradle-8.5-bin.zip && \
    ln -s /opt/gradle/gradle-8.5/bin/gradle /usr/bin/gradle

RUN gradle :DashboardEurekaServer:bootJar --no-daemon

# --- Aşama 2: Çalışma Zamanı (Run Stage) ---
FROM eclipse-temurin:21-jre-jammy
WORKDIR /app

RUN useradd -ms /bin/bash springuser
USER springuser

COPY --from=builder /app/DashboardEurekaServer/build/libs/*.jar app.jar
EXPOSE 8761
ENTRYPOINT ["java", "-jar", "app.jar"]