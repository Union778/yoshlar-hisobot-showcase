# Yoshlar Hisobot — Project Showcase

**Full-stack task management and reporting portal**

Yoshlar Hisobot is designed for teams coordinating youth programs, assignments and activity reporting. The application connects a bilingual React interface to a PHP/MySQL API.

## Live demo

[Open the deployed demo](https://yh.13.237.251.112.sslip.io/)

| Role | Email | Password |
| --- | --- | --- |
| Manager | `manager@demo.example` | `YhDemo!2026` |
| Staff | `staff@demo.example` | `YhDemo!2026` |

The AWS-hosted demonstration uses synthetic records and an isolated MariaDB database. Registration, sensitive administrative changes, uploads, and external integrations are restricted for public viewers.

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

The application is maintained in a private repository to protect its source and operational data. This public repository is a portfolio overview; the linked demo is not a production instance.

[Developer profile](https://github.com/Union778)

## Interface screenshots

Actual application UI running locally with demonstration data. No production records are shown.

### Dashboard

<img width="1905" height="890" alt="clipboard" src="https://github.com/user-attachments/assets/104a7354-1cdc-4e72-8fb3-eeaff1435742" />


### Task detail

<img width="1920" height="897" alt="clipboard" src="https://github.com/user-attachments/assets/28f70365-56b1-4bef-8cfe-a5f9c688df59" />


### Sign-in screen

<img width="1920" height="897" alt="clipboard" src="https://github.com/user-attachments/assets/f88f5799-2bd2-46cb-8945-98a51eac1fcc" />
