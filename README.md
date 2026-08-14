# Genius Solutions CMS — Public Portfolio Showcase

> **Portfolio showcase only.** This public repository presents the product concept, visual interface, architecture highlights, and delivery scope. The complete production source, CMS data, deployment secrets, and private operational files remain in a separate private repository.

## Project overview

Genius Solutions is a bilingual Arabic/English corporate website and CMS platform for a Yemeni software company. The project turns a previously static corporate experience into a dynamic content platform while preserving the original visual direction and interaction patterns.

The public showcase demonstrates the product thinking and engineering scope without exposing client source code, credentials, databases, or infrastructure secrets.

## Product capabilities

| Area | Demonstrated capability |
|---|---|
| Public website | Home, Solutions, Industries, Technologies, Company, Resources, and Contact experiences |
| Localization | Arabic and English content with RTL/LTR direction switching |
| CMS concept | Dynamic page sections, content entities, navigation, footer, contact settings, and translations |
| Administration | Authentication, role-aware administration, content management, page sections, themes, and navigation editing |
| Themes | Multiple visual presets using CSS variables without changing the information architecture |
| Contact workflow | Dynamic contact form, lead capture, validation, and reference-code workflow |
| Delivery | Production-ready Docker/VPS deployment design, Nginx reverse proxy, HTTPS path, backups, and CI/CD plan |

## Screenshots

### Public home page

![Genius Solutions home page](docs/screenshots/home-ar.webp)

### Solutions page

![Genius Solutions services page](docs/screenshots/solutions-ar.webp)

### Contact page

![Genius Solutions contact page](docs/screenshots/contact-ar.webp)

### Administration entry point

![Genius Solutions admin login](docs/screenshots/admin-login-ar.webp)

## Engineering highlights

The solution was designed around a React/Vite frontend and an Express/SQLite backend. The CMS separates content from presentation, supports locale-aware values, and exposes public and administrative API boundaries. A server-side session and role-based access model protect the administration area, while persistent SQLite storage supports a straightforward VPS deployment for the current scale.

The delivery also includes a deployment architecture based on Docker Compose, Nginx, a persistent database volume, compressed backups, and a GitHub Actions workflow that validates the application before publishing a new commit to a VPS through SSH.

## Repository boundaries

This public repository intentionally contains only portfolio material:

- Product overview and case-study documentation.
- Sanitized screenshots captured from the working prototype.
- High-level architecture and delivery notes.
- No production credentials, `.env` files, SQLite database, SSH keys, VPS addresses, client secrets, or private source code.

The complete implementation is maintained separately in the private repository [`genius-solutions-cms`](https://github.com/jamaltestmail-dot/genius-solutions-cms).

## Related documents

- [`docs/CASE_STUDY.md`](docs/CASE_STUDY.md) — product, UX, architecture, security, and delivery case study.
- [`docs/SCREENSHOTS.md`](docs/SCREENSHOTS.md) — screenshot index and review notes.

## Contact

For a technical walkthrough, architecture review, or access to a private demonstration, contact the project owner through the GitHub profile associated with this repository.

## License and usage

No open-source license is granted by this showcase repository. The screenshots, brand presentation, and project description are shared for portfolio and evaluation purposes only. Reuse, redistribution, or commercial use requires written permission from the rights holder.
