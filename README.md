# Hi, I'm Alexandre Dmitriev

Software engineering student at McGill (B.Eng. Co-op, 2025–2029). Over two co-op terms at Elemission, a mining technology company, I built client-facing data tools, led a drill core logging tool, and designed my own AI coding harness. Next, I want to bring that mix of user work and AI to the power industry.

- Currently: part-time software developer at Elemission
- Looking for: Summer 2027 internship in AI or energy, Montréal
- Languages: English, French, Russian

[LinkedIn](https://www.linkedin.com/in/alexandre-dmitriev) · alexandre.dmitriev@mail.mcgill.ca

## Table of contents

- [Skills](#skills)
- [Flagship project](#flagship-project)
- [Work experience](#work-experience)
- [Projects](#projects)
- [Earlier projects](#earlier-projects)

## Skills

| Area | Tools |
| --- | --- |
| Languages | TypeScript, C#, JavaScript, Java, SQL, Bash |
| Frameworks and tools | Vue.js, Express, Docker, Vite, Pinia, Vitest, Git, Jira, Amazon Redshift, MariaDB, Floci, Unity |
| AI | AI-assisted development, custom coding agent harnesses, token optimization |
| Ways of working | Agile sprints, Kanban, pull requests and code review, user testing, client demos |

## Flagship project

### [Local Server Manager](https://github.com/plr-hightower/LocalServerManager)

A self-hosted web app for running dedicated game servers (Minecraft, Valheim, Palworld, ARK: Survival Evolved) as Docker containers on your own machine. Create a server from a form in the browser, then start, stop, monitor and back it up from the same place.

| | |
| --- | --- |
| **Stack** | Vue 3, Vite, Pinia, nginx · Express 5, TypeScript, dockerode · MySQL 8 · zod schemas in a shared npm workspace · Vitest |
| **Status** | Open source (AGPL-3.0), v1.1.1, which I created and lead, in active development since July 2026 |
| **Scale** | ~8,000 lines of TypeScript and Vue, 400+ tests across frontend and backend |

**Highlights**

- Per-game creation forms (versions, modpacks, RAM, ports, game settings), validated by one zod schema shared between frontend and backend.
- Live server status reconciled against Docker's event stream, with CPU and RAM stats per server.
- World and file manager: browse Docker volumes, upload files, and download files or whole folders as zip archives.
- Guardrails against overloading the host: RAM safety margin, total server cap and a creation rate limit. bcrypt-hashed per-server passwords gate destructive actions.
- Pluggable game support: adding a game means one service class and one settings schema, and the image script picks it up automatically.
- Release process: GitFlow release script, SQL migrations tracked in the database, and a CI check that requires a changelog update on every pull request.

## Work experience

### Software Intern, Elemission (May – Dec 2026, now part-time)

Web app that shows core scanning results to mining and exploration clients (Vue, C#, Redshift, MariaDB).

- Built CSV, high-resolution image and report exports in Vue/C#, cutting client data extraction from hours to seconds.
- Led development of a drill core logging tool for geologists, improving load time, logging speed and UX through user testing.
- Gathered requirements from clients and geologists, turning workflow pain points into prioritized features.
- Built a custom AI coding harness that improved code quality and reduced token usage.

## Projects

| Project | What it is | Stack | Dates |
| --- | --- | --- | --- |
| [Local Server Manager](https://github.com/plr-hightower/LocalServerManager) | Self-hosted web UI that runs game servers as Docker containers | Vue 3, Express 5, TypeScript, Docker, MySQL | Jul 2026 – present |

## Earlier projects

| Project | What it is | Stack | Dates |
| --- | --- | --- | --- |
| Multiplayer video game (private repo) | Team-built online multiplayer game with Steam integration (Collège Lionel-Groulx) | C#, Unity, Mirror, Steam API | Jan – Jun 2025 |
