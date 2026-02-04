# Frontend

React + TypeScript dashboard for Intent Sales AI.

## Tech Stack

- **React 18** — UI framework
- **TypeScript** — Type safety
- **Vite** — Build tool
- **TanStack Query** — Data fetching
- **Zustand** — State management
- **Tailwind CSS** — Styling
- **Radix UI** — Accessible components
- **Recharts** — Analytics visualization

## Getting Started

```bash
# Install dependencies
pnpm install

# Start dev server
pnpm dev

# Build for production
pnpm build

# Run tests
pnpm test
```

## Project Structure

```
src/
├── components/     # Reusable UI components
├── features/       # Feature-specific modules
│   ├── auth/
│   ├── prospects/
│   ├── sequences/
│   ├── signals/
│   └── analytics/
├── hooks/          # Custom React hooks
├── lib/            # Utilities and helpers
├── pages/          # Route pages
├── services/       # API client
└── types/          # TypeScript types
```

## Environment Variables

```env
VITE_API_URL=http://localhost:8080
VITE_WS_URL=ws://localhost:8080
```
