# Eureka Service Registry

A service discovery and registration server built using **Spring Boot** and **Netflix Eureka Server**. It provides a central registry where microservices can register themselves and discover other services in a distributed system.

## Overview

In a microservices architecture, services need a reliable way to discover and communicate with each other without depending on hardcoded hostnames or IP addresses.

This project uses Netflix Eureka Server as a central service registry.

The application also includes a simple REST API for addition, implemented as a basic endpoint demonstration.

## Tech Stack

- Java 17
- Spring Boot 3.4.2
- Spring Cloud 2024.0.1
- Netflix Eureka Server
- Spring Web
- Maven
- Lombok

## Features

- Centralized service registration and discovery.
- Eureka dashboard for viewing registered service instances.
- Standalone Eureka Server configuration.
- Configurable Spring profiles.
- REST API endpoint for addition.
- Maven Wrapper for consistent project builds.

## Project Structure

```text
eureka-service-registry/
├── src/
│   ├── main/
│   │   ├── java/com/hulkhiretech/payments/
│   │   │   ├── EurekaServiceRegistryApplication.java
│   │   │   └── controller/
│   │   │       └── AdditionController.java
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── application-local.properties
│   │       ├── application-dev.properties
│   │       ├── application-qa.properties
│   │       ├── application-uat.properties
│   │       └── application-prod.properties
│   └── test/
│       └── java/
├── .mvn/
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## Configuration

The default configuration is in `application.properties`.

- Application name: `eureka-service-registry`
- Server port: `8761`
- Active profile: `local`

The local profile configures the application as a standalone Eureka Server by disabling client registration and registry fetching.

## Getting Started

### Prerequisites

- Java 17 or later
- Maven (optional, as the project includes Maven Wrapper)

### Clone the Repository

```bash
git clone https://github.com/KalpakRamidwar/eureka-service-registry.git
cd eureka-service-registry
```

### Run Tests

Windows PowerShell:

```powershell
.\mvnw.cmd clean test
```

macOS/Linux:

```bash
./mvnw clean test
```

### Start the Application

Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

macOS/Linux:

```bash
./mvnw spring-boot:run
```

## Eureka Dashboard

After starting the application, open:

```text
http://localhost:8761
```

The Eureka dashboard allows you to view the service registry and registered instances.

## Sample REST API

The project includes a simple addition endpoint.

**Endpoint:** `GET /add`

**Example request:**

```http
GET http://localhost:8761/add?num1=10&num2=20
```

**Example response:**

```text
30
```

## Testing

Run the test suite using:

```bash
./mvnw clean test
```

The current test suite includes a Spring Boot application context loading test.

## Author

**Kalpak Ramidwar**

- GitHub: [KalpakRamidwar](https://github.com/KalpakRamidwar)