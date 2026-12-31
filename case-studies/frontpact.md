![FrontPact global news platform — portfolio illustration](../assets/portfolio-frontpact.svg)

# FrontPact — world news and interactive data visualization

[Live product](https://frontpact.com/) · [Portfolio overview](../README.md)

**Role:** Project owner and web developer, 2026–present.

## Product scope

FrontPact is a bilingual web product for following world news and making complex international information easier to explore visually. Its scope is global, not limited to individual countries or a single news story.

## What I developed

- An interactive presentation for browsing and understanding information.
- Account registration and email verification through Resend.
- Web deployment on Railway and a release-review process.
- An AI-assisted workflow for reviewing source evidence, organising updates and checking the quality of the user experience.

## High-level architecture

```mermaid
flowchart LR
    A[Public news information] --> B[Evidence review]
    B --> C[Web interface]
    D[Visitor] --> C
    C --> E[Account and email verification]
    F[Quality checks] --> G[Release review]
```

## Engineering decisions

I define requirements and update boundaries first, review the evidence and implementation, check ordinary user flows and review deployment results. The interface is designed to organise information in two languages without presenting uncertain information as established fact.

This public engineering case study covers only general web architecture, content quality and product delivery. It does not expose private source code, personal data or sensitive operational details. No unverified readership, revenue or test metrics are claimed.
