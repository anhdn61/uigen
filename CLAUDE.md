# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language, Claude generates them in real-time, and a virtual file system stores everything in-memory (no disk writes). Authenticated users get DB persistence.

## Commands

```bash
npm run setup          # First-time: install deps, generate Prisma client, run migrations
npm run dev            # Dev server with Turbopack at http://localhost:3000
npm run build          # Production build
npm run lint           # ESLint
npm run test           # Run all tests (vitest)
npx vitest run <path>  # Run a single test file
npm run db:reset       # Reset SQLite database
```

The dev/build/start scripts require `NODE_OPTIONS='--require ./node-compat.cjs'` (already configured in package.json).

## Architecture

**Stack:** Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4, Prisma + SQLite, Vercel AI SDK + Anthropic Claude

### Three-Pane UI (`src/app/main-content.tsx`)
- **Left (35%):** Chat interface — user describes components
- **Right (65%):** Toggles between live preview (iframe) and code editor (Monaco + file tree)

### AI Chat Flow
1. `src/app/api/chat/route.ts` — Streaming API route. Sends messages + serialized virtual FS to Claude (`claude-haiku-4-5`). Max 40 tool-call steps, 120s timeout.
2. Claude uses two tools to modify the virtual FS:
   - `str_replace_editor` (`src/lib/tools/str-replace.ts`) — view/create/replace/insert in files
   - `file_manager` (`src/lib/tools/file-manager.ts`) — rename/delete files
3. System prompt (`src/lib/prompts/generation.tsx`) instructs Claude to always create `/App.jsx` as entry point, use Tailwind, and use `@/` import aliases.
4. When no `ANTHROPIC_API_KEY` is set, a mock provider (`src/lib/provider.ts`) generates deterministic demo components.

### Virtual File System (`src/lib/file-system.ts`)
`VirtualFileSystem` class — all file operations (CRUD, rename, serialize/deserialize) happen in-memory. Paths are normalized with leading `/`. Serialization enables DB persistence and transport to the API route.

### Live Preview (`src/components/preview/PreviewFrame.tsx`)
JSX is transpiled client-side via Babel standalone (`src/lib/transform/jsx-transformer.ts`). Import maps redirect npm packages to `esm.sh` CDN URLs. Output renders in a sandboxed iframe via blob URL.

### React Contexts
- `ChatContext` (`src/lib/contexts/chat-context.tsx`) — wraps `useChat` from AI SDK, integrates tool call handling with file system
- `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`) — manages VirtualFileSystem instance, processes tool results

### Auth
JWT-based auth using `jose`. Sessions stored in HTTP-only cookies (7-day expiry). Middleware (`src/middleware.ts`) guards API routes. Passwords hashed with bcrypt.

### Database (Prisma + SQLite)
Two models: `User` (email/password) and `Project` (name, serialized messages + file system data). Projects can be anonymous (nullable userId).

## Path Aliases

`@/*` maps to `./src/*` (configured in tsconfig.json).

## UI Components

Uses shadcn/ui (new-york style) with Radix UI primitives. Components live in `src/components/ui/`.

## Testing

Vitest with jsdom environment. Tests are co-located in `__tests__/` directories alongside source files. Key test areas: file system operations, JSX transformation, chat/editor components, React contexts.
