# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup          # First-time setup: install deps, generate Prisma client, run migrations
npm run dev            # Start dev server with Turbopack
npm run build          # Production build
npm run lint           # Run ESLint
npm run test           # Run all Vitest tests
npm run db:reset       # Reset SQLite database (force migrate reset)
```

To run a single test file:
```bash
npx vitest run src/lib/__tests__/file-system.test.ts
```

## Architecture

UIGen is an AI-powered React component generator. Users describe components in natural language; Claude generates them via tool calls that modify a virtual file system, with results rendered live in a sandboxed iframe.

### Request Flow

1. User sends a message → `POST /api/chat` (`src/app/api/chat/route.ts`)
2. Route streams Claude responses using Vercel AI SDK (`src/lib/provider.ts`)
3. Claude calls tools (`str_replace_editor`, `file_manager`) to create/edit files
4. Tool calls update the virtual file system in the client (`src/lib/file-system.ts`)
5. File changes trigger re-transpilation via Babel (`src/lib/transform/jsx-transformer.ts`)
6. Transpiled code + dynamic import map renders in an iframe (`src/components/preview/`)
7. On stream completion, project state (messages + file system JSON) is saved to SQLite

### Key Concepts

**Virtual File System** (`src/lib/file-system.ts`): An in-memory file system (no disk I/O). All generated files live here. Serialized to JSON for Prisma persistence. The entire file system state is sent to the API route with each request so Claude has full context.

**Tool-Based Generation** (`src/lib/tools/`): Claude generates code by calling two tools:
- `str_replace_editor` — create/view/replace/insert file content
- `file_manager` — rename/delete files

**JSX Preview** (`src/lib/transform/jsx-transformer.ts`): Babel transpiles JSX to ES modules. External imports (e.g., `react`, `lucide-react`) are resolved to `esm.sh` CDN URLs via a dynamic import map. The iframe renders the `App.tsx` entry point.

**AI Provider** (`src/lib/provider.ts`): Uses `claude-haiku-4-5` via `@ai-sdk/anthropic`. Falls back to `MockLanguageModel` when `ANTHROPIC_API_KEY` is absent, generating a hardcoded demo component.

**State Management**: Two React contexts manage global state:
- `ChatProvider` (`src/lib/contexts/chat-context.tsx`) — messages, streaming state
- `FileSystemProvider` (`src/lib/contexts/file-system-context.tsx`) — virtual FS state

**Auth** (`src/lib/auth.ts`): JWT sessions in httpOnly cookies. Auth is optional — anonymous users can generate components without signing in, but projects are only persisted for authenticated users. Anonymous work is tracked in localStorage via `anon-work-tracker.ts`.

### Project Structure

```
src/
├── app/
│   ├── page.tsx                  # Root: redirects auth users, anonymous entry point
│   ├── [projectId]/page.tsx      # Project page (loads project data, renders main content)
│   ├── main-content.tsx          # Split-pane layout: Chat (35%) + Preview/Code (65%)
│   └── api/chat/route.ts         # Streaming chat endpoint
├── components/
│   ├── chat/                     # ChatInterface, MessageList, MessageInput
│   ├── editor/                   # CodeEditor, FileTree
│   ├── preview/                  # PreviewFrame (iframe sandbox)
│   ├── auth/                     # AuthDialog, SignInForm, SignUpForm
│   └── ui/                       # Shadcn/ui primitives
├── lib/
│   ├── file-system.ts            # VirtualFileSystem class
│   ├── provider.ts               # Language model factory
│   ├── auth.ts                   # JWT session management
│   ├── prisma.ts                 # Prisma client singleton
│   ├── contexts/                 # ChatProvider, FileSystemProvider
│   ├── tools/                    # Claude tool definitions
│   ├── prompts/                  # System prompts
│   └── transform/                # JSX transpilation + import map
├── actions/                      # Next.js server actions (auth, project CRUD)
└── generated/                    # Prisma client (auto-generated, do not edit)
```

### Database

SQLite via Prisma. Schema has two models: `User` and `Project`. Projects store `messages` and `fileSystem` as JSON blobs. Run `npx prisma studio` to inspect data locally.

### Tech Stack

React 19, Next.js 15 (App Router), TypeScript, Tailwind CSS v4, Shadcn/ui (new-york style), Vercel AI SDK, Anthropic Claude, SQLite + Prisma, Vitest + jsdom.
