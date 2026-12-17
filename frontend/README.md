# Mini Kanban Board — Frontend

Next.js 16 (App Router) + React 19 + TypeScript frontend for the **Mini Kanban Board** application, featuring optimistic drag-and-drop task movement via `@hello-pangea/dnd`, priority filtering, search, and collaborator management.

## Technology Stack

- **Framework**: Next.js 16 (App Router), React 19, TypeScript 5
- **Styling & Drag-and-Drop**: Tailwind CSS 4, `@hello-pangea/dnd`, `lucide-react`
- **HTTP Client**: Axios (`lib/api.ts`) with JWT Bearer interceptor and `401` redirect

## Pages & Components

- **Routes (`app/`)**: `/` (Dashboard: owned & shared boards), `/login`, `/register`, `/boards/[id]` (Kanban board with drag-and-drop, search, priority filter, and column creation).
- **Components (`components/`)**: `Navbar.tsx`, `KanbanColumn.tsx`, `TaskCard.tsx`, `TaskModal.tsx`, `ShareModal.tsx`.
- **Auth State (`context/auth-context.tsx`)**: Persists JWT `token` and `user` in `localStorage`.

## Environment Variables

| Variable | Description |
| --- | --- |
| `NEXT_PUBLIC_API_URL` | Backend API base URL (e.g. `http://localhost:4000/api`) |

## Scripts

```bash
npm install
npm run dev           # Start Next.js dev server on http://localhost:3000
npm run build         # Build production bundle
npm start             # Start production server
npm run lint          # Run ESLint
npm run format        # Format with Prettier
```
