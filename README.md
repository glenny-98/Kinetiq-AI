# Kinetiq AI Suite Overview

> **Plan smarter, research faster, achieve more.**

Kinetiq AI Suite is an all-in-one productivity and intelligence workspace designed to streamline workflows, organize daily priorities, assist in deep research, and provide AI assistance in one unified interface.

---

## Project Overview

Modern professionals often juggle disconnected tools for task planning, note-taking, AI querying, and schedule tracking. **Kinetiq AI Suite** bridges this gap by unifying intelligent scheduling, synthesized research tools, and real-time AI assistance into a minimalist, high-efficiency dashboard.

---

## Features

- **📊 Central Dashboard:** Overview of key metrics, daily productivity statistics (completed tasks, research notes count), and high-priority milestones.
- **📅 Smart Task Planner:** Priority-driven scheduling (`High`, `Medium`, `Low`), time-blocking (deep work, sprint syncs, proposals), and workflow execution tracking.
- **🔬 AI Research Assistant:** Synthesize notes, extract key takeaways, and manage reference materials rapidly.
- **💬 Conversational AI Chatbot:** Context-aware assistant integrated into the workspace for drafting outlines, answering technical questions, and triaging tasks.
- **⚙️ Settings & Customization:** Personalized user profiles, notification controls, and AI behavior preferences.
- **🛡️ Responsible AI Framework:** Built-in disclaimers and human-in-the-loop reminders to ensure accuracy and ethical usage of AI-generated content.

---

## Tools & Tech Stack

### Frontend & UI
- **Framework:** [React](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/)
- **Build Tool:** [Vite](https://vitejs.dev/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/) & [shadcn/ui](https://ui.shadcn.com/)
- **Icons:** [Lucide React](https://lucide.dev/)

### Platform & Deployment
- **Platform:** [Lovable.dev](https://lovable.dev/)
- **Hosting:** [Lovable App Hosting / Vercel](https://kinetiq-ai-suite.lovable.app)

---

## Setup & Installation Instructions

Follow these steps to run Kinetiq AI Suite locally:

### Prerequisites
- [Node.js](https://nodejs.org/) (version `18.x` or higher recommended)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/) / [bun](https://bun.sh/)

### 1. Clone the Repository
```bash
git clone [https://github.com/your-username/kinetiq-ai-suite.git](https://github.com/your-username/kinetiq-ai-suite.git)
cd kinetiq-ai-suite
npm install
# or
yarn install
# or
bun install
VITE_APP_TITLE="Kinetiq AI Suite"
# Add your LLM / backend API keys if applicable:
# VITE_AI_API_KEY=your_api_key_here
