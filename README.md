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
- **Hosting:** [Lovable App Hosting / Vercel](https://kinetiq-ai-suite.lovable.app)---

## 🚀 Getting Started & Setup Instructions

### 1. Registration & Account Setup
1. Open the live platform at **[kinetiq-ai-suite.lovable.app](https://kinetiq-ai-suite.lovable.app)**.
2. Click on **Sign In / Get Started** to create your account or log in.
3. Complete your user profile details (Name, Role, and Primary Focus Area).

### 2. Configuring Working Hours & Preferences
1. Navigate to **Settings** (`/settings`) from the sidebar navigation.
2. In the **Working Hours** section:
   - Define your standard daily work hours (e.g., `09:00 - 17:00`).
   - Set deep work block durations (e.g., 90-minute intervals).
   - Configure buffer times between tasks and meeting syncs.
3. Click **Save Changes** to update your global scheduling algorithm.

### 3. Creating & Managing Tasks
1. Go to **Task Planner** (`/planner`) from the navigation menu.
2. Click **+ Add New Task**:
   - Enter task title and description.
   - Assign priority level (`High`, `Medium`, `Low`).
   - Select estimated time block and target deadline.
3. View tasks automatically mapped onto your **Today's Schedule** on the main dashboard.

### 4. Leveraging the Research Assistant & AI Chat
1. Open **Research Assistant** (`/research`) to upload topics or paste raw notes for AI synthesis.
2. Switch to **AI Chatbot** (`/chat`) for interactive problem solving, drafting proposals, or reviewing roadmap decisions.

---

## 📂 Project Structure

```text
kinetiq-ai-suite/
├── public/                  # Static assets and icons
├── src/
│   ├── components/          # Reusable UI elements (Buttons, Cards, Inputs)
│   │   ├── dashboard/       # Dashboard widgets, stats & schedule cards
│   │   ├── planner/         # Task board, timeline & priority badges
│   │   ├── research/        # Research note cards, summarizer components
│   │   └── chat/            # AI Chat interface & message stream
│   ├── hooks/               # Custom React hooks
│   ├── pages/               # Route components
│   │   ├── Dashboard.tsx    # Main overview page (01)
│   │   ├── Planner.tsx      # Task Planner (02)
│   │   ├── Research.tsx     # Research Assistant (03)
│   │   ├── Chat.tsx         # AI Chatbot (04)
│   │   └── Settings.tsx     # User & workspace configuration (S)
│   ├── services/            # AI API integration and backend services
│   ├── styles/              # Global Tailwind CSS and theme definitions
│   └── App.tsx              # Root router & layout configuration
├── package.json             # Dependencies and build scripts
└── README.md                # Project documentation

---

Team & Contributors
Glenrose Cindi — Lead Developer, Designer & Creator (Solo)

Conceptualization, UI/UX Design, Architecture, AI Prompt Engineering, and Full-Stack Implementation.
