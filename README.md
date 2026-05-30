# 🛡️ GhostShield ERP

A professional, modern ERP (Enterprise Resource Planning) system built with React, Supabase, and Tailwind CSS. Features role-based access control, invoice generation, project management, team collaboration, and more.

![React](https://img.shields.io/badge/React-18-blue) ![Tailwind](https://img.shields.io/badge/Tailwind-3-cyan) ![Supabase](https://img.shields.io/badge/Supabase-Green)

## ✨ Features

### Core ERP Modules
| Module | Description | Route |
|--------|-------------|-------|
| **Dashboard** | Main overview with stats and quick actions | `/dashboard` |
| **Clients** | Client management with contact details | `/clients` |
| **Projects** | Project tracking with milestones | `/projects` |
| **Products** | Product/service catalog with pricing | `/products` |
| **Payments** | Payment tracking and records | `/payments` |
| **Expenses** | Expense management | `/expenses` |
| **Invoices** | Invoice generation and PDF export | `/invoices` |
| **Recurring** | Automated recurring invoices | `/recurring` |
| **Monthly** | Monthly invoice generation | `/monthly-invoices` |

### Team Collaboration
| Module | Description | Route |
|--------|-------------|-------|
| **Tasks** | Kanban-style task board | `/tasks` |
| **Time Tracker** | Working hours with timer | `/time` |
| **Team Chat** | Real-time team messaging | `/chat` |
| **Announcements** | Company posts and pinned notices | `/announcements` |

### Reports & Settings
| Module | Description | Route |
|--------|-------------|-------|
| **Reports** | Financial reports and analytics | `/reports` |
| **Profit & Loss** | P&L statement | `/profit-loss` |
| **Settings** | App configuration | `/settings` |
| **Signature** | Digital signature for invoices | `/digital-stamp-settings` |
| **Users** | User management | `/users` |
| **Roles** | Role permissions | `/role-permissions` |
| **Audit Logs** | Activity tracking | `/audit-logs` |

## 👥 Role-Based Access

| Role | Permissions |
|------|-------------|
| **Owner** | Full system access |
| **Co-Founder** | Full system access |
| **Accountant** | Financial modules, reports |
| **Staff** | Limited: Tasks, Time, Chat |
| **Viewer** | Read-only access |

## 🚀 Getting Started

### 1. Clone & Install
```bash
git clone https://github.com/Asadullah267/GhostShield-ERP-Clients.git
cd GhostShield-ERP-Clients
npm install
```

### 2. Configure Supabase
Create a new Supabase project and run the SQL from:
- `src/sql/supabase_schema.sql`
- `src/sql/SUPABASE_STORAGE_SETUP.sql`

### 3. Environment Variables
Create `.env.local`:
```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_anon_key
```

### 4. Run Development Server
```bash
npm run dev
```

### 5. Build for Production
```bash
npm run build
```

## 📁 Project Structure

```
src/
├── components/       # Reusable UI components
├── contexts/        # React contexts (Auth, Notifications)
├── hooks/          # Custom React hooks
├── layouts/        # Page layouts
├── lib/            # Utilities, Supabase client
├── pages/          # Page components
├── routes/         # Route guards
└── sql/           # Database schemas
```

## 🛠️ Tech Stack

- **Frontend**: React 18, Vite, React Router
- **Styling**: Tailwind CSS 3
- **Database**: Supabase (PostgreSQL)
- **Auth**: Supabase Auth
- **Storage**: Supabase Storage
- **PDF**: jsPDF + html2canvas
- **Charts**: Recharts

## 📄 License

MIT License - Feel free to use and modify!

## 👨‍💻 Developer

Built with ❤️ by GhostShield AI Technologies

---

<p align="center">
  <strong>🛡️ GhostShield ERP - Unseen. Unbreakable. Unstoppable. 🛡️</strong>
</p>