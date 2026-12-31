![DalamanWay engineering case study](../assets/dalamanway.svg)

# DalamanWay — reliable travel booking

[Live product](https://dalamanway.com/) · [Public code](https://github.com/Alisnmez/vip-transfer-dalaman)

**Role:** Project owner and full-stack developer, July 2026–present.  
**Stack:** Java 21, Spring Boot, React, TypeScript, PostgreSQL, Flyway, GitHub Actions, Railway.

## Problem and solution

Build an airport transfer reservation platform with a multilingual booking journey, route-based pricing and administration. The technical challenge is keeping business rules consistent between the frontend, API and database, while making releases safe to review and test.

## High-level architecture

```mermaid
flowchart LR
    A[Customer or admin] --> B[React and TypeScript interface]
    B --> C[Spring Boot REST API]
    C --> D[(PostgreSQL)]
    E[GitHub Actions] --> F[Automated checks]
    F --> G[Staging and release review]
```

## Engineering decisions

- Separate pricing and booking business rules from presentation logic; validate requests on the server.
- Treat duplicate booking submissions and retries as reliability problems. Use test scenarios to distinguish a retry from an intentional new booking.
- Review ORM access patterns and SQL when performance is a concern, including N+1 queries; verify results rather than assuming a refactor made them faster.
- Use Flyway for versioned database schema changes. Test user-facing booking and administration workflows before release.

## Verified test evidence

The public repository contains JUnit integration, request validation, booking and pricing tests; Playwright browser checks; and GitHub Actions workflows for CI, booking browser checks and release quality gates. Example: the browser test verifies the selected language and destination remain correct as a user moves from a localized route page to the booking journey.

- [Booking integration test](https://github.com/Alisnmez/vip-transfer-dalaman/blob/main/src/test/java/com/viptransfer/booking/BookingIntegrationTests.java)
- [Pricing tests](https://github.com/Alisnmez/vip-transfer-dalaman/blob/main/src/test/java/com/viptransfer/booking/TransferPricingServiceTests.java)
- [Browser booking checks](https://github.com/Alisnmez/vip-transfer-dalaman/blob/main/frontend/e2e/booking-smoke.spec.mjs)
- [Continuous integration workflow](https://github.com/Alisnmez/vip-transfer-dalaman/blob/main/.github/workflows/ci.yml)

I define scope, review AI-assisted changes and verify behavior in staging. The project is live; the links above show actual test artifacts, not claimed production traffic or invented performance numbers.
