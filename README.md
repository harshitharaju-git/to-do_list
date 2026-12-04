# TaskFlow – Smart To-Do List Application

TaskFlow is a responsive, full-stack task management application built with **React**, **TypeScript**, **Tailwind CSS**, **Express**, and **SQLite**, with plug-and-play **Supabase** (Auth + PostgreSQL) support. It features secure account authentication, full CRUD operations, live productivity metrics, filtering/sorting, and automatic overdue tracking.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, TypeScript, Tailwind CSS v4, Vite |
| **Backend** | Node.js, Express REST API |
| **Database & Auth** | SQLite (`scrypt` password hashing) / Supabase (Auth + PostgreSQL with RLS) |

---

## Key Features

* **User Authentication:** Register and sign in using email and password (`scrypt`-hashed credentials in SQLite or Supabase Auth when configured).
* **Full Task CRUD:**
  * **Create:** Add tasks with required title validation, optional description, due date, priority (`High`, `Medium`, `Low`), and category (`Personal`, `Academic`, `Work`, `Other`).
  * **Read & Organize:** Switch between *All Tasks*, *Pending*, *Completed*, and *Today's Tasks*, complete with live category counts and completion progress bars.
  * **Update:** Edit task attributes or toggle status (`Pending` ↔ `Completed`) directly from a task card or modal dialog.
  * **Delete:** Remove tasks safely via an explicit confirmation modal.
* **Search, Filter & Sort:** Search tasks by title, filter by priority or category, sort by due date, priority, or creation order, and reset all active filters in one click.
* **Overdue Highlighting:** Automatically flags pending tasks whose due date has passed.

---

## Project Structure

```text
├── server.ts                  # Express REST API server, auth middleware & Vite integration
├── server/
│   ├── db.ts                  # SQLite schema, scrypt password hashing, validation & queries
│   └── supabase.ts            # Supabase Auth & PostgREST adapter (active when env vars are set)
├── supabase_schema.sql        # SQL script to create public.tasks & RLS policies in Supabase
├── src/
│   ├── api/
│   │   └── tasks.ts           # Frontend REST API client & date utility helpers
│   ├── components/
│   │   ├── AuthScreen.tsx
│   │   ├── DeleteConfirmModal.tsx
│   │   ├── EditTaskModal.tsx
│   │   ├── FilterBar.tsx
│   │   ├── Sidebar.tsx
│   │   ├── StatsBar.tsx
│   │   ├── TaskCard.tsx
│   │   ├── TaskForm.tsx
│   │   └── ToastContainer.tsx
│   ├── types/
│   │   └── task.ts            # Shared TypeScript interfaces & constants
│   ├── App.tsx                # Main application & authenticated dashboard
│   ├── index.css              # Tailwind CSS v4 & typography setup
│   └── main.tsx               # React entry point
├── .env.example               # Sample environment variables template
├── index.html
├── package.json
└── taskflow.db                # Local SQLite database (auto-generated when Supabase is unset)