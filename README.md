![Ashiq Mustafa Shah — Senior Laravel Engineer and Technical Lead](./ashiq-banner.png)

**20+ years in software development** · Pakistan (UTC+5) · Open to remote senior engineering and technical lead roles with US and international teams

I lead teams and write PHP and Laravel code for marketplaces, SaaS products and e-commerce platforms. I work with founders from the first architecture decisions through release and production support.

## Featured projects

[**Folio** · AI support inbox](#folio) &nbsp; · &nbsp; [**Relay** · Multi-tenant SaaS](#relay)

<a id="folio"></a>

### [Folio · AI support inbox](https://github.com/ashiq/laravel-ai-support-platform)

[![Folio quality](https://github.com/ashiq/laravel-ai-support-platform/actions/workflows/quality.yml/badge.svg?branch=main)](https://github.com/ashiq/laravel-ai-support-platform/actions/workflows/quality.yml) &nbsp; **Laravel 13 · PHP · PostgreSQL · Redis · Ollama**

How should a support assistant respond when it can't find a policy? Folio hands the ticket to a person. When it finds evidence, the agent can compare the proposed reply with the source, edit it and record a decision.

[![Folio support inbox showing an annual renewal question, the draft reply and its refund policy source](https://raw.githubusercontent.com/ashiq/laravel-ai-support-platform/main/docs/inbox.png)](https://github.com/ashiq/laravel-ai-support-platform)

- **Retrieval and streaming** — The default mode quotes ranked passages. An optional local Ollama model streams generated drafts with numbered citations.
- **Human review** — Missing or invalid citations trigger a handoff. Approval saves the final reply without sending an email.
- **Queue reliability** — Revision checks prevent a delayed worker from overwriting a handoff or an approved reply.

[Run locally](https://github.com/ashiq/laravel-ai-support-platform#run-on-your-laptop) · [Architecture](https://github.com/ashiq/laravel-ai-support-platform/blob/main/docs/architecture.md) · [Worker code](https://github.com/ashiq/laravel-ai-support-platform/blob/main/app/Jobs/DraftReply.php) · [Tests](https://github.com/ashiq/laravel-ai-support-platform/blob/main/tests/Feature/InboxTest.php)

<a id="relay"></a>

### [Relay](https://github.com/ashiq/laravel-saas-platform)

[![Quality and release](https://github.com/ashiq/laravel-saas-platform/actions/workflows/quality.yml/badge.svg?branch=main)](https://github.com/ashiq/laravel-saas-platform/actions/workflows/quality.yml) &nbsp; **Laravel 13 · PHP 8.4/8.5 · PostgreSQL · Redis · Docker**

One person can own a studio and be a viewer in another. How do you keep those permissions separate when a request becomes a background job?

[![Relay dashboard showing project progress and approaching deadlines](https://raw.githubusercontent.com/ashiq/laravel-saas-platform/main/docs/dashboard.png)](https://github.com/ashiq/laravel-saas-platform)

[Run locally](https://github.com/ashiq/laravel-saas-platform#try-it-locally) · [Architecture & database diagram](https://github.com/ashiq/laravel-saas-platform/blob/main/docs/architecture.md) · [API contract](https://github.com/ashiq/laravel-saas-platform/blob/main/docs/openapi.yaml) · [Feature tests](https://github.com/ashiq/laravel-saas-platform/blob/main/tests/Feature/DeliveryTest.php)

```mermaid
flowchart TD
    A["Browser or API client"] --> B["Laravel · Sanctum"]
    B --> C["Check workspace membership and role"]
    C --> D["Workspace data · PostgreSQL"]
    C --> E["Export queue · Redis"]
    E --> F["Background worker"]
    F --> D
```

**What to review** — The [permission tests](https://github.com/ashiq/laravel-saas-platform/blob/main/tests/Feature/DeliveryTest.php) cover cross-workspace task IDs, restricted exports and role changes. The [CI workflow](https://github.com/ashiq/laravel-saas-platform/actions/workflows/quality.yml) runs the test suite across two PHP versions and two databases, then exercises the Docker stack.

## Selected production work

### [Eze.Autos](https://eze.autos/) · Automotive marketplace

I worked with the team to help buyers compare vehicles and follow changes in asking prices.

- Buyers can compare up to **four vehicles**, highlight only the differences and contact a seller directly from the comparison.
- We added asking-price history and price watches so buyers can track listings over time.
- We fixed listing errors caused by missing brand and location data and added a clear empty state for searches with no matches.

### [EzeAD](https://www.ezead.com/) · Classifieds marketplace

I lead development and contribute code for a platform serving multiple regions and languages.

- Improved translation caching and duplicate request handling to avoid repeated work.
- Integrated Google Places into location search and added a fallback when the primary map service is unavailable.
- Added configurable controls for AI usage and supported development of marketplace memberships.

### [EzeAD Work](https://ezead.work/) · Recruitment platform

I contributed to account integration and the workflows employers and job seekers use to connect.

## How I lead engineering teams

I break product requirements into milestones, review architecture and code with developers, and mentor teammates through implementation. I stay involved through testing, release and production support.

## Technical stack

| Area | Technologies |
|---|---|
| **Backend** | PHP, Laravel, Symfony, CodeIgniter, Yii |
| **Frontend** | Vue.js, React, JavaScript, Blade, Bootstrap |
| **Databases** | MySQL, PostgreSQL, MongoDB |
| **Caching** | Redis, Memcached |
| **APIs** | REST, JSON, XML, SOAP |
| **Payments** | Stripe, PayPal, Razorpay, 2Checkout |
| **Cloud & DevOps** | AWS, DigitalOcean, Azure, Docker, Linux |
| **Infrastructure** | Nginx, Apache, Cloudflare, CI/CD |
| **Development** | Git, GitHub, Automated Testing, AI-Assisted Development |

## Working with me

I’m interested in senior PHP, Laravel, backend and full-stack engineering roles, as well as technical lead and engineering management positions. I especially enjoy modernizing existing systems, designing APIs and helping teams maintain products over the long term.

Much of my client work is private. I’m happy to discuss architecture, trade-offs and production issues while respecting client confidentiality.
