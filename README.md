# 🧠 MindMate — Burnout-Aware Study Planner

> A production-level React application that combines academic task management with daily wellbeing tracking to help students perform at their best without burning out.

---

## 📋 Problem Statement

### Who is the user?
University and college students juggling heavy academic workloads across multiple subjects.

### What problem are we solving?
Students often push themselves past healthy limits — pulling all-nighters, ignoring rising stress, and cramming without rest — until they hit burnout. Traditional task managers track *what* you need to do, but completely ignore *how you're feeling* while doing it.

### Why does this problem matter?
Burnout among students is at an all-time high. Research shows that academic performance drops sharply when stress, sleep deprivation, and emotional exhaustion go unchecked. MindMate bridges the gap between **productivity** and **wellbeing** by giving students a single dashboard that tracks both, with real-time burnout risk scoring and actionable recommendations.

---

## ✨ Features

### Core Features
- **🔐 Authentication** — Email/Password + Google Sign-In via Firebase Auth
- **📋 Task Planner** — Full CRUD task management with priorities, deadlines, subjects, and status tracking (pending → in-progress → completed)
- **😴 Daily Check-In** — Log mood, stress, energy, sleep hours, and study hours daily
- **🔥 Burnout Score Engine** — Real-time burnout risk calculation (0–100) based on latest check-in metrics + pending/overdue task load
- **💡 Smart Recommendations** — Context-aware tips based on your current burnout score (e.g., "Stop studying today" when risk is critical)
- **📊 Analytics Dashboard** — Interactive charts: Wellbeing Trends, Sleep vs Study Balance, Stress Intensity, and Task Distribution

### UX Features
- Fully responsive design (desktop + tablet + mobile)
- Slide-in sidebar with hamburger menu on mobile
- Glass-morphism dark theme with premium design system
- Smooth animations and micro-interactions
- Loading states, error handling, and empty states

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **React 19** | UI framework (functional components, hooks) |
| **Vite 8** | Build tool & dev server |
| **Firebase Auth** | User authentication (Email/Password + Google OAuth) |
| **Cloud Firestore** | Real-time NoSQL database for persistent storage |
| **React Router v7** | Client-side routing with protected routes |
| **Recharts** | Data visualization (LineChart, BarChart, AreaChart, PieChart) |
| **Lucide React** | Icon system |
| **Vanilla CSS** | Custom design system with CSS variables |

---

## 🏗️ Project Structure

```
src/
├── components/           # Reusable UI components
│   ├── AppShell.jsx      # Responsive sidebar layout
│   ├── BurnoutCard.jsx   # Burnout risk donut chart
│   ├── PageHeader.jsx    # Reusable page header
│   ├── ProtectedRoute.jsx # Auth guard for routes
│   ├── StatCard.jsx      # Dashboard stat cards
│   ├── TaskCard.jsx      # Individual task display
│   └── ToastContainer.jsx # Toast notification component
├── context/              # React Context providers
│   ├── AuthContext.jsx   # Authentication state & methods
│   └── AppDataContext.jsx # Global app data (tasks, check-ins)
├── hooks/                # Custom React hooks
│   ├── useBurnoutScore.js # Burnout risk calculation engine
│   ├── useRecommendations.js # Context-aware study tips
│   └── useToast.js       # Toast notification hook
├── pages/                # Route-level page components
│   ├── Dashboard.jsx     # Main overview screen
│   ├── Tasks.jsx         # Task CRUD management
│   ├── DailyCheckIn.jsx  # Wellbeing logging
│   ├── Analytics.jsx     # Data visualization (lazy loaded)
│   ├── Profile.jsx       # User profile & stats
│   └── Login.jsx         # Authentication page
├── services/             # Firebase service layer
│   ├── firebase.js       # Firebase initialization
│   ├── taskService.js    # Task Firestore operations
│   └── checkinService.js # Check-in Firestore operations
├── App.jsx               # Root component with routing
├── main.jsx              # Entry point
└── index.css             # Global design system & responsive styles
```

---

## ⚛️ React Concepts Demonstrated

### Core Concepts
- **Functional Components** — Every component is a function
- **Props & Composition** — `StatCard`, `TaskCard`, `PageHeader`, `BurnoutCard` are all prop-driven reusable components
- **useState** — Form state, modals, filters, search queries, toasts
- **useEffect** — Auth state listener, Firestore subscriptions, auto-focus on modal open
- **Conditional Rendering** — Loading states, empty states, auth guards, error displays
- **Lists & Keys** — Task lists, check-in history, nav items, filter buttons, chart data

### Intermediate Concepts
- **Lifting State Up** — `AppDataContext` lifts tasks/checkins to all pages; filter state lifted in Tasks
- **Controlled Components** — Every form input is controlled (tasks, check-ins, search, filters)
- **React Router** — 6 routes with `NavLink` active states, `Navigate` redirects, `useNavigate`
- **Context API** — `AuthContext` (auth state + methods) and `AppDataContext` (global data)

### Advanced Concepts
- **useMemo** — `useBurnoutScore` memoizes burnout calculation; `useRecommendations` memoizes tips; Analytics memoizes chart data and task stats
- **useCallback** — All event handlers in Tasks, DailyCheckIn, Dashboard memoized to prevent unnecessary re-renders of child components
- **useRef** — `titleInputRef` for imperative focus on task modal open; `emailRef`/`passwordRef`/`nameRef` for uncontrolled login form inputs
- **React.lazy + Suspense** — Analytics page is lazy-loaded with a Suspense fallback
- **Performance** — `useCallback` on handlers passed as props, `useMemo` on derived data, lazy loading

---

## 🔐 Authentication & Database

- **Firebase Auth** — Email/Password signup/login + Google OAuth with `signInWithPopup`
- **Protected Routes** — `ProtectedRoute` component guards all app routes, with loading state during auth initialization
- **Firestore CRUD** — Real-time `onSnapshot` subscriptions for tasks and check-ins; `addDoc`, `updateDoc`, `deleteDoc` for mutations
- **Persistent Data** — All user data stored in Firestore, keyed by `userId`, survives page refreshes and sessions

---

## 🚀 Setup Instructions

### Prerequisites
- Node.js 18+
- A Firebase project with **Authentication** (Email/Password + Google) and **Firestore** enabled

### Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd Endooo

# Install dependencies
npm install

# Create .env file (copy from .env.example)
cp .env.example .env

# Start development server
npm run dev
```

### Firebase Setup
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project (or use existing)
3. Enable **Authentication** → Sign-in methods → Email/Password + Google
4. Enable **Cloud Firestore** in test mode
5. Copy your Firebase config to `src/services/firebase.js`

### Firestore Security Rules
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    match /tasks/{taskId} {
      allow read, write: if request.auth != null && resource == null || resource.data.userId == request.auth.uid;
      allow create: if request.auth != null;
    }
    match /checkins/{checkinId} {
      allow read, write: if request.auth != null && resource == null || resource.data.userId == request.auth.uid;
      allow create: if request.auth != null;
    }
  }
}
```

---

## 📦 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build |
| `npm run lint` | Run ESLint |

---

## 📄 License

Built with ❤️ for students, by students.
