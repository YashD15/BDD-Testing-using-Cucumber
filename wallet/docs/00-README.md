# 💳 Digital Wallet API

A RESTful Digital Wallet API built using **Java 23, Spring Boot, Gradle, H2 Database, and Cucumber BDD**.

This project is a hands-on learning journey into backend development and Behaviour-Driven Development (BDD). It implements wallet management, deposits, withdrawals, money transfers, transaction history, validation, soft deletion, and automated testing.

The primary focus is on using **Cucumber BDD** to describe expected application behaviour in readable language and verify that the implementation behaves correctly.

---

## 🎯 Project Objectives

- Learn REST API development using Spring Boot.
- Understand layered architecture, DTOs, repositories, services, and controllers.
- Implement wallet operations with validation and error handling.
- Work with a persistent, file-based H2 database.
- Learn Behaviour-Driven Development using Cucumber and Gherkin.
- Write maintainable unit, controller, integration, and BDD tests.
- Understand transactional operations and rollback behaviour.

## ✨ Features

### Wallet Management
- Create a wallet for a user.
- Prevent duplicate active wallets for the same user.
- Retrieve wallet details using a user ID.
- Initialize wallets with a zero balance.
- Support INR currency.
- Soft-delete wallets instead of physically removing records.
- Preserve wallet records and transaction history after deletion.

### Wallet Transactions
- Deposit money into a wallet.
- Withdraw money from a wallet.
- Reject withdrawals when funds are insufficient.
- Update wallet balances after successful transactions.
- Record transaction details, including transaction type and resulting balance.
- Retrieve paginated transaction history.
- Display the newest transactions first.
- Reject zero and negative transaction amounts.
- Prevent transactions against deleted wallets.

### Money Transfers
- Transfer money between two wallets.
- Debit the sender and credit the receiver.
- Validate sender and receiver wallets.
- Prevent transfers to the same user.
- Reject transfers when the sender has insufficient funds.
- Maintain transfer history.
- Support transfer history filtering and pagination.
- Ensure failed transfers do not leave partial balance updates or transaction records.
- Use transactional rollback to maintain data consistency.

### Error Handling and Health Checks
- Centralized exception handling.
- Structured API error responses.
- Appropriate HTTP status codes for validation, missing resources, and business conflicts.
- Application health endpoint.
- Database connectivity health endpoint.

### Automated Testing
- Unit tests for wallet, transaction, and transfer services.
- Controller tests for HTTP responses and request validation.
- Integration tests for database transaction rollback.
- Cucumber BDD scenarios for wallet, transaction, transfer, and soft-deletion behaviour.
- Scenario Outlines for testing multiple input values.
- Coverage for successful and unsuccessful operations.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Java 23 | Programming language |
| Spring Boot | Backend application framework |
| Spring Web MVC | REST API development |
| Spring Data JPA | Database persistence |
| H2 Database | Relational database |
| Gradle | Build and dependency management |
| Lombok | Reducing Java boilerplate |
| Jakarta Bean Validation | Input validation |
| JUnit | Automated testing |
| Mockito | Mocking dependencies |
| Cucumber | Behaviour-Driven Development |
| Gherkin | Readable behaviour specifications |

---

## 🥒 Understanding Cucumber BDD

### What is BDD?

**Behaviour-Driven Development (BDD)** is an approach to software development where expected behaviour is described through concrete examples from a user's or stakeholder's perspective.

Instead of focusing only on individual methods, BDD focuses on what the application should do in a particular situation.

For example:

> Given a wallet has ₹500, when the user deposits ₹200, then the wallet balance should become ₹700.

This example describes expected behaviour without requiring knowledge of the Java implementation.

### What is Cucumber?

Cucumber is a testing framework that executes behaviour specifications written in **Gherkin**, a readable language using keywords such as:

- `Feature` — describes a capability.
- `Scenario` — describes an example of expected behaviour.
- `Given` — establishes the initial state.
- `When` — describes an action.
- `Then` — checks the expected outcome.
- `And` — adds another step.
- `Scenario Outline` — runs a scenario template with multiple input sets.
- `Examples` — provides data for a Scenario Outline.

### How Cucumber works in this project

Our Cucumber tests follow this flow:

```text
Gherkin Feature File
        |
        v
Cucumber Test Runner
        |
        v
Java Step Definitions
        |
        v
Wallet / Transaction / Transfer Services
        |
        v
Repositories and H2 Test Database
        |
        v
Assertions verify expected behaviour
```

The Cucumber scenarios exercise the service layer against the test database rather than sending HTTP requests through the controllers.

---

## 💡 Why Use BDD for a Wallet API?

Financial operations must behave correctly in both success and failure cases. BDD makes these expectations explicit and easy to review.

| Scenario | Expected behaviour |
|---|---|
| Deposit money | Balance increases by the deposited amount. |
| Withdraw money | Balance decreases by the withdrawn amount. |
| Insufficient funds | Operation is rejected without changing the balance. |
| Invalid amount | Zero and negative transaction amounts are rejected. |
| Transaction history | Successful transactions can be retrieved. |
| Money transfer | Sender is debited and receiver is credited. |
| Failed transfer | No partial transfer changes remain. |
| Missing wallet | Operation is rejected when the wallet does not exist. |
| Duplicate wallet | A second active wallet is rejected. |
| Unsupported currency | Wallet creation with a currency other than INR is rejected. |
| Soft deletion | Deleted wallets cannot be used for new operations. |
| Scenario Outline | Multiple amounts are tested using one reusable scenario template. |

### BDD versus unit testing

BDD complements other types of automated tests.

- **Unit tests** verify individual pieces of application logic.
- **Controller tests** verify HTTP request handling and responses.
- **Integration tests** verify interactions with the Spring application context and database.
- **Cucumber BDD tests** describe and verify application behaviour using readable scenarios.

Using these approaches together provides broader test coverage.

---

## 🗄️ Database Configuration

The application uses a file-based H2 database for persistent local data.

- Database location: `database/`
- Database type: H2
- Test database: Separate in-memory H2 database
- Schema management: Hibernate

The test database is isolated from the application's persistent database, preventing automated tests from modifying application data.

The H2 console is available at:

```text
http://localhost:8080/h2-console
```

---

## 🏥 Health Endpoints

| Endpoint | Purpose |
|---|---|
| `GET /api/health` | Checks application health. |
| `GET /api/health/database` | Checks database connectivity. |

---

## ⚙️ Running Automated Tests

Run these commands from the project root.

### Run all tests

**Windows:**

```powershell
.\gradlew.bat test
```

**macOS / Linux:**

```bash
./gradlew test
```

Runs the configured unit tests, controller tests, integration tests, and Cucumber test suite.

### Run only Cucumber BDD tests

**Windows:**

```powershell
.\gradlew.bat test --tests "com.example.wallet.RunCucumberTest"
```

**macOS / Linux:**

```bash
./gradlew test --tests "com.example.wallet.RunCucumberTest"
```

Runs the Cucumber suite through `RunCucumberTest`.

### Clean and run the full test suite

**Windows:**

```powershell
.\gradlew.bat clean test
```

**macOS / Linux:**

```bash
./gradlew clean test
```

Cleans previous build outputs before running all tests.

### Build the application

**Windows:**

```powershell
.\gradlew.bat build
```

**macOS / Linux:**

```bash
./gradlew build
```

---

## 🚀 Future Enhancements

The following are potential improvements beyond the current project scope:

- Authentication and authorization.
- PostgreSQL database support.
- Database migration management.
- API documentation using OpenAPI/Swagger.
- Idempotency for financial operations.
- Docker-based deployment.
- Monitoring and logging improvements.

---

## 📌 Project Status

The core Digital Wallet API implementation is complete, with wallet management, transactions, transfers, soft deletion, centralized error handling, and automated testing.

The project demonstrates practical Spring Boot development and Behaviour-Driven Development using Cucumber.