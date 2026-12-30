<div align="center">

# LUMORA IQ
### Decision Intelligence for Executive Leadership

**From operational data to evidence-based executive decisions.**

[![Project portfolio](https://img.shields.io/badge/EXPLORE_PROJECT-1764CF?style=for-the-badge&logo=vercel&logoColor=white)](https://nebula-francellarojas.vercel.app/universe)
[![LinkedIn](https://img.shields.io/badge/CONTACT_FRANCELLA-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/francellarojascastillo/)

[![LUMORA executive dashboard](assets/cover.webp)](assets/02-dashboard.webp)

![Java 21](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Angular 22](https://img.shields.io/badge/Angular_22-DD0031?style=flat-square&logo=angular&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Ollama integration](https://img.shields.io/badge/Optional_local_AI-Ollama-222222?style=flat-square&logo=ollama)

</div>

## The challenge

Executives should not need to assemble multiple spreadsheets and disconnected reports to understand their company. LUMORA consolidates sales, inventory, store performance and goals into a customizable decision workspace, combined with **LUMUS**, a personalized executive copilot.

The application is a working full-stack retail MVP, designed around the confidentiality requirements of business information and a professional, uncluttered interface.

## Product walkthrough

[![Executive dashboard](assets/02-dashboard.webp)](assets/02-dashboard.webp)

*Centralized business intelligence: revenue, targets, sales performance and operational signals.*


| Configurable dashboard | Executive reporting |
| :---: | :---: |
| [![Customizable dashboard](assets/13-dashboard-personalization.webp)](assets/13-dashboard-personalization.webp) | [![Executive report](assets/03-executive-report.webp)](assets/03-executive-report.webp) |
| Personalize the analytical layout, chart types and map. | Review performance and exceptions in a single view. |
| **LUMUS · decision copilot** | **Private executive preferences** |
| [![LUMUS conversational workspace](assets/10-lumus-copilot.webp)](assets/10-lumus-copilot.webp) | [![LUMUS preferences editor](assets/14-lumus-memory.webp)](assets/14-lumus-memory.webp) |
| Ask about KPIs, risks and priorities. | Store, edit or remove up to 20 business directives. |
| **Sales operations** | **Inventory intelligence** |
| [![Sales workspace](assets/04-sales.webp)](assets/04-sales.webp) | [![Inventory workspace](assets/05-inventory.webp)](assets/05-inventory.webp) |
| Filter, register and analyze sales. | Review stock and operational exceptions. |

*Real captures from the running local application. All displayed business data is fictional.*

| Evidence and recommendations | Mobile executive view |
| :---: | :---: |
| [![LUMUS evidence](assets/11-lumus-evidence.webp)](assets/11-lumus-evidence.webp) | [![Mobile LUMUS](assets/12-lumus-mobile.webp)](assets/12-lumus-mobile.webp) |
| Decision suggestions supported by business indicators. | Read the copilot’s analysis from a compact layout. |

## Architecture

```mermaid
flowchart TD
    U["Executive · Admin · Manager · Viewer"] --> FE["Angular 22 · dashboard and LUMUS"]
    FE --> API["Spring Boot · REST API"]
    API --> AUTH["Spring Security · JWT · tenant scope"]
    AUTH --> SVC["Analytics · sales · inventory · goals"]
    AUTH --> COP["LUMUS · executive context"]
    COP --> SVC
    COP --> P["Private decision preferences"]
    SVC --> JPA["Spring Data JPA · Hibernate"]
    P --> JPA
    JPA --> DB[("PostgreSQL · H2 local demo")]
    COP -. "Optional local inference" .-> AI["Ollama · local model"]
    COP --> E["Evidence and recommendations"]
    E --> FE
```

The backend resolves tenant identity from the authenticated account and applies authorization before accessing business data. Analytics and persistence are separated from the Angular presentation layer. LUMUS combines calculated business indicators and declared preferences with a configurable local-inference architecture. The interface makes evidence and suggested actions available to decision-makers, who retain control of the decisions.

## What makes LUMORA technically interesting

| Capability | Engineering approach |
| :--- | :--- |
| **Multi-tenant business platform** | Company-scoped records, JWT authentication and role-based permissions. |
| **Decision intelligence** | Revenue, transaction count, average ticket, stock risk, store comparisons and target progress. |
| **Personalized analytics** | Reorderable quadrants, chart choices, filters and account-specific layout preferences. |
| **LUMUS** | Conversational interface, decision priorities, editable memory, evidence and suggested actions. |
| **Privacy-oriented AI** | Optional local inference adapter rather than a required cloud-model dependency. |
| **Operational integrity** | Validated REST contracts, server-calculated sales totals and tenant-scoped stock movement history. |

## Validation and release scope

The local MVP was exercised with demonstration data. Browser and HTTP acceptance checks verified dashboard chart preferences, ordering and filters; LUMUS preference creation, modification, removal, limits and tenant/user isolation; and mobile evidence presentation. The implementation includes Maven/JUnit and Angular tests, Docker deployment configuration and a CI workflow. Live local-model behavior requires a separately installed model and local validation.

This case study demonstrates decision-support software, **not an autonomous financial decision system or a production ERP**. Deployment with real enterprise data would require additional security, privacy, reliability and operational review. The copilot is advisory and does not execute executive decisions.

**Demo:** see LUMORA in the [public visual portfolio](https://nebula-francellarojas.vercel.app/universe) or request a guided local demonstration.

---

## Resumen en español

LUMORA IQ centraliza los indicadores empresariales, la analítica personalizable y LUMUS, un copiloto ejecutivo con contexto y preferencias privadas. El MVP se ejecuta localmente; las imágenes muestran datos ficticios.

## Source code & technical review

This public repository is a curated engineering case study. It contains no implementation source, business databases, credentials or runtime configuration.

**Recruiters and technical reviewers:** to request a code walkthrough, architecture discussion or access for technical evaluation, contact **Francella Rojas** through her [interactive portfolio](https://nebula-francellarojas.vercel.app/) or [LinkedIn](https://www.linkedin.com/in/francellarojascastillo/).


<p align="center"><a href="https://github.com/Franchutech">Francella Rojas · GitHub</a> · <a href="https://nebula-francellarojas.vercel.app/">NÉBULA · Live portfolio</a></p>
