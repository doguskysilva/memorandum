# Memorandum

A todo list app built with Vue 3, TypeScript, and Pinia, styled with Tailwind CSS.

## About the name

_Memorandum_ is Latin for "that which must be remembered". A todo list is exactly that: a record of the things you still have to do, kept so none of them slip your mind.

The pre-2025 version of this project, under its previous name, lives in the `archive/vetus` branch.

## Features

- Add tasks with a title and one of three priorities: Low, Medium, or High
- Mark tasks as completed with the checkbox, and remove tasks that are not completed yet
- Tasks are sorted newest first, with completed tasks listed last
- Tasks completed before today are hidden
- Tasks and your name are saved in `localStorage`, so they persist across reloads
- On first visit, a dialog asks for your name, and the header greets you with it along with a message for the time of day
- Dark mode follows your operating system's color scheme (Tailwind `dark:` variants)

## Stack

- [Vue 3](https://vuejs.org/) with TypeScript and `<script setup>` components
- [Pinia](https://pinia.vuejs.org/) for state management
- [Tailwind CSS](https://tailwindcss.com/) 4 through the Vite plugin
- [Vite](https://vite.dev/) for development and builds
- [Vitest](https://vitest.dev/) with jsdom and [Vue Test Utils](https://test-utils.vuejs.org/) for unit tests
- [oxlint](https://oxc.rs/docs/guide/usage/linter) and [ESLint](https://eslint.org/) for linting

## Requirements

- [Bun](https://bun.sh/) 1.5.0, pinned through the `packageManager` field in `package.json`

## Getting started

```bash
bun install --frozen-lockfile
bun run dev
```

## Commands

| Command                | Description                                      |
| ---------------------- | ------------------------------------------------ |
| `bun run dev`          | Start the Vite dev server                        |
| `bun run build`        | Type-check and build for production into `dist/` |
| `bun run preview`      | Serve the production build locally               |
| `bun run test`         | Run the unit tests once with Vitest              |
| `bun run test:unit`    | Run Vitest in watch mode                         |
| `bun run type-check`   | Type-check with `vue-tsc --build`                |
| `bun run lint`         | Run oxlint and ESLint (both apply fixes)         |
| `bun run format`       | Format the project with `bun fmt`                |
| `bun run format:check` | Check formatting without writing files           |

Use `bun run test`, not `bun test`: the latter runs Bun's built-in test runner, not Vitest.

CI runs lint, the format check, and the tests on pushes and pull requests to `main`.

## Project structure

```
src/
├── assets/     # Global Tailwind stylesheet and logo
├── components/ # Vue components: task list, task creator, task item, user dialog
├── domain/
│   ├── logic/  # Task and user logic, sorting and filtering, time-of-day greeting
│   └── models/ # Task, Status, Priority, and User types
├── services/   # localStorage wrapper
├── stores/     # Pinia stores for tasks and the user
└── test-utils/ # Test data generators
```

## Domain model

The application uses TypeScript types to define its domain models:

```typescript
interface Task {
  id: string
  title: string
  status: Status
  priority: Priority
  createdAt: Date // A Date in memory; stored as a string in localStorage
  completedAt: Date | null
}
```
