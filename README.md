# CancelCatch
Java 21 / Spring Boot / Spring JDBC (JdbcTemplate) / MySQL 8 / HTML CSS JS. Local educational prototype.

## Run on Windows
1. Install JDK 21, Maven and MySQL 8. Open MySQL Workbench and execute `CREATE DATABASE IF NOT EXISTS cancelcatch;`.
2. Open this folder in IntelliJ as a Maven project, or open PowerShell here. Set credentials:
```powershell
$env:DB_USER="root"
$env:DB_PASSWORD="your_mysql_password"
$env:ADMIN_PASSWORD="choose-a-strong-admin-password"
mvn spring-boot:run
```
3. Visit http://localhost:8082. Admin email: admin@cancelcatch.local. Password is the ADMIN_PASSWORD you chose on first startup. Subsequent changes to the environment variable do not reset existing admin credentials. Schema is created automatically. All times are UTC; convert local times before creating slots.

## Demo
Sign in as admin, create a doctor and one future slot. Sign out. Register three separate patient accounts A, B and C. A books the slot. B and C join the doctor's waiting list in that order. A cancels. B receives a five-minute offer (or until appointment start, whichever comes first). B declines; C receives an offer. C accepts. Admin report shows one cancellation and one recovered appointment. Test expiry by waiting five minutes with a sufficiently distant appointment. Use separate browser profiles for simultaneous sessions.

## Architecture
Browser -> REST controller -> JdbcTemplate -> MySQL. Spring Security uses BCrypt passwords, session cookies, role checks and CSRF tokens. SQL schema is in src/main/resources/schema.sql. Doctor row locks serialize booking, cancellation and offer allocation for each doctor; transactions roll back on errors. FIFO uses joined_at then id. The scheduler checks pending offers every 15 seconds. Notifications are the offer history shown in the dashboard. Declined or expired entries leave the queue; users can rejoin. Admin can create doctors/slots and view aggregate reports; editing/deleting doctors is not implemented. No medical triage, email, SMS, payment or production deployment. This is a demo, not a clinical scheduling product.

## Verification
Source supplied without a completed Maven build or MySQL integration test in the generation environment. Run the demo above locally before using it in a portfolio. Do not commit real passwords or patient data.
