# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users chat with Claude to generate React components that appear in a virtual file system with real-time preview.

**Stack:** Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4, Prisma + SQLite, Vercel AI SDK, Anthropic Claude

## Commands

```bash
# First-time setup
npm run setup          # install deps + prisma generate + migrate

# Development
npm run dev            # Next.js dev server on port 3000 (uses turbopack)
npm run dev:daemon     # Background server, logs to logs.txt

# Build & run
npm run build
npm run start

# Code quality
npm run lint           # ESLint via next lint

# Testing
npm test               # Vitest
npx vitest run path/to/test.ts  # Single test file

# Database
npx prisma studio      # DB GUI
npm run db:reset       # Reset + re-migrate (destructive)
```

**Environment:** Set `ANTHROPIC_API_KEY` in `.env` to enable real AI generation. Without it, the app falls back to a mock model.

## Architecture

### Request Flow

1. User sends message in `ChatInterface` → POST `/api/chat`
2. `/api/chat/route.ts` reconstructs `VirtualFileSystem` from serialized file nodes, calls `streamText` with two tools
3. Claude uses `str_replace_editor` and `file_manager` tools to create/modify files in the VFS
4. Streamed response updates chat context and file system context in real time
5. `PreviewFrame` renders the virtual files live

### Virtual File System (`src/lib/file-system.ts`)

`VirtualFileSystem` is an in-memory tree of `FileNode` objects (no disk I/O). It's serialized to JSON for transport between client and server on each request. The file system context (`src/lib/contexts/file-system-context.tsx`) holds the client-side state.

### AI Tools (`src/lib/tools/`)

- `str_replace_editor` — view, create, overwrite, or do targeted string replacements in files
- `file_manager` — rename, delete, move files

The system prompt lives in `src/lib/prompts/generation.ts`. The language model is selected in `src/lib/provider.ts` (Claude Haiku by default, mock when no API key).

### Authentication

JWT sessions via `src/lib/auth.ts`. Passwords hashed with bcrypt. Anonymous users can use the app without persistence; authenticated users get projects saved to SQLite via Prisma.

### Key Contexts

- `src/lib/contexts/chat-context.tsx` — messages, streaming state
- `src/lib/contexts/file-system-context.tsx` — VFS state, selected file

### Path Aliases

`@/*` maps to `src/*` (configured in `tsconfig.json`).
