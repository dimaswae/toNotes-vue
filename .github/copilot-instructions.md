📘 toNotes-App – Copilot Instructions

## 🎯 Project Status & Vision

**Current State**: MVP todo app demonstrating Vue 3 fundamentals
**Vision**: Notistly – professional smart notes & task management app
**Architecture Direction**: Clean architecture with modules, composables, services, and offline-first capability

## ⚡ Current Implementation (TODAY)

Simple Vue 3 + Vite app with ref-based state:

```
src/
├── App.vue           # Root: todos state, CRUD handlers
├── main.js
├── components/
│   ├── TodoInput.vue   # Input form, emits 'add-todo'
│   ├── TodoList.vue    # List renderer, forwards events
│   └── TodoItem.vue    # Individual todo item
└── assets/
    ├── main.css        # Global styles
    └── base.css        # CSS reset
```

## 🧱 Frontend Architecture (PLANNED – Notistly)

Target modular structure for scaling:

```
src/
├── app/              # Bootstrap & providers
│   ├── App.vue
│   └── router.ts
├── modules/          # Domain-driven modules
│   ├── auth/        # Login, register, session
│   ├── notes/       # CRUD, autosave, archive
│   ├── tasks/       # Tasks with priority & dates
│   └── sync/        # Offline queue, background sync
├── components/       # Reusable Vue components
│   ├── ui/          # shadcn-vue UI library
│   └── layout/      # Layout wrappers
├── composables/     # Shared composition logic
├── services/        # API, IndexedDB, utilities
├── stores/          # (optional) Pinia state management
├── lib/             # Helper functions
├── assets/
└── main.ts
```

## 🔄 Data Flow Strategy

### TODAY: Prop-Driven Pattern

State lives in `App.vue` → pass via props → emit events up

```
App.vue (todos state)
  ↓ props: todos
  ├→ TodoList.vue
       ↓ props: todos
       ├→ TodoItem.vue (emits @toggle-todo, @delete-todo)
  ← emit: add-todo, toggle-todo, delete-todo
```

### FUTURE: Modular Architecture

When scaling to Notistly, shift to:

- **Global state**: Auth session, sync status (Pinia store)
- **Module state**: Notes, Tasks (composables with services)
- **UI state**: Local component state (ref, computed)

**Data flow architecture**:

```
UI Component (presentational)
  ↓
Composable useNotes() (business logic)
  ↓
Service (notes.service.ts: API, IndexedDB)
  ↓
External APIs & databases
```

## 🧠 Current Data Models

### Todo (TODAY)

```javascript
{
  id: number,           // Sequential (current approach - see technical debt)
  text: string,         // Todo description
  completed: boolean    // Toggle state
}
```

### Note & Task (FUTURE – Notistly)

```typescript
// modules/notes/note.types.ts
interface Note {
  id: string // UUID
  title: string
  content: string
  updatedAt: string // ISO timestamp
  isArchived: boolean
}

// modules/tasks/task.types.ts
interface Task {
  id: string // UUID
  title: string
  completed: boolean
  priority: 'low' | 'medium' | 'high'
  dueDate?: string // ISO date
  noteId?: string // Optional relation to note
}
```

## 📡 Planned Modules (Notistly)

### Auth Module (`modules/auth/`)

Responsibilities: login, register, refresh token, logout, auth guard

Files:

```
auth/
├── useAuth.ts           # Composable
├── auth.service.ts      # API calls
├── auth.types.ts        # TypeScript interfaces
└── auth.api.ts          # API endpoints
```

### Notes Module (`modules/notes/`)

Responsibilities: CRUD notes, autosave, archive, offline support

### Tasks Module (`modules/tasks/`)

Responsibilities: CRUD tasks, mark done, priority, optional note relation

### Sync Module (`modules/sync/`)

Offline strategy:

- IndexedDB via Dexie
- Service Worker (Stale-While-Revalidate)
- Mutation queue when offline
- Background sync when online
- Conflict strategy: Last-write-wins (timestamp-based)

Files:

```
sync/
├── sync.service.ts
├── queue.store.ts
└── sw.ts
```

## 🧩 Components Guidelines

### TODAY: Vue Component Rules (Script Setup)

- Use `<script setup>` syntax (simpler, less boilerplate)
- Use `ref()` for reactive state
- Use `defineProps()` for incoming props (simple object pattern)
- Use `defineEmits()` for custom events (array format: `['event-name']`)

Example:

```vue
<script setup>
import { ref } from 'vue'

defineProps({
  todo: { type: Object, required: true },
})
const emit = defineEmits(['toggle-todo', 'delete-todo'])
</script>
```

### FUTURE: Typed Components (Notistly, TypeScript)

When migrating to TypeScript + typed props:

```vue
<script setup lang="ts">
import type { Note } from '@/modules/notes/note.types'

defineProps<{ note: Note }>()
defineEmits<{
  (e: 'update', note: Note): void
}>()
</script>
```

### UI Components (FUTURE)

- Use shadcn-vue for component library
- Styling via Tailwind CSS
- No additional CSS frameworks

## 🧰 Development Workflow

### Commands

```bash
npm install              # Install dependencies (or pnpm install)
npm run dev             # Start dev server (Vite, hot reload)
npm run build           # Production build → dist/
npm run preview         # Preview production build locally
npm run lint            # Fix linting issues (ESLint)
npm run format          # Format code (Prettier)
```

### Tooling Stack

- **Bundler**: Vite
- **Framework**: Vue 3
- **Language**: JavaScript (today), TypeScript (planned)
- **Linter**: ESLint 9 + Vue plugin
- **Formatter**: Prettier 3.7
- **DevTools**: Vite Vue DevTools plugin

### Path Alias

- `@` → `src/` (e.g., `import App from '@/App.vue'`)

## 🚨 Engineering Rules (Critical)

**No direct API logic in components** – Business logic belongs in composables/services

**All side-effects in composables/services** – Keep components presentational

**Offline-first by design** – Consider offline scenarios from the start (future)

**Don't over-engineer** – Remember this is an MVP; scale when needed

**Code must be explainable** – Explain design decisions as if in an interview

## 📌 Technical Debt Awareness

**ID generation** – Current: `todos.value.length+1` can collide. Use UUID for production

**Notes editor** – Future: Markdown or basic Rich Text

**IndexedDB schema** – Must be versioned for migrations (planned)

**Sync logic separation** – Keep sync concerns separate from UI components

## 🎯 Scope Reminder

**Notistly ≠ Notion clone**

Out of scope:

- Realtime collaboration
- Workspace/team features
- AI features
- Complex version history
