# Cursor Project Guide

This file gives Cursor AI context about how to work in this project.

## Project Overview

- **Name:** test-project
- **Status:** New / empty project
- **Goal:** Add your project description here
- **Type:** Node.js web application with Next.js and TypeScript

## Tech Stack

| Layer | Technology |
|-------|------------|
| Runtime | Node.js |
| Language | TypeScript |
| Framework | Next.js (React) |
| Package manager | npm |

## Getting Started

```bash
# Install dependencies
npm install

# Run dev server (http://localhost:3000)
npm run dev

# Production build
npm run build

# Start production server
npm start
```

## Project Structure

```
test-project/
├── src/
│   └── app/              # Next.js App Router (pages, layouts, API routes)
├── public/               # Static assets
├── cursor.md             # AI agent instructions (this file)
├── next.config.ts        # Next.js configuration
├── tsconfig.json         # TypeScript configuration
└── package.json
```

## Coding Conventions

- Use TypeScript for all new files (`.ts`, `.tsx`)
- Use functional React components and hooks
- Prefer Next.js App Router conventions (`src/app/`)
- Keep changes small and focused
- Match existing patterns in the codebase
- Add comments only for non-obvious logic

## Commands

| Task | Command |
|------|---------|
| Install | `npm install` |
| Dev | `npm run dev` |
| Build | `npm run build` |
| Start (prod) | `npm start` |
| Lint | `npm run lint` |

## Notes for AI

- Read surrounding code before making changes
- Do not commit unless explicitly asked
- Do not add unrelated files or over-engineer solutions
- Ask before making large architectural decisions
- Use Server Components by default; add `"use client"` only when needed

## Custom Rules

- Use TypeScript strict mode — avoid `any` unless necessary
- Place pages and layouts in `src/app/`
- API routes go in `src/app/api/`
- Use functional components for React
- Environment variables must stay in `.env.local` (never commit secrets)
- Prefer `next/image` for images and `next/link` for internal navigation
