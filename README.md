# 🏫 ATL Government Schools Monitoring & Management System

> **Enterprise-grade dashboard for monitoring 545 Atal Tinkering Labs across Andhra Pradesh, India**

Built by **Teckybot Nexus Labs Pvt. Ltd.** in partnership with the ATL Mission, Andhra Pradesh.

---

## 🖥️ Live Demo

> Deploy to Vercel for a live URL (see deployment section below)

---

## 📸 Features

| Module | Status |
|--------|--------|
| 📊 Dashboard — KPIs, Charts, AI Insights | ✅ Built |
| 🏫 School Directory — 545 schools, filter/sort/profile | ✅ Built |
| 📅 ATL Calendar 2026 — Full Innovation Odyssey schedule | ✅ Built |
| 📚 Activity Handbook — All 40 ATL activities (Grade 6–10) | ✅ Built |
| 👨‍🏫 Mentor Management | 🔧 Ready for data |
| 🔍 Visit Management | 🔧 Ready for data |
| 🏗️ Infrastructure Tracker | 🔧 Ready for data |
| 📈 Analytics & Reports | 🔧 Ready for data |
| 🤖 AI Insights Engine | 🔧 Ready for backend |

---

## 🗺️ What's Monitored

- **545 Government ATL Schools** across 13 districts of Andhra Pradesh
- **Lab status** — Working / Minor Issues / Inactive / Under Repair
- **Mentor assignments** — 128 mentors, visit tracking, performance scoring
- **Student Projects** — 2,847 active innovation projects
- **ATL Calendar 2026** — Monthly themes, quests, design thinking missions
- **Activity Handbook** — 40 curriculum-mapped activities (Grade 6–8 and 9–10)
- **AI Insights** — Auto-detect low-performing schools, overdue visits, equipment gaps

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 15 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS v4 |
| Charts | Recharts |
| Icons | Lucide React |
| Animation | Framer Motion |
| Database (planned) | Supabase / PostgreSQL |
| Auth (planned) | Supabase Auth / Google OAuth |
| Deployment | Vercel |

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ ([download](https://nodejs.org))
- npm or yarn

### Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/boda21541/atl-monitor.git
cd atl-monitor

# 2. Install dependencies
npm install

# 3. Start development server
npm run dev

# 4. Open in browser
# → http://localhost:3000
```

### Build for Production

```bash
npm run build
npm start
```

---

## 📁 Project Structure

```
atl-monitor/
├── app/
│   ├── layout.tsx          # Sidebar + Topbar + Dark Mode + Notifications
│   ├── page.tsx            # Main Dashboard
│   ├── schools/            # School Directory
│   ├── calendar/           # ATL Calendar 2026
│   ├── activities/         # ATL Activity Handbook
│   ├── mentors/            # Mentor Management
│   ├── visits/             # Visit Scheduling
│   ├── reports/            # Report Generation
│   ├── analytics/          # Analytics Module
│   ├── complaints/         # Complaint Tracking
│   ├── finance/            # Grant & Finance
│   ├── infrastructure/     # Lab Infrastructure
│   ├── equipment/          # Equipment Tracker
│   ├── training/           # Teacher Training
│   └── settings/           # System Settings
├── data/
│   └── seed.ts             # All districts, schools, activities, calendar data
├── types/
│   └── index.ts            # TypeScript type definitions
└── lib/
    └── utils.ts            # Utility functions
```

---

## 🗃️ Data Coverage

### Districts (13)
Visakhapatnam · Kurnool · Krishna · Anantapur · Guntur · Nellore · Chittoor · East Godavari · West Godavari · Kadapa · Srikakulam · Vizianagaram · Prakasam

### ATL Calendar Themes (2026–27)
| Month | Theme |
|-------|-------|
| April | Energy Awareness in Communities |
| May | Sustainable Product Design |
| June | Climate Awareness & Environmental Monitoring |
| July | Water Security & Resource Efficiency |
| August | Renewable Energy Innovation |
| September | Circular Economy & Waste Innovation |
| October | Sustainable Mobility |
| November | Smart Agriculture |
| December | Smart Cities |
| January | Biodiversity |
| February | Sustainable Infrastructure |
| March | Net Zero |

### Activity Handbook
- **17 activities** mapped to Grade 6–8 curriculum (Physics, Chemistry, Biology, Maths)
- **23 activities** mapped to Grade 9–10 curriculum (Physics, Chemistry, Biology, Maths, IoT, AI)
- All activities sourced from official ATL Handbook XLSX

---

## 🌐 Deploy to Vercel (Free)

1. Push this repo to GitHub (you're doing this now!)
2. Go to [vercel.com](https://vercel.com) → sign in with GitHub
3. Click **Add New Project** → select `atl-monitor`
4. Click **Deploy**
5. Get a live URL instantly — e.g. `atl-monitor.vercel.app`

Every `git push` after that auto-deploys the latest version.

---

## 🗺️ Roadmap

- [ ] Connect Supabase database (replace seed data)
- [ ] Add Google / Microsoft login
- [ ] Implement real-time visit tracking with geo-tagging
- [ ] Build export module (PDF / Excel reports)
- [ ] Add AI analytics engine (risk prediction, auto-insights)
- [ ] Mobile app (React Native / PWA)
- [ ] Offline support for field mentors

---

## 👨‍💼 About

**Developed by Teckybot Nexus Labs Pvt. Ltd.**
- CEO & Co-Founder: Jaswanth Boda
- COO & Co-Founder: Christina Sallapudi
- Based in Visakhapatnam, Andhra Pradesh, India
- Website: [teckybot.com](https://teckybot.com)

Built to support the **Atal Innovation Mission (AIM), NITI Aayog** in monitoring and improving ATL lab performance across government schools in Andhra Pradesh.

---

## 📄 License

Private — All rights reserved · Teckybot Nexus Labs Pvt. Ltd. © 2026
