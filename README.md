# test-project

A new Node.js project scaffolded for a web application. The project is in early setup — dependencies are installed, but application code has not been added yet.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Runtime | Node.js |
| Language | TypeScript (planned) |
| Framework | Next.js / React (planned) |
| Package manager | npm |

## Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later recommended)
- npm (included with Node.js)

## Getting Started

### Install dependencies

```bash
npm install
```

### Environment variables

This project includes [`dotenv`](https://www.npmjs.com/package/dotenv) for loading environment variables from a local file.

1. Create a `.env` file in the project root:

```bash
# .env
# Add your environment variables here
```

2. Load them in your entry file:

```js
require('dotenv').config();
```

> **Note:** Never commit `.env` files or other secrets to version control.

## Scripts

| Command | Description |
|---------|-------------|
| `npm install` | Install project dependencies |
| `npm test` | Run tests (not configured yet) |

## Project Structure

```
test-project/
├── cursor.md          # Cursor AI agent instructions
├── package.json       # Project metadata and dependencies
├── package-lock.json  # Locked dependency versions
└── README.md          # This file
```

### Planned structure

As the project grows, the intended layout is:

```
test-project/
├── src/
│   └── app/              # Next.js App Router (pages, layouts, API routes)
├── public/               # Static assets
├── next.config.ts        # Next.js configuration
└── tsconfig.json         # TypeScript configuration
```

## Development

The following commands will be available once Next.js is set up:

```bash
npm run dev    # Start development server (http://localhost:3000)
npm run build  # Create a production build
npm start      # Start the production server
npm run lint   # Run the linter
```

## License

ISC
