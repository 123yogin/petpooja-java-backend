# RestroSuite — Restaurant POS Backend

Spring Boot backend for a Petpooja-style restaurant point-of-sale and management
platform. Exposes REST + WebSocket APIs for ordering, billing, kitchen, inventory,
staff, and analytics. Pairs with the UI in
[petpooja-java-frontend](https://github.com/123yogin/petpooja-java-frontend).

## Features

- **Authentication** with AWS Cognito, backed by JWT (JJWT) and Spring Security
- **Orders & billing** including GST-aware invoicing, with **PDF invoice generation** (PDFBox)
- **QR codes** for table/menu access (ZXing)
- **Real-time updates** over WebSocket (e.g. kitchen/order events)
- **Accounts receivable, analytics**, and scheduled jobs
- Health and metrics via **Spring Boot Actuator**
- Automatic database initialisation and SQL migrations (incl. GST)

## Tech stack

- Java + Spring Boot (Web, Data JPA, Security, WebSocket, Actuator)
- PostgreSQL (production) / H2 (tests)
- AWS Cognito + JWT (JJWT, Nimbus JOSE)
- PDFBox (invoices), ZXing (QR codes), Lombok, dotenv-java
- Maven; Dockerfile included

## Getting started

```bash
cp .env.example .env          # DB connection + Cognito config
./mvnw spring-boot:run        # starts the API (Windows: mvnw.cmd spring-boot:run)
```

Build a jar / run in Docker:

```bash
./mvnw clean package          # or build-jar.bat on Windows
docker build -t restrosuite .
docker run --env-file .env -p 8080:8080 restrosuite
```

HTTP request samples are in `auth.http`, `orders.http`, and `billing.http`.

## Project structure

```
src/main/java/com/example/restrosuite/
├─ config/       Security, Cognito, WebSocket, Scheduler, exception handling, DB init
├─ controller/   Orders, Billing, Analytics, AccountsReceivable, ...
└─ RestroSuiteApplication.java
database_schema.sql, database_migration*.sql   schema + migrations
```
