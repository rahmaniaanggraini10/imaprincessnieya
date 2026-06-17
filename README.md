<p align="center">
  <img src="public/images/ikon chat ai.jpeg" alt="SIGAP BDG Logo" width="120" height="120" style="border-radius: 20px;">
</p>

<h1 align="center">SIGAP BDG</h1>
<p align="center"><strong>Bandung City Public Reporting Information System</strong></p>
<p align="center">
  <em>Report Fast & Responsive — Building a safe, comfortable city that's responsive to citizens' needs.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-13.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white" alt="Laravel">
  <img src="https://img.shields.io/badge/PHP-8.3+-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/TailwindCSS-4.x-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="TailwindCSS">
  <img src="https://img.shields.io/badge/Alpine.js-3.x-8BC0D0?style=for-the-badge&logo=alpine.js&logoColor=white" alt="Alpine.js">
  <img src="https://img.shields.io/badge/OpenAI-GPT--4o-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI">
  <img src="https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
</p>

---

## 🏗️ System Architecture

SIGAP BDG is built on a **Laravel-based monolithic architecture** with AI integration via the OpenAI API and real-time broadcasting through Laravel Reverb (WebSocket).

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                                │
│  ┌───────────────┐  ┌───────────────┐  ┌──────────────────────┐    │
│  │  Landing Page │  │ Report & Track│  │  Admin Dashboard     │    │
│  │  (welcome)    │  │ (public)      │  │  (portal-internal)   │    │
│  └───────┬───────┘  └───────┬───────┘  └──────────┬───────────┘    │
│          │  Blade + Tailwind CSS CDN + Alpine.js   │               │
│          │          Laravel Echo + Pusher.js        │               │
└──────────┼──────────────────┼──────────────────────┼───────────────┘
           │                  │                      │
           ▼                  ▼                      ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       APPLICATION LAYER (Laravel 13)                │
│                                                                     │
│  ┌──────────────────────────────────────────────────────────────┐   │
│  │                      CONTROLLERS                             │   │
│  │  BerandaController    │ LaporanController   │ AdminController│   │
│  │  LeaderboardController│ PengajuanDana       │ AuditDana/Fisik│   │
│  │  ChatController       │ OtentikasiController│ EksporController│  │
│  │  MinGapChatbotCtrl    │ AdminChatbotCtrl    │ NotificationCtrl│  │
│  └──────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌────────────────────────────────────────────┐                    │
│  │              AI SERVICES                    │                    │
│  │  LayananSimulasiAi ──► GPT-4o Vision       │                    │
│  │    (Spam Detection + Damage Analysis)       │                    │
│  │  MinGapAiService ──► GPT-4o-mini           │                    │
│  │    (Public Chatbot + Tracking ID Lookup)    │                    │
│  │  AdminDecisionService ──► GPT-4o-mini      │                    │
│  │    (Budget Audit + Priority Assessment)     │                    │
│  └────────────────────────────────────────────┘                    │
│                                                                     │
│  ┌────────────────────────────────────────────┐                    │
│  │          REAL-TIME BROADCASTING             │                    │
│  │  Laravel Reverb (WebSocket Server)          │                    │
│  │  ├─ LaporanMasukEvent → Admin Notification  │                    │
│  │  ├─ ChatMessageSent → Private Messaging     │                    │
│  │  └─ ChatMessagesRead → Read Receipts        │                    │
│  └────────────────────────────────────────────┘                    │
│                                                                     │
│  ┌────────────────────────────────────────────┐                    │
│  │              QUEUE SYSTEM                   │                    │
│  │  Database Queue Driver                      │                    │
│  │  └─ AI Analysis Jobs (async processing)     │                    │
│  └────────────────────────────────────────────┘                    │
└─────────────────────────────────────────────────────────────────────┘
           │                                       │
           ▼                                       ▼
┌──────────────────────┐              ┌───────────────────────────┐
│    DATA LAYER        │              │    EXTERNAL SERVICES      │
│  ┌────────────────┐  │              │  ┌─────────────────────┐  │
│  │  MySQL DB      │  │              │  │  OpenAI API         │  │
│  │  (sigap_bdg)   │  │              │  │  (GPT-4o / 4o-mini) │  │
│  ├────────────────┤  │              │  ├─────────────────────┤  │
│  │  10 Tables:    │  │              │  │  Nominatim OSM API  │  │
│  │  - users       │  │              │  │  (Reverse Geocoding)│  │
│  │  - daerah      │  │              │  └─────────────────────┘  │
│  │  - laporan_    │  │              └───────────────────────────┘
│  │    infrastruktur│  │
│  │  - laporan_    │  │
│  │    kejahatan   │  │
│  │  - analisis_ai │  │
│  │  - pengajuan_  │  │
│  │    dana        │  │
│  │  - ulasan_     │  │
│  │    laporan     │  │
│  │  - chat_       │  │
│  │    messages    │  │
│  │  - laporan_    │  │
│  │    timeline    │  │
│  │  - poin_       │  │
│  │    kontribusi  │  │
│  └────────────────┘  │
│  ┌────────────────┐  │
│  │  File Storage  │  │
│  │  (public disk) │  │
│  │  └─ laporan/   │  │
│  │    (evidence    │  │
│  │     photos)     │  │
│  └────────────────┘  │
└──────────────────────┘
```

### Main Workflow

```
Citizen Uploads Photo ──► Reverse Geocoding (OSM) ──► Save to DB
                                                        │
                                                        ▼
                                              GPT-4o Vision Analysis
                                              (Spam? Type? Cost?)
                                                        │
                                          ┌─────────────┼─────────────┐
                                          ▼                           ▼
                                    Spam → Rejected         Valid → Pending
                                                                      │
                                                        Broadcast to Admin
                                                        (Real-time Notif)
                                                                      │
                                                              Admin Review
                                                     ┌────────┼────────┐
                                                     ▼        ▼        ▼
                                              In Progress  Fund      Completed
                                                          Request      │
                                                           │     Citizen Review
                                                    Budget Audit    (1-5)
                                                    (AI Decision)
```

---

## ✨ Key Features

### 🌐 Public Side (No Login Required)

| Feature | Description |
|-------|-----------|
| **📝 Report Infrastructure** | Upload photos of infrastructure damage, with automatic GPS location and district detection via the Nominatim API. Receive a unique Tracking ID (format `SIGAP-XXXXXX`). |
| **🤖 AI Spam Detection** | GPT-4o Vision analyzes photos: detecting spam (selfies, animals, scenery), identifying damage type, severity level (Light/Moderate/Severe), and estimated repair cost. |
| **🔍 Track Report** | Check report progress using the Tracking ID. Displays a complete status timeline from "Pending" to "Completed". |
| **⭐ Reviews & Ratings** | Citizens give reviews (1–5 stars) for completed reports. Ratings contribute to the district point system. |
| **🚨 Report Crime** | Location-based crime/safety reports via GPS. Data is displayed as heatmap points on the admin map. |
| **🏆 District Leaderboard** | A ranking board of the most responsive districts ("ter-SIGAP") based on accumulated contribution points, completion ratio, and average citizen ratings. |
| **💬 MinGAP Chatbot** | A floating AI assistant widget (GPT-4o-mini) that helps citizens: ask about the reporting process, track status via Tracking ID directly from the chat, get emergency info (112), and more. Welcome page styled after Gemini/ChatGPT. |
| **🌙 Dark Mode** | Light/dark theme toggle that's consistent across all pages, including the chatbot widget. |

### 🔐 Admin Side (Internal Portal)

| Feature | Description |
|-------|-----------|
| **📊 Dashboard** | Statistics summary: total reports, current status, latest reports, and real-time notifications. |
| **📋 Report Management** | List of infrastructure reports with status filters. Status changes (Pending → In Progress → Completed/Rejected) are logged in the timeline. |
| **💰 Financial Audit** | District Admins submit repair fund requests. Super Admins audit and approve budgets with help from the AI Decision Assistant. |
| **🤖 AI Decision Assistant** | An internal AI assistant (GPT-4o-mini) that analyzes budget reasonableness, determines repair priority, and provides decision recommendations (Approve/Reject/Negotiate). |
| **🗺️ Crime Map** | Interactive visualization of crime hotspots per district. |
| **💬 Real-time Chat** | Internal messaging system between admins (Super Admin ↔ District Admin) via Laravel Reverb WebSocket with read-receipt indicators. |
| **🔔 Real-time Notifications** | Push notifications when a new report comes in, broadcast to relevant admins based on district. |
| **📥 Data Export** | Export reports to CSV and PDF formats with filters by date, category, status, and region. |
| **👥 Staff Management** | Super Admin manages district admin accounts: activation, suspension, and access settings. |
| **🏆 Admin Leaderboard** | Manage district contribution points and award special bonus points. |

### 🔑 Role-Based Access

| Role | Access |
|------|-------|
| **Super Admin** | Full access: all reports, financial audits, crime map, staff management, leaderboard, data export |
| **District Admin** | Own district's reports, fund requests, internal chat, own district's leaderboard |
| **Public (No Login)** | Submit reports, track reports, public leaderboard, MinGAP chatbot |

---

## 🚀 Installation & Run Guide

### Prerequisites

Make sure your system has the following installed:

- **PHP** ≥ 8.3
- **Composer** ≥ 2.x
- **Node.js** ≥ 18.x & **npm**
- **MySQL** ≥ 8.0
- **Git**

### Installation Steps

#### 1. Clone Repository

```bash
git clone https://github.com/username/ProjectSIGAPBDG.git
cd ProjectSIGAPBDG
```

#### 2. Install Dependencies

```bash
composer install
npm install
```

#### 3. Configure Environment

```bash
cp .env.example .env
php artisan key:generate
```

Edit the `.env` file and adjust the following configuration:

```env
# Database
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=sigap_bdg
DB_USERNAME=root
DB_PASSWORD=

# Queue & Broadcasting
QUEUE_CONNECTION=database
BROADCAST_CONNECTION=reverb

# OpenAI API Key (required for AI features)
OPENAI_API_KEY=sk-proj-xxxxxxxxxxxxxxxxxxxx

# Laravel Reverb (WebSocket)
REVERB_APP_ID=751061
REVERB_APP_KEY=your_reverb_app_key
REVERB_APP_SECRET=your_reverb_app_secret
REVERB_HOST=localhost
REVERB_PORT=8080
REVERB_SCHEME=http

VITE_REVERB_APP_KEY="${REVERB_APP_KEY}"
VITE_REVERB_HOST="${REVERB_HOST}"
VITE_REVERB_PORT="${REVERB_PORT}"
VITE_REVERB_SCHEME="${REVERB_SCHEME}"
```

#### 4. Set Up Database

Create the MySQL database first:

```sql
CREATE DATABASE sigap_bdg;
```

Run migrations and seeders:

```bash
php artisan migrate
php artisan db:seed
```

#### 5. Link Storage

```bash
php artisan storage:link
```

### Running the Application

Open **4 separate terminals** and run the following in each:

```bash
# Terminal 1 — Web Server
php artisan serve

# Terminal 2 — Vite Dev Server (frontend assets)
npm run dev

# Terminal 3 — WebSocket Server (real-time features)
php artisan reverb:start

# Terminal 4 — Queue Worker (AI processing)
php artisan queue:listen
```

Or run everything at once with a single command:

```bash
composer dev
```

The application can be accessed at: **http://127.0.0.1:8000**

### Default Accounts (from Seeder)

| Role | Email | Password |
|------|-------|----------|
| Super Admin | Check `database/seeders/UserSeeder.php` | Check seeder |
| District Admin | Check `database/seeders/UserSeeder.php` | Check seeder |

> **Note:** The admin portal is accessed via the `/portal-internal` route.

---

## 📁 Project Structure

```
ProjectSIGAPBDG/
├── app/
│   ├── Events/
│   │   ├── ChatMessageSent.php          # Broadcasts chat messages (real-time)
│   │   ├── ChatMessagesRead.php         # Broadcasts read receipts
│   │   └── LaporanMasukEvent.php        # Broadcasts new report notifications
│   ├── Http/
│   │   └── Controllers/
│   │       ├── AdminChatbotController.php    # AI Decision Assistant (admin)
│   │       ├── AdminController.php          # Dashboard, map, staff
│   │       ├── AuditDanaController.php      # Budget approval audit
│   │       ├── AuditFisikController.php     # Report status updates
│   │       ├── BerandaController.php        # Public landing page
│   │       ├── ChatController.php           # Real-time chat between admins
│   │       ├── LaporanController.php        # Report, track, review, crime reports
│   │       ├── LaporanEksporController.php  # CSV & PDF export
│   │       ├── LeaderboardController.php    # Public & admin leaderboard
│   │       ├── MinGapChatbotController.php  # Public MinGAP chatbot
│   │       ├── NotificationController.php   # Mark notification as read
│   │       ├── OtentikasiController.php     # Login, register, logout
│   │       └── PengajuanDanaController.php  # Fund request & processing
│   ├── Models/
│   │   ├── AnalisisAi.php               # GPT-4o Vision analysis results
│   │   ├── ChatMessage.php              # Internal chat messages
│   │   ├── Daerah.php                   # Bandung City districts (41 districts)
│   │   ├── LaporanInfrastruktur.php     # Infrastructure damage reports
│   │   ├── LaporanKejahatan.php         # Crime/safety reports
│   │   ├── LaporanTimeline.php          # Report status change history
│   │   ├── PengajuanDana.php            # Repair budget requests
│   │   ├── PoinKontribusiDaerah.php     # Contribution points for leaderboard
│   │   ├── UlasanLaporan.php            # Citizen reviews & ratings
│   │   └── User.php                     # Admin (Super Admin / District Admin)
│   ├── Notifications/
│   │   ├── ChatMasukNotification.php    # Incoming chat notification
│   │   └── LaporanMasukNotification.php # New report notification
│   ├── Providers/
│   └── Services/
│       ├── AdminDecisionService.php     # AI: Budget audit & recommendations
│       ├── LayananSimulasiAi.php        # AI: Photo analysis (GPT-4o Vision)
│       └── MinGapAiService.php          # AI: Public chatbot + tracking lookup
├── database/
│   ├── migrations/                      # 15 migration files
│   └── seeders/
│       ├── DatabaseSeeder.php
│       ├── DaerahSeeder.php             # Seeds 41 districts in/around Bandung
│       └── UserSeeder.php              # Seeds default admin accounts
├── resources/
│   ├── css/app.css
│   ├── js/app.js
│   └── views/
│       ├── admin/
│       │   ├── asisten-ai/              # AI Decision Assistant page
│       │   ├── ekspor/                  # CSV/PDF export page
│       │   ├── keuangan/               # Financial audit page
│       │   ├── laporan/                # Report management page
│       │   ├── leaderboard/            # Admin leaderboard page
│       │   ├── pegawai/                # Staff management page
│       │   ├── peta/                   # Crime map page
│       │   ├── beranda.blade.php       # Admin dashboard
│       │   ├── chat-widget.blade.php   # Real-time chat widget
│       │   └── layout.blade.php        # Admin layout (sidebar, navbar)
│       ├── components/
│       │   └── chatbot-widget.blade.php # MinGAP floating chatbot widget
│       ├── laporan/
│       │   ├── buat.blade.php          # Infrastructure report form
│       │   └── lacak.blade.php         # Track & report detail form
│       ├── leaderboard/                # Public leaderboard pages
│       ├── otentikasi/                 # Login & register pages
│       └── welcome.blade.php          # Main landing page
├── routes/
│   ├── web.php                         # All routes (public + admin)
│   └── channels.php                    # Broadcast channel authorization
├── public/
│   └── images/                         # Image assets (hero, icons, logo)
├── composer.json                       # PHP dependencies
├── package.json                        # Node.js dependencies
└── vite.config.js                      # Vite + Tailwind + Laravel plugin
```

---

## 📝 Conclusion

**SIGAP BDG** is a web-based public reporting information system designed to make it easier for the citizens of Bandung City to digitally report infrastructure damage and safety concerns. The system is built around three main pillars:

1. **Accessibility** — Citizens can submit reports without creating an account. They simply upload a photo, the location is detected automatically, and they immediately receive a Tracking ID to monitor the report's progress.

2. **Artificial Intelligence (AI)** — Three integrated AI layers power the system:
   - *GPT-4o Vision* for automatic spam detection and damage analysis from photos.
   - *MinGAP Chatbot* as a public assistant capable of tracking report status directly from the conversation.
   - *AI Decision Assistant* that helps admins audit budget reasonableness and determine repair priorities.

3. **Transparency & Real-time Updates** — Every report status change is logged in a timeline accessible to the public. Real-time notifications via WebSocket ensure admins are immediately aware of incoming reports. The district leaderboard encourages healthy competition between regions in responding to citizen reports.

Built with a modern stack (**Laravel 13, Tailwind CSS 4, Alpine.js 3, Laravel Reverb, OpenAI GPT-4o**), SIGAP BDG demonstrates how web technology and artificial intelligence can work together to improve the quality of public services at the city level.

---

<p align="center">
  <strong>© 2026 SIGAP BDG — Bandung City Government</strong><br>
  <em>Report Fast & Responsive 🚀</em>
</p>
