# Data Governance Adventure

[![Deploy to GitHub Pages](https://github.com/RuneL89/Data-Governance-Adventure/actions/workflows/deploy.yml/badge.svg)](https://github.com/RuneL89/Data-Governance-Adventure/actions/workflows/deploy.yml)

A retro-style educational game that teaches data governance principles through an interactive pixel-art adventure. Defeat "Bad Data" by mastering governance concepts across three fantasy worlds.

![Game Screenshot](client/public/textures/screenshot-placeholder.png)

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Gameplay](#gameplay)
- [Deployment](#deployment)
- [Project Structure](#project-structure)
- [License](#license)

## Overview

Data Governance Adventure is a full-stack web application combining an Express.js backend with a React frontend. The game uses HTML5 Canvas for 2D graphics, features role-specific intro videos, touch controls for mobile, and tracks player progress across multiple characters.

**Live Demo:** [https://runel89.github.io/Data-Governance-Adventure/](https://runel89.github.io/Data-Governance-Adventure/)

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS |
| UI Components | Radix UI primitives |
| State Management | Zustand |
| Data Fetching | TanStack Query |
| Backend | Node.js, Express.js |
| Database | PostgreSQL (Neon) with Drizzle ORM |
| Graphics | HTML5 Canvas, React Three Fiber |
| Build Tools | Vite, ESBuild |

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 20+
- A PostgreSQL database (local or [Neon](https://neon.tech/))

### Installation

```bash
# Clone the repository
git clone https://github.com/RuneL89/Data-Governance-Adventure.git
cd Data-Governance-Adventure

# Install dependencies
npm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
DATABASE_URL=postgresql://user:password@host/database
```

### Running Locally

```bash
# Development mode (hot reload for frontend + backend)
npm run dev

# Type checking
npm run check

# Database schema push
npm run db:push
```

### Production Build

```bash
# Build frontend and backend
npm run build

# Start production server
npm start
```

The production server serves the API and static files from a single Node.js process.

## Gameplay

1. **Intro Screen** — Welcome message with start button
2. **Character Selection** — Choose from three data governance roles:
   - LDM Entity Group Owner
   - LDM Entity Group Steward
   - LDM Entity Group Member
3. **Character Intro Videos** — Role-specific videos with detailed descriptions
4. **World Navigation** — Three fantasy-themed worlds with 3 questions each:
   - **Modelling World** (Architect's Tower) → Helmet of Modelling
   - **Testing World** (Alchemist's Workshop) → Armor of Testing
   - **Data Quality World** (Treasure Vault) → Sword of Quality
5. **Boss Fight** — Battle the "Bad Data" dragon using spacebar attacks
6. **Victory** — Full-screen victory video with documentation link

### Controls

- **Desktop**: Arrow keys to move, Spacebar to attack/confirm
- **Mobile**: Touch controls auto-appear on mobile devices (←, →, ↑ ENTER, ⚔ ATK)

## Deployment

### GitHub Pages (Static Frontend)

The frontend is automatically deployed to GitHub Pages on every push to `main` via GitHub Actions.

- **Workflow**: `.github/workflows/deploy.yml`
- **URL**: `https://runel89.github.io/Data-Governance-Adventure/`
- **Note**: GitHub Pages only hosts the static frontend. Backend features (auth, database, sessions) require a separate server deployment.

### Full-Stack Deployment

For a full-stack deployment with backend support:

1. Set `DATABASE_URL` in your hosting environment
2. Run `npm run build`
3. Start the server with `npm start` (listens on port 5000 by default)

## Project Structure

```
├── client/               # Frontend source
│   ├── public/           # Static assets (images, audio, videos)
│   └── src/              # React components and game logic
├── server/               # Express backend
│   ├── index.ts          # Server entry point
│   ├── routes.ts         # API routes
│   └── storage.ts        # Database storage interface
├── shared/               # Shared types and schemas
├── dist/                 # Build output
│   ├── public/           # Static frontend build (deployed to GitHub Pages)
│   └── index.js          # Bundled backend server
├── .github/workflows/    # CI/CD workflows
├── package.json
├── vite.config.ts
├── drizzle.config.ts
└── tailwind.config.ts
```

## License

This project is currently unlicensed. All rights reserved.
