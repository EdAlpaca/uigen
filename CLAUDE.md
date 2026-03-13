# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup          # Install deps, generate Prisma client, run migrations (first-time setup)
npm run dev            # Start dev server with Turbopack
npm run build          # Production build
npm run lint           # ESLint
npm run test           # Run tests with Vitest
npm run db:reset       # Force reset the SQLite database
```

Run a single test file:
```bash
npx vitest run src/path/to/file.test.ts
```

## Architecture

**UIGen** is an AI-powered React component generator with live preview. Users describe a component in chat; Claude generates the code; it renders live in an iframe.

### Request Flow

1. User types a prompt → `POST /api/chat` (streaming)
2. API route sends current virtual file system + chat history to Claude with two tools: `str_replace_editor` (file edits) and `file_manager` (create/delete/list files)
3. Claude streams tool calls that update the virtual file system (`src/lib/file-system.ts`)
4. The preview iframe (`src/components/preview/PreviewFrame.tsx`) re-renders on file system changes

### Key Abstractions

- **VirtualFileSystem** (`src/lib/file-system.ts`) — In-memory file tree. All code edits happen here, not on disk. Serialized to JSON and stored in the DB per project.
- **ChatContext** (`src/lib/contexts/`) — Holds message history and streaming state across the chat panel.
- **FileSystemContext** — Syncs virtual FS state between the chat API, code editor, and preview.
- **AI Tools** (`src/lib/tools/`) — Define the `str_replace_editor` and `file_manager` tools given to Claude.
- **System Prompt** (`src/lib/prompts/generation.tsx`) — Instructs Claude how to generate React components and use the file tools.
- **MockLanguageModel** (`src/lib/provider.ts`) — Returns static fallback code when no `ANTHROPIC_API_KEY` is set.

### Auth

JWT sessions stored in httpOnly cookies. `src/middleware.ts` protects `/api/chat`. Anonymous users get a temporary session; registered users get persistent projects via the `User` and `Project` Prisma models.

### UI Layout

Three-panel split (via `src/app/main-content.tsx`):
- **Left (35%):** Chat interface (`src/components/chat/`)
- **Right (65%):** Tabs — live preview iframe OR Monaco code editor + file tree (`src/components/editor/`)

### Database

SQLite + Prisma. Schema: `User` → many `Project`s. Each `Project` stores serialized chat messages and the virtual file system JSON blob.

### Environment

Requires `ANTHROPIC_API_KEY` in `.env.local` for real AI generation. Without it, the app runs with the mock provider.
