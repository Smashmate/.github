# Smashmate

Smashmate is a racket-sports platform for clubs and players — court
bookings, tournament management, player matching, and facility ops in
one place. We work primarily with padel, tennis, and squash venues in
Türkiye, with the platform built for international expansion.

## What we ship

| Repo | What it is |
| --- | --- |
| **smashmate-server** | Quarkus 3 / Java 21 backend — REST API, auth, booking engine, tournament module |
| **community-website** | Admin web app — facility owners + organizers manage their venues and events |
| **smashmate-mobile** | Cross-platform mobile app — players discover, book, register, and play |
| **.github** | This repo — shared community health files for the whole org |

## Stack

- **Backend** — Quarkus 3 (supersonic Java), PostgreSQL, Liquibase migrations, Hibernate Panache, SmallRye JWT (RS256), Argon2id password hashing, OIDC (Google / GitHub / Apple), Redis
- **Web** — TypeScript, React, modern admin UX
- **Mobile** — native + cross-platform
- **Infra** — Docker, Kubernetes, GitHub Actions

## Contributing

Most of our repos are private. If you're an external contributor with
interest in racket-sports software, reach out via Discussions on any of
our public repos. Internal contributors: see
[`CONTRIBUTING.md`](../CONTRIBUTING.md) for the org-wide engineering
guidelines.

## Security

To report a security issue privately, email **security@smashmate.tr**.
Full policy in [`SECURITY.md`](../SECURITY.md).

## Get in touch

- Product / partnerships — hello@smashmate.tr
- Support — support@smashmate.tr
- Security — security@smashmate.tr
- Web — https://smashmate.tr
