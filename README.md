# ⚡ CodeForge AI

**CodeForge AI** is an AI-powered coding workspace built to make software development faster and easier. Instead of switching between different tools whenever you get stuck, CodeForge AI brings coding assistance, project context, and AI conversations together in one place.

Whether you're trying to understand a piece of code, fix a bug, build a new feature, or explore an unfamiliar project, CodeForge AI is designed to help you move forward.

## 🚀 What You Can Do

* 🤖 **AI Coding Assistant** — Ask questions and get help while working on your project.
* 💻 **Code Generation** — Generate code based on your requirements.
* 🐛 **Debugging Help** — Find potential issues and understand how to fix them.
* 📖 **Code Explanation** — Understand unfamiliar code in simple terms.
* 🗂️ **Project Workspaces** — Keep your AI sessions and project context organized.
* 💬 **Contextual Conversations** — Continue discussions without losing the context of your work.
* 🔐 **User Authentication** — Secure user accounts and personalized workspaces.
* 📱 **Responsive Interface** — Designed to work smoothly across different screen sizes.

## 🛠️ Tech Stack

### Frontend

* Next.js
* React.js
* Tailwind CSS

### Backend & Database

* Node.js
* PostgreSQL
* Prisma ORM

### AI

* AI-powered code generation and assistance
* Context-aware project conversations

### Authentication

* Clerk

## 🏗️ How It Works

CodeForge AI is built around the idea of a **workspace**.

Each workspace represents an AI coding session where users can keep their conversations and project-related information together.

A simplified flow looks like this:

```text
User
  ↓
CodeForge AI Interface
  ↓
AI Coding Assistant
  ↓
Project / Conversation Context
  ↓
AI Response
  ↓
Workspace History
```

This approach makes it easier to return to an earlier project and continue from where you left off.

## ⚙️ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/makif0456-cloud/CodeForge-AI.git
cd CodeForge-AI
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env.local` file and add the required environment variables.

```env
DATABASE_URL="your_postgresql_database_url"

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY="your_clerk_publishable_key"
CLERK_SECRET_KEY="your_clerk_secret_key"

AI_API_KEY="your_ai_api_key"
```

Use the variable names required by your current implementation if they differ.

### 4. Set up Prisma

```bash
npx prisma generate
npx prisma db push
```

### 5. Start the development server

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

## 🗄️ Database

CodeForge AI uses PostgreSQL with Prisma ORM.

The application stores information such as:

### User

* User ID
* Clerk ID
* Name
* Email
* Profile image
* Credits
* Plan
* Account timestamps

### Workspace

* Workspace ID
* User ID
* Workspace title
* AI messages
* Project/file data
* Creation and update timestamps

This allows users to maintain separate AI sessions instead of keeping everything in one conversation.

## 🔮 Future Improvements

Some features I'd like to explore as CodeForge AI grows:

* Integrated code editor
* Multi-file project understanding
* GitHub repository integration
* AI-powered code review
* Better debugging workflows
* Terminal integration
* Project-wide code search
* Improved context management
* Support for more AI models

## 🎯 Why I Built It

I built CodeForge AI around a simple idea:

> **AI should feel like part of the development workflow, not another tab you have to keep switching to.**

While working on projects, developers often need to search documentation, ask questions, debug errors, understand unfamiliar code, and generate boilerplate. CodeForge AI brings these interactions into a single workspace.

The project is also an opportunity to explore how **AI, full-stack development, databases, authentication, and modern web technologies** can come together in a real-world application.

## 🌐 Live Demo

**CodeForge AI:**
(https://code-forge-ai-olive.vercel.app/)

---

⭐ If you find CodeForge AI interesting, consider giving the repository a star!



Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
