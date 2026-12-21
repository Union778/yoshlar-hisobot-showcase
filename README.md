# Yoshlar Hisobot — Project Showcase

**Full-stack task management and reporting portal**

Yoshlar Hisobot is designed for teams coordinating youth programs, assignments and activity reporting. The application connects a bilingual React interface to a PHP/MySQL API.

## Product scope

| Module | Functionality |
| --- | --- |
| Tasks & reports | Create assignments, submit reports and review task details |
| Dashboard | Organize and navigate operational information |
| Administration | Manage users, categories and application settings |
| Notifications | In-app alerts and optional Telegram integration |
| Localization | Uzbek and Russian interface |

## Technical overview

```mermaid
flowchart LR
    UI[React / TypeScript] --> API[PHP REST API]
    API --> DB[(MySQL)]
    API --> TG[Telegram integration]
```

**Stack:** React, TypeScript, Vite, Tailwind CSS, Radix UI, PHP, PDO, MySQL, Vitest.

## Engineering highlights

- Client-side routing and domain-specific REST API integration
- User sessions, administrative interfaces and relational data modeling
- Reusable UI components and multilingual interface
- TypeScript checks, automated unit tests and production build

The application is maintained in a private repository to protect its source and operational data. This public repository is a portfolio overview, not a hosted production instance.

[Developer profile](https://github.com/Union778)
