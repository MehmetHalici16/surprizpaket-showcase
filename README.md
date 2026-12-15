# 🛍️ Sürpriz Paket — Surplus Food Marketplace (Showcase)

**TR:** **Sürpriz Paket**, yerel işletmeler ile müşterileri fazla/sürpriz gıda paketleri üzerinden buluşturan (Too Good To Go konseptinden ilham alan) uçtan uca tam yığın (full-stack) bir pazar yeri platformudur.

**EN:** **Sürpriz Paket** is a full-stack surplus food marketplace connecting local businesses with customers through discounted surprise food packages (inspired by Too Good To Go).

> 🔒 **Private Source Code Notice:** Kaynak kodlar ticari/özel nedenlerle gizlidir; teknik mülakat aşamasında paylaşılabilir. / Source code is private and available for review upon request during technical interviews.

🌐 **Live Demo:** [https://surprizpaket-nbtk.vercel.app](https://surprizpaket-nbtk.vercel.app)

---

## ✨ Key Features by Role

### 👤 Customer (Müşteri)
- **Map-Based Discovery:** Interactive map & location-based offer browsing powered by Leaflet / React-Leaflet.
- **Package Reservation & Checkout:** Real-time stock validation, package reservation (`/paket/[id]`), and secure online payment flow (`/odeme`) with **iyzico** integration.
- **Order History & Cancellations:** Track active/past reservations (`/siparislerim`), view masked pickup codes, and cancel reservations with automated **iyzico refunds** and stock restoration.
- **Reviews & Appeals:** Submit and manage business reviews, report issues/complaints, and submit no-show appeals.
- **Account Security:** Role-based authentication and email **OTP** forgot/reset password flow.

### 🏪 Business Dashboard (İşletme Paneli)
- **Offer Management:** Create, update, and manage daily surplus food packages, pricing, and available stock quantities.
- **Pickup Verification:** Manage incoming customer orders and verify pickup codes at collection time.

### 🛡️ Admin Dashboard (Yönetim Paneli)
- **Moderation & User Governance:** Business onboarding/management, review moderation, and user ban controls (with automatic cleanup of banned user reviews).
- **Abuse Prevention & No-Show Review:** Dedicated panel for reviewing no-show incidents, customer/business appeals, and complaints.
- **Automated Order Expiry:** Background/service-level handling of expired uncollected orders.

---

## 🛠️ Tech Stack

- **Frontend & Framework:** Next.js 16 (App Router, Middleware), React 19, TypeScript
- **Styling:** Tailwind CSS v4
- **Database & ORM:** PostgreSQL 16, Prisma ORM
- **Authentication & Validation:** NextAuth v5 (Prisma Adapter), bcryptjs, Zod
- **Maps & Geolocation:** Leaflet, React-Leaflet
- **Payments & Email:** iyzico Payment Gateway, Nodemailer
- **Infrastructure & Tooling:** Docker Compose (local PostgreSQL), Vercel (deployment)

---

## 🏗️ High-Level Architecture

```mermaid
flowchart LR
    Client["Client Browser (Customer / Business / Admin)"] --> NextApp["Next.js 16 App Router & Middleware"]
    NextApp --> Auth["NextAuth v5 + Role Guards"]
    NextApp --> API["API Routes & Server Actions"]
    NextApp --> Services["Domain Services (Order Expiry, Stock & Refunds)"]
    API --> Prisma["Prisma ORM"]
    Services --> Prisma
    Prisma --> DB[("PostgreSQL 16")]
    API --> Iyzico["iyzico Payment & Refund API"]
    API --> Mail["Nodemailer (OTP & Notifications)"]
```

### 📁 Module Overview
- **`app/`**: App Router pages, role-protected route groups (`(auth)`, `(dashboard)/admin`, `(dashboard)/isletme`), customer routes (`paket/[id]`, `odeme`, `siparislerim`, `profilim`, `yasal`), Server Actions, and REST API endpoints (`api/`).
- **`components/`**: Modular UI grouped by domain (`admin`, `auth`, `dashboard`, `layout`, `maps`, `offers`, `orders`, `reviews`, `ui`).
- **`lib/`**: Shared core modules including authentication config, Prisma client, Zod validation schemas, email service, payment adapters (`iyzico` & mock), and order-expiry logic.
- **`prisma/`**: Database schema (`CUSTOMER`, `BUSINESS`, `ADMIN` roles & marketplace entities), migrations, and seed scripts.
