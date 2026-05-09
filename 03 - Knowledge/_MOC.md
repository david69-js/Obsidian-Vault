# 🧠 Knowledge Map of Content

> Technical knowledge organized by domain. Each section links to its MOC.

## Frontend
- [[03 - Knowledge/Shopify/_Index|Shopify]] — Liquid, Functions, themes, checkout, headless
- [[03 - Knowledge/React/_Index|React]] — Components, hooks, state, performance, patterns
- [[03 - Knowledge/CSS/_Index|CSS]] — Layouts, animations, utilities, critical CSS
- [[03 - Knowledge/JavaScript/_Index|JavaScript]] — Core, async, DOM, patterns, snippets

## Backend
- [[03 - Knowledge/Laravel/_Index|Laravel]] — Eloquent, API, auth, deployment, debugging
- [[03 - Knowledge/APIs/_Index|APIs]] — REST, GraphQL, auth, design, testing

## Infrastructure
- [[03 - Knowledge/Linux/_Index|Linux]] — Commands, servers, hardening, monitoring
- [[03 - Knowledge/Networking/_Index|Networking]] — Protocols, DNS, SSL, debugging tools

## Cross-cutting
- [[03 - Knowledge/General/_Index|General]] — Architecture, best practices, dev workflow, system design
- [[03 - Knowledge/Headless-Commerce/_Index|Headless Commerce]] — Storefront API, Hydrogen, CMS, checkout extensibility

---

## Quick Links by Type

| Type | Description |
|------|-------------|
| #type/concept | Fundamental knowledge & theory |
| #type/snippet | Reusable code blocks |
| #type/debug | Bugs, errors & solutions |
| #type/architecture | System & component design |
| #type/command | Terminal commands & tools |
| #type/pattern | Reusable design patterns |
| #type/performance | Optimization techniques |
| #type/deploy | Deployment & CI/CD |
| #type/best-practice | Recommended approaches |
| #type/learning | Learning paths & resources |

```dataview
TABLE type, tech, created AS "Created"
FROM #type/concept OR #type/snippet OR #type/debug
SORT file.mtime DESC
LIMIT 10
```

[[Home|← Home]]
