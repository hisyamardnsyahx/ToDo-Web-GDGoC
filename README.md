# ToDoList

![Dashboard Preview](public/images/dashboard.png)

A modern task management web application built with **Next.js 15 (App Router)**, **TypeScript**, **Tailwind CSS**, and **shadcn/ui (Radix UI)**. Designed to help users organize daily tasks with authentication, priority levels, due dates, filtering, and dark/light theme support.

## Features

- **Authentication**: Sign up, sign in, and sign out flows backed by bearer-token REST API endpoints (`/login`, `/signup`, `/logout`).
- **Task Management (CRUD)**: Create, view, edit, complete, and delete tasks in the `/dashboard` workspace.
- **Priorities & Due Dates**: Assign task priority levels and pick due dates with an interactive calendar popover.
- **Filtering & Sorting**: Filter and sort tasks to focus on what matters most.
- **Theme Support**: Seamless dark and light mode switching powered by `next-themes`.
- **Responsive UI**: Accessible components built with Radix UI primitives and Tailwind CSS.

## Tech Stack

- **Framework**: [Next.js 15](https://nextjs.org/) (App Router, Turbopack)
- **Language**: [TypeScript](https://www.typescriptlang.org/)
- **UI & Styling**: [Tailwind CSS](https://tailwindcss.com/), [Radix UI](https://www.radix-ui.com/), [Lucide Icons](https://lucide.dev/)
- **Utilities**: `date-fns`, `next-themes`, `clsx`, `tailwind-merge`

## Project Structure

```text
.
├── public/                 # Static assets and preview images
├── src/
│   ├── app/                # Next.js App Router pages (landing, login, signup, logout, dashboard)
│   ├── components/         # Reusable UI and layout components
│   ├── hooks/              # Custom React hooks
│   ├── lib/                # Utility helpers
│   └── utils/              # API client and server actions
├── .env.example            # Environment variable template
├── next.config.ts          # Next.js configuration
├── tailwind.config.ts      # Tailwind CSS configuration
└── tsconfig.json           # TypeScript configuration
```

## Getting Started

### Prerequisites

- **Node.js** 20+
- **npm** 10+

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/hisyamardnsyahx/ToDo-Web-GDGoC.git
   cd ToDo-Web-GDGoC
   ```

2. Install dependencies:

   ```bash
   npm install --legacy-peer-deps
   ```

3. Configure environment variables:

   ```bash
   cp .env.example .env.local
   ```

   Update `NEXT_PUBLIC_API_BASE_URL` in `.env.local` to point to your running backend API.

4. Start the development server:

   ```bash
   npm run dev
   ```

   Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

| Script | Description |
| :--- | :--- |
| `npm run dev` | Start the Next.js development server with Turbopack |
| `npm run build` | Build the production application |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint checks |

## Environment Variables

| Variable | Description | Example |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_API_BASE_URL` | Base URL for the external ToDo REST API | `https://todo-gdgoc.up.railway.app/api` |

## License

This project is licensed under the [MIT License](https://choosealicense.com/licenses/mit/).
