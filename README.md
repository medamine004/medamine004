<h1 align="center">Med Amine Labaoui</h1>
<p align="center"><b>Full-Stack Developer · AI-Assisted Software Engineer · Tunisia, working remotely</b></p>
<p align="center">
  <a href="https://medamine004.github.io/">Portfolio</a> ·
  <a href="mailto:aminelapa2021@gmail.com">aminelapa2021@gmail.com</a> ·
  <a href="https://medamine004.github.io/assets/Med-Amine-Labaoui-CV.pdf">CV (PDF)</a>
</p>

---

I build business software: SaaS and back-end systems, web and Flutter apps, and AI features with guard-rails. I work with AI coding agents (such as Claude Code). I define what gets built, make the architecture and product decisions, review the output and test it, and every project keeps an honest record of what works and what is still missing.

I work in **Arabic, French and English**, and my products support Arabic right-to-left interfaces.

### Products with live demos and public code

| Product | What it is | Stack | Checks |
|---|---|---|---|
| [Riwaq](https://github.com/medamine004/riwaq) · [demo](https://medamine004.github.io/riwaq/) | Hotel management: direct booking in three languages, room calendar, front desk, invoices. The database itself refuses double bookings | React, TypeScript, Node.js, PostgreSQL, Docker | ![CI](https://github.com/medamine004/riwaq/actions/workflows/ci.yml/badge.svg) 38 Vitest, 9 Playwright with axe |
| [Pipeline AI](https://github.com/medamine004/pipeline-ai) · [demo](https://medamine004.github.io/pipeline-ai/) | Multi-tenant sales CRM: pipelines, forecasting, sequences, and AI features called only from the server, inside a budget | React, TypeScript, Node.js, SQLite, OpenAI API, Docker | ![CI](https://github.com/medamine004/pipeline-ai/actions/workflows/ci.yml/badge.svg) 105 Vitest, 11 Playwright with axe |
| [ClinicFlow](https://github.com/medamine004/clinicflow) · [demo](https://medamine004.github.io/clinicflow/) | Clinic management: online booking, schedules, private clinical notes, billing, audit log | React, TypeScript, Node.js, SQLite | ![CI](https://github.com/medamine004/clinicflow/actions/workflows/ci.yml/badge.svg) 87 Vitest, 13 Playwright with axe |
| [StockPilot](https://github.com/medamine004/stockpilot) · [demo](https://medamine004.github.io/stockpilot/) | Offline-first inventory whose sync cannot oversell | React, TypeScript, Node.js, SQLite, service worker | ![CI](https://github.com/medamine004/stockpilot/actions/workflows/ci.yml/badge.svg) 67 Vitest, 10 Playwright with axe |

The demos run in the browser with fictional data. Each repository says what is not done yet and how the code was written: by an AI coding assistant under my direction, with me setting requirements, making the decisions and supervising testing and review.

```mermaid
flowchart LR
  A[One set of business rules<br/>TypeScript] --> B[Server<br/>REST API + database]
  A --> C[Live demo<br/>same rules, in your browser]
  B --> D[CI: types, lint, tests,<br/>security audit, browser + axe]
  D -->|only if everything passes| C
```

### Other projects

| Project | What it is | Stack | Status |
|---|---|---|---|
| [Loyalty Club](https://medamine004.github.io/projects/loyalty-club.html) | Multi-tenant loyalty and customer-engagement platform for local businesses | Flutter, React, TypeScript, Firebase, Cloudflare Workers | In development, tested on emulators and staging |
| [AI Receptionist Platform](https://medamine004.github.io/projects/ai-receptionist-platform.html) | AI receptionist for salons and clinics that only answers from the business's own data | PHP 8.4, Slim, MySQL, React 19, Docker | In development, runs locally |
| [Discover Tunisia](https://medamine004.github.io/projects/discover-tunisia.html) | Offline Android tourism guide (team leader, team of four) | Flutter, Dart, OpenStreetMap | Working app |
| [Campus Booking](https://medamine004.github.io/projects/campus-booking.html) | Campus room booking with QR check-in and an AI booking assistant | Flutter, Firebase, AI Logic | Works on emulators |
| [Digital menus](https://medamine004.github.io/projects/digital-menus.html) | QR menus and a Firebase menu dashboard for cafés and restaurants | HTML, CSS, JavaScript, Firebase | Live |
| [zafaf.tn invitations](https://medamine004.github.io/projects/zafaf-invitations.html) | Animated digital wedding invitations | HTML, CSS, JavaScript | Live demos |

Code for the business projects is private; case studies, architecture and screenshots are on the [portfolio](https://medamine004.github.io/).

### Technologies I have used in these projects

**Mobile:** Flutter, Dart · **Front end:** React, TypeScript, JavaScript, Vite, Tailwind CSS, PWA
**Back end:** Node.js, REST APIs, OpenAPI, Firebase Cloud Functions, PHP 8.4 (Slim) · **Data and cloud:** PostgreSQL, SQLite, Firestore, MySQL, Firebase Auth, FCM, Cloudflare Workers, Docker, GitHub Actions, GitHub Pages
**AI:** OpenAI API, Claude API, Firebase AI Logic · **Testing:** Vitest, Testing Library, Playwright, axe-core, Flutter tests, PHPUnit, PHPStan, Firestore rules tests

### Working together

Available for remote projects with clients in Europe, North America, the Gulf and Africa: web platforms and dashboards, Flutter apps, system integrations and AI features. Email me with the problem you want to solve.
