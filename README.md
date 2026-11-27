# Join

A minimalist Kanban project management tool for collaborative work. Built with plain HTML, CSS and JavaScript, with Firebase as the real-time backend.

**[Live demo](https://join.max-lehner.at)** - use the **Guest Log in** button to try it right away.

![Join board view](docs/screenshot.png)

## Features

- **Login, sign up and guest access** to explore the app without an account
- **Summary** dashboard with task counts per status and the next urgent deadline
- **Board** with four columns: To do, In progress, Await feedback, Done
- **Drag and drop** to move tasks between columns, plus a move menu as an alternative
- **Add and edit tasks** with title, description, due date, priority, category, assignees and subtasks
- **Contacts** to create, edit and delete contacts that can be assigned to tasks
- **Help, legal notice and privacy policy** pages
- **Responsive layout** for desktop and mobile

## Tech Stack

| Area     | Technology                                      |
| -------- | ----------------------------------------------- |
| Frontend | HTML, CSS, JavaScript (ES2020+), no frameworks  |
| Backend  | Firebase Realtime Database (REST via `fetch`)   |
| Docs     | JSDoc (generated output in `out/`)              |

No build step is needed, the project runs as static files.

## Getting Started

```bash
git clone https://github.com/Lehnerma/join-3135.git
cd join-3135
```

Open `index.html` with a local web server, for example the **Live Server** extension in VS Code. Opening the file directly can break navigation between pages.

The app talks to a hosted Firebase Realtime Database. To use your own backend, replace the database URL in the scripts under `scripts/` (for example in `scripts/utilitys.js`) with the URL of your own project.

## Project Structure

```text
index.html        Login / sign up / guest entry
html/             App pages (summary, board, add task, contacts, help, legal, privacy)
scripts/          JavaScript, split by feature (board, contacts, add task, login, ...)
styles/           CSS, split by feature, plus shared colors, fonts and utilities
assets/           Images, icons and fonts
out/              Generated JSDoc documentation
```

## Code Conventions

- One responsibility per function, short functions (max. 14 lines)
- `async/await` with `try/catch` for all requests, no `.then()` chains
- Semantic HTML, `camelCase` classes and `snake_case` ids
- Functions documented with JSDoc

## Author

**Maximilian Lehner** - [Portfolio](https://max-lehner.at) | [LinkedIn](https://www.linkedin.com/in/maximilian-lehner-7744a2276/) | [GitHub](https://github.com/Lehnerma)
