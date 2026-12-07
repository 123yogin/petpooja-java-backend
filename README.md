# RestroSuite — Restaurant POS Backend

A Spring Boot REST and WebSocket backend built for restaurant point-of-sale, QR table ordering, GST-compliant invoicing, inventory, and staff operations.

## Features

- **Authentication & Role-Based Access Control (RBAC)**: Dual authentication supporting AWS Cognito (signup, signin, email confirmation, resend code, JWKS signature verification, and automatic Cognito group assignment) alongside local JWT authentication with BCrypt password hashing. Enforces role permissions (`ADMIN`, `MANAGER`, `CASHIER`, `KITCHEN`) across endpoints via `SecurityConfig`.
- **Order Management & Real-Time Kitchen Updates**: Full order lifecycle (`CREATED`, `IN_PROGRESS`, `COMPLETED`) with customizable modifier groups and add-ons (`ModifierController`, `OrderService`), plus real-time broadcasts over STOMP/SockJS WebSockets (`/ws` to `/topic/orders`).
- **QR Code Table Self-Ordering**: Generates per-table QR codes pointing to the frontend ordering route (`QrCodeService`, `TableController`) and exposes public customer endpoints (`/api/customer/**`) to browse available menu items, place or append table orders, track status, and download bills.
- **GST-Compliant Billing & PDF Invoices**: Generates single-order and combined table bills (`BillingController`) with intra-state CGST/SGST and inter-state IGST calculations, HSN codes, discounts, and downloadable PDF or plain-text invoices via Apache PDFBox (`InvoiceService`).
- **Inventory, Suppliers & Purchase Orders**: Tracks ingredients with low-stock thresholds, links recipes to menu items (`InventoryController`), automatically deducts ingredient stock when bills are generated, and manages suppliers (`SupplierController`) and purchase orders (`PurchaseOrderController`).
- **Payments & Accounts Receivable**: Records bill payments (`PaymentController`) and provides accounts receivable summaries, pending balances, overdue tracking, and per-customer breakdowns (`AccountsReceivableController`).
- **Staff, Attendance, Leave, Payroll & Tasks**: Manages employee profiles (`EmployeeController`), check-in/check-out attendance (`AttendanceController`), leave requests (`LeaveController`), monthly payroll generation and payment status (`PayrollController`), and staff task assignments (`TaskController`).
- **Multi-Outlet Support & Analytics**: Supports multiple restaurant outlets (`OutletController`) and analytics endpoints (`AnalyticsController`) for sales summaries, period-over-period sales trends, recent orders, low-stock alerts, profit & loss, and cash flow.
- **Observability & Database Readiness**: Exposes Spring Boot Actuator endpoints (`/actuator/health`, `/actuator/info`, `/actuator/prometheus`), structured rolling file logging with Logback, startup table checks (`DatabaseInitializationListener`), initial sample data seeding (`SeedDataService`), and a multi-stage Docker build.

## Tech Stack

- **Language & Runtime**: Java 17
- **Framework**: Spring Boot 3.5.7 (Web, Data JPA, Security, WebSocket, Actuator, DevTools)
- **Databases**: PostgreSQL (runtime) and H2 (test profile)
- **Auth & Security**: AWS SDK for Java 2.20.0 (`cognitoidentityprovider`), Nimbus JOSE + JWT 9.37.3, JJWT 0.11.5, Spring Security BCrypt
- **Documents & QR Codes**: Apache PDFBox 2.0.29, Google ZXing 3.5.2
- **Tooling & Configuration**: Maven (with Maven Wrapper), Lombok, `dotenv-java` 3.0.0, Logback, Docker (`maven:3.9-eclipse-temurin-17` and `eclipse-temurin:17-jre-alpine`)

## Architecture

```mermaid
flowchart LR
    Client[Frontend POS and Customer QR UI] -->|HTTPS REST| Security[Spring Security and JwtAuthFilter]
    Client -->|STOMP SockJS /ws| WS[WebSocket Broker /topic/orders]
    Security -->|Verify Token| Auth{AWS Cognito JWKS or Local JJWT}
    Security --> Controllers[REST Controllers]
    Controllers --> Services[Order, Invoice PDFBox, and QR ZXing Services]
    Services --> WS
    Services --> JPA[Spring Data JPA Repositories]
    JPA --> DB[(PostgreSQL)]
    Actuator[Spring Boot Actuator and Logback] -.-> Controllers
```

## Project Structure

```text
petpooja-java-backend/
├── src/
│   ├── main/
│   │   ├── java/com/example/restrosuite/
│   │   │   ├── config/         # Security, Cognito, WebSocket, Scheduler, DB init, exception handler
│   │   │   ├── controller/     # 21 REST & WebSocket controllers (orders, billing, customer, HR, analytics)
│   │   │   ├── dto/            # Auth and modifier request/response DTOs
│   │   │   ├── entity/         # JPA entities (UUID primary keys)
│   │   │   ├── repository/     # Spring Data JPA repositories
│   │   │   ├── security/       # JwtAuthFilter, JwtUtil, CognitoTokenValidator
│   │   │   ├── service/        # OrderService, InvoiceService, QrCodeService, SeedDataService, etc.
│   │   │   └── RestroSuiteApplication.java
│   │   └── resources/
│   │       ├── application.properties
│   │       └── logback-spring.xml
│   └── test/resources/
│       └── application-test.properties
├── database_schema.sql         # Full PostgreSQL schema
├── database_migration_gst.sql  # GST, customer, and task schema migration
├── database_migration.sql      # UUID table reset script (development only)
├── QUICK_FIX.sql               # Quick column migration for menu_item
├── auth.http                   # Sample auth requests
├── orders.http                 # Sample menu, table, and order requests
├── billing.http                # Sample billing and RBAC requests
├── Dockerfile                  # Multi-stage Maven build and JRE runtime image
├── pom.xml                     # Maven dependencies and build plugins
├── mvnw / mvnw.cmd             # Maven Wrapper scripts
├── build-jar.bat               # Windows JAR packaging script
└── .env.example                # Environment variable template
```

## Run Locally

### 1. Configure Environment Variables

Copy the template file and fill in your values (see [`.env.example`](.env.example) and [`README_ENV.md`](README_ENV.md)):

```bash
cp .env.example .env
```

Required and optional environment variables:

| Variable | Description | Example / Placeholder |
| --- | --- | --- |
| `SERVER_PORT` | HTTP server port | `8080` |
| `DB_URL` | PostgreSQL JDBC URL | `jdbc:postgresql://localhost:5432/petpooja_db` |
| `DB_USER` | PostgreSQL username | `your-db-user` |
| `DB_PASS` | PostgreSQL password | `your-db-password` |
| `DDL_AUTO` | Hibernate DDL mode | `update` |
| `SHOW_SQL` | Log Hibernate SQL statements | `true` |
| `COGNITO_ENABLED` | Enable AWS Cognito JWT validation | `true` |
| `COGNITO_REGION` | AWS Cognito region | `ap-south-1` |
| `COGNITO_USER_POOL_ID` | Cognito User Pool ID | `your-user-pool-id` |
| `COGNITO_CLIENT_ID` | Cognito App Client ID | `your-client-id` |
| `COGNITO_CLIENT_SECRET` | Cognito App Client Secret | `your-client-secret` |
| `COGNITO_JWK_URL` | Cognito JWKS URL (auto-derived if omitted) | `https://cognito-idp.{region}.amazonaws.com/{userPoolId}/.well-known/jwks.json` |
| `COGNITO_ISSUER` | Cognito issuer URL (auto-derived if omitted) | `https://cognito-idp.{region}.amazonaws.com/{userPoolId}` |
| `AWS_REGION` | AWS SDK region | `ap-south-1` |
| `AWS_ACCESS_KEY_ID` | Optional static AWS key (defaults to AWS credential chain) | `your-access-key-id` |
| `AWS_SECRET_ACCESS_KEY` | Optional static AWS secret | `your-secret-access-key` |
| `JWT_SECRET` | Optional Base64-encoded 256-bit key for local JWT signing | `your-base64-256bit-secret-here` |
| `APP_FRONTEND_URL` | Frontend base URL encoded into table QR codes | `http://localhost:5173` |

### 2. Prepare PostgreSQL

Ensure PostgreSQL is running with a `petpooja_db` database. With `DDL_AUTO=update`, Hibernate creates/updates tables automatically on startup; you can also initialize or migrate manually using `database_schema.sql` and `database_migration_gst.sql`.

### 3. Start the Application

Using the Maven Wrapper (Linux/macOS):

```bash
chmod +x mvnw
./mvnw spring-boot:run
```

Using the Maven Wrapper (Windows):

```cmd
mvnw.cmd spring-boot:run
```

### 4. Build a JAR or Run with Docker

Package the application JAR:

```bash
./mvnw clean package
```

Or on Windows:

```cmd
build-jar.bat
```

Build and run with Docker:

```bash
docker build -t restrosuite .
docker run --env-file .env -p 8080:8080 restrosuite
```

### 5. Exercise the API

Sample HTTP request collections are included in [`auth.http`](auth.http), [`orders.http`](orders.http), and [`billing.http`](billing.http).

## Related Repositories

- Frontend UI: [123yogin/petpooja-java-frontend](https://github.com/123yogin/petpooja-java-frontend)
