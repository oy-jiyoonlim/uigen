# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. It uses Claude AI (via Anthropic SDK) to generate React components based on natural language descriptions. The app features a virtual file system that keeps all generated code in memory without writing to disk, with optional persistence for authenticated users.

## Development Commands

```bash
# Initial setup (install deps, generate Prisma client, run migrations)
npm run setup

# Development server with Turbopack
npm run dev

# Development server in background (logs to logs.txt)
npm run dev:daemon

# Build for production
npm build

# Linting
npm run lint

# Run all tests
npm test

# Database management
npx prisma generate          # Generate Prisma client after schema changes
npx prisma migrate dev       # Create and apply migrations
npm run db:reset            # Reset database (WARNING: deletes all data)
```

## Core Architecture

### Virtual File System (`src/lib/file-system.ts`)

The `VirtualFileSystem` class is the backbone of the application. It maintains an in-memory file tree where AI-generated components are stored:

- **Tree structure**: Uses nested Maps with `FileNode` objects (files and directories)
- **Path handling**: All paths are normalized to start with `/`, uses `@/` import alias
- **Serialization**: Can serialize/deserialize to JSON for database persistence
- **Key operations**: `createFileWithParents`, `viewFile`, `replaceInFile`, `insertInFile`, `rename`, `deleteFile`

Every project maintains its own VFS instance. For registered users, the VFS state is persisted to the database as JSON.

### AI Provider System (`src/lib/provider.ts`)

The app uses a dual-mode provider system:

- **With API key**: Uses Claude Haiku 4.5 via `@ai-sdk/anthropic`
- **Without API key**: Falls back to `MockLanguageModel` that returns static demo code
- Determined by presence of `ANTHROPIC_API_KEY` environment variable

### AI Tool System (`src/lib/tools/`)

The AI agent has two tools that operate on the VirtualFileSystem:

1. **`str_replace_editor`** (`str-replace.ts`): Editor-like operations
   - `view`: Read file contents (with optional line range)
   - `create`: Create new files with parent directories
   - `str_replace`: Replace text in files
   - `insert`: Insert text at specific line

2. **`file_manager`** (`file-manager.ts`): File management operations
   - `rename`: Rename/move files or folders
   - `delete`: Delete files or folders

### Chat API Flow (`src/app/api/chat/route.ts`)

The `/api/chat` endpoint orchestrates the AI generation:

1. Receives: messages array, serialized files object, optional projectId
2. Prepends system prompt from `src/lib/prompts/generation.tsx`
3. Reconstructs VirtualFileSystem from serialized state
4. Calls `streamText()` with Claude model and tools
5. Streams response back to client
6. `onFinish`: For authenticated users, saves messages + VFS state to database

Uses Anthropic's prompt caching (ephemeral cache) on system prompt to reduce costs.

### State Management

The app uses React Context for client-side state:

- **`FileSystemProvider`** (`src/lib/contexts/file-system-context.tsx`): Manages VFS state, selected file, active tab (Preview/Code), export functionality
- **`ChatProvider`** (`src/lib/contexts/chat-context.tsx`): Manages chat messages and streaming

### Authentication

JWT-based authentication (`src/lib/auth.ts`, `src/actions/index.ts`):

- Session cookies with 7-day expiration
- Server actions for signUp, signIn, signOut
- Middleware (`src/middleware.ts`) protects API routes: `/api/projects`, `/api/filesystem`
- Anonymous users can use the app but cannot save projects

### Project Persistence

The database schema is defined in `prisma/schema.prisma`. Reference it anytime you need to understand the structure of data stored in the database.

Database schema (`prisma/schema.prisma`):

- **User**: id, email, hashed password
- **Project**: id, name, userId (nullable), messages (JSON), data (JSON - VFS state)
- SQLite database (`prisma/dev.db`)
- Prisma client generated to `src/generated/prisma/`

Anonymous users can work with projects in-memory but lose data on page refresh. Registered users get automatic project save after each AI interaction.

## File Organization

```
src/
├── actions/          # Server actions (auth, projects)
├── app/             # Next.js App Router pages and API routes
│   ├── [projectId]/ # Dynamic project page
│   └── api/chat/    # AI chat endpoint
├── components/      # React components
│   ├── auth/        # Auth dialogs
│   ├── chat/        # Chat interface, messages, input
│   ├── editor/      # Code editor with Monaco
│   ├── preview/     # Live preview using Babel standalone
│   └── ui/          # shadcn/ui components
├── lib/
│   ├── contexts/    # React Context providers
│   ├── prompts/     # AI system prompts
│   ├── tools/       # AI tool definitions
│   └── transform/   # Code transformation utilities
└── middleware.ts    # Auth middleware
```

## Key Constraints

- **Root file requirement**: Every project must have `/App.jsx` as entry point, exported as default
- **Import alias**: All local imports use `@/` prefix (e.g., `import Foo from '@/components/Foo'`)
- **No HTML files**: App.jsx is the entry point; no index.html
- **Styling**: Use Tailwind CSS classes, not inline styles or CSS files
- **Virtual FS root**: All paths are relative to `/` (virtual root, not OS root)

## Coding Conventions

- **Comments**: Use comments sparingly. Only comment complex code where the logic isn't self-evident.

## Testing

- Framework: Vitest with jsdom
- React Testing Library for component tests
- Test files: `__tests__/*.test.tsx` adjacent to source files
- Config: `vitest.config.mts` with tsconfig paths plugin

## Environment Variables

- `ANTHROPIC_API_KEY`: Optional. Without it, app runs in demo mode with mock provider
- `JWT_SECRET`: Optional. Defaults to "development-secret-key" for dev
- `NODE_ENV`: Used for secure cookie settings in production
