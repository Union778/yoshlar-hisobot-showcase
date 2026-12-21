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


## Interface screenshots

Actual application UI running locally with demonstration data. No production records are shown.

### Dashboard

<img width="1905" height="890" alt="clipboard" src="https://github.com/user-attachments/assets/379e2641-42aa-4030-b9a6-a9cc93f4ffef" />


### Task detail

<img width="1920" height="897" alt="clipboard" src="https://github.com/user-attachments/assets/1fefc263-f25e-4a00-8731-86561ae47ba8" />


### Sign-in screen

<img width="1920" height="897" alt="clipboard" src="https://github.com/user-attachments/assets/6cf1caa9-19f1-4841-9a37-040f5df23f3b" />
