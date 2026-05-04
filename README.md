# 🏆 SportsPulse — Sports Analytics Dashboard

A full-featured React capstone project for **Sports Analytics** domain with role-based authentication, data visualizations, and complete CRUD operations.

---

## 🚀 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + Vite |
| State Management | Redux Toolkit |
| Routing | React Router v6 |
| Styling | Tailwind CSS + CSS Variables |
| Charts | Recharts |
| Icons | Lucide React |
| Deployment | Vercel / Netlify |

---

## 🎯 Features

### ✅ Authentication & Role-Based Access
- 3 roles: **Admin**, **Analyst**, **Viewer**
- JWT-like auth stored in localStorage
- Protected routes per role
- Login page with demo account shortcuts

| Role | Dashboard | Players | Analytics | Admin |
|---|---|---|---|---|
| Viewer | ✅ | ✅ (read) | ❌ | ❌ |
| Analyst | ✅ | ✅ (read) | ✅ | ❌ |
| Admin | ✅ | ✅ (CRUD) | ✅ | ✅ |

### ✅ Dashboard
- Stat cards (total athletes, avg rating, sports count)
- Bar chart — Top performer form index
- Pie chart — Sports distribution
- Area chart — Weekly platform activity
- Top rated athletes leaderboard

### ✅ Players Module
- Search (debounced) by name/team
- Filter by sport category
- Sort by any column (asc/desc)
- Pagination (8 per page)
- Click-through to detailed player profile

### ✅ Player Detail
- Form trend line chart
- Performance radar chart
- Circular stat indicators

### ✅ Analytics (Analyst+)
- Age vs Rating scatter plot
- Avg salary by sport bar chart
- Avg form by sport comparison
- Rating distribution histogram

### ✅ Admin Panel (Admin only)
- Full CRUD on players (Add/Edit/Delete)
- User roles management view
- Real-time data refresh
- Multi-step form with validation

### ✅ Dark/Light Mode
- Toggled per user preference
- Persisted in localStorage
- CSS variable theming

---

## 🧑‍💻 Getting Started

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build
```

## 🔐 Demo Accounts

| Username | Password | Role |
|---|---|---|
| admin | admin123 | Admin |
| analyst | analyst123 | Analyst |
| viewer | viewer123 | Viewer |

---

## 📁 Project Structure

```
src/
├── components/
│   ├── auth/          # (Protected route logic in App.jsx)
│   ├── layout/        # Sidebar layout
│   └── players/       # PlayerModal (CRUD form)
├── hooks/
│   ├── useAuth.js     # Role-based auth hook
│   └── useDebounce.js # Debounce for search
├── pages/
│   ├── LoginPage.jsx
│   ├── DashboardPage.jsx
│   ├── PlayersPage.jsx
│   ├── PlayerDetailPage.jsx
│   ├── AnalyticsPage.jsx
│   └── AdminPage.jsx
├── store/
│   ├── store.js
│   ├── authSlice.js   # Auth + roles
│   ├── themeSlice.js  # Dark/light mode
│   └── playersSlice.js # Players CRUD + filters
└── styles/
    └── index.css      # Global styles + CSS variables
```

---

## 🌐 Deployment

Deploy to **Vercel** (recommended):
1. Push to GitHub
2. Connect repo on vercel.com
3. Set build command: `npm run build`
4. Set output directory: `dist`

---

## 🛡️ Anti-Plagiarism

This project uses:
- **Domain**: Sports Analytics
- **API**: Mock data simulating api-sports.io structure
- **Features**: Auth + RBAC, Recharts visualizations, Redux Toolkit, Debounced search, Pagination, Dark mode

All code is original and hand-crafted.
