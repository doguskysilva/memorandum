# Vue Todo App

A Todo application built with Vue 3, TypeScript, and Pinia for state management. The application follows a lightweight DDD (Domain-Driven Design) approach.

## Project Structure

src/
├── components/ # Vue components
├── domain/ # Domain logic and models
│ ├── logic/ # Business logic
│ └── models/ # TypeScript interfaces and types
├── services/ # Application services
├── stores/ # Pinia stores
└── test-utils/ # Testing utilities

## Requirements

- Bun 1.5.0, pinned through the `packageManager` field in `package.json`.
- Install with `bun install --frozen-lockfile`. The project scripts run through `bun run`, and Node.js is not needed to run them.

## Commands

| Command                | Description                                      |
| ---------------------- | ------------------------------------------------ |
| `bun run dev`          | Start the Vite dev server                        |
| `bun run build`        | Type-check and build for production into `dist/` |
| `bun run preview`      | Serve the production build locally               |
| `bun test`             | Not used. Run `bun run test` (Vitest) instead    |
| `bun run test`         | Run the unit tests once with Vitest              |
| `bun run test:unit`    | Run Vitest in watch mode                         |
| `bun run type-check`   | Type-check with `vue-tsc --build`                |
| `bun run lint`         | Run oxlint and ESLint (both apply `--fix`)       |
| `bun run format`       | Format the project with `bun fmt`                |
| `bun run format:check` | Check formatting without writing files           |

## Key Features

- Task management with priority levels
- Local storage persistence
- Dark mode support
- User management
- Task filtering and sorting

## Technical Details

### Domain Models

The application uses TypeScript interfaces to define its domain models:

```typescript
interface Task {
  id: string
  title: string
  status: Status
  priority: Priority
  createdAt: Date // Stored as Date object
  completedAt: Date | null
}
```
