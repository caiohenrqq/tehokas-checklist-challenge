<div align="center">

# Tehokas Kanban

**A project Kanban board with drag-and-drop tasks, priorities, deadlines and project health at a glance.**

Built with Laravel 12, Inertia.js and React, as a technical challenge for Tehokas.

[![demo](https://img.shields.io/website?url=https%3A%2F%2Fkanban-board.up.railway.app&label=demo)](https://kanban-board.up.railway.app/)
[![php](https://img.shields.io/badge/php-8.2%2B-777bb4)](https://www.php.net/)
[![laravel](https://img.shields.io/badge/laravel-12-ff2d20)](https://laravel.com/)
[![inertia](https://img.shields.io/badge/inertia-react-9553e9)](https://inertiajs.com/)
[![license](https://img.shields.io/github/license/caiohenrqq/tehokas-checklist-challenge)](LICENSE)

<img src="https://github.com/user-attachments/assets/d4f482b3-e769-4da0-83ae-66c1bbfcd63f" alt="Creating a project, then dragging tasks between the Pending, In progress and Completed columns" width="900">

</div>

## Why

A checklist only tells you what's left. This board also tells you which projects are falling behind, using two rules kept in the backend, so the UI only displays them:

- A task is **delayed** when it isn't completed and its deadline has passed.
- A project is **on alert** when more than 20% of its tasks are delayed.

## Features

- **Drag and drop:** move tasks between Pending, In progress and Completed, or reorder them within a column. The new order is saved in one database transaction.
- **Priorities and deadlines:** five priority levels, from none to critical, and an optional deadline per task. Filter the board by priority.
- **Project health:** every project card shows Regular or Alert, and the board shows progress and the number of delayed tasks.
- **Accounts:** sign up, sign in and profile management with Laravel Breeze.
- **One-command setup:** `make install` builds everything inside Docker with Laravel Sail, so you don't need PHP or Node on your machine.

<img src="https://github.com/user-attachments/assets/3ccd42d9-65a0-49bd-89dc-f4ad945e6705" alt="The projects dashboard with progress and health on each card" width="900">

## Requirements

- Docker. On Windows, install Docker Desktop with the WSL 2 backend.
- `make`, for the quick start. It ships with Linux, macOS and WSL; see [Manual setup](#manual-setup) otherwise.

## Quick start

```sh
git clone https://github.com/caiohenrqq/tehokas-checklist-challenge.git
cd tehokas-checklist-challenge
make install    # .env, SQLite database, dependencies, app key, migrations and seed data
make run        # starts Sail and the Vite dev server at http://localhost
```

Sign in with the seeded account, or register a new one:

| E-mail | Password |
|---|---|
| `consultor@tehokas.com` | `password` |

<details>
<summary id="manual-setup">Manual setup, without <code>make</code></summary>

From PowerShell (on Linux or macOS, use `$(pwd)` and `\` line breaks instead):

```powershell
docker run --rm `
    -v "${PWD}:/var/www/html" `
    -w /var/www/html `
    laravelsail/php84-composer:latest `
    composer install --ignore-platform-reqs
```

Then:

```sh
cp .env.example .env
touch database/database.sqlite
./vendor/bin/sail up -d
./vendor/bin/sail artisan key:generate
./vendor/bin/sail npm install
./vendor/bin/sail artisan migrate --seed
./vendor/bin/sail npm run dev
```

Open http://localhost.
</details>

## Usage

| Command | What it does |
|---|---|
| `make install` | Sets the project up from scratch and resets the database with seed data |
| `make run` | Starts the containers and the frontend; Ctrl+C stops both |
| `make stop` | Stops the containers |
| `./vendor/bin/sail artisan test` | Runs the test suite |

## How it works

```text
app/
├── Domain/Project/ProjectHealthCalculator.php   the 20% delayed rule
├── Enums/                                       TaskStatus, TaskPriority, ProjectHealth
├── Models/                                      Project, Task (Task::isDelayed), User
├── Http/Controllers/                            Project and Task CRUD, task reordering
├── Http/Requests/                               validation for every write
└── Http/Resources/                              what the React pages receive
resources/js/
├── Pages/                                       Dashboard, Project/Show (the board), Auth, Profile
└── Components/Kanban/                           columns, task cards, dialogs, priority filter
```

- **Inertia, not an API:** controllers return React pages with their props directly, so there's no separate REST layer or client-side state store to keep in sync.
- **Rules in the backend:** delay and health are computed in PHP and sent with each task and project, so the frontend never re-implements them.
- **Optimistic board:** a drop updates the board immediately, then `PATCH /tasks/reorder` saves the column's new order and status together. If the save fails, the board rolls back.

**Biggest challenge:** the frontend is plain JavaScript, so without TypeScript's checks, typos only showed up at runtime and there was little autocomplete. Keeping the source files open side by side in a split view gave me a constant reference and got my usual pace back.

## License

[MIT](LICENSE)
