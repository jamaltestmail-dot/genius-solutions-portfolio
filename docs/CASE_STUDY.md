# Genius Solutions CMS — Case Study

## Context

Genius Solutions needed a professional corporate website that could grow beyond fixed marketing pages. The product requirement was not a visual redesign; it was a controlled migration from static content to a bilingual, maintainable CMS while preserving the established page structure, motion language, and brand direction.

## Product challenge

The platform needed to serve two audiences at the same time. Visitors required a clear public experience in Arabic and English, while internal administrators needed structured controls for services, industries, company information, page sections, navigation, contact settings, translations, and visual themes.

The main product risk was allowing “dynamic content” to damage the original experience. The implementation therefore treated the existing layout as a product constraint and introduced a CMS data layer behind the visual components instead of replacing the information architecture.

## Delivered solution

| Dimension | Delivered approach |
|---|---|
| Product architecture | Public site, administrative workspace, CMS entities, settings, and contact workflow |
| Frontend | React and Vite with reusable page templates, responsive layout, motion-ready sections, and locale direction handling |
| Backend | Express API with public and administrative boundaries, validation, sessions, RBAC, and audit-oriented data operations |
| Data model | SQLite schema for CMS content, localized values, settings, users, sessions, leads, and page sections |
| Content operations | Arabic/English editing for entities, navigation, footer, site settings, and home-page sections |
| Brand operations | Theme presets controlled from the administration area through CSS variables |
| Deployment | Docker Compose, persistent SQLite volume, Nginx, HTTPS path, backup script, rollback-ready releases, and CI/CD workflow |

## UX and UI decisions

The public website keeps the original visual hierarchy: a focused hero, trust/value areas, platform and AI sections, industry cards, credibility content, testimonials, and contact call-to-actions. Collection pages reuse a common presentation model so Solutions, Industries, and Technologies remain visually consistent while being populated from CMS data.

The administration area uses clear Arabic/English terminology, locale-aware labels, explicit content scopes, and separate controls for site settings, navigation, page sections, themes, and content entities. This reduces the risk of mixing presentation configuration with business content.

## Internationalization

The CMS stores locale-aware values and selects the active language at the application boundary. Arabic is treated as the default language and uses RTL direction; English uses LTR direction. Contact and company settings are normalized before rendering so localized objects never leak into UI text nodes.

## Reliability and security considerations

The administration route is protected by server-side sessions and role-aware access. Production configuration is environment-based, and the public deployment design excludes `.env` files, database files, SSH keys, and VPS credentials from source control. SQLite is kept in a persistent Docker volume and backed up as compressed snapshots before automated releases.

## CI/CD delivery model

A Push to `main` triggers GitHub Actions. The pipeline installs the locked dependency set, runs lint, builds the frontend, and executes the API smoke test. Only after validation succeeds does the workflow upload the commit to a release directory on the VPS and run Docker Compose. The deployment script waits for the application healthcheck and performs a public health request through Nginx.

This model provides a simple operational path for a single VPS while keeping the deployment process repeatable and auditable. A self-hosted runner remains a possible evolution for teams that operate multiple services or require local build infrastructure.

## Engineering ownership demonstrated

This project demonstrates end-to-end ownership across product framing, information architecture, frontend implementation, backend and data modeling, CMS design, localization, accessibility-minded RTL handling, authentication, deployment, backup strategy, and quality verification.

## Outcome

The result is a client-ready corporate platform concept that keeps the established visual design while making its content and operational areas maintainable. The public showcase in this repository focuses on the product outcome and engineering decisions; the private implementation repository contains the complete working system.
