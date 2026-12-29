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

- Node.js 26 (LTS), see `.nvmrc`. The `engines` field in `package.json` lists the other supported Node.js lines.
- Install with `npm ci`.

## Commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type-check and build for production into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm test` | Run the unit tests once with Vitest |
| `npm run test:unit` | Run Vitest in watch mode |
| `npm run type-check` | Type-check with `vue-tsc --build` |
| `npm run lint` | Run oxlint and ESLint (both apply `--fix`) |
| `npm run format` | Format `src/` with Prettier |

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
