# 🤖 RoboLog: The Engineer's Second Brain

> **Status:** 🚧 In Active Development (MVP Phase)

**RoboLog** is a specialized Knowledge Management System designed for **Robotics Engineers, Mechatronics Students, and Hardware Developers**.

Unlike generic note-taking apps, RoboLog is built to handle the chaotic nature of hardware documentation: combining code snippets, complex mathematical formulas (kinematics), circuit diagrams, and physical component photos in one recursive, structured workspace.

## 🚀 Key Features (MVP Scope)

- **Recursive Node System:** Create infinite levels of nested folders and documents.
- **Hybrid Technical Editor:** A block-based editor (Tiptap) supporting:
  - Markdown text.
  - Syntax-highlighted code blocks (C++, Python, Arduino).
  - LaTeX rendering for math formulas ($V = I \cdot R$).
- **Integrated Diagrams:** Embed interactive flowcharts and circuit schematics directly into notes (powered by React Flow).
- **Asset Management:** Drag & drop storage for hardware photos and datasheets.
- **Public Portfolios:** Toggle projects to "Public" to showcase your engineering documentation to recruiters.

## 🛠 Tech Stack

### Frontend
- **Framework:** React 19 + Vite
- **Language:** TypeScript
- **Styling:** Tailwind CSS v4 (Nesting + Variables)
- **State/Logic:** React Query, Zustand (Planned)
- **Key Libraries:** - `@tiptap/react` (Headless Editor)
  - `reactflow` (Diagrams)
  - `katex` (Math)

### Backend & Infrastructure
- **BaaS:** Supabase
- **Database:** PostgreSQL
- **Auth:** Supabase Auth (RLS protected)
- **Storage:** Supabase Storage (for Assets)

## 📂 Project Structure

This project follows a Monorepo-style structure for clarity:

```bash
robolog/
├── docs/            # Architecture notes and diagrams
├── supabase/        # SQL migrations and database schema
└── web/             # The React Frontend Application
    ├── src/
    │   ├── components/  # Reusable UI components
    │   ├── features/    # Domain-specific modules (Editor, Auth)
    │   ├── styles/      # Tailwind v4 configuration
    │   └── lib/         # Supabase client & utilities
```

## ⚡ Getting Started

### Prerequisites
- Node.js (v18+)
- npm

### Installation

1. **Clone the repository**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/RoboLog.git](https://github.com/YOUR_USERNAME/RoboLog.git)
   cd robolog
   ```

2. **Setup Frontend**
   ```bash
   cd web
   npm install
   ```

3. **Environment Variables**
   Create a `.env` file in the `web` directory (you will need your own Supabase credentials):
   ```env
   VITE_SUPABASE_URL=your_project_url
   VITE_SUPABASE_ANON_KEY=your_anon_key
   ```

4. **Run Development Server**
   ```bash
   npm run dev
   ```

## 🗺️ Roadmap (Next Steps)

- [x] Project Initialization & Monorepo Setup
- [x] Database Schema Design (PostgreSQL)
- [x] Tailwind v4 Architecture
- [ ] Authentication Implementation (Supabase)
- [ ] Dashboard Layout & Navigation
- [ ] Tiptap Editor Integration
- [ ] React Flow "Post-it" Integration
- [ ] Public View Mode

---
*Built with ❤️ by [Boris Hernández](https://github.com/bnhdez)*