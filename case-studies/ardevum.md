![ARDEVUM engineering case study](../assets/ardevum.svg)

# ARDEVUM — multilingual digital agency website

[Live product](https://ardevum.com/)

**Role:** Project owner and web developer, 2026–present.  
**Stack:** Java 21, Spring Boot, PostgreSQL, Flyway, React, TypeScript, Vite, Railway, Resend, Google Analytics 4 and Search Console.

## Problem and solution

Build a polished, multilingual site that communicates a service business clearly, performs well on mobile and reliably delivers contact enquiries. The work includes designing the interface, integrating enquiry workflows and deploying the site.

## High-level architecture

```mermaid
flowchart LR
    A[Visitor] --> B[Multilingual React interface]
    B --> C[Spring Boot application]
    C --> D[(PostgreSQL)]
    C --> F[Email delivery]
    B --> E[Analytics and search visibility]
```

## Engineering decisions and quality

- Serve multilingual content and service categories through the application with versioned database migrations.
- Keep the interface responsive across viewports and maintain consistent content across languages.
- Address mobile interaction and performance issues without abandoning the design direction.
- Validate enquiry-form behavior and email delivery as part of the end-to-end user journey.
- Use repeatable source and visual checks, review changes against requirements, and manage release checks before deployment.

The private project contains source and full-test check scripts. I coordinate AI-assisted implementation and quality checks, while making the requirements and release decisions. No claim is made about traffic, conversion, or timing numbers that have not been independently measured. Private code and enquiry data are intentionally omitted.
