# Digital Wallet API — Future Enhancements Roadmap

## Purpose

This document describes features and architectural improvements that can be added to the existing Digital Wallet API in future development.

These features are intentionally excluded from the current project scope so that the existing implementation can be completed and documented without unnecessary expansion.

The proposed changes are based on the current Spring Boot, Gradle, H2, DTO-based architecture and package structure.

---

## 1. Authentication and Authorization

### Objective
Introduce secure authentication and ensure users can access only their own wallets.

### Technologies
- Spring Security
- JWT authentication
- BCrypt password hashing
- Spring Security authorization

### Proposed implementation

Add a security package:

```text
com.example.wallet
├── security
│   ├── config
│   │   └── SecurityConfig.java
│   ├── filter
│   │   └── JwtAuthenticationFilter.java
│   ├── service
│   │   └── JwtService.java
│   └── util
│       └── SecurityUtils.java
```

Future changes:
1. Introduce user authentication.
2. Generate JWT tokens after successful login.
3. Validate JWT tokens on protected endpoints.
4. Extract the authenticated user's identity from the security context.
5. Verify wallet ownership inside service methods.
6. Protect transaction and transfer history endpoints.

The existing wallet functionality should remain in the service layer. Security should be introduced around the existing controllers and services rather than duplicating business logic.

---

## 2. Advanced Concurrency and Transaction Safety

### Objective
Protect wallet balances when multiple requests operate on the same wallet simultaneously.

### Existing foundation
The current project already uses:
- Spring `@Transactional`
- Pessimistic database locking
- Ordered wallet locking during transfers
- Transaction rollback

### Future improvements
1. Add concurrent deposit and withdrawal tests.
2. Test simultaneous transfers involving the same wallets.
3. Verify that balances never become negative.
4. Test deadlock scenarios.
5. Evaluate optimistic locking with JPA `@Version`.
6. Add stress tests for concurrent API requests.

### Suggested location

```text
src/test/java/com/example/wallet
├── integration
│   ├── WalletConcurrencyIntegrationTest.java
│   └── TransferConcurrencyIntegrationTest.java
```

---

## 3. Transaction Idempotency

### Objective
Prevent duplicate financial operations when clients retry requests.

### Proposed implementation

Add an idempotency key to deposit, withdrawal and transfer requests.

Suggested entity:

```text
entity/
└── IdempotencyRecord.java
```

Suggested database fields:
- id
- idempotencyKey
- requestHash
- operationType
- responseReference
- createdAt

Future behavior:
1. Client sends an idempotency key.
2. Backend checks whether the key has already been processed.
3. If it is a duplicate request, return the previously recorded result.
4. Otherwise, process the operation and save its idempotency record.
5. Ensure the financial operation and idempotency record are committed atomically.

Add unique database constraints and tests for duplicate and concurrent requests.

---

## 4. Wallet Balance Reconciliation

### Objective
Verify that the current wallet balance agrees with its transaction history.

### Proposed implementation

Introduce:

```text
service/
└── WalletReconciliationService.java

service/impl/
└── WalletReconciliationServiceImpl.java

dto/
└── WalletReconciliationResponseDto.java
```

The reconciliation process should:
1. Read the wallet's initial balance or opening balance.
2. Calculate the expected balance using credit and debit transactions.
3. Compare the calculated balance with the stored wallet balance.
4. Report any discrepancy.
5. Never automatically modify financial balances without an audited correction process.

An opening balance or equivalent ledger initialization record must be established before this feature can reliably reconcile existing wallets.

---

## 5. Transaction Reference IDs and Audit Improvements

### Objective
Make every financial operation uniquely identifiable and easier to trace.

### Proposed implementation

Add a unique transaction reference to transaction and transfer records.

Possible fields:
- transactionReference
- transferReference
- createdAt
- operation status

Future improvements:
1. Generate unique references for financial operations.
2. Include references in response DTOs.
3. Add reference-based transaction lookup.
4. Improve audit logging.
5. Preserve financial records even when wallets are soft-deleted.

---

## 6. Database Migrations

### Objective
Replace automatic schema updates with controlled database migrations.

### Technology
Flyway

### Proposed implementation

Add Flyway to `build.gradle` and introduce:

```text
src/main/resources/
└── db/
    └── migration/
        ├── V1__create_wallets.sql
        ├── V2__create_wallet_transactions.sql
        └── V3__create_wallet_transfers.sql
```

Future improvements:
1. Move schema definitions into versioned SQL migrations.
2. Test migrations against a clean database.
3. Maintain migration history.
4. Use `ddl-auto=validate` instead of automatic schema modification.
5. Plan a migration from the existing H2 database before changing the schema strategy.

---

## 7. API Documentation

### Objective
Provide interactive API documentation for developers.

### Technology
Springdoc OpenAPI / Swagger UI

### Proposed implementation
1. Add the Springdoc dependency to Gradle.
2. Document controller endpoints.
3. Describe request and response DTOs.
4. Document validation and error responses.
5. Add examples for deposits, withdrawals and transfers.
6. Document HTTP status codes.

The documentation should reflect the existing controllers and DTOs rather than introduce a separate API implementation.

---

## 8. Monitoring and Observability

### Objective
Make application health and operational behavior easier to monitor.

### Technologies
- Spring Boot Actuator
- Micrometer
- Prometheus (optional)

### Proposed implementation

Add:
- Health monitoring
- Application metrics
- Database health checks
- Request and error logging
- Transaction failure monitoring

Keep sensitive financial information and authentication credentials out of logs.

---

## 9. Docker and Deployment

### Objective
Make the application easier to run outside a development environment.

### Proposed implementation

Add these files to the project root:

```text
Dockerfile
.dockerignore
compose.yaml
```

Future tasks:
1. Create a multi-stage Docker build.
2. Configure environment variables for database credentials and application settings.
3. Configure persistent database storage.
4. Add a production database such as PostgreSQL.
5. Test the application inside a container.
6. Deploy to a cloud hosting provider.
7. Configure HTTPS and production secrets.

H2 can remain useful for development and testing, while PostgreSQL can be introduced for a production deployment.

---

## 10. Future Project Structure

The existing package structure should be extended rather than completely replaced.

```text
com.example.wallet
├── controller
├── dto
├── entity
├── exception
├── repository
├── service
│   └── impl
├── security
│   ├── config
│   ├── filter
│   ├── service
│   └── util
└── config
```

Additional tests can be organized under:

```text
src/test/java/com/example/wallet
├── controller
├── service
├── integration
├── security
└── steps
```

Existing Cucumber feature files can remain under:

```text
src/test/resources/features/
```

---

## Implementation Order for Future Development

| Priority | Enhancement |
|---|---|
| 1 | Database migrations and PostgreSQL support |
| 2 | Authentication and authorization |
| 3 | Transaction idempotency |
| 4 | Advanced concurrency testing |
| 5 | Balance reconciliation |
| 6 | Transaction references and audit improvements |
| 7 | Swagger/OpenAPI documentation |
| 8 | Monitoring and observability |
| 9 | Docker and deployment |

## Scope Decision

The above enhancements are future plans, not requirements for the current project completion.

The current project will focus on:
- Completing existing wallet functionality.
- Verifying existing business rules.
- Running the full test suite.
- Documenting existing APIs and project setup.
- Preparing a clean, understandable GitHub repository.

**Future enhancements will be implemented separately without delaying the completion of the current Digital Wallet API project.**