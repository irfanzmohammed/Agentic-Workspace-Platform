# ThinkSpace – Agentic Workspace Platform

**A ThinkSpace for whatever you're building.**

ThinkSpace is an AI-powered collaborative workspace that brings documents, interactive canvases, and an intelligent AI assistant together in one place. It helps users organize ideas, create documents, visualize concepts, and collaborate in real time.

## Features

- **AI Assistant:** An AI-powered assistant that understands instructions and works across documents and canvases.
- **Interactive Canvas:** Create and visualize ideas using tldraw, including custom ERD table shapes with editable columns and relationship arrows.
- **Rich Text Editor:** Create and edit structured documents using BlockNote.
- **Real-Time Collaboration:** Collaborate on documents and canvases with live updates.
- **AI-Powered Workspace Creation:** Create workspaces by describing your ideas using text or voice.
- **Workspace Management:** Organize workspaces using a Kanban board with drag-and-drop functionality.
- **Team Collaboration:** Create and manage team workspaces using Clerk Organizations.
- **Public Sharing:** Share workspaces through public, read-only links.
- **PDF Export:** Export documents and canvases as PDF files.
- **Authentication:** Secure user authentication using Clerk.
- **Subscription Management:** Subscription plans, usage tracking, and workspace limits using Clerk Billing.

## Tech Stack

| Category | Technologies |
|---|---|
| Framework | Next.js |
| Frontend | React, TypeScript |
| Styling | Tailwind CSS |
| UI Components | shadcn/ui |
| Authentication | Clerk |
| Database | Supabase PostgreSQL |
| ORM | Prisma |
| AI Integration | Google Gemini, Vercel AI SDK |
| Interactive Canvas | tldraw |
| Document Editor | BlockNote |
| Real-Time Collaboration | Yjs, Supabase Realtime, tldraw sync |
| PDF Export | BlockNote PDF Exporter, React PDF, jsPDF |

## Getting Started

### Prerequisites

- Node.js 22 or later
- npm

### Installation

Clone the repository:

```bash
git clone https://github.com/irfanzmohammed/Agentic-Workspace-Platform.git
cd Agentic-Workspace-Platform
npm install
```

### Environment Variables

Create a `.env` or `.env.local` file in the root directory and configure the following variables:

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

DATABASE_URL=
DIRECT_URL=

NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=

GOOGLE_GENERATIVE_AI_API_KEY=
```

Add the appropriate credentials from your Clerk, Supabase, and Google AI Studio accounts.

**Note:** Never commit environment files or expose secret API keys in your repository.

### Run Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Live Demo

**Live Application:** [ThinkSpace](https://thinkspace-platform.vercel.app)

## Project Purpose

ThinkSpace was developed as a personal project to explore and demonstrate modern frontend and full-stack development concepts, including AI integration, real-time collaboration, interactive canvas development, authentication, database management, and document editing.

---

**Built with Next.js, React, TypeScript, and AI.**