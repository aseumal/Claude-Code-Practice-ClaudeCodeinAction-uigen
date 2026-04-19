# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# First-time setup (install deps + generate Prisma client + run migrations)
npm run setup

# Development server (Turbopack, with Node.js compat shim)
npm run dev

# Run all tests
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Run tests in watch mode
npx vitest

# Lint
npm run lint

# Reset database (destructive)
npm run db:reset

# Regenerate Prisma client after schema changes
npx prisma generate

# Run a new migration after schema changes
npx prisma migrate dev
```

All `next` commands require the Node.js compat shim via `NODE_OPTIONS='--require ./node-compat.cjs'` — already wired into all npm scripts.

## Architecture

### Core Concept: Virtual File System

The app never writes generated files to disk. All generated code lives in a `VirtualFileSystem` instance (`src/lib/file-system.ts`) — an in-memory tree of `FileNode` objects backed by a `Map<string, FileNode>`. This VFS is:
- **Mutated by AI tool calls** on the client as they stream in
- **Serialized to JSON** and sent with every chat request so the AI has current file state
- **Persisted to SQLite** (as a JSON string in `Project.data`) when the user is authenticated

### AI Tool Call Flow

The AI (Claude via `@ai-sdk/anthropic`) is given two tools in `src/app/api/chat/route.ts`:
- `str_replace_editor` — view/create/str_replace/insert operations on the VFS (`src/lib/tools/str-replace.ts`)
- `file_manager` — rename/delete operations on the VFS (`src/lib/tools/file-manager.ts`)

Tool calls stream back to the client. `ChatContext` (`src/lib/contexts/chat-context.tsx`) intercepts them via `onToolCall` and routes to `handleToolCall` in `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`), which applies the mutation and increments `refreshTrigger`.

### Live Preview Pipeline

`PreviewFrame` (`src/components/preview/PreviewFrame.tsx`) watches `refreshTrigger`. On each change it:
1. Calls `createImportMap()` (`src/lib/transform/jsx-transformer.ts`) which uses `@babel/standalone` to transpile every `.jsx/.tsx/.js/.ts` file to plain JS, wraps each in a Blob URL, and builds a JSON [import map](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script/type/importmap). Third-party package imports (non-relative, non-`@/`) are mapped to `https://esm.sh/<package>`.
2. Calls `createPreviewHTML()` which generates a full HTML document injecting the import map, Tailwind CDN, and a `<script type="module">` that dynamically imports the entry point (prefers `/App.jsx`, falls back to `/App.tsx`, `index.jsx`, etc.) and mounts it with `ReactDOM.createRoot`.
3. Writes that HTML into the `<iframe>`'s `srcdoc`.

### Auth & Sessions

JWT-based auth using `jose` (`src/lib/auth.ts`, server-only). Sessions are stored in an `httpOnly` cookie (`auth-token`, 7-day expiry). Password hashing uses `bcrypt`. Server actions in `src/actions/index.ts` handle sign-up, sign-in, sign-out, and `getUser`. The middleware (`src/middleware.ts`) only protects `/api/projects` and `/api/filesystem` — the chat API is intentionally unprotected so anonymous users can generate components.

### Anonymous vs. Authenticated Users

- **Anonymous**: session data (messages + VFS) stored in `sessionStorage` via `src/lib/anon-work-tracker.ts`. No DB writes.
- **Authenticated**: on AI response completion, `route.ts` saves updated messages and VFS data to `Project.messages` and `Project.data` in SQLite.

### Mock Provider

If `ANTHROPIC_API_KEY` is absent, `getLanguageModel()` (`src/lib/provider.ts`) returns `MockLanguageModel` — a hardcoded implementation that simulates the AI SDK streaming protocol. It always generates a Counter/Form/Card component based on keywords in the prompt. `maxSteps` is reduced to 4 when using the mock to prevent loops.

### Database Schema

Two Prisma models (SQLite, `prisma/dev.db`):
- `User`: id, email, hashed password
- `Project`: id, name, optional `userId` (null = anonymous), `messages` (JSON array string), `data` (JSON object string representing serialized VFS)

Generated client output is at `src/generated/prisma/` (configured in `schema.prisma`).

### State Management

No global state library. Two React contexts manage all shared state:
- `FileSystemContext` — owns the `VirtualFileSystem` instance, selected file, and all file operations
- `ChatContext` — owns the AI chat state (`useChat` from `@ai-sdk/react`), bridges tool calls to `FileSystemContext`

Both are initialized in `MainContent` (`src/app/main-content.tsx`) with optional hydration from a loaded `Project`.
